# TDD-058: On-chain resolution + multi-RPC connectors

| field | value |
|-------|-------|
| **status** | implemented (mock indexers) |
| **owner** | @connectors + @platform |
| **repos** | mixpay-rpc-alchemy, mixpay-rpc-infura, mixpay-rpc-quicknode, mixpay-rpc-chainstack, mixpay-onchain-resolution |

---

## problem

Wallet/custody sometimes returns `submitted` **without** `txHash` (mempool delay, custodian batching). Finance needs confirmed chain execution for settlement.

---

## design

### RPC providers as first-class connectors

Four separate deployables (vendor isolation, key rotation, SLA tiers). Each exposes internal JSON-RPC + scan stub.

### resolution service

Single orchestrator:

1. Parallel `POST …/scan/candidates` with `from_address`, `to_address`, `amount`, `asset`, `not_before` / `not_after`, optional `tx_hash`.
2. Merge by `txHash`; score (address match, amount tolerance, confirmation depth, field coverage).
3. Verify winner via `eth_getTransactionReceipt` on first RPC that answers.

### payments-api integration

When connector returns `submitted` with empty `externalRef`, payments calls `IOnchainResolutionClient` before fan-out side effects.

### wallet-connector mock

~20% of transfers omit `txHash` (deterministic: destination length mod 5) to exercise resolution path.

---

## future

- ERC-20 `Transfer` log decoding (not just native value)
- L2 / Solana adapters as separate connector types
- Store resolution attempts in SQL for audit

---

_authors: @kristjan @markus_
