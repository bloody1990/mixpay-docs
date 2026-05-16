# Proxy vendor evaluation — Bright Data vs Oxylabs vs Smartproxy

**owner:** @kristjan · **draft 0.5** · **meeting notes:** doc 33

---

## evaluation criteria

| criterion | weight |
|-----------|--------|
| EU residential + datacenter mix | 25% |
| Binance/Coinbase success rate | 30% |
| Latency p95 | 15% |
| Price per GB | 20% |
| SOC2 / GDPR DPA | 10% |

---

## scores (Mar 2026 internal test — 500 requests each)

| vendor | success % | p95 ms | €/GB est. | score |
|--------|-----------|--------|-----------|-------|
| Bright Data | 98.2 | 420 | 4.10 | **8.7** |
| Oxylabs | 97.1 | 380 | 3.85 | 8.5 |
| Smartproxy | 94.0 | 510 | 3.20 | 7.2 |

---

## decision

- **Primary:** Bright Data for Binance/Coinbase OAuth  
- **Secondary:** Oxylabs for Kraken + fallback  
- **Tertiary:** Smartproxy dev/staging only (cost)

Signed DPA: Bright Data ✅ · Oxylabs ✅ · Smartproxy 🟡 legal review

---

## open risks

- Bright Data ToS change Mar 2026 — monitor  
- Kraken blocks some residential subnets — maintain allowlist rotation script (backlog)

---

_not a procurement commitment — formal PO via @eva Q2_
