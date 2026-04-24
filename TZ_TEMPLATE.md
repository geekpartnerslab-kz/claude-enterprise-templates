# {{PROJECT_NAME}} — Technical Requirements

**Version:** 1.0
**Audience:** Claude Code operating autonomously on this repository.
**Reading order:** `CLAUDE.md` first, then this file, then `.claude/skills/`.

This document is written to be executed, not just read. Every section ends
in concrete, testable criteria. If you cannot decide what to do from what is
written here, flag it as an ambiguity and proceed with the narrower
interpretation — do not ask.

---

## Section 1 · Skills

Seven specialised skills drive the implementation. Each one lives in
`.claude/skills/`, has a deterministic checklist, and returns
PASS / WARNING / BLOCKER. A BLOCKER halts the current task.

| # | Skill | Trigger |
|---|---|---|
| 1.1 | `architect` | Before writing the first line of a new module |
| 1.2 | `product-analyst` | Before implementing any feature tied to a requirement |
| 1.3 | `code-reviewer` | After completing a class / component |
| 1.4 | `security-owasp` | After adding or changing any HTTP endpoint |
| 1.5 | `qa-engineer` | After finishing a module |
| 1.6 | `spec-validator` | At the end of every phase |
| 1.7 | `uiux-designer` | Before implementing a new UI screen |

See each skill's own file for its checklist and output format.

---

## Section 2 · Technology stack and architecture

### 2.1 Stack

| Layer | Technology | Version |
|---|---|---|
| Backend runtime | {{Java 21 LTS / Node 20 / Go 1.22 / Python 3.12}} | |
| Backend framework | {{Spring Boot 3.3 / NestJS 10 / FastAPI}} | |
| Persistence | {{JPA + Hibernate 6 / Prisma / SQLAlchemy}} | |
| DB migrations | {{Liquibase / Flyway / Alembic}} | |
| Database | PostgreSQL 17 | |
| Security | {{Spring Security 6 + JJWT / Passport / own IDP}} | |
| Messaging | {{Kafka 3.6 / NATS / none}} | |
| File storage | {{MinIO / S3 / local}} | |
| API docs | OpenAPI 3 (auto-generated) | |
| Frontend framework | React 18 + TypeScript 5 | |
| Frontend build | Vite 5 | |
| UI components | Tailwind CSS 3 + shadcn/ui | |
| State: server | TanStack Query v5 | |
| State: client | Zustand 4 | |
| Forms | React Hook Form 7 + Zod 3 | |
| Testing backend | JUnit 5 + Mockito + Testcontainers | |
| Testing frontend | Vitest + Playwright | |
| Infrastructure | Docker + Docker Compose | |

### 2.2 Prohibited technologies

These are excluded deliberately. Each replacement is built inside the
modules declared in section 2.4 or in a cross-cutting service. Do not
reach for them even if a task would be faster with them — flag the
constraint in `.claude/decisions/`.

- {{e.g. Camunda or any external BPM engine — replaced by an in-repo
  workflow engine with user-editable templates}}
- {{e.g. Keycloak or any external IDP — replaced by an in-repo auth
  module with JWT and RBAC}}
- {{e.g. Redis and any other external cache — rely on DB indexes and
  HTTP cache headers}}
- {{e.g. Quartz Scheduler / Spring State Machine — use framework-native
  scheduling}}
- {{Add repository-specific bans with a rationale each.}}

### 2.3 Clean Architecture

Every module respects the layering:

```
Domain  ──▶  Application  ──▶  Infrastructure  ──▶  Presentation
```

| Layer | Package | What belongs here |
|---|---|---|
| Domain | `domain/` | Entities (aggregate roots), value objects (immutable), repository interfaces (not implementations), pure business services, domain events |
| Application | `application/` | One class per use case, request/response DTOs, mappers between DTOs and entities |
| Infrastructure | `infrastructure/` | Repository implementations, messaging producers/consumers, storage clients, external API adapters |
| Presentation | `presentation/` | Controllers — routing only, no business logic |

Hard rules (all enforced by the `architect` skill):

1. `domain/` imports nothing from `infrastructure/` or `presentation/`.
2. Controllers call use cases only; never repositories, never domain
   services directly.
3. Entities are never returned from controllers — map through a DTO.
4. `@Transactional` / transactional boundary lives on the application
   layer exclusively.
5. Cross-module access goes through DTOs or domain events, never via
   another module's entity.

### 2.4 Bounded contexts

Split the codebase into bounded contexts (Maven / pnpm / Python
packages — per stack). Suggested starting set for a mid-sized enterprise
system; adapt to your domain:

| Module | Responsibility |
|---|---|
| `common` | Shared primitives: API envelopes, pagination, base entity, exception handler, utilities |
| `auth` | Identity, authentication, authorisation, refresh tokens, organisation/user/role/permission model |
| {{domain-module-1}} | {{e.g. core transactional domain of your product}} |
| {{domain-module-2}} | {{e.g. reporting / execution / operations}} |
| {{domain-module-3}} | {{e.g. procurement / fulfilment / settlement}} |
| `workflow` | Workflow engine: user-editable approval templates, SLA monitor, scheduled jobs |
| `notification` | Notification templates, delivery log, user preferences, email/channel adapters |

### 2.5 Database schemas

Each module owns its own database schema. Cross-schema access is forbidden
except through repository interfaces exposed by the owning module.

```
auth          → users, roles, permissions, org_members, refresh_tokens
{{module}}    → {{tables...}}
...
workflow      → workflow_templates, workflow_instances, sla_config, job_config
notification  → notification_templates, notifications, delivery_log, prefs
```

### 2.6 Authentication and authorisation

- JWT access tokens, short TTL (15 min).
- JWT refresh tokens with rotation on use, long TTL (30 days).
- Logout invalidates the refresh token.
- Access-token claims: `sub`, `email`, `roles[]`, `permissions[]`,
  `org_id`, `exp`. Scope claims (e.g. project IDs) are app-specific.
- Role model is explicit — enumerate all roles and the permissions each
  grants in a project-specific file. Do not use free-form strings in
  code; use an enum or constant set.

### 2.7 Plugin / extension points

Declare the parts of the system that must remain replaceable. Each
extension point is an interface in `domain/`, with at least one
implementation in `infrastructure/`. Examples: payment providers,
identity providers, document-standard plugins, notification channels.

---

## Section 3 · Functional requirements

> **This section is domain-specific. Replace the scaffolding below with
> your actual requirements.** Every requirement gets a stable ID
> (`REQ-XXX`) so skills and commits can reference it. Each requirement has
> an explicit acceptance criterion stated in Given / When / Then form.

### 3.1 Authentication and user management

- **REQ-001** Users register via email + password with email
  verification.
- **REQ-002** Passwords are hashed with bcrypt, cost ≥ 12.
- **REQ-003** Failed login attempts are rate-limited (5 per 15 minutes
  per identifier).
- **REQ-004** Users reset forgotten passwords via a signed, single-use
  token with a 60-minute TTL.

### 3.2 {{Core domain area 1}}

- **REQ-NNN** {{description}}
  - Given {{preconditions}}
  - When {{action}}
  - Then {{outcome}}
  - Edge: {{empty data / unauthorised / concurrent modification / ...}}

### 3.3 {{Core domain area 2}}

_(repeat per domain area)_

### 3.X Non-functional requirements

- **Performance:** p95 response time for read-heavy endpoints ≤ {{N}} ms
  at {{N}} concurrent users.
- **Availability:** target {{99.x%}} monthly, with defined incident
  severity levels and response windows.
- **Data durability:** daily backups of `{{database}}`, retention
  {{N}} days, tested restore every {{N}} months.
- **Observability:** structured logs, request-scoped correlation IDs,
  counters and histograms for every external call.
- **Accessibility:** WCAG 2.1 AA for all customer-facing surfaces.

---

## Section 4 · Implementation order

### 4.1 Per-module workflow

For each module in the critical path:

1. Run `product-analyst` against the `REQ-XXX` items scoped to the
   module. Output `features/<module>.md` with user stories and
   acceptance criteria.
2. Run `architect`. Resolve all BLOCKERs before writing code.
3. Implement domain layer (entities, value objects, repository
   interfaces, domain services, domain events).
4. Implement application layer (use cases, DTOs, mappers).
5. Implement infrastructure layer (repositories, messaging, external
   adapters).
6. Implement presentation layer (controllers, request validation).
7. Run `code-reviewer` after each class.
8. Run `security-owasp` after each new endpoint.
9. Implement UI screens for this module. Run `uiux-designer` per screen.
10. Write unit tests (≥ 80% application-layer coverage), integration
    tests against Testcontainers, and Playwright E2E for all user flows.
11. Run `qa-engineer`. Green run on every layer.
12. Run `spec-validator`. Zero `TODO`/`MOCK`/`STUB` in production paths.
13. Update OpenAPI docs and README. Merge.

### 4.2 Phased plan

| Phase | Weeks | Deliverable |
|---|---|---|
| 0 | 0–1 | Docker Compose; build, test, lint pipelines green; empty `common` module; CI running the skill chain |
| 1 | 1–2 | `auth` module; API gateway with JWT filter; every subsequent endpoint protected from day one |
| 2 | 2–3 | {{first domain module}} — the module everything else depends on |
| 3 | 3–4 | `workflow` module (if your domain needs approvals) |
| 4 | 4–5 | {{next domain modules following dependency order}} |
| N-1 | | `notification` module; dashboard; settings |
| N | | Full regression, security audit, spec validation, performance check, OpenAPI & README finalise |

### 4.3 Critical path

```
Infrastructure (Docker Compose)
  → Auth + API Gateway
  → {{foundational domain module}}
  → Workflow Engine (if in scope)
  → {{remaining domain modules in dependency order}}
  → Notification + Dashboard
  → Regression, security, spec validation
  → Release
```

### 4.4 Token-limit recovery

See `CLAUDE.md §11`. In short: write `.claude/progress.md`, commit,
resume from the first unfinished step on the next run.

---

## Section 5 · Deliverables at release

- [ ] All `REQ-XXX` implemented. `spec-validator` reports 100% coverage.
- [ ] CI pipeline green: build, lint, unit, integration, E2E.
- [ ] OpenAPI spec published; every public endpoint documented with
      request and response examples.
- [ ] README with local run, test, and deploy instructions.
- [ ] `.claude/decisions/` captures every non-trivial choice made.
- [ ] Security audit report from `security-owasp` attached to release
      notes.
- [ ] Performance report against the NFR targets in section 3.X.
