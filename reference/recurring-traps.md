# Recurring traps

1. **Detect ≠ mitigate ≠ notify.** If they ask you to mitigate, discard anything that only alerts. If they ask you to automate, discard anything that only sends an email.
2. **Security groups only allow:** there is no deny, no country filtering, and no layer 7.
3. **SCPs don't read content** (ports, CIDRs) and **don't govern external principals**.
4. **One service's terms placed in another:** "identity pool in Identity Center", "AWS managed application in Cognito", "CloudFront SG", "geographic rule in an SG".
5. **Technically impossible options:** using a KMS key in another Region, exporting a key, attaching an IAM policy to a user in another account, a service "invoking Lambda directly" when it can't.
6. **`bucket` ≠ `bucket/*`**: object actions need the objects' ARN.
7. **Lambda or EventBridge "block"**: they actually react **after** the change has happened (they remediate, they don't prevent).
8. **CloudTrail = control plane**: it doesn't see web traffic, WAF logs or request contents.
9. **"It works, but it's not the best":** using the management account when there's a delegated admin; creating a new trail instead of modifying the existing one.
10. **Frequent distractors:** Cloud Map, App Mesh, Trusted Advisor and Audit Manager used outside their purpose.
11. **The "most complete" or "strictest" option isn't always correct.** When in doubt, **the documentation wins**.


---

[⬅️ Back to index](../README.md)
