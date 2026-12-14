# The SCS-C03 exam: facts, profile, domains and changes

## 1. The exam in numbers

| Item | Value |
|---|---|
| Code | SCS-C03 (replaced SCS-C02 on December 2, 2025) |
| Scored questions | **50** |
| Unscored questions | **15** (not identified; used to evaluate future questions) |
| Result | Pass / fail, with a scaled score from 100 to 1000 |
| Passing score | **750** |
| Scoring model | **Compensatory**: you don't need to pass each domain, only the total |
| Penalty for wrong answers | **None**: blank questions count as wrong, so always answer |
| Duration and price | 170 minutes and 300 USD, according to the [official page](https://aws.amazon.com/certification/certified-security-specialty/) (December 2026). Confirm them before booking |

### Question types

| Type | How it works | Tip |
|---|---|---|
| **Multiple choice** | 1 correct answer and 3 distractors | Rule out what is technically impossible first |
| **Multiple response** | 2 or more correct answers among 5 or more options | The correct ones usually **complement each other** (detect + respond, network + application) |
| **Ordering** | 3 to 5 responses that you must select **and put in order** | Think about dependencies: you can't **use** what you haven't **created** |
| **Matching** | Match responses to 3 to 7 prompts | Each response is usually used only once: start with the obvious pairs |

> In **ordering** and **matching** you must get **everything** right to earn the point.

---

## 2. Candidate profile

The official guide describes someone with the **equivalent of 3–5 years** securing cloud solutions.

**Recommended knowledge:**

- The shared responsibility model and how it applies.
- Identity management at scale.
- Multi-account governance.
- Software supply chain risks.
- Incident prevention and response strategies.
- Cloud vulnerability management.
- Firewall rules at scale, from layer 3 to layer 7.
- Incident root cause analysis.
- Experience responding to an audit.
- Logging and monitoring strategies.
- Encryption at rest and in transit.
- Disaster recovery and backup controls.

**What the exam also validates:** making decisions that balance **cost, security and deployment complexity**. That's why phrases like *"LEAST operational overhead"*, *"MOST cost-effective"* or *"with no manual effort"* are everywhere.

**Out of scope** (you won't be asked to do this): designing cryptographic algorithms, analyzing traffic at the packet level, designing complete cloud deployments, managing end-user devices and training machine learning models.

---

## 3. Domains and weights

| # | Domain | Weight | Tasks |
|---|---|---|---|
| 1 | Detection | 16 % | 1.1 Monitoring and alerting · 1.2 Logging · 1.3 Troubleshooting |
| 2 | Incident Response | 14 % | 2.1 Response plan · 2.2 Responding to events |
| 3 | Infrastructure Security | 18 % | 3.1 Network edge · 3.2 Compute · 3.3 Network controls |
| 4 | **Identity and Access Management** | **20 %** | 4.1 Authentication · 4.2 Authorization |
| 5 | Data Protection | 18 % | 5.1 In transit · 5.2 At rest · 5.3 Secrets and keys |
| 6 | Security Foundations and Governance | 14 % | 6.1 Accounts · 6.2 Secure deployment · 6.3 Compliance |

With 50 scored questions, this works out to roughly: IAM ~10 · Infra ~9 · Data ~9 · Detection ~8 · IR ~7 · Governance ~7.

---

## 4. What changed from SCS-C02 to SCS-C03

### Domain reorganization

| SCS-C02 | SCS-C03 |
|---|---|
| D1 Threat Detection and Incident Response (14 %) | D1 **Detection** (16 %) |
| D2 Security Logging and Monitoring (18 %) | D2 **Incident Response** (14 %) |
| D3 Infrastructure Security (20 %) | D3 Infrastructure Security (18 %) |
| D4 Identity and Access Management (16 %) | D4 Identity and Access Management (**20 %**) |
| D5 Data Protection (18 %) | D5 Data Protection (18 %) |
| D6 Management and Security Governance (14 %) | D6 **Security Foundations and Governance** (14 %) |

Detection and logging were merged into Domain 1, incident response now stands alone in Domain 2, and IAM became the most heavily weighted domain.

### 🆕 New content (study priority)

| Skill | New topic | What to study |
|---|---|---|
| 2.2.3 | Validating findings to assess scope and impact | Read GuardDuty, Security Hub, Inspector and Macie findings and decide whether they are real |
| 3.1.4 | Third-party edge integrations, the **OCSF** format and third-party WAF rules | Security Lake (OCSF), WAF managed rules from AWS Marketplace |
| 3.2.7 | **Protections for generative AI applications** (OWASP Top 10 for LLMs) | Amazon Bedrock Guardrails, IAM and networking for Bedrock (see [section 5.3](../domains/03-infrastructure-security.md)) |
| 5.1.3 | **Encryption in transit between resources** | EMR, EKS, SageMaker AI (inter-node traffic) and Nitro encryption |
| 5.3.3 | **Imported vs AWS-generated key material** | Differences in rotation, expiration, deletion and durability |
| 5.3.4 | **Masking sensitive data** | CloudWatch Logs and SNS message data protection policies |
| 5.3.5 | Keys and certificates in one or multiple Regions | Multi-Region KMS keys and AWS Private CA |

### ❌ Removed content

- AWS Security Finding Format (**ASFF**) as an explicit topic.
- The *AWS Security Incident Response Guide* as an explicit topic.
- Host-based security (host firewalls, manual hardening).
- TCP/IP basics, the OSI model and network utilities.
- Reachability analysis with VPC Reachability Analyzer.
- Basic policy elements (Principal, Action, Resource, Condition) as a standalone topic. **You still need to be able to read policies.**
- TLS concepts as a standalone topic and public or private VIFs across Regions.
- Static website hosting on S3.
- Finding security gaps through architecture reviews and cost analysis.

> 💡 Removal as a topic **does not mean** it won't show up as part of a scenario. For example, NACLs and ephemeral ports are still key to solving network control questions (3.3.1).


---

[⬅️ Back to index](../README.md)
