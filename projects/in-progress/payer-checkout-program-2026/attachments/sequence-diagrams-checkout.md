# Sequence diagrams — payer checkout

**owner:** @jonas · **v1.0**

---

## happy path (Binance, proxied)

```mermaid
sequenceDiagram
    participant P as Payer browser
    participant FE as mixpay-frontend
    participant EG as edge-gateway
    participant OR as checkout-orchestrator
    participant CAT as integrations-catalog
    participant PX as proxy-gateway
    participant PAY as payments-api
    participant EX as exchange-binance

    P->>FE: Open /checkout/{linkId}
    FE->>EG: GET /v1/payment-links/{id}
    EG->>PAY: forward
    PAY-->>FE: link metadata

    FE->>EG: POST /v1/checkout/sessions
    EG->>OR: forward
    OR->>PAY: POST internal checkout session
    OR-->>FE: sessionId

    FE->>EG: GET /v1/checkout/integrations
    EG->>OR: forward
    OR->>CAT: list integrations
    CAT-->>FE: tiles

    FE->>EG: POST .../integration {binance}
    OR->>CAT: auth-flow
    OR->>PX: proxy OAuth URL
    OR->>PAY: PATCH session

    FE->>EG: POST .../auth/start
    OR-->>FE: redirectUrl + poll hint

    loop auth poll
        FE->>EG: GET .../auth/poll
        OR-->>FE: step progress
    end

    FE->>EG: POST .../confirm
    OR->>PAY: execute-transfer
    PAY->>EX: POST /v1/transfers
    OR-->>FE: confirmed + transferId
```

---

## wallet path (no proxy)

MetaMask: `auth/start` returns `clientAction`; browser signs locally; poll waits for tx; confirm triggers wallet-connector.

---

## failure: proxy 502

Orchestrator catches proxy error → session stays `auth_in_progress` → frontend shows retry CTA (backlog UI).

---

## failure: NO_CONNECTION

`execute-transfer` cannot find merchant `Connections` row for provider → 400 → payer message per matrix doc 04.
