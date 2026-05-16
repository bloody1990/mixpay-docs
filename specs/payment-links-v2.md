# payment links (current-ish)

updated feb 2026 — payments team

merchants create checkout urls that lock amount + currency until expiry. customer pays from connected exchange or wallet.

`POST /v1/payment-links` on mixpay-payments-api. contract in mixpay-common/openapi/payments-api.yaml

request example:
```json
{ "amount": "250.00", "currency": "USDT", "expiresInMinutes": 60, "metadata": { "orderId": "ORD-9921" } }
```

response has `checkoutUrl` like `{CheckoutBaseUrl}/{uuid}`.

rules we agreed on:
- expiry max 7 days (not all enforced in code yet tbh)
- one successful payment per pending link
- expired links should 410 on checkout — todo

db: PaymentLinks table.

old jwt approach is payment-links-v1.md in same folder — don't implement from that.

out of scope: fiat, subscriptions.
