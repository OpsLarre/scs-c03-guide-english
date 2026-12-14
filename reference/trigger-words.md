# Trigger words

| If the question says… | Think of… |
|---|---|
| detect threats / malicious activity | GuardDuty |
| sensitive data / PII in S3 | Macie (many buckets → automated discovery) |
| CVEs / vulnerabilities | Inspector (images → ECR enhanced scanning) |
| investigate / root cause | Detective |
| who did what | CloudTrail (objects → data events) |
| query events with SQL without setting up Athena | CloudTrail Lake |
| security data lake / OCSF | Security Lake |
| configuration state / compliance | AWS Config |
| centralize findings | Security Hub + delegated admin |
| DDoS | Shield Advanced + WAF |
| L7 DDoS with "no manual effort" | Automatic application layer DDoS mitigation |
| many IPs, without affecting legitimate users | WAF rate-based rule |
| only traffic from CloudFront | Secret header / prefix list / VPC Origins |
| employees / centralized access | IAM Identity Center |
| users of my app | Cognito |
| on-prem workloads without access keys | IAM Roles Anywhere |
| fine-grained authorization inside the app | Verified Permissions |
| whole organization / deny | SCP |
| external principals on my resources | RCP |
| maximum a developer can grant | Permissions boundary |
| dynamic permissions per session | Session policy |
| third-party vendor assumes my role | `sts:ExternalId` |
| credential rotation | Secrets Manager |
| cheapest option without rotation | Parameter Store SecureString |
| share a resource across accounts | RAM (or Service Catalog for approved products) |
| WORM / immutable / ransomware | Object Lock (compliance) / Backup Vault Lock |
| mask PII in logs | CloudWatch Logs data protection policy |
| no VPN, zero trust | Verified Access |
| instance access without open ports | Session Manager |
| `mrk-` | Multi-Region KMS key |
| key material expired or was deleted | Reimport the same material |
| the instance "starts and then terminates" | KMS permissions for the volume |
| block before deploying (IaC) | CloudFormation Guard / Control Tower proactive controls (Hooks) |
| least effort / least overhead | Native service, no custom code |


---

[⬅️ Back to index](../README.md)
