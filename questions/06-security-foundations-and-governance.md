# Domain 6 · Security Foundations and Governance (Q90 – Q100)

> Original scenarios written to practice concepts. They are not real exam questions.
> 🔥 = hard case: the answer includes the full analysis using the 6-step method.

---

### Q90 · Matching: every AWS Config piece in its place

**Scenario.** An organization wants a compliance program with AWS Config.

**Question.** Match each need with a solution (each solution is used once): **aggregator** · **conformance pack** · **Config rules** · **Config + SSM Automation** · **Config + EventBridge/User Notifications**.

1. Automatically fix a non-compliant resource.
2. See the compliance of all accounts and Regions in a single account.
3. Deploy a set of rules as a unit across the whole organization.
4. Alert a team when something becomes non-compliant.
5. Compare the actual configuration with the desired one.

<details><summary>Show answer</summary>

| Need | Solution |
|---|---|
| 1 | **Config + SSM Automation** |
| 2 | **Aggregator** |
| 3 | **Conformance pack** |
| 4 | **Config + EventBridge/User Notifications** |
| 5 | **Config rules** |

**Lesson.** Collection → pack · centralize → aggregator · evaluate → rules · fix → SSM · alert → notifications. Rules **don't fix** things on their own.
</details>

### Q91 · 🔥 Rules in every account and Config enabled in new ones (choose 2)

**Scenario.** In an organization, `org-mgmt` is the management account and `sec-tools` is the **AWS Config delegated admin** (with an aggregator). 12 Config rules must be deployed to all accounts, current and future, and Config must be enabled automatically in every new account, minimizing use of the management account.

**Question.** Which two steps meet the requirement?

- A. An organization conformance pack with the 12 rules, deployed from `sec-tools`.
- B. A template with the 12 rules, deployed with StackSets from `sec-tools`.
- C. An organization conformance pack with the 12 rules, deployed from `org-mgmt`.
- D. A template that enables Config, deployed with *service-managed* StackSets and automatic deployment from `org-mgmt`.
- E. A template that enables Config, deployed with StackSets from `sec-tools`.

<details><summary>Show answer</summary>

**Answer: A and D**

**Elements.** `sec-tools` is the delegated admin **for Config**, not for StackSets. Conformance packs need Config enabled.

- **A** ✅ Organization conformance packs are deployed from the management account **or the Config delegated admin**, and they apply to new accounts.
- **B, E** ❌ `sec-tools` isn't the StackSets delegated admin.
- **C** ❌ It would work, but a delegated admin exists precisely to avoid using the management account.
- **D** ✅ *Service-managed* StackSets with automatic deployment create the recorder and delivery channel in every new account.

**Lesson.** Pay attention to **which service** each account is the delegated admin for.
</details>

### Q92 · Misconfigured buckets today and tomorrow

**Scenario.** Config rules detect buckets without default encryption or with versioning disabled across several accounts and Regions. Security wants to fix the existing ones and those that appear in accounts or Regions added later.

**Question.** Which solution meets the requirement?

- A. An aggregator limited to the current accounts and Regions, with a Lambda that fixes them.
- B. An organization-wide aggregator with an SCP that prevents creating misconfigured buckets.
- C. An organization-wide aggregator, with an automation (Lambda or SSM) that fixes non-compliant buckets.
- D. A limited aggregator with an SCP.

<details><summary>Show answer</summary>

**Answer: C**

- **A, D** ❌ A limited aggregator doesn't see future accounts or Regions.
- **B** ❌ An SCP doesn't fix what already exists and can't evaluate every property of a bucket.
- **C** ✅ Organization scope includes what comes later, and the automation fixes.

**Lesson.** "Current and future" = **organization** scope.
</details>

### Q93 · 🔥 Required tag with approved values

**Scenario.** Finance requires every resource to have the `Area` tag with one of four values (`sales`, `ops`, `it`, `hr`), and nobody should be able to change it to a different value. It must be **prevented**, not just reported.

**Question.** Which solution meets the requirement?

- A. A tag policy without enforcement and a Lambda that reverts changes.
- B. CloudTrail, EventBridge and a Lambda that "blocks" creation.
- C. A Config rule that detects invalid values and an SCP that denies values outside the list.
- D. A tag policy with enforcement (`enforced_for`) for the values, plus an SCP that denies creation if `aws:RequestTag/Area` is null.

<details><summary>Show answer</summary>

**Answer: D**

**Need.** Mandatory presence + valid values + protection against changes, preventively.

- **A** ❌ Without enforcement, the tag policy only reports, and the Lambda arrives late.
- **B** ❌ When the Lambda runs, the resource already exists: it can only remediate.
- **C** ❌ Config is detective, and the combination doesn't consistently protect later changes.
- **D** ✅ The tag policy with enforcement blocks disallowed values (on create and on change), and the SCP with `Null` requires the tag to exist.

**Tag policy modes**

| Mode | Field | Effect |
|---|---|---|
| Reporting (default) | `tag_key` + `tag_value` | Only reports |
| Enforcement | `enforced_for` | Blocks disallowed values; does **not** require presence |
| Required tags for IaC | `report_required_tag_for` | Validates IaC deployments |

**Lesson.** Valid value → **tag policy with enforcement**. Presence → **SCP with `Null`**.
</details>

### Q94 · Nobody deletes buckets in any account

**Scenario.** A hospital with 25 accounts wants to prevent any identity in the member accounts from deleting S3 buckets, including accounts created in the future.

**Question.** What is the MOST scalable solution?

- A. A bucket policy on each bucket.
- B. Permissions boundaries on all roles.
- C. An SCP that denies `s3:DeleteBucket`, attached to the organization root.
- D. A tag policy that protects the buckets.

<details><summary>Show answer</summary>

**Answer: C**

- **A** ❌ Bucket by bucket; it doesn't scale.
- **B** ❌ Entity by entity; it doesn't scale.
- **C** ✅ It covers all member accounts, including future ones. (SCPs don't affect the management account.)
- **D** ❌ Tag policies standardize tags; they don't deny actions.

**Lesson.** "Whole organization, deny" = **SCP**.
</details>

### Q95 · Detect insecure templates without slowing anyone down

**Scenario.** Teams deploy CloudFormation through a central pipeline. Security wants to find out about templates that create non-standard resources (for example, unencrypted buckets) **before** deployment and without reviewing every change by hand.

**Question.** What is the MOST efficient solution?

- A. **CloudFormation Guard** rules run in the pipeline, with an SNS alert if they fail.
- B. Run `aws cloudformation validate-template` in the pipeline.
- C. Have security manually approve every template.
- D. A fleet of EC2 instances that processes the templates from an SQS queue.

<details><summary>Show answer</summary>

**Answer: A**

- **A** ✅ Policy-as-code in the pipeline (shift-left), automatic and with alerting.
- **B** ❌ It only validates syntax, not security rules.
- **C** ❌ It slows the teams down.
- **D** ❌ Unnecessary infrastructure.

**Lesson.** Validate IaC before deploying = **CloudFormation Guard** (or proactive controls with Hooks).
</details>

### Q96 · 🔥 No SSH open to the internet

**Scenario.** Security Hub (CSPM) is enabled in all accounts and Regions of the organization, with its standard controls. Today no SG rule opens port 22 to 0.0.0.0/0, and security wants an **automatic** mechanism that prevents that from changing.

**Question.** Which solution meets the requirement?

- A. An organization trail to CloudWatch Logs, with a metric filter, an alarm and an email to the team.
- B. An SCP that prevents creating SG rules with 0.0.0.0/0 on port 22.
- C. Network Firewall blocking all inbound traffic to port 22.
- D. An EventBridge rule on the Security Hub findings for the open SSH control, which invokes a Lambda that deletes the rule.

<details><summary>Show answer</summary>

**Answer: D**

**Constraints.** Alerting isn't enough, you have to act on the **configuration** (the rule), and you have to know what each service can actually do.

- **A** ❌ It only alerts; the rule stays in place.
- **B** ❌ The most attractive trap. **There's no condition key** that reads the port or CIDR of an SG rule. An SCP could only block all SG modifications.
- **C** ❌ It filters traffic, not configuration: the bad rule still exists, and it only sees traffic routed through the firewall.
- **D** ✅ Automatic and it takes advantage of what already exists. There's a window of seconds between creation and deletion, but it's the only option that acts on the rule and **can be implemented**.

**If the options were open (in layers):** an SCP that only allows a deployment role to modify SGs + pre-deployment validation with Guard or Hooks + Firewall Manager (*content audit*) for whatever slips through.

**Lesson.** "SCP that reads ports" = trap.
</details>

### Q97 · Only approved software on the instances

**Scenario.** In the development account, teams launch EC2 instances with unapproved software. Security wants them to be able to launch instances only from approved configurations, without giving them broad EC2 permissions.

**Question.** Which solution meets the requirement?

- A. Share a CloudFormation template with the approved AMIs.
- B. A **Service Catalog** portfolio with EC2 products based on approved AMIs, with developers given access only to the portfolio.
- C. An EventBridge rule on `RunInstances` that installs the approved software with Run Command.
- D. Deploy the AMIs from the management account with StackSets.

<details><summary>Show answer</summary>

**Answer: B**

- **A** ❌ Nothing prevents launching other AMIs.
- **B** ✅ Developers can only launch what's approved, and Service Catalog uses its own *launch role* to create the resources.
- **C** ❌ It acts after launch and doesn't remove what's unapproved.
- **D** ❌ It uses the management account and doesn't restrict anything.

**Lesson.** "Only approved products" = **Service Catalog**.
</details>

### Q98 · A data perimeter for the whole organization

**Scenario.** An insurance company wants to guarantee that its S3 buckets and KMS keys, in all member accounts, are only accessible by identities from **its** organization, even if some team mistakenly writes a bucket policy that allows an external account. AWS services acting on its behalf must keep working.

**Question.** Which solution meets the requirement?

- A. An SCP that denies access to S3 and KMS outside the organization.
- B. IAM Access Analyzer with a weekly review of findings.
- C. An **RCP** that denies S3 and KMS actions when `aws:PrincipalOrgID` isn't the organization's, with an exception for AWS service principals.
- D. Macie in all accounts.

<details><summary>Show answer</summary>

**Answer: C**

- **A** ❌ SCPs limit **your** principals; they don't control what an external principal does with your resources.
- **B** ❌ It detects, but doesn't prevent.
- **C** ✅ RCPs set the maximum of what **any** principal can do with the resources in your member accounts, even if the resource policy says otherwise. (They don't affect the management account or service-linked roles.)
- **D** ❌ Macie classifies data; it doesn't control access.

**Lesson.** Your principals → **SCP**. Your resources against anyone → **RCP**.
</details>

### Q99 · Baseline configurations that can't be turned off

**Scenario.** A company wants new instances across its whole organization to require IMDSv2, and nobody to be able to publicly share AMIs or EBS snapshots, in a way that the configuration holds even if AWS releases new APIs and without writing deny policies action by action.

**Question.** Which solution meets the requirement?

- A. Organizations **declarative policies** for EC2 (instance metadata, blocking public access to images and snapshots).
- B. SCPs that deny every API that allows sharing AMIs and snapshots.
- C. Config rules with automatic remediation.
- D. A daily Lambda that reviews and fixes the configurations.

<details><summary>Show answer</summary>

**Answer: A**

- **A** ✅ Declarative policies set the service configuration durably: it's enforced in the control plane and holds even when new APIs or features appear.
- **B** ❌ They have to be maintained action by action, and a new API could be left out.
- **C, D** ❌ They fix afterward; they don't prevent.

**Lesson.** Durable baseline configuration for EC2/VPC/EBS = **declarative policies**.
</details>

### Q100 · No root passwords in member accounts

**Scenario.** An organization with 200 member accounts wants to remove the root credentials from all of them so it doesn't have to safeguard them. One case worries it: a badly written bucket policy that denies access to everyone, which previously could only be fixed with root.

**Question.** Which solution meets the requirement?

- A. Store the root passwords in a safe with physical MFA and rotate them every year.
- B. An SCP that denies everything to the root user.
- C. Open a support case every time a bucket policy blocks access.
- D. Enable **centralized root access**, remove the root credentials from member accounts and, when needed, use `sts:AssumeRoot` with the `S3UnlockBucketPolicy` task from the management account or the IAM delegated admin.

<details><summary>Show answer</summary>

**Answer: D**

- **A** ❌ It keeps the credentials they want to eliminate.
- **B** ❌ It limits root, but doesn't solve how to fix the bucket policy.
- **C** ❌ Slow and dependent on others.
- **D** ✅ Centralized root lets you delete the credentials and perform one-off privileged tasks with short sessions, such as unlocking a bucket policy (or an SQS queue policy) that denies everyone.

**Lesson.** Root in member accounts = **centralized root access** + `sts:AssumeRoot`.
</details>

---

[⬅️ Previous domain](05-data-protection.md) · [Questions index](README.md)
