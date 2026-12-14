# Domain 6 · Security Foundations and Governance (14 %)

## Task 6.1 · Deploy and manage accounts centrally

| Skill | In plain words | Examples |
|---|---|---|
| 6.1.1 | Configure AWS Organizations | OUs, accounts, policies |
| 6.1.2 | **Control Tower** in new and existing environments | Optional and custom controls |
| 6.1.3 | Organization policies | **SCPs**, **RCPs**, **AI services opt-out**, **declarative policies** |
| 6.1.4 | Manage security services centrally | **Delegated administrator** accounts |
| 6.1.5 | Root user credentials | **Centralized root access** for member accounts, MFA, *break-glass* procedures |

## Task 6.2 · Secure and consistent deployment

| Skill | In plain words | Examples |
|---|---|---|
| 6.2.1 | IaC across accounts | **StackSets**, third-party IaC, **CloudFormation Guard**, **cfn-lint** |
| 6.2.2 | Tags to organize resources | By department, cost center or environment |
| 6.2.3 | Policies from a central source | **Firewall Manager** |
| 6.2.4 | Share resources across accounts | **Service Catalog**, **RAM** |

## Task 6.3 · Evaluate compliance

| Skill | In plain words | Examples |
|---|---|---|
| 6.3.1 | Detect, remediate and notify about non-compliance | AWS Config (aggregator + remediation), Security Hub |
| 6.3.2 | Gather audit evidence | **Audit Manager**, **Artifact** |
| 6.3.3 | Evaluate the architecture against best practices | **Well-Architected Tool** |

## ✅ What to know

**AWS Organizations policies**

| Policy | What it controls | Example |
|---|---|---|
| **SCP** | **Maximum** permissions for the principals in **your** accounts (including the root user of member accounts, but **not** the management account) | Deny `s3:DeleteBucket` across the org; deny Regions |
| **RCP** | **Maximum permissions on your resources**, for **any** principal (even external) | Data perimeter: only identities from my org can access my buckets |
| **Declarative policies** | Baseline service configuration (EC2, VPC, EBS) that persists even when new APIs come out | Block public access to AMIs and snapshots, require IMDSv2 |
| **Tag policies** | Standardize tag keys and values | `CostCenter` with allowed values |
| **AI services opt-out** | Keep AWS from using your content to improve AI services | Opt-out at the organization level |
| **Backup policies** | Centralized AWS Backup plans | — |

- **SCPs can't read the content** of a request (for example, the port or CIDR of an SG rule). They only evaluate actions, resources and available *condition keys*.
- **Tag policies:**
  - By default they **only report**.
  - With `enforced_for` they **block non-compliant values**, but they **don't require the tag to exist**. For that: an **SCP with a `Null` condition** on `aws:RequestTag/<key>`.
  - With `report_required_tag_for` they validate IaC deployments.

**Control Tower: control types**

| Type | Implementation | When |
|---|---|---|
| Preventive | SCP / RCP | Prevents the action |
| Detective | AWS Config rules | Detects afterward |
| **Proactive** | **CloudFormation Hooks** | Blocks the deployment **before** the resource is created |

There are mandatory, strongly recommended and optional (*elective*) controls. Account Factory creates accounts with the baseline applied.

**Delegated administrators**

- Use a **security account** as the delegated admin for GuardDuty, Security Hub, Macie, Config, Inspector, Detective, Firewall Manager, etc. Minimize use of the management account.
- Pay attention to **which service** each account is the delegated admin for. For example, being the delegated admin for Config does **not** let you use StackSets at the organization level.

**🆕 Centralized root (6.1.5)**

- The management account (or a delegated admin) can **remove the root credentials** of member accounts and perform one-off privileged tasks with `sts:AssumeRoot`, for example unlocking a bucket policy that denies everyone.
- *Break-glass:* documented emergency access, with MFA and monitored.

**AWS Config: what each piece is for**

| Need | Piece |
|---|---|
| A collection of rules deployable across the organization | **Conformance pack** |
| Centralize data from multiple accounts and Regions | **Aggregator** |
| Evaluate actual vs desired configuration | **Config rules** |
| Fix automatically | Config + **SSM Automation** |
| Notify about changes or violations | Config + **EventBridge / User Notifications** |

- **Organization conformance packs:** from the management account **or the Config delegated admin**. They apply to new accounts.
- To **enable Config** in new accounts: **service-managed StackSets** with automatic deployment (from the management account or the StackSets delegated admin).

**Secure deployment**

- **CloudFormation Guard:** *policy-as-code* rules that validate templates **in the pipeline**, before deployment (shift-left).
- **cfn-lint:** validates template syntax and best practices.
- **Service Catalog:** a portfolio of **approved** products; users can only launch what's in the catalog.
- **Firewall Manager:** central policies for WAF, Shield Advanced, security groups (common, content audit, usage audit), Network Firewall, DNS Firewall and third-party firewalls. Includes **future** resources.

**Auditing**

- **Audit Manager:** collects continuous evidence and maps controls to compliance frameworks (PCI, HIPAA, SOC 2…).
- **Artifact:** download **AWS compliance reports** (SOC, ISO) and manage agreements (BAA).
- **Well-Architected Tool:** review the workload against the security pillar.

## 🧪 Practice scenarios

| Scenario | Solution | Why | Trap |
|---|---|---|---|
| Match Config solutions (collection, centralize, evaluate, remediate, notify) | Packs · Aggregator · Rules · SSM · User Notifications | One function each | Believing rules fix things |
| Common rules in current and future accounts + enable Config | Conformance pack from the **Config delegated admin** + StackSets from **management** | Each account, with the right role | Using the management account for everything |
| Remediate non-compliant buckets, current and future | Org-scope aggregator + remediating Lambda | "Future" requires org scope | Aggregator limited to current accounts |
| Required tag with approved values, no disallowed changes | Tag policy with enforcement + SCP `Null` | Valid value + presence | Tag policy without enforcement; a Lambda "blocking" |
| Prevent bucket deletion across the org | SCP | The most scalable | Permissions boundary |
| Flag non-compliant templates without slowing developers down | CloudFormation Guard in the pipeline + SNS | Pre-deployment validation | `validate-template` (syntax only) |
| Prevent `0.0.0.0/0:22` SG rules automatically | Security Hub → EventBridge → Lambda that deletes the rule (or Config + remediation / Firewall Manager) | Acts on the configuration | An SCP "that reads the port"; Network Firewall |
| Developers launch EC2 with unapproved software | Service Catalog portfolio | Approved products only | Run Command after launch |


> 📝 **Practice this domain:** [Q90–Q100](../questions/06-security-foundations-and-governance.md)

---

[⬅️ Back to index](../README.md)
