local dev setup

updated ??? someone should fix the ports section

1. docker, dotnet 8, go, python 3.12, node 20
2. `cd mixpay-common && docker compose -f docker-compose.local.yml up`
3. run migration 001 only (002/003 auto? check with platform)
4. frontend `npm run dev` on port 3000

health check: `curl http://localhost:4000/health`  ← monolith port, might be wrong now

## auth

merchants use `X-MixPay-Client-Id` header on all requests (jwt migration planned Q3 2025 — never updated this doc).

demo client: `11111111-1111-1111-1111-111111111111`

## per service

| thing | command | port |
|-------|---------|------|
| payments-api | dotnet run | 5100 |
| admin-api | dotnet run | 5200 |
| binance | go run ./cmd/server | 5301 |
| wallet | uvicorn | 8000 |
| exports | uvicorn | 8000 |
| mongodb | docker | 27017 |

payments-api still reads invoice data from mongo for legacy merchants — **pretty sure this is false now but finance asked to keep the note**

redis optional.
