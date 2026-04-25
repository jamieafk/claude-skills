# drift-guard

Detect and fix drift between a repo's stated rules and its actual implementation. The problem isn't code quality — it's that a project's self-description (CLAUDE.md, skill docs, prompt files, schemas) diverges from reality as features are added, renamed, or retired.

## Usage

```
/drift-guard
/drift-guard analysis-only
/drift-guard apply
```

**When to run:** after a feature or refactor, before merging a PR, periodic maintenance, or any time you suspect docs and code have drifted apart.

**Modes:**
- `analysis-only` — report findings, no edits.
- `diff-only` (default for hot surfaces like CLAUDE.md, prompts, voice rules) — produce literal proposed diffs, wait for approval.
- `apply` — write the fix directly. Only safe for deterministic drift (stale paths, broken imports, schema mismatches).

## What it actually does

1. **Classifies surfaces** as hot (actively loaded into sessions) vs. cold (archived/inventory).
2. **Builds a claim ledger** — extracts every behavioral claim from hot docs (`X loads Y`, `selector returns 12 items`, `field F exists`) and verifies each against the file/script/schema that actually implements it.
3. **Stale-noun sweep** — full-text grep for renamed fields, dead file paths, retired agent names, outdated counts.
4. **Surface-specific audits** — different checklists for application code (layering, contracts, enforcement) vs. prompt/pipeline repos (invocation contracts, schema drift, voice contamination).
5. **Repairs** — applies deterministic fixes inline; for hot prompts and instruction docs, produces a diff and waits.
6. **Verifies** — re-runs the claim's verification command after the fix.

## Install

From the repo root:

```bash
rsync -a drift-guard/ ~/.claude/ --exclude=README.md
```

Restart Claude Code. `/drift-guard` is now available.

## How it works

- `commands/drift-guard.md` — the slash command. Self-contained procedure: workflow, output format, and rules. No separate agent file.
