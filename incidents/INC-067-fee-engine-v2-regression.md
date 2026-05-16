# Incident: INC-067 — Fee Engine v2 Migration Regression

**Severity:** SEV-3  
**Date:** 2026-02-18  
**Detected by:** Viktor (manual reconciliation review)  
**Resolved:** 2026-02-22 (data fix + monitoring)  
**Incident commander:** Viktor  
**Post-mortem date:** 2026-02-25  
**Financial impact:** €3,100 underpaid fees (8 merchants)

---

## Summary

The fee engine v2 migration (January 2026) introduced a new `client_fee_overrides` table for per-client fee customizations. This table was not included in the initial v2 database migration script, and the data migration script that backfilled from the old fee configuration in the monolith did not run for 8 enterprise clients whose fee overrides were stored in a different (legacy) format.

Result: 8 merchants were billed at the default flat fee (0.5%) instead of their negotiated tiered rates (0.2–0.35%) for approximately 6 weeks.

---

## Timeline

| Date | Event |
|------|-------|
| 2026-01-06 | Fee engine v2 deployed. Migration script run. |
| 2026-01-06 | 8 enterprise clients' fee overrides silently missing from `client_fee_overrides` |
| 2026-01-06–2026-02-18 | 8 merchants billed at flat 0.5% instead of negotiated rate |
| 2026-02-18 | Viktor reviews monthly reconciliation report, notices anomaly: enterprise clients' effective fee rate higher than expected |
| 2026-02-18 14:00 | Root cause identified: missing `client_fee_overrides` rows |
| 2026-02-18 16:00 | Incident declared SEV-3. No active billing disruption — incorrect billing had been occurring silently |
| 2026-02-19 | Backfill script written and reviewed |
| 2026-02-20 | Backfill run in staging, validated |
| 2026-02-21 | Backfill run in production |
| 2026-02-22 | Affected merchants contacted, credits issued |
| 2026-02-22 | Fee calculation re-validated for all 8 merchants going forward |
| 2026-02-25 | Post-mortem |

---

## Affected merchants

8 enterprise merchants. Not listed here — see incident Slack thread and finance/credits-2026-02.xlsx. Total underbilling: €3,100 over 6 weeks. Credits issued.

None of the affected merchants complained or noticed — they were being undercharged. We proactively corrected and notified.

---

## Root cause

The `client_fee_overrides` table was added as part of fee engine v2, but:

1. **Migration script gap**: The EF Core migration (015_fee_engine_v2.sql) created the table but the data migration script only migrated clients whose old configuration was in the `merchant_fee_configs` table (the standard location). 8 enterprise clients had their fee configs in a legacy `enterprise_billing_agreements` table that was added manually in 2023 and never formally tracked in the ORM.

2. **No post-migration validation**: The deploy checklist did not include "validate fee config migration for all clients." Fee-related reconciliation was manual and happened monthly.

3. **Silent failure mode**: When `client_fee_overrides` has no row for a client, the fee engine correctly falls through to the default rate. There is no error — it behaves as designed. The wrong design assumption was "if there's no override, use default" without checking whether there *should* be an override.

---

## Contributing factors

- `enterprise_billing_agreements` table was created outside the EF Core migration path — DBA inserted it directly in 2023
- No test coverage for fee calculation using enterprise override data
- Monthly reconciliation cadence too slow to catch this quickly (now changed)

---

## Remediation

**Immediate:**
- Backfill script run, all 8 merchants' fee overrides restored
- Credit issued to all 8 merchants

**Short term:**
- Fee configuration validation script added to deploy checklist (run after every fee-related migration)
- `enterprise_billing_agreements` deprecated and migrated into `client_fee_overrides` formally
- Post-migration validation: script checks that all clients with prior fee configs have corresponding `client_fee_overrides` rows

**Monitoring:**
- Added fee audit report (weekly) — automated Slack post: effective fee rate per client, flagged if >20% deviation from expected tier
- Reconciliation cadence changed from monthly to weekly for enterprise clients

---

## Follow-up items

- [x] Backfill complete
- [x] Credits issued
- [x] Weekly fee audit report
- [x] `enterprise_billing_agreements` migrated and deprecated
- [ ] Unit tests for fee calculation with enterprise overrides — Viktor (Q2 2026)
- [ ] Deploy checklist updated — Jan

Note: this incident was mentioned in the 2025 retro doc as "8 merchants opened tickets" — actually they didn't open tickets, we proactively found and fixed it. The retro doc is slightly inaccurate on that point.
