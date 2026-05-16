# Q1 2026 operating plan

**squad-level commitments** — rolled up from 2026 annual plan.  
**published:** jan 15 by @jana · **review:** apr 4 town hall.

---

## company priorities (Q1)

1. fireblocks + kraken production quality for acme
2. compliance service beta for T1 merchants
3. staging incident follow-ups (MPAY-INC-88)
4. hire senior payments + custody python

---

## @payments-core

**squad lead:** @nadia

| commitment | owner | done? |
|------------|-------|-------|
| quote p99 <450ms (stepping stone to 400) | @felix | no |
| ledger daily summary endpoint | @mika | yes |
| fee rounding doc for @eva | @priya | draft |
| admin connection list filters | @jonas | yes |

**blocked:** none

---

## @connectors

**squad lead:** @dimitar

| commitment | owner | done? |
|------------|-------|-------|
| kraken prod checklist | @chen | 80% |
| gemini prod checklist | @sara | 70% |
| fireblocks runbook | @oleg | yes |
| stub repos for okx, bybit, kucoin, gateio, bitstamp | @yuki @oleg | yes |
| copper + bitgo + anchorage stubs | @ivana | yes |

**blocked:** vendor dd folder for bybit (@petra)

---

## @platform

**squad lead:** @kristjan

| commitment | owner | done? |
|------------|-------|-------|
| docker-compose includes all connectors | @rasmus | yes |
| staging url parity doc | @liis | in progress |
| pricing service failover test | @anu | scheduled mar |

---

## @product

| commitment | owner | done? |
|------------|-------|-------|
| cross-chain options memo | @elena | draft |
| T1 QBR template | @mateo | yes |
| payment links v1 sunset email copy | @marco | not started |

---

## @sales-cs

| commitment | owner | target |
|------------|-------|--------|
| new merchants | @klara | +25 |
| T1 pipeline progression | @ben | vega LOI |
| support CSAT | @ingrid | >4.2/5 |

---

## @compliance

| commitment | owner |
|------------|-------|
| T1 compliance service enrollment | @amira |
| bybit dd | @petra |
| travel rule field mapping doc | @raj |

---

## notable client threads (Q1)

| client | thread | owner |
|--------|--------|-------|
| Acme | fireblocks vault 2 | @oleg / @ben |
| Helix | q1 game launch spike | @chen / @mateo |
| NordLedger | admin csv export v2 | @nina / @jonas |
| Stellar Host | jwt link migration | @marco / @ingrid |

---

## carryover to Q2

- kraken/gemini "prod" label in salesforce
- cross-chain go/no-go
- payment links v1 sunset
- senior backend hire

---

_comments in `#ops` — @jana_
