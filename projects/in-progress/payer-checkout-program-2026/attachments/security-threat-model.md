# Security threat model — payer checkout

**owner:** @amira · **v0.8** · **review cycle:** Q1 2026

---

## assets

| asset | sensitivity |
|-------|-------------|
| Merchant API keys (exchange) | critical |
| Checkout session state | medium |
| Payer IP / UA in X-MixPay-Context | medium PII |
| OAuth tokens (future) | critical |

---

## threats & mitigations

| threat | mitigation | status |
|--------|------------|--------|
| Session hijack (guess UUID) | 128-bit UUID v4 | ✅ |
| CSRF on confirm | Same-site + session binding | 🟡 v1 weak |
| OAuth redirect hijack | state=sessionId validated | 🟡 mock |
| Secret leakage via proxy logs | Truncate bodies; no log keys | ✅ |
| SSRF via proxy forward | Allowlist upstream hostnames | ⬜ Q2 |
| XSS on checkout page | React escape; CSP header backlog | 🟡 |
| Merchant impersonation link | Link id opaque; expiry | ✅ |
| Replay confirm | Idempotent transferId | 🟡 |

---

## service key exposure

Internal routes require `X-MixPay-Service-Key`. Keys in Key Vault per env — not in git.

---

## pen test

Scheduled **2026-04** external test includes checkout path scope.

---

_action: @jonas SSRF allowlist ticket MPAY-4412_
