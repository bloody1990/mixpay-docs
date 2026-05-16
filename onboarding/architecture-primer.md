# Architecture Primer: How MixPay Works

**Author:** Dimitar  
**Audience:** New engineers  
**Last updated:** March 2026

This is the "how does anything actually work" doc. Read the system-overview first for the diagram; this doc explains the *why* and the story behind each piece.

---

## The core problem MixPay solves

A merchant has a business in euros. Their customers sometimes want to pay in crypto (USDC, ETH, BTC). The merchant doesn't want to think about wallets, exchange accounts, or blockchain. They want: "customer paid, I got my euros."

MixPay sits in the middle:
1. Merchant creates a payment link (€100 equivalent)
2. Customer opens the link, sees the checkout
3. Customer connects their wallet or exchange account and pays in USDC (or whatever)
4. MixPay routes the payment, converts if needed, and settles to the merchant's connected exchange account
5. Merchant withdraws to their bank themselves (we don't do fiat off-ramp — see vision-2026.md for why)

The "routing to exchange account" part is where most of our infrastructure lives.

---

## The checkout flow (step by step)

```
Merchant portal (frontend)
  → creates PaymentLink (payments-api)
  
Customer opens checkout URL
  → checkout-orchestrator creates CheckoutSession
  → customer selects integration (e.g., "pay with Binance")
  → orchestrator authenticates customer with Binance via OAuth2
  → orchestrator locks a conversion quote (if merchant receives USDC but customer pays ETH)
  
Customer confirms
  → orchestrator calls payments-api: ExecuteTransfer
  → payments-api calls exchange connector (e.g., mixpay-exchange-binance)
  → Binance processes the withdrawal from customer's account to our routing address
  → onchain-resolution (or connector callback) confirms receipt
  → transfer marked as completed
  → data-exports records the audit event
  → notifications-service fires webhook to merchant
  → ledger-service records the settlement entry
```

The `checkout-orchestrator` is a Python service that owns the session state machine. It's the stateful part of checkout. The `payments-api` is the source of truth for payment links and transfers.

---

## Exchange connector pattern

Each exchange runs as its own microservice (Go). They all implement the same HTTP interface, which maps to the `Connector` Go interface in `mixpay-connector-sdk-go`:

- `GET /health`
- `GET /balance/{asset}`
- `POST /withdraw` (initiates withdrawal)
- `GET /withdrawal/{externalRef}` (polls status)
- `GET /assets` (supported assets list)

The payments API doesn't know or care which exchange it's calling — it picks the right connector URL from configuration based on the merchant's connected integration.

This means adding a new exchange is: implement the SDK interface, deploy a new service, register it in the integration catalog. No changes to payments API.

---

## Custody vs exchange

We distinguish two types of integrations:

**Exchange connectors** (Binance, Coinbase, Kraken, etc.): the customer's funds move from their exchange account to the merchant's exchange account via a withdrawal. MixPay orchestrates this. We never custody the funds.

**Custody providers** (Fireblocks, Copper, BitGo, Anchorage): for merchants who hold their own wallets. The custody service provides signing and key management. MixPay instructs the custody provider to move funds. Higher compliance burden but larger ticket sizes.

Most SMB merchants use exchange connectors. Enterprise (Nordledger, Helix) use custody.

---

## The monolith and what replaced it

From 2021–2025, everything was a single Node.js application (`mixpay-api-legacy`). By 2023 it was 4,200 lines. No types, 12% test coverage, impossible to change without side effects.

The rewrite happened gradually (see ADR-015):
- payments-api (C#): handles merchant auth, payment links, transfers, checkout sessions, fees
- admin-api (C#): internal ops, merchant management, fee overrides
- ledger-service (C#): double-entry accounting for settlements
- data-exports (Python): audit trail, CSV exports
- notifications-service (Python): webhook delivery
- compliance-service (Python): KYB/AML case management
- pricing-service (Go): real-time rate aggregation

The monolith is gone (Nov 12, 2025). Do not reference `mixpay-api-legacy` patterns — they are obsolete.

---

## Data stores

- **Azure SQL**: all transactional data (clients, payment links, transfers, checkout sessions, tokens, fee configs)
- **Redis**: token catalog cache (10min TTL), conversion rate cache (90s TTL), checkout session state (15min TTL)
- **Azure Blob Storage**: export CSVs, audit event payloads (large)
- **Azure Service Bus**: async messaging between services (transfer.completed events, export job triggers)

There is no MongoDB instance running. There is a MongoDB connection string in some old config files. Ignore it.

---

## Auth: what applies where

- **Merchant API calls** (`/v1/*`): JWT bearer token issued by `/v1/auth/token` using merchant API key
- **Internal service-to-service calls**: `X-Service-Key` header (ADR-023). Each service has its key in Azure Key Vault.
- **Admin API**: separate JWT, VPN required
- **Old HMAC auth** (pre-2025): do not implement. Dead code is still in the repo but not registered.

---

## Where things go wrong

The most common production issues and where to look:

1. **Transfer stuck in "pending"**: connector callback not received. Check the exchange connector logs, then check if the on-chain tx was confirmed via `onchain-resolution`.
2. **Conversion quote expired**: quotes are valid for 30 seconds. If the customer is slow, they need a new quote. This is expected, not a bug.
3. **Redis connection pool exhaustion**: happens under traffic spikes. `StackExchange.Redis` config — ask Jan.
4. **Fee calculation wrong**: check `client_fee_overrides` table first. See INC-067.
