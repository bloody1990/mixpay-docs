# Budget — vendors & egress costs

**owner:** @eva · **v0.4** · **currency:** EUR

---

## one-time (Q1 2026)

| item | amount | notes |
|------|--------|-------|
| Eng contractor (frontend) | €18,000 | 6 weeks @yasmin support |
| Pen test scope add-on | €4,500 | checkout path |
| Legal memo | €2,800 | external counsel hours |
| **subtotal** | **€25,300** | charged to MPAY-PCP cost center |

---

## recurring (monthly)

| item | amount | notes |
|------|--------|-------|
| Bright Data | €3,400 | ~800 GB est. |
| Oxylabs | €2,100 | fallback + Kraken |
| Smartproxy | €400 | staging only |
| Extra Container Apps replicas | €300 | edge + orchestrator |
| **subtotal** | **€6,200/mo** | vs €4.8k forecast in charter — **over** |

---

## variance explanation

Binance OAuth retry logic increased egress 28% in load test — @kristjan optimizing poll interval.

---

## approval

CFO approved €6.2k/mo cap 2026-02-22 with monthly review.

---

_forecast model spreadsheet: `finance/2026/checkout-egress-model.xlsx` (not in repo)_
