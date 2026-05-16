# Compliance memo — payer-facing checkout flow

**author:** @amira · **status:** signed 2026-02-10 · **refs:** Estonia VASP registration

---

## conclusion

Payer checkout v1 **does not** create a direct relationship between payer and MixPay. Payer authorizes payment **to merchant** using payer’s own exchange/wallet credentials. MixPay remains **technical processor** for merchant.

---

## scope reviewed

- Integration catalog (6 providers)  
- Proxy egress to exchange APIs  
- Session storage in EU SQL  
- No payer KYC collection v1  

---

## requirements

| req | implementation |
|-----|----------------|
| Travel rule | Not triggered — payer not onboarded; merchant responsible for &gt;€1000 if applicable |
| AML monitoring | Merchant-level only; payer wallet addresses logged on transfer |
| Marketing claims | Trust badges require separate sign-off (@yasmin doc 16) |
| Data residency | EU-west SQL + EU proxy vendors with DPA |

---

## restrictions

- No US-person targeted marketing until US counsel review  
- Binance.com vs Binance.US — catalog shows .com only; geoblock at edge backlog  

---

_signed PDF in legal vault: `2026-02-10-payer-checkout-memo.pdf`_
