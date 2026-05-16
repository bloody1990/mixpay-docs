# ADR-017: Shared Go exchange connector SDK

**Status:** Accepted  
**Date:** 2023-04-19  
**Author:** Priya  
**Deciders:** Priya, Dimitar, Markus

---

## Context

We are building exchange connectors for Binance and Coinbase. Each connector needs to implement the same operations: check balance, initiate withdrawal, poll withdrawal status, list supported assets. Without a shared interface, each connector will implement these differently, making it impossible to swap connectors without touching the payments API.

We chose Go for connectors (ADR-011) because of native concurrency and low-overhead HTTP clients. Go's interface system makes it natural to define a connector contract.

---

## Decision

Create `mixpay-connector-sdk-go` — a Go module that defines the `Connector` interface and shared types.

```go
type Connector interface {
    Name() string
    GetBalance(ctx context.Context, asset string) (*Balance, error)
    InitiateWithdrawal(ctx context.Context, req WithdrawalRequest) (*WithdrawalResponse, error)
    GetWithdrawalStatus(ctx context.Context, externalRef string) (*WithdrawalStatus, error)
    GetSupportedAssets(ctx context.Context) ([]Asset, error)
    HealthCheck(ctx context.Context) error
}
```

Each `mixpay-exchange-*` repo imports this SDK and provides an implementation. The payments API calls connectors via HTTP (each connector runs as its own service), not via the Go interface directly — but the HTTP contract maps 1:1 to the interface.

---

## Shared types in SDK

- `WithdrawalRequest` — amount, asset, destination address, idempotency key
- `WithdrawalResponse` — external ref, status, estimated completion
- `WithdrawalStatus` — status enum, external ref, fee paid, confirmed at
- `Balance` — asset, available, reserved
- `Asset` — symbol, chain, min withdrawal, decimals

---

## Why not gRPC?

Considered. Rejected because:
- HTTP/JSON is simpler to debug and mock
- Our connectors are thin adapters — the latency overhead of JSON is negligible
- The team's Go HTTP experience is stronger than gRPC

---

## Consequences

**Positive:**
- Adding a new exchange connector is a matter of implementing the SDK interface
- Payments API doesn't need to know which exchange it's calling
- Integration tests can mock a connector easily

**Negative:**
- SDK versioning is a source of friction — breaking interface changes require updating all connectors simultaneously
- The HTTP layer between payments API and connector adds ~5ms but also adds an independent failure domain (acceptable tradeoff)

---

## Current connectors

Binance, Coinbase, Kraken, OKX, Gemini, Bitstamp, Bybit, Kucoin, GateIO — all implementing v1 SDK interface.

Note: shared connector module for Go (distinct from this SDK) is an open decision — see vision-2026.md (@dimitar, Q3 2026).
