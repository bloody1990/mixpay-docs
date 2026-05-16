# SLOs & error budgets — checkout path

**owner:** @kristjan · **v0.5**

---

## SLIs

| SLI | definition |
|-----|------------|
| availability | % successful non-5xx on `/v1/checkout/*` via edge |
| latency | p95 &lt; 800ms orchestrator routes |
| confirm success | confirmed / (confirmed + failed confirm) |

---

## SLO targets (30d)

| SLI | target | error budget |
|-----|--------|--------------|
| availability | 99.9% | 43.2 min downtime |
| latency p95 | 800ms | 5% of requests may exceed |
| confirm success | 98% | 2% failed confirms |

---

## burn policies

- 50% budget burned in 7d → freeze non-critical deploys  
- 100% burned → incident commander; disable `checkout_v2` flag  

---

## exclusion windows

- Planned maintenance Sundays 02:00–04:00 UTC  
- Vendor maintenance (proxy) — no budget burn if &lt;15 min

---

_datadog SLO widgets: dashboard `MixPay/Checkout/Prod`_
