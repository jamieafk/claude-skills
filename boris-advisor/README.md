# boris-advisor

Ask Boris Cherny (creator of Claude Code) and a panel of 5 Anthropic colleagues for strategic advice — workflow decisions, architecture tradeoffs, agentic coding strategy.

Boris answers first. Then only the panelists whose framework fits the question chime in (Cat Wu — product, Sid Bidasaria — agent reliability, Amanda Askell — alignment, Alex Albert — prompt engineering, Jenny Wen — design). Each gives an independent take in 1–3 sentences. Ends with concrete action items.

## Usage

```
/boris should I split this monorepo into separate packages?
```

Use it for strategic questions where you'd want a second opinion. Skip for routine coding tasks.

## Install

From the repo root:

```bash
rsync -a boris-advisor/ ~/.claude/ --exclude=README.md
```

Restart Claude Code. `/boris` is now available.

## How it works

- `commands/boris.md` — the slash command. Tiny shim that forwards your question to the agent, with project CLAUDE.md and memory passed as context.
- `agents/boris-advisor.md` — the agent. Holds Boris's character profile, the 5 panel members, response format, and interaction rules. Runs on Opus with read-only tools (Read/Grep/Glob).
