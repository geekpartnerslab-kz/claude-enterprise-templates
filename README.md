# Claude Enterprise Templates

A set of opinionated templates for running Claude Code as an autonomous
implementation partner on regulated, enterprise-grade projects.

These templates are extracted from a real technical specification that was
designed to be executed by Claude Code end-to-end — from architecture
validation to testing, security review, and UI polish — with minimal human
intervention. The domain specifics have been removed. What remains is the
methodology: how to structure rules, skills, and specs so an autonomous agent
can ship production-quality code without constant supervision.

## What's in this repo

| Path | What it is |
|---|---|
| [`CLAUDE.md.template`](./CLAUDE.md.template) | Project-level "constitution" you copy to the root of a new repository. Declares stack, forbids anti-patterns, sets Clean Architecture rules, and wires in the skills below. |
| [`TZ_TEMPLATE.md`](./TZ_TEMPLATE.md) | Universal technical-requirements template. Four sections — skills, architecture, functional requirements, implementation order. The first three are fixed; section 3 is a placeholder you fill with your domain. |
| [`skills/`](./skills) | Seven Claude Code skills, one file each. Every skill has a clear trigger, a deterministic checklist, and a structured output format. Drop into `.claude/skills/` of a project. |

## The seven skills

| Skill | Triggered | What it blocks on |
|---|---|---|
| [`architect`](./skills/architect.md) | Before each module | Clean Architecture violations, SOLID breaks, bounded-context leakage, DB schema issues |
| [`product-analyst`](./skills/product-analyst.md) | Before each feature | Ambiguous requirements, missing acceptance criteria, undefined edge cases |
| [`code-reviewer`](./skills/code-reviewer.md) | After each class/component | God classes, magic numbers, N+1 queries, untyped frontend, missing test IDs |
| [`security-owasp`](./skills/security-owasp.md) | After each new endpoint | OWASP Top 10 violations — access control, injection, auth, logging, SSRF |
| [`qa-engineer`](./skills/qa-engineer.md) | After each module | Insufficient coverage, missing E2E scenarios, untested error paths |
| [`spec-validator`](./skills/spec-validator.md) | After each module | `TODO`, `FIXME`, `MOCK`, placeholders, missing REQ-XXX coverage |
| [`uiux-designer`](./skills/uiux-designer.md) | Before each UI component | Design-system drift, accessibility violations, inconsistent status colours |

## Why this exists

Off-the-shelf prompting works for small tasks. It falls apart on multi-module
enterprise work for three reasons:

1. **No anti-patterns declared.** The model defaults to whatever looks
   popular. Without an explicit "do not use" list, it will happily reach for
   Redis, Camunda, or Quartz even when your architecture forbids them.
2. **No staged review.** Security and QA end up bolted on at the end,
   generating days of rework.
3. **No recovery from context limits.** Autonomous runs hit token ceilings
   mid-module and restart from scratch.

This repository is the minimal scaffolding that solves those three problems.

## How to adopt in a new project

1. Copy `CLAUDE.md.template` to `<repo>/CLAUDE.md` and fill the marked
   placeholders (project name, domain description, stack, forbidden list).
2. Copy the contents of `skills/` to `<repo>/.claude/skills/`.
3. Copy `TZ_TEMPLATE.md` to `docs/technical-requirements.md` (or wherever
   your team keeps the master spec) and replace section 3 with your domain
   requirements.
4. Start Claude Code in the repo.

## Provenance

These templates were distilled from the internal Technical Requirements of a
real construction-ERP build (not disclosed). Identifying details — the
domain model, business rules, and contract-standard specifics — have been
stripped. What remains is the procedural skeleton, which we have found to
generalise across banking, GovTech, and internal-tool projects.

Maintained by [Geek Partners Labs](https://geekpartnerslab.kz).

## License

MIT — see [LICENSE](./LICENSE).
