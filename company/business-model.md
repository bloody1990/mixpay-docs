# Business model & motivation

why mixpay exists, who pays us, and what we actually sell. written for new hires + board slides — **@tomás** owns revenue numbers, **@elena** owns narrative.

---

## the problem we bet on

Businesses that **already hold crypto** (on exchanges, in custody, or in ops wallets) still pay suppliers and accept customer payments through a mess of:

- manual withdrawals from binance
- static addresses + spreadsheet reconciliation
- consumer wallet apps that finance teams refuse to touch
- bespoke scripts that break when apis change

**our wedge (2022→):** be the orchestration layer — checkout + payment links + admin — that connects to where funds already live, without becoming a bank.

**what we are not trying to be:** a retail wallet, an exchange, or a licensed fiat on-ramp (we tried the last one; see pivot-2024-fiat-ramp-killed).

---

## ICP (ideal customer profile) by era

| era | ICP | buyer persona |
|-----|-----|----------------|
| 2021 | crypto-curious consumers | individual |
| 2022+ | smb invoicing in crypto | founder / finance |
| 2023+ | ops teams with exchange accounts | head of treasury |
| 2025+ | mid-market + enterprise treasury | CFO / payments lead |

current sweet spot: **$200k–$5M monthly crypto payment volume**, 2–20 people in finance/ops, already on binance or coinbase (or institutional custody for T1).

geography: EU-heavy (estonia hq helps), expanding DACH + nordics. APAC via singapore entities (helix, etc.) — compliance careful.

---

## revenue streams

| stream | pricing (typical) | owner | notes |
|--------|-------------------|-------|-------|
| platform fee | 0.8%–1.2% of processed volume | @tomás | negotiated down for T1 |
| conversion spread | bps on top of provider quote | @priya / product | fee engine v2 in sql |
| enterprise minimum | €3k–€15k/mo | @klara | helix, nordledger |
| setup / integration | one-time | sales | fireblocks templates |
| premium support | +€500/mo | @ingrid | rare |

**not revenue:** we don't take custody spread (legal). we don't lend.

jan 2026 internal: ~$18M/mo volume × ~90 bps effective take → **~$1.6M ARR run-rate** directional. @eva says don't quote externally without audit.

---

## why merchants stay

from @mateo cs interviews (n=24, dec 2025):

1. **reconciliation time saved** (mentioned 21/24) — admin exports + ledger hooks
2. **fewer exchange logins** (18/24) — connectors
3. **payment links for non-technical payers** (15/24)
4. **conversion when payer asset ≠ settlement asset** (12/24) — grew after v2 launch

why they leave: built in-house script, needed fiat, compliance blocked provider, incident trust hit.

---

## competitive landscape (honest)

| alternative | our answer |
|-------------|------------|
| manual binance | we automate + audit trail |
| static address + excel | payment links + status webhooks |
| big PSP adding crypto | we're crypto-native orchestration, not card-first |
| fireblocks / copper alone | we sit above custody + exchanges for *payments workflow* |

we lose deals when prospect needs **card on-ramp** or **full custody license** in their jurisdiction.

---

## strategic pillars 2026

1. **connector breadth** — exchanges + custody (@zara / @dimitar)
2. **conversion reliability** — quotes, slippage, cross-chain draft (@priya / @elena)
3. **enterprise readiness** — compliance service, fee schedules, sla (@amira / @nadia)
4. **unit economics** — platform cost per merchant (@kristjan / @tomás)

see okrs/README.md (quarterly) and plans/2026-annual-plan.md.

---

## funding history (internal)

| round | date | amount | lead | use |
|-------|------|--------|------|-----|
| pre-seed | 2021-09 | €1.2M | baltic angels | consumer app |
| seed | 2022-10 | €4.5M | nordic fintech fund | b2b pivot |
| extension | 2024-06 | €2M | insiders | microservices migration |

board wants path to profitability by **2027** without new round — @lena mentioned in jan town hall.

---

## tensions we live with

- **"we don't hold funds"** vs checkout copy that sounds like we do — legal vs product forever (@amira vs @marco)
- **monolith nostalgia** — some merchants still reference 2022 invoice urls
- **connector sprawl** — every enterprise logo wants another provider
- **docs vs reality** — wiki says things engineering already changed (see service catalog)

---

_questions: #product or @elena. revenue detail: @tomás._
