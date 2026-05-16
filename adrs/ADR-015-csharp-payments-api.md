# ADR-015: Rewrite payments API in C# .NET 8

**Status:** Accepted  
**Date:** 2023-11-07  
**Author:** Viktor, Dimitar  
**Deciders:** Markus, Viktor, Dimitar, Elena

---

## Context

The Node.js monolith (ADR-001) is a 4,200-line Express application. It handles merchant auth, payment links, invoices (now transfers), checkout sessions, webhook dispatch, and reporting. It has no type safety, inconsistent error handling, and the test coverage is around 12% by line.

By mid-2023, new features took 3x longer to ship than expected because of unintended side effects in shared mutable state. We had three production bugs in Q3 that were caused by JavaScript type coercion.

The team skill set has shifted: Viktor and Dimitar joined in 2022, both with strong C# backgrounds. Priya's exchange connectors are in Go. The only people comfortable in the monolith's Node.js codebase are Markus and two engineers who have since left.

---

## Options considered

1. **TypeScript rewrite of monolith** — still Node.js, adds type safety. Rejected: doesn't fix the architectural issues, still no EF Core, migration complexity.
2. **C# .NET 8 greenfield** — new service, migrate traffic gradually. Chosen.
3. **Keep monolith, add tests** — rejected by Markus as "too slow, we'd be writing tests for code we're about to delete."

---

## Decision

Build `mixpay-payments-api` in C# .NET 8 (Minimal API). Scope:
- Merchant auth (JWT)
- Payment links
- Transfers (replacing invoices)
- Checkout sessions
- Conversion quotes
- Fee calculation
- Token catalog

The monolith continues to run in parallel. Traffic migrates gradually (see 2024-09-monolith-kill-plan.md).

---

## Technology choices

- **EF Core 8** + SQL Server — consistent with ADR-005
- **Minimal API** not controllers — Viktor's preference, less boilerplate, testable
- **OpenTelemetry** — consistent with ADR-013
- **Azure Service Bus** — consistent with ADR-008
- **Shared libs**: `mixpay-dotnet-telemetry` for observability, `mixpay-messaging` for event contracts

---

## Consequences

**Positive:**
- Type safety — caught ~40 potential bugs during porting
- EF Core migrations — schema changes are tracked and versioned
- Performance — ~2x throughput on load tests vs Node.js monolith
- Easier to hire for in Berlin (C# more common than Node.js in fintech)

**Negative:**
- Parallel run added operational complexity for 14 months
- Some merchants hit both APIs during migration (routing by API key prefix)
- LegacyInvoiceService ported from monolith to keep backward compat — is now dead code (not registered) but still compiles. See technical-debt-register.

---

## Timeline (actual)

- Beta: Sept 2024 (target Q1 2024 — slipped 2 quarters)
- 20% traffic: Oct 2024
- 80% traffic: Jan 2025
- Monolith decommission: Nov 12, 2025

See 2025-retro.md for the monolith death announcement.
