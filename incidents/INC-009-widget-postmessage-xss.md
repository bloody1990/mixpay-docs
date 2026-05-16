# Incident: MPAY-SEC-07 / INC-009 — Widget postMessage Origin Bypass

**Severity:** Medium  
**Date:** 2022-09-14  
**Detected by:** External researcher (responsible disclosure)  
**Resolved:** 2022-09-20 (widget v1.4.2)  
**Incident commander:** Markus  
**Post-mortem date:** 2022-09-23

---

## Summary

A researcher disclosed a postMessage origin validation bypass in the MixPay checkout widget (`mixpay-checkout-widget`). The widget accepted postMessage events from any origin, including cross-origin pages. An attacker embedding the widget in a malicious iframe could send crafted postMessage events to trigger state changes in the checkout session (e.g., marking a session as paid without a real transfer).

No confirmed exploitation in production. No customer data exfiltrated.

---

## Timeline

| Time (UTC) | Event |
|------------|-------|
| 2022-09-14 09:12 | Researcher emails security@mixpay.io with PoC |
| 2022-09-14 10:30 | Rauf (not yet hired) — Markus triages, loops in Viktor |
| 2022-09-14 12:00 | PoC reproduced in dev environment |
| 2022-09-14 13:00 | Severity assessed as Medium (requires attacker to host a malicious page AND get a victim to visit it) |
| 2022-09-15 09:00 | Fix developed: strict origin whitelist in widget |
| 2022-09-16 14:00 | Fix deployed to staging, tested |
| 2022-09-20 11:00 | Widget v1.4.2 deployed to CDN |
| 2022-09-20 12:00 | Researcher notified, coordinated disclosure agreed |
| 2022-09-23 | Post-mortem |

---

## Root cause

The widget's `window.addEventListener('message', handler)` did not validate `event.origin`. Any page could send a `{ type: 'PAYMENT_COMPLETE', sessionId: '...' }` message and the widget would dispatch it to the parent page.

The parent page integration (merchant's own site) trusted the widget's events to update UI state. In a worst case, a merchant with server-side "trust widget event" logic could have been tricked into marking an order as paid.

---

## Impact

- No confirmed exploitation
- No data exfiltration
- Theoretical: fraudulent payment confirmation for merchants with naive event-trust patterns
- 12 merchants were on the iframe widget at the time

---

## Remediation

Widget v1.4.2:
- `event.origin` validated against a whitelist configured by the merchant at widget init time
- Default: only accepts messages from `app.mixpay.io` (the checkout page origin)
- Merchants embedding on custom domains must pass `allowedOrigins: ['https://checkout.yoursite.com']`
- Added Content-Security-Policy headers on the widget CDN response

---

## Follow-up items

- [x] All 12 active widget merchants notified and asked to update integration
- [x] Widget documentation updated with security notes
- [ ] Security review of postMessage patterns across other JS assets — Rauf (hired Q3 2023, this will be on his list)
- [ ] Bug bounty policy formalized — still not done as of 2026

---

## Reference

MPAY-SEC-07 is how this is referenced in the 2022 retro and in older Slack threads.
