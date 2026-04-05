# SDK v1.0.x Release

**@otcm-protocol/sdk — TypeScript SDK for ST22 Digital Securities**

| Field | Value |
|-------|-------|
| Issue type | Milestone |
| Phase | Genesis |
| Track | Technical |
| Urgency | Required |
| Status | Backlog |
| Layer | SDK/API |
| Gate | None |
| Start date | 2026-05-01 |
| End date | 2026-08-15 |

---

## Description

`@otcm-protocol/sdk` v1.0.x published to npm. Complete TypeScript SDK wrapping all five on-chain programs and the CEDEX API v1.0.0. Transfer Hook queries (mint verification, holding period status, custody attestation), CEDEX trading (order placement/cancellation, portfolio), oracle monitoring, WebSocket subscriptions, PDA derivation utilities, and error handling with recovery actions mapped to errors 6001–6042. Node.js 20 LTS. Developed in tandem with CEDEX API v1.0.0 — the SDK is the primary integration surface for developers, institutional trading desks, and the OTCM wallet application.

---

## Labels

| Label | Hex | Category |
|-------|-----|----------|
| `phase:genesis` | `#0E1829` | Phase |
| `track:technical` | `#0C447C` | Track |
| `urgency:required` | `#BA7517` | Urgency |
| `layer:sdk-api` | `#185FA5` | Layer |

---

## Package specification

| Property | Value |
|----------|-------|
| Package name | `@otcm-protocol/sdk` |
| Version | 1.0.x |
| Language | TypeScript |
| Runtime | Node.js 20 LTS |
| TypeScript | 5.0+ |
| Registry | npm |
| License | Proprietary |

### Peer dependencies

```json
{
  "@solana/web3.js": "^1.95.0",
  "@solana/spl-token": "^0.4.0",
  "@coral-xyz/anchor": "^0.30.0"
}
```

### Configuration

```typescript
import { OtcmClient, OtcmConfig } from '@otcm-protocol/sdk';

const config: OtcmConfig = {
  network: 'mainnet-beta',
  rpcEndpoint: 'https://mainnet.helius-rpc.com/?api-key=YOUR_KEY',
  commitment: 'confirmed',
  preflight: true,
  maxRetries: 3,
  timeoutMs: 30_000,
  priorityFee: 'auto',
  jitoEnabled: true,
};

const client = new OtcmClient(config);
```

---

## SDK modules

### Transfer Hook operations

| Method | Description |
|--------|-------------|
| `client.hooks.verify(mint)` | Confirm Transfer Hook is attached to mint, return program ID and control count |
| `client.hooks.getSecurityConfig(mint)` | Read SecurityConfig PDA — all 42 control parameters for the mint |
| `client.hooks.simulateTransfer(mint, from, to, amount)` | Dry-run transfer through all 42 controls — returns pass/fail per control without submitting |
| `client.hooks.getControlStatus(mint)` | Real-time status of all 42 controls — active, circuit breaker state, governance overrides |

### Custody oracle

| Method | Description |
|--------|-------------|
| `client.custody.getAttestation(mint)` | Current Empire Ed25519 attestation — Common B balance, tokens outstanding, ratio, signature validity |
| `client.custody.getHistory(mint, limit)` | Historical attestation records (paginated) |
| `client.custody.subscribe(mint, callback)` | WebSocket subscription — fires on every attestation update (~400ms) |

### Holding period

| Method | Description |
|--------|-------------|
| `client.holding.getStatus(mint, wallet)` | Holding period for specific investor-mint pair — jurisdiction, purchase timestamp, unlock date, seconds remaining |
| `client.holding.getBatch(wallet, mints[])` | Batch query across multiple mints for one wallet |
| `client.holding.isUnlocked(mint, wallet)` | Boolean — can this wallet transfer these tokens right now |

### CEDEX trading

| Method | Description |
|--------|-------------|
| `client.cedex.estimate(mint, side, amount)` | Pre-flight swap estimate — expected output, price impact, compliance pre-check |
| `client.cedex.placeOrder(mint, side, amount, type, options)` | Place market or limit order — returns order ID, requires Empire verification |
| `client.cedex.cancelOrder(orderId)` | Cancel open limit order |
| `client.cedex.getOrderHistory(options)` | Order history with fill status, timestamps, fee breakdown |

### Portfolio management

| Method | Description |
|--------|-------------|
| `client.portfolio.getBalances(wallet)` | All ST22 token balances for a wallet with current values |
| `client.portfolio.getPositions(wallet)` | Extended position data — holding period status, unlock dates, unrealized P&L |

### Market data

| Method | Description |
|--------|-------------|
| `client.markets.list()` | All active ST22 trading pairs with 24h stats |
| `client.markets.getOrderbook(mint)` | Current order book depth |
| `client.markets.getTrades(mint, options)` | Recent trade history (paginated) |
| `client.markets.getOHLCV(mint, interval)` | Candlestick data (1m, 5m, 15m, 1h, 4h, 1d) |
| `client.markets.getHealth()` | System health — oracle status, RPC latency, circuit breaker state |

### WebSocket subscriptions

| Method | Auth | Description |
|--------|------|-------------|
| `client.ws.subscribe('orderbook', mint, callback)` | No | Real-time order book updates |
| `client.ws.subscribe('trades', mint, callback)` | No | Trade execution feed |
| `client.ws.subscribe('custody', mint, callback)` | No | Custody attestation updates (~400ms) |
| `client.ws.subscribe('circuit_breaker', callback)` | No | Circuit breaker state changes |
| `client.ws.subscribe('orders', callback)` | Yes | Private order fills and status changes |
| `client.ws.subscribe('portfolio', callback)` | Yes | Private balance and holding period updates |

### Error handling

| Error range | Category | SDK behavior |
|-------------|----------|-------------|
| 6001–6004 | Custody verification | `CustodyError` — includes attestation details, staleness duration |
| 6005–6010 | Investor compliance | `ComplianceError` — includes which verification failed (KYC, OFAC, AML, accreditation) |
| 6011–6018 | Transfer restrictions | `TransferRestrictionError` — includes current value, limit, and how much exceeds |
| 6019–6023 | Governance validation | `GovernanceError` — includes timelock expiry, parameter bounds |
| 6024 | Holding period | `HoldingPeriodError` — includes jurisdiction, unlock timestamp, seconds remaining |
| 6025–6035 | Market integrity | `MarketIntegrityError` — includes circuit breaker state, trigger details |
| 6036–6042 | Audit and emergency | `EmergencyError` — includes freeze authority, regulatory context |

```typescript
import { OtcmError, HoldingPeriodError } from '@otcm-protocol/sdk';

try {
  await client.cedex.placeOrder(mint, 'sell', amount, 'market');
} catch (err) {
  if (err instanceof HoldingPeriodError) {
    console.log(`Tokens locked until ${err.unlockDate}`);
    console.log(`Jurisdiction: ${err.jurisdiction}`);  // "REG_D" or "REG_S"
    console.log(`Days remaining: ${err.daysRemaining}`);
  }
}
```

### PDA utilities

| Method | Description |
|--------|-------------|
| `client.pda.securityConfig(mint)` | Derive SecurityConfig PDA for a mint |
| `client.pda.holdingPeriod(mint, wallet)` | Derive HoldingPeriodAccount PDA for investor-mint pair |
| `client.pda.custodyOracle(mint)` | Derive CustodyOracle PDA for a mint |
| `client.pda.pool()` | Derive Global Pool PDA |

### Anchor IDL access

```typescript
import { IDL } from '@otcm-protocol/sdk';

const hookIdl = IDL.transferHook;
const ammIdl = IDL.amm;
const poolIdl = IDL.liquidityPool;
const govIdl = IDL.governance;
const oracleIdl = IDL.oracleAggregator;
```

---

## Acceptance criteria

- [ ] Package published to npm as `@otcm-protocol/sdk` v1.0.x
- [ ] All Transfer Hook operations functional — verify, getSecurityConfig, simulateTransfer, getControlStatus
- [ ] Custody oracle queries returning correct Empire attestation data
- [ ] Holding period queries accurate to on-chain state — jurisdiction, unlock date, seconds remaining
- [ ] CEDEX trading methods functional — estimate, placeOrder, cancelOrder, getOrderHistory
- [ ] Portfolio methods returning correct balances and position data
- [ ] Market data methods wrapping all 7 public CEDEX API endpoints
- [ ] WebSocket subscriptions stable — auto-reconnect with exponential backoff, ping/pong handling
- [ ] Error handling mapping all 42 error codes (6001–6042) to typed error classes with recovery guidance
- [ ] PDA derivation utilities matching on-chain seeds exactly
- [ ] Anchor IDL exports for all five programs
- [ ] TypeScript types for all account schemas, instruction parameters, and API responses
- [ ] Node.js 20 LTS tested — all unit and integration tests passing
- [ ] Rate limiting built-in — 100 req/sec, 50 sendTx/sec defaults
- [ ] Jito Block Engine integration for MEV-protected transaction submission
- [ ] README with installation, quick start, and code examples
- [ ] API documentation generated from TypeDoc comments

---

## Dependencies

| Relationship | Item | Why |
|-------------|------|-----|
| Blocked by | #4 CEDEX Core v1.0 | SDK wraps on-chain programs — needs stable instruction interfaces and Anchor IDL |
| Parallel with | #5 CEDEX API v1.0.0 | SDK wraps the API — developed in tandem, same start/end dates |
| Feeds into | #7 Public testnet (G4) | Testers use the SDK to interact with the platform |
| Feeds into | #8 Public mainnet (G6) | Developers and institutional desks integrate through the SDK |

---

## Timeline

```
May 1            ← Development starts (parallel with CEDEX API v1.0.0)
                    Build against V8 spec + Anchor IDL definitions
                    Localnet mocks sufficient for initial development
June 30          ← Core code freeze — switch to integration testing against final bytecode
July–August      ← Integration testing against audited programs on devnet
August 15        ← SDK v1.0.x published to npm — tested, documented, production-ready
August 23        ← Tester guide references SDK installation and usage
August 30        ← G4: 500–1,000 testers using the SDK
September 1      ← G6: SDK serving production integrators
```

---

## Comment

> **@frankyglesias** — April 4, 2026
>
> Not yet started. The SDK is the #1 document and tool any developer reaches for — no SDK means no integrators, no institutional trading desk connections, no third-party portfolio tools. This is why it's Required even without a gate dependency — the platform technically launches without it, but nobody can use it.
>
> The SDK Reference wiki page (16 sections, fully specified) is the authoritative spec for this implementation. Every method signature, every error class, every configuration option is already documented. Development is implementation, not design.
>
> Developed in tandem with CEDEX API v1.0.0 (#5) — same start date (May 1), same end date (August 15), same dependency on Core v1.0 code freeze (June 30). The SDK is the API's TypeScript skin. They ship together or not at all.

---

*OTCM Protocol — Platform Roadmap — Genesis Phase — Item Card*
