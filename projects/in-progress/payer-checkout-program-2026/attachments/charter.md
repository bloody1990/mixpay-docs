# Charter — Payer Checkout Program (MPAY-PCP-2026)

**approved:** 2026-01-10 · **sponsor:** @elena · **eng lead:** @jonas

---

## problem statement

Today merchants create payment links, but payers hit a **static checkout** with a single “Connect wallet & pay” button. In practice payers hold funds on **exchanges** (Binance, Coinbase, Kraken) or **custody** (Fireblocks), not only browser wallets. Abandonment on payment links is **~34%** (MixPay analytics, Q4 2025) with exit surveys citing “doesn’t support my exchange.”

Helix Commerce and Nordic Ledger explicitly requested **payer-choice** checkout before renewal conversations in Q2 2026.

---

## goals

1. Payer can complete payment using any **catalog-listed** integration in &lt;3 minutes median (happy path).  
2. Zero increase in **exchange IP ban** incidents vs baseline (proxy mandatory for OAuth).  
3. Merchant NPS on checkout experience +10 pts by Q3 2026.  
4. Foundation for **conversion-at-checkout** (payer asset ≠ settlement) in H2 without redesign.

---

## non-goals (v1)

- Embedded iframe checkout for third-party sites (2027)  
- Fiat on-ramp (separate killed project)  
- Payer MixPay accounts / login  
- Mobile SDK (web responsive only v1)  
- Real-time cross-chain bridge UI  

---

## success metrics

| metric | baseline | target (90d post-GA) |
|--------|----------|----------------------|
| Link → paid conversion | 62% | 72% |
| Auth step completion | n/a | 85% |
| p95 checkout API latency | n/a | &lt;800ms |
| Proxy-related 403 rate | 2.1%/wk | &lt;0.3%/wk |
| Support tickets “wrong provider” | 12/mo | &lt;4/mo |

---

## stakeholders

| role | person |
|------|--------|
| Executive sponsor | @elena |
| Engineering | @jonas, @markus, @kristjan, @rasmus |
| Design | @yasmin |
| Compliance | @amira |
| GTM | @klara, @luca |
| Finance | @eva |

---

## budget envelope

€48k one-time (eng contractors Q1) + €6.2k/mo ongoing proxy egress (see doc 29). Approved in 2026 annual plan contingency.

---

## governance

- Weekly eng sync (Wed 10:00 Tallinn)  
- Bi-weekly steering with @elena  
- Decision log doc 27 is authoritative for scope changes  
- Escalation: #proj-payer-checkout → @elena → CTO  

---

_revision history: v1.0 draft dec 2025 · v1.1 proxy scope · v1.2 custody fireblocks in catalog_
