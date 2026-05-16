# Webhook Signatures — Implementation Spec

**Author:** Viktor Hristov  
**RFC:** RFC-015 (historical — implemented Q4 2022)  
**Status:** Stable  
**Last updated:** November 2024 (updated to reflect removal of double-signing)

---

## Overview

MixPay signs outbound webhook payloads so merchants can verify the authenticity of events. This document describes the signing algorithm, how to verify, and known edge cases.

The webhook system delivers events from the `payments-api` to merchant-configured endpoints. At-least-once delivery is guaranteed. See RFC-015 for the delivery mechanism (retry schedule, dead-letter handling).

---

## Signature algorithm

We use **HMAC-SHA256**. Each merchant has a unique webhook signing secret generated at onboarding and stored in Azure Key Vault (one key per merchant, prefixed `webhook-secret-{merchant_id}`).

### Headers sent with every webhook request

```
X-MixPay-Signature: sha256=<hex_digest>
X-MixPay-Timestamp: <unix_epoch_seconds>
X-MixPay-Event: transfer.completed
X-MixPay-Delivery-ID: wh_01ABCDEF...
```

### Signature construction

```
signed_payload = timestamp + "." + raw_request_body_bytes
signature = HMAC-SHA256(signing_secret, signed_payload)
header_value = "sha256=" + hex(signature)
```

The timestamp is included in the signed payload to prevent replay attacks. Merchants should reject webhooks where the timestamp is more than **5 minutes** in the past.

**Important:** Use the raw request body bytes — do not parse and re-serialize JSON. Whitespace differences will break verification.

---

## Verification example (Python)

```python
import hmac
import hashlib
import time

def verify_mixpay_webhook(
    body: bytes,
    signature_header: str,
    timestamp_header: str,
    secret: str,
    tolerance_seconds: int = 300
) -> bool:
    # Reject old webhooks
    timestamp = int(timestamp_header)
    if abs(time.time() - timestamp) > tolerance_seconds:
        return False

    # Recompute signature
    signed_payload = f"{timestamp}.".encode() + body
    expected = hmac.new(
        secret.encode(),
        signed_payload,
        hashlib.sha256
    ).hexdigest()

    # Constant-time comparison
    provided = signature_header.removeprefix("sha256=")
    return hmac.compare_digest(expected, provided)
```

---

## Verification example (Node.js)

```javascript
const crypto = require('crypto');

function verifyMixPayWebhook(body, signatureHeader, timestampHeader, secret) {
  const timestamp = parseInt(timestampHeader, 10);
  const now = Math.floor(Date.now() / 1000);

  if (Math.abs(now - timestamp) > 300) {
    throw new Error('Webhook timestamp too old');
  }

  const signedPayload = `${timestamp}.${body}`;
  const expected = crypto
    .createHmac('sha256', secret)
    .update(signedPayload)
    .digest('hex');

  const provided = signatureHeader.replace('sha256=', '');
  return crypto.timingSafeEqual(
    Buffer.from(expected),
    Buffer.from(provided)
  );
}
```

---

## Verification example (C#)

```csharp
using System.Security.Cryptography;
using System.Text;

bool VerifyWebhook(byte[] body, string signatureHeader, string timestampHeader, string secret)
{
    var timestamp = long.Parse(timestampHeader);
    var now = DateTimeOffset.UtcNow.ToUnixTimeSeconds();

    if (Math.Abs(now - timestamp) > 300)
        return false;

    var signedPayload = Encoding.UTF8.GetBytes($"{timestamp}.").Concat(body).ToArray();
    using var hmac = new HMACSHA256(Encoding.UTF8.GetBytes(secret));
    var expected = Convert.ToHexString(hmac.ComputeHash(signedPayload)).ToLower();
    var provided = signatureHeader.Replace("sha256=", "");

    return CryptographicOperations.FixedTimeEquals(
        Encoding.UTF8.GetBytes(expected),
        Encoding.UTF8.GetBytes(provided)
    );
}
```

---

## Event types

| Event | Description |
|-------|-------------|
| `transfer.completed` | Transfer settled successfully |
| `transfer.failed` | Transfer failed (includes failure reason) |
| `transfer.pending` | Transfer created but not yet settled (informational) |
| `payment_link.expired` | Payment link passed its expiry without a completed payment |
| `conversion.completed` | Conversion quote executed |
| `conversion.failed` | Conversion failed (e.g. rate expired) |

---

## Payload structure

All webhook payloads follow the same envelope:

```json
{
  "event": "transfer.completed",
  "delivery_id": "wh_01ABCDEF...",
  "created_at": "2026-03-14T11:00:00Z",
  "data": {
    // Event-specific data
  }
}
```

### `transfer.completed` data

```json
{
  "transfer_id": "txn_8871abc",
  "payment_link_id": "pl_X9Z...",
  "client_id": "M-047",
  "amount": 1250.00,
  "currency": "EUR",
  "token": "USDC",
  "token_amount": "1362.50",
  "blockchain_tx_hash": "0xabc...",
  "settled_at": "2026-03-14T11:00:00Z"
}
```

### `transfer.failed` data

```json
{
  "transfer_id": "txn_8871abc",
  "failure_reason": "exchange_withdrawal_rejected",
  "failure_detail": "Binance rejected withdrawal: insufficient balance",
  "failed_at": "2026-03-14T11:02:00Z"
}
```

---

## Retry schedule

On non-2xx response (or network failure), we retry with exponential backoff:

| Attempt | Delay |
|---------|-------|
| 1 | Immediate |
| 2 | 30s |
| 3 | 5 min |
| 4 | 30 min |
| 5 | 2h |
| 6+ | Dead-lettered → `#ops-alerts` |

Each retry has a new `X-MixPay-Delivery-ID` — merchants should deduplicate on `data.transfer_id` + `event` type, not on `delivery_id`.

---

## Rotating signing secrets

Merchants can rotate their webhook signing secret from the dashboard (Settings → Webhooks). During rotation, both old and new secrets are valid for a 30-minute overlap window to prevent failed deliveries during rotation.

> **Implementation note:** The overlap window is handled by storing two secrets (`active`, `pending`) in Key Vault. The signing code in `WebhookDeliveryService.cs` signs with the `active` key only, but verification accepts either. After 30 minutes, the `pending` key is promoted to `active` and the old key is deleted.

---

## Historical note: double-signing removal (November 2024)

Prior to November 2024, we signed with both the merchant's key and an internal MixPay key (two `X-MixPay-Signature` headers). The internal key was a holdover from the Node.js monolith and was never documented or used by any merchant. Removed in the C# payments-api port. See dead code comment in `WebhookDeliveryService.cs` (the old method `SignWithPlatformKey` is commented out with a note from Viktor).

---

## Common mistakes

**Don't** verify against re-serialized JSON:
```python
# WRONG — re-serialization may add/remove whitespace
body_dict = json.loads(request.body)
verify(json.dumps(body_dict), ...)  # Will fail if ordering differs
```

**Do** verify against the raw request body bytes.

**Don't** skip timestamp validation:
```python
# WRONG — no timestamp check makes you vulnerable to replay
return hmac.compare_digest(expected, provided)
```

**Don't** use `==` for comparison — use constant-time comparison to prevent timing attacks.
