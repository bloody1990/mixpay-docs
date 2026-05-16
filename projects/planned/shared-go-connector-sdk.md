# Project: Shared Go connector SDK (planned)

| field | value |
|-------|-------|
| **status** | 📋 Q3 2026 |
| **eng lead** | @chen |
| **TDD** | TDD-047 |

---

## problem

Nine exchange repos duplicate auth middleware, http client, metrics, 429 handling.

---

## deliverable

`github.com/mixpay/connector-sdk-go` module:

- `auth.ServiceKeyMiddleware`
- `upstream.SignedClient` interface
- `metrics.TransferHistogram`
- `errors.MapProviderError`

---

## migration

Migrate binance first, then kraken/okx.
