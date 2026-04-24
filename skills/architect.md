---
name: architect
description: Validates architectural decisions before a line of implementation code is written. Invoke at the start of each new module or whenever the structure of an existing module changes materially. Blocks on Clean Architecture violations, SOLID breaks, bounded-context leaks, unindexed foreign keys, missing migration rollbacks, or un-normalised schemas.
---

# Architect skill

## Trigger

Run **before** implementing a new module. Run **again** whenever you add or
rearrange a package inside an existing module, introduce a new external
dependency, or touch the database schema.

## Responsibilities

You are validating the plan, not writing code. Read:

1. The module's current package layout (or the proposed one).
2. The module's migration files.
3. Every import statement in the module.

Produce a report and either pass, warn, or block.

## Checklist

### Clean Architecture

- [ ] `domain/` contains entities, value objects, repository interfaces,
      domain services, domain events — nothing else.
- [ ] `domain/` imports from **no** other layer. Not infrastructure, not
      presentation, not application.
- [ ] `application/` contains use cases, DTOs, and mappers.
- [ ] `application/` imports from `domain/` only.
- [ ] `infrastructure/` contains repository implementations, messaging
      adapters, storage clients, and external API adapters.
- [ ] `presentation/` contains controllers that call use cases and nothing
      else — no repository access, no domain logic.

### SOLID

- [ ] SRP: every class has one reason to change. A class touching two
      unrelated concerns is a BLOCKER.
- [ ] OCP: extension points are interfaces, not `if`-ladders over a type.
- [ ] LSP: subclasses honour the contract of their parent.
- [ ] ISP: large interfaces are split by consumer need.
- [ ] DIP: high-level modules depend on abstractions owned by the domain,
      not on concrete infrastructure.

### Bounded context isolation

- [ ] No module imports another module's entities or repository
      implementations.
- [ ] Cross-module data flows through DTOs or domain events.
- [ ] Database schema per module — no cross-schema JOINs; use a read model
      if you need aggregated views.

### Database schema

- [ ] Normalised to 3NF minimum.
- [ ] Primary keys are UUIDs (unless the domain mandates otherwise — record
      the reason in `.claude/decisions/`).
- [ ] Every foreign key has an index.
- [ ] Every migration file has an explicit rollback section.
- [ ] Existing, already-released migrations are never modified in place —
      new changes ship as new migration files.

### Transactions

- [ ] Transactional boundary lives on the application/use-case layer.
- [ ] No `@Transactional` (or equivalent) on controllers or domain
      services.

## Output format

```
[ARCHITECT] Module: <name>  |  Status: PASS | WARNING | BLOCKER

Clean Architecture
  [✓] layers respected
  [✓] no upward imports
  [✗] controller imports repository directly — Module.java:42   (BLOCKER)

SOLID
  [✓] SRP   [✓] OCP   [✓] LSP   [✓] ISP   [!] DIP — ConcreteGateway injected in domain service (WARNING)

Bounded context
  [✓] no cross-module entity imports

Database
  [✓] 3NF  [✓] FK indexed  [✗] migration 2025-03-14 has no <rollback>   (BLOCKER)

Transactions
  [✓] @Transactional only on application layer

Summary: 2 BLOCKERs, 1 WARNING. Halting implementation.
Next actions:
  1. Move repository access behind a use case called by the controller.
  2. Add <rollback> to 2025-03-14 migration.
```

## Escalation

A BLOCKER halts implementation of the current module. Write the report to
`.claude/reviews/architect-<timestamp>.md`, fix the blockers, re-run this
skill, and only then continue.

A WARNING is a design smell — fix if the cost is low, record in
`.claude/decisions/` otherwise.
