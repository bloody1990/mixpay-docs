# AML / KYC program

**owner:** @amira · **ops:** @petra · **last review:** feb 2026

---

## merchant KYC (B2B)

| tier | requirements | refresh |
|------|--------------|---------|
| T3 self-serve | company registry, UBO declaration | annual |
| T2 | above + financial statements on request | annual |
| T1 | enhanced DD, source of funds attestation | semi-annual |

Stored in CRM + `Clients` table metadata. **not** on-chain KYC.

---

## transaction monitoring

| signal | action |
|--------|--------|
| velocity > 3× baseline | flag case |
| sanctioned wallet address | block (`ComplianceService`) |
| structuring pattern | manual review |

Vendor: chainalysis API (screening only) — contract via @tomás.

---

## SAR

Estonian FIU reporting via @amira + external counsel. No automated SAR filing in product.

---

## exchange API keys

Merchant-provided keys — we verify **permissions** via connector validate endpoints (no withdraw-all keys recommended in onboarding doc).

---

_SOC2 mapping: CC6.1, CC7.2 — see TDD-041_
