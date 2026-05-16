payment links v1 — jwt era

written april 2025, backdated notes from 2024 cleanup

checkout was `POST /api/checkout/sessions` on the monolith. returned:

```json
{ "token": "eyJ...", "url": "https://pay.mixpay.io/l?token=eyJ..." }
```

problems: couldn't attach much metadata, revoking meant key rotation, merchant id visible in url (privacy review FIND-224).

sunset oct 2025. see payment-links-v2.md for what we do now.

implementation was mixpay-api-legacy checkout-sessions route + mixpay-checkout-widget iframe.

LegacyJwt column was planned in migration 004, never applied in our env.
