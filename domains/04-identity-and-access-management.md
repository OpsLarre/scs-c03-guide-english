# Domain 4 · Identity and Access Management (20 %)

## Task 4.1 · Authentication

| Skill | In plain words | Key services |
|---|---|---|
| 4.1.1 | Identity for humans, applications and systems | **IAM Identity Center**, **Cognito**, MFA, IdP integration |
| 4.1.2 | Issue temporary credentials | **STS**, **S3 presigned URLs** |
| 4.1.3 | Authentication troubleshooting | CloudTrail, Cognito, permission sets, Directory Service |

## Task 4.2 · Authorization

| Skill | In plain words | Key services |
|---|---|---|
| 4.2.1 | Authorization controls | **Verified Permissions**, IAM paths, **IAM Roles Anywhere**, cross-account resource policies, trust policies |
| 4.2.2 | **ABAC** and **RBAC** strategies | Access by tags or attributes |
| 4.2.3 | Least-privilege policies | **Permissions boundaries**, **session policies** |
| 4.2.4 | Analyze authorization failures | **IAM Policy Simulator**, **IAM Access Analyzer** |
| 4.2.5 | Fix unintended permissions | IAM Access Analyzer |

## ✅ What to know

**Who authenticates where?**

| Identity | Service |
|---|---|
| Employees with access to AWS accounts and AWS apps (for example, Amazon Q Developer) | **IAM Identity Center** (permission sets + *AWS managed applications*) |
| End users of **your** application | **Cognito user pools** (authentication) + **identity pools** (temporary AWS credentials) |
| Workloads outside AWS (on-prem) | **IAM Roles Anywhere** (X.509 certificates with a trust anchor, for example Private CA) |
| Fine-grained authorization **inside your app** | **Verified Permissions** (Cedar language) |

**IAM Identity Center**

- Identity sources: its own directory, **AD** (AD Connector or Managed AD) or an **external IdP** (SAML 2.0 + optional SCIM).
- **Connecting an external IdP (order):**
  1. Download the Identity Center SAML metadata and upload it to the IdP.
  2. Get the IdP's SAML metadata.
  3. Configure the IdP as the identity source in Identity Center.
  4. (Optional) SCIM: enable it in Identity Center (it generates an endpoint and token) **and** configure it in the IdP.
- **Access:** you assign a **group or user + a permission set + an account**. If the assignment to an account is missing, there's no access to that account.
- If a permission set references a **customer managed policy**, that policy must exist **with the same name** in every target account.
- Federated users use **their IdP's** password policy (AD), not IAM's. Cognito has its own password policy.

**Policy evaluation (logical order)**

1. Explicit deny in any policy? → **DENY**.
2. Organizations SCPs / RCPs → the account's ceiling.
3. Resource-based policies.
4. Identity-based policies.
5. **Permissions boundary** → the entity's ceiling.
6. **Session policy** → the session's ceiling.

> Boundaries and session policies **only restrict, they never grant**. The effective permission is the **intersection**.

**Cross-account**

- You always need **both sides:** the role's trust policy in the target account **+** `sts:AssumeRole` on the source identity.
- An **SCP** limits **your** principals. An **RCP** limits what **any** principal, including external ones, can do with **your** resources.
- **Confused deputy:** with third-party vendors you require a unique `sts:ExternalId` in the trust policy. Between services you use `aws:SourceArn` and `aws:SourceAccount`.
- **AWS RAM:** shares the resource **with the account**. Which users use it is decided by **IAM in the consumer account**.

**Temporary credentials**

- A **presigned URL** lasts as long as the credential that signed it (whichever expires first). With the instance profile it may expire earlier; with `AssumeRole` on each run the duration is known.
- Don't use long-term access keys in code.

**Other**

- **IoT Core:** use `${iot:Connection.Thing.ThingName}` (verified by AWS from the certificate), never `${iot:ClientId}` (controlled by the client).
- **Permissions boundary for developers:** allow them `iam:CreateRole` only if they attach the boundary (`iam:PermissionsBoundary` condition).
- **Troubleshooting:** check for Deny in resource policies, the role's permissions, SCPs and the key policy. Roles do **not** have access keys.

## 🧪 Practice scenarios

| Scenario | Solution | Why | Trap |
|---|---|---|---|
| Lambda can't read objects with a bucket policy that points to the bucket | Resource `arn:aws:s3:::bucket/*` | `GetObject` acts on objects | Putting the function ARN as the principal |
| Connect Identity Center to an external IdP (3 steps) | IC metadata → IdP metadata → configure the source | Exchange first, then configuration | An IAM role with trust to the "IdP endpoint" |
| Centralized access to Amazon Q Developer | Identity Center + AWS managed application | Workforce identity | Identity pool (that's Cognito) |
| An AD group accesses every account except one | Assign the group to that account with a permission set | Assignment is per account | Permissions boundary "on the account" |
| Assigning a permission set with a CMP fails | Create the CMP with the same name in every account | It's referenced by name | "Policy conflict" |
| Minimum password length (IAM federated with AD + Cognito) | Cognito policy + AD policy | Each one authenticates its own users | IAM policy or SCP |
| Presigned URL that expires before 1 h | `AssumeRole` on each run | Credentials with a known duration | Embedded access keys |
| IAM user who assumes a role in **another organization** | `sts:AssumeRole` on the user + trust policy on the role | Both sides required | Thinking the owner's SCPs control the external user |
| SaaS vendor assumes roles from several customers | A unique `sts:ExternalId` per customer | Prevents the confused deputy | Using the account ID as the external ID |
| Developers create roles with a maximum set of permissions | Condition: create the role only with the boundary attached | Per-entity ceiling | SCP (limits the whole account) |
| EC2 can no longer read SQS after IAM changes | Check for Deny in the queue policy + the role's permissions | Policy evaluation | Granting FullAccess; "the role's access key" |
| IoT: a device spoofs its client ID | Client ID = thing name + `ThingName` variable in the policy | Data verified by AWS | `${iot:ClientId}` |
| Share an IPAM pool with RAM only to certain principals | AWS managed permission + IAM in the consumer account | RAM shares to the account; IAM filters the people | Customer managed permission with `aws:PrincipalTag` |
| EC2 loses access to KMS even though IAM is fine | An SCP that denies KMS, or a key policy without the statement that enables IAM | Key policy and SCPs can override IAM | Automatic rotation |


> 📝 **Practice this domain:** [Q54–Q73](../questions/04-identity-and-access-management.md)

---

[⬅️ Back to index](../README.md)
