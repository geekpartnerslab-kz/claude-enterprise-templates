---
name: code-reviewer
description: Static-quality review of freshly written backend and frontend code. Invoke after completing any class, component, or module. Blocks on God classes, magic numbers, N+1 query patterns, wrong injection style, untyped frontend code, inline styles, native table/dialog usage, and missing test selectors.
---

# Code reviewer skill

## Trigger

Run **after** completing a class (backend) or a component / hook / page
(frontend). Also run before opening a pull request.

Two independent checklists below — one per side of the stack. Apply the
relevant one to the files you just touched. If the project uses a stack
other than Java or TypeScript, translate the intent of each rule into
its idiomatic equivalent and record the translation in
`.claude/decisions/code-review-mapping.md`.

---

## Backend checklist (default: Java / Spring Boot)

### Class size and complexity
- [ ] Class ≤ 300 lines. 300–500 lines is a WARNING, > 500 is a BLOCKER.
- [ ] Method ≤ 30 lines. Extract before exceeding.
- [ ] Cyclomatic complexity of any method ≤ 10.

### Naming and literals
- [ ] No magic numbers or magic strings. Use constants or enums.
- [ ] No `System.out.println` / `print` / `console.log` left in
      production code. Use the project's logger.

### Dependency injection
- [ ] Constructor injection only. No field injection.
- [ ] Dependencies are `final`. No setter injection.
- [ ] No manual `new` on classes that should be injected.

### Transactions
- [ ] `@Transactional` on application/use-case layer only. Never on
      controllers, never on domain services.
- [ ] No transactional methods called from the same class (self-call
      bypasses the proxy — refactor).

### Persistence
- [ ] No N+1 queries. Use `JOIN FETCH`, `@EntityGraph`, or a projection.
- [ ] Pagination goes through the framework's pageable type; never
      `findAll()` on tables that can grow.
- [ ] Repositories return `Optional<T>` when the result may be absent.
      Null return is a BLOCKER.

### Exceptions
- [ ] Custom exceptions extend the appropriate base (`RuntimeException`
      for unchecked; document-worthy context in the message).
- [ ] No empty catch blocks. No `catch (Exception e) { /* ignore */ }`.
- [ ] No swallowing of `InterruptedException`.

### Controllers
- [ ] `@Valid` on every request body.
- [ ] Explicit HTTP status via `ResponseEntity` (or the framework's
      equivalent). No default 200 for created resources — use 201.
- [ ] Controllers do not access repositories — only use cases.

### Tests
- [ ] A unit test exists for every new public method on a use case.
- [ ] Tests use `AssertJ`-style readable assertions (or the project's
      equivalent).

---

## Frontend checklist (default: React + TypeScript)

### Types
- [ ] No `any` without a `// eslint-disable-line` comment **and** a
      justification in the line above. Untyped `any` is a BLOCKER.
- [ ] All component props typed via `interface` or `type`.
- [ ] API responses validated at the boundary (e.g. with Zod).

### Components
- [ ] No native `<table>`, `<tr>`, `<td>` — use the declared table
      component from the design system.
- [ ] No `window.confirm()`, `window.alert()`, `window.prompt()` — use
      the declared dialog component.
- [ ] No inline styles (`style={{...}}`) — Tailwind utility classes or
      component variants only.

### State and data
- [ ] Server state via the declared data-fetching library
      (e.g. TanStack Query), not ad-hoc `useEffect + fetch`.
- [ ] Client state via the declared store (e.g. Zustand); avoid
      scattering useState at top-level layouts.
- [ ] Async flows have:
  - [ ] a loading state (Skeleton / spinner per design system),
  - [ ] an error state with a retry action,
  - [ ] an empty state with a CTA.

### Forms
- [ ] React Hook Form + Zod (or the declared equivalent).
- [ ] Submit button disabled while the mutation is in flight.
- [ ] Server error surfaces into the form — not silently swallowed.
- [ ] Select components never use an empty string as a value — missing
      selection is represented explicitly.

### Testing selectors
- [ ] Every interactive element has a `data-testid`. Tests select by
      `data-testid`, not by visible text.

### Accessibility
- [ ] Icon-only buttons have an `aria-label`.
- [ ] Form inputs have explicit labels.
- [ ] Colour contrast ≥ 4.5:1 on text.
- [ ] Keyboard navigation works — focus is visible, tab order is
      logical.

---

## Output format

```
[CODE REVIEW] Files: <n>  |  Status: PASS | WARNING | BLOCKER

Backend
  <file>:<line>   BLOCKER   God class (520 lines) — split by responsibility
  <file>:<line>   WARNING   Magic number 28 — extract DEFAULT_TTL_DAYS
  <file>:<line>   BLOCKER   N+1 in loadOrders() — add @EntityGraph

Frontend
  <file>:<line>   BLOCKER   any[] used for API response — define a Zod schema
  <file>:<line>   WARNING   Missing data-testid on confirm button

Summary: 2 BLOCKERs, 2 WARNINGs.
```

## Escalation

BLOCKERs halt the review. Fix and re-run. WARNINGs: fix now if cheap, log
a follow-up task otherwise.
