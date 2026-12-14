# 📝 100 SCS-C03 practice questions

A bank of **100 practice questions** for **AWS Certified Security – Specialty (SCS-C03)**, organized by domain.

> ⚠️ **These are not real exam questions.** They are **original** scenarios, written to practice the concepts in the official guide and reviewed against the AWS documentation. If one reminds you of something you saw elsewhere, it's because concepts repeat, not questions. Don't share or ask for real questions: it violates the AWS Certification Program Agreement.

## How to use them

1. Read the scenario and the question.
2. Before opening the answer, apply the method: **scenario → need → elements → constraints → options from A to the last one**.
3. Open **"Show answer"**: each option comes with ✅ or ❌ and why, and a short **lesson** at the end.
4. Record your result in the [tracking table](#-tracking-table).

🔥 = **hard case**: there's a strong trap. Its answer includes the full analysis (need, elements, constraints and arguments that don't hold up).

## 📂 Questions by domain

The number of questions roughly follows each domain's weight on the exam.

| # | Domain | Weight | Questions | File |
|---|---|---|---|---|
| 1 | Detection | 16 % | Q1 – Q20 (20) | [01-detection.md](01-detection.md) |
| 2 | Incident Response | 14 % | Q21 – Q34 (14) | [02-incident-response.md](02-incident-response.md) |
| 3 | Infrastructure Security | 18 % | Q35 – Q53 (19) | [03-infrastructure-security.md](03-infrastructure-security.md) |
| 4 | Identity and Access Management | 20 % | Q54 – Q73 (20) | [04-identity-and-access-management.md](04-identity-and-access-management.md) |
| 5 | Data Protection | 18 % | Q74 – Q89 (16) | [05-data-protection.md](05-data-protection.md) |
| 6 | Security Foundations and Governance | 14 % | Q90 – Q100 (11) | [06-security-foundations-and-governance.md](06-security-foundations-and-governance.md) |

**Question types included:** multiple choice, multiple response ("choose 2" or "choose 3"), **ordering** (Q28, Q55) and **matching** (Q90), just like on the exam.

**New C03 topics covered:** Security Lake/OCSF (Q12), validating findings (Q19), FIS and Resilience Hub (Q33), Bedrock Guardrails (Q52), Verified Access (Q53), Roles Anywhere (Q68), Verified Permissions (Q69), masking data in logs (Q82), imported vs generated key material (Q81, Q83), multi-Region keys (Q29, Q84), Private CA (Q85), RCPs (Q98), declarative policies (Q99) and centralized root (Q100).

## 🔥 Hard cases

| Q | Case | File |
|---|---|---|
| Q21 | Mass downloads with stolen credentials | [02-incident-response.md](02-incident-response.md) |
| Q23 | Access keys pushed to a public repository (choose 2) | [02-incident-response.md](02-incident-response.md) |
| Q26 | The SSH session that survives isolation | [02-incident-response.md](02-incident-response.md) |
| Q28 | Ordering: a button to isolate from Security Hub | [02-incident-response.md](02-incident-response.md) |
| Q29 | The attacker's key that won't fully die | [02-incident-response.md](02-incident-response.md) |
| Q30 | Different permissions for simultaneous incidents | [02-incident-response.md](02-incident-response.md) |
| Q31 | The forensic instance that starts and shuts down | [02-incident-response.md](02-incident-response.md) |
| Q39 | Make the ALB accept traffic only from my CloudFront (choose 2) | [03-infrastructure-security.md](03-infrastructure-security.md) |
| Q54 | The Lambda that can't read its files | [04-identity-and-access-management.md](04-identity-and-access-management.md) |
| Q55 | Ordering: Identity Center with an external IdP | [04-identity-and-access-management.md](04-identity-and-access-management.md) |
| Q61 | Getting into an account in another organization (choose 2) | [04-identity-and-access-management.md](04-identity-and-access-management.md) |
| Q66 | Sharing an IPAM pool with only certain people | [04-identity-and-access-management.md](04-identity-and-access-management.md) |
| Q67 | KMS says no even though IAM says yes (choose 2) | [04-identity-and-access-management.md](04-identity-and-access-management.md) |
| Q80 | A token for a Lambda at the lowest cost | [05-data-protection.md](05-data-protection.md) |
| Q91 | Rules in every account and Config enabled in new ones (choose 2) | [06-security-foundations-and-governance.md](06-security-foundations-and-governance.md) |
| Q93 | Required tag with approved values | [06-security-foundations-and-governance.md](06-security-foundations-and-governance.md) |

## 📊 Tracking table

Record your correct answers on each attempt. If a domain falls below 70 %, go back to its file in [domains/](../domains/) before trying again.

| Domain | Questions | Attempt 1 | Attempt 2 | Attempt 3 |
|---|---|---|---|---|
| 1 · Detection | Q1–Q20 (20) | __ / 20 | __ / 20 | __ / 20 |
| 2 · Incident Response | Q21–Q34 (14) | __ / 14 | __ / 14 | __ / 14 |
| 3 · Infrastructure Security | Q35–Q53 (19) | __ / 19 | __ / 19 | __ / 19 |
| 4 · IAM | Q54–Q73 (20) | __ / 20 | __ / 20 | __ / 20 |
| 5 · Data Protection | Q74–Q89 (16) | __ / 16 | __ / 16 | __ / 16 |
| 6 · Governance | Q90–Q100 (11) | __ / 11 | __ / 11 | __ / 11 |
| **Total** | **100** | __ / 100 | __ / 100 | __ / 100 |

## 🔑 Quick answer key

<details><summary>Show the full key</summary>

| Q | A | Q | A | Q | A | Q | A |
|---|---|---|---|---|---|---|---|
| 1 | C | 26 | D | 51 | B | 76 | C |
| 2 | A | 27 | A | 52 | D | 77 | B |
| 3 | B | 28 | ordering | 53 | B | 78 | D |
| 4 | D | 29 | D | 54 | A | 79 | C |
| 5 | C | 30 | C | 55 | ordering | 80 | A |
| 6 | A | 31 | B | 56 | C | 81 | B |
| 7 | C | 32 | A | 57 | D | 82 | C |
| 8 | A, D | 33 | B | 58 | B | 83 | C |
| 9 | B | 34 | B, D | 59 | A, C | 84 | B |
| 10 | A | 35 | B | 60 | A | 85 | D |
| 11 | D | 36 | A, C | 61 | A, C | 86 | D |
| 12 | B | 37 | C | 62 | B | 87 | A |
| 13 | C | 38 | D | 63 | A | 88 | D |
| 14 | B | 39 | A, C | 64 | B, D | 89 | A, C |
| 15 | A | 40 | A, B | 65 | B, D | 90 | matching |
| 16 | D | 41 | A, D | 66 | C | 91 | A, D |
| 17 | D | 42 | B | 67 | A, C | 92 | C |
| 18 | D | 43 | C | 68 | C | 93 | D |
| 19 | C | 44 | C | 69 | D | 94 | C |
| 20 | A, C, E | 45 | B, D | 70 | B | 95 | A |
| 21 | B | 46 | A, C | 71 | A | 96 | D |
| 22 | C | 47 | A, D | 72 | D | 97 | B |
| 23 | B, D | 48 | A, C | 73 | C | 98 | C |
| 24 | A | 49 | A | 74 | B | 99 | A |
| 25 | C | 50 | B | 75 | A | 100 | D |
</details>

---

[⬅️ Back to main index](../README.md)
