# Claude Enterprise Templates

> Opinionated templates for running Claude Code **autonomously** on
> enterprise projects. Drop them into a new repo and Claude ships
> production-quality code with a disciplined review loop — without the
> constant "is this what you wanted?" pings.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE)
[![Claude Code](https://img.shields.io/badge/for-Claude_Code-C85250.svg)](https://claude.com/product/claude-code)
[![Templates](https://img.shields.io/badge/contents-CLAUDE.md_+_TZ_+_7_skills-0A84FF.svg)](#whats-in-this-repo)

---

## The problem

Claude Code is powerful on small tasks. It falls apart on multi-module
enterprise work for three reasons:

1. **No anti-patterns declared.** The model defaults to whatever is
   popular on GitHub. Without an explicit "do not use" list, it reaches
   for Redis, Camunda, or Spring State Machine even when your
   architecture forbids them.
2. **No staged review.** Security and QA get bolted on at the end,
   generating days of rework.
3. **No recovery from context limits.** Autonomous runs hit the token
   ceiling mid-module and restart from scratch.

## What this fixes

Three artefacts that plug directly into Claude Code's convention (a
`CLAUDE.md` at the repo root + skills under `.claude/skills/`):

- **`CLAUDE.md.template`** — the project constitution. Declares stack,
  forbids anti-patterns, sets Clean Architecture rules, defines the
  autonomy contract ("do not ask for permission to X"), and the token-
  limit recovery protocol.
- **`TZ_TEMPLATE.md`** — a universal Technical Requirements template.
  Four sections; the first three are fixed (skills, architecture,
  implementation order), section 3 is your domain.
- **`skills/`** — seven Claude Code skills with deterministic
  checklists and a PASS / WARNING / BLOCKER output format. A BLOCKER
  halts the task.

## Who this is for

- **Tech leads** introducing Claude Code to a team and tired of reviewing
  the same mistakes every day.
- **Architects** who want architectural decisions enforced by a running
  skill, not a hopeful Slack message.
- **Consultancies** standing up new client projects — drop this in, fill
  the placeholders, start building.

## What's in this repo

| Path | Purpose | Lines |
|---|---|---|
| [`CLAUDE.md.template`](./CLAUDE.md.template) | Project constitution | 191 |
| [`TZ_TEMPLATE.md`](./TZ_TEMPLATE.md) | Universal tech-requirements template | 261 |
| [`skills/architect.md`](./skills/architect.md) | Clean Architecture + SOLID + schema review | 108 |
| [`skills/product-analyst.md`](./skills/product-analyst.md) | Requirements → user stories + acceptance | 109 |
| [`skills/code-reviewer.md`](./skills/code-reviewer.md) | Backend + frontend quality gates | 136 |
| [`skills/security-owasp.md`](./skills/security-owasp.md) | OWASP Top 10 per endpoint | 145 |
| [`skills/qa-engineer.md`](./skills/qa-engineer.md) | Test pyramid + coverage gates | 106 |
| [`skills/spec-validator.md`](./skills/spec-validator.md) | Placeholder sweep + REQ coverage matrix | 98 |
| [`skills/uiux-designer.md`](./skills/uiux-designer.md) | Design-system + a11y + test-selectors | 138 |
| [`examples/fintech-api/`](./examples/fintech-api) | Filled-in example: small fintech API | — |

## The seven skills

| Skill | Triggered | Blocks on |
|---|---|---|
| `architect` | Before each module | Clean Architecture violations, SOLID breaks, bounded-context leakage, schema issues |
| `product-analyst` | Before each feature | Ambiguous requirements, missing acceptance criteria, undefined edge cases |
| `code-reviewer` | After each class / component | God classes, magic numbers, N+1 queries, untyped frontend, missing test IDs |
| `security-owasp` | After each new endpoint | OWASP Top 10 — access control, injection, weak crypto, sensitive logging, SSRF |
| `qa-engineer` | After each module | Coverage regression, missing E2E scenarios, flaky tests |
| `spec-validator` | End of every phase | `TODO`, `FIXME`, `MOCK`, placeholders, missing `REQ-XXX` coverage |
| `uiux-designer` | Before each UI component | Design-system drift, missing states, a11y violations |

## Why not just prompt Claude directly?

| Approach | Gets you | Breaks at |
|---|---|---|
| **Ad-hoc prompting** | Fast for scratch work | First multi-module project — model drifts between sessions |
| **`CLAUDE.md` alone** | Consistent stack & style | First rework cycle — security/qa get bolted on late |
| **`CLAUDE.md` + skills** | Staged review, blockers caught at source | Context limits on long runs |
| **This repo** | All of the above + token-limit recovery + a filled-in example | — |

The templates are not new ideas in isolation. The value is that the
pieces are shaped to fit Claude Code's conventions and proven on a real
autonomous enterprise build.

## Quick start — 3 commands

```bash
git clone https://github.com/geekpartnerslab-kz/claude-enterprise-templates
cp claude-enterprise-templates/CLAUDE.md.template your-project/CLAUDE.md
cp -r claude-enterprise-templates/skills your-project/.claude/skills
```

Then:

1. Open `CLAUDE.md` in your project, fill the `{{PLACEHOLDER}}` markers
   (project name, stack, prohibited technologies — the whole point is
   you declare these up front).
2. Copy `TZ_TEMPLATE.md` to `your-project/docs/technical-requirements.md`
   and replace section 3 with your domain requirements.
3. Start Claude Code in the repo.

A worked example (fintech API) lives in
[`/examples/fintech-api`](./examples/fintech-api) — `CLAUDE.md` is fully
filled in, `technical-requirements.md` has real `REQ-XXX` entries, and
the directory shows what a clean project start looks like.

## Token-limit recovery — the unusual part

Every skill file is designed so Claude can resume mid-module. When the
context window nears its limit:

1. Claude writes `.claude/progress.md` with the current module, completed
   steps `[x]`, the in-progress step `[~]`, and remaining `[ ]`.
2. On the next session, the first action is to read that file.
3. Claude resumes from the first `[~]` or `[ ]` — not from the start of
   the module.

This turns a 4-hour autonomous run from "hope you don't run out of
context" into a deterministic multi-session build.

## Provenance

These templates were distilled from the internal technical spec of a
real construction-ERP build. Every domain-specific detail (contract
standards, business rules, module names, industry jargon) has been
stripped. What remains is the procedural skeleton, which we have found
to generalise across banking, GovTech, and internal-tool projects.

## Roadmap

See [ROADMAP.md](./ROADMAP.md). Near-term:

- Stack-specific variants of `code-reviewer` (Go, Python, TypeScript
  monorepos) instead of the current Java/TS default.
- Skill for **migrations-safety** review (schema changes, backfills,
  reversibility).
- Skill for **observability-readiness** — every new service ships with
  logs, metrics, traces.
- More filled-in examples: banking API, GovTech portal, internal tool.

## Contributing

Issues, PRs, and especially new skills are welcome —
see [CONTRIBUTING.md](./CONTRIBUTING.md).

## License

[MIT](./LICENSE).

---

If these templates save your team a week, please ⭐ **star the repo** so
other engineering leads can find them.

Maintained by [Geek Partners Labs](https://geekpartnerslab.kz) ·
[GitHub org](https://github.com/geekpartnerslab-kz).
