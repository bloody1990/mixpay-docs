# Observability architecture

**owner:** @kristjan · **contracts:** mixpay-observability repo

## principle

Instrument once with **OpenTelemetry**. Export to **Prometheus** (metrics) and **Datadog** (APM/logs prod) via collector — not duplicate SDKs per vendor in application code.

## repo map

| repo | abstraction | implementation |
|------|-------------|----------------|
| mixpay-observability | conventions, deploy yaml | — |
| mixpay-dotnet-telemetry | IMixPayTelemetry | OTel + DD exporter |
| mixpay-go-telemetry | telemetry.MixPayTelemetry | otelimpl + promhttp |
| mixpay-python-telemetry | MixPayTelemetry protocol | otel_impl + /metrics |
| mixpay-connector-sdk-go | ExchangeConnector | per exchange repo upstream |

## local

docker-compose: otel-collector :4317, prometheus :9090, grafana :3001

`docker compose --profile datadog up` for DD agent (needs DD_API_KEY).

## TDD

TDD-056-observability-platform.md

_staging still points at wrong collector url in one env — see MPAY-INC-88 fallout_
