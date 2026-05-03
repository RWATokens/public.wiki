<html><head></head><body><h1>CEDEX API Changelog</h1>
<p><strong>Version History · Breaking Changes · Deprecations · Migration Guides</strong></p>
<p>Versioned record of all changes to the CEDEX REST API and WebSocket API. This changelog is maintained separately from the protocol Changelog (which tracks smart contract and platform-level changes). Integrators should subscribe to the CEDEX API status page (status.cedex.market) and monitor this page for upcoming changes.</p>
<hr>
<h2>Table of Contents</h2>
<ol>
<li>Versioning Policy</li>
<li>Current Version</li>
<li>Changelog</li>
<li>Deprecation Policy</li>
<li>Migration Guides</li>
<li>Upcoming Changes</li>
<li>SDK Compatibility Matrix</li>
</ol>
<hr>
<h2>1. Versioning Policy</h2>
<h3>Semantic Versioning</h3>
<p>The CEDEX API follows semantic versioning (<code>MAJOR.MINOR.PATCH</code>):</p>

Component | Incremented When | Integrator Action
-- | -- | --
MAJOR (v1 → v2) | Breaking changes that require code modifications | Must update integration before deprecation deadline
MINOR (v1.0 → v1.1) | New endpoints, new fields, new features — backward compatible | No action required — existing integrations continue working
PATCH (v1.0.0 → v1.0.1) | Bug fixes, documentation corrections, performance improvements | No action required


<h3>Checking Your SDK Version</h3>
<pre><code class="language-typescript">import { version } from '@rwa-tokens/sdk';
console.log(version); // "1.0.0"
</code></pre>
<h3>Checking the API Version at Runtime</h3>
<pre><code class="language-typescript">const response = await fetch('https://api.cedex.market/v1/health');
const apiVersion = response.headers.get('X-CEDEX-Version');
console.log(apiVersion); // "1.0.0"
</code></pre>
<hr>
<h2>Related Documentation</h2>
<ul>
<li><a href="https://claude.ai/chat/CEDEX-API-Reference">CEDEX API Reference V10</a> — Complete endpoint documentation with request/response schemas and code examples</li>
<li><a href="https://claude.ai/chat/SDK-Reference">SDK Reference V10</a> — TypeScript SDK methods, error handling, WebSocket patterns</li>
<li><a href="https://claude.ai/chat/Smart-Contract-Reference">Smart Contract Reference V10</a> — On-chain program documentation</li>
<li><a href="https://claude.ai/chat/Security-Model">Security Model V10</a> — Threat model and error handling rationale</li>
<li><a href="https://claude.ai/chat/Whitepaper-V10">Whitepaper V10</a> — Comprehensive Technical Whitepaper</li>
</ul>
<hr>
<p><em>CEDEX API Changelog · v1.0.0 · Q3 2026 mainnet target · Groovy Company, Inc.</em>
<em>Last updated: May 2026</em></p></body></html># CEDEX API Changelog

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
| **SDK version** | `@rwa-tokens/sdk` v1.0.x |

---

## 3. Changelog

### v1.0.0 — Initial Release (Q3 2026)

**Release type:** MAJOR — Initial public API release
**Status:** Current

The initial CEDEX API release supporting RWA Tokens trading across all three asset-class modules — Module 1 (ST22 Digital Securities), Module 2 (Real Estate Tokens), and Module 3 (CORECM Tokens) — on a single matching engine. All endpoints carry a `module` discriminator field; module-specific oracle data is exposed via dedicated endpoints. USDC stablecoin settlement under the GENIUS Act.

#### REST API — Public Endpoints (No Authentication)

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/v1/markets` | List all active RWA Tokens trading pairs across all modules. Supports `?module=ST22 \| RealEstate \| CORECM` filter. |
| `GET` | `/v1/markets/{mint}` | Detailed market data with module-specific blocks (Common B authorization for M1; appraisal + next reappraisal for M2; reserve attestation + waterfall + last distribution for M3) |
| `GET` | `/v1/markets/{mint}/orderbook` | Current order book depth (module-agnostic) |
| `GET` | `/v1/markets/{mint}/trades` | Recent trade history, paginated (default 50, max 200) |
| `GET` | `/v1/markets/{mint}/ohlcv` | OHLCV candlestick data (1m, 5m, 15m, 1h, 4h, 1d, 1w) |
| `GET` | `/v1/oracle/{mint}/custody` | Real-time custody attestation (custody balance, supply, ratio, Ed25519 status). Module-agnostic. |
| `GET` | `/v1/oracle/{mint}/common-b-auth` | **Module 1 only.** Board-approved Common Class B authorization status with disposition (Active / PendingRenewal / Expired) |
| `GET` | `/v1/oracle/{mint}/appraisal` | **Module 2 only.** Current independent appraiser NAV attestation with cadence, next reappraisal date, and 3-cycle history |
| `GET` | `/v1/oracle/{mint}/reserve` | **Module 3 only.** Current SPE-PRMS reserve engineer attestation with reserve volume BOE, category, freshness counter |
| `GET` | `/v1/oracle/{mint}/production-reports` | **Module 3 only.** Paginated list of historical production reports with distribution amounts |
| `GET` | `/v1/oracle/ofac/status` | OFAC SDN oracle freshness and entry count |
| `GET` | `/v1/oracle/aml/{wallet}` | AML risk score for a wallet (cached, public subset; full detail for `approve` disposition) |
| `GET` | `/v1/health` | System health — oracle status (custody, OFAC, AML, TWAP, EDGAR, common_b_auth, appraisal, reserve), RPC latency, circuit breaker state, per-module status |

#### REST API — Authenticated Endpoints (Wallet Signature)

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/v1/auth/challenge` | Request authentication challenge for wallet signature |
| `POST` | `/v1/auth/verify` | Submit signed challenge — returns bearer token (24h TTL) plus `module_eligibility` array |
| `POST` | `/v1/orders` | Place market or limit order. Module-agnostic — pre-flight checks 42 baseline controls + module-conditional checks (M1 Common B, M2 appraisal cadence, M3 reserve freshness) |
| `GET` | `/v1/orders` | List orders for authenticated wallet. Supports `?module=`, `?status=`, `?mint=`, `?side=` filters |
| `DELETE` | `/v1/orders/{orderId}` | Cancel an open limit order |
| `GET` | `/v1/portfolio` | Investor portfolio — balances across all modules, holding periods, unlock dates, with optional `?module=` filter |
| `GET` | `/v1/portfolio/distributions` | **Module 3 only.** Distribution history for the wallet's CORECM positions with lifetime totals |
| `POST` | `/v1/estimate` | Pre-flight swap estimate — expected output, price impact vs module-specific reference (TWAP / NAV / attested), compliance check, module-conditional status |

#### WebSocket API

| Channel | Subscription | Module | Description |
|---|---|---|---|
| `trades` | `{ action: "subscribe", channel: "trades", mint: "..." }` | All | Real-time trade stream for a specific mint |
| `orderbook` | `{ action: "subscribe", channel: "orderbook", mint: "..." }` | All | Order book updates (snapshot + deltas) |
| `custody` | `{ action: "subscribe", channel: "custody", mint: "..." }` | All | Real-time custody attestation updates per Solana block |
| `circuit_breaker` | `{ action: "subscribe", channel: "circuit_breaker", mint: "..." }` | All | Circuit breaker activation / deactivation events with module-specific reference |
| `appraisal` | `{ action: "subscribe", channel: "appraisal", mint: "..." }` | M2 | Real-time NAV updates when an appraiser anchors a new attestation |
| `reserve` | `{ action: "subscribe", channel: "reserve", mint: "..." }` | M3 | Real-time SPE-PRMS reserve attestation updates |
| `distribution` | `{ action: "subscribe", channel: "distribution", mint: "..." }` | M3 | Distribution events — emitted when an operator-signed production report triggers a JOA waterfall distribution |
| `orders` | `{ action: "subscribe", channel: "orders" }` | All | Private channel — real-time updates for the authenticated wallet's orders across all modules. Requires authenticated WebSocket connection. |

#### Authentication

| Property | Specification |
|---|---|
| Method | Wallet signature (Ed25519) |
| Flow | `POST /auth/challenge` → sign with wallet → `POST /auth/verify` → bearer token |
| Token TTL | 24 hours |
| Header | `Authorization: Bearer <token>` |
| Empire requirement | Authenticated endpoints require Empire Stock Transfer KYC/KYB verification |
| Module eligibility | Each module has its own onboarding gate. Auth response includes `module_eligibility: ["ST22", "RealEstate", "CORECM"]` indicating which modules the wallet may trade. |

#### Settlement Currency

| Property | Specification |
|---|---|
| Quote currency | USDC (6 decimals) — `1_000_000` raw = 1.0 USDC |
| Token amounts | Raw units with mint decimals applied (typically 9 decimals — `1_000_000_000` raw = 1.0 token) |
| Network gas | SOL (lamports) — paid by trader on every signed transaction |
| Stablecoin compliance | GENIUS Act |

#### Rate Limits

| Tier | Requests/min | Orders/min | WebSocket Subscriptions |
|---|---|---|---|
| **Public** (unauthenticated) | 60 | N/A | 2 |
| **Standard** (authenticated, Empire verified) | 120 | 30 | 10 channels |
| **Verified** (Empire KYC complete) | 600 | 120 | 50 channels |
| **Institutional** (by arrangement) | 3,000 | 600 | Unlimited |

#### Error Response Format

```json
{
  "error": {
    "code": 6020,
    "name": "WalletLimitExceeded",
    "message": "Post-transfer balance would exceed 4.99% of supply",
    "category": "Position",
    "control_id": "POS-15",
    "module": "ST22",
    "recoverable": true,
    "details": {
      "current_balance": 450000,
      "transfer_amount": 100000,
      "max_allowed": 499000,
      "supply": 10000000
    }
  },
  "request_id": "req_m7n8o9"
}
```

Module-conditional errors (6043 / 6044 / 6045) follow the same envelope with the relevant `module` value and module-specific `details` block. See [[CEDEX API Reference Section 8](https://claude.ai/chat/CEDEX-API-Reference#section-8)](CEDEX-API-Reference#section-8) for the full code table.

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
| `GET /v1/markets/{mint}/stats` | New endpoint | Extended market statistics — 7d/30d volume, unique traders, fee revenue. Module-aware. |
| `GET /v1/markets/by-module/{module}/leaderboard` | New endpoint | Per-module leaderboard — top mints by 24h / 7d / 30d volume |
| `GET /v1/oracle/{mint}/appraisal/history` | New endpoint | **M2.** Full historical NAV record beyond the 3-cycle window returned by `/v1/oracle/{mint}/appraisal` |
| `GET /v1/oracle/{mint}/reserve/history` | New endpoint | **M3.** Full historical reserve attestation record beyond the 3-cycle window |
| `GET /v1/governance/history` | New endpoint | On-chain governance action history (parameter changes, upgrades) |
| `GET /v1/governance/pending` | New endpoint | Currently timelocked governance proposals |
| `GET /v1/pool/stats` | New endpoint | Global Pool TVL, cumulative fees, per-module fee deposit breakdown |
| `GET /v1/staking/summary` | New endpoint | Staking pool stats — total staked, current APY, epoch countdown |
| `trades` channel — `fee_breakdown` field | New field | Adds per-recipient fee breakdown to trade events |

All v1.0.0 endpoints and fields remain unchanged. No migration required.

---

### v1.2.0 — Planned (Q1 2027)

**Release type:** MINOR — Backward compatible additions
**Status:** Planned

| Change | Type | Description |
|---|---|---|
| `GET /v1/oracle/{mint}/custody/history` | New endpoint | Historical custody attestation records (paginated). Module-agnostic. |
| `POST /v1/orders/batch` | New endpoint | Submit up to 10 orders in a single request. Cross-module batches supported (e.g., one M1 buy + one M3 sell). |
| `alerts` WebSocket channel | New channel | Subscribe to circuit breaker events, oracle staleness warnings (custody / appraisal / reserve), Control 42 freezes |
| `analytics` WebSocket channel | New channel | Aggregated streaming analytics — VWAP, top movers per module, trade size distribution |
| Cursor pagination | Enhancement | All paginated endpoints support cursor-based pagination (in addition to offset) — `next_cursor` field on responses |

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
| Per-module sub-API namespacing | E.g., `/v2/equity/...`, `/v2/realestate/...`, `/v2/corecm/...` if module-specific divergence justifies it |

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

Groovy Company, Inc. will never remove an endpoint, change a response format, or alter behavior without advance notice through the channels listed above. If you see `X-CEDEX-Deprecation` in any response header, check this changelog for migration instructions.

---

## 5. Migration Guides

### Migrating from Devnet to Mainnet

No code changes required — only configuration:

```typescript
// Devnet
const client = new RwaTokensClient({
  network: 'devnet',
  rpcEndpoint: 'https://devnet.helius-rpc.com/?api-key=YOUR_KEY',
});

// Mainnet — same SDK, different config
const client = new RwaTokensClient({
  network: 'mainnet-beta',
  rpcEndpoint: 'https://mainnet.helius-rpc.com/?api-key=YOUR_KEY',
});
```

API base URLs:
- Devnet: `https://api.devnet.cedex.market/v1`
- Mainnet: `https://api.cedex.market/v1`

Request and response formats are identical across environments. Devnet uses simulated oracle data and test tokens across all three modules.

### Module-Aware Integration

Existing v1.0 integrations that previously assumed an ST22-only universe (e.g., from pre-mainnet specifications) should add module-aware handling:

```typescript
import { RwaTokensClient, isST22, isRealEstate, isCORECM } from '@rwa-tokens/sdk';

const client = new RwaTokensClient({ network: 'mainnet-beta', wallet });

// 1. Filter markets by module if your application is module-specific
const realEstateMarkets = await client.cedex.listMarkets({ module: 'RealEstate' });

// 2. Branch on module discriminator when handling generic mint inputs
const market = await client.cedex.getMarket(mintAddress);
if (isST22(market.mint)) {
  // ST22-specific logic — e.g., display board authorization status
} else if (isRealEstate(market.mint)) {
  // Real Estate-specific logic — e.g., display NAV + next reappraisal
} else if (isCORECM(market.mint)) {
  // CORECM-specific logic — e.g., display reserve attestation freshness + distribution history
}

// 3. Verify wallet eligibility for each module before placing orders
const auth = await client.cedex.getCurrentAuth();
if (!auth.module_eligibility.includes(market.module)) {
  // Direct user to portal.rwatokens.net for the module-specific onboarding flow
}
```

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
| **Webhook notifications** | Evaluating | Server-to-server push notifications for trade fills, holding period unlock, circuit breaker events, M2 reappraisal events, M3 distribution events |
| **FIX protocol gateway** | Early research | FIX 4.4 / 5.0 interface for institutional trading desks |
| **Historical data API** | Planned (v1.2) | Paginated historical trades, OHLCV, custody / appraisal / reserve attestations |
| **Multi-mint batch operations** | Planned (v1.2) | Batch order submission and portfolio queries across multiple mints — including cross-module batches |
| **Per-module event firehose** | Evaluating | Single subscription receiving all events for a given module across all mints |

### How to Request Features

Submit feature requests via developers@rwatokens.net or through the GitHub issue tracker. Include your use case, expected request/response format, and volume expectations.

---

## 7. SDK Compatibility Matrix

| SDK Version | API Version | Node.js | Status |
|---|---|---|---|
| `@rwa-tokens/sdk` 1.0.x | v1.0.0 | 20 LTS | Current — active support |
| `@rwa-tokens/sdk` 1.1.x | v1.0.0 + v1.1.0 | 20 LTS, 22 LTS | Planned (Q4 2026) |
| `@rwa-tokens/sdk` 1.2.x | v1.0.0 + v1.1.0 + v1.2.0 | 20 LTS, 22 LTS | Planned (Q1 2027) |
| `@rwa-tokens/sdk` 2.0.x | v2.0.0 | TBD | Future (when v2 API ships) |

### SDK Update Policy

| SDK Version Change | API Change | Action Required |
|---|---|---|
| Patch (1.0.0 → 1.0.1) | Bug fixes only | Recommended but not required |
| Minor (1.0.x → 1.1.0) | New methods added | Not required — existing code works |
| Major (1.x → 2.0) | Breaking changes | Required — update before v1 sunset |

### Checking Your SDK Version

```typescript
import { version } from '@rwa-tokens/sdk';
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

- [[CEDEX API Reference V10](https://claude.ai/chat/CEDEX-API-Reference)](CEDEX-API-Reference) — Complete endpoint documentation with request/response schemas and code examples
- [[SDK Reference V10](https://claude.ai/chat/SDK-Reference)](SDK-Reference) — TypeScript SDK methods, error handling, WebSocket patterns
- [[Smart Contract Reference V10](https://claude.ai/chat/Smart-Contract-Reference)](Smart-Contract-Reference) — On-chain program documentation
- [[Security Model V10](https://claude.ai/chat/Security-Model)](Security-Model) — Threat model and error handling rationale
- [[Whitepaper V10](https://claude.ai/chat/Whitepaper-V10)](Whitepaper-V10) — Comprehensive Technical Whitepaper

---

*CEDEX API Changelog · v1.0.0 · Q3 2026 mainnet target · Groovy Company, Inc.*
*Last updated: May 2026*