# Agentire

Agentic infrastructure for the financial lifecycle — preventing delinquency
30–90 days in advance and autonomously managing post-delinquency recovery
with full regulatory compliance.

## What we ship

- **Sentinel** — pre-delinquency intervention engine (6-stage LangGraph)
- **Recovery Engine** — post-delinquency recovery state machine (7-state LangGraph)
- **Platform** — staff console, customer pay portal, partner portal
- **API** — unified backend, MongoDB, multi-rail payments
- **Marketing** — agentire.com

## Active repos

| Repo | Purpose |
|---|---|
| [agents.AG2026](https://github.com/Report2022ag/agents.AG2026) | Sentinel + Recovery Engine (Python/FastAPI/LangGraph) |
| [api.AG2026](https://github.com/Report2022ag/api.AG2026) | Core backend (Node/Express/Mongo) |
| [platform.AG2026](https://github.com/Report2022ag/platform.AG2026) | Staff/CEO dashboard (Next.js) |
| [pay.AG2026](https://github.com/Report2022ag/pay.AG2026) | Customer pay portal (Next.js, multi-tenant) |
| [partner.AG2026](https://github.com/Report2022ag/partner.AG2026) | Partner/reseller portal (Next.js) |
| [ai-api.AG2026](https://github.com/Report2022ag/ai-api.AG2026) | AI inference microservice (FastAPI) |
| [api.trigger.AG2026](https://github.com/Report2022ag/api.trigger.AG2026) | Background workers (Trigger.dev) |
| [web.AG2026](https://github.com/Report2022ag/web.AG2026) | Marketing site monorepo (Next.js) |
| [runbooks](https://github.com/Report2022ag/runbooks) | Ops + compliance documentation |

## Standards

All repos share:
- Strict typing (TypeScript strict / mypy strict)
- Lint + typecheck + tests on every PR (CI required)
- Branch protection (1 review minimum, dismiss stale on push)
- Dependabot weekly
- CodeQL + gitleaks on push
- Conventional commits
- See [CONTRIBUTING.md](https://github.com/Report2022ag/.github/blob/main/CONTRIBUTING.md)

## Security

Vulnerability disclosures: **security@agentire.com**
See [SECURITY.md](https://github.com/Report2022ag/.github/blob/main/SECURITY.md).
