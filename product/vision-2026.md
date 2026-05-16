# Product vision (2026 draft)

**author:** @elena · **last edit:** feb 2026  
**status:** not board-approved wording — internal alignment doc

---

## one-liner

MixPay is the **treasury orchestration OS** for businesses that already hold digital assets — connecting checkout, payouts, and reporting across exchanges and custody without becoming the custodian.

---

## three horizons

### H1 — now (2026)

**goal:** win mid-market EU + selective enterprise on reliability and connector breadth.

| capability | client pull | squad |
|------------|-------------|-------|
| 9 exchange connectors | "do you support kraken?" | @connectors |
| custody (fireblocks, copper, bitgo, anchorage) | T1 deals | @connectors |
| conversion + fees v2 | helix, payrollchain | @payments-core |
| compliance service | nordledger, acme | @compliance |
| admin self-serve fees | finance teams | @payments-core |

**success metric:** 400 merchants, €3.2M ARR, NRR >105% (okrs/2026.md)

---

### H2 — next (2027)

**goal:** profitability without new funding round (@tomás model).

- cross-chain settlement (if RFC approved — @priya lead)
- partner marketplace with ISVs like nordledger
- automated connector health scoring in admin
- reduce manual cs onboarding 30%

**explicitly not:** consumer app revival, fiat card ramp, NFT features.

---

### H3 — stretch (2028+)

speculative — do not put in sales decks:

- multi-entity treasury (holding companies)
- policy engine ("only pay vendors from coinbase sub-account X")
- optional licensed entity partnership for fiat off-ramp **via partner**, not us

---

## personas

| persona | name (fictional composite) | job | cares about |
|---------|---------------------------|-----|-------------|
| treasury ops | **Kai** — acme | head of treasury | speed, audit trail, fewer binance tabs |
| finance controller | **Sofia** — nordledger partner merchant | controller | exports, fee clarity |
| product lead | **Min** — helix | payments pm | conversion, webhooks, sla |
| compliance officer | **David** — nordledger | cco | travel rule, dd folders |
| founder smb | **Leo** — stellar host | ceo | simple links, low touch |

@marco uses personas in interview synthesis — recordings in drive.

---

## principles for roadmap prioritization

1. **revenue at risk** (T1 blocker) beats **nice to have**
2. **connector** work beats **new surface area** unless okr exception (@elena)
3. **delete** beats **maintain** (lesson from fiat ramp)
4. **docs**… ideally tracks reality (@ingrid okr)

---

## open decisions

| decision | owner | deadline |
|----------|-------|----------|
| cross-chain build vs partner | @elena | Q2 2026 |
| payment links v1 hard cutoff | @marco | Q2 2026 |
| shared go connector module | @dimitar | Q3 2026 |
| berlin +1 senior hire | @nadia | Q2 2026 |

---

_comments: #product or comment in doc — @elena_
