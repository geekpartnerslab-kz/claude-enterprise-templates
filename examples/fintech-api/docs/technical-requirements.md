# Acme Ledger — Technical Requirements

**Version:** 0.1
**Audience:** Claude Code operating autonomously on this repository.

---

## Section 1 · Skills

See top-level [`skills/`](../../../skills/). Triggers and checklists as
declared there; no project-specific overrides.

---

## Section 2 · Stack and architecture

Declared in [`CLAUDE.md`](../CLAUDE.md) §4–§9. Not duplicated here.

---

## Section 3 · Functional requirements

Each requirement has a stable `REQ-XXX` id. Acceptance criteria are
written as Given / When / Then. Edge cases are enumerated per
requirement. No requirement is considered complete without unit +
integration + E2E coverage.

### 3.1 Identity and access

- **REQ-001 — First-party client authentication.**
  First-party API clients authenticate with an API key and an HMAC of
  the request body.
  - Given a valid API key and a matching HMAC,
    when the client calls any protected endpoint,
    then the request is served with the client's scoped permissions.
  - Edge: invalid HMAC → 401, rate-limited.
  - Edge: valid HMAC but key revoked → 401.
  - Edge: valid key on a replayed nonce → 401.

- **REQ-002 — Admin login.**
  Admin users authenticate with email + password + TOTP.
  - Given a user with MFA enabled,
    when they submit correct credentials and a valid TOTP,
    then a session cookie is issued with a 2-hour idle timeout.
  - Edge: 5 failed attempts in 15 minutes → account lockout with
    support-contact message.
  - Edge: TOTP code used previously within the window → reject.

### 3.2 Accounts

- **REQ-010 — Account creation.**
  An operator creates a customer account with currency and an optional
  daily limit.
  - Given an authorised operator,
    when they POST `/accounts` with `{ owner_id, currency, daily_limit_cents }`,
    then a new account is persisted with status `ACTIVE` and a fresh
    UUID, and a domain event `accounts.created` is published.
  - Edge: `owner_id` does not exist → 404.
  - Edge: `currency` not in the configured allowlist → 400.

- **REQ-011 — Balance read.**
  Reading a balance returns the canonical ledger sum, not a cached
  figure.
  - Given an account with recorded transfers,
    when any authorised caller requests the balance,
    then the response is computed from the ledger as of now with
    strong consistency inside the request's transaction.
  - Edge: account frozen → balance returned with status flag.

### 3.3 Transfers

- **REQ-020 — Intra-ledger transfer.**
  An operator or first-party client initiates a transfer between two
  accounts of the same currency.
  - Given two `ACTIVE` accounts in the same currency,
    when a transfer is requested with an `Idempotency-Key`,
    then both legs of the transfer are written atomically, sum of
    debits equals sum of credits, and the transfer id is returned.
  - Edge: same `Idempotency-Key` replayed with the **same** body → return
    the original result.
  - Edge: same `Idempotency-Key` replayed with a **different** body → 409.
  - Edge: source account frozen → 409 with reason.
  - Edge: destination currency mismatch → 400.

- **REQ-021 — Daily limit enforcement.**
  A transfer that would breach the source account's daily outbound
  limit is rejected.
  - Given a source account with a 1,000.00 daily limit and 950.00
    already sent today,
    when a transfer of 100.00 is requested,
    then the request returns 409 `limit_exceeded` with the remaining
    headroom in the body.
  - Edge: limit is per calendar day in the account's configured timezone.

- **REQ-022 — External payout.**
  A transfer targeted at an external bank account is queued via the
  `transfers.payouts` topic and settles asynchronously.
  - Given a validated payout instruction,
    when it is accepted,
    then the ledger records a pending debit against the source account
    and an acknowledgement id is returned. On settlement, a second
    event finalises the movement.
  - Edge: upstream payout provider fails → the pending debit is
    reversed; both events appear in the audit log.

### 3.4 Reporting

- **REQ-030 — Daily signed ledger export.**
  At 00:05 UTC, a CSV of the previous day's transfers is generated,
  hashed (SHA-256), and uploaded to the `reports` bucket under
  `ledger/YYYY-MM-DD.csv` with a detached signature under
  `ledger/YYYY-MM-DD.csv.sig`.
  - Given any day with or without transfers,
    when the job runs,
    then a file is produced (empty with header-only if there were no
    transfers), the hash matches a recomputed pass over the DB, and
    the signature verifies against the published public key.
  - Edge: job crashes mid-write → retry produces a new file; the old
    partial file is deleted.

- **REQ-031 — Operator statement.**
  An operator exports a customer's monthly statement as a PDF.
  - Given an operator with `reports:read` permission,
    when they call the statement endpoint for a customer and month,
    then a PDF is generated with the customer's name, the opening
    balance, every transfer in the period, and the closing balance.
  - Edge: requested month in the future → 400.
  - Edge: customer has no transfers in the period → still a PDF, with
    a clear "no activity" line.

### 3.X Non-functional requirements

- **Performance:** p95 latency ≤ 150 ms for read endpoints,
  ≤ 250 ms for transfer initiation (excluding external payout).
- **Availability:** target 99.95% monthly for the API; admin UI 99.9%.
- **Durability:** Postgres daily logical backups to S3 with 30-day
  retention; restore drill every 90 days.
- **Observability:** every HTTP request has a correlation ID, every
  transfer a trace across API → ledger → NATS → settler.
- **Accessibility:** admin UI meets WCAG 2.1 AA.

---

## Section 4 · Implementation order

### 4.1 Per-module workflow

Run the full loop (product-analyst → architect → domain → application
→ infrastructure → presentation → code-reviewer after each class →
security-owasp after each endpoint → UI → tests → qa-engineer →
spec-validator) for every module.

### 4.2 Phased plan

| Phase | Weeks | Deliverable |
|---|---|---|
| 0 | 0–1 | Docker Compose with Postgres + NATS + MinIO green; pnpm workspace; CI (lint + test) green on empty scaffolds |
| 1 | 1–2 | `auth` module: API-key + HMAC path, admin login + MFA |
| 2 | 2–3 | `accounts` module: create / read / list + balance |
| 3 | 3–4 | `transfers` module: intra-ledger transfers with idempotency and daily limits; ledger invariant test |
| 4 | 4–5 | `transfers` external payouts via NATS + settler |
| 5 | 5–6 | `reporting` module: daily signed export + monthly statement |
| 6 | 6 | Admin UI: accounts list, transfer details, statement downloads |
| 7 | 6 | Security audit, performance check, runbook, release |

### 4.3 Critical path

```
Infra (Docker Compose + CI)
  → auth
  → accounts
  → transfers (intra-ledger with idempotency)
  → transfers (external payout + settler)
  → reporting
  → admin UI
  → security + performance
  → release
```

### 4.4 Token-limit recovery

See [`CLAUDE.md`](../CLAUDE.md) §10.
