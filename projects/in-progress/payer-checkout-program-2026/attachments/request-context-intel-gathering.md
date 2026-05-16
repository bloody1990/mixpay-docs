# Request context & intel gathering (generic)

**owner:** @kristjan · **v0.9** · part of edge-gateway program

---

## philosophy

Instead of each service parsing raw headers ad hoc, **edge-gateway** normalizes a `X-MixPay-Context` JSON object once per request. Downstream can:

- Log correlation  
- Feed fraud rules (future)  
- Segment analytics by `acceptLanguage`, `edgeRegion`  
- Debug payer checkout abandonments

---

## context schema (v1)

```json
{
  "path": "/v1/checkout/sessions",
  "method": "POST",
  "payerId": "uuid-from-header-or-null",
  "requestId": "uuid",
  "forwardedFor": "203.0.113.1",
  "userAgent": "Mozilla/5.0 ...",
  "acceptLanguage": "en-GB,en;q=0.9",
  "edgeRegion": "eu-west-1"
}
```

Frontend sets `X-MixPay-Payer-Id` in `checkout.ts` (sessionStorage).

---

## intel buffer

- In-memory list on edge pod (500 entries)  
- **Not** durable — lost on restart  
- Prod roadmap: export to Azure Event Hub → data-exports warehouse (TDD-040 extension)

---

## privacy

- No cookies read at edge v1  
- `forwardedFor` may be payer IP — treat as PII; 30d max retention when persisted  
- @amira signed off payer-checkout memo section 4

---

## consumers (planned)

| consumer | status |
|----------|--------|
| Datadog APM tags | 🟡 partial |
| compliance rules engine | ⬜ Q3 |
| MixPay risk score | ⬜ Q4 |

---

_generic pattern reusable for admin-api BFF later — do not fork context builder_
