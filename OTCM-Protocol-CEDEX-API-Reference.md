# CEDEX API Reference

**Compliant Exchange for Digital Securities · REST + WebSocket · v1.0**

Complete API reference for cedex.market — the only trading venue preserving all 42 Transfer Hook security controls on every ST22 Digital Securities trade. Dual-layer architecture: centralized order matching (Web2 performance) with decentralized Solana settlement (Web3 finality).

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

### Amounts

All token amounts are in raw units (with decimals applied). For an ST22 token with 9 decimals, `1_000_000_000` = 1.0 token. SOL amounts are in lamports (`1_000_000_000` = 1.0 SOL).

### Performance

| Metric | Value |
|---|---|
| Pre-flight compliance | 2,000–3,000ms |
| On-chain execution | 400–600ms |
| Total order-to-settlement | 3–4 seconds |
| Block finality | ~13 seconds (32 confirmations) |
| Order book sync | 400ms (1 Solana block) |
| Compute units per swap | ~800,000 CU |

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
  "challenge": "CEDEX-AUTH-1711929600-a1b2c3d4",
  "expires_at": 1711929900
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
  "challenge": "CEDEX-AUTH-1711929600-a1b2c3d4",
  "signature": "base58-encoded-ed25519-signature"
}
```

**Response:**

```json
{
  "token": "eyJhbGciOiJFZDI1NTE5...",
  "expires_at": 1712016000,
  "wallet": "9aB2xY...",
  "empire_verified": true,
  "accredited": true,
  "jurisdiction": "US",
  "kyc_status": "verified",
  "kyc_expires": 1743465600
}
```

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
    "message": "Wallet not verified by Empire Stock Transfer. Complete KYC at portal.otcm.io"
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
X-RateLimit-Reset: 1711929660
```

Exceeding limits returns `429 Too Many Requests`:

```json
{
  "error": {
    "code": "RATE_LIMITED",
    "message": "Rate limit exceeded. Retry after 2025-04-01T00:01:00Z",
    "retry_after": 1711929660
  }
}
```

---

## 4. Public Endpoints

No authentication required. Read-only market data.

---

### `GET /markets`

List all active ST22 trading pairs.

**Response:**

```json
{
  "markets": [
    {
      "mint": "7xK9p2...",
      "symbol": "ACME-ST22",
      "issuer_name": "ACME Corporation",
      "issuer_cik": "0001234567",
      "decimals": 9,
      "price_sol": 0.0001153,
      "price_usd": 0.0184,
      "volume_24h_sol": 1250.5,
      "volume_24h_usd": 200080.0,
      "pool_depth_sol": 50000.0,
      "pool_depth_tokens": 433043000000000,
      "change_24h_pct": -2.14,
      "high_24h": 0.0001205,
      "low_24h": 0.0001098,
      "total_supply": 1000000000000000000,
      "circulating_supply": 200000000000000000,
      "custody_ratio": 1.0,
      "custody_verified": true,
      "hook_active": true,
      "controls_active": 42,
      "is_trading": true,
      "circuit_breaker_active": false,
      "listed_at": 1711929600
    }
  ],
  "count": 1,
  "timestamp": 1711930000
}
```

---

### `GET /markets/{mint}`

Get detailed market data for a single ST22 token.

**Path Parameters:**

| Parameter | Type | Description |
|---|---|---|
| `mint` | `string` | ST22 mint address (base58) |

**Response:** Same structure as single market object above, plus:

```json
{
  "...market fields...",
  "security_config": {
    "max_wallet_percent_bps": 499,
    "price_impact_max_bps": 200,
    "circuit_breaker_threshold_bps": 3000,
    "circuit_breaker_cooldown_secs": 86400,
    "holding_period_rule_144_secs": 15778800,
    "holding_period_reg_s_secs": 31536000
  },
  "custody": {
    "common_b_balance": 1000000000,
    "token_supply": 1000000000,
    "ratio": 1.0,
    "attestation_slot": 285000000,
    "ed25519_verified": true,
    "last_update_ms": 1711930000400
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

---

### `GET /markets/{mint}/orderbook`

Current order book.

**Query Parameters:**

| Parameter | Type | Default | Description |
|---|---|---|---|
| `depth` | `integer` | 20 | Number of levels per side (max 100) |

**Response:**

```json
{
  "mint": "7xK9p2...",
  "bids": [
    { "price": 0.0001150, "amount": 50000000000, "total": 50000000000 },
    { "price": 0.0001145, "amount": 30000000000, "total": 80000000000 },
    { "price": 0.0001140, "amount": 75000000000, "total": 155000000000 }
  ],
  "asks": [
    { "price": 0.0001155, "amount": 40000000000, "total": 40000000000 },
    { "price": 0.0001160, "amount": 25000000000, "total": 65000000000 },
    { "price": 0.0001165, "amount": 60000000000, "total": 125000000000 }
  ],
  "spread_bps": 4.3,
  "mid_price": 0.00011525,
  "timestamp": 1711930000
}
```

---

### `GET /markets/{mint}/trades`

Recent trades. Newest first.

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
      "side": "buy",
      "amount": 10000000000,
      "price": 0.0001153,
      "value_sol": 1.153,
      "fee_sol": 0.05765,
      "fee_breakdown": {
        "pool": 0.005074,
        "issuer": 0.02306,
        "staking": 0.017295,
        "protocol": 0.012221
      },
      "price_impact_bps": 12,
      "tx_signature": "5vGh7kJ...",
      "block_slot": 285000150,
      "timestamp": 1711929990
    }
  ],
  "has_more": true,
  "next_cursor": "trade_x9y8z7w6"
}
```

---

### `GET /markets/{mint}/ohlcv`

Candlestick / OHLCV data.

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
  "interval": "1h",
  "candles": [
    {
      "timestamp": 1711929600,
      "open": 0.0001140,
      "high": 0.0001165,
      "low": 0.0001098,
      "close": 0.0001153,
      "volume_tokens": 500000000000,
      "volume_sol": 57.65,
      "trade_count": 142
    }
  ],
  "count": 1
}
```

---

### `GET /oracle/{mint}/custody`

Current Empire Stock Transfer custody attestation.

**Response:**

```json
{
  "mint": "7xK9p2...",
  "common_b_balance": 1000000000,
  "token_supply": 1000000000,
  "ratio": 1.0,
  "attestation_slot": 285000200,
  "attestation_timestamp": 1711930080,
  "ed25519_verified": true,
  "empire_pubkey": "EmpK3y...",
  "discrepancy_detected": false,
  "slot_age": 0,
  "latency_ms": 145
}
```

---

### `GET /oracle/ofac/status`

OFAC oracle health.

**Response:**

```json
{
  "last_refresh": 1711929600,
  "next_refresh": 1711933200,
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
  "scored_at": 1711926000,
  "cache_expires": 1711947600,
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
    "edgar": "healthy"
  },
  "circuit_breaker_global": false,
  "mev_protection": "active",
  "timestamp": 1711930100
}
```

---

## 5. Authenticated Endpoints

All endpoints below require `Authorization: Bearer <token>` from a wallet that has completed Empire Stock Transfer KYC/KYB verification.

---

### `POST /orders`

Place a market or limit order. Every order goes through pre-flight compliance verification (2–3 seconds) before on-chain submission.

**Request:**

```json
{
  "mint": "7xK9p2...",
  "side": "buy",
  "type": "market",
  "amount": 50000000000,
  "slippage_bps": 100,
  "idempotency_key": "order_20260401_001"
}
```

**Request (limit order):**

```json
{
  "mint": "7xK9p2...",
  "side": "sell",
  "type": "limit",
  "amount": 100000000000,
  "limit_price": 0.0001200,
  "expiry": 1712016000,
  "idempotency_key": "order_20260401_002"
}
```

**Request Fields:**

| Field | Type | Required | Description |
|---|---|---|---|
| `mint` | `string` | Yes | ST22 mint address |
| `side` | `string` | Yes | `"buy"` or `"sell"` |
| `type` | `string` | Yes | `"market"` or `"limit"` |
| `amount` | `integer` | Yes | Token amount (raw, with decimals) |
| `limit_price` | `number` | Limit only | SOL per token |
| `slippage_bps` | `integer` | Market only | Max slippage (default 100 = 1%, max 500 = 5%) |
| `expiry` | `integer` | Limit only | Unix timestamp (default: 24h from now) |
| `idempotency_key` | `string` | Recommended | Prevents duplicate orders (see Section 10) |

**Response (market — filled):**

```json
{
  "order_id": "ord_x1y2z3",
  "status": "filled",
  "side": "buy",
  "type": "market",
  "amount_requested": 50000000000,
  "amount_filled": 50000000000,
  "effective_price": 0.0001155,
  "value_sol": 5.775,
  "fee": {
    "total_sol": 0.28875,
    "total_bps": 500,
    "pool_sol": 0.025410,
    "issuer_sol": 0.11550,
    "staking_sol": 0.086625,
    "protocol_sol": 0.061215
  },
  "price_impact_bps": 18,
  "compliance_check": "passed",
  "controls_executed": 42,
  "tx_signature": "5vGh7kJ...",
  "block_slot": 285000300,
  "settled_at": 1711930200,
  "created_at": 1711930197
}
```

**Response (limit — open):**

```json
{
  "order_id": "ord_a4b5c6",
  "status": "open",
  "side": "sell",
  "type": "limit",
  "amount_requested": 100000000000,
  "amount_filled": 0,
  "limit_price": 0.0001200,
  "expiry": 1712016000,
  "compliance_check": "passed",
  "created_at": 1711930210
}
```

**Compliance flow:**

```
1. CEDEX receives order
2. Pre-flight compliance (2-3s):
   ├─ Control 1:  Custody verification (Empire Ed25519)
   ├─ Controls 8-10: OFAC/SDN screening
   ├─ Control 11: AML risk scoring
   ├─ Controls 12-14: KYC/accreditation check
   ├─ Control 24: Holding period verification
   └─ Control 25: Price impact pre-check
3. If ANY pre-flight fails → return error immediately (no on-chain tx)
4. If pre-flight passes → submit to Solana
5. Token-2022 Transfer Hook executes all 42 controls on-chain
6. If on-chain hook passes → settlement + fee distribution
7. If on-chain hook fails → atomic revert (no fee charged)
```

---

### `GET /orders`

List orders for authenticated wallet.

**Query Parameters:**

| Parameter | Type | Default | Description |
|---|---|---|---|
| `status` | `string` | — | `open`, `filled`, `cancelled`, `expired`, `rejected` |
| `mint` | `string` | — | Filter by ST22 mint |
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
      "side": "sell",
      "type": "limit",
      "status": "open",
      "amount_requested": 100000000000,
      "amount_filled": 0,
      "limit_price": 0.0001200,
      "expiry": 1712016000,
      "created_at": 1711930210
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
  "cancelled_at": 1711930500
}
```

Returns `404` if order not found or not owned by authenticated wallet. Returns `409` if order already filled or expired.

---

### `GET /portfolio`

Current ST22 holdings with holding period status.

**Response:**

```json
{
  "wallet": "9aB2xY...",
  "positions": [
    {
      "mint": "7xK9p2...",
      "symbol": "ACME-ST22",
      "balance": 50000000000,
      "value_sol": 5.765,
      "value_usd": 922.40,
      "percent_of_supply": 0.50,
      "within_wallet_limit": true,
      "holding_period": {
        "purchase_timestamp": 1711929600,
        "jurisdiction": "US",
        "holding_period_secs": 15778800,
        "unlock_timestamp": 1727708400,
        "is_locked": true,
        "seconds_remaining": 15778200,
        "unlock_date": "2026-09-30T00:00:00Z",
        "rule": "Rule 144"
      },
      "custody": {
        "ratio": 1.0,
        "ed25519_verified": true,
        "last_attestation_ms": 1711930400
      }
    }
  ],
  "total_positions": 1,
  "total_value_sol": 5.765,
  "locked_positions": 1,
  "tradeable_positions": 0
}
```

---

### `POST /estimate`

Estimate swap output without executing. No on-chain transaction, no fee charged.

**Request:**

```json
{
  "mint": "7xK9p2...",
  "side": "buy",
  "input_amount": 10000000000
}
```

**Response:**

```json
{
  "mint": "7xK9p2...",
  "side": "buy",
  "input_amount": 10000000000,
  "output_amount": 86758000000,
  "effective_price": 0.00011527,
  "price_impact_bps": 95,
  "would_trigger_circuit_breaker": false,
  "fee": {
    "total_lamports": 500000000,
    "total_bps": 500,
    "pool_lamports": 44000000,
    "issuer_lamports": 200000000,
    "staking_lamports": 150000000,
    "protocol_lamports": 106000000
  },
  "pool_state": {
    "sol_reserve": 100000000000000,
    "token_reserve": 1000000000000000000,
    "k": "100000000000000000000000000000000"
  },
  "timestamp": 1711930300
}
```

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
{ "type": "ping", "timestamp": 1711930400 }
```

```json
{ "type": "pong" }
```

---

### Channel: `orderbook`

Real-time order book updates. Snapshot on subscribe, then incremental deltas.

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
  "bids": [
    { "price": 0.0001150, "amount": 50000000000 },
    { "price": 0.0001145, "amount": 30000000000 }
  ],
  "asks": [
    { "price": 0.0001155, "amount": 40000000000 },
    { "price": 0.0001160, "amount": 25000000000 }
  ],
  "sequence": 100001,
  "timestamp": 1711930400
}
```

**Delta (incremental updates):**

```json
{
  "type": "delta",
  "channel": "orderbook",
  "mint": "7xK9p2...",
  "changes": [
    { "side": "bid", "price": 0.0001150, "amount": 45000000000 },
    { "side": "ask", "price": 0.0001155, "amount": 0 }
  ],
  "sequence": 100002,
  "timestamp": 1711930400
}
```

`amount: 0` = level removed. Apply deltas sequentially by `sequence`. If a sequence gap is detected, re-subscribe for a fresh snapshot.

---

### Channel: `trades`

Real-time trade feed.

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
  "id": "trade_a1b2c3d4",
  "side": "buy",
  "amount": 10000000000,
  "price": 0.0001153,
  "value_sol": 1.153,
  "price_impact_bps": 12,
  "tx_signature": "5vGh7kJ...",
  "timestamp": 1711930410
}
```

---

### Channel: `custody`

Real-time Empire custody attestation updates (~400ms per Solana block).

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
  "common_b_balance": 1000000000,
  "token_supply": 1000000000,
  "ratio": 1.0,
  "attestation_slot": 285000400,
  "ed25519_verified": true,
  "discrepancy_detected": false,
  "timestamp": 1711930410
}
```

If `discrepancy_detected: true` — all transfers halted on this mint by Transfer Hook Control 1.

---

### Channel: `circuit_breaker`

Circuit breaker activation/deactivation events.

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
  "event": "triggered",
  "breaker_type": "price_halt",
  "trigger_value": 1250,
  "threshold": 1000,
  "cooldown_secs": 900,
  "resume_at": 1711931310,
  "timestamp": 1711930410
}
```

**Breaker types:** `price_halt` (>10% in 5 min), `price_impact` (>2% single trade), `volume_halt` (>30% daily sell), `oracle_failure` (custody/OFAC stale).

---

### Channel: `orders` (Authenticated)

Private channel — requires authenticated WebSocket connection. Real-time updates for the authenticated wallet's orders.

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
  "status": "filled",
  "amount_filled": 50000000000,
  "effective_price": 0.0001155,
  "tx_signature": "5vGh7kJ...",
  "timestamp": 1711930420
}
```

---

## 7. Compliance Pre-Flight

Every order runs through pre-flight compliance verification before on-chain submission. This saves the user gas fees on trades that would fail the Transfer Hook.

### Pre-Flight Sequence

| Step | Hook | Source | Latency | Failure |
|---|---|---|---|---|
| 1 | Custody Verification (Control 1) | Empire Ed25519 oracle | 100–150ms | Error 6001/6002 |
| 2 | OFAC Screening (Controls 8–10) | OFAC SDN oracle | 200–500ms | Error 6003–6005 |
| 3 | AML Risk (Control 11) | Chainalysis + TRM Labs | 300–400ms | Error 6006 |
| 4 | KYC/Accreditation (Controls 12–14) | Empire registry | 50–100ms | Error 6002/6003 |
| 5 | Holding Period (Control 24) | On-chain HoldingPeriodAccount | <10ms | Error 6024 |
| 6 | Price Impact (Control 25) | TWAP oracle | 50–100ms | Error 6021 |

**Total pre-flight:** 2,000–3,000ms

If pre-flight fails, the API returns the specific error code immediately — no on-chain transaction submitted, no gas fee charged. The user can see exactly which control would reject their trade and why.

### Pre-Flight Response (Failure)

```json
{
  "order_id": null,
  "status": "rejected",
  "compliance_check": "failed",
  "failed_control": {
    "control_id": "HP-24",
    "code": 6024,
    "name": "TokensLocked",
    "message": "Tokens locked — Rule 144 (6mo) not elapsed",
    "details": {
      "mint": "7xK9p2...",
      "beneficiary": "9aB2xY...",
      "purchase_timestamp": 1711929600,
      "unlock_timestamp": 1727708400,
      "seconds_remaining": 15778200,
      "jurisdiction": "US",
      "rule": "Rule 144"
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
| `403` | Forbidden | Empire verification required or wallet blacklisted |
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
    "recoverable": true,
    "details": {
      "mint": "7xK9p2...",
      "beneficiary": "9aB2xY...",
      "purchase_timestamp": 1711929600,
      "unlock_timestamp": 1727708400,
      "seconds_remaining": 15778200,
      "jurisdiction": "US",
      "rule": "Rule 144"
    }
  },
  "request_id": "req_m7n8o9"
}
```

### Transfer Hook Error Codes (6001–6042)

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

### CEDEX Application Error Codes

| Code | Name | HTTP | Description |
|---|---|---|---|
| `INVALID_MINT` | Invalid Mint | 400 | Mint address not a valid ST22 token |
| `INVALID_SIDE` | Invalid Side | 400 | Must be "buy" or "sell" |
| `INVALID_AMOUNT` | Invalid Amount | 400 | Amount must be > 0 |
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
  "idempotency_key": "order_20260401_001"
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
import { OtcmClient } from '@otcm-protocol/sdk';

const client = new OtcmClient({ network: 'mainnet-beta', wallet });

// Market buy
const order = await client.cedex.placeOrder({
  mint: mintAddress,
  side: 'buy',
  type: 'market',
  amount: 50_000_000_000n,
  slippageBps: 100,
});
console.log(`Filled: ${order.txSignature}`);
```

### Python

```python
import requests

BASE = "https://api.cedex.market/v1"
TOKEN = "eyJhbGciOiJFZDI1NTE5..."

# Get markets
markets = requests.get(f"{BASE}/markets").json()

# Place order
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

print(f"Status: {order['status']}, TX: {order.get('tx_signature')}")
```

### cURL

```bash
# Public: Get order book
curl -s https://api.cedex.market/v1/markets/7xK9p2.../orderbook?depth=10 | jq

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

# Cancel order
curl -X DELETE https://api.cedex.market/v1/orders/ord_x1y2z3 \
  -H "Authorization: Bearer eyJhbGciOiJFZDI1NTE5..." | jq
```

### WebSocket (JavaScript)

```javascript
const ws = new WebSocket('wss://api.cedex.market/ws/v1');

ws.onopen = () => {
  // Subscribe to order book
  ws.send(JSON.stringify({
    action: 'subscribe',
    channel: 'orderbook',
    mint: '7xK9p2...'
  }));

  // Subscribe to trades
  ws.send(JSON.stringify({
    action: 'subscribe',
    channel: 'trades',
    mint: '7xK9p2...'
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
      console.log(`Trade: ${msg.side} ${msg.amount} @ ${msg.price}`);
      break;
    case 'custody':
      if (msg.discrepancy_detected) console.error('CUSTODY DISCREPANCY');
      break;
  }
};
```

---

## 12. Changelog

### v1.0.0 (Q3 2026)

- Initial release — CEDEX mainnet launch
- Public endpoints: markets, orderbook, trades, OHLCV, oracle status, health
- Authenticated endpoints: orders (market + limit), portfolio, estimate
- WebSocket channels: orderbook, trades, custody, circuit_breaker, orders (private)
- Wallet signature authentication with Empire verification gate
- Pre-flight compliance verification (42 controls)
- Idempotency support for order placement
- Three rate limit tiers (standard, verified, institutional)

---

## Related Documentation

- [SDK Reference](SDK-Reference) — TypeScript SDK wrapping this API
- [Smart Contract Reference](Smart-Contract-Reference) — On-chain program documentation
- [Security Model](Security-Model) — Threat model and error handling rationale
- [Whitepaper V8 Section 5](Whitepaper-V8) — AMM math and CEDEX architecture

---

*CEDEX API Reference · v1.0 · cedex.market · Q3 2026*
