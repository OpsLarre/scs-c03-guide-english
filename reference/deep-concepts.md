# Deep concepts

## 7.1 "S3 calls KMS on behalf of the user"

With SSE-KMS, the flow of a `GetObject` is:

1. The user requests the object from S3.
2. S3 validates `s3:GetObject`.
3. S3 asks KMS to decrypt the data key **using the user's identity**.
4. KMS evaluates the key policy (+ IAM) **for the user**.
5. If that fails, the result is `AccessDenied` even if the S3 permissions are fine.

> **Analogy:** S3 is the messenger. KMS asks **you** whether you have permission, not the messenger.
> The same happens with EBS: whoever launches an instance from an encrypted AMI needs KMS permissions. If they don't have them, the instance "starts and then terminates" with `Client.InternalError`.

## 7.2 Security group connection tracking

- SGs are *stateful* and **track** connections. A tracked connection **stays alive** even if you delete the rule that allowed it.
- Some flows are **not tracked**: when a rule allows all traffic from `0.0.0.0/0` and the equivalent rule exists in the opposite direction. Those flows **are cut immediately** when the rule is removed.
- **Isolation trick:** add allow-all inbound and outbound (connections become untracked) → delete it → leave only forensic access.
- **NACLs** do cut existing connections, but they affect **the whole subnet**.

## 7.3 Ephemeral ports and NACLs

Every connection has two ports: the server's (fixed, for example 443) and the client's (random, **ephemeral**). The response goes back **to the ephemeral port**. Because NACLs are stateless, they need an inbound rule for **1024–65535** for the responses. If you want to block a port inside that range (for example 3306), the **deny must have a lower number** than the allow.

## 7.4 Session policy vs permissions boundary

| | Session policy | Permissions boundary |
|---|---|---|
| Where it lives | Sent in `AssumeRole` | Attached to the user or role |
| Scope | **Per session** | Fixed for the entity |
| Does it grant permissions? | No (intersection) | No (intersection) |
| Typical use case | Dynamic permissions per task or incident | A limit so developers can't escalate privileges |

## 7.5 Revoking a role's sessions

- **IAM → Roles → Revoke active sessions** creates `AWSRevokeOlderSessions`:

```json
{
  "Effect": "Deny",
  "Action": "*",
  "Resource": "*",
  "Condition": { "DateLessThan": { "aws:TokenIssueTime": "<date-time>" } }
}
```

- It invalidates credentials issued before that time, **wherever they are** (even cached or outside AWS).
- The legitimate instance gets new credentials automatically, so you also need to isolate it.

## 7.6 Lambda + S3: what the exam asks vs best practice

- **On the exam:** `s3:GetObject` needs the `bucket/*` resource, not the bucket ARN.
- **In real life:** Lambda signs with its **execution role**, not as `lambda.amazonaws.com`.
  - Same account: the role's IAM policy is enough.
  - Cross-account: the role's IAM policy + a bucket policy with the **role ARN**.
- Add `kms:Decrypt` if the bucket uses SSE-KMS, Block Public Access, a Deny with `aws:SecureTransport = false`, and *Bucket owner enforced*.

## 7.7 Multi-Region KMS keys

- They have a primary and replicas with the **same ID** (`mrk-…`) and the same material, but **each one is an independent resource** (its own state, key policy and lifecycle).
- The primary can't be deleted while it has replicas: it stays in `PendingReplicaDeletion`.
- Disabling the primary does **not** disable the replicas.

## 7.8 Safe policy variables in IoT

| Variable | Who controls it | Safe? |
|---|---|---|
| `${iot:ClientId}` | The client | ❌ |
| `${iot:Connection.Thing.ThingName}` | AWS (derived from the certificate) | ✅ |

General rule: **never build permissions from data the client sends.**

## 7.9 AWS RAM: two levels

1. **Owner account:** the *resource share* and the RAM permission define **which actions** the consumer **account** receives.
2. **Consumer account:** **IAM** decides **which identities** can use that access.

## 7.10 CloudFront → ALB: layers of protection

| Layer | Mechanism | What it guarantees |
|---|---|---|
| Network | CloudFront managed prefix list in the SG | Only CloudFront IPs (from **any** distribution) |
| Application | Secret header required by the ALB | Only **your** distribution |
| Architecture | **VPC Origins** (internal ALB) | The ALB isn't even public |


---

[⬅️ Back to index](../README.md)
