# Domain 3 · Infrastructure Security (18 %)

## Task 3.1 · Network edge controls

| Skill | In plain words | Key services |
|---|---|---|
| 3.1.1 | Edge strategy based on expected threats | — |
| 3.1.2 | Edge protection | CloudFront headers, **WAF**, **IoT** policies, OWASP Top 10, **CORS** on S3, Shield Advanced |
| 3.1.3 | Rules based on requirements | Geography, geolocation, **rate limiting**, *client fingerprinting* (JA3/JA4) |
| 3.1.4 🆕 | Integration with edge and third-party services | **OCSF** ingestion, third-party WAF rules |

## Task 3.2 · Compute controls

| Skill | In plain words | Key services |
|---|---|---|
| 3.2.1 | Hardened AMIs and container images | **EC2 Image Builder**, Systems Manager |
| 3.2.2 | Correct use of instance profiles, service roles and execution roles | IAM |
| 3.2.3 | Scan for vulnerabilities and monitor the runtime | **Inspector** (ECR, Lambda), **GuardDuty Runtime Monitoring** |
| 3.2.4 | Automated patching with continuous validation | **SSM Patch Manager**, Inspector |
| 3.2.5 | Secure administrative access | **Session Manager**, **EC2 Instance Connect** |
| 3.2.6 | Pipeline security | **Amazon Q Developer**, CodeGuru Security |
| 3.2.7 🆕 | **Guardrails for generative AI** | OWASP Top 10 for LLMs, **Bedrock Guardrails** |

## Task 3.3 · Network controls

| Skill | In plain words | Key services |
|---|---|---|
| 3.3.1 | Allow or block traffic | Security groups, NACLs, **Network Firewall** |
| 3.3.2 | Secure hybrid and multicloud connectivity | Site-to-Site VPN, Direct Connect, **MACsec** |
| 3.3.3 | Communication requirements between on-prem and AWS | **AWS Verified Access** |
| 3.3.4 | Network segmentation | North/south and east/west traffic, isolated subnets |
| 3.3.5 | Detect unnecessary network access | Verified Access, **Network Access Analyzer**, Inspector (reachability) |

## ✅ What to know

**Edge: CloudFront, WAF and Shield**

| Need | Solution |
|---|---|
| Layer 3/4 DDoS | Shield Standard (free); **Shield Advanced** adds the SRT, cost protection and metrics |
| Automatic layer 7 DDoS | Shield Advanced + **automatic application layer DDoS mitigation** (creates and removes WAF rules on its own) |
| Many IPs without affecting legitimate users | WAF **rate-based rule** |
| Block a pattern (User-Agent, header, URI) | Custom WAF rule that **blocks** that pattern |
| SQLi, XSS, bots | Managed rules (Core, SQL database, **Bot Control**) |
| Apply WAF across many accounts, including future resources | **Firewall Manager** |
| Block countries (licensing) | **CloudFront geo restriction** or WAF geo match |
| Make the origin accept traffic only from **your** CloudFront | Secret header (CloudFront adds it and the ALB requires it) + the `com.amazonaws.global.cloudfront.origin-facing` prefix list in the SG; or **VPC Origins** (internal ALB) |
| S3 accessible only through CloudFront | **OAC** (Origin Access Control) in the bucket policy |
| Security headers without touching code | Response headers policy (for example, `SecurityHeadersPolicy`), CloudFront Functions or Lambda@Edge |

- **Security groups** have no deny, no geo and no layer 7. To block, use WAF, NACLs or Network Firewall.
- **Cognito**: it has no native geographic restriction. To validate sign-ups, use the **pre sign-up Lambda trigger**; to filter countries, **WAF** associated with the user pool.

**Compute**

- **The right roles:** instance profile (EC2) · **task role** (each ECS task; the *execution role* is for ECS to pull images and secrets) · execution role (Lambda) · service role (for a service to act on your behalf).
- Enforcing **IMDSv2** reduces credential theft through SSRF.
- **Session Manager:** no open ports, no bastion, with auditing. Requires the SSM Agent + `AmazonSSMManagedInstanceCore`.
- **EC2 Instance Connect:** temporary public key (~60 s). If the **host keys** are rotated, they have to be uploaded to AWS's *trusted host keys* database.
- **ECR:** KMS encryption is set **when the repository is created**, so changing it means recreating it. Basic or enhanced scanning (with Inspector).
- **Inspector:** EC2 (with the SSM agent or agentless), ECR images and Lambda (standard and code).
- **GuardDuty Runtime Monitoring:** EKS, ECS (including Fargate) and EC2 at the operating system level.

**🤖 Generative AI (new: 3.2.7)**

OWASP Top 10 for LLM Applications (2025 edition) and how it is mitigated on AWS:

| OWASP LLM risk | Mitigation on AWS |
|---|---|
| LLM01 Prompt injection | Bedrock Guardrails (*prompt attack filter*), input validation |
| LLM02 Sensitive information disclosure | Guardrails (*sensitive information filters*: block or mask PII), Macie on the source data |
| LLM03 Supply chain | Models from trusted providers, model access control with IAM, Inspector and dependency scanning |
| LLM04 Data and model poisoning | Access control and integrity of training and RAG data (S3 with versioning and Object Lock) |
| LLM05 Improper output handling | Validate and sanitize the output before using it (WAF/OWASP in the app) |
| LLM06 Excessive agency | **Least privilege** for Bedrock Agents roles and their action groups; human confirmation |
| LLM07 System prompt leakage | Don't store secrets in prompts; Guardrails |
| LLM08 Vector and embedding weaknesses | Access control on the knowledge base, KMS encryption, per-tenant isolation |
| LLM09 Misinformation | Guardrails *contextual grounding checks* and *automated reasoning checks* |
| LLM10 Unbounded consumption | Quotas, rate limiting (WAF, API Gateway), cost monitoring |

Baseline Bedrock controls: IAM for model access · VPC endpoint (**PrivateLink**) · KMS encryption · CloudTrail + *model invocation logging* · Guardrails (content filters, denied topics, word filters, PII, grounding).

**Network**

| | Security Group | Network ACL |
|---|---|---|
| State | **Stateful** | **Stateless** |
| Rules | Allow only | Allow and deny |
| Level | Interface (instance) | Subnet |
| Evaluation | All rules | The first one that matches (lowest number) |
| Responses | Automatic | Need ephemeral ports (**1024–65535**) |

- **Typical tiers:** ALB from `0.0.0.0/0` → web only from **sg-ALB** → DB only from **sg-Web** (+ bastion) → SSH to the bastion only from the corporate IP. The ALB **never** talks to the DB.
- **Network Firewall:** stateful/stateless inspection with Suricata-compatible rules and domain filtering; it only sees traffic **routed through it**.
- **Route 53 Resolver DNS Firewall:** blocks queries to malicious domains.
- **Hybrid:**
  - Direct Connect **doesn't encrypt**: for IPsec, **VPN over DX**.
  - **MACsec** encrypts at layer 2 on dedicated connections.
  - For low latency + IPsec, combine DX + VPN.
- **Verified Access:** access to corporate applications **without a VPN**, with zero trust (identity + device posture).
- **VPC endpoints:**
  - **Gateway** (S3, DynamoDB): through the route table.
  - **Interface** (PrivateLink): for everything else.
  - They are restricted with **endpoint policies** and with `aws:SourceVpce` in resource policies.
- **Pentesting on AWS:** no prior approval needed for permitted services (EC2, RDS, Lambda, etc.). **Prohibited:** DoS or *flooding*, *zone walking* on Route 53 and brute-forcing the S3 namespace.

## 🧪 Practice scenarios

| Scenario | Solution | Why | Trap |
|---|---|---|---|
| Credential stuffing from many IPs with a known User-Agent | WAF that **blocks** that User-Agent | It's the common pattern | An "allow legitimate" rule; SG with deny |
| A DDoS took down the online store; minimize downtime | Shield Advanced + WAF | L3/L4 + L7 + SRT | GuardDuty (doesn't block) |
| Real-time layer 7 DDoS, without human intervention | Rate-based + Shield Advanced + automatic application layer mitigation | Fully automatic | Proactive engagement (those are people) |
| Abusive traffic from certain countries, global app with users there | WAF rate-based | Doesn't affect legitimate users | Blocking entire countries |
| Instances receive traffic that bypasses CloudFront | Secret header in CloudFront + the ALB requires it | Proves it comes from **your** distribution | "CloudFront SG" (doesn't exist) |
| Security headers + global latency without touching code | CloudFront + Lambda@Edge (origin response) | CloudFront serves EC2 and S3 | ALB (doesn't have S3 as a target) |
| Images viewed in countries without a license | OAC + CloudFront geo restriction | Locks down S3 and filters countries | Route 53 geolocation |
| Tiered SG rules + bastion | Each tier accepts the previous one by SG; SSH from the corporate IP | Network least privilege | Opening the web tier to `0.0.0.0/0` |
| NACL: outbound 443 and block inbound 3306 | Deny 3306 (rule 100) → allow 1024-65535 (rule 200) inbound; allow 443 outbound | Responses come back on ephemeral ports | Allowing inbound 443 |
| WAF against SQLi and bots across many accounts, including future resources | Firewall Manager | Centralized, automatic enforcement | Config + custom remediation |
| Fraudulent sign-ups from other countries in Cognito | Pre sign-up Lambda + WAF with geo match | Validation + filtering | "Cognito geographic restriction" |
| Latency-sensitive on-prem DB that requires IPsec | Direct Connect + Site-to-Site VPN | Stable latency + encryption | DX alone |
| Permitted pentest | Port scanning in your VPC + SQLi against your app | AWS policy | Flooding or zone walking |
| Instance Connect fails after rotating host keys | Upload the new host keys to the AWS database | Host key = the server's identity | Creating a new key pair |
| Encrypt ECR with KMS + scan for CVEs | Recreate repositories with KMS + scanning | Encryption is fixed at creation | Trusted Advisor |
| Encryption in transit and at rest at the lowest cost | ACM on the ALB + TLS to RDS + encrypted RDS and EBS | Native and cheap | CloudHSM or third-party certificates |


> 📝 **Practice this domain:** [Q35–Q53](../questions/03-infrastructure-security.md)

---

[⬅️ Back to index](../README.md)
