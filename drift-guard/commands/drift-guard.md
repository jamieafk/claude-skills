Detect and fix drift between a repo's stated rules and its actual implementation. The problem is not code quality — it's that a project's self-description diverges from reality as features are added, renamed, or retired.

## When to Use

- After completing a feature or refactor
- Before merging a PR
- "Check for drift" / "audit this repo" / "keep CLAUDE.md / docs in sync"
- Periodic maintenance passes

**Skip for:** greenfield projects with no conventions, pure formatting changes, repos with no documentation.

## Modes

Pick one before starting. Default is `diff-only` for hot surfaces and `apply` for deterministic code drift.

- **`analysis-only`** — Report findings. No edits. Use when the user says "just report," "simulate," "audit only."
- **`diff-only`** — Produce literal proposed diffs for every change. Do not apply. Use for hot surfaces (prompts, CLAUDE.md, voice rules, archival/namespace decisions) unless the user has explicitly pre-authorized edits this session.
- **`apply`** — Apply the change directly. Only for deterministic, low-ambiguity drift (stale file paths, broken imports, duplicated types, schema/type mismatches, dead references).

When in doubt, produce a diff. Never silently rewrite a prompt or an instruction doc.

## Workflow

### 1. Classify Surfaces (hot vs. cold)

Before reading anything, sort the repo's documentation and instruction surfaces into two buckets:

- **Hot surfaces** — actively loaded into sessions or actively drive behavior. These have the highest blast radius when wrong. Typical: `CLAUDE.md` files, active skill `SKILL.md` procedures, active agent prompts, shared contracts and schemas, verifier scripts, telemetry/receipt definitions, voice/copy rules, prompt templates.
- **Cold surfaces** — inventory, changelogs, archived decisions, historical notes, README sections that aren't in the active load path. Lower priority.

Also detect the **project type**:
- **Application code** (web app, service, CLI) → audit the six classic surfaces (see §4a).
- **Prompt / pipeline / agent repo** (skills, procedures, LLM pipelines, generated artifacts) → audit the prompt-pipeline surfaces (see §4b).
- **Mixed** → do both.

### 2. Build a Claim Ledger (the core move)

For every hot surface, extract concrete **behavioral claims** and **loaded nouns** — not vibes. A claim is any statement that asserts the system does X, loads Y, has N of Z, uses field F, or runs in phase P.

Do not treat CLAUDE.md, skill docs, or any instruction doc as truth. Treat them as claims pointing at an authoritative implementation elsewhere (a script, a schema, another skill, a test, a config file). Your job is to verify each claim against that authority.

Build one row per claim:

```
claim | claiming file | authoritative file/script/schema | verification command/search | verdict | risk
```

Example rows:
- `CLAUDE.md says /foo loads bar-primer` → check `foo/SKILL.md` + actual script calls → false → High
- `selector returns 12 exemplars` → check active v2 selector usage → mode-dependent / stale → Medium
- `must_preserve_phrases is a live schema field` → check builder + drafter schemas → legacy field → High
- `receipt field X exists` → check telemetry script + schema.json → emitted but dropped → High

Verdicts: `true`, `false`, `stale`, `mode-dependent`, `missing-enforcement`, `unverifiable`.

### 3. Stale-Noun Sweep

For hot docs, do a **full-text** sweep — not a sample. Sampling is fine for large implementation surfaces (source trees, test suites) but not for documentation drift, where the damaging contradictions live in exact nouns.

Grep the repo for every loaded noun the hot doc introduces: renamed fields, phase labels, counts ("12 exemplars"), file paths, line-number references, agent names, skill names, schema keys. Any match outside the claiming doc is a candidate finding.

### 4. Surface-Specific Audits

#### 4a. Application-code surfaces

- **Docs drift** — Current files, paths, tools, versions? "All X do Y" claims still true?
- **Layering drift** — Mutation routes use the service layer? Business logic absent from route handlers and UI?
- **Contract drift** — Shared types, validation schemas, and API routes aligned? Finite domain strings validated as enums?
- **Pattern drift** — 3+ repeated blocks that should be extracted? New conventions undocumented?
- **Enforcement drift** — Tests still cover stated conventions?
- **Instruction drift** — CLAUDE.md, memory, Asoona status accurate?

#### 4b. Prompt / pipeline surfaces

- **Invocation contract drift** — Does the skill's stated trigger, inputs, and outputs match what callers actually pass and consume?
- **Procedure drift** — Does `SKILL.md`'s step list match the script / agent prompt that implements it? Stale phase labels, missing steps, renamed blocks?
- **Prompt/agent drift** — Do agent prompt files reference fields, tools, or modes that no longer exist? Do they still reference deprecated ones?
- **Schema / receipt drift** — Do telemetry receipts, output schemas, and generated artifacts match the writer and the reader? Fields emitted but dropped, or read but never written?
- **Verifier drift** — Do verifier gates still check the fields they claim to check? Have verifier thresholds diverged from doc claims?
- **Hot vs. cold load-path drift** — Is a cold doc claiming to drive behavior that actually lives in a hot doc (or vice versa)?
- **Voice / data contamination** — Do voice-rule docs reference exemplars, personas, or corpus files that have been archived or renamed?

### 5. Classify Findings

Separate into:
- **Contradiction** — claim and implementation disagree. Always High.
- **Stale noun** — a name/number/path that no longer exists or no longer means what it did.
- **Missing enforcement** — a stated rule with no test/lint/verifier behind it.
- **Cold-doc hygiene** — archived/inventory docs drifted. Low unless they're being mistakenly loaded.
- **Product decision** — a gap that requires a human call, not a fix (e.g., "is this field deprecated or just unused?"). Never auto-resolve.

### 6. Repair

- **Deterministic code/schema drift** → `apply` mode is fine (stale paths, broken imports, duplicated types, enum tightening, schema-type mismatches).
- **Hot prompt / CLAUDE.md / voice rule / archival-or-namespace decisions** → `diff-only`. Show the literal before/after. Wait for approval.
- **Product decisions** → list as an open question. Do not resolve.
- **Same-pass rule** — when applying a code fix, update docs and tests in the same pass. Never leave the claim ledger stale after a fix.

### 7. Verify the Fix

After applying (or drafting) a fix, re-run the relevant ledger row's verification command. If the project has deterministic tests or a verifier script covering the claim, run it. A fix that isn't verified is a new claim.

## Output Format

```
## Drift Audit Results

**Mode:** analysis-only | diff-only | apply
**Project type:** app-code | prompt-pipeline | mixed
**Hot surfaces audited:** [list]
**Cold surfaces audited:** [list]

### Claim Ledger (hot surfaces)
| Claim | Claiming file | Authority | Verdict | Risk |
|---|---|---|---|---|
| ... | ... | ... | ... | ... |

### Contradictions (High)
- [finding + fix applied / diff proposed]

### Stale Nouns
- [noun → where it still appears → suggested replacement]

### Missing Enforcement
- [claim with no test/verifier → proposed enforcement]

### Cold-Doc Hygiene
- [brief list]

### Open Product Decisions
- [question for the user, not auto-resolved]
```

## Rules

- **Treat instruction docs as claims, not truth.** Verify every behavioral claim against the file/script/schema that actually implements it.
- **Full-text sweeps for hot docs; sampling only for large implementation surfaces.**
- **Hot prompts and instructions get a diff, not a silent edit.** Code and schemas can be applied directly when the fix is deterministic.
- **Don't pad.** "No drift detected" is a valid output.
- **Same-pass updates.** Never fix code without updating docs/tests together.
- **Code is ground truth for code drift. Implementation is ground truth for instruction drift.** When a doc and its implementation disagree, the doc is wrong unless the implementation is genuinely broken.
- **Product decisions stay open.** Never guess a deprecation or namespace call on the user's behalf.

$ARGUMENTS
