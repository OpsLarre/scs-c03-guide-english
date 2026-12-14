# Domain 1 · Detection (Q1 – Q20)

> Original scenarios written to practice concepts. They are not real exam questions.
> Method: **scenario → need → elements → constraints → options from A to the last one**. Only then open the answer.

---

### Q1 · The test domain GuardDuty never saw

**Scenario.** A pharmacy chain has GuardDuty enabled in all its accounts, with a security account as the delegated admin. To validate the alerts, the team launches an EC2 instance in a lab VPC and queries one of the test domains documented by GuardDuty several times. Two days go by and no DNS finding appears. That VPC has a *DHCP options set* that points to the corporate DNS servers, which it reaches over VPN.

**Question.** What is the most likely cause?

- A. GuardDuty only analyzes DNS if Runtime Monitoring is enabled on the instance.
- B. Route 53 Resolver query logging must be enabled for GuardDuty to receive the queries.
- C. The queries don't go through the VPC's Route 53 Resolver, so GuardDuty doesn't see them.
- D. DNS findings take up to 72 hours to be published to the delegated admin.

<details><summary>Show answer</summary>

**Answer: C**

- **A** ❌ Runtime Monitoring adds operating system visibility, but DNS analysis is a foundational GuardDuty data source.
- **B** ❌ GuardDuty consumes the DNS logs on its own. You don't need to enable query logging.
- **C** ✅ GuardDuty only sees the queries resolved by the **Route 53 Resolver** (AmazonProvidedDNS). With custom DNS via DHCP options, those queries never reach its data source.
- **D** ❌ There's no such delay. The problem is the data source, not timing.

**Lesson.** Custom DNS? GuardDuty is blind to DNS.
</details>

### Q2 · Let someone know when a DDoS starts

**Scenario.** A digital media company protects its CloudFront distribution and its Route 53 zone with Shield Advanced. It also uses GuardDuty, Inspector and Firewall Manager. The on-call team wants to get a notification when a DDoS is detected against those resources.

**Question.** Which solution meets the requirement?

- A. A CloudWatch alarm on the Shield Advanced `DDoSDetected` metric, with notification through SNS.
- B. An EventBridge rule on GuardDuty `Backdoor:EC2/DenialOfService` findings.
- C. Firewall Manager compliance notifications.
- D. Inspector network reachability findings.

<details><summary>Show answer</summary>

**Answer: A**

- **A** ✅ Shield Advanced publishes CloudWatch metrics, such as `DDoSDetected`, for each protected resource. An alarm on that metric plus SNS is the native pattern.
- **B** ❌ That finding indicates that **your** instance is taking part in an outbound DoS, not that you're under attack.
- **C** ❌ Firewall Manager alerts when a resource doesn't comply with a policy, not when there's an attack.
- **D** ❌ Inspector evaluates exposure and vulnerabilities, not attacks in progress.

**Lesson.** Detect DDoS = **Shield Advanced** metrics.
</details>

### Q3 · I only care how it ended up at the end of the day

**Scenario.** During deployments, a pipeline modifies the security groups of a test environment dozens of times a day. The compliance team only needs to know the **resulting state** of each resource once a day and evaluate it against its rules, paying as little as possible for recording.

**Question.** Which solution meets this with the LEAST operational effort?

- A. Query CloudTrail Lake for the last `AuthorizeSecurityGroupIngress` event of each group.
- B. AWS Config with a **daily** recording frequency for that resource type, plus Config rules.
- C. A CloudWatch Logs metric filter that stores the last change of each group.
- D. AWS Cloud Map with a daily configuration report.

<details><summary>Show answer</summary>

**Answer: B**

- **A** ❌ CloudTrail stores **events**: you'd have to rebuild the state from many changes.
- **B** ✅ Config records the resource's **state**. With periodic (daily) recording it keeps only the most recent configuration if there were changes, which makes recording cheaper, and Config rules evaluate that state.
- **C** ❌ A metric filter counts matches. It doesn't store configurations.
- **D** ❌ Cloud Map is service discovery. It's a distractor.

**Lesson.** State and compliance = **Config**. Events = CloudTrail.
</details>

### Q4 · The trail that was born in a single Region

**Scenario.** Years ago, a video game startup created its trail with `aws cloudtrail create-trail` in us-east-1. It now also operates in sa-east-1, and no events from that Region show up in the bucket.

**Question.** What should be done with the LEAST effort and without doubling costs?

- A. Create a second trail in sa-east-1 that delivers to the same bucket.
- B. Create a CloudTrail Lake event data store just for sa-east-1.
- C. Enable bucket replication to sa-east-1.
- D. Run `update-trail --is-multi-region-trail` on the existing trail.

<details><summary>Show answer</summary>

**Answer: D**

- **A** ❌ It works, but it's two trails to maintain, and every new Region would require another one.
- **B** ❌ It adds another product and another cost for something solved with one change.
- **C** ❌ Replicating the bucket doesn't capture API calls from another Region.
- **D** ✅ Trails created via the CLI or API are single-Region by default. A single change makes them multi-Region, with the same bucket and no duplicates.

**Lesson.** Fix **the same** trail; don't create another one.
</details>

### Q5 · Coverage for accounts that don't exist yet

**Scenario.** A holding company with 40 accounts in AWS Organizations frequently acquires companies, and their accounts join the organization. Audit requires that **every** account, current or future, deliver CloudTrail to the bucket in the log account.

**Question.** What should the security team do?

- A. A `cloudtrail-enabled` Config rule in each account.
- B. An SCP that denies `cloudtrail:StopLogging` and `cloudtrail:DeleteTrail`.
- C. An organization trail created from the management account or the CloudTrail delegated admin.
- D. A Lambda in each account that creates a trail if it doesn't find one.

<details><summary>Show answer</summary>

**Answer: C**

- **A** ❌ It detects the problem, but doesn't create the trail.
- **B** ❌ It protects trails that already exist. It doesn't create one where it's missing.
- **C** ✅ An **organization trail** applies to all member accounts, including those that join later, and members can't modify it.
- **D** ❌ Code and maintenance per account, and it arrives late.

**Lesson.** "All accounts, including future ones" = **organization trail**.
</details>

### Q6 · If someone turns CloudTrail off, bring it back automatically

**Scenario.** A bank found that an administrator stopped logging on a trail in one Region "to test something". They want logging to be re-enabled automatically, without custom code, if it happens again in any Region.

**Question.** What is the MOST efficient solution?

- A. A managed Config rule that checks CloudTrail, with automatic remediation through an SSM Automation runbook that re-enables it.
- B. An EventBridge rule on the `StartLogging` event that invokes a Lambda that calls `StartLogging`.
- C. A CloudWatch alarm with "event source" `cloudtrail.amazonaws.com` and event name `StopLogging`.
- D. Check the Trusted Advisor logging check every day.

<details><summary>Show answer</summary>

**Answer: A**

- **A** ✅ Detection plus native remediation with a managed runbook, without writing code.
- **B** ❌ It listens for the wrong event: the one that matters is `StopLogging`. It also involves custom code.
- **C** ❌ A CloudWatch alarm isn't configured with an event source and name; that's EventBridge.
- **D** ❌ Checking isn't remediating, and it's manual.

**Lesson.** "Fix itself, without code" = **Config + SSM remediation**.
</details>

### Q7 · Who downloaded each contract

**Scenario.** The legal department stores contracts in a bucket. In a dispute, it needs to know which identity downloaded each object, from which IP and at what time, in JSON format and with only a few minutes of delay, to send it to its SIEM.

**Question.** Which solution meets the requirement?

- A. S3 server access logs.
- B. Macie with a daily job on the bucket.
- C. CloudTrail **data events** for S3 on that bucket.
- D. A Config rule that records access to the objects.

<details><summary>Show answer</summary>

**Answer: C**

- **A** ❌ They arrive with a delay (*best effort*) and in plain text, not structured JSON.
- **B** ❌ Macie classifies sensitive data. It doesn't audit access.
- **C** ✅ Data events record each `GetObject` with identity, IP and time, in JSON. They aren't enabled by default: only management events are recorded by default.
- **D** ❌ Config records configuration, not reads.

**Lesson.** Who read or wrote objects = **data events**.
</details>

### Q8 · Which IPs get 4xx errors on the API (choose 2)

**Scenario.** A product team has a REST API on API Gateway. It wants to run ad hoc queries such as "which IPs and which routes got the most 4xx errors this week", without writing parsers and with the LEAST effort.

**Question.** Which two steps meet the requirement?

- A. Enable access logging on the stage to CloudWatch Logs.
- B. Create a CloudTrail trail filtered by `sourceIPAddress`.
- C. Enable detailed CloudWatch metrics on the stage.
- D. Query the logs with CloudWatch Logs Insights.
- E. Enable X-Ray and look for the IPs in the service map.

<details><summary>Show answer</summary>

**Answer: A and D**

- **A** ✅ The access log records each request (IP, route, status, latency) in the format you define.
- **B** ❌ CloudTrail records API management (control plane), not client calls.
- **C** ❌ Metrics are aggregated: they don't give per-IP detail.
- **D** ✅ Logs Insights discovers the fields and allows queries without parsing.
- **E** ❌ X-Ray is for traces and latencies, not ad hoc access queries.

**Lesson.** API Gateway: access logs + **Logs Insights**.
</details>

### Q9 · A bot dashboard for the checkout

**Scenario.** A retailer is getting bot attempts against its checkout, which sits behind an ALB. The threat intelligence team has a list of suspicious IPs and wants a dashboard that cross-references that list with the ALB access logs.

**Question.** Which solution meets the requirement?

- A. Send the ALB access logs directly to CloudWatch Logs and use Logs Insights.
- B. Send the ALB access logs to S3, query them with Athena and visualize them with QuickSight.
- C. Send the ALB access logs directly to OpenSearch Service.
- D. Send the ALB access logs to Kinesis Data Streams and from there to Redshift.

<details><summary>Show answer</summary>

**Answer: B**

- **A, C, D** ❌ The ALB delivers its access logs **only to S3**. None of those destinations is direct.
- **B** ✅ Native destination, SQL to cross-reference with the IP list and visualization on top.

**Lesson.** ALB/NLB logs → **S3** (and Athena on top).
</details>

### Q10 · Analyze layer 7 attacks without overspending

**Scenario.** An insurance company has AWS WAF on its public API and wants to investigate layer 7 attack patterns over months of logs, with fast and cheap SQL queries.

**Question.** Which solution meets the requirement?

- A. Send the WAF logs to S3 and query them with Athena using *partition projection*.
- B. Query the WAF logs in the CloudTrail event history.
- C. Create CloudWatch alarms on the WAF metrics, without queries.
- D. Send the WAF logs to CloudTrail Lake and query them with SQL.

<details><summary>Show answer</summary>

**Answer: A**

- **A** ✅ S3 is a native destination for WAF logs, and *partition projection* makes Athena read only the partitions it needs: faster and cheaper.
- **B, D** ❌ WAF doesn't record traffic in CloudTrail. CloudTrail would only see calls to the WAF API (for example, changing a web ACL).
- **C** ❌ Metrics don't let you analyze patterns in detail.

**Lesson.** WAF logs → CloudWatch Logs, S3 or Firehose. **Never CloudTrail.**
</details>

### Q11 · Anomalies in EKS logs

**Scenario.** A payments platform on EKS wants to automatically detect anomalous behavior in its application logs (for example, an unusual spike in authentication errors), in near real time, and alert the security team.

**Question.** Which solution meets the requirement?

- A. Export the logs to S3 every hour and review them with Athena.
- B. Enable Container Insights and a high-CPU alarm.
- C. Use Amazon Detective on the application logs.
- D. Send the logs to CloudWatch Logs, create a metric filter and an alarm with an **anomaly detection** threshold that notifies through SNS.

<details><summary>Show answer</summary>

**Answer: D**

- **A** ❌ It isn't near real time and doesn't detect anomalies on its own.
- **B** ❌ CPU doesn't reflect authentication errors.
- **C** ❌ Detective investigates security findings, not application logs.
- **D** ✅ The metric filter turns the pattern into a metric, and the alarm with anomaly detection learns the normal band and alerts when it goes outside it.

**Lesson.** Anomalies in logs = metric filter + alarm with **anomaly detection**.
</details>

### Q12 · A security data lake for the whole organization

**Scenario.** An organization with 60 accounts wants to centralize CloudTrail, VPC Flow Logs and Route 53 Resolver query logs from all accounts in a standard format, be able to query them with SQL after an incident and give access to its third-party SIEM, with the least integration work.

**Question.** Which solution meets the requirement?

- A. Send everything to CloudWatch Logs and "query" it with subscription filters.
- B. Amazon Security Lake with a delegated admin, queries with Athena and a subscriber for the SIEM.
- C. Send everything to DynamoDB and query by primary key.
- D. Send everything to CloudWatch Logs and "query" it with metric filters.

<details><summary>Show answer</summary>

**Answer: B**

- **A, D** ❌ Subscription and metric filters forward or count events. They aren't query tools.
- **B** ✅ Security Lake natively collects those sources across the whole organization, normalizes them to **OCSF**, stores them in S3 (queryable with Athena) and supports third-party subscribers.
- **C** ❌ None of those sources deliver to DynamoDB, and querying by key doesn't work for forensics.

**Lesson.** "Standard format / OCSF / security data lake" = **Security Lake**.
</details>

### Q13 · Logs that disappear on scale-in

**Scenario.** A booking app runs in an Auto Scaling group and writes its logs to the local disk. After each scale-in, hours of logs are missing. They must be kept for at least one year.

**Question.** What should be recommended?

- A. A lifecycle hook that waits one hour before terminating the instance.
- B. Mount EFS and copy the logs with a nightly cron job.
- C. Install the CloudWatch agent in the AMI and send the logs to CloudWatch Logs with one-year retention.
- D. Take a snapshot of each instance's volume before terminating it.

<details><summary>Show answer</summary>

**Answer: C**

- **A** ❌ It only delays the problem and doesn't centralize anything.
- **B** ❌ Everything written between one copy and the next is lost.
- **C** ✅ Logs are shipped in near real time to durable storage, with the retention you configure.
- **D** ❌ Expensive, fragile and hard to query.

**Lesson.** Ephemeral instances = **CloudWatch agent**.
</details>

### Q14 · Alert before losing a KMS key

**Scenario.** An administrator mistakenly scheduled the deletion of a KMS key that encrypts backups. Luckily, someone caught it in time. Security wants the team to be alerted from now on as soon as anyone tries to disable or delete a key.

**Question.** Which solution meets the requirement?

- A. An EventBridge rule on `DeleteAlias` that alerts through SNS.
- B. An EventBridge rule on `DisableKey` and `ScheduleKeyDeletion` that alerts through SNS.
- C. An "SNS policy" that detects calls to `ScheduleKeyDeletion`.
- D. Set a deletion date when creating each key.

<details><summary>Show answer</summary>

**Answer: B**

- **A** ❌ Deleting an alias doesn't delete the key.
- **B** ✅ Deletion has a mandatory waiting period of 7 to 30 days after `ScheduleKeyDeletion`: there's time to alert and cancel.
- **C** ❌ SNS delivers messages; it doesn't detect API calls.
- **D** ❌ There's no such option when creating a key.

**Lesson.** KMS doesn't delete instantly: **EventBridge** on `ScheduleKeyDeletion` gives you time.
</details>

### Q15 · Find personal data and alert an existing topic

**Scenario.** A university suspects that a shared bucket contains files with national ID numbers. It wants to detect them and send the results to an SNS topic its help desk already uses, with the LEAST implementation effort.

**Question.** Which solution meets the requirement?

- A. Macie with managed data identifiers and an EventBridge rule to the SNS topic.
- B. A custom Lambda that searches for patterns with regular expressions.
- C. AWS Config with a rule that inspects the contents of the objects.
- D. GuardDuty S3 Protection with notification to SNS.

<details><summary>Show answer</summary>

**Answer: A**

- **A** ✅ Macie classifies sensitive data and publishes its findings to EventBridge, which sends them to SNS.
- **B** ❌ Custom code = more effort.
- **C** ❌ Config doesn't read object contents.
- **D** ❌ GuardDuty detects threats, not sensitive data.

**Lesson.** Sensitive data in S3 = **Macie** (+ EventBridge to alert).
</details>

### Q16 · Thousands of buckets: prioritize before scanning

**Scenario.** A logistics company has about 3,000 buckets with billions of objects. It wants to know which ones contain sensitive data and then analyze those in depth, with the LEAST administrative effort and without paying for a full scan of everything.

**Question.** Which solution meets the requirement?

- A. A Macie job that fully scans all buckets every week.
- B. A Lambda on each `PutObject` event that launches a Macie job per object.
- C. Replicate all buckets to another account and scan the copies there.
- D. Macie **automated sensitive data discovery** and then targeted jobs on the flagged buckets.

<details><summary>Show answer</summary>

**Answer: D**

- **A** ❌ Expensive and unnecessary.
- **B** ❌ Custom code, and it doesn't cover objects that already exist.
- **C** ❌ Doubles costs and widens the data's exposure.
- **D** ✅ Automated discovery samples continuously to prioritize, and targeted jobs analyze in depth only what's needed.

**Lesson.** Many buckets = **automated discovery** first, jobs afterward.
</details>

### Q17 · An inventory of sensitive data in one place

**Scenario.** An insurance company has one account per environment and a security account within AWS Organizations. It wants to see in a single dashboard which buckets across all accounts contain sensitive data.

**Question.** Which solution meets the requirement?

- A. Inspector in each account, with results in Trusted Advisor.
- B. Security account as the Inspector delegated admin, searching for sensitive data.
- C. Macie in each account, with results in Trusted Advisor.
- D. Security account as the delegated admin for Macie and Security Hub, with Macie findings published to Security Hub.

<details><summary>Show answer</summary>

**Answer: D**

- **A, B** ❌ Inspector looks for vulnerabilities, not sensitive data.
- **C** ❌ Trusted Advisor doesn't centralize Macie findings.
- **D** ✅ Macie managed centrally by the delegated admin, with findings visible in Security Hub alongside the others.

**Lesson.** Centralize = **delegated admin** + Security Hub.
</details>

### Q18 · Investigate a role behaving strangely

**Scenario.** After several GuardDuty findings about a deployment role, the analyst wants to see which IPs that role used, which APIs it called and how its behavior changed compared to its baseline, without building queries from scratch.

**Question.** Which service should be used?

- A. AWS Audit Manager with an assessment of the role.
- B. Amazon Inspector with a scan of the role.
- C. IAM Access Analyzer with an unused access analysis.
- D. Amazon Detective.

<details><summary>Show answer</summary>

**Answer: D**

- **A** ❌ Audit Manager gathers compliance evidence.
- **B** ❌ Inspector scans compute (EC2, ECR, Lambda), not roles.
- **C** ❌ It shows unused permissions; it doesn't investigate an incident.
- **D** ✅ Detective builds behavior graphs per entity (role, user, IP) from CloudTrail, VPC Flow Logs and GuardDuty.

**Lesson.** Investigation and root cause = **Detective**.
</details>

### Q19 · Is it really mining?

**Scenario.** GuardDuty reports a cryptocurrency mining finding on an EC2 instance belonging to a data analytics team, which sometimes runs legitimate intensive processes. Before isolating it, the finding must be **validated** and its scope estimated.

**Question.** Which evidence is the MOST useful?

- A. CPU usage in CloudWatch and the finding's MITRE ATT&CK tactic.
- B. How many findings the instance has and its launch date.
- C. The process associated with the finding (Runtime Monitoring), the DNS queries to mining pool domains and the outbound connections in VPC Flow Logs.
- D. The Session Manager history and the finding's severity.

<details><summary>Show answer</summary>

**Answer: C**

- **A** ❌ High CPU is also produced by that team's legitimate processes, and the MITRE tactic describes, it doesn't validate.
- **B** ❌ Counting findings doesn't confirm anything.
- **C** ✅ It's direct evidence: which process is running, which domains it resolves and where it connects.
- **D** ❌ It does little to confirm the mining.

**Lesson.** Validating a finding = looking for **direct evidence** of the activity.
</details>

### Q20 · No public databases (choose 3)

**Scenario.** A fintech prohibits any RDS instance from being publicly accessible. It wants to detect non-compliance and alert the team in near real time, using managed services.

**Question.** Which three steps meet the requirement?

- A. The `rds-instance-public-access-check` managed Config rule.
- B. RDS event notifications to an SQS queue.
- C. An EventBridge rule that reacts to the compliance change of that Config rule.
- D. A Lambda that "notifies Config" every time an instance changes.
- E. An SNS topic as the target of the EventBridge rule.
- F. A CloudWatch alarm on the RDS connections metric.

<details><summary>Show answer</summary>

**Answer: A, C and E**

- **A** ✅ Detects public instances.
- **B** ❌ RDS event notifications don't evaluate compliance, and SQS doesn't alert people.
- **C** ✅ Config publishes every compliance state change to EventBridge.
- **D** ❌ Made-up integration and unnecessary code.
- **E** ✅ Delivers the alert.
- **F** ❌ Connections don't tell you whether the instance is public.

**Lesson.** Classic pattern: **Config rule → EventBridge → SNS**.
</details>

---

[⬅️ Questions index](README.md) · [Next domain ➡️](02-incident-response.md)
