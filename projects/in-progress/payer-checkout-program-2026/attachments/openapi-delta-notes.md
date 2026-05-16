# OpenAPI delta notes — checkout APIs

**owner:** @jonas · **target file:** `mixpay-common/openapi/` (backlog)

---

## new tag: Checkout

Paths to document:

- `/v1/checkout/integrations`
- `/v1/checkout/sessions`
- `/v1/checkout/sessions/{sessionId}/*`

---

## internal-only (separate spec)

`openapi-checkout-internal.yaml` — service keys, not published to merchants.

---

## breaking changes

None for merchant JWT routes.

---

## example snippet

```yaml
/v1/checkout/sessions:
  post:
    tags: [Checkout]
    summary: Create payer checkout session
```

---

_sync with api-contracts doc 13 — @jonas owns PR before GA_
