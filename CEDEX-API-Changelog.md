# CEDEX API Changelog

**Version History · Breaking Changes · Deprecations · Migration Guides**

Versioned record of all changes to the CEDEX REST API and WebSocket API. This changelog is maintained separately from the protocol Changelog (which tracks smart contract and platform-level changes). Integrators should subscribe to the CEDEX API status page (status.cedex.market) and monitor this page for upcoming changes.

---

## Table of Contents

1. Versioning Policy
2. Current Version
3. Changelog
4. Deprecation Policy
5. Migration Guides
6. Upcoming Changes
7. SDK Compatibility Matrix

---

## 1. Versioning Policy

### Semantic Versioning

The CEDEX API follows semantic versioning (`MAJOR.MINOR.PATCH`):

| Component | Incremented When | Integrator Action |
|---|---|---|
| **MAJOR** (v1 → v2) | Breaking changes that require code modifications | Must update integration before deprecation deadline |
| **MINOR** (v1.0 → v1.1) | New endpoints, new fields, new features — backward compatible | No action required — existing integrations continue working |
| **PATCH** (v1.0.0 → v1.0.1) | Bug fixes, documentation corrections, performance improvements | No action required |

### Base URLs

| Environment | Base URL | WebSocket |
|---|---|---|
| **Mainnet** | `https://api.cedex.market/v1` | `wss://api.cedex.market/ws/v1` |
| **Devnet** | `https://api.devnet.cedex.market/v1` | `wss://api.devnet.cedex.market/ws/v1` |

When a new MAJOR version is released, the old version remains available at its existing URL for the deprecation period (minimum 6 months). Both versions run simultaneously during the transition.

### Change Notification

| Channel | What | Lead Time |
|---|---|---|
| This changelog page | All changes | Published at release |
| status.cedex.market | Breaking changes, deprecations | 30 days before |
| Developer mailing list | Breaking changes | 60 days before |
| API response headers | Deprecation warnings | At release — `X-CEDEX-Deprecation` header |

---

## 2. Current Version

| Property | Value |
|---|---|
| **Current version** | v1.0.0 |
| **Release date** | Q3 2026 (mainnet launch) |
| **Status** | Active — current |
| **Base URL** | `https://api.cedex.market/v1` |
| **SDK version** | `@otcm-protocol/sdk` v1.0.x |

---

## 3. Changelog

### v1.0.0 — Initial Release (Q3 2026)

**Release type:** MAJOR — Initial public API release
**Status:** Current

The initial CEDEX API release supporting all ST22 Digital Securities trading operations, portfolio management, oracle monitoring, and WebSocket real-time data.

#### REST API — Public Endpoints (No Authentication)

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/v1/markets` | List all active ST22 trading pairs with 24h stats |
| `GET` | `/v1/markets/{mint}/orderbook` | Current order book depth for a specific ST22 token |
| `GET` | `/v1/markets/{mint}/trades` | Recent trade history (paginated, default 50, max 200) |
| `GET` | `/v1/markets/{mint}/ohlcv` | OHLCV candlestick data (1m, 5m, 15m, 1h, 4h, 1d) |
| `GET` | `/v1/oracle/{mint}/custody` | Real-time custody attestation (Common B balance, supply, ratio, Ed25519 status) |
| `GET` | `/v1/oracle/ofac/status` | OFAC SDN oracle freshness and entry count |
| `GET` | `/v1/health` | System health — oracle status, RPC latency, circuit breaker state |

#### REST API — Authenticated Endpoints (Wallet Signature)

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/v1/auth/challenge` | Request authentication challenge for wallet signature |
| `POST` | `/v1/auth/verify` | Submit signed challenge — returns bearer token (24h TTL) |
| `POST` | `/v1/orders` | Place market or limit order (requires Empire verification) |
| `DELETE` | `/v1/orders/{orderId}` | Cancel an open limit order |
| `GET` | `/v1/portfolio` | Investor portfolio — balances, holding periods, unlock dates |
| `GET` | `/v1/orders/history` | Order history with fill status, timestamps, fees |
| `POST` | `/v1/estimate` | Pre-flight swap estimate — expected output, price impact, compliance check |

#### WebSocket API

| Channel | Subscription | Description |
|---|---|---|
| `trades` | `{ action: "subscribe", channel: "trades", mint: "..." }` | Real-time trade stream for a specific ST22 token |
| `orderbook` | `{ action: "subscribe", channel: "orderbook", mint: "..." }` | Order book updates (bids/asks) |
| `custody` | `{ action: "subscribe", channel: "custody", mint: "..." }` | Real-time custody attestation updates per block |
| `ticker` | `{ action: "subscribe", channel: "ticker", mint: "..." }` | Price and volume ticker (1-second intervals) |
| `portfolio` | `{ action: "subscribe", channel: "portfolio" }` | Real-time portfolio updates (requires authentication) |

#### Authentication

| Property | Specification |
|---|---|
| Method | Wallet signature (Ed25519) |
| Flow | `POST /auth/challenge` → sign with wallet → `POST /auth/verify` → bearer token |
| Token TTL | 24 hours |
| Header | `Authorization: Bearer <token>` |
| Empire requirement | Authenticated endpoints require Empire Stock Transfer KYC/KYB verification |

#### Rate Limits

| Tier | Requests/min | Orders/min | WebSocket Connections |
|---|---|---|---|
| **Public** (unauthenticated) | 60 | N/A | 2 |
| **Standard** (authenticated, Empire verified) | 120 | 30 | 5 |
| **Verified** (Empire KYC complete) | 600 | 120 | 10 |
| **Institutional** (by arrangement) | Custom | Custom | Custom |

#### Error Response Format

```json
{
  "error": {
    "code": "WALLET_LIMIT_EXCEEDED",
    "message": "Post-transfer balance would exceed 4.99% of supply",
    "hook_error": 6020,
    "details": {
      "current_balance": 450000,
      "transfer_amount": 100000,
      "max_allowed": 499000,
      "supply": 10000000
    }
  }
}
```

#### Response Headers

| Header | Description |
|---|---|
| `X-CEDEX-Version` | API version serving the response (e.g., `1.0.0`) |
| `X-RateLimit-Remaining` | Remaining requests in current window |
| `X-RateLimit-Reset` | Unix timestamp when rate limit resets |
| `X-CEDEX-Deprecation` | Present only if endpoint is deprecated — contains sunset date |

---

### v1.1.0 — Planned (Q4 2026)

**Release type:** MINOR — Backward compatible additions
**Status:** Planned

| Change | Type | Description |
|---|---|---|
| `GET /v1/markets/{mint}/stats` | New endpoint | Extended market statistics — 7d/30d volume, unique traders, fee revenue |
| `GET /v1/governance/history` | New endpoint | On-chain governance action history (parameter changes, upgrades) |
| `GET /v1/governance/pending` | New endpoint | Currently timelocked governance proposals |
| `GET /v1/pool/stats` | New endpoint | Global Pool TVL, cumulative fees, reserve ratios |
| `GET /v1/staking/summary` | New endpoint | Staking pool stats — total staked, current APY, epoch countdown |
| `trades` channel — `fee_breakdown` field | New field | Adds per-recipient fee breakdown to trade events |
| `portfolio` channel — `holding_period_pct` field | New field | Adds percentage completion of holding period |

All v1.0.0 endpoints and fields remain unchanged. No migration required.

---

### v1.2.0 — Planned (Q1 2027)

**Release type:** MINOR — Backward compatible additions
**Status:** Planned

| Change | Type | Description |
|---|---|---|
| `GET /v1/oracle/{mint}/history` | New endpoint | Historical custody attestation records (paginated) |
| `GET /v1/oracle/aml/{wallet}` | New endpoint | AML risk tier for a wallet (Low/Medium/High — not raw score) |
| `POST /v1/orders/batch` | New endpoint | Submit up to 10 orders in a single request |
| `alerts` WebSocket channel | New channel | Subscribe to circuit breaker events, oracle staleness warnings, Control 42 freezes |
| Pagination cursor | Enhancement | All paginated endpoints support cursor-based pagination (in addition to offset) |

All v1.0.x and v1.1.x endpoints and fields remain unchanged.

---

### v2.0.0 — Future (TBD)

**Release type:** MAJOR — Breaking changes
**Status:** Not scheduled

Potential breaking changes under consideration for a future v2 release. These are NOT committed and may change based on integrator feedback.

| Potential Change | Rationale |
|---|---|
| Authentication migration from wallet signature to OAuth 2.0 + wallet | Institutional integrators prefer OAuth flows for server-to-server |
| Response envelope standardization | Wrap all responses in `{ data: ..., meta: ... }` envelope |
| Decimal representation change (string → fixed-point) | Prevent floating-point precision loss for large amounts |
| WebSocket protocol upgrade (JSON → Protobuf option) | Bandwidth reduction for high-frequency institutional feeds |

When v2.0.0 is scheduled, this section will be replaced with a concrete migration guide and a minimum 6-month deprecation timeline for v1.

---

## 4. Deprecation Policy

### Timeline

| Phase | Duration | Behavior |
|---|---|---|
| **Active** | Current version | Full support, bug fixes, new features |
| **Deprecated** | 6 months minimum | Still operational. `X-CEDEX-Deprecation` header added. No new features. Bug fixes only. |
| **Sunset** | End of deprecation period | Endpoints return `410 Gone`. Integrators must have migrated. |

### Deprecation Signals

When an endpoint or field is deprecated, three signals are emitted:

```
1. CHANGELOG: Entry added to this page with deprecation date and replacement

2. RESPONSE HEADER: Every response from the deprecated endpoint includes:
   X-CEDEX-Deprecation: sunset=2027-06-30; replacement=/v2/markets

3. STATUS PAGE: Deprecation notice posted to status.cedex.market
```

### Individual Endpoint Deprecation

Individual endpoints within a MAJOR version can be deprecated independently. For example, if `/v1/markets/{mint}/orderbook` is replaced by a more efficient endpoint, the old endpoint enters the deprecation lifecycle while the rest of v1 remains active.

### No Silent Deprecation

OTCM Protocol will never remove an endpoint, change a response format, or alter behavior without advance notice through the channels listed above. If you see `X-CEDEX-Deprecation` in any response header, check this changelog for migration instructions.

---

## 5. Migration Guides

### Migrating from Devnet to Mainnet

No code changes required — only configuration:

```typescript
// Devnet
const client = new OtcmClient({
  network: 'devnet',
  rpcEndpoint: 'https://devnet.helius-rpc.com/?api-key=YOUR_KEY',
});

// Mainnet — same SDK, different config
const client = new OtcmClient({
  network: 'mainnet-beta',
  rpcEndpoint: 'https://mainnet.helius-rpc.com/?api-key=YOUR_KEY',
});
```

API base URLs:
- Devnet: `https://api.devnet.cedex.market/v1`
- Mainnet: `https://api.cedex.market/v1`

Request and response formats are identical across environments. Devnet uses simulated oracle data and test tokens.

### Future: Migrating from v1 to v2

This section will be populated when v2 is scheduled. It will include:

- Complete mapping of v1 endpoints to v2 equivalents
- Request/response format changes with before/after examples
- Authentication migration steps
- SDK upgrade instructions
- Timeline with deprecation and sunset dates

---

## 6. Upcoming Changes

### Under Consideration (Not Committed)

These are features and changes being evaluated based on integrator feedback. Nothing in this section is guaranteed to ship.

| Feature | Status | Description |
|---|---|---|
| **GraphQL API** | Evaluating | Alternative query interface for complex portfolio and market data queries |
| **Webhook notifications** | Evaluating | Server-to-server push notifications for trade fills, holding period unlock, circuit breaker events |
| **FIX protocol gateway** | Early research | FIX 4.4 / 5.0 interface for institutional trading desks |
| **Historical data API** | Planned (v1.2) | Paginated historical trades, OHLCV, and oracle attestations |
| **Multi-mint batch operations** | Planned (v1.2) | Batch order submission and portfolio queries across multiple ST22 tokens |

### How to Request Features

Submit feature requests via developers@otcm.io or through the GitHub issue tracker. Include your use case, expected request/response format, and volume expectations.

---

## 7. SDK Compatibility Matrix

| SDK Version | API Version | Node.js | Status |
|---|---|---|---|
| `@otcm-protocol/sdk` 1.0.x | v1.0.0 | 20 LTS | Current — active support |
| `@otcm-protocol/sdk` 1.1.x | v1.0.0 + v1.1.0 | 20 LTS, 22 LTS | Planned (Q4 2026) |
| `@otcm-protocol/sdk` 1.2.x | v1.0.0 + v1.1.0 + v1.2.0 | 20 LTS, 22 LTS | Planned (Q1 2027) |
| `@otcm-protocol/sdk` 2.0.x | v2.0.0 | TBD | Future (when v2 API ships) |

### SDK Update Policy

| SDK Version Change | API Change | Action Required |
|---|---|---|
| Patch (1.0.0 → 1.0.1) | Bug fixes only | Recommended but not required |
| Minor (1.0.x → 1.1.0) | New methods added | Not required — existing code works |
| Major (1.x → 2.0) | Breaking changes | Required — update before v1 sunset |

### Checking Your SDK Version

```typescript
import { version } from '@otcm-protocol/sdk';
console.log(version); // "1.0.0"
```

### Checking the API Version at Runtime

```typescript
const response = await fetch('https://api.cedex.market/v1/health');
const apiVersion = response.headers.get('X-CEDEX-Version');
console.log(apiVersion); // "1.0.0"
```

---

## Related Documentation

- CEDEX API Reference — Complete endpoint documentation with request/response schemas and code examples
- SDK Reference — TypeScript SDK methods, error handling, WebSocket patterns
- Changelog — Protocol-level version history (smart contracts, platform changes)
- Network Configuration — RPC endpoints, program IDs, environment variables

---

*CEDEX API Changelog · V1.0.0 · Q3 2026*
*Last updated: March 2026*
