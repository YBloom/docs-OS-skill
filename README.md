# docs-OS-skill

> A documentation operating system for AI-assisted repositories.

English | [中文](README.zh.md)

---

**The problem**: AI agents keep rereading the same stale files, guessing where issues live, and losing decisions to chat history. After a few implementation rounds, docs drift and agents drift with them.

**The fix**: a thin, layered doc system that tells agents what to read, what to skip, and when they must update docs — without generating a documentation site.

---

## What is Docs OS?

Docs OS separates five kinds of knowledge that typically blur together in a single README:

| Layer | Default path | What belongs there |
| --- | --- | --- |
| Agent routing | `AGENTS.md` | what to read, what to skip, what triggers doc updates |
| Workflow config | `docs/agents/` | issue tracker, triage labels, domain layout, Doc Impact rules |
| Shared language | `LANGUAGE.md` | project vocabulary and naming constraints |
| Current facts | `docs/facts/` | verified behavior that helps agents skip re-discovery |
| Durable decisions | `docs/decisions/` | choices that should survive refactors |

Optional layers: `.work/issues/` for local markdown issues, `docs/architecture/`, `docs/ops/`, `docs/terminology.md`.

## Without vs. With

| Without Docs OS | With Docs OS |
| --- | --- |
| Every agent re-scans README, `AGENTS.md`, `CLAUDE.md`, old context files, and memory | `AGENTS.md` routes the agent to exactly the right file |
| Facts, decisions, terminology, and work items live in the same place | each kind of knowledge has one home |
| Docs stay current only as long as the agent remembers to update them | Doc Impact is a docs-only hook that fires when documentation changes |
| Local solo projects get forced into GitHub-shaped workflows | local `.work/issues/` is a first-class option |
| `CONTEXT.md`, `docs/adr/`, and `.scratch/` conventions keep spreading | repair mode merges legacy setups without destroying them |

## Installation

```bash
npx skills add docs-os-init
```

Then invoke from inside any project:

```text
/docs-os-init initialize this repo
/docs-os-init audit
/docs-os-init repair
```

## Typical Flow

1. The skill scans the repository — tech stack, existing docs, git remote, domain terms.
2. It presents **one decision panel** instead of asking questions one at a time.
3. You confirm: issue tracker location, documentation shape, commit workflow.
4. The skill writes the minimum necessary files.
5. It verifies paths, duplicate entry points, and Doc Impact rules before finishing.

## Example Decision Panel

```md
## Docs OS Decisions

1. Issue tracker
Why it matters: agent skills need one place to read and write work items.
Detected: no remote found.
Recommendation: local `.work/issues/`.
Choices: GitHub Issues / GitLab Issues / local `.work/issues/` / other.
If accepted: write `docs/agents/issue-tracker.md`.

2. Documentation shape
Why it matters: determines whether the repo gets routing only or a full knowledge library.
Detected: no durable decision store.
Recommendation: Core.
Choices: Router / Core / Full / Repair.
If accepted: create `LANGUAGE.md`, `docs/facts/`, `docs/decisions/`, and workflow docs.

3. Commit workflow
Why it matters: some repos route commits through a local log rather than ad hoc messages.
Detected: no commit-log workflow found.
Recommendation: skip for now.
Choices: enable / skip / record existing custom workflow.
```

## Documentation Shapes

| Shape | Use when | What gets created |
| --- | --- | --- |
| **Router** | the repo only needs an agent entry point | `AGENTS.md` + `docs/agents/` |
| **Core** | most repos | Router + `LANGUAGE.md` + `docs/facts/` + `docs/decisions/` |
| **Full** | services, deployment traces, domain terms, architecture constraints | Core + architecture / ops / terminology / ADR |
| **Repair** | mixed conventions from older setups | merge duplicate entry points, preserve useful content |

## Doc Impact

Doc Impact is a documentation-only update hook.

Declare it when:
- documentation is created, changed, or deleted
- a change affects documentation but this run intentionally leaves it unchanged
- agent workflow rules, issue rules, terminology, facts, or decisions change

Do not require it for code-only changes, styling, tests, or internal details that don't affect docs.

## Compatibility with Engineering-Agent Workflows

`docs-os-init` works alongside engineering-agent workflows such as issue generation, triage, diagnosis, TDD, architecture review, and zoom-out planning. Those workflows need three repo-level answers:

- where issues live
- what triage labels mean
- where domain context and decisions live

Docs OS provides exactly those interfaces through `docs/agents/issue-tracker.md`, `docs/agents/triage-labels.md`, and `docs/agents/domain.md`.

This project is independent. If you publish a Docs OS setup, treat other engineering skills as compatible workflow patterns, not bundled upstream code. Write your own `docs/agents/*.md` files; do not vendor upstream templates without checking their license; do not imply official affiliation.

## Principles

- Default to `AGENTS.md` as the agent entry point
- Keep docs thin — no fake facts, invented terms, or empty future-facing guides
- Present all setup decisions in one panel
- Doc Impact is docs-only, never triggered by code changes
- Ask before enabling a commit-log workflow
- Treat older documentation initialization flows as migration sources, not competing formats

## License

MIT © [Ybloom / Yaobii](https://github.com/yaobii)
