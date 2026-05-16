hmac service auth (2024 wiki copy)

valid until oct 2025 when we finished moving to X-MixPay-Service-Key.

```
X-MixPay-Signature: v1=<hex>
X-MixPay-Timestamp: <unix>
```

canonical string: `{timestamp}\n{method}\n{path}\n{sha256(body)}`

clock skew caused pain in multi-region. rotation harder than static service keys behind mtls.

timeline: dual accept apr-jul 2025, warnings jul-oct, off oct 2025.

current doc: mixpay-common/headers/service-auth.md
