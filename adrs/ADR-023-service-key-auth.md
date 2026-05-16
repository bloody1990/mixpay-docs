# ADR-023: Service key authentication (replaces HMAC)

**Status:** Accepted  
**Date:** 2025-02-05  
**Author:** Rauf  
**Deciders:** Rauf, Markus, Viktor

---

## Context

HMAC signing (ADR-007) has been in place for inter-service authentication since 2022. It works, but rotation is operationally painful and the implementation had diverged between C# and Python services (see security audit 2024 — pentest-report-2024-summary.md).

When I joined in 2023, I found that two services were using different timestamp window validation (one was 5 minutes, another had no validation at all). The Python custody connectors had copy-pasted the HMAC verification code incorrectly — they were only checking the signature, not the timestamp, meaning replay attacks were theoretically possible within the AWS/Azure network.

By 2025, with 12+ services calling each other, maintaining shared HMAC secrets is significant operational work.

---

## Decision

Replace HMAC with static service keys:

1. Each service has a unique service key (UUID) stored in Azure Key Vault
2. The caller injects the key as `X-Service-Key: <key>` header
3. The callee validates the key against its configured list of allowed callers
4. Keys are rotated via Key Vault secret rotation + deployment pipeline (no coordination needed — the new key is loaded on next startup)

The `ServiceKeyMiddleware.cs` in payments-api implements this. Python services use a matching FastAPI dependency.

---

## Key management

- Keys stored in Key Vault with naming convention `svc-key-{service-name}`
- Each service's allowed callers list is configuration (appsettings.json / env var)
- Rotation: generate new key in Key Vault, update caller config, deploy. Old key valid for 48h overlap.

---

## Security considerations (Rauf)

This is simpler than HMAC and appropriate for our threat model:
- Inter-service calls are within Azure Virtual Network — TLS is enforced
- The main threat is a compromised service calling another service it shouldn't — static keys enforce that
- If a service is compromised, key rotation is fast (Key Vault + redeploy)
- We are not defending against a network attacker who can MITM — that's TLS's job

For external-facing endpoints, JWT auth remains unchanged.

---

## Migration

- New services: implement service keys from day one
- Existing services: add service key middleware, keep HMAC middleware for 60-day overlap, then remove HMAC
- HMAC middleware removed from payments-api November 2025 (same week as monolith death)
- HmacAuthMiddleware.cs still in repo but not registered — see technical-debt-register.md

---

## Consequences

**Positive:**
- Simple to understand and implement consistently across languages
- Key rotation without service coordination
- All implementations are now identical in behavior

**Negative:**
- Less cryptographically elegant than HMAC signing (no request body binding)
- If TLS is somehow stripped, keys are in plaintext — mitigated by network-level controls
