# Incident: INC-041 — Binance Double Settlement

**Severity:** SEV-2  
**Date:** 2023-11-08  
**Detected by:** Viktor (reconciliation script flagged duplicate external refs)  
**Resolved:** 2023-11-08 (same day, financial remediation over 3 days)  
**Incident commander:** Priya  
**Post-mortem date:** 2023-11-13  
**Financial impact:** €18,420 (3 merchants, 7 transfers)

---

## Summary

The Binance connector (`mixpay-exchange-binance`) retried failed withdrawal requests on a non-idempotent Binance API endpoint. When Binance returned a 500 error (network timeout on their side), our retry logic re-submitted the withdrawal without an idempotency key, resulting in duplicate withdrawals. Three merchants received double settlement for 7 transfers totaling €18,420.

MixPay refunded the difference in full. Binance would not reverse the transactions; we absorbed the loss.

---

## Timeline

| Time (UTC) | Event |
|------------|-------|
| 2023-11-07 22:41 | Binance API experiences intermittent 500s (~15 min window) |
| 2023-11-07 22:41–22:56 | 7 withdrawal requests retried by connector retry logic |
| 2023-11-07 22:57 | All 14 withdrawals (7 original + 7 duplicate) confirmed by Binance |
| 2023-11-08 09:15 | Viktor's daily reconciliation script detects duplicate external refs |
| 2023-11-08 09:22 | Priya paged, incident declared SEV-2 |
| 2023-11-08 09:40 | Root cause identified |
| 2023-11-08 10:00 | Binance connector hotfixed: idempotency key added to all withdrawal requests |
| 2023-11-08 10:30 | Fix deployed, all connectors restarted |
| 2023-11-08 11:00 | Affected merchants notified (M-011, M-047, M-102) |
| 2023-11-09 | Merchant refunds initiated (via MixPay wallet balance credit) |
| 2023-11-11 | All refunds confirmed |

---

## Affected merchants

| Merchant ID | Duplicate transfers | Amount |
|------------|---------------------|--------|
| M-011 | 3 | €9,210 |
| M-047 | 2 | €5,880 |
| M-102 | 2 | €3,330 |

Merchant IDs anonymized in this document per our data handling policy. Full details in the incident Slack channel archive and the refund ledger (finance/refunds-2023-11.xlsx).

---

## Root cause

The Binance Withdrawal API (`POST /sapi/v1/capital/withdraw/apply`) requires a unique `clientOrderId` (their term for idempotency key) to prevent duplicate submissions. Our connector implementation did not pass this field — it was not present in the original connector code from October 2023.

When Binance returned a 504 (gateway timeout) rather than a 200, our retry logic (exponential backoff, 3 retries) re-submitted the request. Binance processed both the original and the retry as separate withdrawals.

This bug existed in the connector since initial implementation. The intermittent Binance outage was the trigger that exposed it.

---

## Contributing factors

- **No idempotency key in initial implementation**: The connector SDK's `WithdrawalRequest` type didn't have an `IdempotencyKey` field. Added post-incident.
- **Retry logic without idempotency**: Standard retry-on-5xx is safe only for idempotent operations. Withdrawals are not inherently idempotent.
- **Invoice IDs were ints until October 2023** (see migration 007): The transfer ID we would have used as an idempotency key was a sequential integer — could theoretically collide across environments. This was fixed before the incident but was a related design issue.
- **No duplicate detection**: Reconciliation caught it next morning, not in real-time.

---

## Remediation

**Immediate:**
- Added `clientOrderId` (ULID of our transfer ID) to all Binance withdrawal requests
- Audited all other exchange connectors for the same issue — Coinbase had idempotency via their `idem` field, others were audited and fixed where missing

**Short term:**
- Added real-time duplicate external ref check in TransferService before executing
- Connector SDK `WithdrawalRequest` type now requires `IdempotencyKey` field — compile-time enforcement

**Process:**
- Reconciliation script now runs hourly, not daily
- New checklist item in connector review: "does this exchange's withdrawal API support idempotency keys? How?"

---

## Follow-up items

- [x] All connector idempotency audited
- [x] SDK `WithdrawalRequest.IdempotencyKey` field required
- [x] Hourly reconciliation
- [ ] Real-time duplicate detection (transfer service) — shipped Q1 2024
- [ ] Automated reconciliation alerts to Slack — Jan (done Q2 2024)
