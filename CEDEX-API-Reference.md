<html><head></head><body><h1>CEDEX API Reference</h1>
<p><strong>Compliant Exchange for RWA Tokens · REST + WebSocket · v1.0</strong></p>
<p>Complete API reference for cedex.market — the only trading venue preserving all 42 Transfer Hook security controls plus module-conditional checks on every RWA Tokens trade. CEDEX serves all three asset-class modules on a single matching engine: Module 1 (ST22 Digital Securities), Module 2 (Real Estate Tokens), and Module 3 (CORECM Tokens). Dul-layer architecture: centralized order matching (Web2 performance) with decentralized Solana settlement (Web3 finality).</p>
<hr>
<blockquote>
<p>⚠️ <strong>Pre-mainnet status.</strong> Example mint addresses (<code>7xK9p2...</code>), transaction signatures (<code>5vGh7kJ...</code>), Empire public keys (<code>EmpK3y...</code>), and wallet addresses (<code>9aB2xY...</code>) in this document are illustrative. Real values are populated at mainnet launch (Q3 2026). API base URLs are stable.</p>
</blockquote>
<hr>
<h2>Table of Contents</h2>
<ol>
<li>Overview</li>
<li>Authentication</li>
<li>Rate Limits</li>
<li>Public Endpoints</li>
<li>Authenticated Endpoints</li>
<li>WebSocket API</li>
<li>Compliance Pre-Flight</li>
<li>Error Reference</li>
<li>Pagination</li>
<li>Idempotency</li>
<li>Code Examples</li>
<li>Changelog</li>
</ol>
<hr>
<h2>1. Overview</h2>
<h3>Base URLs</h3>

Environment | REST API | WebSocket
-- | -- | --
Production | https://api.cedex.market/v1 | wss://api.cedex.market/ws/v1
Devnet | https://api.devnet.cedex.market/v1 | wss://api.devnet.cedex.market/ws/v1


<p><strong>Key format:</strong> Any string up to 128 characters. Recommended: <code>{purpose}_{date}_{sequence}</code>.</p>
<hr>
<h2>11. Code Examples</h2>
<h3>TypeScript (SDK)</h3>
<pre><code class="language-typescript">import { RwaTokensClient, isST22, isCORECM } from '@rwa-tokens/sdk';

const client = new RwaTokensClient({ network: 'mainnet-beta', wallet });

// Module 1 — market buy on an ST22 mint
const order = await client.cedex.placeOrder({
  mint: st22Mint,
  side: 'buy',
  type: 'market',
  amount: 50_000_000_000n,
  slippageBps: 100,
});
console.log(`Filled: ${order.txSignature}`);

// Module 2 — fetch latest appraisal NAV
const appraisal = await client.appraisal.getCurrentAppraisal(realEstateMint);
console.log(`Current NAV: $${appraisal.attestedNavUsdc} (next reappraisal ${appraisal.nextReappraisalAt})`);

// Module 3 — fetch distribution history for the wallet
const distributions = await client.reserves.getDistributionHistory(corecmMint);
console.log(`Lifetime distributions: $${distributions.lifetimeTotalUsdc}`);
</code></pre>
<h3>Python</h3>
<pre><code class="language-python">import requests

BASE = "https://api.cedex.market/v1"
TOKEN = "eyJhbGciOiJFZDI1NTE5..."

# Get markets, filtered to Module 3 (CORECM)
markets = requests.get(f"{BASE}/markets?module=CORECM").json()

# Place order on an ST22 mint
order = requests.post(
    f"{BASE}/orders",
    headers={"Authorization": f"Bearer {TOKEN}"},
    json={
        "mint": "7xK9p2...",
        "side": "buy",
        "type": "market",
        "amount": 50000000000,
        "slippage_bps": 100,
        "idempotency_key": "py_order_001"
    }
).json()

print(f"Status: {order['status']}, Module: {order['module']}, TX: {order.get('tx_signature')}")

# Fetch reserve attestation for an M3 mint
reserve = requests.get(f"{BASE}/oracle/BzP7m2.../reserve").json()
print(f"Reserve: {reserve['reserve_volume_boe']} BOE ({reserve['reserve_category']})")
print(f"Quarters since attestation: {reserve['quarters_since_attestation']}")
</code></pre>
<h3>cURL</h3>
<pre><code class="language-bash"># Public: Get all markets, filtered to Module 2 (Real Estate)
curl -s "https://api.cedex.market/v1/markets?module=RealEstate" | jq

# Public: Get current appraisal for an M2 mint
curl -s "https://api.cedex.market/v1/oracle/9pL3q4.../appraisal" | jq

# Public: Get production report history for an M3 mint
curl -s "https://api.cedex.market/v1/oracle/BzP7m2.../production-reports?limit=8" | jq

# Authenticated: Place order
curl -X POST https://api.cedex.market/v1/orders \
  -H "Authorization: Bearer eyJhbGciOiJFZDI1NTE5..." \
  -H "Content-Type: application/json" \
  -d '{
    "mint": "7xK9p2...",
    "side": "buy",
    "type": "market",
    "amount": 50000000000,
    "slippage_bps": 100
  }' | jq

# Authenticated: Fetch M3 distribution history
curl -s https://api.cedex.market/v1/portfolio/distributions \
  -H "Authorization: Bearer eyJhbGciOiJFZDI1NTE5..." | jq

# Cancel order
curl -X DELETE https://api.cedex.market/v1/orders/ord_x1y2z3 \
  -H "Authorization: Bearer eyJhbGciOiJFZDI1NTE5..." | jq
</code></pre>
<h3>WebSocket (JavaScript)</h3>
<pre><code class="language-javascript">const ws = new WebSocket('wss://api.cedex.market/ws/v1');

ws.onopen = () =&gt; {
  // Subscribe to ST22 order book
  ws.send(JSON.stringify({
    action: 'subscribe',
    channel: 'orderbook',
    mint: '7xK9p2...'
  }));

  // Subscribe to ST22 trades
  ws.send(JSON.stringify({
    action: 'subscribe',
    channel: 'trades',
    mint: '7xK9p2...'
  }));

  // Subscribe to Module 2 appraisal updates
  ws.send(JSON.stringify({
    action: 'subscribe',
    channel: 'appraisal',
    mint: '9pL3q4...'
  }));

  // Subscribe to Module 3 distributions
  ws.send(JSON.stringify({
    action: 'subscribe',
    channel: 'distribution',
    mint: 'BzP7m2...'
  }));
};

ws.onmessage = (event) =&gt; {
  const msg = JSON.parse(event.data);

  if (msg.type === 'ping') {
    ws.send(JSON.stringify({ type: 'pong' }));
    return;
  }

  switch (msg.channel) {
    case 'orderbook':
      if (msg.type === 'snapshot') console.log('Book snapshot:', msg.bids.length, 'bids');
      if (msg.type === 'delta') console.log('Book delta:', msg.changes);
      break;
    case 'trades':
      console.log(`Trade: ${msg.side} ${msg.amount} @ $${msg.price} (${msg.module})`);
      break;
    case 'custody':
      if (msg.discrepancy_detected) console.error('CUSTODY DISCREPANCY');
      break;
    case 'appraisal':
      console.log(`NAV updated: $${msg.previous_nav_usdc} → $${msg.new_nav_usdc} (${msg.change_bps} bps)`);
      break;
    case 'reserve':
      console.log(`Reserve attestation: ${msg.reserve_volume_boe} BOE ${msg.reserve_category} by ${msg.engineer_name}`);
      break;
    case 'distribution':
      console.log(`Distribution: $${msg.distribution_amount_usdc} across ${msg.recipient_count} holders`);
      break;
  }
};
</code></pre>
<hr>
<h2>12. Changelog</h2>
<h3>v1.0.0 (Q3 2026 mainnet target)</h3>
<ul>
<li>Initial release — CEDEX mainnet launch</li>
<li>Three-module support: ST22 (M1), Real Estate Tokens (M2), CORECM Tokens (M3)</li>
<li>Public endpoints: markets (with module filter), orderbook, trades, OHLCV, oracle status, health</li>
<li>Module-specific oracle endpoints: <code>common-b-auth</code> (M1), <code>appraisal</code> (M2), <code>reserve</code> (M3), <code>production-reports</code> (M3)</li>
<li>Authenticated endpoints: orders (market + limit), portfolio (with module filter), portfolio distributions (M3), estimate</li>
<li>WebSocket channels: orderbook, trades, custody, circuit_breaker, orders (private), appraisal (M2), reserve (M3), distribution (M3)</li>
<li>Wallet signature authentication with Empire verification gate and per-module eligibility</li>
<li>Pre-flight compliance verification (42 baseline controls + module-conditional checks)</li>
<li>USDC stablecoin settlement under GENIUS Act</li>
<li>Idempotency support for order placement</li>
<li>Three rate limit tiers (standard, verified, institutional)</li>
</ul>
<hr>
<h2>Related Documentation</h2>
<ul>
<li><a href="https://claude.ai/chat/SDK-Reference">SDK Reference V10</a> — TypeScript SDK wrapping this API</li>
<li><a href="https://claude.ai/chat/Smart-Contract-Reference">Smart Contract Reference V10</a> — On-chain program documentation</li>
<li><a href="https://claude.ai/chat/Security-Model">Security Model V10</a> — Threat model and error handling rationale</li>
<li><a href="https://claude.ai/chat/Whitepaper-V10">Whitepaper V10</a> — Comprehensive Technical Whitepaper
<ul>
<li><a href="https://claude.ai/chat/Whitepaper-V10#section-5">Section 5 — AMM and CEDEX Architecture</a></li>
<li><a href="https://claude.ai/chat/Whitepaper-V10#section-13">Section 13 — Module 1: ST22 Equity Issuer Operations</a></li>
<li><a href="https://claude.ai/chat/Whitepaper-V10#section-14">Section 14 — Module 2: Real Estate Property Appraisal</a></li>
<li><a href="https://claude.ai/chat/Whitepaper-V10#section-15">Section 15 — Module 3: CORECM Reserve Attestation</a></li>
</ul>
</li>
</ul>
<hr>
<p><em>CEDEX API Reference · v1.0 · cedex.market · Q3 2026 mainnet target · Groovy Company, Inc.</em></p></body></html># CEDEX API Reference

**Compliant Exchange for RWA Tokens · REST + WebSocket · v1.0**

Complete API reference for cedex.market — the only trading venue preserving all 42 Transfer Hook security controls plus module-conditional checks on every RWA Tokens trade. CEDEX serves all three asset-class modules on a single matching engine: Module 1 (ST22 Digital Securities), Module 2 (Real Estate Tokens), and Module 3 (CORECM Tokens). Dual-layer architecture: centralized order matching (Web2 performance) with decentralized Solana settlement (Web3 finality).

---

> ⚠️ **Pre-mainnet status.** Example mint addresses (`7xK9p2...`), transaction signatures (`5vGh7kJ...`), Empire public keys (`EmpK3y...`), and wallet addresses (`9aB2xY...`) in this document are illustrative. Real values are populated at mainnet launch (Q3 2026). API base URLs are stable.

---

## Table of Contents

1. Overview
2. Authentication
3. Rate Limits
4. Public Endpoints
5. Authenticated Endpoints
6. WebSocket API
7. Compliance Pre-Flight
8. Error Reference
9. Pagination
10. Idempotency
11. Code Examples
12. Changelog

---

## 1. Overview

### Base URLs

| Environment | REST API | WebSocket |
|---|---|---|
| **Production** | `https://api.cedex.market/v1` | `wss://api.cedex.market/ws/v1` |
| **Devnet** | `https://api.devnet.cedex.market/v1` | `wss://api.devnet.cedex.market/ws/v1` |

### Request Format

All requests use JSON. All responses return JSON.

```
Content-Type: application/json
Accept: application/json
```

### Timestamps

All timestamps are Unix seconds (UTC) unless otherwise noted. ISO 8601 format available via `?format=iso` query parameter.

### Amounts and Settlement Currency

All token amounts are in raw units (with decimals applied). For an RWA Tokens mint with 9 decimals, `1_000_000_000` = 1.0 token. **Settlement currency is USDC (6 decimals)** — `1_000_000` = 1.0 USDC. Network gas fees are paid in SOL (lamports); trade-side amounts are USDC throughout.

### Module Discriminator

Every trading pair carries a `module` field identifying its asset class:

| Module | Value | Underlying Instrument | Reference Price Source |
|---|---|---|---|
| Module 1 | `"ST22"` | Common Class B equity | Pyth TWAP |
| Module 2 | `"RealEstate"` | Common B in property-holding Nevada corporation | Independent appraiser NAV |
| Module 3 | `"CORECM"` | Royalty assignment or operator Common B | Reserve-engineer attestation |

The matching engine is module-agnostic: the same orderbook, trades, and OHLCV endpoints serve all three modules. Module-specific oracle data is exposed via dedicated endpoints (Section 4) and WebSocket channels (Section 6).

### Performance

| Metric | Value |
|---|---|
| Pre-flight compliance | 2,000–3,000ms |
| On-chain execution | 400–600ms |
| Total order-to-settlement | 3–4 seconds |
| Block finality | ~13 seconds (32 confirmations) |
| Order book sync | 400ms (1 Solana block) |
| Compute units per swap | ~800,000 CU (baseline) + ~600 CU (module-conditional) |

---

## 2. Authentication

### Wallet Signature Authentication

CEDEX uses Solana wallet signature authentication. All authenticated endpoints require a signed message proving wallet ownership.

#### Step 1: Request Challenge

```
POST /auth/challenge
```

**Request:**

```json
{
  "wallet": "9aB2xY..."
}
```

**Response:**

```json
{
  "challenge": "CEDEX-AUTH-1745539200-a1b2c3d4",
  "expires_at": 1745539500
}
```

#### Step 2: Sign and Submit

```
POST /auth/verify
```

**Request:**

```json
{
  "wallet": "9aB2xY...",
  "challenge": "CEDEX-AUTH-1745539200-a1b2c3d4",
  "signature": "base58-encoded-ed25519-signature"
}
```

**Response:**

```json
{
  "token": "eyJhbGciOiJFZDI1NTE5...",
  "expires_at": 1745625600,
  "wallet": "9aB2xY...",
  "empire_verified": true,
  "accredited": true,
  "jurisdiction": "US",
  "kyc_status": "verified",
  "kyc_expires": 1777075200,
  "module_eligibility": ["ST22", "RealEstate", "CORECM"]
}
```

The `module_eligibility` array indicates which modules the wallet has been onboarded to trade. Each module has its own KYC/KYB completion gate at Empire — a wallet verified for ST22 is not automatically eligible for CORECM (which requires additional accredited-investor and operator-disclosure attestations).

#### Using the Token

Include the bearer token in all authenticated requests:

```
Authorization: Bearer eyJhbGciOiJFZDI1NTE5...
```

**Token lifetime:** 24 hours. Refresh by repeating the challenge/verify flow.

### Empire Verification Requirement

All authenticated endpoints require Empire Stock Transfer verification. Wallets that have not completed KYC/KYB through Empire receive:

```json
{
  "error": {
    "code": "EMPIRE_VERIFICATION_REQUIRED",
    "message": "Wallet not verified by Empire Stock Transfer. Complete KYC at portal.rwatokens.net"
  }
}
```

Wallets verified for one module but attempting to trade another receive:

```json
{
  "error": {
    "code": "MODULE_ELIGIBILITY_REQUIRED",
    "message": "Wallet is not onboarded for Module 3 (CORECM). Complete additional onboarding at portal.rwatokens.net/onboarding/corecm",
    "current_eligibility": ["ST22", "RealEstate"],
    "required_module": "CORECM"
  }
}
```

---

## 3. Rate Limits

| Tier | Requests/min | Orders/min | WebSocket Subscriptions |
|---|---|---|---|
| **Standard** | 120 | 30 | 10 channels |
| **Verified** (Empire KYC complete) | 600 | 120 | 50 channels |
| **Institutional** (on request) | 3,000 | 600 | Unlimited |

Rate limit headers on every response:

```
X-RateLimit-Limit: 600
X-RateLimit-Remaining: 587
X-RateLimit-Reset: 1745539260
```

Exceeding limits returns `429 Too Many Requests`:

```json
{
  "error": {
    "code": "RATE_LIMITED",
    "message": "Rate limit exceeded. Retry after 2026-04-25T00:01:00Z",
    "retry_after": 1745539260
  }
}
```

---

## 4. Public Endpoints

No authentication required. Read-only market data.

---

### `GET /markets`

List all active RWA Tokens trading pairs across all three modules.

**Query Parameters:**

| Parameter | Type | Default | Description |
|---|---|---|---|
| `module` | `string` | — | Filter by `ST22`, `RealEstate`, or `CORECM` |

**Response:**

```json
{
  "markets": [
    {
      "mint": "7xK9p2...",
      "symbol": "ACME-ST22",
      "module": "ST22",
      "issuer_name": "ACME Corporation",
      "issuer_cik": "0001234567",
      "decimals": 9,
      "price_usdc": 1.5000,
      "volume_24h_usdc": 200000.00,
      "pool_depth_usdc": 1500000.00,
      "pool_depth_tokens": 1000000000000000,
      "change_24h_pct": -2.14,
      "high_24h": 1.5450,
      "low_24h": 1.4625,
      "total_supply": 10000000000000000,
      "circulating_supply": 2000000000000000,
      "custody_ratio": 1.0,
      "custody_verified": true,
      "hook_active": true,
      "controls_active": 42,
      "module_oracle_active": true,
      "is_trading": true,
      "circuit_breaker_active": false,
      "listed_at": 1745539200
    },
    {
      "mint": "9pL3q4...",
      "symbol": "CRE-001-RE",
      "module": "RealEstate",
      "issuer_name": "CRE Holdings 001 LLC",
      "decimals": 9,
      "price_usdc": 100.0000,
      "attested_nav_usdc": 100.0000,
      "next_reappraisal_at": 1753315200,
      "appraiser_name": "Cushman & Wakefield",
      "volume_24h_usdc": 45000.00,
      "pool_depth_usdc": 950000.00,
      "pool_depth_tokens": 9500000000000,
      "is_trading": true,
      "listed_at": 1742860800
    },
    {
      "mint": "BzP7m2...",
      "symbol": "OPER-001-CRM",
      "module": "CORECM",
      "issuer_name": "Permian Operator Series 001",
      "decimals": 9,
      "price_usdc": 25.0000,
      "reserve_volume_boe": 2500000,
      "reserve_category": "Proved",
      "engineer_name": "Netherland, Sewell & Associates",
      "quarters_since_attestation": 0,
      "last_distribution_amount_usdc": 175000.00,
      "last_distribution_at": 1743552000,
      "volume_24h_usdc": 80000.00,
      "pool_depth_usdc": 1200000.00,
      "pool_depth_tokens": 48000000000000,
      "is_trading": true,
      "listed_at": 1740268800
    }
  ],
  "count": 3,
  "timestamp": 1745539600
}
```

---

### `GET /markets/{mint}`

Get detailed market data for a single RWA Tokens mint. Response shape varies by module — the `module` field indicates which module-specific block is included.

**Path Parameters:**

| Parameter | Type | Description |
|---|---|---|
| `mint` | `string` | RWA Tokens mint address (base58) |

**Response (common fields, all modules):**

```json
{
  "mint": "7xK9p2...",
  "symbol": "ACME-ST22",
  "module": "ST22",
  "issuer_name": "ACME Corporation",
  "decimals": 9,
  "price_usdc": 1.5000,
  "volume_24h_usdc": 200000.00,
  "pool_depth_usdc": 1500000.00,
  "pool_depth_tokens": 1000000000000000,
  "total_supply": 10000000000000000,
  "circulating_supply": 2000000000000000,
  "custody": {
    "custody_balance": 10000000,
    "token_supply": 10000000000000000,
    "ratio": 1.0,
    "attestation_slot": 285000000,
    "ed25519_verified": true,
    "last_update_ms": 1745539600400
  },
  "security_config": {
    "max_wallet_percent_bps": 499,
    "price_impact_max_bps": 200,
    "circuit_breaker_threshold_bps": 3000,
    "circuit_breaker_cooldown_secs": 86400,
    "holding_period_rule_144_secs": 15778800,
    "holding_period_reg_s_secs": 31536000
  },
  "fee_config": {
    "total_bps": 500,
    "pool_bps": 44,
    "issuer_bps": 200,
    "staking_bps": 150,
    "protocol_bps": 106
  }
}
```

**Module 1 (ST22) — additional block:**

```json
{
  "common_b_auth": {
    "authorized_shares": 50000000,
    "outstanding_tokens": 10000000000000000,
    "board_resolution_ref": "0xa1b2c3...",
    "authorization_date": 1735689600,
    "validity_window_secs": 31536000,
    "disposition": "Active"
  }
}
```

**Module 2 (RealEstate) — additional block:**

```json
{
  "appraisal": {
    "attested_nav_usdc": 100.0000,
    "previous_nav_usdc": 95.5000,
    "attestation_date": 1745452800,
    "appraiser_pubkey": "App2Sa1...",
    "appraiser_name": "Cushman & Wakefield",
    "document_hash": "0xd4e5f6...",
    "cadence": "Quarterly",
    "next_reappraisal_at": 1753315200,
    "signature_valid": true
  }
}
```

**Module 3 (CORECM) — additional block:**

```json
{
  "reserve": {
    "last_reference_price_usdc": 25.0000,
    "attestation_date": 1740268800,
    "engineer_pubkey": "Eng9Re1...",
    "engineer_name": "Netherland, Sewell & Associates",
    "document_hash": "0xa7b8c9...",
    "reserve_category": "Proved",
    "reserve_volume_boe": 2500000,
    "quarters_since_attestation": 0,
    "signature_valid": true
  },
  "waterfall": {
    "layers": [
      {"name": "Lifting costs", "recipient_type": "Operator", "allocation_bps": 1500, "cap_usdc": 50000},
      {"name": "Working interest", "recipient_type": "Operator", "allocation_bps": 2500, "cap_usdc": null},
      {"name": "Royalty waterfall", "recipient_type": "Royalty", "allocation_bps": 1250, "cap_usdc": null},
      {"name": "Token-holder net", "recipient_type": "TokenHolders", "allocation_bps": 4750, "cap_usdc": null}
    ]
  },
  "last_distribution": {
    "report_id": 7,
    "period_end": 1743379200,
    "production_volume_boe": 8400,
    "gross_revenue_usdc": 210000.00,
    "distribution_amount_usdc": 175000.00,
    "per_token_amount_usdc": 0.003646,
    "executed_at": 1743552000
  }
}
```

---

### `GET /markets/{mint}/orderbook`

Current order book. Module-agnostic — same response shape for all three modules.

**Query Parameters:**

| Parameter | Type | Default | Description |
|---|---|---|---|
| `depth` | `integer` | 20 | Number of levels per side (max 100) |

**Response:**

```json
{
  "mint": "7xK9p2...",
  "module": "ST22",
  "bids": [
    { "price": 1.4950, "amount": 50000000000, "total": 50000000000 },
    { "price": 1.4900, "amount": 30000000000, "total": 80000000000 },
    { "price": 1.4850, "amount": 75000000000, "total": 155000000000 }
  ],
  "asks": [
    { "price": 1.5050, "amount": 40000000000, "total": 40000000000 },
    { "price": 1.5100, "amount": 25000000000, "total": 65000000000 },
    { "price": 1.5150, "amount": 60000000000, "total": 125000000000 }
  ],
  "spread_bps": 67,
  "mid_price": 1.5000,
  "timestamp": 1745539600
}
```

---

### `GET /markets/{mint}/trades`

Recent trades. Newest first. Module-agnostic.

**Query Parameters:**

| Parameter | Type | Default | Description |
|---|---|---|---|
| `limit` | `integer` | 50 | Results per page (max 200) |
| `before` | `string` | — | Cursor: trade ID for pagination |
| `after` | `string` | — | Cursor: trade ID for pagination |

**Response:**

```json
{
  "trades": [
    {
      "id": "trade_a1b2c3d4",
      "mint": "7xK9p2...",
      "module": "ST22",
      "side": "buy",
      "amount": 10000000000,
      "price": 1.5000,
      "value_usdc": 15.00,
      "fee_usdc": 0.75,
      "fee_breakdown": {
        "pool": 0.066,
        "issuer": 0.30,
        "staking": 0.225,
        "protocol": 0.159
      },
      "price_impact_bps": 12,
      "tx_signature": "5vGh7kJ...",
      "block_slot": 285000150,
      "timestamp": 1745539590
    }
  ],
  "has_more": true,
  "next_cursor": "trade_x9y8z7w6"
}
```

---

### `GET /markets/{mint}/ohlcv`

Candlestick / OHLCV data. Module-agnostic.

**Query Parameters:**

| Parameter | Type | Default | Description |
|---|---|---|---|
| `interval` | `string` | `1h` | `1m`, `5m`, `15m`, `1h`, `4h`, `1d`, `1w` |
| `from` | `integer` | — | Start time (Unix seconds) |
| `to` | `integer` | — | End time (Unix seconds) |
| `limit` | `integer` | 100 | Max candles (max 1000) |

**Response:**

```json
{
  "mint": "7xK9p2...",
  "module": "ST22",
  "interval": "1h",
  "candles": [
    {
      "timestamp": 1745539200,
      "open": 1.4900,
      "high": 1.5150,
      "low": 1.4625,
      "close": 1.5000,
      "volume_tokens": 500000000000,
      "volume_usdc": 750.00,
      "trade_count": 142
    }
  ],
  "count": 1
}
```

---

### `GET /oracle/{mint}/custody`

Current Empire Stock Transfer custody attestation. Module-agnostic — the underlying custody artifact differs per module but the attestation envelope is identical.

**Response:**

```json
{
  "mint": "7xK9p2...",
  "module": "ST22",
  "custody_balance": 10000000,
  "token_supply": 10000000000000000,
  "ratio": 1.0,
  "attestation_slot": 285000200,
  "attestation_timestamp": 1745539680,
  "ed25519_verified": true,
  "empire_pubkey": "EmpK3y...",
  "discrepancy_detected": false,
  "slot_age": 0,
  "latency_ms": 145
}
```

The interpretation of `custody_balance` differs by module: shares of Common Class B equity (M1), shares of Common B in the property-holding corporation (M2), or units of the underlying royalty / operator instrument (M3). The 1:1 backing invariant holds uniformly.

---

### `GET /oracle/{mint}/common-b-auth`

**Module 1 only.** Current board-approved Common Class B authorization status. Returns `404` if mint is not Module 1.

**Response:**

```json
{
  "mint": "7xK9p2...",
  "authorized_shares": 50000000,
  "outstanding_tokens": 10000000000000000,
  "headroom_shares": 30000000,
  "board_resolution_ref": "0xa1b2c3...",
  "authorization_date": 1735689600,
  "validity_window_secs": 31536000,
  "expires_at": 1767225600,
  "disposition": "Active",
  "last_verified_slot": 285000400,
  "authority_pubkey": "EmpK3y..."
}
```

`disposition` values: `"Active"` (current authorization in effect), `"PendingRenewal"` (within renewal window), `"Expired"` (no current authorization — issuance halted, secondary trading continues). When `disposition == "Expired"`, new issuance attempts return Error 6043.

---

### `GET /oracle/{mint}/appraisal`

**Module 2 only.** Current independent appraiser NAV attestation. Returns `404` if mint is not Module 2.

**Response:**

```json
{
  "mint": "9pL3q4...",
  "attested_nav_usdc": 100.0000,
  "previous_nav_usdc": 95.5000,
  "change_bps": 471,
  "attestation_date": 1745452800,
  "appraiser_pubkey": "App2Sa1...",
  "appraiser_name": "Cushman & Wakefield",
  "document_hash": "0xd4e5f6...",
  "cadence": "Quarterly",
  "next_reappraisal_at": 1753315200,
  "days_until_reappraisal": 90,
  "is_overdue": false,
  "signature_valid": true,
  "history": [
    {"attested_nav_usdc": 95.5000, "attestation_date": 1737676800, "appraiser_name": "Cushman & Wakefield"},
    {"attested_nav_usdc": 92.0000, "attestation_date": 1729900800, "appraiser_name": "JLL"},
    {"attested_nav_usdc": 90.0000, "attestation_date": 1722124800, "appraiser_name": "Cushman & Wakefield"}
  ]
}
```

When `is_overdue == true`, trades succeed but emit a warning (Error 6044, warn-only by default). Operators may configure halt behavior on a per-mint basis.

---

### `GET /oracle/{mint}/reserve`

**Module 3 only.** Current SPE-PRMS reserve engineer attestation. Returns `404` if mint is not Module 3.

**Response:**

```json
{
  "mint": "BzP7m2...",
  "last_reference_price_usdc": 25.0000,
  "attestation_date": 1740268800,
  "engineer_pubkey": "Eng9Re1...",
  "engineer_name": "Netherland, Sewell & Associates",
  "document_hash": "0xa7b8c9...",
  "reserve_category": "Proved",
  "reserve_volume_boe": 2500000,
  "quarters_since_attestation": 0,
  "halt_threshold_quarters": 2,
  "is_halt_imminent": false,
  "last_attestation_slot": 280000000,
  "signature_valid": true,
  "history": [
    {"reserve_volume_boe": 2500000, "category": "Proved", "attestation_date": 1740268800, "engineer_name": "Netherland, Sewell & Associates"},
    {"reserve_volume_boe": 2350000, "category": "Proved", "attestation_date": 1732492800, "engineer_name": "DeGolyer and MacNaughton"}
  ]
}
```

When `quarters_since_attestation > 2`, all transfers halt with Error 6045 until a fresh attestation is anchored.

---

### `GET /oracle/{mint}/production-reports`

**Module 3 only.** List of historical production reports for a CORECM mint.

**Query Parameters:**

| Parameter | Type | Default | Description |
|---|---|---|---|
| `limit` | `integer` | 12 | Max reports (default = 12 quarters / 3 years) |
| `before` | `string` | — | Cursor: report ID |

**Response:**

```json
{
  "mint": "BzP7m2...",
  "reports": [
    {
      "report_id": 7,
      "period_start": 1740787200,
      "period_end": 1743379200,
      "production_volume_boe": 8400,
      "gross_revenue_usdc": 210000.00,
      "operator_pubkey": "Op3Pe1...",
      "ingested_at": 1743465600,
      "distribution_executed": true,
      "distribution_amount_usdc": 175000.00,
      "per_token_amount_usdc": 0.003646,
      "distribution_tx": "8jKlM4..."
    },
    {
      "report_id": 6,
      "period_start": 1738108800,
      "period_end": 1740787200,
      "production_volume_boe": 8650,
      "gross_revenue_usdc": 216250.00,
      "operator_pubkey": "Op3Pe1...",
      "ingested_at": 1740872000,
      "distribution_executed": true,
      "distribution_amount_usdc": 180000.00,
      "per_token_amount_usdc": 0.003750
    }
  ],
  "has_more": false
}
```

---

### `GET /oracle/ofac/status`

OFAC oracle health.

**Response:**

```json
{
  "last_refresh": 1745539200,
  "next_refresh": 1745542800,
  "entry_count": 12847,
  "list_hash": "a1b2c3d4e5f6...",
  "is_fresh": true,
  "staleness_threshold_secs": 86400,
  "halt_threshold_secs": 172800,
  "status": "healthy"
}
```

---

### `GET /oracle/aml/{wallet}`

AML risk score for a wallet (cached, public subset).

**Response:**

```json
{
  "wallet": "9aB2xY...",
  "risk_score": 12,
  "disposition": "approve",
  "provider": "chainalysis+trm",
  "scored_at": 1745535600,
  "cache_expires": 1745557200,
  "is_fresh": true
}
```

Note: Scores 31–70 return `"disposition": "review"` with limited detail. Scores 71–100 return `"disposition": "reject"`.

---

### `GET /health`

System health check.

**Response:**

```json
{
  "status": "operational",
  "version": "1.0.0",
  "solana_slot": 285000250,
  "solana_tps": 2847,
  "rpc_latency_ms": 45,
  "oracle_status": {
    "custody": "healthy",
    "ofac": "healthy",
    "aml": "healthy",
    "twap": "healthy",
    "edgar": "healthy",
    "common_b_auth": "healthy",
    "appraisal": "healthy",
    "reserve": "healthy"
  },
  "circuit_breaker_global": false,
  "mev_protection": "active",
  "module_status": {
    "ST22": "operational",
    "RealEstate": "operational",
    "CORECM": "operational"
  },
  "timestamp": 1745539700
}
```

---

## 5. Authenticated Endpoints

All endpoints below require `Authorization: Bearer <token>` from a wallet that has completed Empire Stock Transfer KYC/KYB verification, and that has the appropriate module eligibility for the target mint.

---

### `POST /orders`

Place a market or limit order. Every order goes through pre-flight compliance verification (2–3 seconds) before on-chain submission. Module-conditional checks (M1 Common B authorization, M2 appraisal freshness, M3 reserve attestation freshness) execute as part of the same pre-flight.

**Request:**

```json
{
  "mint": "7xK9p2...",
  "side": "buy",
  "type": "market",
  "amount": 50000000000,
  "slippage_bps": 100,
  "idempotency_key": "order_20260425_001"
}
```

**Request (limit order):**

```json
{
  "mint": "7xK9p2...",
  "side": "sell",
  "type": "limit",
  "amount": 100000000000,
  "limit_price": 1.6000,
  "expiry": 1745625600,
  "idempotency_key": "order_20260425_002"
}
```

**Request Fields:**

| Field | Type | Required | Description |
|---|---|---|---|
| `mint` | `string` | Yes | RWA Tokens mint address |
| `side` | `string` | Yes | `"buy"` or `"sell"` |
| `type` | `string` | Yes | `"market"` or `"limit"` |
| `amount` | `integer` | Yes | Token amount (raw, with decimals) |
| `limit_price` | `number` | Limit only | USDC per token |
| `slippage_bps` | `integer` | Market only | Max slippage (default 100 = 1%, max 500 = 5%) |
| `expiry` | `integer` | Limit only | Unix timestamp (default: 24h from now) |
| `idempotency_key` | `string` | Recommended | Prevents duplicate orders (see Section 10) |

**Response (market — filled):**

```json
{
  "order_id": "ord_x1y2z3",
  "status": "filled",
  "module": "ST22",
  "side": "buy",
  "type": "market",
  "amount_requested": 50000000000,
  "amount_filled": 50000000000,
  "effective_price": 1.5050,
  "value_usdc": 75.25,
  "fee": {
    "total_usdc": 3.7625,
    "total_bps": 500,
    "pool_usdc": 0.331,
    "issuer_usdc": 1.505,
    "staking_usdc": 1.12875,
    "protocol_usdc": 0.79775
  },
  "price_impact_bps": 18,
  "compliance_check": "passed",
  "controls_executed": 42,
  "module_conditional_check": "passed",
  "tx_signature": "5vGh7kJ...",
  "block_slot": 285000300,
  "settled_at": 1745539800,
  "created_at": 1745539797
}
```

**Response (limit — open):**

```json
{
  "order_id": "ord_a4b5c6",
  "status": "open",
  "module": "ST22",
  "side": "sell",
  "type": "limit",
  "amount_requested": 100000000000,
  "amount_filled": 0,
  "limit_price": 1.6000,
  "expiry": 1745625600,
  "compliance_check": "passed",
  "module_conditional_check": "passed",
  "created_at": 1745539810
}
```

**Compliance flow (all modules):**

```
1. CEDEX receives order
2. Module-agnostic pre-flight (2-3s):
   ├─ Control 1:  Custody verification (Empire Ed25519)
   ├─ Controls 8-10: OFAC/SDN screening
   ├─ Control 11: AML risk scoring
   ├─ Controls 12-14: KYC/accreditation check
   ├─ Control 24: Holding period verification
   └─ Control 25: Price impact pre-check (TWAP / NAV / attested ref by module)
3. Module-conditional pre-flight:
   ├─ M1: Common B authorization disposition == Active
   ├─ M2: Appraisal cadence check (warn-only by default)
   └─ M3: Reserve attestation freshness (≤2 quarters)
4. If ANY pre-flight check fails → return error immediately (no on-chain tx)
5. If pre-flight passes → submit to Solana
6. Token-2022 Transfer Hook executes all 42 controls + module-conditional on-chain
7. If on-chain hook passes → settlement + fee distribution
8. If on-chain hook fails → atomic revert (no fee charged)
```

---

### `GET /orders`

List orders for authenticated wallet.

**Query Parameters:**

| Parameter | Type | Default | Description |
|---|---|---|---|
| `status` | `string` | — | `open`, `filled`, `cancelled`, `expired`, `rejected` |
| `mint` | `string` | — | Filter by RWA Tokens mint |
| `module` | `string` | — | Filter by `ST22`, `RealEstate`, or `CORECM` |
| `side` | `string` | — | `buy` or `sell` |
| `limit` | `integer` | 50 | Max results (max 200) |
| `before` | `string` | — | Cursor: order ID |

**Response:**

```json
{
  "orders": [
    {
      "order_id": "ord_a4b5c6",
      "mint": "7xK9p2...",
      "symbol": "ACME-ST22",
      "module": "ST22",
      "side": "sell",
      "type": "limit",
      "status": "open",
      "amount_requested": 100000000000,
      "amount_filled": 0,
      "limit_price": 1.6000,
      "expiry": 1745625600,
      "created_at": 1745539810
    }
  ],
  "has_more": false
}
```

---

### `DELETE /orders/{order_id}`

Cancel an open order.

**Response:**

```json
{
  "order_id": "ord_a4b5c6",
  "status": "cancelled",
  "cancelled_at": 1745540100
}
```

Returns `404` if order not found or not owned by authenticated wallet. Returns `409` if order already filled or expired.

---

### `GET /portfolio`

Current RWA Tokens holdings across all modules with holding period status.

**Query Parameters:**

| Parameter | Type | Default | Description |
|---|---|---|---|
| `module` | `string` | — | Filter by `ST22`, `RealEstate`, or `CORECM` |

**Response:**

```json
{
  "wallet": "9aB2xY...",
  "positions": [
    {
      "mint": "7xK9p2...",
      "symbol": "ACME-ST22",
      "module": "ST22",
      "balance": 50000000000,
      "value_usdc": 75.00,
      "percent_of_supply": 0.50,
      "within_wallet_limit": true,
      "holding_period": {
        "purchase_timestamp": 1745539200,
        "jurisdiction": "US",
        "holding_period_secs": 15778800,
        "unlock_timestamp": 1761318000,
        "is_locked": true,
        "seconds_remaining": 15778200,
        "unlock_date": "2026-10-24T00:00:00Z",
        "rule": "Rule 144"
      },
      "custody": {
        "ratio": 1.0,
        "ed25519_verified": true,
        "last_attestation_ms": 1745540000400
      }
    },
    {
      "mint": "BzP7m2...",
      "symbol": "OPER-001-CRM",
      "module": "CORECM",
      "balance": 100000000000,
      "value_usdc": 2500.00,
      "percent_of_supply": 0.21,
      "within_wallet_limit": true,
      "holding_period": {
        "is_locked": false,
        "unlocked_at": 1737676800
      },
      "module_specific": {
        "lifetime_distributions_usdc": 364.60,
        "next_distribution_estimated": 1746086400
      }
    }
  ],
  "total_positions": 2,
  "total_value_usdc": 2575.00,
  "locked_positions": 1,
  "tradeable_positions": 1
}
```

---

### `GET /portfolio/distributions`

**Module 3 only.** Distribution history for the authenticated wallet's CORECM positions.

**Query Parameters:**

| Parameter | Type | Default | Description |
|---|---|---|---|
| `mint` | `string` | — | Filter by specific CORECM mint |
| `limit` | `integer` | 50 | Max records |

**Response:**

```json
{
  "wallet": "9aB2xY...",
  "distributions": [
    {
      "mint": "BzP7m2...",
      "symbol": "OPER-001-CRM",
      "report_id": 7,
      "period_end": 1743379200,
      "tokens_held_at_distribution": 100000000000,
      "per_token_amount_usdc": 0.003646,
      "amount_received_usdc": 364.60,
      "distribution_tx": "8jKlM4...",
      "received_at": 1743552000
    }
  ],
  "lifetime_total_usdc": 364.60,
  "has_more": false
}
```

---

### `POST /estimate`

Estimate swap output without executing. No on-chain transaction, no fee charged. Module-aware — uses the appropriate reference price (TWAP / NAV / attested) for impact calculation.

**Request:**

```json
{
  "mint": "7xK9p2...",
  "side": "buy",
  "input_amount": 15000000
}
```

**Note:** For market buys, `input_amount` is the USDC amount to spend (raw units; 6 decimals = `15000000` is $15.00). For market sells, it's the token amount to sell.

**Response:**

```json
{
  "mint": "7xK9p2...",
  "module": "ST22",
  "side": "buy",
  "input_amount_usdc": 15.00,
  "output_amount": 9950000000,
  "effective_price": 1.5075,
  "price_impact_bps": 50,
  "reference_price": 1.5000,
  "reference_source": "TWAP",
  "would_trigger_circuit_breaker": false,
  "module_conditional_status": "passed",
  "fee": {
    "total_usdc": 0.75,
    "total_bps": 500,
    "pool_usdc": 0.066,
    "issuer_usdc": 0.30,
    "staking_usdc": 0.225,
    "protocol_usdc": 0.159
  },
  "pool_state": {
    "quote_reserve_usdc": 1500000.00,
    "token_reserve": 1000000000000000,
    "k": "1500000000000000000000000"
  },
  "timestamp": 1745540200
}
```

For Module 2 mints, `reference_source` is `"NAV"` and `reference_price` is the most recent attested NAV. For Module 3 mints, `reference_source` is `"ReserveAttested"` and `reference_price` is the last-attested reference.

---

## 6. WebSocket API

Real-time data streams via persistent WebSocket connection.

### Connection

```
wss://api.cedex.market/ws/v1
```

Authenticated connection (required for private channels):

```
wss://api.cedex.market/ws/v1?token=eyJhbGciOiJFZDI1NTE5...
```

### Subscribe

```json
{
  "action": "subscribe",
  "channel": "orderbook",
  "mint": "7xK9p2..."
}
```

### Unsubscribe

```json
{
  "action": "unsubscribe",
  "channel": "orderbook",
  "mint": "7xK9p2..."
}
```

### Heartbeat

Server sends ping every 30 seconds. Client must respond with pong within 10 seconds or connection is terminated.

```json
{ "type": "ping", "timestamp": 1745540400 }
```

```json
{ "type": "pong" }
```

---

### Channel: `orderbook`

Real-time order book updates. Snapshot on subscribe, then incremental deltas. Module-agnostic.

**Subscription:**

```json
{ "action": "subscribe", "channel": "orderbook", "mint": "7xK9p2..." }
```

**Snapshot (sent on subscribe):**

```json
{
  "type": "snapshot",
  "channel": "orderbook",
  "mint": "7xK9p2...",
  "module": "ST22",
  "bids": [
    { "price": 1.4950, "amount": 50000000000 },
    { "price": 1.4900, "amount": 30000000000 }
  ],
  "asks": [
    { "price": 1.5050, "amount": 40000000000 },
    { "price": 1.5100, "amount": 25000000000 }
  ],
  "sequence": 100001,
  "timestamp": 1745540400
}
```

**Delta (incremental updates):**

```json
{
  "type": "delta",
  "channel": "orderbook",
  "mint": "7xK9p2...",
  "changes": [
    { "side": "bid", "price": 1.4950, "amount": 45000000000 },
    { "side": "ask", "price": 1.5050, "amount": 0 }
  ],
  "sequence": 100002,
  "timestamp": 1745540400
}
```

`amount: 0` = level removed. Apply deltas sequentially by `sequence`. If a sequence gap is detected, re-subscribe for a fresh snapshot.

---

### Channel: `trades`

Real-time trade feed. Module-agnostic.

**Subscription:**

```json
{ "action": "subscribe", "channel": "trades", "mint": "7xK9p2..." }
```

**Message:**

```json
{
  "type": "trade",
  "channel": "trades",
  "mint": "7xK9p2...",
  "module": "ST22",
  "id": "trade_a1b2c3d4",
  "side": "buy",
  "amount": 10000000000,
  "price": 1.5000,
  "value_usdc": 15.00,
  "price_impact_bps": 12,
  "tx_signature": "5vGh7kJ...",
  "timestamp": 1745540410
}
```

---

### Channel: `custody`

Real-time Empire custody attestation updates (~400ms per Solana block). Module-agnostic.

**Subscription:**

```json
{ "action": "subscribe", "channel": "custody", "mint": "7xK9p2..." }
```

**Message:**

```json
{
  "type": "custody_update",
  "channel": "custody",
  "mint": "7xK9p2...",
  "module": "ST22",
  "custody_balance": 10000000,
  "token_supply": 10000000000000000,
  "ratio": 1.0,
  "attestation_slot": 285000400,
  "ed25519_verified": true,
  "discrepancy_detected": false,
  "timestamp": 1745540410
}
```

If `discrepancy_detected: true` — all transfers halted on this mint by Transfer Hook Control 1.

---

### Channel: `circuit_breaker`

Circuit breaker activation/deactivation events. Module-agnostic.

**Subscription:**

```json
{ "action": "subscribe", "channel": "circuit_breaker", "mint": "7xK9p2..." }
```

**Message:**

```json
{
  "type": "circuit_breaker",
  "channel": "circuit_breaker",
  "mint": "7xK9p2...",
  "module": "ST22",
  "event": "triggered",
  "breaker_type": "price_halt",
  "trigger_value": 1250,
  "threshold": 1000,
  "reference_source": "TWAP",
  "cooldown_secs": 900,
  "resume_at": 1745541310,
  "timestamp": 1745540410
}
```

**Breaker types:** `price_halt` (>10% in 5 min vs reference), `price_impact` (>2% single trade), `volume_halt` (>30% daily sell), `oracle_failure` (custody/OFAC/module-specific stale).

---

### Channel: `appraisal`

**Module 2 only.** Real-time appraisal oracle updates — emitted when an independent appraiser anchors a new NAV attestation.

**Subscription:**

```json
{ "action": "subscribe", "channel": "appraisal", "mint": "9pL3q4..." }
```

**Message:**

```json
{
  "type": "appraisal_update",
  "channel": "appraisal",
  "mint": "9pL3q4...",
  "module": "RealEstate",
  "previous_nav_usdc": 95.5000,
  "new_nav_usdc": 100.0000,
  "change_bps": 471,
  "appraiser_pubkey": "App2Sa1...",
  "appraiser_name": "Cushman & Wakefield",
  "document_hash": "0xd4e5f6...",
  "next_reappraisal_at": 1753315200,
  "tx_signature": "Gh4Mn7...",
  "timestamp": 1745452800
}
```

---

### Channel: `reserve`

**Module 3 only.** Real-time reserve attestation updates — emitted when a reserve engineer anchors a new SPE-PRMS attestation.

**Subscription:**

```json
{ "action": "subscribe", "channel": "reserve", "mint": "BzP7m2..." }
```

**Message:**

```json
{
  "type": "reserve_attestation",
  "channel": "reserve",
  "mint": "BzP7m2...",
  "module": "CORECM",
  "engineer_pubkey": "Eng9Re1...",
  "engineer_name": "Netherland, Sewell & Associates",
  "document_hash": "0xa7b8c9...",
  "reserve_category": "Proved",
  "reserve_volume_boe": 2500000,
  "previous_volume_boe": 2350000,
  "change_pct": 6.38,
  "tx_signature": "Yz1Bm3...",
  "timestamp": 1745452800
}
```

---

### Channel: `distribution`

**Module 3 only.** Real-time distribution events — emitted when an operator-signed production report triggers a JOA waterfall distribution.

**Subscription:**

```json
{ "action": "subscribe", "channel": "distribution", "mint": "BzP7m2..." }
```

**Message:**

```json
{
  "type": "distribution_executed",
  "channel": "distribution",
  "mint": "BzP7m2...",
  "module": "CORECM",
  "report_id": 7,
  "period_end": 1743379200,
  "production_volume_boe": 8400,
  "gross_revenue_usdc": 210000.00,
  "distribution_amount_usdc": 175000.00,
  "per_token_amount_usdc": 0.003646,
  "recipient_count": 142,
  "operator_pubkey": "Op3Pe1...",
  "tx_signature": "8jKlM4...",
  "timestamp": 1743552000
}
```

---

### Channel: `orders` (Authenticated)

Private channel — requires authenticated WebSocket connection. Real-time updates for the authenticated wallet's orders across all modules.

**Subscription:**

```json
{ "action": "subscribe", "channel": "orders" }
```

**Message:**

```json
{
  "type": "order_update",
  "channel": "orders",
  "order_id": "ord_x1y2z3",
  "module": "ST22",
  "status": "filled",
  "amount_filled": 50000000000,
  "effective_price": 1.5050,
  "tx_signature": "5vGh7kJ...",
  "timestamp": 1745540420
}
```

---

## 7. Compliance Pre-Flight

Every order runs through pre-flight compliance verification before on-chain submission. This saves the user gas fees on trades that would fail the Transfer Hook.

### Pre-Flight Sequence (All Modules)

| Step | Hook | Source | Latency | Failure |
|---|---|---|---|---|
| 1 | Custody Verification (Control 1) | Empire Ed25519 oracle | 100–150ms | Error 6001/6002 |
| 2 | OFAC Screening (Controls 8–10) | OFAC SDN oracle | 200–500ms | Error 6003–6005 |
| 3 | AML Risk (Control 11) | Chainalysis + TRM Labs | 300–400ms | Error 6006 |
| 4 | KYC/Accreditation (Controls 12–14) | Empire registry | 50–100ms | Error 6002/6003 |
| 5 | Holding Period (Control 24) | On-chain `HoldingPeriodAccount` | <10ms | Error 6024 |
| 6 | Price Impact (Control 25) | Module-specific reference (TWAP / NAV / attested) | 50–100ms | Error 6021 |

### Pre-Flight Sequence (Module-Conditional)

Additive on top of the 6 baseline checks. Latency budget is small (~10–50ms total).

| Step | Module | Hook | Source | Failure |
|---|---|---|---|---|
| M1 | ST22 | Common B authorization disposition | `CommonBAuthAccount.disposition == Active` | Error 6043 |
| M2 | RealEstate | Appraisal cadence freshness | `AppraisalOracle.next_reappraisal_at` | Error 6044 (warn-only by default) |
| M3 | CORECM | Reserve attestation freshness | `ReserveOracle.quarters_since_attestation ≤ 2` | Error 6045 |

**Total pre-flight:** 2,000–3,000ms (baseline) + module-conditional checks

If pre-flight fails, the API returns the specific error code immediately — no on-chain transaction submitted, no gas fee charged. The user can see exactly which control would reject their trade and why.

### Pre-Flight Response (Failure)

```json
{
  "order_id": null,
  "status": "rejected",
  "compliance_check": "failed",
  "module": "ST22",
  "failed_control": {
    "control_id": "HP-24",
    "code": 6024,
    "name": "TokensLocked",
    "message": "Tokens locked — Rule 144 (6mo) not elapsed",
    "details": {
      "mint": "7xK9p2...",
      "beneficiary": "9aB2xY...",
      "purchase_timestamp": 1745539200,
      "unlock_timestamp": 1761318000,
      "seconds_remaining": 15778200,
      "jurisdiction": "US",
      "rule": "Rule 144"
    }
  }
}
```

### Pre-Flight Response (Module-Conditional Failure — M3 example)

```json
{
  "order_id": null,
  "status": "rejected",
  "compliance_check": "passed",
  "module_conditional_check": "failed",
  "module": "CORECM",
  "failed_control": {
    "control_id": "M3-RES",
    "code": 6045,
    "name": "ReserveAttestationStale",
    "message": "Reserve attestation > 2 quarters stale — all transfers halted",
    "details": {
      "mint": "BzP7m2...",
      "last_attestation_date": 1732492800,
      "quarters_since_attestation": 3,
      "halt_threshold_quarters": 2,
      "engineer_name": "DeGolyer and MacNaughton"
    }
  }
}
```

---

## 8. Error Reference

### HTTP Status Codes

| Status | Meaning | When |
|---|---|---|
| `200` | Success | Request completed |
| `201` | Created | Order placed |
| `400` | Bad Request | Invalid parameters |
| `401` | Unauthorized | Missing or expired token |
| `403` | Forbidden | Empire verification required, wallet blacklisted, or module ineligibility |
| `404` | Not Found | Resource doesn't exist |
| `409` | Conflict | Order already filled/cancelled, idempotency key reuse |
| `422` | Unprocessable | Compliance pre-flight failed (Transfer Hook error) |
| `429` | Rate Limited | Exceeded rate limit |
| `500` | Server Error | Internal error |
| `503` | Unavailable | Maintenance or Solana network issue |

### Error Response Format

```json
{
  "error": {
    "code": 6024,
    "name": "TokensLocked",
    "message": "Tokens locked — Rule 144 (6mo) / Reg S (12mo) not elapsed",
    "category": "HoldingPeriod",
    "control_id": "HP-24",
    "module": "ST22",
    "recoverable": true,
    "details": {
      "mint": "7xK9p2...",
      "beneficiary": "9aB2xY...",
      "purchase_timestamp": 1745539200,
      "unlock_timestamp": 1761318000,
      "seconds_remaining": 15778200,
      "jurisdiction": "US",
      "rule": "Rule 144"
    }
  },
  "request_id": "req_m7n8o9"
}
```

### Transfer Hook Error Codes — Baseline (6001–6042)

| Code | Name | HTTP | Recoverable | User Action |
|---|---|---|---|---|
| 6001 | `CustodyDiscrepancy` | 422 | No | System-level. Wait for oracle consensus. |
| 6002 | `CustodyOracleUnavailable` | 422 | Yes | Retry after ~400ms (1 block) |
| 6003 | `SenderSanctioned` | 403 | No | OFAC-flagged wallet. Cannot trade. |
| 6004 | `ReceiverSanctioned` | 403 | No | Receiver OFAC-flagged. |
| 6005 | `OfacOracleStale` | 422 | Yes | OFAC refreshing. Retry in minutes. |
| 6006 | `AMLHighRisk` | 403 | No | AML score >70. Contact Empire. |
| 6007–6019 | CEI / Integrity | 422 | Varies | See error message. |
| 6020 | `WalletLimitExceeded` | 422 | Yes | Reduce amount below 4.99% of supply. |
| 6021 | `PriceImpactExceeded` | 422 | Yes | Reduce order size or split into smaller orders. |
| 6022 | `VelocityExceeded` | 422 | Yes | Slow down. Wait for velocity window. |
| 6023 | `CrossWalletDetected` | 403 | No | Behavioral clustering flagged. Contact compliance. |
| 6024 | `TokensLocked` | 422 | Yes | Wait for holding period (6mo US / 12mo non-US). |
| 6036 | `GlobalCircuitBreaker` | 503 | Yes | All trading halted. Wait for cooldown (~15 min). |
| 6037 | `DailySellLimitExceeded` | 422 | Yes | 30% daily sell limit reached. Wait 24h. |
| 6038 | `CustodyDiscrepancyHalt` | 503 | No | Custody issue. Await 2-of-3 consensus. |
| 6039 | `OFACEmergencyBlock` | 503 | No | Treasury emergency SDN update. |
| 6040 | `OracleConsensusFail` | 503 | Yes | Oracle consensus not reached. Retry. |
| 6041 | `ControlledMigration` | 503 | Yes | Upgrade in progress. Wait. |
| 6042 | `RegulatoryOverride` | 503 | No | Legal Counsel + 3-of-5 freeze. |

### Transfer Hook Error Codes — Module-Conditional

| Code | Name | Module | HTTP | Recoverable | User Action |
|---|---|---|---|---|---|
| 6043 | `CommonBAuthInactive` | M1 | 422 | Yes | Issuer must renew board authorization. Secondary trading unaffected. |
| 6044 | `AppraisalStaleWarning` | M2 | 200 (warn) | Yes | Trade allowed by default. Operator may configure halt behavior. |
| 6045 | `ReserveAttestationStale` | M3 | 503 | Yes | Engineer must anchor fresh attestation. All transfers halted until attestation refreshed. |

### AMM Error Codes (7001–7014)

| Code | Name | HTTP | Module | User Action |
|---|---|---|---|---|
| 7001 | `InsufficientLiquidity` | 422 | All | Pool reserves too low. Reduce order size. |
| 7002 | `SlippageExceeded` | 422 | All | Output below `minimum_amount_out`. Increase `slippage_bps` or split. |
| 7003 | `PoolNotActive` | 503 | All | Pool paused or not initialized. |
| 7011 | `ModuleMismatch` | 400 | All | Instruction or pool mismatch with `mint.module`. Use the right endpoint. |
| 7012 | `OracleSignatureInvalid` | 422 | All | Module-specific oracle signature check failed. Retry after refresh. |
| 7013 | `WaterfallConfigInvalid` | 503 | M3 | Distribution config corruption. Operator-side issue. |
| 7014 | `DistributionAlreadyExecuted` | 409 | M3 | Production report has already triggered distribution. Idempotent — original distribution stands. |

### CEDEX Application Error Codes

| Code | Name | HTTP | Description |
|---|---|---|---|
| `INVALID_MINT` | Invalid Mint | 400 | Mint address not a valid RWA Tokens mint |
| `INVALID_SIDE` | Invalid Side | 400 | Must be "buy" or "sell" |
| `INVALID_AMOUNT` | Invalid Amount | 400 | Amount must be > 0 |
| `INVALID_MODULE` | Invalid Module | 400 | Module filter must be `ST22`, `RealEstate`, or `CORECM` |
| `MODULE_ELIGIBILITY_REQUIRED` | Module Not Onboarded | 403 | Wallet not eligible for target module — complete onboarding |
| `SLIPPAGE_EXCEEDED` | Slippage Exceeded | 422 | Output below minimum after slippage |
| `DEADLINE_EXCEEDED` | Deadline Exceeded | 422 | Order deadline passed before execution |
| `INSUFFICIENT_BALANCE` | Insufficient Balance | 422 | Wallet balance < order amount |
| `ORDER_NOT_FOUND` | Order Not Found | 404 | Order ID doesn't exist for this wallet |
| `ORDER_NOT_CANCELLABLE` | Not Cancellable | 409 | Order already filled or expired |
| `EMPIRE_VERIFICATION_REQUIRED` | Not Verified | 403 | Empire KYC/KYB not complete |
| `RATE_LIMITED` | Rate Limited | 429 | Request rate exceeded |
| `MAINTENANCE` | Maintenance | 503 | System maintenance window |
| `POOL_NOT_ACTIVE` | Pool Inactive | 503 | Trading pair not active |
| `IDEMPOTENCY_CONFLICT` | Duplicate | 409 | Same idempotency key with different params |

---

## 9. Pagination

All list endpoints use cursor-based pagination.

```
GET /markets/{mint}/trades?limit=50
GET /markets/{mint}/trades?limit=50&before=trade_x9y8z7w6
```

**Response pagination fields:**

```json
{
  "data": [...],
  "has_more": true,
  "next_cursor": "trade_x9y8z7w6"
}
```

Pass `next_cursor` as the `before` parameter to fetch the next page. When `has_more` is `false`, no more results exist.

---

## 10. Idempotency

Prevent duplicate orders by including an `idempotency_key` in order placement requests.

```json
{
  "...order fields...",
  "idempotency_key": "order_20260425_001"
}
```

**Behavior:**

| Scenario | Response |
|---|---|
| First request with key | Order created normally |
| Duplicate request with same key + same params | Returns original order (no duplicate) |
| Duplicate request with same key + different params | `409 IDEMPOTENCY_CONFLICT` |
| Key reuse after 24 hours | Key expired — treated as new request |

**Key format:** Any string up to 128 characters. Recommended: `{purpose}_{date}_{sequence}`.

---

## 11. Code Examples

### TypeScript (SDK)

```typescript
import { RwaTokensClient, isST22, isCORECM } from '@rwa-tokens/sdk';

const client = new RwaTokensClient({ network: 'mainnet-beta', wallet });

// Module 1 — market buy on an ST22 mint
const order = await client.cedex.placeOrder({
  mint: st22Mint,
  side: 'buy',
  type: 'market',
  amount: 50_000_000_000n,
  slippageBps: 100,
});
console.log(`Filled: ${order.txSignature}`);

// Module 2 — fetch latest appraisal NAV
const appraisal = await client.appraisal.getCurrentAppraisal(realEstateMint);
console.log(`Current NAV: $${appraisal.attestedNavUsdc} (next reappraisal ${appraisal.nextReappraisalAt})`);

// Module 3 — fetch distribution history for the wallet
const distributions = await client.reserves.getDistributionHistory(corecmMint);
console.log(`Lifetime distributions: $${distributions.lifetimeTotalUsdc}`);
```

### Python

```python
import requests

BASE = "https://api.cedex.market/v1"
TOKEN = "eyJhbGciOiJFZDI1NTE5..."

# Get markets, filtered to Module 3 (CORECM)
markets = requests.get(f"{BASE}/markets?module=CORECM").json()

# Place order on an ST22 mint
order = requests.post(
    f"{BASE}/orders",
    headers={"Authorization": f"Bearer {TOKEN}"},
    json={
        "mint": "7xK9p2...",
        "side": "buy",
        "type": "market",
        "amount": 50000000000,
        "slippage_bps": 100,
        "idempotency_key": "py_order_001"
    }
).json()

print(f"Status: {order['status']}, Module: {order['module']}, TX: {order.get('tx_signature')}")

# Fetch reserve attestation for an M3 mint
reserve = requests.get(f"{BASE}/oracle/BzP7m2.../reserve").json()
print(f"Reserve: {reserve['reserve_volume_boe']} BOE ({reserve['reserve_category']})")
print(f"Quarters since attestation: {reserve['quarters_since_attestation']}")
```

### cURL

```bash
# Public: Get all markets, filtered to Module 2 (Real Estate)
curl -s "https://api.cedex.market/v1/markets?module=RealEstate" | jq

# Public: Get current appraisal for an M2 mint
curl -s "https://api.cedex.market/v1/oracle/9pL3q4.../appraisal" | jq

# Public: Get production report history for an M3 mint
curl -s "https://api.cedex.market/v1/oracle/BzP7m2.../production-reports?limit=8" | jq

# Authenticated: Place order
curl -X POST https://api.cedex.market/v1/orders \
  -H "Authorization: Bearer eyJhbGciOiJFZDI1NTE5..." \
  -H "Content-Type: application/json" \
  -d '{
    "mint": "7xK9p2...",
    "side": "buy",
    "type": "market",
    "amount": 50000000000,
    "slippage_bps": 100
  }' | jq

# Authenticated: Fetch M3 distribution history
curl -s https://api.cedex.market/v1/portfolio/distributions \
  -H "Authorization: Bearer eyJhbGciOiJFZDI1NTE5..." | jq

# Cancel order
curl -X DELETE https://api.cedex.market/v1/orders/ord_x1y2z3 \
  -H "Authorization: Bearer eyJhbGciOiJFZDI1NTE5..." | jq
```

### WebSocket (JavaScript)

```javascript
const ws = new WebSocket('wss://api.cedex.market/ws/v1');

ws.onopen = () => {
  // Subscribe to ST22 order book
  ws.send(JSON.stringify({
    action: 'subscribe',
    channel: 'orderbook',
    mint: '7xK9p2...'
  }));

  // Subscribe to ST22 trades
  ws.send(JSON.stringify({
    action: 'subscribe',
    channel: 'trades',
    mint: '7xK9p2...'
  }));

  // Subscribe to Module 2 appraisal updates
  ws.send(JSON.stringify({
    action: 'subscribe',
    channel: 'appraisal',
    mint: '9pL3q4...'
  }));

  // Subscribe to Module 3 distributions
  ws.send(JSON.stringify({
    action: 'subscribe',
    channel: 'distribution',
    mint: 'BzP7m2...'
  }));
};

ws.onmessage = (event) => {
  const msg = JSON.parse(event.data);

  if (msg.type === 'ping') {
    ws.send(JSON.stringify({ type: 'pong' }));
    return;
  }

  switch (msg.channel) {
    case 'orderbook':
      if (msg.type === 'snapshot') console.log('Book snapshot:', msg.bids.length, 'bids');
      if (msg.type === 'delta') console.log('Book delta:', msg.changes);
      break;
    case 'trades':
      console.log(`Trade: ${msg.side} ${msg.amount} @ $${msg.price} (${msg.module})`);
      break;
    case 'custody':
      if (msg.discrepancy_detected) console.error('CUSTODY DISCREPANCY');
      break;
    case 'appraisal':
      console.log(`NAV updated: $${msg.previous_nav_usdc} → $${msg.new_nav_usdc} (${msg.change_bps} bps)`);
      break;
    case 'reserve':
      console.log(`Reserve attestation: ${msg.reserve_volume_boe} BOE ${msg.reserve_category} by ${msg.engineer_name}`);
      break;
    case 'distribution':
      console.log(`Distribution: $${msg.distribution_amount_usdc} across ${msg.recipient_count} holders`);
      break;
  }
};
```

---

## 12. Changelog

### v1.0.0 (Q3 2026 mainnet target)

- Initial release — CEDEX mainnet launch
- Three-module support: ST22 (M1), Real Estate Tokens (M2), CORECM Tokens (M3)
- Public endpoints: markets (with module filter), orderbook, trades, OHLCV, oracle status, health
- Module-specific oracle endpoints: `common-b-auth` (M1), `appraisal` (M2), `reserve` (M3), `production-reports` (M3)
- Authenticated endpoints: orders (market + limit), portfolio (with module filter), portfolio distributions (M3), estimate
- WebSocket channels: orderbook, trades, custody, circuit_breaker, orders (private), appraisal (M2), reserve (M3), distribution (M3)
- Wallet signature authentication with Empire verification gate and per-module eligibility
- Pre-flight compliance verification (42 baseline controls + module-conditional checks)
- USDC stablecoin settlement under GENIUS Act
- Idempotency support for order placement
- Three rate limit tiers (standard, verified, institutional)

---

## Related Documentation

- [[SDK Reference V10](https://claude.ai/chat/SDK-Reference)](SDK-Reference) — TypeScript SDK wrapping this API
- [[Smart Contract Reference V10](https://claude.ai/chat/Smart-Contract-Reference)](Smart-Contract-Reference) — On-chain program documentation
- [[Security Model V10](https://claude.ai/chat/Security-Model)](Security-Model) — Threat model and error handling rationale
- [[Whitepaper V10](https://claude.ai/chat/Whitepaper-V10)](Whitepaper-V10) — Comprehensive Technical Whitepaper
  - [[Section 5 — AMM and CEDEX Architecture](https://claude.ai/chat/Whitepaper-V10#section-5)](Whitepaper-V10#section-5)
  - [[Section 13 — Module 1: ST22 Equity Issuer Operations](https://claude.ai/chat/Whitepaper-V10#section-13)](Whitepaper-V10#section-13)
  - [[Section 14 — Module 2: Real Estate Property Appraisal](https://claude.ai/chat/Whitepaper-V10#section-14)](Whitepaper-V10#section-14)
  - [[Section 15 — Module 3: CORECM Reserve Attestation](https://claude.ai/chat/Whitepaper-V10#section-15)](Whitepaper-V10#section-15)

---

*CEDEX API Reference · v1.0 · cedex.market · Q3 2026 mainnet target · Groovy Company, Inc.*