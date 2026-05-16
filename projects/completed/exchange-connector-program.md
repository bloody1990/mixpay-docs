# Project: Exchange connector program (completed phase 1, ongoing)

| field | value |
|-------|-------|
| **status** | phase 1 ✅ 2025 · phase 2 🟡 2026 |
| **sponsor** | @zara |
| **eng lead** | @dimitar |
| **TDDs** | TDD-016–TDD-025, TDD-047 |

---

## phases

### phase 1 (2024–2025) — binance + coinbase go prod

- extracted from monolith
- gorm transfer logs, redis, service key auth
- upstream SAPI / Coinbase Brokerage documented

### phase 2 (2026) — nine exchange coverage

| connector | upstream | status |
|-----------|----------|--------|
| kraken | Kraken REST Withdraw | hardening |
| okx | OKX v5 withdrawal | stub |
| gemini | Gemini REST withdraw | hardening |
| bitstamp | Bitstamp v2 | stub |
| bybit | Bybit v5 | stub + DD |
| kucoin | KuCoin REST | stub |
| gateio | Gate v4 | stub |

---

## acceptance criteria (each connector)

1. `POST /v1/transfers` maps to provider withdraw API
2. `POST /v1/convert` maps to native convert or market order
3. credentials validate endpoint
4. 429/5xx mapping documented
5. vendor DD folder @petra

---

## dependencies

- `ExchangeClient` generic routing (TDD-014) ✅
- migration 005 seed connections ✅
- shared go SDK (TDD-047) Q3 2026

_spec: ../specs/exchange-upstream-apis.md_
