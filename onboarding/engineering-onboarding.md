# Engineering Onboarding Guide

**Maintained by:** Dimitar  
**Last updated:** April 2026  
**For questions:** #engineering-onboarding Slack

Welcome. This document gets you from zero to productive. It assumes you're joining as a backend or full-stack engineer. If you're frontend-only, the frontend section is still relevant but skip the Go/C# setup.

---

## Day 1: Access

Request via Nadia (#people-ops) before your start date:
- [ ] GitHub org: `mixpay-org` — ask Dimitar to add you to appropriate teams
- [ ] Azure Portal: Dimitar will create your account + assign Reader on prod, Contributor on dev
- [ ] 1Password: Nadia sends invite. Shared vaults: `Engineering`, `Dev Secrets`
- [ ] Slack: Nadia invite. Join: #engineering, #platform, #incidents, #deploys, #merchant-support
- [ ] Linear: ask Marco for your project assignment
- [ ] Datadog: Jan creates account (observability)
- [ ] PagerDuty: Jan adds you to shadow rotation (first 30 days, no primary pages)

---

## Day 1–2: Local environment

### Prerequisites

- Docker Desktop (or Colima on Mac)
- .NET 8 SDK (`brew install dotnet@8` or https://dot.net)
- Go 1.22+ (`brew install go`)
- Python 3.11+ (`brew install python@3.11`)
- Node 20+ (for frontend)

### Clone key repos

```bash
# Core
git clone git@github.com:mixpay-org/mixpay-payments-api.git
git clone git@github.com:mixpay-org/mixpay-admin-api.git
git clone git@github.com:mixpay-org/mixpay-frontend.git
git clone git@github.com:mixpay-org/mixpay-common.git  # OpenAPI contracts

# Your team's repos (ask Priya/Dimitar/Viktor which ones apply to you)
```

### Environment variables

Dev secrets are in 1Password vault `Dev Secrets` → `local.env template`. Copy to `.env` in each repo. Ask Dimitar if the template is out of date (it often is).

The payments API needs: `AZURE_SQL_CONN` (local MSSQL via Docker), `REDIS_URL` (local Redis), `JWT_SIGNING_KEY` (any string locally).

### Start dependencies

```bash
# From mixpay-payments-api directory
docker-compose up -d  # starts: mssql, redis, azurite (blob storage emulator)

# Run EF migrations against local DB
dotnet ef database update --project src/MixPay.Payments.Api

# Start the API
dotnet run --project src/MixPay.Payments.Api
# → http://localhost:5100, Swagger at /swagger
```

The dev data seeder (`DevDataSeeder.cs`) creates a test merchant, test API key, and sample payment links automatically in dev mode.

### Running tests

```bash
cd mixpay-payments-api
dotnet test --filter "Category!=Integration"  # fast tests only

# Integration tests require local DB:
dotnet test  # runs everything, including integration (slower)
```

Note: two integration tests are currently marked `[Fact(Skip = "...")]` — they need TestContainers setup, which isn't configured yet. See: `tests/.../Integration/PaymentLinksIntegrationTests.cs`.

---

## Week 1: Architecture overview

Read these in order:

1. `mixpay-docs/architecture/system-overview.md` — big picture (slightly stale on Redis, but the rest is accurate)
2. `mixpay-docs/onboarding/architecture-primer.md` — how checkout works end to end
3. `mixpay-docs/architecture/service-catalog.md` — what each service does, ports
4. `mixpay-docs/adrs/README.md` — ADR index. Read ADR-012, ADR-015, ADR-019 for context on decisions people will reference
5. `mixpay-docs/retros/` — read all 5 retros (2021–2025) to understand the company history

---

## Who to ask for what

| Area | Person | How |
|------|--------|-----|
| C# payments / ledger / admin | Viktor | Slack DM or #payments-core |
| Go exchange connectors | Priya | #connectors |
| Go pricing / platform infra | Dimitar | #platform |
| Python custody / compliance | Priya (custody), Elena (compliance) | #connectors or #compliance |
| Azure infrastructure / CI | Jan | #platform |
| Frontend (React) | Marco knows context, Dimitar for tech | #frontend |
| Compliance / legal questions | Elena | #compliance |
| Security questions | Rauf | #security |
| "What did we decide and why" | ADRs first, then ask Dimitar or Viktor | — |

---

## First PR checklist

Before your first PR:
- [ ] CI passes (build + tests)
- [ ] `dotnet format` / `go fmt` / `black` run (depending on service)
- [ ] No new compiler warnings added
- [ ] If adding an endpoint: OpenAPI contract updated in `mixpay-common`
- [ ] If changing DB schema: EF migration added
- [ ] Assign Dimitar or Viktor as reviewer for first few PRs

---

## Things that will confuse you

- **System-overview.md says no Redis** — wrong, we re-added it (ADR-019). Ask Dimitar.
- **There's a `LegacyInvoiceService.cs`** — it does nothing, not registered in DI. Don't try to use it.
- **`HmacAuthMiddleware.cs` exists** — dead code, not registered. Superseded by service key auth.
- **`mixpay-api-legacy`** — the old Node.js monolith, decommissioned Nov 2025. Archived. Don't clone it for reference; the patterns are obsolete.
- **Two database query patterns** — EF Core for most things, Dapper for reporting queries. Both are intentional. See ADR-005 notes.
