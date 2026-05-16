# Client Account Registry

_Last updated: May 2026. CRM substitute until we implement something proper._  
_Owner: Marco (product), Camille/Tobias (CS)_

| Client | Tier | Exchanges | Custody | GMV/mo (est.) | ARR | CSM | Status | Notes |
|--------|------|-----------|---------|---------------|-----|-----|--------|-------|
| Nordledger | Enterprise | Coinbase, Fireblocks | Fireblocks | €420k | €42k | Camille | Active ✓ | Anchor client. Compliance use case. David Reinholt is CCO contact. |
| Helix | Enterprise | Binance, Coinbase | — | €280k | €31k | Camille | Active ✓ | High-volume, sensitive to latency. Min is PM contact. |
| PayrollChain | Enterprise | Binance | BitGo | €190k | €24k | Camille | Active ✓ | Payroll crypto disbursements. On conversion v2. |
| CryptoFlow GmbH | Enterprise | Kraken, Binance | — | €140k | €18k | Camille | Active ✓ | New Kraken connector driven by this client. |
| Velox Finance | Enterprise | Coinbase, Anchorage | Anchorage | €110k | €16k | Camille | Active ✓ | Signed Apr 2026. Pilot on cross-chain (RFC-028 blocker?) |
| Acme Corp | Growth | Coinbase | — | €45k | €8k | Tobias | At-risk ⚠️ | Contract renewal Q2 2026. Using minimal features. Camille to call. |
| Stellar Host | SMB | Binance | — | €12k | €2.4k | Tobias | Active ✓ | Original pivot merchant from 2022 retro story. |
| GreenByte Labs | Growth | Coinbase | — | €38k | €5.6k | Tobias | Active ✓ | eCommerce, high conversion query volume. |
| TrustPay EU | Growth | Kraken | — | €29k | €4.8k | Tobias | Active ✓ | Joined post-Kraken launch. |
| BlockSend | SMB | Binance | — | €8k | €1.8k | Tobias | Active ✓ | Freelancer payments use case. |
| Meridian Capital | Growth | Coinbase, Gemini | — | €62k | €7.2k | Tobias | Active ✓ | Investment firm accepting LP payments. |
| Flink Payments | Growth | Binance | — | €41k | €5.4k | Tobias | Active ✓ | German embedded finance startup. |
| CoinRoute | SMB | Binance | — | €6k | €1.2k | Tobias | Churned ❌ | Churned Q1 2026. Reason: moved to own Binance integration. |
| Nordic Pay | SMB | Coinbase | — | €9k | €1.8k | Tobias | At-risk ⚠️ | Support tickets elevated. Invoice export format complaint. |
| Hive Commerce | SMB | Binance | — | €5k | €960 | Tobias | Active ✓ | Marketplace, 200+ sellers. Low touch. |
| Arbor Finance | Growth | Gemini | — | €27k | €3.6k | Tobias | Active ✓ | Gemini-preferred (US entity, EU ops). |
| DataVault | SMB | Coinbase | — | €4k | €840 | Tobias | Active ✓ | SaaS subscription payments. |
| Proxima Labs | SMB | Binance | — | €3k | €720 | Tobias | Active ✓ | Dev tools company. Very low support needs. |
| MintFlow | Growth | Coinbase, Kraken | — | €51k | €6k | Tobias | Active ✓ | New in Q1 2026. Strong growth trajectory. |
| LedgerSense | SMB | Coinbase | — | €7k | €1.44k | Tobias | Active ✓ | Accounting software with crypto bookkeeping. |

---

**Tier definitions:**
- **SMB**: <€50k monthly GMV, self-serve or light-touch onboarding
- **Growth**: €50k–€200k monthly GMV, dedicated CS check-in quarterly
- **Enterprise**: >€200k monthly GMV or >€15k ARR, dedicated CSM, SLA applies

**Total enterprise ARR:** ~€131k  
**Total estimated ARR (all tiers):** ~€220k/mo → ~€2.64M annualized (aligns with Q1 2026 actuals)

**Notes:**
- CoinRoute churn analysis: pure price/self-service. No product failure. Binance API is free, ours isn't. Acceptable loss.
- Acme Corp escalation: need product demo of compliance case management before renewal. Elena + Camille to coordinate.
- Velox Finance cross-chain interest: they want to receive USDC on Base but their customers pay on Ethereum. This is exactly the RFC-028 use case.
