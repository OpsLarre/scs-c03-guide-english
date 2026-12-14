# 🛡️ Study Guide: AWS Certified Security – Specialty (SCS-C03)

A **free** guide to prepare for the **AWS Certified Security – Specialty (SCS-C03)** exam, the version in effect since December 2, 2025. It is the material I used to prepare for the exam, organized so it works for you.

> 🇪🇸 Also available in Spanish: [guia-scs-c03](https://github.com/OpsLarre/guia-scs-c03)

It includes:

- **The official exam guide** explained, with one file per domain.
- **100 original practice questions**, with an explanation of every option and a short lesson.
- **17 hard cases** marked with 🔥, where the most tempting option is the wrong one.
- **A study methodology** based on real-world cases and questions that challenge your reasoning.
- **An AI coach** (a skill for Claude and a prompt for any AI) that gives you new cases and makes you defend every decision.
- **Reference material**: deep concepts, trigger words, recurring traps and in-scope services.

> ⚠️ **Unofficial material.** It is not affiliated with AWS and does not contain questions from the real exam: every question is a scenario written to practice concepts. For any technical doubt, the **official documentation** wins ([resources](reference/official-resources.md)). AWS changes its services often, so confirm anything important there.

---

## 📂 Repository structure

```
.
├── README.md                     ← you are here
├── domains/
│   ├── 01-detection.md                          (16 %)
│   ├── 02-incident-response.md                  (14 %)
│   ├── 03-infrastructure-security.md            (18 %)
│   ├── 04-identity-and-access-management.md     (20 %)
│   ├── 05-data-protection.md                    (18 %)
│   └── 06-security-foundations-and-governance.md (14 %)
├── questions/
│   ├── README.md                 ← index, tracking table and answer key
│   └── 01 … 06 (one file per domain, 100 questions in total)
├── hard-cases/
│   └── README.md                 ← the 17 🔥 cases and their lessons
├── methodology/
│   └── README.md                 ← how to study with real cases and challenging questions
├── skills/
│   ├── README.md                 ← how to install and use the coach
│   ├── scs-c03-coach/SKILL.md    ← skill for Claude
│   └── prompt-coach-scs-c03.md   ← the same coach to paste into other AIs
└── reference/
    ├── the-exam.md               ← format, profile, weights, C02 → C03 changes
    ├── deep-concepts.md
    ├── trigger-words.md
    ├── recurring-traps.md
    ├── in-scope-services.md
    └── official-resources.md
```

## 🗺️ Where to start

| If you want to… | Go to… |
|---|---|
| Know **how** to study | [methodology/](methodology/README.md) |
| Understand the exam (format, weights, what's new) | [reference/the-exam.md](reference/the-exam.md) |
| Study a domain | [domains/](domains/) |
| Practice with questions | [questions/](questions/README.md) |
| Go straight to the hardest traps | [hard-cases/](hard-cases/README.md) |
| Practice with an AI coach that challenges you | [skills/](skills/README.md) |
| Review the night before | [trigger words](reference/trigger-words.md) + [traps](reference/recurring-traps.md) |
| Understand the underlying "why" | [deep concepts](reference/deep-concepts.md) |

## 📊 Exam domains

| # | Domain | Weight | Theory | Questions | New in C03 |
|---|---|---|---|---|---|
| 1 | Detection | 16 % | [01-detection.md](domains/01-detection.md) | [Q1–Q20](questions/01-detection.md) | Security Lake, Route 53 Resolver logs |
| 2 | Incident Response | 14 % | [02-incident-response.md](domains/02-incident-response.md) | [Q21–Q34](questions/02-incident-response.md) | Validating findings, FIS, Resilience Hub |
| 3 | Infrastructure Security | 18 % | [03-infrastructure-security.md](domains/03-infrastructure-security.md) | [Q35–Q53](questions/03-infrastructure-security.md) | **Generative AI (OWASP LLM)**, OCSF, Verified Access |
| 4 | **Identity and Access Management** | **20 %** | [04-identity-and-access-management.md](domains/04-identity-and-access-management.md) | [Q54–Q73](questions/04-identity-and-access-management.md) | Verified Permissions, Roles Anywhere |
| 5 | Data Protection | 18 % | [05-data-protection.md](domains/05-data-protection.md) | [Q74–Q89](questions/05-data-protection.md) | Imported vs AWS key material, masking, Private CA |
| 6 | Security Foundations and Governance | 14 % | [06-security-foundations-and-governance.md](domains/06-security-foundations-and-governance.md) | [Q90–Q100](questions/06-security-foundations-and-governance.md) | RCPs, declarative policies, centralized root |

**Quick facts:** 65 questions (50 scored + 15 unscored) · 170 minutes · 750/1000 to pass · compensatory scoring · no penalty for wrong answers · types: multiple choice, multiple response, **ordering** and **matching**.

---

## 🧠 How to answer

For each practice question, answer in this order (it's the format of the [hard cases](hard-cases/README.md)):

1. **Scenario**: explain in your own words what is happening.
2. **Need**: what actually has to be achieved.
3. **Problem elements**: a short list of services, accounts and data.
4. **Constraints**: *least overhead*, *most cost-effective*, *no manual effort*, *temporary credentials*, *across the organization*…
5. **Options in order (A → last)**: each one with ✅ or ❌ and **why** it is or isn't the right fit.
6. **Lesson**: a short rule to remember.

### Template

```markdown
## Scenario
...
## Need
...
## Problem elements
- ...
## Constraints
- ...
## Option analysis
- **A.** ... ✅/❌ — because ...
- **B.** ... ✅/❌ — because ...
## Lesson
...
```

> 💡 **Practice it with AI.** The [SCS-C03 coach](skills/README.md) uses this method: it gives you original cases, asks you for the 6 steps and challenges your answer before giving you the verdict. Always verify its facts in the official documentation: AI makes mistakes too.

The [full methodology](methodology/README.md) explains the **Understand → Case → Defend → Verify** cycle, the 8 uncomfortable questions you should ask yourself on every case, the mistake log and optional labs.

---

## 📅 Study plan

### Priorities by weight and what's new

1. **IAM (20 %)**: policy evaluation, cross-account, Identity Center, Access Analyzer, ABAC.
2. **New in C03**: GenAI/Bedrock Guardrails, OCSF/Security Lake, data masking, imported vs generated key material, Private CA, centralized root, RCPs, declarative policies.
3. **Data Protection and Infrastructure (18 % each)**: KMS in depth, WAF/Shield/CloudFront, SG vs NACL.

### 2-week plan (about 3 hours a day)

This is a demanding plan, meant for people who already have AWS experience (for example, another certification). If you are just starting out, stretch it to 4–6 weeks.

| Day | Focus | Activity |
|---|---|---|
| 1 | Official guide | Read the index and [the-exam.md](reference/the-exam.md) and mark what you haven't mastered |
| 2–3 | IAM | Policy evaluation, SCPs/RCPs, boundaries and session policies, Identity Center, Roles Anywhere, Verified Permissions, Access Analyzer · [Q54–Q73](questions/04-identity-and-access-management.md) |
| 4–5 | Data Protection | KMS (key types, key policy, multi-Region, imported, XKS), CloudHSM, Secrets Manager, Object Lock, Backup Vault Lock, Private CA, masking · [Q74–Q89](questions/05-data-protection.md) |
| 6–7 | Infrastructure | WAF, Shield, CloudFront, Network Firewall, DNS Firewall, Verified Access, hybrid (DX, VPN, MACsec), Inspector, Session Manager, **Bedrock Guardrails** · [Q35–Q53](questions/03-infrastructure-security.md) |
| 8 | Detection | GuardDuty (all its protections), Security Hub, Security Lake, CloudTrail (org, data events, Lake), log destinations · [Q1–Q20](questions/01-detection.md) |
| 9 | Incident Response | Revoking sessions, isolation, forensic evidence, automation with EventBridge, FIS, Resilience Hub, ARC · [Q21–Q34](questions/02-incident-response.md) |
| 10 | Governance | Organizations (all policy types), Control Tower, Config, Firewall Manager, Service Catalog, Audit Manager, Artifact · [Q90–Q100](questions/06-security-foundations-and-governance.md) |
| 11 | Review | [Hard cases](hard-cases/README.md) + [reference](reference/) + a "change the constraint" session with the [coach](skills/README.md) |
| 12 | Mock exam 1 | The official practice exam on [AWS Skill Builder](https://skillbuilder.aws/). Write down your score **per domain** |
| 13 | Reinforcement | Review your 2 weakest domains in the documentation and redo their questions |
| 14 | Mock exam 2 | Repeat and confirm your pace (~2.5 min per question) |

### Exam-day tips

- Read **the last sentence first** (what they're asking) and then look for the **constraints**: *least overhead*, *most cost-effective*, *no manual effort*, *temporary credentials*, *across the organization*.
- First rule out the **impossible** options, then the ones that **fail a constraint**, and among what's left pick the **most native** one.
- In multiple response, the correct answers are usually **complementary**, not redundant.
- Flag doubtful questions and come back at the end: **never leave anything blank**.

---

## 🤝 Contributing

- **Found a mistake?** Open an *issue* with a link to the official documentation that backs it up.
- **Want to add a scenario?** Open a *pull request* using the template above. **Original** scenarios only: questions from the real exam or from "dump" banks are not accepted.

If this helped you, give the repository a ⭐ and share it with anyone preparing for the exam.

---

## 👋 Author

I passed the **AWS Certified Security – Specialty (SCS-C03)** and put this guide together with what helped me prepare for it. On TikTok I talk about how I prepared and share AWS and cloud security tips.

- 🎵 TikTok: [@cloudgusto](https://www.tiktok.com/@cloudgusto)

Questions or suggestions? Open an *issue* or message me on TikTok.

---

<sub>Unofficial material, not affiliated with Amazon Web Services. AWS and its service names are trademarks of Amazon.com, Inc. or its affiliates. The structure of domains, tasks and skills comes from the official SCS-C03 exam guide, summarized and explained. Last reviewed: December 2026.</sub>
