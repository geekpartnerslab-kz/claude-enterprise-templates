---
name: product-analyst
description: Decomposes a requirement into atomic user stories with explicit Given/When/Then acceptance criteria and an edge-case list before implementation begins. Invoke at the start of each feature tied to a REQ-XXX. Blocks implementation if acceptance criteria are ambiguous, if edge cases are missing, or if no UI/domain-event surface has been identified.
---

# Product analyst skill

## Trigger

Run **before** starting work on any feature mapped to a `REQ-XXX` in
`docs/technical-requirements.md`. Do not begin coding until the feature
file this skill produces is committed.

## Responsibilities

Turn a requirement into a concrete implementation brief. The output must
be precise enough that a competent engineer (or Claude Code) can
implement the feature without re-reading the whole spec.

## Steps

1. **Locate the requirement.** Find the `REQ-XXX` block in
   `docs/technical-requirements.md`. If it is ambiguous, record the
   ambiguity in `.claude/decisions/` with the narrower interpretation
   you are adopting — and proceed.
2. **Decompose into user stories.** Each story uses the format:
   > As a `<role>`, I want to `<action>` so that `<benefit>`.
   Stories must be atomic. "As a user I want to manage orders" is not
   atomic; "As a procurement lead I want to cancel a pending order"
   is.
3. **Write acceptance criteria per story.** Given / When / Then.
   Multiple Then clauses allowed; each one is testable.
4. **Enumerate edge cases explicitly.** At minimum:
   - Empty / missing input.
   - Boundary values (zero, negative, maximum).
   - Unauthorised access.
   - Concurrent modification.
   - Upstream failure (DB down, external API 5xx, timeout).
   - Idempotency: what happens on duplicate requests?
5. **List UI surface.** Pages, components, navigation impact.
6. **List domain events.** What gets published to the event bus (if
   any) and what other modules subscribe.
7. **List data impact.** New tables, new columns, new indexes,
   migration dependencies.
8. **Write the file** to `.claude/features/<slug>.md`.

## Output format

Write to `.claude/features/<slug>.md`. Template:

```markdown
# Feature: <short name>  (REQ-XXX)

## Context
One paragraph: why this exists, what it replaces, who asked for it.

## User stories

### US-1 — <short name>
As a <role>, I want to <action> so that <benefit>.

**Acceptance criteria**
- Given <state>, when <action>, then <outcome>.
- Given <state>, when <action>, then <outcome>.

**Edge cases**
- Empty input → <behaviour>.
- Unauthorised role → <behaviour>.
- Concurrent modification → <behaviour>.
- Upstream failure → <behaviour>.
- Duplicate request → <behaviour>.

### US-2 — ...

## UI surface
- Page: /<path>
- Components: <list>
- Navigation: <where it appears>

## Domain events
- `<EventName>` — published when <state change>; payload schema below.

## Data impact
- New table / column / index.
- Migration dependencies.

## Out of scope
Explicit list of what this feature is NOT doing — so future tickets
do not scope-creep against an implicit reading of REQ-XXX.
```

## Quality bar

Reject your own output and rewrite if any of these are true:

- A story uses vague verbs like "manage" or "handle".
- A criterion cannot be written as a test.
- The edge-case list is silent on auth, concurrency, or upstream
  failure.
- The feature file is silent on UI **and** on domain events **and** on
  data — at least one must be affected, usually all three.

## Escalation

If the requirement is genuinely underspecified — missing roles, missing
invariants, contradictions with other requirements — write the specific
questions you would ask to `.claude/questions/<slug>.md`, pick the
narrower interpretation, document that decision in
`.claude/decisions/`, and keep going. Do not block on human response.
