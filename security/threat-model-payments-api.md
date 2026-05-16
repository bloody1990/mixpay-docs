# Threat Model: mixpay-payments-api

**Author:** Rauf  
**Date:** Q4 2023 (initial), updated Q1 2025  
**Scope:** payments-api public endpoints + internal endpoints  
**Classification:** Internal — engineering only

---

## Scope and assumptions

This document covers the threat surface of `mixpay-payments-api` and its integration points. It does not cover exchange connectors (separate threat model — TODO), the admin API, or the frontend.

**Assumptions:**
- Service is deployed in Azure Container Apps, within a VNet
- TLS enforced on all public endpoints via Azure Front Door
- Internal endpoints are VNet-only (not exposed to internet)
- Azure Key Vault used for secrets
- Logs are shipped to Datadog

---

## Assets to protect

1. Merchant API keys (in DB, used to issue JWTs)
2. JWT signing key (in Key Vault)
3. Payment link data (amounts, merchant intent)
4. Transfer records (financial data, external refs to exchange)
5. Checkout session state (includes payer auth tokens — transient, Redis TTL 15 min)
6. Service-to-service credentials (X-Service-Key values)

---

## Threat enumeration (STRIDE-style)

### S — Spoofing

| Threat | Likelihood | Impact | Mitigated? |
|--------|-----------|--------|-----------|
| Attacker uses stolen merchant API key to create payment links | Medium | High | Partial — no rate limit on /v1/auth/token (pentest finding, remediated Q3 2024) |
| Attacker forges JWT (weak signing key) | Low | Critical | Yes — 256-bit key, HS256, validated on every request |
| Service-to-service spoofing (service key leak) | Low | High | Yes — keys in Key Vault, rotated via deployment pipeline |
| JWT from decommissioned monolith still accepted | Low | Medium | No — same signing key. **Open question: should we rotate keys more frequently?** |

### T — Tampering

| Threat | Likelihood | Impact | Mitigated? |
|--------|-----------|--------|-----------|
| Merchant modifies payment link amount in-flight | Low | High | Yes — amount is stored server-side, link is just an ID |
| Attacker modifies checkout session state | Low | High | Yes — session state is server-side (Redis), not client-side |
| Replay attack on internal connector callback | Medium | Medium | Partial — no replay protection on /internal/v1/transfers/{id}/connector-callback. TODO: add idempotency key validation. |

### R — Repudiation

| Threat | Likelihood | Impact | Mitigated? |
|--------|-----------|--------|-----------|
| Merchant denies initiating a transfer | Low | Medium | Yes — transfer records with clientId, requestId, timestamp in DB |
| Admin action not audited | Medium | Medium | Partial — admin API has audit logging, payments API internal endpoints do not. TODO: add audit log for internal ops. |

### I — Information Disclosure

| Threat | Likelihood | Impact | Mitigated? |
|--------|-----------|--------|-----------|
| API error responses leak internal details | Low | Low | Partial — exception middleware sanitizes, but some EF error messages leak schema details in dev mode (not exposed in prod) |
| Merchant A can query Merchant B's payment links | Low | High | Yes — all list/get endpoints filter by clientId from JWT claims |
| Transfer metadata exposed to payer during checkout | Medium | Low | Partial — checkout orchestrator exposes some transfer metadata. Reviewed in Q2 2025, acceptable. |

### D — Denial of Service

| Threat | Likelihood | Impact | Mitigated? |
|--------|-----------|--------|-----------|
| Rate limit exhaustion on /v1/auth/token | High | Medium | Remediated (pentest finding 2024) — now 10 req/min per IP |
| Large payload on conversion quote endpoint | Low | Low | Yes — ASP.NET default 30MB request limit, conversion body is trivial |
| Redis connection exhaustion under load | Medium | Medium | Partially mitigated (ADR-019 fixed config, but see note in INC-054) |

### E — Elevation of Privilege

| Threat | Likelihood | Impact | Mitigated? |
|--------|-----------|--------|-----------|
| Merchant accesses /internal/* endpoints | Low | High | Yes — internal group has separate service key middleware, not accessible via JWT |
| Compromised exchange connector calls admin operations | Low | High | Yes — connectors have read/write on specific transfer endpoints only, not admin |
| Developer leaves, API keys not rotated | Medium | Medium | Process gap — offboarding checklist created after SOC 2 audit, but not automated |

---

## Open findings (not yet resolved)

1. **Connector callback replay** (T-3): `/internal/v1/transfers/{id}/connector-callback` has no replay protection. An attacker who can call this endpoint (requires service key) could replay a status update. Mitigation: add idempotency check (same status update for same transfer is a no-op, which it already is — but an attacker could flip pending→completed→pending by replaying different statuses). **Priority: Medium. Owner: Rauf, Q2 2026.**

2. **Internal audit log**: Admin operations in payments API internal endpoints are not logged to the audit trail. **Priority: Low. Owner: Viktor, whenever.**

3. **JWT rotation cadence**: We've had the same JWT signing key since 2022. While it's stored in Key Vault, we've never rotated it. **Priority: Medium. Owner: Rauf, Q3 2026.**

---

## Not in scope (intentionally not mitigated)

- Nation-state attacks on Azure infrastructure
- Physical access to datacenter
- MitM attacks on internal VNet traffic (TLS is enforced but VNet traffic is generally trusted)

---

## Review schedule

This document should be reviewed:
- After any significant architectural change
- After any security incident
- Annually (next review: Q4 2025 — not done yet, Rauf to schedule)
