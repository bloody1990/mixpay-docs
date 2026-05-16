# Payer checkout & integration catalog

End-customers open `/checkout/{paymentLinkId}` (no merchant login).

## services

| service | role |
|---------|------|
| mixpay-integrations-catalog | Canonical list of payer integrations + auth step metadata |
| mixpay-checkout-orchestrator | Session state machine, auth simulation, confirm |
| mixpay-proxy-gateway | Rotating egress for exchange OAuth/API |
| mixpay-edge-gateway | Single public API host, routing, request context |
| mixpay-payments-api | Payment links, checkout session persistence, transfer execution |

## local URLs

| URL | service |
|-----|---------|
| http://localhost:5080 | edge-gateway (use for checkout + merchant API) |
| http://localhost:3000/checkout/{linkId} | frontend payer UI |
| http://localhost:5100 | payments-api direct |

## integration catalog (2026)

Binance, Coinbase, MetaMask, Kraken, Fireblocks, WalletConnect — extend via catalog service without redeploying frontend.

_stale note: jwt checkout links still in api-legacy readme_
