# In-scope and out-of-scope services

> The guide makes clear that security touches **every** service: even if a service isn't listed, its security aspects can still be asked about. For example, you won't be asked how to replicate a bucket, but you may be asked how to configure its bucket policy.

## In scope

| Category | Services |
|---|---|
| **Analytics** | Athena, OpenSearch Service |
| **Application integration** | SNS, Step Functions |
| **Compute** | API Gateway, EC2 (including Image Builder and Instance Connect), EKS, EMR, Lambda, Data Lifecycle Manager |
| **Developer Tools** | Fault Injection Service |
| **IoT** | IoT Core |
| **Machine Learning** | **Bedrock**, CodeGuru Security, **Q Business**, **Q Developer**, SageMaker AI |
| **Management and governance** | CloudFormation, CloudTrail, **CloudTrail Lake**, CloudWatch, Config, **Control Tower**, Managed Grafana, Organizations, **Resilience Hub**, RAM, Service Catalog, Systems Manager, Trusted Advisor, **User Notifications**, Well-Architected Tool |
| **Networking and content delivery** | **Application Recovery Controller**, VPC (Network Access Analyzer, NACLs, SGs, endpoints, Site-to-Site VPN, Flow Logs, **Verified Access**), Client VPN, CloudFront, **Verified Permissions**, Route 53 (including **Resolver DNS Firewall**), Direct Connect, ELB, Transit Gateway |
| **Security, identity and compliance** | Artifact, Audit Manager, ACM, CloudHSM, Cognito, Detective, Directory Service, Firewall Manager, **Automated Forensics Orchestrator for EC2**, GuardDuty, IAM, IAM Identity Center, Inspector, KMS, Macie, Network Firewall, **Private CA**, Secrets Manager, Security Hub, **Security Lake**, Shield, Shield Advanced, STS, WAF |
| **Storage** | S3, Backup, DataSync, EFS (including Lifecycle), FSx for Lustre |

## Out of scope

- Amazon Managed Workflows for Apache Airflow (MWAA)
- AWS Payment Cryptography

## Technologies and concepts

AWS CLI · AWS SDKs · Console · Secure remote access · Certificate management · Infrastructure as code (IaC)


---

[⬅️ Back to index](../README.md)
