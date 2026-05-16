# Wallet & custody upstream API reference

**owner:** @ivana @oleg · **legal:** ../legal/custody-vs-orchestration-legal-memo.md

---

## MetaMask / WalletConnect (`mixpay-wallet-connector`)

| MixPay | Upstream | protocol |
|--------|----------|----------|
| `POST /v1/connections` | WalletConnect v2 `pair` + session | relay.walletconnect.com |
| `POST /v1/transfers` | `eth_sendTransaction` JSON-RPC | via WC or injected provider |
| balance | `eth_getBalance` / ERC20 `balanceOf` | JSON-RPC |
| chain switch | `wallet_switchEthereumChain` | EIP-3326 |

**Docs:** https://docs.walletconnect.com/ · https://docs.metamask.io/wallet/

---

## Fireblocks (`mixpay-custody-fireblocks`)

**Base:** `https://api.fireblocks.io/v1`  
**Auth:** API key + RSA request signing  
**Docs:** https://developers.fireblocks.com/

| MixPay | Upstream | method |
|--------|----------|--------|
| `GET /v1/vaults` | `/v1/vault/accounts` | GET |
| `POST /v1/transfers` | `/v1/transactions` | POST |
| status | `/v1/transactions/{txId}` | GET |
| validate | `/v1/management/api_users` | GET |

---

## Copper (`mixpay-custody-copper`)

**Base:** Copper API (institutional)  
**Docs:** https://docs.copper.co/

| MixPay | Upstream |
|--------|----------|
| `POST /v1/transfers` | `POST /platform/orders` (withdrawal) |
| balances | `GET /platform/portfolios/{id}/accounts` |

**sales-only** enterprise template @oleg

---

## BitGo (`mixpay-custody-bitgo`)

**Base:** `https://app.bitgo.com/api/v2`  
**Docs:** https://developers.bitgo.com/

| MixPay | Upstream |
|--------|----------|
| `POST /v1/transfers` | `POST /{coin}/wallet/{walletId}/sendcoins` |
| balances | `GET /{coin}/wallet/{walletId}` |

---

## Anchorage (`mixpay-custody-anchorage`)

**Base:** Anchorage Digital API (institutional)  
**Docs:** provider portal

| MixPay | Upstream |
|--------|----------|
| `POST /v1/transfers` | `POST /v2/transactions` |
| vaults | `GET /v2/vaults` |

**DD:** in progress for vega logistics

---

## Gnosis Safe (`mixpay-wallet-safe`)

| MixPay | Upstream |
|--------|----------|
| `POST /v1/transfers` | Safe Transaction Service `POST /api/v1/safes/{address}/multisig-transactions/` |
| propose tx | Safe{Core} SDK `createTransaction` |
| status | `GET .../multisig-transactions/{safeTxHash}` |

**Docs:** https://docs.safe.global/ · https://safe-transaction-mainnet.safe.global/

Returns `pending_signatures` until threshold met.

---

## routing (payments-api)

`WalletClient.ResolveWalletOrCustodyUrl(provider)` → connector base URL.

---

_TDDs: TDD-026–TDD-032_
