# Bridge & swap — regulatory review (gate)

**status:** draft for Q2 2026 board · **author:** @amira + external counsel · **engineering:** @priya @elena

---

## question

Does offering **cross-chain bridging** or **aggregated swap routing** change MixPay's regulatory classification in Estonia/EU?

---

## proposed product (technical)

See ../specs/bridging-and-swaps.md and TDD-033, TDD-046.

- **same-chain swap:** payer USDC → merchant USDT via exchange convert APIs or 0x — **lower risk** (already shipped conversion v2)
- **cross-chain bridge:** payer ETH mainnet → merchant receives Polygon USDC via third-party bridge (Li.Fi, Socket, etc.) — **higher risk**

---

## legal analysis (summary)

| model | custody? | mixpay selects route? | preliminary view |
|-------|----------|----------------------|----------------|
| A — quote only, merchant executes | no | no | likely unchanged |
| B — mixpay submits bridge tx via merchant wallet | no | yes | **needs FIU informal guidance** |
| C — mixpay holds interim float | yes | yes | **unacceptable** |

**current plan:** pursue **model B** with explicit merchant opt-in + liability shift in contract schedule.

---

## conditions for pilot approval

1. No MixPay-owned hot wallets on bridge paths
2. Bridge provider DD folder (Li.Fi, Socket) complete @petra
3. Checkout disclosure: bridge time + bridge provider name
4. Geo-fence UK retail payers until FCA review
5. Acme + NordLedger written acknowledgment

---

## swap-specific (exchange APIs)

Using exchange native convert (Binance Convert, Coinbase convert, OKX trade) is **already approved** under 2025 conversion launch legal memo.

DEX aggregation (0x) approved for **quote display**; execution requires per-merchant legal addendum.

---

## decision deadline

**2026-06-30** — @elena go/no-go ties to ../projects/planned/cross-chain-pilot-2026.md

---

_counsel comments in drive / Legal / Bridge Review / 2026-02 (confidential)_
