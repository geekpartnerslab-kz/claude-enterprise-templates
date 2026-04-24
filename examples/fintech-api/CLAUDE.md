# Acme Ledger — Claude Code Operating Rules

## 1. Project context

**Name:** Acme Ledger — fintech back office

**Domain:** Accounts and transfers for a regulated payments product.
Two user surfaces: a public REST API consumed by first-party clients,
and an internal admin web app for finance operations. "Done" means
PCI-DSS-aligned, auditable, and able to reconcile every penny to a
signed daily ledger.

**Standards / regulations:** PCI-DSS SAQ-D scope for the API that
touches card references; GDPR for personal data; SOC 2 controls for
change management.

**Source of truth for requirements:** `docs/technical-requirements.md` —
every feature referenced as `REQ-XXX` in code or commits must exist
there.

## 2. Autonomy contract

Claude Code operates without asking for confirmation inside this
repository once the work is scoped. In particular:

- Do **not** pause to ask for permission to create branches, write
  files, or install declared dependencies.
- Do pause before destructive shared-state actions: force-push to
  `main`, data-destroying migrations, deleting external resources
  (S3 buckets, Kafka topics, secrets).
- When in doubt about scope, default to implementing the narrower
  interpretation and surface the question in the final summary.
- Record every non-trivial decision in `.claude/decisions/NNN-<slug>.md`
  with one paragraph of reasoning.

## 3. Skills

| Skill | Trigger |
|---|---|
| `architect` | Before writing the first line of a new module |
| `product-analyst` | Before implementing any feature tied to a `REQ-XXX` |
| `code-reviewer` | After completing a class / component |
| `security-owasp` | After adding or changing any HTTP endpoint |
| `qa-engineer` | After finishing a module |
| `spec-validator` | End of every phase |
| `uiux-designer` | Before implementing a new admin UI screen |

A BLOCKER from any skill halts the current task.

## 4. Technology stack

| Layer | Technology | Version |
|---|---|---|
| Backend runtime | Node.js LTS | 20.x |
| Backend framework | NestJS | 10.x |
| Persistence | Prisma ORM | 5.x |
| DB migrations | Prisma Migrate | 5.x |
| Database | PostgreSQL | 16 |
| Security | NestJS Passport + JWT (jsonwebtoken) | latest |
| Messaging | NATS JetStream | 2.10 |
| File storage | MinIO (S3-compatible) | latest |
| API docs | NestJS Swagger module | latest |
| Admin frontend | Next.js | 14 App Router |
| UI components | Tailwind CSS + shadcn/ui | 3.x / latest |
| State (client) | Zustand | 4.x |
| State (server) | TanStack Query | v5 |
| Forms | React Hook Form + Zod | 7 / 3 |
| Testing (BE) | Jest + Supertest + Testcontainers | latest |
| Testing (FE) | Vitest + Playwright | latest |
| Build | pnpm workspaces | 9 |
| Infrastructure | Docker + Docker Compose | latest |

## 5. Prohibited technologies

- **Redis / memcached** — pushes caching decisions out of the domain
  into a sidecar that's always "someone else's problem". Use Postgres
  materialised views and HTTP Cache-Control headers.
- **Express / Fastify in front of NestJS** — pick one HTTP framework.
  NestJS wraps them; do not add a second.
- **Mongoose / MongoDB** — this is a double-entry ledger; use a
  relational store with proper constraints.
- **Moment.js** — use native `Temporal` or `date-fns`. Moment is
  archived.
- **Any ORM other than Prisma** — we standardised. A second ORM fractures
  the data access layer.

## 6. Architecture rules

All modules follow Clean Architecture:

```
Domain ──▶ Application ──▶ Infrastructure ──▶ Presentation
```

1. **No upward imports.** `domain/` depends on nothing outside the
   module.
2. **Controllers route, nothing more.** No business logic, no
   repository access.
3. **Entities are not DTOs.** Map through a Zod schema.
4. **Transactional boundary on the application layer only.** Use
   Prisma's `$transaction` at use-case entry.
5. **Bounded contexts communicate via events or HTTP.** No
   cross-module entity imports, no cross-schema joins.
6. **Every migration has a tested rollback.** Prisma Migrate by default
   — any hand-written SQL migration requires a paired down script.

## 7. Bounded contexts

| Module | Responsibility |
|---|---|
| `common` | API envelope, pagination, base DTOs, global error filter, request logger |
| `auth` | Identity, JWT rotation, API keys for first-party clients, MFA for admins |
| `accounts` | Customer accounts, balances, account-level limits |
| `transfers` | Intra-ledger transfers, external payouts, idempotency keys, reconciliation |
| `reporting` | Daily signed ledger export, monthly operator statements |
| `admin` | The Next.js admin frontend (separate workspace package) |

Each backend module owns its own Postgres schema (`auth`, `accounts`,
`transfers`, `reporting`). No `public` schema.

## 8. Security baseline

Every endpoint:

- Requires JWT (first-party API) or session + CSRF (admin UI).
- Passes an ownership check: the authenticated principal must own or
  be mapped to the account being touched. No path-parameter trust.
- Validates input with Zod at the NestJS pipe.
- Never returns stack traces.

Transfers specifically:

- **Idempotent by `Idempotency-Key` header.** Same key + same body
  returns the original result; same key + different body returns 409.
- **No partial state.** Every transfer either settles or doesn't.
- **Audit events fire on every state change** — emitted to NATS
  `transfers.events` topic and persisted to `audit_log` in one Prisma
  transaction.

## 9. Testing requirements

- Unit: ≥ 85% coverage on application layer (higher than default
  because this is money).
- Integration: Testcontainers Postgres + NATS — full happy-path and
  idempotency-replay test for every transfer type.
- E2E: Playwright against the admin UI covering every operator-facing
  flow.
- **Ledger invariant test** runs on every push: sum of all debits
  equals sum of all credits, per account and in total.

## 10. Token-limit recovery protocol

When approaching the context limit mid-module:

1. Write `.claude/progress.md` with current module, completed steps
   `[x]`, in-progress `[~]`, remaining `[ ]`.
2. Commit.
3. Next session: read `.claude/progress.md` first, resume from the
   first `[~]` or `[ ]`.

## 11. Definition of done

A module is done when all of:

- All `REQ-XXX` mapped to the module are implemented.
- `architect` → PASS, `code-reviewer` → 0 BLOCKERs,
  `security-owasp` → 0 BLOCKERs, `qa-engineer` → green,
  `spec-validator` → no placeholders, coverage not below target.
- Swagger docs every public endpoint.
- The ledger invariant test is green.

Partial modules do not merge.
