rest between services

**headers (all calls)**
```
X-MixPay-Request-Id
X-MixPay-Client-Id
X-MixPay-Signature   # v1 hmac
X-MixPay-Timestamp
```

service keys doc in mixpay-common is newer, not everyone updated call sites.

**timeouts**

| from | to | sec |
|------|-----|-----|
| payments | exchange | 30 |
| payments | wallet | 45 |
| frontend | payments | 15 |

**retries:** POST /v1/transfers auto-retries 3x — **false, we explicitly don't**

**errors:** `{ error, code, requestId }`

versioning: `/v1/` only, no v2 yet (payment links v2 doc name is about product version not url prefix, confusing)
