# RFC-028: Cross-Chain Settlement

**Author:** Priya  
**Status:** Draft  
**Date:** February 2026  
**Decision needed:** Q2 2026 — Elena + Markus  
**Slack thread:** #rfc-028-cross-chain

---

## Problem

Merchants want to receive tokens on one chain while payers send tokens on another. Example: Velox Finance wants to receive USDC on Base; their customers pay in ETH on Ethereum mainnet. Today we cannot fulfill this — we only support same-asset, same-chain transfers (or conversion where the merchant and payer are connected to the same exchange).

Cross-chain transfers would unlock:
- New enterprise deal types (Velox Finance signed specifically on the promise this is coming)
- Multi-chain merchant payouts without requiring the merchant to have exchange accounts on every chain

---

## Options

### Option A: Partner with a bridge aggregator (LI.FI or Squid)

**How it works:**
- Customer sends ETH on Ethereum to our routing address
- We call LI.FI/Squid to bridge to USDC on Base
- Merchant receives USDC on Base

**Pros:**
- No bridge contracts to maintain
- Multi-chain coverage from day one (LI.FI supports 15+ chains)
- Fee transparency (they expose fee APIs)

**Cons:**
- We don't control the bridge — if LI.FI has an exploit, our merchants are exposed
- Custody gap during bridging (funds "in flight" are technically with the bridge protocol)
- Regulatory ambiguity: are we acting as a money transmitter during the bridge window?

**Elena's concern:** "The custody gap is a travel rule gray area. We'd be sending funds to a bridge without knowing the beneficiary info for the intermediate hop. This might require VASP-to-VASP protocols we don't have."

### Option B: Build in-house routing

**How it works:**
- Deploy contracts on each chain
- Manage liquidity pools for the most common pairs
- Atomic swaps where possible

**Pros:**
- Full control over the user experience and fees
- No third-party custody risk

**Cons:**
- 12–18 months of engineering work minimum
- Smart contract security risk (exploits) — we are not a protocol company
- Liquidity management is a new business competency we don't have

Markus's position: "We are not building bridges. If you want this, tell me which partner."

### Option C: Defer cross-chain, expand exchange connector coverage

Continue improving the exchange connector model (Kraken, OKX, etc.) so more merchants can do same-chain or exchange-mediated conversions. Cross-chain is nice-to-have until we have clear enterprise demand.

**Markus leans toward this.** The Velox Finance deal is signed; their cross-chain needs can be handled by Anchorage custody + Coinbase exchange in the interim.

---

## Recommendation (Priya)

**Option A with Option C as fallback.**

Partner with LI.FI for cross-chain. Keep the integration shallow — use them as a last-resort bridge when exchange connector routing fails. Most transfers will still go through exchange connectors (no bridge needed). Only activate bridge for pairs where no connector path exists.

Timeline estimate:
- Q3 2026: LI.FI integration scoped and designed
- Q4 2026: Beta for 2–3 enterprise merchants (Velox, maybe Nordledger)
- Q1 2027: GA if no incidents

Regulatory path: Elena and Rauf to assess travel rule obligations for bridge hops before GA.

---

## Open questions

- Does the LI.FI integration require us to register as a VASP in additional jurisdictions? (Elena, Q2 2026)
- Can we get LI.FI to sign an indemnity for smart contract exploits? (Tomás + legal)
- Does Velox Finance accept a Q4 2026 beta timeline, or do they need this sooner? (Camille)
- RFC approval process: Elena and Markus need to meet and decide by June 15. (Elena)

---

## References

- `mixpay-docs/legal/mica-compliance-gap-analysis.md` — VASP classification context
- `mixpay-docs/legal/travel-rule-implementation-plan.md` — travel rule background
- `mixpay-docs/internal/client-accounts.md` — Velox Finance notes
