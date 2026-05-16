# PRD — Payer Checkout v1

**product owner:** @elena · **version:** 2.0 · **2026-02-18**

---

## 1. overview

**User story (payer):** As a customer paying an invoice, I want to choose how I pay (my exchange or wallet) so I don’t move funds twice.

**User story (merchant):** As a merchant, I want one payment link that works for all my payers’ funding sources so finance sees one reconciliation stream.

---

## 2. personas

| persona | needs |
|---------|-------|
| **Payer (B2B treasury)** | Pay from corporate Binance; needs API withdrawal scope; audit trail |
| **Payer (crypto native)** | MetaMask / WalletConnect; sign message; see tx hash |
| **Payer (cautious)** | Recognize brand logos; understand fees; expiry timer |
| **Merchant ops** | Same link URL; status webhooks unchanged |

---

## 3. functional requirements

### FR-1 Payment link resolution
- Payer opens `/checkout/{linkId}` without auth.  
- Display merchant-requested amount/currency; allow payer to **adjust amount** within ±0% v1 (editable field for tips/overpay later).  

### FR-2 Integration catalog
- Show grid of integrations filtered by link currency/asset.  
- Each tile: logo, name, category badge, “proxied” label if applicable.  
- Hide inactive catalog entries via `integrations-catalog` service.  

### FR-3 Session lifecycle
States: `amount_selected` → `integration_selected` → `auth_in_progress` → `auth_complete` → `confirmed` | `failed` | `expired`.

Persisted in `CheckoutSessions` (SQL). Orchestrator is source of truth for step transitions.

### FR-4 Auth orchestration
- **Binance:** redirect mock → poll API key approval → confirm withdrawal preview.  
- **Coinbase:** OAuth redirect → poll token → confirm send.  
- **MetaMask:** client connect → personal_sign → poll tx.  
- **Fireblocks:** poll policy approval (custody).  
- Frontend polls `GET .../auth/poll` every 1.5–2s during auth step.

### FR-5 Confirm payment
- Summary screen: amount, provider, merchant name (if available).  
- Confirm triggers `execute-transfer` on merchant’s pre-linked connection.  

### FR-6 Proxy (exchange only)
- All Binance/Coinbase/Kraken OAuth and REST from orchestrator via `proxy-gateway`.  
- Store `proxyRouteId` on session for audit.

### FR-7 Edge entry
- Public API host routes `/v1/checkout/*` to orchestrator; attaches `X-MixPay-Context`.

---

## 4. non-functional requirements

| NFR | target |
|-----|--------|
| Availability | 99.9% checkout path |
| PII | No payer email required v1 |
| GDPR | Context headers documented; 30d retention intel buffer |
| Accessibility | WCAG 2.1 AA for checkout (Q2 hardening) |
| i18n | EN only GA; ET/DE in doc 16 backlog |

---

## 5. out of scope / future

- Payer saved preferences (“always pay with Binance”)  
- QR deep links for mobile exchanges  
- 3DS-style step-up for high amounts (&gt;€100k manual review)  

---

## 6. acceptance criteria (GA)

- [ ] 6 integrations visible on staging  
- [ ] E2E happy path &lt;90s in synthetic test  
- [ ] Acme pilot 3 merchants live 2 weeks without P0  
- [ ] Runbook reviewed by @tomás  
- [ ] Compliance memo signed (doc 20)  

---

_sign-off: @elena 2026-02-18 · eng estimate acknowledged @jonas_
