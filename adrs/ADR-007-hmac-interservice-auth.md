# ADR-007: HMAC-SHA256 for inter-service authentication

**Status:** Superseded by ADR-023  
**Date:** 2022-09-03  
**Author:** Markus  
**Deciders:** Markus, Viktor

---

## Context

After the B2B pivot, we started splitting functionality across services. The original monolith made all "internal" calls in-process. Now payments API needs to call data-exports, the future exchange connectors, etc.

We need a way for services to authenticate to each other that doesn't require full JWT flows (user context is not relevant for service-to-service calls).

---

## Decision

Use HMAC-SHA256 request signing. Each service has a shared secret. The caller signs the request body + timestamp with the secret and sends the signature in `X-MixPay-Signature`. The callee validates.

Secret rotation: manual, stored in Azure Key Vault.

---

## Implementation

```
X-MixPay-Timestamp: <unix epoch>
X-MixPay-Signature: sha256=<hex(hmac(secret, timestamp + "." + body))>
```

The `HmacAuthMiddleware.cs` in payments-api implements the verification side.

---

## Consequences

**Positive:**
- No dependency on an auth server for service calls
- Signatures are unforgeable without the secret

**Negative (why this was superseded):**
- Secret rotation is painful — requires coordinated deploy of caller and callee
- We had three incidents where a secret rotation left a service with an old secret for 20+ minutes
- The signing scheme was slightly different across Python (custody) and C# (payments) implementations — had to audit after Rauf joined and flagged it
- Timestamp replay window (5 minutes) was never enforced consistently
- Debugging failed calls was hard — the error was just 401 with no indication it was HMAC

## Notes

See ADR-023 for the replacement (static service keys via Key Vault, rotated via deployment pipeline). Much simpler, same security profile for our threat model.

The `HmacAuthMiddleware.cs` is still in the payments API codebase but is not registered in Program.cs. It's dead code. See technical-debt-register.md.
