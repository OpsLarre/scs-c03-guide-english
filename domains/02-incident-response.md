# Domain 2 · Incident Response (14 %)

## Task 2.1 · Design and test a response plan

| Skill | In plain words | Key services |
|---|---|---|
| 2.1.1 | Response plans and runbooks | SSM **OpsCenter**, SageMaker AI notebooks |
| 2.1.2 | Prepare services for incidents (access, tooling, smaller blast radius) | **Shield Advanced** protections, response roles, forensic accounts |
| 2.1.3 | Test the plan's effectiveness | **AWS Fault Injection Service**, **AWS Resilience Hub** |
| 2.1.4 | Remediate incidents automatically | Systems Manager, **Automated Forensics Orchestrator for EC2**, Step Functions, **Application Recovery Controller**, Lambda |

## Task 2.2 · Respond to security events

| Skill | In plain words | Examples |
|---|---|---|
| 2.2.1 | Capture and store logs as forensic evidence | EBS snapshots, memory, logs in an immutable bucket |
| 2.2.2 | Search and correlate logs across services | CloudTrail Lake, Athena, Security Lake, Detective |
| 2.2.3 🆕 | **Validate findings** to measure scope and impact | Is it a false positive? What did it touch? |
| 2.2.4 | Contain, eradicate and recover | Network isolation, revoking credentials, restoring backups |
| 2.2.5 | Root cause analysis | Amazon Detective |

## ✅ What to know

**Response lifecycle:** prepare → detect and analyze → **contain** → eradicate → recover → lessons learned.

**Containment by resource type**

| Compromised resource | Containment | Key detail |
|---|---|---|
| **A role's temporary credentials** (EC2, Lambda) | IAM → Roles → **Revoke active sessions** | Adds `AWSRevokeOlderSessions`: Deny `*` if `aws:TokenIssueTime` is earlier than the date. It works even if the attacker uses the credentials **outside** AWS |
| **An IAM user's access key** | **Deactivate it** (creating another one isn't enough) | A user can have 2 active keys; the credential report shows `access_key_N_last_used_*` |
| **Identity Center user** | Disable access in Identity Center | Investigate with CloudTrail Lake (event data store) |
| **EC2 instance** | Isolation SG + EBS snapshot + memory + tagging | See *connection tracking* in [section 7](../reference/deep-concepts.md) |
| **The attacker's KMS key** | Disable it and schedule deletion (minimum **7 days**) | `mrk-` prefix = multi-Region: you must delete **the replicas** |

- **Correct order for credentials stolen from an instance:** 1) revoke sessions → 2) isolate the instance so new credentials can't be stolen → 3) preserve evidence → 4) investigate → 5) fix the cause (for example, enforce **IMDSv2**).
- **Typical automation:** GuardDuty → **EventBridge** → Lambda / SSM Automation / Step Functions. GuardDuty does **not** invoke Lambda directly, and Config does **not** generate threat events.
- **Security Hub custom actions (order):** 1) create the custom action (it generates an ARN) → 2) an EventBridge rule that listens for it and calls Lambda → 3) select the action on the findings. *Filter sets* are just console views.
- **Recovery:** RDS with automated backups allows **point-in-time restore** down to the second (you choose just before the attack); a snapshot means losing data.
- **DR from on-prem servers** with low RTO and continuous replication: **AWS Elastic Disaster Recovery**.
- **Dynamic permissions for the response team:** a role with the maximum permissions + a **session policy** per incident (intersection). A role with no permissions + session policy gives **zero** permissions.
- **DDoS preparation:** Shield Advanced + per-resource protections + Route 53 health checks + **SRT** (Shield Response Team) access + *proactive engagement*.

## 🧪 Practice scenarios

| Scenario | Solution | Why | Trap |
|---|---|---|---|
| An attacker downloads from S3 with temporary credentials stolen from EC2 | Revoke the role's sessions | Instantly invalidates those credentials | Isolating the instance (the credentials are already out); denying everyone (stops the business) |
| GuardDuty `InstanceCredentialExfiltration`: first step? | Revoke the instance profile's sessions | Cuts off the vector | SG, Inspector or SSM inventory |
| Access key published in a public repository | Deactivate the key + credential report | Stops its use and shows last use | Access Analyzer ("who used it"); GuardDuty doesn't block |
| Compromised Identity Center user; review 7 days across the org | Disable it in Identity Center + query the event data store | Native tools | Athena on S3 (more work) |
| Restore RDS to the moment before the attack | Point-in-time restore one minute earlier | Down-to-the-second granularity | The closest snapshot (data loss) |
| When isolating EC2, the attacker's SSH session stays alive | Add allow-all 0.0.0.0/0 inbound and outbound and then delete it | Makes the connection *untracked* and it gets cut | NACL (affects the whole subnet and the forensic work) |
| Automatically isolate instances mining cryptocurrency | EventBridge on `CryptoCurrency:EC2/*` → Lambda | Standard pattern | GuardDuty invoking Lambda; Config detecting mining |
| The attacker's KMS key is still usable after scheduling its deletion | Schedule deletion of **the replicas** in other Regions (7 days) | `mrk-` → the primary waits for the replicas | Using root or granting `kms:*` |
| Least privilege for simultaneous incidents | Broad policy on the role + session policy | Different permissions per session | Permissions boundary (fixed) |
| Encrypted forensic AMI: the instance starts and then terminates | Grant `kms:Decrypt` to the federated role in the key policy | EBS decrypts on behalf of whoever launches it | `ec2:StartInstances` or `kms:DescribeKey` |
| DR for on-prem servers, RTO < 1 h and automated | AWS Elastic Disaster Recovery | Continuous block-level replication | "Direct" AWS Backup |


> 📝 **Practice this domain:** [Q21–Q34](../questions/02-incident-response.md)

---

[⬅️ Back to index](../README.md)
