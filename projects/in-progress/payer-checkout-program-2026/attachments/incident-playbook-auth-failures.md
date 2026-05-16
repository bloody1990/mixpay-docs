# Incident playbook — checkout auth failures

**severity:** P2 default · **owner:** @tomás

---

## symptoms

- Spike in `checkout_auth_poll` errors  
- Merchants report “stuck on Authorize”  
- Datadog alert `checkout.auth.timeout_rate`

---

## triage (15 min)

1. Identify integration(s) affected from logs.  
2. Check proxy-gateway health and vendor status.  
3. Check exchange connector status pages.  
4. Check if deploy recently changed orchestrator poll logic.

---

## mitigation

| cause | action |
|-------|--------|
| Proxy outage | Switch provider env; disable proxied tiles |
| Exchange outage | Status page comms; suggest wallet alternative |
| Bug in poll counter | Rollback orchestrator image |
| DB lock on CheckoutSessions | Scale payments-api; kill long transactions |

---

## communication

- Internal: #incidents thread template  
- External: status.mixpay.io component “Payer checkout”  
- Merchant: no email unless &gt;30 min (CS template in Notion)

---

## post-incident

- Update decision log  
- Add regression test to doc 24  

---

_related: MPAY-INC-91 proxy ban (Jan 2026)_
