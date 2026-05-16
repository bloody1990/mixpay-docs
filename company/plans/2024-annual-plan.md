# Annual plan 2024

**theme:** microservices migration + focus  
**author:** @markus · **approved:** feb 2024 board

---

## executive summary

monolith is deployment bottleneck. we will stand up **csharp payments-api** and migrate merchant traffic incrementally. simultaneously **kill fiat card ramp** to preserve runway.

**@lena quote (board):** "we can't be mediocre at b2b orchestration and mediocre at banking."

---

## product plan

| quarter | deliverable | owner | team |
|---------|-------------|-------|------|
| Q1 | payments-api beta (berlin) | @nadia | @payments-core |
| Q2 | **kill fiat ramp** | @elena | @product |
| Q2 | widget wind-down plan | @marco | @product |
| Q3 | admin-api beta | @nina | @payments-core |
| Q3 | wallet connector python prod | @ivana | @connectors |
| Q4 | binance/coinbase go services beta | @georgi | @connectors |
| Q4 | fee engine v1 design → v2 RFC | @priya | @payments-core |

**enterprise:** nordledger deal jun — drives admin reporting.

---

## go-to-market

@ben hired for enterprise.

**pipeline:** 3 T1 targets (nordledger, helix games, copper mountain — last still open).

**pricing:** introduce enterprise minimums.

---

## engineering migration plan

```
Q1-Q2: dual-write experiments (abandoned — too risky)
Q3+:   route new merchants to payments-api only
Q4:    monolith ~15% traffic
```

**platform:** @rasmus owns terraform mock repo for azure container apps.

**redis:** removed per adr-012 → regret → adr-019 drafted.

---

## capacity

| squad | EOY headcount |
|-------|---------------|
| payments | 5 |
| connectors | 4 |
| platform | 4 |
| product | 3 |

---

## risks

| risk | owner |
|------|-------|
| migration slip | @markus |
| enterprise churn during beta | @mateo |
| SOC2 type II findings | @amira |

---

_okrs: okrs/2024.md · retro: 2024-platform-rebuild-retro_
