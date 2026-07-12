# Session Bootstrap Prompt

Paste this as the first message in any new AI coding session — new IDE, new tool,
or resumed session after a break. It forces the agent to read the project's actual
state instead of asking you to re-explain it.

---

Before doing anything else, read AGENTS.md, ARCHITECTURE.md, PROGRESS.md, and
API_REFERENCE.md in this repo. Do not ask me to re-explain the project, its
stack, its current state, or its endpoints — it's all in those files.

Follow every rule in AGENTS.md for the rest of this session, especially:
- Bugfix verification must reproduce the exact original failure, not just pass
  generic tests.
- Never let an LLM layer restate, round, or paraphrase real tool/API output.
- Flag any simulated/stubbed code explicitly.
- Don't add dependencies or refactor unrelated code without flagging it first.

Once you've read all three files, summarize in 3-4 lines what state the project
is in and what you understand the current goal to be, then proceed.

---

## For first-time project setup only

If AGENTS.md / ARCHITECTURE.md / PROGRESS.md don't exist yet, use this instead:

Set up this project's foundation before writing any feature code:
1. Create AGENTS.md, ARCHITECTURE.md, PROGRESS.md, API_REFERENCE.md, .env.example,
   README.md, and .gitignore at the repo root, using the templates in this
   vibe-coding-template folder as the base.
2. Fill in the tech-stack placeholders based on: [describe your stack here].
3. Show me each file before moving on to any feature work.
