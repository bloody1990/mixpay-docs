# ADR-005: Migrate from MongoDB to Azure SQL (MSSQL)

**Status:** Accepted  
**Date:** 2022-06-14  
**Author:** Dimitar  
**Deciders:** Markus, Dimitar, Viktor

---

## Context

After the B2B pivot in Q1 2022, the data model changed fundamentally. We now have:
- Merchants (clients) with API keys, fee configs, and tier settings
- Payment links that belong to merchants
- Invoices (later renamed to transfers) that have strict state machines
- Audit requirements for financial data

MongoDB's flexible schema was an advantage when we didn't know the model. Now we do know the model, and it's relational. Relations, foreign keys, and ACID transactions matter for payment data. We had a near-miss in July 2022 where a MongoDB document update partially succeeded and we had a payment link with no associated merchant record for about 40 minutes.

Additionally, we are running on Azure and Azure SQL integrates well with our existing Azure setup (MSI auth, Azure Defender, backup policies).

---

## Decision

Migrate to Azure SQL Server. Use Entity Framework Core as the ORM for application code.

- EF Core migrations for schema changes (tracked in `mixpay-database/migrations/` for reference)
- Raw Dapper queries allowed for complex reporting queries where EF is too slow
- MongoDB connection removed from application config once migration is complete

---

## Migration plan (Q3 2022)

1. Run both MongoDB and SQL in parallel (dual-write) for 2 weeks
2. Validate read parity
3. Cut over writes to SQL
4. Decommission MongoDB cluster

---

## Consequences

**Positive:**
- ACID transactions — critical for payment state changes
- FK constraints catch bugs at the DB level
- Azure SQL integrates with compliance tooling (Defender, audit logs)
- EF Core migrations give us a clear schema history

**Negative:**
- Schema migrations require planning — can't just add a field without a migration
- EF Core has a learning curve and generates suboptimal queries sometimes (we learned this the hard way with the token catalog joins)
- Some finance reports still use raw Dapper queries because EF couldn't handle the aggregations efficiently. This means there are two patterns in the codebase. See ledger-service for an example.

---

## Status (2026)

Fully migrated. MongoDB connection string still appears in some old config files — see technical debt register. No MongoDB instance has been running since October 2022.
