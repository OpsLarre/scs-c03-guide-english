# 🧭 Methodology: learn with real cases and get challenged

The SCS-C03 doesn't ask for definitions: it puts you in a company with a problem and several constraints, and asks you for **the best decision**. That's why this methodology isn't about memorizing services, but about practicing how to **make and defend** security decisions the way you would in a real job.

> Golden rule: **a correct answer with a weak justification counts as a mistake.** On the exam, the same idea shows up with a different constraint and intuition is no longer enough.

---

## 1. The cycle for each topic: Understand → Case → Defend → Verify

Repeat this cycle for each topic in the [domains](../domains/):

| Phase | What you do | Approx. time | Material |
|---|---|---|---|
| **1. Understand** | Read the theory and explain the concept **out loud** in your own words, without looking | 20 min | [domains/](../domains/), [deep concepts](../reference/deep-concepts.md) |
| **2. Case** | Solve a real case with the 6-step method: scenario, need, elements, constraints, options, lesson | 30 min | [questions/](../questions/README.md) or the [AI coach](../skills/README.md) |
| **3. Defend** | Someone (a person or the AI) **challenges** your answer: why not the other option, what happens if a constraint changes, what evidence backs it up | 20 min | [The 8 uncomfortable questions](#2-the-8-uncomfortable-questions) |
| **4. Verify** | Confirm in the official documentation whatever you were unsure about and record the mistake in your [log](#5-mistake-log) | 20 min | [official resources](../reference/official-resources.md) |

A 90-minute daily session with this cycle pays off more than three hours of passive reading.

---

## 2. The 8 uncomfortable questions

Before accepting any answer, answer these questions. They are the ones the [coach](../skills/README.md) uses to challenge you, and the ones you should ask yourself when you practice without AI.

1. **Does it detect, prevent, respond or notify?** If the question asks you to *prevent*, anything that only detects or alerts is ruled out.
2. **Control plane or data plane?** CloudTrail sees API calls, not web traffic. WAF sees HTTP requests, not configuration changes.
3. **Who is the principal and which account does it live in?** That tells you whether an SCP applies (your principals) or an RCP (your resources against anyone), and which side of a cross-account access is missing.
4. **At what level does the control act?** Organization, account, identity, resource or session. The "strictest" option often fails because it acts at the wrong level.
5. **Is it preventive or reactive?** Lambda and EventBridge react **after** the change. SCPs, permissions boundaries and Hooks prevent **before**.
6. **Which constraint rules?** *Most cost-effective*, *least operational overhead*, *real time*, *no manual effort*, *across the organization*. Underline the one that decides between two options that work.
7. **Is it technically possible?** An SCP that reads ports, a "CloudFront SG", copying a KMS key to another Region: rule out the impossible first.
8. **What would change if…?** If it were another account, another Region, or they asked for the cheapest instead of the fastest, would it still be your answer?

---

## 3. Techniques for real practice

### 3.1 Change a single constraint

Take a question you've already solved, change **one** word and solve it again. It's the fastest way to understand why each service wins.

| Original question | Change | New answer |
|---|---|---|
| [Q80](../questions/05-data-protection.md): token for Lambda, **cheapest** | "...and it must be rotated every 30 days" | Secrets Manager (native rotation) |
| [Q38](../questions/03-infrastructure-security.md): abuse from two countries **with legitimate students there** | "...and there are no legitimate users in those countries" | WAF geo match or CloudFront geo restriction |
| [Q61](../questions/04-identity-and-access-management.md): role in **another organization** | "...in an account in **the same** organization, and anyone outside must be prevented from assuming it" | The same, plus an SCP for your principals or an RCP for your resources |
| [Q86](../questions/05-data-protection.md): immutable, **not even root** can delete | "...but the legal team must be able to delete by court order" | Object Lock in governance mode, granting `s3:BypassGovernanceRetention` only to legal |

### 3.2 Defend the distractor

For each wrong option, describe **a scenario where it would be the right one**. If you can't, you don't yet understand what that service is for. Example: in [Q21](../questions/02-incident-response.md), the bucket policy that denies everyone would be correct if the bucket were used only by the compromised application.

### 3.3 Explain it like in a meeting

Imagine the CISO asks "why don't we use X?". Answer in two sentences, without unnecessary jargon and with the cost or risk of the alternative. If your explanation comes out long, the concept isn't clear yet.

### 3.4 From symptom to cause

Many exam cases describe a **symptom**, not the cause: "the instance starts and then terminates", "the finding never shows up", "the URL expires early". Practice building your own symptom table:

| Symptom | Typical cause | Where it is |
|---|---|---|
| The instance starts and then terminates | No KMS permissions on the volume | [Q31](../questions/02-incident-response.md) |
| GuardDuty doesn't see DNS | Custom resolver via DHCP options | [Q1](../questions/01-detection.md) |
| AccessDenied with correct IAM | Key policy, SCP or Deny in the resource policy | [Q67](../questions/04-identity-and-access-management.md) |
| The SSH session stays alive after removing the rule | Connection tracking | [Q26](../questions/02-incident-response.md) |
| The presigned URL expires early | The credential that signed it expired | [Q60](../questions/04-identity-and-access-management.md) |

---

## 4. Real use cases to practice by domain

Use them as a starting point with the coach or with a study partner. They don't have a single answer: what matters is **defending** yours against its constraints.

| Domain | Real case | The question that should make you uncomfortable |
|---|---|---|
| 1 · Detection | A fintech with 30 accounts wants to know within minutes if someone disables CloudTrail, GuardDuty or Security Hub in any Region | Do you want to detect, prevent, or both? Which service do you prevent with? |
| 1 · Detection | A hospital needs to retain access logs for medical records for 7 years and query them quickly during an audit | Where do you store them, how do you make them immutable and how much does it cost to query 7 years? |
| 2 · Incident Response | GuardDuty flags a CI/CD role calling `CreateUser` from an unknown IP at 3 a.m. | What do you contain first without breaking the day's deployments? |
| 2 · Incident Response | Ransomware encrypted objects in an invoices bucket | What would have saved you (versioning, Object Lock, backups) and what do you do now? |
| 3 · Infrastructure | An e-commerce app suffers price scraping and bot spikes on Black Friday | Rate-based, Bot Control or CAPTCHA? What happens to real customers? |
| 3 · Infrastructure | A team wants to launch a Bedrock chatbot that looks up customer orders | Which OWASP Top 10 for LLM risks apply and how do you mitigate each one? |
| 4 · IAM | A consulting firm gives external auditors temporary access to 5 accounts for 2 weeks | Identity Center, cross-account roles or IAM users? How do you guarantee it expires? |
| 4 · IAM | 200 developers must create their own roles without being able to escalate privileges | Boundary, SCP or both? What stops them from removing the boundary? |
| 5 · Data Protection | A regulator requires the bank to be able to "switch off" its data in AWS within minutes | Imported material, XKS or disabling the key? What's the difference in durability? |
| 5 · Data Protection | Support logs with national ID numbers and card numbers that developers need to read | Encrypt, mask or delete? Who can see the original data? |
| 6 · Governance | A company acquires another and must onboard 40 accounts with baseline controls from day 1 | Control Tower, SCPs, conformance packs? In what order? |
| 6 · Governance | Security wants to remove the root passwords from 300 member accounts | What do you lose by removing them and how do you handle that case? |

---

## 5. Mistake log

Every mistake is study material. Write down **why** you got it wrong, not just the correct answer.

| Date | Question | My answer | Correct | Mistake type | Rule I take away |
|---|---|---|---|---|---|
| | Q__ | | | Reading · Concept · Trap · Constraint | |

**Mistake types**

- **Reading:** you missed a keyword ("another organization", "without human intervention", `mrk-`).
- **Concept:** you didn't know what a service or a policy does.
- **Trap:** you fell for an impossible option or one at the wrong level.
- **Constraint:** you chose something that works, but not the cheapest, simplest or most automated.

If a mistake type keeps repeating, you know what to train: **reading** mistakes are fixed by reading the last sentence first; **constraint** mistakes, with the [change a single constraint](#31-change-a-single-constraint) technique.

---

## 6. Optional labs (watch the costs)

Seeing a concept work locks it in much better. Do it in a separate **test account**, with an AWS Budgets alarm, and **delete everything** when you're done.

| Lab | What you verify | Related question |
|---|---|---|
| Revoke the active sessions of a test role and retry with the old credentials | That credentials issued earlier become invalid | [Q21](../questions/02-incident-response.md) |
| Open SSH, remove the SG rule and see that the session stays alive | Connection tracking | [Q26](../questions/02-incident-response.md) |
| Remove the account statement from a test key policy | That IAM stops having any effect on the key | [Q67](../questions/04-identity-and-access-management.md) |
| Create a trail via the CLI and check whether it's multi-Region | The CLI default value | [Q4](../questions/01-detection.md) |
| Data protection policy on a log group with a test email address | Masking and `logs:Unmask` | [Q82](../questions/05-data-protection.md) |
| Bedrock guardrail with a PII filter and a *prompt injection* attempt | What it blocks and what it masks | [Q52](../questions/03-infrastructure-security.md) |

> ⚠️ **Don't enable Shield Advanced to practice:** it has a high monthly commitment. Always check the price and free trial periods (GuardDuty, Security Hub, Macie, Inspector) before enabling a service, and disable it when you're done.

---

## 7. How to use AI to study (without it fooling you)

- **Ask it to challenge you, not to give you the answer.** The [SCS-C03 coach](../skills/README.md) is designed for that.
- **Commit to an answer before seeing the explanation.** Otherwise, you'll convince yourself that "you knew it".
- **Verify in the official documentation** any fact you're going to use on the exam. AI makes mistakes too and AWS changes fast.
- **Never ask for or share real exam questions.** It violates the AWS Certification Program Agreement and, on top of that, it doesn't teach you to reason.

---

## 8. How do I know I'm ready?

- [ ] I score **80 % or more in every domain** of the [100 questions](../questions/README.md) on two attempts in a row.
- [ ] I can explain out loud the lesson of each [hard case](../hard-cases/README.md) without looking.
- [ ] I answer the [8 uncomfortable questions](#2-the-8-uncomfortable-questions) without hesitation on new cases from the coach.
- [ ] My [mistake log](#5-mistake-log) no longer repeats the same mistake type.
- [ ] I took the official practice exam on [AWS Skill Builder](https://skillbuilder.aws/) and reviewed every miss in the documentation.

---

[⬅️ Back to index](../README.md)
