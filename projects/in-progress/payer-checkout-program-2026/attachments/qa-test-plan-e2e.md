# QA test plan — payer checkout E2E

**owner:** @nadia · **v1.0** · **environment:** staging

---

## scope

Full wizard: amount → integration → auth → confirm for each catalog provider (mock auth).

---

## test cases

| id | provider | steps | expected |
|----|----------|-------|----------|
| TC-01 | binance | happy | confirmed + transferId |
| TC-02 | coinbase | happy | confirmed |
| TC-03 | metamask | happy | confirmed |
| TC-04 | kraken | happy | confirmed |
| TC-05 | fireblocks | happy | confirmed or policy timeout message |
| TC-06 | walletconnect | happy | confirmed |
| TC-07 | binance | poll timeout | AUTH_TIMEOUT message |
| TC-08 | any | no merchant connection | error on confirm |
| TC-09 | edge | direct payments 5100 vs 5080 | 5080 required for checkout |
| TC-10 | proxy | kill proxy container | graceful degradation message |

---

## regression

- Payment link create (merchant JWT)  
- Webhook `transfer.updated` still fires  
- Admin retry transfer unrelated  

---

## automation

Playwright suite `e2e/checkout.spec.ts` — **not committed** (backlog MPAY-4398).

---

## sign-off

| role | name | date |
|------|------|------|
| QA | @nadia | |
| Eng | @jonas | |
| Product | @elena | |
