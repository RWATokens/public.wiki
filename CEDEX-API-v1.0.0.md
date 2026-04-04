# CEDEX API v1.0.0

**REST + WebSocket, public/authenticated endpoints, SDK v1.0.x**

| Field | Value |
|-------|-------|
| Issue type | Milestone |
| Phase | Genesis |
| Track | Technical |
| Urgency | Required |
| Status | Backlog |
| Layer | L5 — CEDEX, SDK/API |
| Gate | None |
| Start date | 2026-05-01 |
| End date | 2026-08-15 |

---

## Description

Off-chain API layer serving all CEDEX trading operations, portfolio management, oracle monitoring, and real-time market data. Wraps the five on-chain programs through Solana RPC calls. Base URL: `https://api.cedex.market/v1`. SDK `@otcm-protocol/sdk` v1.0.x with TypeScript types. Development starts May 1 against localnet mocks, integration testing against final bytecode post-code-freeze June 30. Must be operational before G4 public testnet (August 23).

---

## Labels

| Label | Hex | Category |
|-------|-----|----------|
| `phase:genesis` | `#0E1829` | Phase |
| `track:technical` | `#0C447C` | Track |
| `urgency:required` | `#BA7517` | Urgency |
| `layer:L5` | `#185FA5` | Layer |
| `layer:sdk-api` | `#185FA5` | Layer |

---

## REST API — public endpoints (no authentication)

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/v1/markets` | All active ST22 trading pairs with 24h stats |
| `GET` | `/v1/markets/{mint}/orderbook` | Current order book depth |
| `GET` | `/v1/markets/{mint}/trades` | Recent trade history (paginated, default 50, max 200) |
| `GET` | `/v1/markets/{mint}/ohlcv` | Candlestick data (1m, 5m, 15m, 1h, 4h, 1d) |
| `GET` | `/v1/oracle/{mint}/custody` | Real-time custody attestation (Common B balance, supply, ratio) |
| `GET` | `/v1/oracle/ofac/status` | OFAC SDN oracle freshness and entry count |
| `GET` | `/v1/health` | System health — oracle status, RPC latency, circuit breaker state |

## REST API — authenticated endpoints (wallet signature)

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/v1/auth/challenge` | Request authentication challenge |
| `POST` | `/v1/auth/verify` | Submit signed challenge — returns bearer token (24h TTL) |
| `POST` | `/v1/orders` | Place market or limit order (requires Empire verification) |
| `DELETE` | `/v1/orders/{orderId}` | Cancel open limit order |
| `GET` | `/v1/portfolio` | Investor portfolio — balances, holding periods, unlock dates |
| `GET` | `/v1/orders/history` | Order history with fill status, timestamps, fees |
| `POST` | `/v1/estimate` | Pre-flight swap estimate — output, price impact, compliance check |

## WebSocket API

| Channel | Auth | Description |
|---------|------|-------------|
| `orderbook:{mint}` | No | Real-time order book updates |
| `trades:{mint}` | No | Trade execution feed |
| `custody:{mint}` | No | Custody attestation updates (~400ms) |
| `circuit_breaker` | No | Circuit breaker state changes |
| `orders` | Yes | Private order fills and status changes |
| `portfolio` | Yes | Private balance and holding period updates |

---

## Infrastructure requirements

| Component | Specification |
|-----------|---------------|
| Base URL | `https://api.cedex.market/v1` |
| WebSocket | `wss://api.cedex.market/ws/v1` |
| Authentication | Wallet signature (Ed25519) + Empire verification gate |
| Rate limits | Standard (60/min), Verified (300/min), Institutional (1,200/min) |
| TLS | 1.3 minimum |
| Response format | JSON, gzip compression |
| Idempotency | Required for `POST /v1/orders` via `X-Idempotency-Key` header |
| Error format | Structured JSON with `error_code`, `hook_error` (if Transfer Hook), `details` object |

### Response headers

| Header | Description |
|--------|-------------|
| `X-CEDEX-Version` | API version (e.g. `1.0.0`) |
| `X-RateLimit-Remaining` | Requests remaining in current window |
| `X-RateLimit-Reset` | Unix timestamp when rate limit resets |

---

## Acceptance criteria

- [ ] All 7 public endpoints returning correct data from on-chain state
- [ ] All 7 authenticated endpoints functional with wallet signature auth
- [ ] Empire verification gate enforced — unverified wallets rejected with `EMPIRE_VERIFICATION_REQUIRED`
- [ ] Pre-flight compliance check (`POST /v1/estimate`) runs all 42 controls before on-chain submission
- [ ] WebSocket channels streaming <100ms latency from on-chain events
- [ ] Ping/pong every 30 seconds, connection terminated if no pong within 10 seconds
- [ ] Rate limiting operational across all three tiers
- [ ] Idempotency keys preventing duplicate order submission
- [ ] Error responses include Transfer Hook error codes (6001–6042) when applicable
- [ ] DDoS protection active, TLS 1.3 enforced
- [ ] Load tested at 500 req/sec sustained (matching Helius RPC capacity)
- [ ] OpenAPI spec and Postman collection published
- [ ] `@otcm-protocol/sdk` v1.0.x wrapping all endpoints, published to npm

---

## Dependencies

| Relationship | Item | Why |
|-------------|------|-----|
| Blocked by | #4 CEDEX Core v1.0 | API wraps on-chain programs — needs stable instruction interfaces |
| Blocked by | #25 Infrastructure deployment | API gateway, load balancer, monitoring must be operational |
| Parallel with | #9 SDK v1.0.x release | SDK wraps this API — developed in tandem |
| Feeds into | #7 Public testnet (G4) | 500–1,000 testers need functional API |
| Feeds into | #8 Public mainnet (G6) | Investors trade through this API |

---

## Timeline

```
May 1            ← Development starts (against localnet mocks)
June 30          ← Core code freeze — switch to integration testing against final bytecode
August 15        ← API v1.0.0 complete — tested against audited programs on devnet
August 30        ← Day 1: G2 Protocol initialize — API must be operational
August 30        ← Day 1: G4 Public testnet — 500–1,000 testers hitting the API
September 1      ← Day 3: G6 Mainnet — API serving production traffic
```

---

## Comment

> **@frankyglesias** — April 4, 2026
>
> Not yet started. All 14 endpoints and 6 WebSocket channels fully specified in the [CEDEX API Reference](CEDEX-API-Reference) wiki page. Development can begin May 1 against localnet mocks — doesn't need to wait for Core code freeze (June 30) to start, but does need it to finish integration testing.
>
> End date August 15 gives 15 days of buffer before G4 public testnet on August 30 when real users hit this API for the first time. No gate dependency — this is Required, not a gate item — but nothing works without it on September 1.

---

*OTCM Protocol — Platform Roadmap — Genesis Phase — Item Card*
