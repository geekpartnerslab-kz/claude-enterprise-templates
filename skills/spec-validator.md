---
name: spec-validator
description: Verifies that every REQ-XXX in the technical requirements is implemented, tested, and free of placeholders. Invoke at the end of every phase and before release. Blocks if any placeholder markers are present in production code, if any requirement lacks backend + frontend + tests, or if coverage drops below the declared target.
---

# Spec validator skill

## Trigger

Run at the end of every implementation phase, and as the final gate
before tagging a release.

## What it does

Two independent sweeps: **placeholder check** and **requirement
coverage matrix**.

## Placeholder sweep

Search the entire codebase (excluding tests, fixtures, and
documentation) for these markers:

- `TODO`
- `FIXME`
- `HACK`
- `XXX`
- `MOCK` (case-insensitive, as an identifier or comment)
- `STUB` (same)
- `HARDCODE` / `HARDCODED` / `hard-coded`
- `placeholder` (as an identifier or in production comments)
- `throw new UnsupportedOperationException` / `raise NotImplementedError`
- Any `.toDo` method, any dummy `return null` / `return {}` /
  `return []` that is documented as temporary.

For each hit:

- **PARTIAL** if the surrounding code has an intended implementation
  path and only the placeholder is missing logic — implement and remove
  the marker.
- **BLOCKER** if the hit reveals that a whole path was never built.
- **OK** only if the marker is inside a test fixture, a code sample in
  a markdown file, or a generated file explicitly excluded by the
  scan.

Write every finding to `.claude/reviews/spec-validator-<timestamp>.md`.

## Requirement coverage matrix

Parse `docs/technical-requirements.md`. For every `REQ-XXX`, find:

| Column | Source |
|---|---|
| Backend | At least one use case or domain service references the REQ |
| Frontend | At least one page or component references the REQ (via comment, Storybook entry, or test description) |
| Unit test | At least one test contains the REQ id |
| Integration / E2E | At least one integration or Playwright test references the REQ |

Mark each row `COVERED`, `PARTIAL`, or `MISSING`.

## Coverage delta

Read the previous release's coverage numbers from
`.claude/last-release-coverage.json` (written by the `qa-engineer`
skill on every release). Compare to current.

- Application-layer coverage must not drop below the declared target
  (usually 80%) — BLOCKER.
- Any application-layer coverage drop between successive releases is
  a WARNING; a drop of more than 2 percentage points is a BLOCKER.

## Output format

```
[SPEC VALIDATOR] Phase: <n>  |  Status: PASS | WARNING | BLOCKER

Placeholder sweep (4 hits)
  src/execution/IpcCalculator.java:142   FIXME       placeholder rounding     (BLOCKER)
  src/execution/IpcCalculator.java:210   TODO        integrate PriceIndex     (PARTIAL — implement now)
  src/ui/ProjectSettings.tsx:87          HACK        disable during demo      (BLOCKER)
  src/notify/EmailAdapter.java:55        MOCK        returns OK always        (BLOCKER)

Requirement matrix
  REQ-001 auth/login           ✓ BE  ✓ FE  ✓ UT  ✓ E2E   COVERED
  REQ-014 projects/create      ✓ BE  ✓ FE  ✓ UT  —       PARTIAL  (no E2E)
  REQ-027 procurement/cancel   —     —     —     —       MISSING  (BLOCKER)

Coverage
  app layer: 82.4%  (previous 83.1%, -0.7pp — WARNING)

Summary: 3 BLOCKERs, 1 WARNING, 1 PARTIAL.
Cannot release. Fix BLOCKERs, re-run.
```

## Escalation

Any BLOCKER halts the release gate. Write the report, fix each
finding, commit, re-run. `MISSING` REQs go back to `product-analyst`
for a feature file, then through the normal implementation cycle.
