# Claude Code skills

A small collection of slash commands and agents for [Claude Code](https://docs.claude.com/en/docs/claude-code/overview). Each one lives in its own folder.

## Skills

- **[boris-advisor](./boris-advisor)** — `/boris <question>`. Get strategic advice from a simulated Boris Cherny (creator of Claude Code) plus a panel of Anthropic colleagues. For workflow, architecture, and agentic-coding decisions.
- **[drift-guard](./drift-guard)** — `/drift-guard`. Detect drift between a repo's documentation/CLAUDE.md and what the code actually does. Produces a claim ledger and proposes fixes.

## Install

Clone the repo, then drop any skill into `~/.claude/` with one command:

```bash
git clone https://github.com/jamieafk/claude-skills.git
rsync -a claude-skills/boris-advisor/ ~/.claude/ --exclude=README.md
```

The same `rsync` line works for any skill folder — it merges whatever subfolders exist (`commands/`, `agents/`, etc.) into `~/.claude/`. Restart Claude Code and the slash command is available.

To install all skills at once:

```bash
for skill in claude-skills/*/; do
  rsync -a "$skill" ~/.claude/ --exclude=README.md
done
```

## Folder layout

```
claude-skills/
├── boris-advisor/
│   ├── README.md
│   ├── commands/boris.md          → installs to ~/.claude/commands/
│   └── agents/boris-advisor.md    → installs to ~/.claude/agents/
└── drift-guard/
    ├── README.md
    └── commands/drift-guard.md    → installs to ~/.claude/commands/
```

Each skill's subfolders mirror the install location under `~/.claude/`, so the install command is the same regardless of skill shape.
