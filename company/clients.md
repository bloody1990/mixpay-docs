# Merchant clients (internal)

**not** a public customer list. ARR and volumes are directional — @eva reconciles quarterly.

account owner = primary AE or CS. engineering contact = who gets paged for custom integrations.

---

## tier definitions

| tier | approx volume | support | eng touch |
|------|---------------|---------|-----------|
| T1 enterprise | >$2M/mo | named CSM + slack connect | custom connectors considered |
| T2 growth | $200k–$2M/mo | CSM shared | standard apis |
| T3 smb | <$200k/mo | email support | self-serve |

---

## T1 — enterprise

### Acme Crypto Commerce

| field | value |
|-------|-------|
| id (db) | `11111111-1111-1111-1111-111111111111` |
| tier | T1 |
| industry | B2B marketplace / crypto commerce |
| hq | Amsterdam |
| AE | @ben |
| CS | @mateo |
| eng | @oleg (fireblocks), @georgi (binance) |
| joined | 2023-02 |
| volume | ~$1.8M/mo (jan 2026) — **below T1 threshold but grandfathered** |

**why they bought:** treasury team lived in binance; finance wanted single invoice rail for suppliers paid in USDT. piloted payment links v2.

**connections (prod):** binance, coinbase, kraken, fireblocks treasury, gnosis safe ops wallet.

**motivation for us:** logo account; they tolerate beta features. asked for conversion before we had quotes — @priya still sends them wine at christmas.

**risks:** expanding to bybit blocked until compliance folder done (@petra).

---

### NordLedger SaaS

| field | value |
|-------|-------|
| tier | T1 |
| industry | Accounting software for crypto-native SMBs |
| hq | Stockholm |
| AE | @klara |
| CS | @mateo |
| eng | @jonas |
| joined | 2024-06 |
| volume | ~$3.2M/mo |

**why they bought:** white-label checkout for *their* customers' AR workflows. needed admin api reports without logging into our dashboard.

**connections:** coinbase, bitstamp, metamask via wallet connector.

**notes:** integration uses internal ledger webhooks heavily. @nina owns roadmap for admin csv exports they keep requesting.

---

### Helix Games Publishing

| field | value |
|-------|-------|
| tier | T1 |
| industry | GameFi / in-game economies |
| hq | Singapore (contracting entity: Cyprus) |
| AE | @ben |
| CS | shared pool |
| eng | @chen |
| joined | 2025-01 |
| volume | ~$2.4M/mo (spiky around launches) |

**why they bought:** pay creators and modders in mixed assets; conversion quotes critical. churned once in 2025 when monolith conversion lied about slippage — won back with fee engine v2 + incident credit.

**connections:** binance, okx, bybit, kucoin.

**tag:** `#high-churn-risk` in salesforce until q2 2026 review.

---

## T2 — growth

### Baltic Market Collective (BMC)

| field | value |
|-------|-------|
| tier | T2 |
| industry | E-commerce aggregator (LV/EE/LT merchants) |
| hq | Riga |
| AE | @sophie |
| CS | @mateo |
| joined | 2023-09 |
| volume | ~$620k/mo |

**why they bought:** cross-border merchants wanted USDC settlement without each shop opening coinbase. BMC acts as merchant of record.

**connections:** coinbase, gemini.

**story:** first customer to push us on **eu vasp** wording in checkout copy — @amira involved.

---

### PayrollChain GmbH

| field | value |
|-------|-------|
| tier | T2 |
| industry | Crypto payroll |
| hq | Berlin |
| AE | @sophie |
| joined | 2024-03 |
| volume | ~$410k/mo |

**why they bought:** batch payouts on schedule; admin api + raw sql reports for their compliance officer.

**connections:** bitstamp, fireblocks (added 2025).

**eng note:** they hit rate limits on exports service during month-end — @hugo added caching.

---

### OpenAid Foundation

| field | value |
|-------|-------|
| tier | T2 (nonprofit pricing) |
| industry | NGO donations |
| hq | Geneva |
| AE | @klara (pro bono tier) |
| joined | 2022-11 |
| volume | ~$280k/mo (donation spikes) |

**why they bought:** donation links embeddable on wordpress; needed simple stablecoin rails.

**connections:** coinbase, wallet connector.

**motivation for us:** lena wanted a mission-aligned logo. finance grumbles but board likes it in annual report.

---

### Stellar Host OÜ

| field | value |
|-------|-------|
| tier | T2 |
| industry | Web hosting / infra bills in crypto |
| hq | Tallinn |
| AE | @klara |
| joined | 2022-08 |
| volume | ~$190k/mo |

**why they bought:** oldest b2b merchant still active post-pivot. invoice flow from 2022 monolith era.

**connections:** binance only.

**tag:** `#legacy-invoice` — still has jwt payment link urls in crm notes.

---

## T3 — smb (sample)

| merchant | industry | AE | joined | notes |
|----------|----------|-----|--------|-------|
| CryptoCatering Co | Food trucks | self-serve | 2025-04 | payment links only |
| DAO Tools Ltd | SaaS | @sophie | 2024-11 | churned once, returned |
| MintWorks Studio | NFT agency (ironic) | self-serve | 2023-04 | low volume |
| Reef Analytics | Data consultancy | self-serve | 2025-09 | gemini connector |
| Petrov Legal | Law firm | @sophie | 2024-01 | insists on bitstamp |

full list in salesforce — ~340 active mar 2026 per @klara.

---

## churned (learning)

| merchant | left | reason | owner |
|----------|------|--------|-------|
| LunaRetail (name changed) | 2024-02 | wanted fiat card on-ramp | @ben — ramp killed anyway |
| BlockBistro | 2023-07 | built internal binance script | @sophie |
| NFT Gallery XYZ | 2022-12 | consumer pivot collateral | n/a |

---

## pipeline (q2 2026 — not closed)

| prospect | industry | AE | blocker |
|----------|----------|-----|---------|
| Copper Mountain Mining SA | commodities | @ben | custody legal review |
| EduChain University | edtech | @sophie | security questionnaire |
| Vega Logistics | shipping | @klara | needs anchorage connector prod |

---

## how eng gets involved

1. @mateo opens `#eng-merchant` thread with client id + urgency
2. squad lead assigns engineer tag in jira
3. custom connector work needs @elena + @dimitar sign-off in plans/2026-annual-plan.md capacity section

_maintained by @mateo, @klara audits monthly_
