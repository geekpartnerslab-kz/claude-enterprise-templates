---
name: security-owasp
description: OWASP Top 10 (2021/2023) compliance check against every new or modified HTTP endpoint. Invoke after adding or changing any route. Blocks on missing authorisation, IDOR, injection, weak crypto, sensitive logging, unrestricted outbound calls, and other Top 10 violations.
---

# Security (OWASP Top 10) skill

## Trigger

Run **after** adding a new HTTP endpoint, after changing an existing
endpoint's authorization, after touching auth / session / crypto code,
and before opening a pull request.

## Scope

Read every file changed in the current branch. For each HTTP route,
walk the checklist below. Report per-endpoint findings.

## Checklist

### A01 — Broken Access Control
- [ ] Every endpoint has an authorisation annotation / guard / middleware
      declaring required roles or permissions. A missing guard is a
      BLOCKER.
- [ ] Every endpoint that operates on a resource identified by UUID
      performs an **ownership check**: the authenticated principal is
      verified to have access to the referenced resource via the
      data layer, not just by matching a URL path.
- [ ] Admin-only routes are segregated in a dedicated module / path
      prefix and guarded twice — at the filter and at the handler.
- [ ] `GET /collection/{id}` must never return a sibling's resource by
      accepting a guessable ID. Scope by tenant / org / project.

### A02 — Cryptographic Failures
- [ ] Passwords hashed with bcrypt (cost ≥ 12) or argon2id. Never MD5,
      SHA-1, SHA-256 alone, or plaintext.
- [ ] JWT signing key ≥ 32 bytes, sourced from environment, not
      checked in.
- [ ] Tokens and secrets are never interpolated into log statements or
      error responses.
- [ ] HTTPS only. No mixed content. HSTS header set.

### A03 — Injection
- [ ] All database queries go through parameterised APIs (JPA,
      prepared statements, Prisma, SQLAlchemy ORM mode). No string
      concatenation of user input into SQL.
- [ ] Input validation at the boundary — schema-driven (`@Valid`, Zod,
      Pydantic). Reject and return 4xx before touching the database.
- [ ] Output encoding: HTML rendered from user input is escaped by the
      templating engine; JSON responses are JSON-serialised, never
      assembled as strings.
- [ ] Command execution (`Runtime.exec`, `subprocess`) is forbidden on
      user-supplied paths. If unavoidable, use an allowlist and a
      library that takes an argv array, not a single shell string.

### A04 — Insecure Design
- [ ] Rate limits on `/auth/*` endpoints. Default: 5 attempts per 15
      minutes per identifier.
- [ ] Account lockout or progressive backoff after repeated failures.
- [ ] Password reset flow uses a single-use signed token with a short
      TTL (≤ 1 hour). Reset links invalidate on use.
- [ ] Enumeration-resistant responses: "if this email exists, you'll
      receive a reset link" — same response whether the account exists
      or not.

### A05 — Security Misconfiguration
- [ ] CORS origins explicit and minimal. No `*` in production.
- [ ] Management endpoints (actuator / metrics) expose only health
      and info publicly. Full details behind auth.
- [ ] Swagger / OpenAPI UI disabled or auth-gated in production.
- [ ] No default credentials — forbidden in seed data and in
      `.env.example`.
- [ ] Stack traces never returned to clients — global exception
      handler maps to structured error responses.

### A06 — Vulnerable and Outdated Components
- [ ] Dependency scan runs in CI. Use `mvn dependency-check`, `npm
      audit --audit-level=high`, `pip-audit`, or equivalent.
- [ ] Known-critical advisories block the merge. Patch bumps are
      applied before release.

### A07 — Identification and Authentication Failures
- [ ] Access tokens short-lived (≤ 15 min).
- [ ] Refresh tokens rotate on use; the previous refresh token becomes
      invalid on successful rotation.
- [ ] Logout invalidates the refresh token server-side.
- [ ] MFA path exists for privileged roles (may be disabled for v1 but
      the surface is reserved).
- [ ] Session fixation addressed — token rotates on privilege
      elevation.

### A08 — Software and Data Integrity Failures
- [ ] File uploads validate **content type by inspection**, not by
      extension or client-supplied MIME.
- [ ] Object storage access via pre-signed URLs with a short TTL.
- [ ] Uploaded file size bounded **before** processing. Streaming
      parsers with hard caps, not "read whole file, then check size".
- [ ] Signed artefacts (releases, packages) are verified on deploy.

### A09 — Security Logging and Monitoring Failures
- [ ] Logged: login success, login failure, logout, access denied,
      administrative actions, state changes on governance-relevant
      entities.
- [ ] Not logged: passwords, tokens, full card numbers, national IDs,
      secrets. Use a deny-list middleware or explicit redaction in the
      log formatter.
- [ ] Audit log persisted separately (append-only table) for actions
      that have real-world effects.
- [ ] Correlation IDs on every log line — a single request traceable
      across services.

### A10 — Server-Side Request Forgery
- [ ] Any endpoint that fetches a URL on the user's behalf uses an
      allowlist of hosts. No user-supplied host reaches `fetch` / HTTP
      client directly.
- [ ] Outbound calls go through a proxy or wrapper that enforces the
      allowlist at runtime — not via string inspection in controllers.
- [ ] Metadata services (`169.254.169.254`) are blocked at the egress
      layer and tested.

## Output format

```
[SECURITY] Endpoints reviewed: <n>  |  Status: PASS | WARNING | BLOCKER

A01  [✓] access control       — all endpoints guarded
A01  [✗] IDOR on GET /orders/{id} — ownership check missing   (BLOCKER)
A02  [✓] crypto               — bcrypt cost 12, JWT key 48 bytes
A03  [✓] injection            — JPA parameterised, Zod at boundary
A04  [!] rate limit missing on /auth/reset-password           (WARNING)
A05  [✓] misconfig
A06  [✗] npm audit: 1 critical vuln in <pkg>@<ver>            (BLOCKER)
A07  [✓] auth
A08  [!] upload bounds checked after read — stream with cap   (WARNING)
A09  [✓] logging
A10  [✓] no SSRF surface

Summary: 2 BLOCKERs, 2 WARNINGs.
```

## Escalation

BLOCKERs halt the merge. Fix and re-run. Every finding writes to
`.claude/reviews/security-<timestamp>.md` so the history of security
reviews is auditable.
