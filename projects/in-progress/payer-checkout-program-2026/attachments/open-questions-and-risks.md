# Open questions & risks

**owner:** @jana · **last updated:** 2026-03-15

---

## open questions

| # | question | owner | status |
|---|----------|-------|--------|
| Q1 | Show merchant legal name on checkout? | @elena | open |
| Q2 | Allow payer amount &lt; link amount? | @elena | deferred Q3 |
| Q3 | Real Binance OAuth vs mock for Acme pilot? | @georgi | mock for pilot |
| Q4 | CSP policy for checkout domain | @rasmus | open |
| Q5 | HubSpot event sync | @luca | backlog |

---

## risks

| risk | impact | likelihood | mitigation |
|------|--------|------------|------------|
| Exchange API policy change | high | med | Monitor; proxy rotation |
| Proxy cost overrun | med | high | Monthly cap @eva |
| Mock auth confuses pilot users | med | med | Clear “demo mode” banner staging only |
| Session table growth | low | high | Index + archive job Q4 |
| Wallet in-app browser breaks WC | med | med | Detect UA; show warning |
| Legal US geoblock incomplete | high | low | Block US IP at edge Q2 |

---

## assumptions (validate)

- Merchants already have Connections for integrations they want payers to use.  
- Payers accept 2–3 min auth for exchanges.  
- One payment link currency maps to catalog asset filter.

---

_review weekly in steering_
