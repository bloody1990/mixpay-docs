# Regulatory landscape (MixPay)

**author:** @amira · **last review:** mar 2026 · **classification:** internal confidential

---

## what we do (legal framing)

MixPay OÜ (Estonia) operates a **B2B crypto payment orchestration platform**. We:

- route payment instructions to **merchant-controlled** exchange accounts, custody vaults, and self-custody wallets
- provide checkout, payment links, conversion quotes, and reporting
- **do not** take possession of merchant funds in our own omnibus wallet in production (marketing slide historically wrong — see custody memo)

We are **not** a bank, EMI, or licensed custodian. Institutional custody integrations (Fireblocks, Copper, etc.) are **merchant-provisioned** credentials.

---

## jurisdictions

| region | status | notes |
|--------|--------|-------|
| Estonia (HQ) | FIU VASP registration | renewal 2025 |
| EU (merchants) | GDPR + AML5 implementation | travel rule 2024+ |
| UK | no local entity | FCA promotions rules for UK-facing copy |
| US | no onshore entity | gemini connector US merchants — legal review per deal |
| Singapore | no license | helix via partner entity — case-by-case |

---

## licenses & registrations

| registration | authority | id (internal) | renewed |
|--------------|-----------|---------------|---------|
| VASP | Estonian FIU | EE-FIU-2023-8842 | 2025 |
| SOC2 Type II | AICPA via auditor | 2025 report | annual |
| ISO 27001 | — | **not pursued** | — |

---

## regulatory themes affecting roadmap

1. **Travel Rule (EU)** — beneficiary info on transfers >€1000 equivalent; compliance service fields (travel-rule-program.md)
2. **MiCA (EU)** — CASP definitions; we position as **technical service provider** not CASP; @amira monitoring art. 3 scope (eu-mica-readiness.md)
3. **Swaps & bridges** — potential reclassification if we **select** bridge routes or hold interim funds; Q2 2026 legal gate before cross-chain pilot (bridge-swap-regulatory-review.md)
4. **Exchange API usage** — merchant API keys; we act as **agent** under merchant TOU; not exchange broker-dealer

---

## what we tell merchants (approved copy)

> MixPay provides software that connects your existing exchange, custody, or wallet accounts to payment workflows. You retain control of credentials and funds at your provider.

**do not say:** we custody, we hold, we guarantee settlement speed via omnibus.

---

## open regulatory projects

| project | target | owner |
|---------|--------|-------|
| cross-chain legal sign-off | Q2 2026 | @amira |
| bybit vendor dd complete | Q2 2026 | @petra |
| MiCA partner whitepaper | Q3 2026 | @amira |
| UK entity evaluation | 2027? | board |

---

_external counsel: Teder, Raud & Partners (Tallinn) — contact via @amira only_
