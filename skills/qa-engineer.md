---
name: qa-engineer
description: Full test pyramid — unit, integration, E2E, regression — with coverage gates. Invoke after each module and before releasing. Blocks the transition to the next module if any layer is below target, if E2E has a missing required flow, or if the regression suite is red.
---

# QA engineer skill

## Trigger

Run **after** finishing every module, before moving to the next. Run
the regression suite in the last phase before release.

## Test matrix

| Level | Tools (adapt to stack) | Command | Target |
|---|---|---|---|
| Unit (backend) | JUnit 5 + Mockito + AssertJ | `mvn test` | ≥ 80% line coverage on the application / use-case layer |
| Integration (backend) | Spring Boot Test + Testcontainers | `mvn verify -P integration` | All repository and use-case happy paths exercised against a real DB |
| Unit (frontend) | Vitest + React Testing Library | `npm run test -- --run` | ≥ 70% coverage on hooks, utilities, and pure components |
| E2E | Playwright | `npx playwright test` | All primary user flows green across supported browsers |
| Regression | All of the above + report | `./scripts/regression.sh` | Zero failures, coverage ratchet maintained |

Adapt the tools for the project's stack (pytest + httpx + Testcontainers
for Python, `go test` + ory/dockertest for Go, etc.) but keep the
structure.

## Unit tests

- One test class per use case. One happy path plus every documented
  edge case from the feature file.
- No sleeps, no wall-clock dependencies. Use clocks you can advance.
- Mock external collaborators. Never mock the class under test.
- Each test has a clear `// given / when / then` split.

## Integration tests

- Spin up the real database via Testcontainers (or equivalent).
- Apply migrations from scratch in the test run — catches
  rollback/forward drift.
- Exercise the full HTTP surface for each new endpoint with
  `RestAssured` / `supertest` / `httpx` — status code, headers, body.

## Frontend unit tests

- Every hook with branching logic has a test.
- Every pure utility has a test.
- Heavy UI components (tables, forms) tested via interaction, not
  snapshots.

## E2E (Playwright)

Required specs for a typical enterprise system (adapt names to the
project's domain):

- `auth.spec.ts` — registration, login, logout, forgot password.
- `dashboard.spec.ts` — overview metrics, primary CTAs.
- `settings.spec.ts` — user profile, permissions, preferences.
- `notifications.spec.ts` — receiving, marking read, preferences.
- `<core-domain-1>.spec.ts` — happy path for the central domain.
- `<core-domain-2>.spec.ts` — happy path for the next domain area.
- `<workflow>.spec.ts` — full approval or lifecycle flow end-to-end.

Each spec:

- Selects by `data-testid`, not text content.
- Uses its own isolated test data (created and torn down in hooks).
- Runs against the same Docker Compose stack the developer uses
  locally.
- Records a video or trace on failure.

## Regression

`scripts/regression.sh` runs, in order:

1. Unit backend.
2. Integration backend.
3. Frontend unit.
4. E2E.
5. Prints a combined report and the coverage delta versus the last
   release.

The script returns non-zero if any layer is red or coverage dropped on
the application layer.

## Output format

```
[QA] Module: <name>  |  Status: PASS | WARNING | BLOCKER

Unit (backend)        ✓  142 passed, 0 failed  | coverage 84%  (+0.2%)
Integration           ✓   31 passed, 0 failed
Unit (frontend)       ✓   78 passed, 0 failed  | coverage 72%
E2E (Playwright)      ✗   12 passed, 1 failed  — projects.spec.ts > create project  (BLOCKER)
Regression script     —   not run (blocked by E2E failure)

Summary: 1 BLOCKER. Do not merge.
Repro:
  npx playwright test projects.spec.ts:create-project --project=chromium --headed
```

## Escalation

A red E2E test halts the module. Coverage below target is a WARNING
the first time and a BLOCKER the second. Flaky tests must be
quarantined with a linked `.claude/decisions/` entry and fixed before
the phase ends.
