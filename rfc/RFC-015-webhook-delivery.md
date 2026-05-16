# RFC-015: Webhook Delivery System

**Author:** Viktor  
**Status:** Implemented (2024 Q2)  
**Implementation:** mixpay-notifications-service  
**Slack thread:** archived

This RFC is historical. The notifications-service implements this design.

---

## Problem (2023)

After the transfer completion, merchants had no way to know programmatically. They were polling the transfers API (we could see the traffic). 400+ support tickets in 2022 were "where is my payment" — most of those would be eliminated with webhooks.

We needed a reliable webhook delivery system: at-least-once delivery, retry logic, signature verification, and a way to see why a webhook failed.

---

## Design

### Delivery model

**At-least-once delivery.** We do not guarantee exactly-once. Merchants must implement idempotency on their end (transfer ID is the idempotency key).

Why not exactly-once? It requires distributed transaction semantics that significantly increase complexity. Most payment processors (Stripe, Coinbase Commerce) use at-least-once.

### Event types

- `transfer.completed` — transfer successfully settled
- `transfer.failed` — transfer failed (failureReason included)
- `transfer.pending` — transfer initiated (optional — merchants can opt in)
- `payment_link.expired` — payment link passed its expiry time

More event types can be added by adding new Service Bus message types.

### Retry schedule

On delivery failure (non-2xx or timeout):
- Immediate retry after 30s
- Retry 2: 5 minutes
- Retry 3: 30 minutes
- Retry 4: 2 hours
- Retry 5: 24 hours
- Dead letter: after 5 failures, event is moved to dead letter queue. No further retries. Merchant is notified by email.

### Signature verification

Each webhook request includes `X-MixPay-Signature: sha256=<hex>` where the signature is `HMAC-SHA256(signing_key, timestamp + "." + body)`.

Timestamp is in `X-MixPay-Timestamp` header (Unix seconds). Merchants should reject events with a timestamp >5 minutes from current time.

The signing key is per-merchant, displayed once in the admin portal and not recoverable (must regenerate if lost).

**Note:** This is the _outbound_ webhook signing scheme, not the (now deprecated) inter-service HMAC auth. Do not confuse them.

---

## Implementation notes (2024, after the fact)

The notifications-service is implemented in Python (FastAPI + Azure Service Bus consumer). Viktor wrote the spec; Andrei implemented.

The dead letter queue alert is implemented but goes to an internal monitoring email, not to the merchant. Merchant notification on dead letter was descoped. TODO: implement merchant email notification when webhook dead-lettered — Andrei.

Webhook signature spec is documented at `mixpay-docs/specs/webhook-signatures.md`.

---

## References

- `mixpay-notifications-service/app/routes/webhooks.py` — implementation
- `mixpay-notifications-service/app/workers/servicebus_worker.py` — event consumer
- `mixpay-docs/specs/webhook-signatures.md` — verification examples
