# Fee Engine v2: What We Learned the Hard Way

**Author:** Viktor Hristov  
**Date:** October 2024  
**Audience:** Internal — engineering and product

---

I shipped fee engine v2 three weeks ago. We had a regression (INC-067). Eight merchants were undercharged by a combined €3,100 before we caught it. I want to write down what happened and what we should do differently next time.

---

## What we were trying to do

The old fee system was a disaster. Every merchant had a `merchant_fee_configs` row with a flat percentage. No tiers, no overrides, no pilot rates. When Tomás signed Meridian Capital with a custom fee schedule, we hardcoded a multiplier in a `switch` statement in `FeeCalculationService.cs`. When we signed CryptoFlow with a different custom schedule, Dimitar added another case. By mid-2024 there were six special cases in the switch.

Fee engine v2 introduced:
- `fee_tiers` table: four tiers (smb-standard, growth, enterprise, pilot-zero-fee)
- `client_fee_overrides` table: per-client overrides for when a client's deal doesn't fit a tier
- Removed the switch statement entirely

This was clearly the right direction.

---

## What went wrong

We had an `enterprise_billing_agreements` table that predated the fee engine work. It was created by Dimitar sometime in 2023 to track the bespoke terms for Nordledger and Meridian. Nobody knew it was being used in the fee calculation path.

The `FeeCalculationService.cs` had a fallback: if there was no `merchant_fee_configs` row, check `enterprise_billing_agreements`. This fallback had been there so long nobody remembered it.

When we ran migration `015_fee_engine_v2.sql`, we created the new tables and migrated `merchant_fee_configs` data correctly. We did not migrate `enterprise_billing_agreements`. The new service ignored that table entirely.

So eight enterprise clients — the ones whose fees were governed by `enterprise_billing_agreements` — started getting charged at the default SMB rate (0.9%) instead of their negotiated rate (0.5%). They were being undercharged. We didn't catch it immediately because the amounts were smaller than expected, not larger, and our alert was only on anomalously large fee amounts.

Dimitar found it during the monthly reconciliation, four days after go-live.

---

## Why it happened

A few compounding failures:

**1. The old code was not documented.** The `enterprise_billing_agreements` table existed with no README, no ADR, no comment. The only way to know it was part of the fee path was to read every line of `FeeCalculationService.cs`. I didn't.

**2. The migration script didn't include a data audit.** We should have run a query comparing expected fee revenue before and after migration, by client. We ran it for `merchant_fee_configs` clients. We didn't know to run it for the enterprise table.

**3. The test we had for enterprise billing was skipped.** In `FeeCalculationServiceTests.cs`, one of the enterprise billing tests was marked `[Fact(Skip = "TODO: tiered fee v2 migration — tiered fee test needs real DB — Viktor")]`. That's me. I added that skip and never came back to it.

**4. No integration test coverage for the migration.** We tested the new fee logic with unit tests. We didn't have an integration test that ran the migration against a real database and checked that all clients still computed the same fee. This is the real root cause — the unit tests couldn't catch a missing table.

---

## What we did immediately

- Identified all affected clients by querying `enterprise_billing_agreements` vs actual charged fees
- Posted the difference as `adjustment` type ledger entries
- Sent a "we made a billing error and we're correcting it" note to the affected CSMs (Tobias handled this)
- Added `enterprise_billing_agreements` data to the `client_fee_overrides` migration
- Unshipped the `[Skip]` on the enterprise billing test

The eight merchants were undercharged, not overcharged, so there was no financial demand from clients. But Nordledger noticed and asked about it. Tobias had to explain. Not a good look.

---

## Changes I'm making going forward

**For migrations:**
- Any migration that touches fee, billing, or pricing tables now requires a before/after validation query in the PR
- The validation must be run in staging against real data, results attached to the PR

**For the test suite:**
- No more `[Skip]` for reasons that are about "needs real DB" — Jan is setting up TestContainers for MSSQL
- Every fee calculation path needs a test that exercises the actual lookup (not a mock of the DB call)

**For legacy tables:**
- I'm filing a cleanup pass for all tables that are not referenced in EF Core entities. Any that are actually used need to be added. Any that are unused need to be dropped.
- Current count: three tables not in any EF entity (`invoices_deprecated_20231001`, `enterprise_billing_agreements` (now migrated, but still exists), `payment_session_archive_2022`)

**For documentation:**
- If you're adding a table that is used by a service, it needs to be in the service's `DbContext` or explicitly documented as accessed via Dapper. The `enterprise_billing_agreements` pattern — a table that exists in the DB but is not visible in any entity class — should not happen again.

---

## One more thing

I want to say clearly: this wasn't a single person's fault. The `enterprise_billing_agreements` table was created without documentation, the fee path was not fully mapped, and our test coverage for this specific path was intentionally incomplete. All of those things could have caught this.

Dimitar found it in reconciliation — the reconciliation system worked. That's the right outcome, even if four days is too long.

We're shipping TestContainers integration tests for the fee path in November. That's the real fix.

— Viktor
