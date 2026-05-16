# Project: 0x DEX swap integration (planned)

| field | value |
|-------|-------|
| **status** | 📋 planned Q3 2026 |
| **eng lead** | @priya |
| **TDD** | TDD-038 |
| **legal** | per-merchant addendum required |

---

## objective

Same-chain swaps on EVM where merchant has no CEX pair — e.g. long-tail ERC20 → USDC.

---

## upstream

**0x Swap API:** `GET https://api.0x.org/swap/v1/quote`

Params: `sellToken`, `buyToken`, `sellAmount`, `takerAddress`

---

## flow

1. payments-api requests 0x quote
2. attach platform fee via FeeEngine on buy amount
3. execution via merchant wallet connector `eth_sendTransaction` with calldata from 0x

---

## merchants

Helix, Acme (opt-in) — gaming token payouts
