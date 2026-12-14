# 🔥 Hard cases

These are the scenarios where **the most tempting option is the wrong one**, where it's easy to get it wrong on a first pass, or where the trap is especially good. They are inside the [question bank](../questions/README.md), marked with 🔥, and their answer includes the full analysis using the 6-step method:

1. **Scenario**: what is happening.
2. **Need**: what has to be achieved.
3. **Problem elements**: a short list.
4. **Constraints**: what rules options out.
5. **Option analysis**: each option in order, with ✅ or ❌ and why.
6. **Lesson**: the rule you take away.

> Try to solve them **before** reading the "Why it's hard" column: that's where the hint is.

| Q | Case | Domain | Why it's hard | Lesson |
|---|---|---|---|---|
| [Q21](../questions/02-incident-response.md#q21---mass-downloads-with-stolen-credentials) | Mass downloads with stolen credentials | Incident Response | Three options look reasonable | Revoke → isolate → preserve → investigate → fix |
| [Q23](../questions/02-incident-response.md#q23---access-keys-pushed-to-a-public-repository-choose-2) | Access keys in a public repository | Incident Response | The credential report does measure API usage | Contain = deactivate; detect = credential report |
| [Q26](../questions/02-incident-response.md#q26---the-ssh-session-that-survives-isolation) | The SSH session that survives isolation | Incident Response | Little-known *connection tracking* | Tracked = survives; untracked = dies |
| [Q28](../questions/02-incident-response.md#q28---ordering-a-button-to-isolate-from-security-hub) | Ordering: Security Hub custom action | Incident Response | You have to respect dependencies | Create → connect → use |
| [Q29](../questions/02-incident-response.md#q29---the-attackers-key-that-wont-fully-die) | The KMS key that won't fully die | IR / Data Protection | You have to read the key ID | `mrk-` = delete the replicas |
| [Q30](../questions/02-incident-response.md#q30---different-permissions-for-simultaneous-incidents) | Permissions for simultaneous incidents | IAM / IR | An empty role + session policy doesn't work | Session policy per session; boundary per entity |
| [Q31](../questions/02-incident-response.md#q31---the-forensic-instance-that-starts-and-shuts-down) | The instance that starts and shuts down | Data Protection / IR | Counterintuitive symptom | "Starts and then terminates" = KMS permissions |
| [Q39](../questions/03-infrastructure-security.md#q39---make-the-alb-accept-traffic-only-from-my-cloudfront-choose-2) | Only traffic from my CloudFront | Infrastructure | The "CloudFront SG" doesn't exist | Secret header = my distribution |
| [Q54](../questions/04-identity-and-access-management.md#q54---the-lambda-that-cant-read-its-files) | The Lambda that can't read its files | IAM | The answer is necessary, but not sufficient | `bucket` ≠ `bucket/*` |
| [Q55](../questions/04-identity-and-access-management.md#q55---ordering-identity-center-with-an-external-idp) | Ordering: Identity Center + IdP | IAM | It's easy to slip SCIM into the order | Metadata first, configuration after |
| [Q61](../questions/04-identity-and-access-management.md#q61---getting-into-an-account-in-another-organization-choose-2) | Role in another organization | IAM | SCP vs RCP | Trust policy + `sts:AssumeRole` |
| [Q66](../questions/04-identity-and-access-management.md#q66---sharing-an-ipam-pool-with-only-certain-people) | IPAM + RAM only for certain people | IAM / Governance | The strictest option is the wrong one | RAM shares to the account; IAM picks the people |
| [Q67](../questions/04-identity-and-access-management.md#q67---kms-says-no-even-though-iam-says-yes-choose-2) | KMS says no even though IAM says yes | Data Protection | Key policy and SCP above IAM | SCP → key policy → IAM → grants |
| [Q80](../questions/05-data-protection.md#q80---a-token-for-a-lambda-at-the-lowest-cost) | Token for Lambda at the lowest cost | Data Protection | Secrets Manager looks like the obvious choice | No rotation + cost = Parameter Store |
| [Q91](../questions/06-security-foundations-and-governance.md#q91---rules-in-every-account-and-config-enabled-in-new-ones-choose-2) | Conformance pack + StackSets | Governance | Two options "work" | Delegated admin for which service? |
| [Q93](../questions/06-security-foundations-and-governance.md#q93---required-tag-with-approved-values) | Required tag with approved values | Governance | Tag policies don't require the tag to exist | Value = tag policy; presence = SCP `Null` |
| [Q96](../questions/06-security-foundations-and-governance.md#q96---no-ssh-open-to-the-internet) | No SSH open to the internet | Governance | The "preventive" SCP can't be implemented | "SCP that reads ports" = trap |

## What they have in common

- **Read the technical detail in the question:** an `mrk-` prefix, "another organization", "several instances in the subnet". It's almost always the hint.
- **The strictest or most complete option doesn't always win.** The one that works **at the right level** wins (account vs identity, configuration vs traffic, session vs entity).
- **Rule out what's technically impossible first:** SCPs that read ports, "CloudFront SGs", KMS keys that get copied, services that "invoke Lambda directly".
- **When in doubt, the official documentation wins.**

---

[⬅️ Back to index](../README.md)
