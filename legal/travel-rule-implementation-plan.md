# Travel Rule Implementation Plan

**Author:** Elena Vasquez, Rauf Aliyev  
**Date:** Q1 2026  
**Status:** Planning — implementation Q3 2026  
**Budget:** Approved by Tomás (€2,400/mo Notabene, est.)

---

## What the travel rule requires

The FATF Travel Rule (and EU's Transfer of Funds Regulation / TFR) requires that for crypto transfers above €1,000, the transferring VASP must collect and transmit originator and beneficiary information to the receiving VASP.

**Required information:**
- Originator: name, account number/wallet address, physical address or national identity number or customer ID
- Beneficiary: name, account number/wallet address

This is analogous to the wire transfer travel rule that traditional banks have followed for decades.

---

## Why this matters for MixPay

When a merchant's customer sends crypto to complete a payment, we receive funds and route them. If we are classified as a VASP (which we likely are under MiCA — see mica-compliance-gap-analysis.md):
- We are the "transferring VASP" when we initiate a withdrawal to an exchange
- We are the "receiving VASP" when a customer sends funds to a routing address

Both directions require travel rule data exchange with counterparty VASPs.

---

## Current state

We collect no travel rule data today. The compliance service (launched Q2 2025) does transaction screening but does not handle originator/beneficiary data for transmission to counterparty VASPs.

Technically, we have been in violation of TFR since December 2024 (when MiCA travel rule provisions came into force). We are relying on the "safe harbor" period while EFSA finalizes guidance. This is a legal risk — Elena has documented the exposure.

---

## Proposed solution: Notabene integration

**Notabene** is a VASP-to-VASP travel rule protocol provider. They support TRISA, OpenVASP, and direct integrations with major exchanges.

What Notabene provides:
- Discovery of counterparty VASP for a given wallet address
- Secure transmission of originator/beneficiary data to the counterparty VASP
- Receipt and storage of inbound travel rule data
- Compliance workflow for unhosted wallets (customer's self-custody address)

**Contract status:** Vendor selected. Contract in legal review (Van Campen Liem). Expected signature Q2 2026.

---

## Implementation approach

### Phase 1: Data collection (Q3 2026)

Add fields to the checkout session and transfer creation flows to capture:
- Originator name (merchant's customer — can be derived from KYB if customer has MixPay account, otherwise prompted)
- Originator address (wallet address used to send)

New checkout-orchestrator field: `originatorInfo: { name, address, customerRef }`

### Phase 2: Notabene API integration (Q3 2026)

When a transfer is initiated:
1. Compliance service calls Notabene to discover if the destination address is a known VASP
2. If VASP identified: transmit travel rule data to them via Notabene
3. If unhosted wallet: apply enhanced scrutiny for amounts >€3k (per TFR threshold for unhosted)
4. Store Notabene transaction reference on transfer record

### Phase 3: Inbound travel rule (Q4 2026)

For incoming transfers (customer → our routing address):
- Register our routing addresses with Notabene so counterparty VASPs can transmit to us
- Compliance service receives inbound travel rule data
- Store alongside transfer record for compliance case access

---

## Architecture impact

- **compliance-service**: Add `TravelRuleRecord` model and Notabene client integration
- **checkout-orchestrator**: Add originator info fields to checkout session
- **payments-api**: Store travel rule reference on transfer record
- **data-exports**: Include travel rule data in compliance exports

---

## Unhosted wallet handling

For transfers from/to self-custody wallets (MetaMask, etc.), the travel rule requires "enhanced due diligence" above certain thresholds. MiCA guidance on exact thresholds is still emerging.

Our current position (Elena): apply same-as-VASP treatment for amounts >€1,000 from unhosted wallets. Prompt customer for name + verification. This is conservative and may be relaxed once EFSA guidance is clearer.

---

## Timeline

| Milestone | Date | Owner |
|-----------|------|-------|
| Notabene contract signed | Q2 2026 | Elena + Tomás |
| Data collection fields (checkout + transfer) | Q3 2026 | Viktor + Andrei |
| Notabene API integration (compliance service) | Q3 2026 | Linh |
| Inbound travel rule (routing address registration) | Q4 2026 | Linh + Rauf |
| Full travel rule compliance for new transfers | Q4 2026 | Elena |

---

## Open questions

- Do our custody partners (Fireblocks, Anchorage) handle travel rule on their side when we initiate a custody transfer, or are we responsible? (Priya to check with each custody provider)
- What is the exact threshold for unhosted wallet enhanced due diligence under EFSA guidance? (Elena monitoring)
- Does the Notabene integration need to be disclosed in client onboarding terms? (Van Campen Liem to advise)
