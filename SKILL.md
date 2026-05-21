---
name: docs-os-init
description: "Initialize, audit, update, or repair a repo's Docs OS: AGENTS.md routing, docs/agents workflow config, LANGUAGE.md, docs/facts, docs/decisions, optional local issues, conditional architecture/ops/terminology docs, docs-only Doc Impact rules, and optional commit-log workflow. Use when bootstrapping long-lived agent documentation or merging older documentation setups."
---

# Docs OS Init

Initialize or update the thinnest useful project documentation system for agents.

Do not invent project facts, terms, decisions, servers, labels, or issues.

## Goal

Make future agents know:

- what to read
- what to skip
- where project language, facts, and decisions live
- where work items live
- when documentation must be updated
- whether commits follow a repo-specific log workflow

## Key Files

| File / Path | Role | Notes |
| --- | --- | --- |
| `AGENTS.md` | Agent entry point — routes agents to the right docs for each task | Primary entry file; create if missing |
| `docs/agents/issue-tracker.md` | Where work items live and how to read/write them | Required in all shapes |
| `docs/agents/triage-labels.md` | Canonical label vocabulary and their meaning | Required in all shapes |
| `docs/agents/domain.md` | Which Docs OS shape is installed and where each knowledge type lives | Required in all shapes |
| `docs/agents/doc-impact.md` | Trigger rules for documentation updates — docs-only, never for code changes | Required in all shapes |
| `LANGUAGE.md` | Shared project vocabulary and naming constraints | Core, Full only |
| `LANGUAGE-MAP.md` | Optional: maps the same concept across naming contexts (e.g., API field name vs UI label vs code identifier). Read it if present; do not create it. | Explore only |
| `docs/facts/` | Verified current behavior that helps agents skip re-discovery | Core, Full only |
| `docs/decisions/` | Durable decisions that should survive refactors | Core, Full only |
| `.work/issues/` | Local markdown issue tracker — use when no GitHub/GitLab remote is present | Optional |
| `.out-of-scope/` | Optional: records items explicitly ruled out of scope during triage | Optional, create only if triage flow needs it |
| `COMMIT-LOG.md` | Shared commit log — pending entries visible to all contributors | Optional, commit-log workflow only |
| `COMMIT-LOG.local.md` | Local-only draft commit log — gitignored, per-developer staging area | Optional, commit-log workflow only |
| `docs/architecture/` | Architecture constraints and ADRs — create only when evidence exists | Full only |
| `docs/ops/server-ops.md` | Deployment and server operations — create only when deploy traces exist | Full only |
| `docs/terminology.md` | Domain terms that are easy to confuse — create only when risk is real | Full only |

### Commit-Log Format

When a repo uses the commit-log workflow, `COMMIT-LOG.md` and `COMMIT-LOG.local.md` follow this structure:

```md
## Pending

- <type>(<scope>): <description>
  - <detail line>
  - affects: <paths>

## Done

- <completed entry> — <date>
```

`COMMIT-LOG.local.md` is gitignored and holds per-developer drafts. `COMMIT-LOG.md` is committed and holds entries ready to share. The single source of truth for a commit message is whichever file the repo's workflow designates — document this in `docs/agents/domain.md` when enabled.

## Mode

Infer the mode from the user request:

- `init`: create the missing Docs OS skeleton.
- `audit`: scan and report gaps only; do not write files.
- `update`: adapt an existing setup; ask only when existing conventions conflict.
- `repair`: fix a broken or mixed setup created by older documentation initialization workflows.

If unclear, default to `init`.

## Explore First

Read before writing:

- `AGENTS.md`, `CLAUDE.md`
- `LANGUAGE.md`, `LANGUAGE-MAP.md`
- `docs/agents/`
- `docs/facts/`
- `docs/decisions/`
- `docs/architecture/`
- `docs/ops/`
- `docs/terminology.md`
- `.work/issues/`, `.scratch/`
- `COMMIT-LOG.md`, `COMMIT-LOG.local.md.example`, `COMMIT-LOG.local.md`
- obvious commit scripts, package scripts, or repo docs that mention commits
- `git remote -v` and existing issue workflow, when available

Also detect:

- tech stack
- single service vs multi-service
- server/deploy traces
- domain terminology risk
- design-system docs
- existing ADRs or durable decisions

Do not show raw scan output. Show the distilled result.

## Defaults

- Entry file defaults to `AGENTS.md`.
- Do not ask which entry file to use during new initialization.
- If `AGENTS.md` exists, update it.
- If only `CLAUDE.md` exists, prefer creating `AGENTS.md` unless the user asked to update the existing setup.
- In `audit`, `update`, or `repair`, ask only when `AGENTS.md` and `CLAUDE.md` contain conflicting active agent instructions and the correct source of truth is unclear.
- Issue tracker recommendation depends on repo evidence:
  - GitHub remote -> recommend GitHub Issues.
  - GitLab remote -> recommend GitLab Issues.
  - No remote or solo/local repo -> recommend local markdown in `.work/issues/`.
- Doc Impact is docs-only: require it when documentation is created, updated, deleted, or intentionally left stale after a docs-relevant change. Do not require Doc Impact for ordinary code-only changes.
- Commit workflow is optional and must be chosen by the user.

## Docs Library Shapes

Use concrete options when asking the user what to install.

### Router

Use when the repo only needs a thin agent entry point.

Creates or updates:

- `AGENTS.md`
- `docs/agents/issue-tracker.md`
- `docs/agents/triage-labels.md`
- `docs/agents/domain.md`
- `docs/agents/doc-impact.md`

Does not create long-term project memory folders.

### Core

Default recommendation for most repos.

Creates or updates:

- everything in Router
- `LANGUAGE.md` for shared project language
- `docs/facts/README.md` for current behavior shortcuts
- `docs/decisions/README.md` for durable project decisions
- `.work/issues/.gitkeep` when local markdown issues are selected

Meaning:

- `LANGUAGE.md` holds vocabulary only.
- `docs/facts/` holds verified current behavior that helps agents move faster.
- `docs/decisions/` holds decisions that should survive refactors.
- `.work/issues/` holds actionable work items only.
- `docs/agents/` holds workflow configuration only.

### Full

Use when the scan shows real project complexity.

Creates or updates everything in Core, plus conditionally:

- `docs/architecture/architecture.md` or `docs/architecture/system-architecture.md`
- `docs/ops/server-ops.md`
- `docs/terminology.md`
- `docs/architecture/decisions/ADR-NNN.md`

Only create these when evidence supports them. Do not create empty future-facing guides.

### Repair

Use when the repo already has mixed conventions.

Actions:

- merge duplicate `Agent skills` blocks
- route older `CONTEXT.md`, `docs/adr/`, or `.scratch/` conventions into the chosen Docs OS layout
- preserve existing user content
- mark legacy paths as intentional only if the repo still uses them

## Decision Panel

After exploring, present all unresolved decisions at once. Do not ask one by one.

Each decision must include:

- a one-sentence explanation of why it matters
- detected evidence
- recommendation
- available choices
- what will change if accepted

Ask only the decisions that matter for this repo. Typical panel:

```md
## Docs OS Decisions

1. Issue tracker
Why it matters: agent skills need one place to read and write work items.
Detected: GitHub remote found.
Recommendation: GitHub Issues.
Choices: GitHub Issues / GitLab Issues / local `.work/issues/` / other.
If accepted: write `docs/agents/issue-tracker.md`.

2. Documentation shape
Why it matters: this decides whether the repo gets only routing docs or a long-lived facts/decisions library.
Detected: existing docs are light; no durable decision store.
Recommendation: Core.
Choices: Router / Core / Full / Repair.
If accepted: create `LANGUAGE.md`, `docs/facts/`, `docs/decisions/`, and workflow docs.

3. Commit workflow
Why it matters: some repos need commits to come from a local log instead of ad hoc messages.
Detected: no commit-log workflow found.
Recommendation: skip for now.
Choices: enable commit-log workflow / skip / record existing custom workflow.
If accepted: create or update commit workflow docs and templates.
```

Do not include an entry-file decision unless there is a real conflict.

## Write

Preserve existing content. Update in place; do not append duplicate blocks.

### AGENTS.md

Add or update one `## Agent skills` block:

```md
## Agent skills

### Issue tracker

[One-line summary]. See `docs/agents/issue-tracker.md`.

### Triage labels

[One-line summary]. See `docs/agents/triage-labels.md`.

### Docs OS

[One-line summary of selected shape]. See `docs/agents/domain.md`.

### Doc Impact

Documentation changes require a docs-only Doc Impact statement. See `docs/agents/doc-impact.md`.

### Commit workflow

[Enabled / skipped / custom]. See the commit workflow document if enabled.
```

### docs/agents

Create or update:

- `docs/agents/issue-tracker.md`: issue tracker choice and exact write/read rules.
- `docs/agents/triage-labels.md`: canonical triage roles and repo-specific labels.
- `docs/agents/domain.md`: Docs OS shape, consumer rules, and where language/facts/decisions live.
- `docs/agents/doc-impact.md`: docs-only trigger rules and output format.

Do not copy old `CONTEXT.md`, `docs/adr/`, or `.scratch/` assumptions unless the user chooses them.

### Long-Term Library

For Core or Full, create missing:

- `LANGUAGE.md`
- `docs/facts/README.md`
- `docs/decisions/README.md`

Keep them empty of fake facts. Use short instructions that say what belongs there.

### Local Issues

If local markdown issues are selected:

- create `.work/issues/.gitkeep`
- create `.out-of-scope/.gitkeep` only if the triage flow will record out-of-scope items locally
- document issue lifecycle in `docs/agents/issue-tracker.md`

### Conditional Project Guides

For Full or when updating a repo that already uses these guides:

- architecture guide only when architecture constraints exist or are needed
- ops guide only when deploy/server traces exist
- terminology guide only when domain terms can be confused
- ADR only when there is a real durable decision to record

### Commit Workflow

Ask before enabling.

If enabled, document:

- where pending commit notes live
- whether local-only logs are gitignored
- the single source of truth for commit messages
- whether whole-repo staging is allowed
- how version or release anchors are updated
- what happens after a successful commit

Only create scripts or templates when the user chooses this workflow.

## Verify

Before finishing:

- required files for the selected shape exist
- `AGENTS.md` has only one active `## Agent skills` block
- route references point to real files
- no fake facts, decisions, terms, servers, labels, or issues were created
- Doc Impact rules are docs-only
- commit workflow is either explicitly enabled, explicitly skipped, or documented as custom
- legacy paths are either removed from active instructions or marked intentional

## Output

Summarize:

- mode
- selected decisions
- files created
- files updated
- files intentionally left alone
- conflicts or TODOs
- Doc Impact only if documentation was changed

For `audit`, output gaps and recommendations only. Do not include Doc Impact unless audit documentation itself was written.
