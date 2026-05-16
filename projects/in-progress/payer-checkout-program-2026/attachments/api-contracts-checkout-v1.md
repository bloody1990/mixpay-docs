# API contracts — Checkout v1 (public via edge)

**owner:** @jonas · **base URL:** `https://api.mixpay.io` or local `http://localhost:5080`

---

## public (payer, no JWT)

### `GET /v1/payment-links/{linkId}`

Payments-api (proxied). Returns link amount, currency, status, expiresAt.

### `GET /v1/checkout/integrations?asset=USDT`

Orchestrator. Lists integrations (authSteps stripped).

### `POST /v1/checkout/sessions`

```json
{
  "paymentLinkId": "uuid",
  "payerAmount": "100.00",
  "payerCurrency": "USDT"
}
```

Response 201:

```json
{
  "sessionId": "uuid",
  "status": "amount_selected",
  "payerAmount": "100.00",
  "payerCurrency": "USDT",
  "link": { "amount": "100.00", "currency": "USDT", "expiresAt": "..." }
}
```

### `GET /v1/checkout/sessions/{sessionId}`

Current session snapshot + `authStepIndex`.

### `POST /v1/checkout/sessions/{sessionId}/integration`

```json
{ "integrationId": "binance" }
```

### `POST /v1/checkout/sessions/{sessionId}/auth/start`

Returns `redirectUrl`, `clientAction`, `currentStep`.

### `GET /v1/checkout/sessions/{sessionId}/auth/poll`

Returns `{ "done": bool, "status", "message", "currentStep" }`.

### `POST /v1/checkout/sessions/{sessionId}/confirm`

Returns `{ "status": "confirmed", "transferId": "uuid" }`.

---

## internal (service key)

Payments-api:

- `POST /internal/v1/checkout/sessions`  
- `GET/PATCH /internal/v1/checkout/sessions/{id}`  
- `POST /internal/v1/checkout/sessions/{id}/execute-transfer`

Catalog:

- `GET /internal/v1/integrations`  
- `GET /internal/v1/integrations/{id}/auth-flow`

Proxy:

- `POST /internal/v1/proxy/forward`

---

## idempotency

- `confirm` should be idempotent per sessionId (v1: second call returns same transferId).  
- `auth/poll` safe to repeat.

---

## errors

Standard JSON `{ "error": "message" }` or ProblemDetails on payments-api internal routes.

---

_openapi fragment in doc 14_
