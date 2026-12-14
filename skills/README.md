# 🤖 SCS-C03 Coach: a skill to practice with AI

The **SCS-C03 coach** turns your AI assistant into a trainer that **challenges you**: it gives you original real-world cases from all 6 domains, makes you justify every decision with the 6-step method, plays devil's advocate and keeps a log of your mistakes. It's the repository's [methodology](../methodology/README.md), ready to use.

> It doesn't generate or "remember" real exam questions: everything is an original scenario for practicing concepts. As with any AI, **confirm in the official documentation** any facts you're going to rely on.

## What it can do

| Mode | What it's for | Example request |
|---|---|---|
| Real case | Solve a scenario with the 6-step method and get challenged | "give me a KMS case" |
| Defense | Attack the reasoning behind a question you already answered | "challenge me on Q61" |
| Change the constraint | See how the answer changes if you change one condition | "change the constraint" |
| Diagnostic | 12 quick questions to find your weak domains | "diagnostic" |
| Concept | Explain a topic with an analogy and check it with a mini case | "explain RCP vs SCP" |
| Mock exam | N questions in a row, no feedback until the end, with a score per domain | "mock exam of 10" |
| Mistake review | Go back over the mistakes from your session | "let's review my mistakes" |

## How to install it

### In Claude (claude.ai or the desktop app)

1. Download the [`scs-c03-coach`](scs-c03-coach/) folder (with its `SKILL.md` file inside) and compress it into a **ZIP**. The folder name must be `scs-c03-coach`.
2. Make sure code execution and file creation are enabled in Claude's settings.
3. Upload the ZIP from the skills section (depending on your version: **Plugins → Add → Upload plugin**, or **Customize → Skills → + → Upload a skill**). Check the [official skills guide](https://support.claude.com/en/articles/12512180-use-skills-in-claude) if the menu has changed.
4. Open a new chat and type: *"I want to practice for the SCS-C03"*.

### In Claude Code

Copy the folder to `~/.claude/skills/scs-c03-coach/` (or to `.claude/skills/` inside a project) and ask: *"use the SCS-C03 coach, give me an IAM case"*.

### In other AIs (ChatGPT, Gemini, etc.)

Open [`prompt-coach-scs-c03.md`](prompt-coach-scs-c03.md), copy all the text below the indicated line and paste it as the first message of a new chat (or into the custom instructions or the "Gem"/"GPT" you create).

## How to get the most out of it

- **Commit before seeing the solution.** The coach won't give it to you until you choose and justify.
- **Ask it to challenge you even when you're right.** A good answer with a bad justification is a mistake.
- **Combine it with the [100 questions](../questions/README.md):** solve one, then ask "challenge me on Q__" or "change the constraint".
- **Close each session with the summary** and move your mistakes to your [log](../methodology/README.md#5-mistake-log).

---

[⬅️ Back to index](../README.md)
