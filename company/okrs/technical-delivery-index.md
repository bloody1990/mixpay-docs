# Technical delivery index

cross-reference of **major engineering shipments** by quarter. detail lives in each quarter's `## technical OKRs` section.

| quarter | headline tech deliveries |
|---------|-------------------------|
| 2022 Q2 | monolith invoice API, checkout widget, consumer sunset |
| 2022 Q3 | jwt payment links, reconciliation csv |
| 2022 Q4 | sql schema 001, ops scripts partial |
| 2023 Q1 | binance connector in monolith, acme pilot |
| 2023 Q2 | connectors squad, coinbase on track |
| 2023 Q3 | MPAY-INC-41 fix, coinbase prod, @yasmin |
| 2023 Q4 | SOC2 type I, wallet connector design, conversion v2 outline |
| 2024 Q1 | payments-api EF bootstrap, terraform mock |
| 2024 Q2 | fiat ramp killed, wallet connector path, go exchange scaffold |
| 2024 Q3 | wallet connector prod, redis removed (adr-012), admin-api beta |
| 2024 Q4 | go binance/coinbase beta, redis back (adr-019), internal services scaffolds |
| 2025 Q1 | conversion quotes MVP, go exchange prod parity, pricing client |
| 2025 Q2 | conversion GA, notifications + compliance beta, ledger hook |
| 2025 Q3 | fee engine v2, fireblocks prod, redis reintroduction |
| 2025 Q4 | **monolith off nov 12**, token catalog, okx stub, fireblocks acme |
| 2025 Q4 (platform) | **TDD-056** observability platform — `mixpay-observability`, `mixpay-*-telemetry`, OTel + Prometheus + Datadog |
| 2025 Q4 (platform) | **TDD-057** Azure Service Bus topics — transfer/client/conversion events, emulator in docker-compose |
| 2026 Q1 | **9 exchange stubs**, 4 custody stubs, generic `ExchangeClient`, migration 005 |
| 2026 Q1 (platform) | docker-compose otel-collector + prometheus + grafana; `mixpay-connector-sdk-go` abstraction layer |
| 2026 Q2 | kraken/gemini prod, bitstamp/bybit, cross-chain decision, v1 sunset _(plan)_ |
| 2026 Q2 (connectors) | **TDD-058** four RPC provider connectors + on-chain resolution service (hashless confirmation path) |
| 2026 Q2 (product) | **TDD-059** payer checkout wizard, integration catalog, proxy-gateway, edge routing |

## repos ↔ squad map (2026)

| repo pattern | squad |
|--------------|-------|
| `mixpay-payments-api`, `admin-api`, `ledger-service`, `frontend` | @payments-core |
| `mixpay-exchange-*`, `custody-*`, `wallet-*` | @connectors |
| `mixpay-terraform`, `pricing-service`, `database`, `common` | @platform |
| `mixpay-observability`, `mixpay-dotnet-telemetry`, `mixpay-go-telemetry`, `mixpay-python-telemetry` | @platform (observability) |
| `mixpay-connector-sdk-go` | @connectors (shared iface) |
| `mixpay-integrations-catalog`, `mixpay-checkout-orchestrator`, `mixpay-edge-gateway`, `mixpay-proxy-gateway` | @connectors + @platform |
| `mixpay-data-exports` | @hugo (virtual) |
| `mixpay-compliance-service`, `notifications-service` | @compliance + @connectors |
| `mixpay-api-legacy`, `checkout-widget`, `fiat-ramp-experiment` | archived / frozen |

## recurring technical themes

1. **connector extraction** — monolith → go/python microservices (2023–2026)
2. **conversion + fees** — quotes, sql schedules, slippage (2025)
3. **enterprise internal APIs** — admin raw sql, compliance, ledger (2024–2026)
4. **redis saga** — adr-012 remove → adr-019 restore (2024–2025)
5. **auth** — HMAC deprecated → service keys + JWT merchants (2024–2025)
6. **tech debt** — legacy invoice, hmac middleware, dapper repos still in tree
7. **observability** — instrument once (OTel), export to Prometheus + Datadog via collector (2025–2026)

_maintained loosely by @nadia — ping if shipment missing_
