# Example: Fintech API

A filled-in example showing how to adopt the templates for a mid-sized
fintech product — a payments and accounts-processing backend with a
light admin frontend.

Nothing in this directory is runnable code. It is the **documentation
scaffold** Claude Code reads before writing any application code in a
new repo.

## Layout

```
fintech-api/
├── CLAUDE.md                           ← project constitution (filled)
├── docs/
│   └── technical-requirements.md       ← TZ with real REQ-XXX entries
└── .claude/
    └── skills/                         ← symlink to top-level skills/
```

## What to copy for your own project

1. Copy `CLAUDE.md` to your repo root and update the `## 1. Project context`
   and `## 4. Technology stack` sections for your domain and stack.
2. Copy `docs/technical-requirements.md` to `your-project/docs/` and
   replace section 3 with your actual requirements.
3. Copy the top-level `skills/` directory (not this example's) to
   `your-project/.claude/skills/`.
4. Start Claude Code in your repo.

## What this example shows

- A **real stack** declared, not placeholders (NestJS 10 + Prisma +
  Postgres + Next.js 14 + Playwright).
- A **real prohibited list** with rationales (no Redis — force
  engineers to push caching decisions into the DB/CDN layer; no
  Express in front of NestJS — one HTTP framework).
- **Five bounded contexts** mapped to modules, each with its own
  Postgres schema.
- **Nine `REQ-XXX` items** spanning auth, accounts, transfers, and
  reporting — each with Given/When/Then acceptance criteria and an
  explicit edge-case list.
- A **phased plan** that builds infra → auth → accounts → transfers →
  reporting, with Docker Compose green before any domain code.

The example is intentionally compact — a real TZ at this depth for a
full fintech product runs to a few hundred `REQ-XXX` entries. The
structure remains the same; only the number grows.
