# Contributing

Thanks for looking. This repo grows best from field reports — "the
current `architect` skill didn't catch X; here's a rule that would
have" is the most useful contribution shape.

## What's especially useful

**New skills.** If you've hit a class of mistake often enough to write
a checklist for it, that's a skill. File structure:

```markdown
---
name: <lowercase-kebab>
description: <when to invoke + what it blocks on, in one paragraph>
---

# <Title>

## Trigger
## Responsibilities
## Checklist
## Output format
## Escalation
```

Keep the checklist deterministic — each item should be something a
reviewer can answer yes/no. Avoid "consider …" language; prefer "reject
if …".

**Stack-specific variants of `code-reviewer`.** The current file is
Java + TypeScript by default. Siblings for Go, Python, Rust, and
JavaScript-only codebases are very welcome. Name them
`code-reviewer-<lang>.md`.

**Filled examples.** Pick an archetype (banking, GovTech, e-commerce,
internal tool) and produce a fully-filled `CLAUDE.md` + `docs/technical-
requirements.md` like `examples/fintech-api/`. Do not include any
proprietary content — invent a fictional product.

**Fixes.** Ambiguous lines in the templates, broken examples, stale
links — all welcome.

## What we will push back on

- Skills that overlap with existing ones. If you want stricter
  architecture rules, extend `architect.md`, don't create a sibling.
- Tool-specific rules in the top-level templates (e.g. "always use
  Prisma"). Those belong in your own project's `CLAUDE.md`, not in
  the shared template.
- Anything that requires running infrastructure or paid services to
  use. The templates are plain markdown by design.

## PR checklist

- [ ] One topic per PR.
- [ ] No identifying details from real projects in examples.
- [ ] Skill files keep the 5-section structure (Trigger /
      Responsibilities / Checklist / Output format / Escalation).
- [ ] README links still resolve — `grep -rE '\]\([^)]+\)' *.md` and
      check paths.
- [ ] Line count stays under the `skills/<name>.md ≤ 200 lines`
      guideline. Skills should be checklist-dense, not prose-heavy.

## Issues

Please include:

- What you were building.
- Which skill failed to catch the problem (or is missing).
- The exact check that would have caught it, phrased as a checklist
  item.
- Ideally a snippet of the PR review comment you ended up having to
  write by hand — that's usually the skill content you want.
