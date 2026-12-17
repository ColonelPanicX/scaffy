# Agent Instructions Generator

_Paste this into your AI agent after filling out `agent-profile.md` (same directory)._

---

I've filled out `.collab/prompts/agent-profile.md` for this project.

Read it carefully and generate the agent instructions in the project root, as one file that
every agent shares:

- `AGENTS.md`: the instructions themselves. Codex and most other agents read it directly.
- `CLAUDE.md` and `GEMINI.md`: one line each, `@AGENTS.md`, so Claude Code and Gemini CLI load
  the same file. Edit `AGENTS.md` only.
- If any of these files already exist, merge what they say into `AGENTS.md` (ask me about
  conflicts) and reduce the others to the import line.
- If your agent reads some other file at session start, make it import or point to `AGENTS.md`.

scaffy's `.gitignore` keeps these files out of git by default. Leave that alone unless I say
otherwise.

**Guidelines for the file you generate:**

- Keep it practical and concise — every line should matter in a working session
- Lead with a one-line project summary, then tech stack, then key commands
- Pull conventions and guardrails directly from the profile — don't invent details
- Format for skimmability: short sections, bullets, code blocks for commands
- If the profile is sparse or ambiguous on something important, ask before generating
