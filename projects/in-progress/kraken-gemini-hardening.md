# Project: Kraken/Gemini prod hardening (in progress)

| field | value |
|-------|-------|
| **status** | 🟡 Q2 2026 |
| **TDDs** | TDD-018, TDD-020 |
| **eng** | @chen @sara |

## upstream

- Kraken: `POST /0/private/Withdraw`, `AddOrder`
- Gemini: `POST /v1/withdraw/{currency}`, `/v1/order/new`

## exit criteria

- salesforce prod label
- DD complete
- 99.3% transfer SLO 30d
