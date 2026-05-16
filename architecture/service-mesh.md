# Service mesh & events

**sync:** internal HTTP (`/internal/v1/*`) between payments, admin, ledger, pricing, compliance, notifications, data-exports, connectors.

**async:** Azure Service Bus — see mixpay-messaging repo and TDD-057.

## typical transfer path (happy path)

```mermaid
sequenceDiagram
    participant M as Merchant
    participant P as payments-api
    participant X as exchange-binance
    participant L as ledger-service
    participant N as notifications
    participant C as compliance
    participant E as data-exports
    participant SB as Azure Service Bus

    M->>P: POST /v1/transfers
    P->>SB: transfer.queued
    P->>X: POST /v1/transfers
    X-->>P: 202 submitted
    X->>P: POST /internal/v1/transfers/{id}/connector-callback
    P->>L: POST /internal/v1/entries
    P->>N: POST /internal/v1/webhooks/dispatch
    P->>SB: transfer.completed
    SB-->>E: audit-warehouse subscription
    SB-->>C: compliance-screening subscription
```

## admin suspend

admin-api → HTTP (exports, compliance, notifications) + `mixpay.clients` topic.

_contracts: mixpay-messaging/contracts/events.md_
