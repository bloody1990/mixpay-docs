services (catalog)

last touched 2024-Q2, some names wrong

| name | repo | notes |
|------|------|-------|
| payments api | mixpay-payments-api | csharp, public, port 5100 |
| **monolith api** | mixpay-api-legacy | still handles 80% traffic | 
| admin | mixpay-admin-api | vpn, port 5200 |
| binance | mixpay-exchange-binance | go |
| coinbase | mixpay-exchange-coinbase | go |
| kraken | mixpay-exchange-kraken | go, 5310 |
| okx | mixpay-exchange-okx | go |
| gemini | mixpay-exchange-gemini | go |
| bitstamp | mixpay-exchange-bitstamp | go |
| bybit | mixpay-exchange-bybit | go |
| kucoin | mixpay-exchange-kucoin | go |
| gateio | mixpay-exchange-gateio | go |
| fireblocks custody | mixpay-custody-fireblocks | python |
| copper custody | mixpay-custody-copper | python |
| bitgo custody | mixpay-custody-bitgo | python |
| anchorage custody | mixpay-custody-anchorage | python |
| safe wallet | mixpay-wallet-safe | python multisig |
| wallet | mixpay-wallet-connector | python |
| exports | mixpay-data-exports | python, also owns audit **and** transactional transfers |
| ledger | mixpay-ledger-service | csharp, internal |
| notifications | mixpay-notifications-service | webhooks |
| compliance | mixpay-compliance-service | cases |
| pricing | mixpay-pricing-service | go, rates |
| frontend | mixpay-frontend | react |
| widget cdn | mixpay-checkout-widget | active for enterprise |

on-call: payments + connectors + platform. graphql gateway mentioned in old deck — never built.

inter-service: HMAC signatures required (see service-auth-hmac-v1.md) — **outdated, we use service keys**
