# Roadmap

## Shipped (v0.1)

- [x] `CLAUDE.md.template` with autonomy contract, prohibited-tech
      section, Clean Architecture rules, token-limit recovery
- [x] `TZ_TEMPLATE.md` universal four-section structure
- [x] 7 skills: architect, product-analyst, code-reviewer,
      security-owasp, qa-engineer, spec-validator, uiux-designer
- [x] `examples/fintech-api/` filled-in example (NestJS + Prisma +
      Postgres + Next.js)
- [x] CONTRIBUTING, LICENSE, MIT

## Next (v0.2)

- [ ] **Stack-specific `code-reviewer` variants.** The current file
      defaults to Java + TypeScript; publish siblings for Go, Python,
      Rust, and TypeScript-only monorepos.
- [ ] **`migrations-safety` skill.** Reviews schema changes for
      reversibility, online-safety (concurrent index creation,
      backfill plans, chunked updates), and data-loss risk.
- [ ] **`observability-readiness` skill.** Every new service ships
      with logs, metrics, traces, and a dashboard template — enforced
      at module completion.
- [ ] **Banking API example.** Same depth as fintech-api but with
      core-banking conventions (core + GL + settlement schemas,
      regulatory reporting hooks).
- [ ] **GovTech portal example.** Public-service delivery shape:
      citizen-facing + operator-facing + integrations with state IS.

## Under consideration

- [ ] A companion CLI (`cet init <example>`) that scaffolds a new repo
      from a filled example in one command.
- [ ] A GitHub Action that runs the `spec-validator` and
      `security-owasp` skills as CI gates, not just on local Claude
      Code runs.
- [ ] Translation of the templates to Russian and Kazakh — the
      checklists translate cleanly, but the tone does not.

## Out of scope

- Hosted SaaS for these templates. They are plain files; there is no
  service to host.
- Prescribing a specific language server / IDE setup. Claude Code runs
  these skills regardless.
- Code generation that bypasses the skill loop. The whole point is that
  skills block low-quality output; generators that evade them defeat
  the purpose.

## How to request

Open an issue using the **feature request** template. The most useful
requests describe:

1. The specific failure mode you hit without the skill.
2. The check that would have caught it.
3. The output format the skill should produce.

That pattern is exactly how the current seven skills were written.
