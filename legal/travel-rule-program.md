# Travel Rule program

**owner:** @amira · **engineering:** @raj · **status:** prod fields beta 2025

---

## scope

Applies when MixPay orchestrates transfers where:

- merchant is EU/EEA entity or payer/beneficiary in scope jurisdiction
- transfer amount ≥ **€1000** equivalent (configurable per merchant tier)
- asset is crypto VASP-to-VASP or VASP-to-self-hosted per local interpretation

MixPay collects and transmits Travel Rule data **as data processor** on behalf of merchant (DPA schedule 4).

---

## data elements (IVMS101 subset)

| field | source | stored |
|-------|--------|--------|
| originator name | merchant kyc | `ComplianceCases` + export |
| originator account | connection id | sql |
| beneficiary name | payment link / invoice | sql |
| beneficiary address | on-chain or provided | sql |
| asset + amount | transfer | sql |
| originating VASP | mixpay (if applicable) | static |
| beneficiary VASP | unknown / self-hosted flag | merchant attestation |

---

## implementation

| component | repo | endpoint |
|-----------|------|----------|
| compliance service | mixpay-compliance-service | `POST /v1/cases` |
| payments hook | mixpay-payments-api | pre-transfer screening |
| nordledger requirement | admin export | csv column set v2 |

**not implemented:** automatic TRISA network integration — manual export for T1 (@petra).

---

## exchange-specific notes

| exchange | travel rule api | our approach |
|----------|-----------------|--------------|
| coinbase | Travel Rules API (prime) | map fields pre-withdraw |
| binance | compliance questionnaire per account | merchant attestation in admin |
| kraken | withdrawal memo fields | map beneficiary name |
| gemini | institutional only | sales-only |
| bitstamp | EU focus — beneficiary address required | connector validates |

---

## failures

| code | action |
|------|--------|
| `TRAVEL_RULE_INCOMPLETE` | block transfer, notify merchant |
| `TRAVEL_RULE_REVIEW` | compliance queue @amira |

---

_review cadence: quarterly · next: jun 2026_
