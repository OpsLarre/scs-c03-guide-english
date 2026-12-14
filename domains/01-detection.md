# Domain 1 · Detection (16 %)

## Task 1.1 · Monitoring and alerting for an account or organization

| Skill | In plain words | Key services |
|---|---|---|
| 1.1.1 | Analyze workloads to define what to monitor | — |
| 1.1.2 | Workload monitoring strategies (for example, health checks) | Route 53 health checks, CloudWatch |
| 1.1.3 | Aggregate security and monitoring events | Security Hub, Security Lake, EventBridge |
| 1.1.4 | Metrics, alerts and dashboards to detect anomalies | GuardDuty, Security Lake, Security Hub, Macie |
| 1.1.5 | Automate periodic assessments and investigations | Config conformance packs, Security Hub, SSM State Manager |

## Task 1.2 · Logging solutions

| Skill | In plain words | Key services |
|---|---|---|
| 1.2.1 | Choose ingestion and storage sources according to requirements | — |
| 1.2.2 | Configure logging (organization trail, dedicated log account, CloudWatch agent) | CloudTrail, CloudWatch Logs |
| 1.2.3 | Log storage and data lakes, third-party integration | **Security Lake** |
| 1.2.4 | Analyze logs | CloudWatch Logs Insights, Athena, Security Hub findings |
| 1.2.5 | Normalize, parse and correlate logs | OpenSearch, Lambda, Managed Grafana |
| 1.2.6 | Choose log sources according to network design and threats | VPC Flow Logs, **Transit Gateway Flow Logs**, **Route 53 Resolver query logs** |

## Task 1.3 · Troubleshooting monitoring, logging and alerting

| Skill | In plain words | Examples |
|---|---|---|
| 1.3.1 | Analyze functionality, permissions and configuration | Lambda, API Gateway and CloudFront logging; health checks |
| 1.3.2 | Fix misconfigurations | Misconfigured CloudWatch agent, logs that don't arrive |

## ✅ What to know

**Detection: what each service does**

| Service | What it does | What it does NOT do |
|---|---|---|
| **GuardDuty** | Detects threats by analyzing CloudTrail, VPC Flow Logs, DNS and more. It has additional protections: S3, EKS, Runtime Monitoring (EC2/ECS/EKS), Malware Protection (EC2 and S3), RDS, Lambda | Doesn't block anything; it isn't an audit log |
| **Security Hub** | Centralizes findings and evaluates controls (CIS, AWS FSBP, PCI); supports custom actions. Since re:Invent 2025, the controls and posture part is called **Security Hub CSPM**, and the new Security Hub correlates signals from GuardDuty, Inspector, Macie and CSPM | Doesn't detect threats by itself |
| **Security Lake** | Security data lake on S3, normalized to **OCSF**, with third-party subscribers | It isn't a SIEM and doesn't generate alerts |
| **Macie** | Discovers sensitive data in S3 (PII, credentials). *Automated discovery* = continuous sampling | Doesn't look at traffic or at services other than S3 |
| **Inspector** | Vulnerabilities (CVEs) in EC2, ECR images and Lambda; network reachability; SBOM | Doesn't detect attacks in progress |
| **Detective** | Investigation and root cause with behavior graphs | Doesn't block or remediate |
| **Config** | Configuration state, history and compliance (rules); consolidates rapid changes | Doesn't record who read data |
| **CloudTrail** | Who did what in the API. Management events by default; **data events** (S3, Lambda, DynamoDB) must be enabled | Doesn't see web traffic or request contents |

**Key logging facts**

- **CloudTrail:**
  - An **organization trail** is created from the management account (or the delegated admin) and covers current and future accounts.
  - From the **console** the trail is multi-Region by default; from the **CLI/API** it's single-Region. You fix it with `update-trail --is-multi-region-trail`.
  - The first copy of management events is free; a second trail doubles the cost.
  - **CloudTrail Lake** stores events in *event data stores* that can be queried with SQL, without Athena.
- **GuardDuty and DNS:** it only analyzes DNS that goes through the VPC's **Route 53 Resolver**. If the VPC uses a custom resolver via DHCP options, there are no DNS findings.
- **EC2** doesn't send memory or disk metrics to CloudWatch: you need the **CloudWatch agent**.
- **Ephemeral instances (Auto Scaling):** logs must be shipped in real time with the CloudWatch agent. Copying them periodically causes losses.
- **Native log destinations:**
  - ALB / NLB access logs → **S3 only**.
  - WAF → CloudWatch Logs, S3 or Firehose (**never CloudTrail**).
  - API Gateway access logs → CloudWatch Logs (or Firehose).
  - VPC Flow Logs → CloudWatch Logs, S3 or Firehose.
- **Analysis:** Logs Insights (logs in CloudWatch) · Athena (logs in S3; *partition projection* = faster and cheaper) · OpenSearch (search and dashboards) · QuickSight (visualization on top of Athena).
- **Alerting:** metric filter → CloudWatch alarm (supports **anomaly detection** as a threshold) → SNS. API events are captured with EventBridge on top of CloudTrail.
- **Shield Advanced** publishes CloudWatch metrics (`DDoSDetected`), on which you create alarms.

## 🧪 Practice scenarios

| Scenario | Solution | Why | Trap |
|---|---|---|---|
| GuardDuty's test DNS finding never shows up | The VPC uses a custom DNS resolver (DHCP options) | GuardDuty only sees Route 53 Resolver | Blaming Flow Logs or cross-Region aggregation |
| Alert when a DDoS happens | CloudWatch alarm on Shield Advanced metrics | It's the only service that detects DDoS | Macie, Inspector or Firewall Manager |
| Record only the **final** configuration after several rapid changes | AWS Config | Records state and consolidates changes | CloudTrail or CloudWatch (events, not state) |
| The trail created via CLI doesn't record new Regions | Turn **the same** trail into multi-Region | One change, no duplicates | Creating a second trail |
| At least one trail in every account, including future ones | Organization trail | Automatic coverage | A Lambda per account; SCP (only prevents deletion) |
| Re-enable CloudTrail if someone turns it off | Config rule + `AWS-EnableCloudTrail` remediation | Native remediation | EventBridge listening for `StartLogging` (wrong event) |
| Know who read S3 objects, in a structured format and near real time | CloudTrail **data events** | They aren't enabled by default | Server access logs (delayed, plain text) |
| API Gateway access patterns without parsing logs | Access logging + CloudWatch Logs Insights | Logs Insights understands the fields | CloudTrail (control plane) |
| Visualize bots in ALB logs | S3 → Athena → QuickSight | The ALB only writes to S3 | "Send ALB logs to CloudWatch/OpenSearch" |
| Analyze layer 7 attacks in WAF logs | WAF → S3 → Athena with partition projection | Native destination and cheap SQL queries | WAF → CloudTrail |
| Anomalies in EKS logs in near real time | CloudWatch Logs + metric filter + alarm with anomaly detection + SNS | Native | Detective or Athena |
| Centralize Flow Logs and CloudTrail for forensic queries | S3 + Athena | Common destination and SQL | Metric/subscription filters as a "query" |
| Logs lost after a scale-in, 1-year retention | CloudWatch agent → CloudWatch Logs | Immediate shipping | Daily copy to EFS |
| Alert **before** a KMS key is deleted | EventBridge for `ScheduleKeyDeletion`/`DisableKey` → SNS | Deletion waits 7–30 days | `DeleteAlias` |
| Find sensitive data in S3 and alert via SNS | Macie + EventBridge → SNS | Macie publishes to EventBridge | Config or GuardDuty |
| Many buckets: find the sensitive ones and then scan them in depth | Macie automated discovery + targeted jobs | Continuous sampling + focused scanning | A Lambda per object (doesn't cover existing data) |
| Inventory of sensitive data across the whole organization in one place | Macie and Security Hub delegated admin | Centralized findings | Inspector or Trusted Advisor |
| Investigate a role with an anomalous behavior report | Amazon Detective | Investigation and graphs | Audit Manager or Inspector |
| RDS never public, near real-time alert | `rds-instance-public-access-check` rule + EventBridge (compliance change) + SNS | Config → EventBridge → SNS pattern | RDS event notifications |


> 📝 **Practice this domain:** [Q1–Q20](../questions/01-detection.md)

---

[⬅️ Back to index](../README.md)
