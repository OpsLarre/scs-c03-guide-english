# Domain 2 · Incident Response (Q21 – Q34)

> Original scenarios written to practice concepts. They are not real exam questions.
> 🔥 = hard case: the answer includes the full analysis using the 6-step method.

---

### Q21 · 🔥 Mass downloads with stolen credentials

**Scenario.** A network of clinics stores medical records in S3, several hundred TB. GuardDuty raises `Exfiltration:S3/AnomalousBehavior`: someone is using **temporary** credentials from an EC2 instance's role (with `s3:GetObject` on the bucket) and is already downloading. The patch for the vulnerable application will take about 4 hours, and the clinic's other applications read the same bucket.

**Question.** Which action stops the attacker immediately with the least business impact?

- A. Move the EC2 instance to a security group with no rules.
- B. Revoke the active sessions of the instance profile's role.
- C. Add a bucket policy that denies `s3:GetObject` to everyone for 4 hours.
- D. Enable Object Lock on the objects Macie flags as sensitive.

<details><summary>Show answer</summary>

**Answer: B**

**Need.** Cut off, **right now**, the use of credentials that have left the instance.

**Constraints.** Immediate, targeted at the real vector (the credentials) and without stopping legitimate applications.

- **A** ❌ It's good forensic practice, but the attacker has already taken the credentials and is using them from their own machine. Also, an SG doesn't cut connections that are already tracked.
- **B** ✅ *Revoke active sessions* adds the `AWSRevokeOlderSessions` policy: a Deny on everything if `aws:TokenIssueTime` is earlier than that moment. The stolen credentials stop working instantly, **wherever they are**. The legitimate instance gets new credentials on its own.
- **C** ❌ It stops the attacker, but also all of the clinic's applications for 4 hours. If there's an action targeted at the exact vector, that's the expected one.
- **D** ❌ Object Lock prevents deleting or overwriting, **not reading**.

**Arguments that don't hold up**
- *"The attacker has the credentials cached"*: revocation **denies** requests signed with that token; caching doesn't matter.
- *"They'll just assume the role again"*: they can't call `AssumeRole` on an instance role. They could steal new credentials from the instance, though, which is why the next step is to isolate it.

**Lesson.** Order: **revoke → isolate → preserve evidence → investigate → fix (IMDSv2)**.
</details>

### Q22 · The instance's credentials are being used from another country

**Scenario.** GuardDuty reports `UnauthorizedAccess:IAMUser/InstanceCredentialExfiltration.OutsideAWS` for the EC2 instance that serves a travel agency's customer portal.

**Question.** What is the first step to deny access to whoever is using them?

- A. Install the Inspector agent and look for CVEs on the instance.
- B. Delete the SG rules that allow traffic from 0.0.0.0/0.
- C. Revoke in IAM the active sessions of the role associated with the instance profile.
- D. Generate a software inventory with Systems Manager.

<details><summary>Show answer</summary>

**Answer: C**

- **A, D** ❌ They help investigate later, not contain.
- **B** ❌ It doesn't affect credentials that are already outside AWS.
- **C** ✅ It invalidates the stolen credentials no matter where they're used from.

**Lesson.** Leaked instance credentials → first **revoke sessions**.
</details>

### Q23 · 🔥 Access keys pushed to a public repository (choose 2)

**Scenario.** An intern pushed a script to a public repository containing the access key and secret key of an IAM user that has access to internal data. Security needs to (1) find out whether anyone actually used those keys and (2) prevent them from being used.

**Question.** Which two actions meet the requirement?

- A. Create a new access key for the user.
- B. Deactivate the exposed access key.
- C. Use IAM Access Analyzer to find out who used the key.
- D. Generate the IAM credential report and review the key's last use.
- E. Create a GuardDuty rule that blocks that key.

<details><summary>Show answer</summary>

**Answer: B and D**

**Need.** One action that **detects** and another that **contains**.

- **A** ❌ A user can have **two** active keys: the leaked one keeps working.
- **B** ✅ Every call signed with it is rejected instantly. Deactivating it (instead of deleting it) preserves it for the investigation.
- **C** ❌ Access Analyzer detects external access and unused access, and validates policies. It doesn't reconstruct who used a key (that's CloudTrail).
- **D** ✅ The credential report includes `access_key_1_last_used_date`, `_region` and `_service`, which measure **API** usage (console sign-in is a different column, `password_last_used`). It only stores the last use, but that's enough to know whether there was use after the key was published.
- **E** ❌ GuardDuty detects; it **doesn't block**.

**Common objection.** *"The credential report only shows the last login."* No: it has separate columns for the password and for each access key.

**Lesson.** Contain = **deactivate**. Detect = credential report (quick) and CloudTrail (detail).
</details>

### Q24 · A compromised Identity Center account

**Scenario.** A company uses IAM Identity Center for all its accounts, has an organization trail to S3 and an organization-level CloudTrail Lake **event data store**. Its response plan requires immediately blocking a compromised user in all accounts and gathering everything they did in the last 7 days.

**Question.** Which solution meets the requirement?

- A. Disable the user in Identity Center and query the CloudTrail Lake event data store with SQL.
- B. Delete the IAM user with that name in the management account and query the bucket with Athena.
- C. Remove their permission sets and look for their activity in Security Hub.
- D. Rotate the organization's KMS keys and query the bucket with Logs Insights.

<details><summary>Show answer</summary>

**Answer: A**

- **A** ✅ The user lives in Identity Center, so that's where you block them, and CloudTrail Lake lets you query the whole organization's activity with SQL without setting anything up.
- **B** ❌ That user isn't an IAM user in the management account. Athena works, but it requires creating tables.
- **C** ❌ Security Hub doesn't query CloudTrail activity.
- **D** ❌ Unrelated, and Logs Insights doesn't query S3.

**Nuance.** Disabling the user prevents new sign-ins. Sessions already issued in the accounts last until they expire, so in a real incident you also revoke the sessions of the roles Identity Center created.

**Lesson.** Identity Center user → block them in **Identity Center**.
</details>

### Q25 · Going back to the minute before the attack

**Scenario.** Ransomware started encrypting records in an Aurora MySQL database 3 days ago, at 22:40. The cluster has automated backups with 10-day retention and a manual snapshot from a week ago.

**Question.** How do you recover the last good version with the least data loss?

- A. Restore the manual snapshot from a week ago.
- B. Do a point-in-time restore to 10 days ago.
- C. Do a point-in-time restore to 3 days ago, at 22:39.
- D. Restore the automated snapshot closest to that time.

<details><summary>Show answer</summary>

**Answer: C**

- **A, D** ❌ A snapshot means losing everything after it.
- **B** ❌ It loses days of valid data.
- **C** ✅ With automated backups, point-in-time restore lets you choose the exact moment, within the retention period.

**Lesson.** Going back to "just before" = **point-in-time restore**.
</details>

### Q26 · 🔥 The SSH session that survives isolation

**Scenario.** In a drill, an engineer opens an SSH session to an EC2 instance (simulating the attacker). Then they delete all the rules in that instance's SG and leave only SSH from the forensic team's IP. The SSH session stays alive, although a new ping no longer gets a response. Each instance has **its own SG**, and there are many other instances in the subnet.

**Question.** How do you also cut the connection that's already open without affecting other instances or the forensic team?

- A. Remove the port 22 rule and give forensic access through Session Manager.
- B. A NACL on the subnet that denies all inbound and outbound traffic.
- C. An SSM document that enables a host firewall inside the instance.
- D. Add rules to the instance's SG that allow all inbound and outbound traffic with 0.0.0.0/0 and delete them immediately.

<details><summary>Show answer</summary>

**Answer: D**

**Elements.** A dedicated SG per instance, a shared subnet, mandatory forensic access and **connection tracking** (SGs are stateful, and a tracked connection survives when you delete the rule that allowed it).

- **A** ❌ It's a good idea for forensics, but it doesn't cut the SSH session that's already tracked.
- **B** ❌ A NACL does cut existing connections (it's stateless), but it affects the **whole** subnet and also blocks the forensic team.
- **C** ❌ The control lives inside a compromised instance, where the attacker could remove it.
- **D** ✅ If everything is allowed in both directions from and to 0.0.0.0/0, AWS **stops tracking** those flows. An untracked flow is cut as soon as the rule is removed. Only that instance's SG is touched. *Nuance:* it works with active connections; with idle connections it may not be immediate.

**Lesson.** Tracked = survives. Untracked = dies when the rule is removed.
</details>

### Q27 · Automatically isolate any instance that mines

**Scenario.** A company has a `quarantine` SG with no outbound rules and a Lambda that moves an instance to that SG. GuardDuty and Config are enabled in all Regions.

**Question.** How do you make the Lambda run on GuardDuty mining findings?

- A. An EventBridge rule with a pattern for GuardDuty `CryptoCurrency:EC2/*` findings and the Lambda as the target.
- B. Configure the Lambda in GuardDuty as the destination for its findings.
- C. A Config rule that detects the `CryptoCurrency:EC2/*` "change".
- D. An EventBridge rule that listens to Config when it detects mining.

<details><summary>Show answer</summary>

**Answer: A**

- **A** ✅ GuardDuty publishes its findings to EventBridge, and EventBridge invokes the Lambda.
- **B** ❌ GuardDuty doesn't invoke Lambdas directly.
- **C, D** ❌ Config evaluates configurations; it doesn't detect threats.

**Lesson.** **GuardDuty → EventBridge → Lambda/SSM**.
</details>

### Q28 · 🔥 Ordering: a button to isolate from Security Hub

**Scenario.** There's already a Lambda that isolates an EC2 instance. The analysts want to trigger it from the Security Hub console (the *custom actions* feature is in Security Hub CSPM) on EC2 findings.

**Question.** Select and order **3** steps:

- Create a *filter set* and apply it to the EventBridge rule.
- Create a custom action in Security Hub.
- Create an EventBridge rule whose pattern includes the custom action's ARN and that invokes the Lambda.
- Select the EC2 findings and choose the custom action.

<details><summary>Show answer</summary>

**Answer:** 1) Create the custom action → 2) Create the EventBridge rule → 3) Select the findings and run the action.

- **Filter set** ❌ It only filters the console view. It doesn't apply to EventBridge.
- The rule needs the **ARN** generated when the custom action is created, and you can't use the action before the rule that connects it exists.

**Lesson.** **Create → connect → use.**
</details>

### Q29 · 🔥 The attacker's key that won't fully die

**Scenario.** After containing an attack across several Regions, there's still a KMS key created by the attacker, with a `kms:*` key policy. Yesterday its deletion was scheduled with a 7-day waiting period, but today it shows up in the `PendingReplicaDeletion` state and the attacker keeps encrypting with its ID. The ID starts with `mrk-`.

**Question.** What should be done to delete it as soon as possible?

- A. Sign in as root and repeat the deletion.
- B. Grant yourself `kms:*` and repeat the deletion.
- C. Disable the key and schedule the deletion with 30 days.
- D. Locate the Regions where replicas of that key exist and schedule their deletion with 7 days.

<details><summary>Show answer</summary>

**Answer: D**

**Elements.** `mrk-` = **multi-Region** key. The attack spanned several Regions. The key policy already allows everything.

- **A, B** ❌ It isn't a permissions problem.
- **C** ❌ 30 days is the maximum, and disabling the primary does **not** disable its replicas.
- **D** ✅ The primary stays in `PendingReplicaDeletion` until its replicas are deleted, and those remain active and usable. `describe-key` shows `MultiRegionConfiguration` with the replicas' Regions.

**Lesson.** Read the ID: **`mrk-`** changes the answer.
</details>

### Q30 · 🔥 Different permissions for simultaneous incidents

**Scenario.** The response team uses a cross-account role through STS. The same person can be handling an S3 incident and an EC2 incident at the same time, and the policy requires each session to have only the permissions for its own incident.

**Question.** Which solution meets the requirement?

- A. A role with no permissions and a session policy with each incident's permissions.
- B. A role with all the response permissions and a permissions boundary adjusted according to the incident.
- C. A role with all the response permissions and a different **session policy** on each `AssumeRole`.
- D. A Lambda per incident that creates a temporary role with its own boundary.

<details><summary>Show answer</summary>

**Answer: C**

**Constraints.** The mechanism must be **per session**, not per role.

- **A** ❌ Session policies **don't grant**: the intersection with "nothing" is nothing.
- **B** ❌ The boundary is **fixed** for the role: changing it affects all sessions at once.
- **C** ✅ The effective permission is the **intersection** of the role's policy and the session policy. Each session carries its own, so sessions with different permissions can coexist.
- **D** ❌ Complex, creates roles on the fly and adds nothing.

**Lesson.** Session policy = **per session**. Boundary = **per entity**. Neither grants.
</details>

### Q31 · 🔥 The forensic instance that starts and shuts down

**Scenario.** EC2 Image Builder generates a forensic AMI whose snapshots are encrypted with a customer managed KMS key. An analyst signs in with a **federated role** in the same account, launches the AMI and the instance goes to `terminated` seconds later, with `Client.InternalError`.

**Question.** What allows the instance to start?

- A. Allow `ec2:StartInstances` for the federated role.
- B. Allow the federated role to use the key in the key policy (`kms:Decrypt`, `kms:CreateGrant` and related).
- C. Allow `kms:DescribeKey` for the federated role.
- D. Allow `ec2:DescribeImages` for the federated role.

<details><summary>Show answer</summary>

**Answer: B**

**Why it happens.** EBS creates the volume from the encrypted snapshot and calls KMS **on behalf of whoever launched the instance**. If that role can't use the key, the root volume can't be decrypted and the instance terminates. Image Builder worked because it uses its own role.

- **A** ❌ `StartInstances` is for stopped instances. Launching uses `RunInstances`, which already works.
- **B** ✅ It addresses the cause.
- **C** ❌ It allows reading the key's metadata, not using it.
- **D** ❌ It only allows viewing AMIs.

**Lesson.** "Starts and then terminates" = the volume's **KMS permissions**.
</details>

### Q32 · Disaster recovery for physical servers

**Scenario.** A manufacturer has physical and virtual servers at its plant. It needs a DR plan on AWS with an RTO under one hour, continuous replication, low costs while there's no disaster and automated recovery.

**Question.** Which solution meets the requirement?

- A. AWS Elastic Disaster Recovery with replication agents on the servers.
- B. AWS Backup "replicating" the physical servers directly.
- C. Daily snapshots exported as AMIs to S3.
- D. Direct Connect with a Lambda that launches instances from generic AMIs.

<details><summary>Show answer</summary>

**Answer: A**

- **A** ✅ Continuous block-level replication to a low-cost staging area, with automated launch in minutes.
- **B** ❌ AWS Backup doesn't replicate on-prem physical servers that way.
- **C** ❌ It isn't continuous; the RPO would be one day.
- **D** ❌ It doesn't replicate data; it's a homemade solution.

**Lesson.** DR for on-prem servers with low RTO = **Elastic Disaster Recovery**.
</details>

### Q33 · Prove the runbook actually works

**Scenario.** An SRE team wrote a runbook: if a web tier instance goes down, a CloudWatch alarm triggers an SSM automation that replaces it. They want to periodically verify, in a production-like environment, that the alarm and the runbook respond, with a way to **stop the test** if something goes wrong.

**Question.** Which solution meets the requirement?

- A. AWS Resilience Hub, which injects faults on its own during the assessment.
- B. An **AWS Fault Injection Service** experiment template that stops instances, with a CloudWatch alarm as the *stop condition*.
- C. A script that terminates random instances in production.
- D. VPC Reachability Analyzer against the web tier.

<details><summary>Show answer</summary>

**Answer: B**

- **A** ❌ Resilience Hub assesses the application against RTO and RPO targets and recommends improvements and tests. Fault injection is run by FIS.
- **B** ✅ FIS runs controlled experiments (stopping instances, injecting latency, etc.) and stops them if the alarm defined as the *stop condition* fires.
- **C** ❌ No control and no stop conditions.
- **D** ❌ It analyzes network connectivity. It doesn't test responses.

**Lesson.** Testing the plan with real, controlled faults = **FIS**.
</details>

### Q34 · Preserve the evidence before touching anything (choose 2)

**Scenario.** It's been confirmed that an EC2 instance is compromised. Legal asks to preserve the evidence in a way that can't be altered, for possible legal action. The team has a separate forensic account.

**Question.** Which two actions are correct?

- A. Stop the instance and then capture its memory.
- B. Capture the memory with the instance running and take snapshots of its EBS volumes.
- C. Terminate the instance and create an AMI from it.
- D. Copy the evidence to a bucket in the forensic account with Object Lock in compliance mode.
- E. Store the evidence in a bucket in the same account, with versioning.

<details><summary>Show answer</summary>

**Answer: B and D**

- **A** ❌ When the instance stops, the memory is lost.
- **B** ✅ Volatile data first (memory) and then the disks (EBS snapshots).
- **C** ❌ Terminating the instance destroys evidence, including memory.
- **D** ✅ A separate account reduces the risk of the attacker reaching the evidence, and Object Lock compliance prevents modifying or deleting it during retention.
- **E** ❌ The same account may be compromised, and versioning doesn't prevent deletion.

**Lesson.** Volatile first, and evidence **immutable and outside** the affected account.
</details>

---

[⬅️ Previous domain](01-detection.md) · [Questions index](README.md) · [Next domain ➡️](03-infrastructure-security.md)
