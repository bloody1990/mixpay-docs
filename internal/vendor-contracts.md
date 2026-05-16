# Vendor & Contract Registry

_Last updated: May 2026. Owner: Tomás (contracts), Dimitar (technical). Ping both for changes._

| Vendor | Service | Status | Renewal | Cost/mo | Technical owner | Notes |
|--------|---------|--------|---------|---------|-----------------|-------|
| **Fireblocks** | Custody — enterprise wallet management | Active ✓ | Dec 2026 | ~€4,200 | Priya | Per-transaction + monthly. Nordledger requires this. |
| **Copper.co** | Custody — ClearLoop settlement | Active ✓ | Sep 2026 | ~€2,800 | Priya | Used by 1 client. Renewal conversation needed. |
| **BitGo** | Custody — multi-sig wallets | Active ✓ | Mar 2027 | ~€1,900 | Priya | PayrollChain integration. |
| **Anchorage Digital** | Custody — institutional | Active ✓ | Jun 2027 | ~€3,100 | Priya | Velox Finance requires this. |
| **Binance (API)** | Exchange connector | Active ✓ | — | Volume-based | Priya | No formal contract. API usage + per-withdrawal fees. |
| **Coinbase Advanced Trade** | Exchange connector | Active ✓ | — | Volume-based | Priya | Partnership agreement in place. Better rates than spot. |
| **Kraken** | Exchange connector | Active ✓ | — | Volume-based | Jakob | New (Jan 2026). Still in standard tier. |
| **OKX** | Exchange connector | Staging only | — | — | Jakob | Production pending. Contract not signed. |
| **Gemini** | Exchange connector | Active ✓ | — | Volume-based | Priya | Low volume. US clients primarily. |
| **Bitstamp** | Exchange connector | Active ✓ | — | Volume-based | Priya | |
| **Bybit** | Exchange connector | Active ✓ | — | Volume-based | Priya | |
| **Kucoin** | Exchange connector | Active ✓ | — | Volume-based | Priya | |
| **GateIO** | Exchange connector | Active ✓ | — | Volume-based | Priya | Lowest volume connector. |
| **QuickNode** | RPC nodes (EVM) | Active ✓ | Aug 2026 | €420 | Dimitar | Used by onchain-resolution service. |
| **Alchemy** | RPC nodes (EVM) | Active ✓ | Nov 2026 | €380 | Dimitar | Failover for QuickNode. |
| **Infura** | RPC nodes (EVM) | Active ✓ | Rolling | €290 | Dimitar | Third RPC fallback. Rate limited on free tier — need upgrade. |
| **Chainstack** | RPC nodes (Solana) | Active ✓ | Jan 2027 | €210 | Dimitar | Solana support, low utilization. |
| **Microsoft Azure** | Cloud infrastructure | Active ✓ | EA agreement | ~€18,000 | Jan | Enterprise Agreement. Dimitar + Tomás are account owners. |
| **Datadog** | Monitoring + APM | Active ✓ | Jul 2026 | €2,100 | Jan | Renew or evaluate Grafana Cloud. Jan preference: keep Datadog. |
| **PagerDuty** | On-call management | Active ✓ | Apr 2027 | €280 | Jan | |
| **1Password** | Secrets management | Active ✓ | Jun 2026 | €180 | Nadia | Company-wide. Renewal upcoming. |
| **GitHub** | Source control + CI | Active ✓ | — | €340 | Jan | Teams plan. |
| **ComplyAdvantage** | AML screening | Pending ⏳ | — | ~€3,500 est. | Elena | Contract in legal review. ETA unclear. Required for travel rule compliance. |
| **Sumsub** | KYB / identity verification | Planned Q3 | — | ~€1,800 est. | Elena | Required for self-serve onboarding (RFC-030). |
| **Notabene** | Travel rule compliance | Planned Q3 | — | ~€2,400 est. | Rauf + Elena | Travel rule implementation plan approved. |
| **Stripe Identity** | Identity verification (exploring) | Exploring | — | — | Marco | Alternative to Sumsub. Marco evaluating. |
| **Sievert & Koch GmbH** | External pentest | Annual | Q3 2026 | ~€18k/year | Rauf | Annual pentest. Next scope should include connectors. Rauf may use different vendor. |

---

**Notes:**

- **Infura** is on the free tier and has been rate limiting us in non-peak hours. Jan needs to upgrade before this becomes an incident. Low priority because QuickNode + Alchemy handle primary load.
- **Copper.co renewal** (Sep 2026) — only 1 client uses this connector. Tomás evaluating whether to renew or migrate the client to Fireblocks.
- **ComplyAdvantage + Sumsub** are both budget-approved but contracts are delayed. Elena is primary on both; Tomás has the POs ready.
- **Azure EA** cost breakdown by service available in Tomás's cost dashboard (Azure Cost Management). Largest components: Azure SQL (€4.2k), Container Apps (€3.8k), Service Bus (€1.1k), Key Vault (€420).
- **Datadog vs Grafana Cloud evaluation**: Jan wants to evaluate Grafana Cloud at EA renewal (July 2026). Potential 40% savings. Dimitar supportive; Rauf wants to validate that Datadog's security monitoring features are replaceable.
