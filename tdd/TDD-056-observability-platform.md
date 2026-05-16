# TDD-056: Observability platform (OpenTelemetry + Prometheus + Datadog)

| field | value |
|-------|-------|
| **status** | implemented (rolling out) |
| **target** | 2025–2026 |
| **owner** | @kristjan |
| **repos** | mixpay-observability, mixpay-dotnet-telemetry, mixpay-go-telemetry, mixpay-python-telemetry |

---

## problem

Polyglot microservices without unified tracing/metrics. On-call relied on grep logs. Redis latency incident 2024 had no dashboards.

---

## design summary

### separation of concerns (multi-repo)

| layer | repo | contents |
|-------|------|----------|
| contracts | mixpay-observability | semantic conventions, collector/prometheus/dd configs |
| abstractions | mixpay-*-telemetry | IMixPayTelemetry / protocols — **no vendor SDK** |
| OpenTelemetry impl | mixpay-dotnet-telemetry, go-telemetry, python-telemetry | OTLP export, Prometheus scrape |
| Datadog impl | mixpay-dotnet-telemetry.Datadog | exporter config only — not duplicate instrumentation |
| connector abstractions | mixpay-connector-sdk-go | ExchangeConnector interface |

Apps depend on **abstractions**. Swap exporter via env:

- local: OTLP → collector → Prometheus + Grafana
- staging/prod: OTLP → Datadog EU + Prometheus remote_write (azure)

### stack (parallel to industry standard)

| tool | role |
|------|------|
| OpenTelemetry | traces, metrics, logs API (single instrumentation) |
| Prometheus | metrics scrape `/metrics`, SLO dashboards |
| Grafana | dev/staging dashboards |
| Datadog | APM, logs, monitors, on-call (prod primary) |
| OTel Collector | fan-out, batching, resource detection |

### propagation

W3C `traceparent` on internal HTTP. Existing `X-MixPay-Request-Id` linked as span attribute `mixpay.request_id`.

### key metrics

`mixpay_transfer_total`, `mixpay_transfer_duration_seconds`, `mixpay_http_request_duration_seconds` — see semantic-conventions.md in observability repo.

---

## rollout

| phase | services |
|-------|----------|
| 1 | payments-api, exchange-binance/coinbase |
| 2 | all connectors, wallet, custody |
| 3 | python internal services |
| 4 | admin-api, ledger, datadog monitors + paging |

---

_authors: @kristjan @anu · export from notion_
