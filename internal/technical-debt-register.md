# Technical Debt Register

**Last updated:** May 2026  
**Owner:** Dimitar (tracks, doesn't necessarily fix)  
**Review cadence:** Quarterly (usually skipped — Dimitar)

This is a living document. Add items when you find debt. Mark them resolved when fixed. Don't let this become a shame list — it's a tracking tool.

---

## Active items

| ID | Item | Severity | Repo | Added | Owner | Notes |
|----|------|----------|------|-------|-------|-------|
| TD-001 | `HmacAuthMiddleware.cs` — dead code, not registered but still compiles | Low | payments-api | 2025-11 | Viktor | Safe to delete, just nobody has done it. Superseded by service key auth (ADR-023). |
| TD-002 | `LegacyInvoiceService.cs` — dead code, not registered | Low | payments-api | 2025-09 | Viktor | Port of monolith invoice logic, compiled but unused. Delete when confident nothing references it. |
| TD-003 | MongoDB connection string in `appsettings.json` (dev section) | Low | payments-api | 2022 | — | Harmless, no MongoDB running, but confusing for new engineers. |
| TD-004 | `enterprise_billing_agreements` table still exists in DB | Medium | database | 2026-02 | Viktor | Should have been dropped after INC-067 migration. Data migrated to `client_fee_overrides` but table wasn't dropped. |
| TD-005 | `fee_engine_v1` tables (`merchant_fee_configs`) — not dropped | Medium | database | 2026-01 | Viktor | Fee engine v2 migration left old tables in place. Verified no reads against them. |
| TD-006 | Mobile SDK CI still running | Low | mobile-sdk | 2025-Q4 | Priya | SDK deprecated, 0 active users (last 2 merchants migrated Jan 2026). CI pipeline still running weekly. |
| TD-007 | Frontend has no e2e tests | High | frontend | 2023 | Marco | Discussed multiple times. Cypress setup was started by a contractor in 2023 and abandoned. The `cypress/` directory exists with 0 tests. |
| TD-008 | `fetchFromCoinGecko` dead function in pricing-service | Low | pricing-service | 2025 | Dimitar | Commented out, pre-connector-era fallback. Never re-enabled. |
| TD-009 | Dapper reports in ledger-service not type-safe | Medium | ledger-service | 2025 | Viktor | Raw SQL strings for reconciliation reports. Marked "legacy pattern from monolith port" in comments. Should be refactored to use EF Core projections or a proper query builder. |
| TD-010 | `mixpay-fiat-ramp-experiment` repo not archived | Low | fiat-ramp-experiment | 2024 | Jan | Was meant to be archived when we killed fiat ramp in Q1 2024. Still shows as active repo. |
| TD-011 | System-overview.md says "no Redis" | Low | docs | 2024 | Ingrid | Stale since ADR-019. Assigned to Ingrid in Jan 2026 all-hands. Not yet updated (May 2026). |
| TD-012 | `cypress/` directory in frontend with 0 tests | Medium | frontend | 2023 | — | See TD-007. The directory itself is also confusing — it implies e2e tests exist. |
| TD-013 | Payment link v1 cutoff date not set | Medium | docs/payments-api | 2026 | Marco | v1 payment link format uses old URL scheme. 3 merchants still on v1. No hard cutoff date set. See vision-2026.md open decisions. |
| TD-014 | `useExchangeRate` hook dead import in `ConversionWidget.tsx` | Low | frontend | 2025 | — | Hook replaced by conversion quotes API but import not removed. |
| TD-015 | AdminAPI `NftBadgeAdminHandlers.cs` — dead code from 2021 NFT feature | Low | admin-api | 2021 | — | The NFT badge feature was the 2-month detour mentioned in the 2021 retro. Handlers never removed. Harmless but embarrassing. |
| TD-016 | No database backfill test for migrations | Medium | database | 2026 | Viktor | INC-067 would have been caught by migration testing. Still no automated test that validates post-migration data integrity. |

---

## Resolved items

| ID | Item | Resolved | By |
|----|------|----------|----|
| TD-R01 | `HmacAuth` used in Python custody connectors (inconsistent impl) | 2025-02 | Rauf |
| TD-R02 | Invoice IDs as sequential ints (collision risk) | 2023-10 | Viktor |
| TD-R03 | Monolith serving any traffic | 2025-11 | Dimitar |
| TD-R04 | MongoDB dual-write in production | 2022-10 | Dimitar |
| TD-R05 | Missing idempotency key in Binance connector | 2023-11 | Priya (post INC-041) |
| TD-R06 | Rate limiting missing on /v1/auth/token | 2024-10 | Rauf (post pentest) |

---

## Notes

- Items marked "Owner: —" need a volunteer. Bring up in sprint planning.
- TD-007 / TD-012 (no e2e tests) has been on here for 3 years. Marco owns the product call on whether we invest in Cypress or accept the risk. Dimitar's opinion: the risk is low because we have good unit + integration test coverage and manual QA before releases. Marco disagrees.
- TD-015 (NFT badge handlers) is a historical artifact. They will never be used. But nobody has deleted them because it feels mean.
