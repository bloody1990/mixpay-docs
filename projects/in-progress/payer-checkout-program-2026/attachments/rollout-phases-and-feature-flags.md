# Rollout phases & feature flags

**owner:** @rasmus · **v1.0**

---

## phases

| phase | audience | flags | dates |
|-------|----------|-------|-------|
| P0 | internal dogfood | `checkout_v2=on` dev only | done |
| P1 | Acme + Helix (3 merchants) | allowlist client ids | 2026-04-01 |
| P2 | 10% EU merchants random | `checkout_v2_pct=10` | 2026-04-15 |
| P3 | 100% EU | `checkout_v2=on` default | 2026-05-15 |
| P4 | US merchants | legal gate | TBD |

---

## flags (Azure App Configuration)

| key | type | default |
|-----|------|---------|
| checkout_v2 | bool | false |
| checkout_v2_pct | int 0-100 | 0 |
| checkout_v2_allowlist | csv guids | empty |
| checkout_proxy_required | bool | true |

---

## kill switch

Set `checkout_v2=false` globally → frontend falls back to legacy single-button checkout (component flag in `Checkout.tsx` backlog).

---

## comms

- Merchant email template doc 35  
- Status page subcomponent “Payer checkout”  

---

_rollback tested 2026-03-10 — RTO &lt;15 min_
