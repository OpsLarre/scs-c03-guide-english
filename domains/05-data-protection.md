# Domain 5 · Data Protection (18 %)

## Task 5.1 · Data in transit

| Skill | In plain words | Examples |
|---|---|---|
| 5.1.1 | Require encryption when connecting | **ELB security policies**, enforcing TLS (`aws:SecureTransport`, `rds.force_ssl`) |
| 5.1.2 | Secure and private access | **PrivateLink**, VPC endpoints, **Client VPN**, **Verified Access** |
| 5.1.3 🆕 | Encryption between resources | Inter-node traffic in EMR, EKS and SageMaker AI; **Nitro encryption** |

## Task 5.2 · Data at rest

| Skill | In plain words | Examples |
|---|---|---|
| 5.2.1 | Encryption at rest based on requirements | Choosing **CloudHSM or KMS**, **client-side or server-side** encryption |
| 5.2.2 | Data integrity | **S3 Object Lock**, **Glacier Vault Lock**, versioning, code signing, file validation (CloudTrail digest) |
| 5.2.3 | Lifecycle and retention | S3 Lifecycle, Object Lock, EFS Lifecycle, FSx for Lustre backups |
| 5.2.4 | Secure replication and backup | **Data Lifecycle Manager**, **AWS Backup**, ransomware protection, DataSync |

## Task 5.3 · Confidential data, credentials, secrets and keys

| Skill | In plain words | Examples |
|---|---|---|
| 5.3.1 | Secrets management and rotation | **Secrets Manager** |
| 5.3.2 | Imported key material and external key stores | Importing, rotating and managing; **XKS** |
| 5.3.3 🆕 | Differences between imported and AWS-generated material | See the table below |
| 5.3.4 🆕 | **Masking sensitive data** | **CloudWatch Logs** data protection policies, **SNS** message data protection |
| 5.3.5 🆕 | Keys and certificates in one or multiple Regions | Multi-Region CMKs, **AWS Private CA** |

## ✅ What to know

**AWS KMS**

| Key type | Editable key policy | Shareable across accounts | Rotation |
|---|---|---|---|
| AWS owned | No | No | AWS |
| AWS managed (`aws/s3`, `aws/rds`…) | **No** | **No** | Automatic (yearly) |
| **Customer managed** | **Yes** | **Yes** (via key policy) | Optional, configurable automatic or on-demand |

- The **key policy** is the primary source of authorization. IAM only counts if the key policy enables it (the `"Principal": {"AWS": "arn:aws:iam::<account>:root"}` statement).
- Keys **are regional** and **are never exported**. To use the same key in several Regions there are **multi-Region** keys (`mrk-`).
- **Deletion:** a waiting period of **7 to 30 days**; there's no immediate deletion. A multi-Region primary waits until its replicas are deleted.
- **Sharing encrypted snapshots** (RDS, EBS) with another account: you need a **CMK** shared through the key policy. Snapshots encrypted with `aws/rds` can't be shared.
- **Services that encrypt on your behalf** (S3, EBS): they call KMS **with the identity of whoever makes the request**, so **that identity** needs `kms:Decrypt` or `kms:GenerateDataKey`.
- **KMS VPC endpoint** + `aws:SourceVpce` in the key policy = private traffic.

**🆕 Imported vs AWS-generated material (5.3.3)**

| | AWS-generated (`AWS_KMS`) | Imported (`EXTERNAL`) |
|---|---|---|
| Who generates it | KMS | You, outside AWS |
| Durability | AWS guarantees it | **You** must keep a copy |
| Expiration | No | You can set an expiration date |
| Delete only the material | No (you can only schedule key deletion) | **Yes, immediately** (`DeleteImportedKeyMaterial`) |
| Recovery | — | By reimporting **exactly the same** material |
| Rotation | Automatic or on-demand | **On-demand** (since June 2025): first you import the new material and then rotate, without changing the ID or alias. Before that, you could only create a new key and move the alias |
| Using different material | — | To decrypt what's already encrypted, the key needs **its original material** (rotation adds new material, but doesn't replace the old one) |

> **Key point:** if a key becomes unusable because its material **expired or was deleted**, the only solution is to **reimport the same material**. Snapshots also depend on that key.

**Key stores**

| Option | When |
|---|---|
| Standard KMS | Default: FIPS-validated multi-tenant HSMs |
| **Custom key store (CloudHSM)** | Material in **your** single-tenant cluster, using the KMS APIs. Requires **at least 2 HSMs** in different AZs for high availability |
| **External key store (XKS)** | The material stays **outside AWS** (HYOK), behind an XKS proxy |
| **Direct CloudHSM** | Full control with PKCS#11, JCE or CNG. **Cryptographic operations aren't authorized with IAM** (HSM CU users). To share it, you share the **subnet through RAM** + SG |

To audit the use of any KMS key, including custom key store keys: **CloudTrail**.

**Secrets**

| | Secrets Manager | Parameter Store (SecureString) |
|---|---|---|
| Automatic rotation | **Yes** (native for RDS, Redshift and DocumentDB; Lambda for the rest) | No |
| Cross-Region replication | **Yes** (encrypted with a key **in the destination Region**) | No |
| Cost | Per secret and per API call | Free on the standard tier |
| Choose it when… | There's rotation, multi-Region or RDS | The question asks for **"MOST cost-effective"** without rotation |

- **ECS:** access to secrets is granted through the **task role**; ECS can inject the secret as a variable when the task starts.

**S3 and encryption**

| Type | Uses KMS? | Does the user need KMS permissions? |
|---|---|---|
| SSE-S3 (default) | No | No |
| SSE-KMS | Yes | Yes (`GenerateDataKey` to upload, `Decrypt` to read) |
| DSSE-KMS | Yes (dual layer) | Yes |
| SSE-C | No (the client sends the key) | No |

**Integrity and retention (anti-ransomware)**

- **S3 Object Lock** (WORM): **governance** mode (can be bypassed with a special permission) or **compliance** mode (no one can, not even root), plus *legal hold*.
- **Glacier Vault Lock**: an immutable policy for a vault.
- **AWS Backup Vault Lock** (governance or compliance modes) and **logically air-gapped vaults**. Cross-account and cross-Region copies.
- **CloudTrail log file integrity validation** with *digest* files.
- **Data Lifecycle Manager:** automates EBS snapshots and AMIs, including copying them to another Region or account.

**🆕 Masking data (5.3.4)**

- **CloudWatch Logs data protection policies:** detect and **mask** PII and credentials with *managed data identifiers*. Seeing the original data requires the `logs:Unmask` permission.
- **Amazon SNS message data protection:** policies that **audit**, **deny** or **de-identify** (mask or remove) sensitive data in messages. It's still in the exam guide, but AWS no longer offers it to new customers: study it as a concept.

**🆕 Certificates (5.3.5)**

- **ACM:** free public certificates for ALB, CloudFront and API Gateway, with automatic renewal. The private key of public certificates **can't be exported**.
- **AWS Private CA:** a private CA hierarchy for mTLS, IoT, Roles Anywhere, etc. General-purpose or short-lived certificate mode. Shared across accounts with **RAM**.

**🆕 Inter-node encryption (5.1.3)**

- **EMR:** *security configuration* with encryption in transit (TLS certificates).
- **SageMaker AI:** *inter-container traffic encryption* in distributed training.
- **EKS and EC2:** some **Nitro** instance types automatically encrypt traffic between compatible instances; for end-to-end encryption, use mTLS or a service mesh.

## 🧪 Practice scenarios

| Scenario | Solution | Why | Trap |
|---|---|---|---|
| Keys generated in a CloudHSM custom key store + auditing | KMS with a custom key store + CloudTrail | CloudTrail records every use | GuardDuty or Athena as "auditing" |
| Control of the material, high availability, KMS APIs | CloudHSM with **2 HSMs** + custom key store | HA requirement | A single HSM |
| Another account needs to use the central CloudHSM | Share the **subnet** through RAM + SG by IP | Access is via network + CU user | Cross-account IAM role |
| Encrypted RDS snapshots for DR accounts | CMK shared through the key policy | `aws/rds` can't be shared | "Copying" the key with Lambda |
| RDS credentials in the code of an ECS app | Secrets Manager + task roles | Native rotation + least privilege | Parameter Store (no rotation) |
| Secrets in several Regions, low latency, failure tolerant | Secrets Manager replication with each Region's key | Keys are regional | Using the us-east-1 CMK in us-west-1 |
| Encrypted token for Lambda at the **lowest cost** | Parameter Store SecureString | No per-secret cost | Secrets Manager |
| The imported material was deleted and the EBS volume can't be attached | Reimport the **same** material | Only it can decrypt the data key | Restoring from a snapshot |


> 📝 **Practice this domain:** [Q74–Q89](../questions/05-data-protection.md)

---

[⬅️ Back to index](../README.md)
