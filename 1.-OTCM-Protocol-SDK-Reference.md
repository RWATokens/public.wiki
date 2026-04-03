# OTCM Protocol SDK Reference

**@otcm-protocol/sdk · TypeScript · v1.0.0**

Complete TypeScript SDK for interacting with the OTCM Protocol nine-layer infrastructure — ST22 Digital Securities token operations, Transfer Hook verification, custody oracle queries, CEDEX trading, and real-time data subscriptions.

---

## Table of Contents

1. Installation
2. Configuration
3. Client Initialization
4. Core Types
5. Transfer Hook Operations
6. Custody Oracle
7. Holding Period
8. CEDEX Trading
9. Portfolio Management
10. Market Data
11. WebSocket Subscriptions
12. Error Handling
13. Utilities
14. Security Best Practices
15. Network Configuration
16. Examples

---

## 1. Installation

```bash
# npm
npm install @otcm-protocol/sdk

# yarn
yarn add @otcm-protocol/sdk

# pnpm
pnpm add @otcm-protocol/sdk
```

### Peer Dependencies

```json
{
  "@solana/web3.js": "^1.95.0",
  "@solana/spl-token": "^0.4.0",
  "@coral-xyz/anchor": "^0.30.0"
}
```

### Requirements

| Requirement | Version |
|---|---|
| Node.js | 20 LTS+ |
| TypeScript | 5.0+ |
| Solana CLI | 1.18+ (for local development) |

---

## 2. Configuration

```typescript
import { OtcmConfig } from '@otcm-protocol/sdk';

const config: OtcmConfig = {
  // Required
  network: 'mainnet-beta',           // 'mainnet-beta' | 'devnet' | 'localnet'

  // Optional — defaults shown
  rpcEndpoint: undefined,            // Custom RPC (default: Helius cluster)
  wsEndpoint: undefined,             // Custom WebSocket endpoint
  commitment: 'confirmed',           // 'processed' | 'confirmed' | 'finalized'
  preflight: true,                   // Simulate transactions before sending
  maxRetries: 3,                     // Retry count with exponential backoff
  timeoutMs: 30_000,                 // Request timeout
  priorityFee: 'auto',              // 'auto' | 'none' | number (microlamports)
  jitoEnabled: true,                 // Use Jito Block Engine for MEV protection
};
```

### Environment Variables

```bash
# .env
OTCM_NETWORK=mainnet-beta
OTCM_RPC_ENDPOINT=https://mainnet.helius-rpc.com/?api-key=YOUR_KEY
OTCM_WS_ENDPOINT=wss://mainnet.helius-rpc.com/?api-key=YOUR_KEY
OTCM_JITO_ENABLED=true
```

---

## 3. Client Initialization

```typescript
import { OtcmClient } from '@otcm-protocol/sdk';
import { Keypair, Connection } from '@solana/web3.js';

// Basic initialization (uses environment variables)
const client = new OtcmClient({ network: 'mainnet-beta' });

// With custom RPC
const client = new OtcmClient({
  network: 'mainnet-beta',
  rpcEndpoint: 'https://mainnet.helius-rpc.com/?api-key=YOUR_KEY',
});

// With wallet for signing (trading operations)
const wallet = Keypair.fromSecretKey(/* ... */);
const client = new OtcmClient({
  network: 'mainnet-beta',
  wallet,
});

// With existing Connection object
const connection = new Connection('https://mainnet.helius-rpc.com/?api-key=YOUR_KEY');
const client = OtcmClient.fromConnection(connection);
```

### Client Properties

```typescript
class OtcmClient {
  readonly connection: Connection;
  readonly network: Network;
  readonly programIds: ProgramIds;

  // Sub-clients for specific operations
  readonly hooks: TransferHookClient;
  readonly custody: CustodyOracleClient;
  readonly holdingPeriod: HoldingPeriodClient;
  readonly cedex: CedexClient;
  readonly portfolio: PortfolioClient;
  readonly markets: MarketDataClient;
  readonly ws: WebSocketClient;
}
```

### Program IDs

```typescript
interface ProgramIds {
  transferHook:    PublicKey;  // OTCM Transfer Hook program
  amm:            PublicKey;  // Custom CPMM AMM
  liquidityPool:  PublicKey;  // Global Unified CEDEX Liquidity Pool
  governance:     PublicKey;  // Protocol governance
  oracleAggregator: PublicKey; // Oracle aggregation program
  token2022:      PublicKey;  // SPL Token-2022 program
}

// Mainnet program IDs
const MAINNET_PROGRAMS: ProgramIds = {
  transferHook:    new PublicKey('OTCMhook...'),
  amm:            new PublicKey('OTCMamm...'),
  liquidityPool:  new PublicKey('OTCMpool...'),
  governance:     new PublicKey('OTCMgov...'),
  oracleAggregator: new PublicKey('OTCMorac...'),
  token2022:      new PublicKey('TokenzQdBNbLqP5VEhdkAS6EPFLC1PHnBqCXEpPxuEb'),
};
```

---

## 4. Core Types

### Token Types

```typescript
/** ST22 mint information */
interface ST22Mint {
  address:          PublicKey;
  symbol:           string;
  name:             string;
  decimals:         number;
  supply:           bigint;
  issuer:           PublicKey;      // Issuer authority
  transferHook:     PublicKey;      // OTCM Transfer Hook program ID
  hookAttached:     boolean;        // true (always — irreversible)
  metadata: {
    issuerName:     string;
    cusip:          string | null;
    commonBAuth:    string;         // Common B authorization reference
    classification: 'Category5_DigitalSecurity';
  };
}

/** Transfer Hook verification result */
interface TransferHookStatus {
  mint:              PublicKey;
  hookProgramId:     PublicKey;
  controlsActive:    42;            // Always 42
  bypassPossible:    false;         // Always false
  securityConfig:    SecurityConfig;
  isValid:           boolean;
}

/** Jurisdiction for holding period */
type Jurisdiction = 'US' | 'NonUS';

/** Order side */
type OrderSide = 'buy' | 'sell';

/** Order type */
type OrderType = 'market' | 'limit';

/** Order status */
type OrderStatus = 'open' | 'filled' | 'partially_filled' | 'cancelled' | 'expired';
```

### Account Types

```typescript
/** SecurityConfig PDA — one per ST22 mint */
interface SecurityConfig {
  mint:                      PublicKey;
  authority:                 PublicKey;  // 5-of-9 multi-sig
  version:                   number;    // Schema version (8)
  maxWalletPercent:          number;    // 499 = 4.99% (bps)
  maxSingleTransferPercent:  number;
  circuitBreakerThreshold:   number;    // 3000 = 30% (bps)
  circuitBreakerCooldown:    number;    // Seconds (86400)
  circuitBreakerTriggered:   boolean;
  circuitBreakerTriggeredAt: number | null;
  priceImpactMaxBps:         number;    // 200 = 2%
  referencePrice:            bigint;    // TWAP baseline (lamports)
  twapWindowSecs:            number;    // 1800 = 30 min
  twapMinObservations:       number;    // 60 (immutable)
  holdingPeriodConfig:       HoldingPeriodConfig;
  volumeTracker:             VolumeTracker;
  isPaused:                  boolean;
  bump:                      number;
}

/** Holding period configuration */
interface HoldingPeriodConfig {
  enabled:      boolean;
  rule144Secs:  number;  // 15_778_800 (6 months)
  regSSecs:     number;  // 31_536_000 (12 months)
}

/** Custody oracle state */
interface CustodyOracleState {
  mint:                  PublicKey;
  commonBBalance:        bigint;    // Empire-custodied Common B shares
  tokenSupply:           bigint;    // On-chain circulating supply
  ratio:                 number;    // Must be exactly 1.0
  attestationSlot:       bigint;
  attestationTimestamp:  number;
  empirePubkey:          PublicKey;
  ed25519Verified:       boolean;
  discrepancyDetected:   boolean;
}

/** Holding period account — one per investor-mint pair */
interface HoldingPeriodAccount {
  beneficiary:        PublicKey;
  mint:               PublicKey;
  purchaseTimestamp:   number;     // Unix seconds
  jurisdiction:        Jurisdiction;
  holdingPeriodSecs:   number;
  isLocked:            boolean;
  unlockTimestamp:      number;    // Computed: purchaseTimestamp + holdingPeriodSecs
  secondsRemaining:    number;    // Computed: max(0, unlockTimestamp - now)
}
```

---

## 5. Transfer Hook Operations

### Verify Transfer Hook

Confirm an ST22 mint has the OTCM Transfer Hook permanently attached.

```typescript
const status = await client.hooks.verify(mintAddress);

console.log(status.hookProgramId.toBase58());  // OTCM hook program
console.log(status.controlsActive);             // 42
console.log(status.bypassPossible);             // false
console.log(status.isValid);                    // true
```

### Get SecurityConfig

Read the full security configuration for an ST22 mint.

```typescript
const config = await client.hooks.getSecurityConfig(mintAddress);

console.log(config.maxWalletPercent);            // 499 (4.99%)
console.log(config.priceImpactMaxBps);           // 200 (2%)
console.log(config.circuitBreakerTriggered);     // false
console.log(config.holdingPeriodConfig.enabled);  // true
console.log(config.isPaused);                    // false
```

### Simulate Transfer

Dry-run a transfer against all 42 controls without submitting on-chain. Returns which controls would pass/fail.

```typescript
const simulation = await client.hooks.simulateTransfer({
  mint:        mintAddress,
  source:      senderWallet,
  destination: receiverWallet,
  amount:      1_000_000n,  // bigint — raw token amount (with decimals)
});

console.log(simulation.wouldSucceed);   // boolean
console.log(simulation.controlResults); // Map<ControlId, ControlResult>

// Check specific control
const control24 = simulation.controlResults.get('HP-24');
console.log(control24.passed);   // false
console.log(control24.error);    // 'TokensLocked'
console.log(control24.code);     // 6024
console.log(control24.details);  // { secondsRemaining: 1572300, jurisdiction: 'US' }
```

**`ControlResult` type:**

```typescript
interface ControlResult {
  controlId:   string;     // 'CV-01', 'HP-24', 'GA-42', etc.
  category:    string;     // 'Custody', 'HoldingPeriod', 'Governance', etc.
  passed:      boolean;
  error:       string | null;
  code:        number | null;
  details:     Record<string, unknown> | null;
  latencyMs:   number;
}
```

### Check Wallet Eligibility

Verify if a wallet can receive ST22 tokens (passes investor verification controls 7–14).

```typescript
const eligibility = await client.hooks.checkWalletEligibility({
  mint:   mintAddress,
  wallet: receiverWallet,
});

console.log(eligibility.eligible);        // boolean
console.log(eligibility.kycVerified);     // boolean
console.log(eligibility.accredited);      // boolean
console.log(eligibility.ofacClear);       // boolean
console.log(eligibility.amlScore);        // number (0-100)
console.log(eligibility.amlDisposition);  // 'approve' | 'review' | 'reject'
console.log(eligibility.walletPercent);   // number — current holdings as % of supply
console.log(eligibility.withinLimit);     // boolean — under 4.99%
```

---

## 6. Custody Oracle

### Get Custody Attestation

Read the current Empire Stock Transfer Ed25519-signed custody attestation.

```typescript
const custody = await client.custody.getAttestation(mintAddress);

console.log(custody.commonBBalance);       // 1_000_000_000n (Empire-custodied)
console.log(custody.tokenSupply);          // 1_000_000_000n (on-chain supply)
console.log(custody.ratio);                // 1.0 (must be exactly 1:1)
console.log(custody.ed25519Verified);      // true
console.log(custody.discrepancyDetected);  // false
console.log(custody.attestationSlot);      // 285_000_000n
console.log(custody.attestationTimestamp); // 1711929600
```

### Verify Ed25519 Signature

Independently verify the Empire attestation signature.

```typescript
const verified = await client.custody.verifySignature(mintAddress);

console.log(verified.valid);          // boolean
console.log(verified.empirePubkey);   // PublicKey
console.log(verified.payload);        // CustodyAttestationPayload
console.log(verified.signature);      // Uint8Array (64 bytes)
```

### Watch Custody (Real-Time)

Subscribe to custody attestation updates (~400ms per block).

```typescript
const unsubscribe = client.custody.watch(mintAddress, (attestation) => {
  console.log(`Slot ${attestation.attestationSlot}: ratio=${attestation.ratio}`);

  if (attestation.discrepancyDetected) {
    console.error('CUSTODY DISCREPANCY — Error 6001');
    // All transfers halted on this mint
  }
});

// Stop watching
unsubscribe();
```

---

## 7. Holding Period

### Get Holding Period Status

Check an investor's holding period status for a specific ST22 mint.

```typescript
const holding = await client.holdingPeriod.getStatus({
  mint:        mintAddress,
  beneficiary: investorWallet,
});

console.log(holding.jurisdiction);       // 'US' | 'NonUS'
console.log(holding.holdingPeriodSecs);  // 15_778_800 (US) or 31_536_000 (non-US)
console.log(holding.purchaseTimestamp);  // 1711929600
console.log(holding.unlockTimestamp);    // 1727708400
console.log(holding.isLocked);          // true
console.log(holding.secondsRemaining);  // 1572300

// Human-readable unlock date
console.log(holding.unlockDate);        // Date object
console.log(holding.unlockDateISO);     // '2026-09-30T00:00:00Z'
```

### Batch Holding Period Query

Check holding status across multiple mints for a single wallet.

```typescript
const statuses = await client.holdingPeriod.getBatch({
  beneficiary: investorWallet,
  mints: [mintA, mintB, mintC],
});

for (const status of statuses) {
  console.log(`${status.mint}: locked=${status.isLocked}, remaining=${status.secondsRemaining}s`);
}
```

### PDA Derivation

Derive the HoldingPeriodAccount PDA address for a given mint-investor pair.

```typescript
const [holdingPda, bump] = client.holdingPeriod.derivePDA(mintAddress, investorWallet);
// Seeds: [b"holding-period", mint, beneficiary]
```

---

## 8. CEDEX Trading

All CEDEX trading operations require an authenticated wallet that has passed Empire Stock Transfer KYC/KYB verification.

### Place Order

```typescript
// Market buy
const marketOrder = await client.cedex.placeOrder({
  mint:         mintAddress,
  side:         'buy',
  type:         'market',
  amount:       50_000_000n,      // ST22 token amount (with decimals)
  slippageBps:  100,              // 1% max slippage
});

console.log(marketOrder.orderId);
console.log(marketOrder.status);            // 'filled'
console.log(marketOrder.executedAmount);    // bigint
console.log(marketOrder.executedPrice);     // number (SOL per token)
console.log(marketOrder.txSignature);       // Solana transaction signature
console.log(marketOrder.complianceCheck);   // 'passed'
console.log(marketOrder.controlsExecuted);  // 42

// Limit sell
const limitOrder = await client.cedex.placeOrder({
  mint:         mintAddress,
  side:         'sell',
  type:         'limit',
  amount:       100_000_000n,
  limitPrice:   0.0001153,        // SOL per token
  expiry:       Math.floor(Date.now() / 1000) + 86400,  // 24h
});

console.log(limitOrder.orderId);
console.log(limitOrder.status);   // 'open'
```

**Compliance flow:** Every order goes through pre-flight compliance verification (2–3 seconds) before on-chain execution. If any of the 42 Transfer Hook controls would reject the trade, the SDK returns the specific error code before submitting on-chain — saving the user transaction fees.

### Cancel Order

```typescript
const result = await client.cedex.cancelOrder(orderId);
console.log(result.status);  // 'cancelled'
```

### Get Open Orders

```typescript
const orders = await client.cedex.getOpenOrders({
  wallet: myWallet,
  mint:   mintAddress,   // Optional — filter by mint
});

for (const order of orders) {
  console.log(`${order.orderId}: ${order.side} ${order.amount} @ ${order.limitPrice}`);
}
```

### Estimate Swap Output

Preview a swap without executing — returns expected output, price impact, and fee breakdown.

```typescript
const estimate = await client.cedex.estimateSwap({
  mint:       mintAddress,
  side:       'buy',
  inputAmount: 10_000_000_000n,  // 10 SOL in lamports
});

console.log(estimate.outputAmount);     // bigint — ST22 tokens received
console.log(estimate.effectivePrice);   // number — SOL per token
console.log(estimate.priceImpactBps);   // number — basis points impact
console.log(estimate.fee);              // { total: bigint, pool: bigint, protocol: bigint }
console.log(estimate.wouldTriggerCircuitBreaker);  // boolean

// Fee breakdown
console.log(estimate.fee.totalBps);     // 500 (5%)
console.log(estimate.fee.poolBps);      // 44 (0.44% → Global Pool, permanently locked)
console.log(estimate.fee.issuerBps);    // 200 (2% → issuer treasury)
console.log(estimate.fee.stakingBps);   // 150 (1.5% → GROO staking pool)
console.log(estimate.fee.protocolBps);  // 106 (1.06% → protocol operations)
```

---

## 9. Portfolio Management

### Get Portfolio

Returns all ST22 holdings for a wallet with holding period status.

```typescript
const portfolio = await client.portfolio.get(myWallet);

for (const position of portfolio.positions) {
  console.log(`${position.symbol}: ${position.balance} tokens`);
  console.log(`  Value: ${position.valueSol} SOL`);
  console.log(`  Locked: ${position.isLocked}`);
  console.log(`  Unlock: ${position.unlockDateISO ?? 'unlocked'}`);
  console.log(`  Jurisdiction: ${position.jurisdiction}`);
  console.log(`  Custody verified: ${position.custodyVerified}`);
  console.log(`  % of supply: ${position.percentOfSupply}%`);
}

console.log(`Total positions: ${portfolio.positions.length}`);
console.log(`Total value: ${portfolio.totalValueSol} SOL`);
console.log(`Locked positions: ${portfolio.lockedCount}`);
console.log(`Tradeable positions: ${portfolio.tradeableCount}`);
```

### Get Position Detail

```typescript
const position = await client.portfolio.getPosition({
  wallet: myWallet,
  mint:   mintAddress,
});

console.log(position.balance);            // bigint
console.log(position.holdingPeriod);      // HoldingPeriodAccount
console.log(position.custodyAttestation); // CustodyOracleState
console.log(position.securityConfig);     // SecurityConfig
```

---

## 10. Market Data

### List Markets

```typescript
const markets = await client.markets.list();

for (const market of markets) {
  console.log(`${market.symbol}: $${market.price} | Vol: ${market.volume24h}`);
  console.log(`  Mint: ${market.mint}`);
  console.log(`  Issuer: ${market.issuerName}`);
  console.log(`  Pool depth: ${market.poolDepthSol} SOL`);
}
```

### Get Order Book

```typescript
const book = await client.markets.getOrderBook(mintAddress);

console.log('Bids:', book.bids.map(b => `${b.price} x ${b.amount}`));
console.log('Asks:', book.asks.map(a => `${a.price} x ${a.amount}`));
console.log('Spread:', book.spreadBps, 'bps');
```

### Get Recent Trades

```typescript
const trades = await client.markets.getRecentTrades(mintAddress, {
  limit: 50,
});

for (const trade of trades) {
  console.log(`${trade.side} ${trade.amount} @ ${trade.price} | ${trade.txSignature}`);
}
```

### Get OHLCV (Candlestick Data)

```typescript
const candles = await client.markets.getOHLCV(mintAddress, {
  interval: '1h',
  from: Math.floor(Date.now() / 1000) - 86400,  // 24h ago
  to: Math.floor(Date.now() / 1000),
});

for (const c of candles) {
  console.log(`${c.timestamp}: O=${c.open} H=${c.high} L=${c.low} C=${c.close} V=${c.volume}`);
}
```

---

## 11. WebSocket Subscriptions

Real-time data via WebSocket connection to CEDEX.

```typescript
// Initialize WebSocket client
await client.ws.connect();
```

### Subscribe to Order Book

```typescript
client.ws.subscribeOrderBook(mintAddress, (update) => {
  console.log('Bids:', update.bids);
  console.log('Asks:', update.asks);
  console.log('Timestamp:', update.timestamp);
});
```

### Subscribe to Trades

```typescript
client.ws.subscribeTrades(mintAddress, (trade) => {
  console.log(`${trade.side}: ${trade.amount} @ ${trade.price}`);
  console.log(`TX: ${trade.txSignature}`);
});
```

### Subscribe to Custody Oracle

Real-time custody attestation updates (~400ms per block).

```typescript
client.ws.subscribeCustody(mintAddress, (attestation) => {
  console.log(`Ratio: ${attestation.ratio} | Ed25519: ${attestation.ed25519Verified}`);
  if (attestation.discrepancyDetected) {
    console.error('CUSTODY DISCREPANCY DETECTED');
  }
});
```

### Subscribe to Circuit Breaker Events

```typescript
client.ws.subscribeCircuitBreaker(mintAddress, (event) => {
  console.log(`Breaker: ${event.type}`);     // 'price_halt' | 'price_impact' | 'volume_halt'
  console.log(`Triggered: ${event.triggered}`);
  console.log(`Cooldown: ${event.cooldownSecs}s`);
  console.log(`Resume at: ${event.resumeTimestamp}`);
});
```

### Disconnect

```typescript
client.ws.disconnect();
```

---

## 12. Error Handling

### OtcmError Class

All SDK errors extend `OtcmError` with structured error data.

```typescript
import { OtcmError, TransferHookError } from '@otcm-protocol/sdk';

try {
  await client.cedex.placeOrder({ /* ... */ });
} catch (error) {
  if (error instanceof TransferHookError) {
    console.log(error.code);       // 6024
    console.log(error.name);       // 'TokensLocked'
    console.log(error.message);    // 'Tokens locked — Rule 144 (6mo) / Reg S (12mo) not elapsed'
    console.log(error.controlId);  // 'HP-24'
    console.log(error.category);   // 'HoldingPeriod'
    console.log(error.details);    // { secondsRemaining, jurisdiction, unlockTimestamp }
    console.log(error.recoverable); // true (will unlock after holding period)
  }
}
```

### Error Code Registry

| Code | Name | Category | Recoverable | Action |
|---|---|---|---|---|
| 6001 | CustodyDiscrepancy | Custody | No — system-level | Wait for oracle consensus. Contact OTCM support. |
| 6002 | CustodyOracleUnavailable | Custody | Yes — transient | Retry after 1 block (~400ms) |
| 6003 | SenderSanctioned | Sanctions | No | OFAC-flagged wallet. Cannot trade. |
| 6004 | ReceiverSanctioned | Sanctions | No | Receiver is OFAC-flagged. Cannot receive. |
| 6005 | OfacOracleStale | Sanctions | Yes — transient | OFAC oracle refreshing. Retry in minutes. |
| 6006 | AMLHighRisk | AML | No | AML risk score >70. Contact Empire Stock Transfer. |
| 6007 | InvalidSigner | CEI | No | Transaction not properly signed. |
| 6008–6019 | Structural Integrity | CEI | Varies | See detailed error message. |
| 6020 | WalletLimitExceeded | Position | Yes | Reduce order size below 4.99% of supply. |
| 6021 | PriceImpactExceeded | Circuit Breaker | Yes | Reduce order size or split into smaller orders. |
| 6022 | VelocityExceeded | Position | Yes — timed | Slow down — wait for velocity window to reset. |
| 6023 | CrossWalletDetected | Position | No | Behavioral clustering flagged. Contact compliance. |
| 6024 | TokensLocked | Holding Period | Yes — timed | Wait for Rule 144 (6mo) or Reg S (12mo) to elapse. |
| 6036 | GlobalCircuitBreaker | Emergency | Yes — timed | All trading halted. Wait for cooldown (15 min). |
| 6037 | DailySellLimitExceeded | Volume | Yes — timed | 30% daily sell limit reached. Wait 24h. |
| 6038 | CustodyDiscrepancyHalt | Emergency | No — system-level | Custody issue. Wait for 2-of-3 oracle consensus. |
| 6039 | OFACEmergencyBlock | Emergency | No | Treasury emergency SDN update. |
| 6040 | OracleConsensusFail | Emergency | Yes — transient | Oracle consensus not reached. Retry. |
| 6041 | ControlledMigration | Governance | Yes — timed | Upgrade in progress. Wait for completion. |
| 6042 | RegulatoryOverride | Regulatory | No | Legal Counsel + 3-of-5 multi-sig freeze. |

### Error Recovery Pattern

```typescript
import { OtcmError, TransferHookError, isRetryable } from '@otcm-protocol/sdk';

async function executeWithRetry(fn: () => Promise<void>, maxRetries = 3) {
  for (let attempt = 0; attempt < maxRetries; attempt++) {
    try {
      return await fn();
    } catch (error) {
      if (error instanceof TransferHookError) {
        if (!isRetryable(error.code)) {
          // Non-recoverable — surface to user
          throw error;
        }

        // Retryable error — exponential backoff
        const delay = Math.pow(2, attempt) * 1000;
        console.warn(`Retryable error ${error.code}: ${error.name}. Retry in ${delay}ms`);
        await new Promise(r => setTimeout(r, delay));
        continue;
      }
      throw error;
    }
  }
  throw new Error('Max retries exceeded');
}
```

---

## 13. Utilities

### PDA Derivation

```typescript
import { derivePDA } from '@otcm-protocol/sdk';

// SecurityConfig PDA
const [securityConfig, bump] = derivePDA.securityConfig(mintAddress);
// Seeds: [b"security-config", mint]

// HoldingPeriodAccount PDA
const [holdingPeriod, bump] = derivePDA.holdingPeriod(mintAddress, beneficiaryWallet);
// Seeds: [b"holding-period", mint, beneficiary]

// CustodyOracle PDA
const [custodyOracle, bump] = derivePDA.custodyOracle(mintAddress);
// Seeds: [b"custody-oracle", mint]

// OFACOracle PDA
const [ofacOracle, bump] = derivePDA.ofacOracle();
// Seeds: [b"ofac-oracle"]

// AMLOracle PDA
const [amlOracle, bump] = derivePDA.amlOracle(walletAddress);
// Seeds: [b"aml-oracle", wallet]
```

### Format Helpers

```typescript
import { format } from '@otcm-protocol/sdk';

format.bpsToPercent(499);                    // '4.99%'
format.bpsToPercent(200);                    // '2.00%'
format.lamportsToSol(10_000_000_000n);       // '10.000000000'
format.tokenAmount(1_000_000_000n, 9);       // '1.000000000'
format.holdingPeriod(15_778_800);            // '6 months (Rule 144)'
format.holdingPeriod(31_536_000);            // '12 months (Reg S)'
format.secondsToHuman(1572300);              // '18d 4h 45m'
format.controlId(24);                        // 'HP-24'
format.errorCode(6024);                      // 'TokensLocked (6024): Holding Period'
```

### Anchor IDL

Access the raw Anchor IDL for advanced use cases.

```typescript
import { IDL } from '@otcm-protocol/sdk';

// Transfer Hook IDL
const hookIdl = IDL.transferHook;

// AMM IDL
const ammIdl = IDL.amm;

// Use with Anchor Program
import { Program } from '@coral-xyz/anchor';
const hookProgram = new Program(hookIdl, programId, provider);
```

---

## 14. Security Best Practices

### Wallet Key Management

```typescript
// NEVER hardcode private keys
// ❌ Bad
const wallet = Keypair.fromSecretKey(new Uint8Array([1, 2, 3, ...]));

// ✅ Use environment variables
const wallet = Keypair.fromSecretKey(
  Uint8Array.from(JSON.parse(process.env.WALLET_PRIVATE_KEY!))
);

// ✅ Use Ledger hardware wallet for institutional operations
import { LedgerWallet } from '@otcm-protocol/sdk/ledger';
const wallet = await LedgerWallet.connect();
```

### Transaction Verification

```typescript
// Always verify Transfer Hook status before interacting with a mint
const status = await client.hooks.verify(mintAddress);
if (!status.isValid || status.controlsActive !== 42) {
  throw new Error('Mint does not have valid OTCM Transfer Hook');
}

// Always verify custody before trading
const custody = await client.custody.getAttestation(mintAddress);
if (custody.ratio !== 1.0 || custody.discrepancyDetected) {
  throw new Error('Custody discrepancy — do not trade');
}
```

### Rate Limiting

```typescript
// SDK enforces rate limits to prevent RPC throttling
// Default: 100 requests/second, 50 sendTransaction/second
// Configure with:
const client = new OtcmClient({
  network: 'mainnet-beta',
  rateLimits: {
    requestsPerSecond: 100,
    sendTxPerSecond: 50,
  },
});
```

---

## 15. Network Configuration

### Devnet

```typescript
const client = new OtcmClient({
  network: 'devnet',
  rpcEndpoint: 'https://devnet.helius-rpc.com/?api-key=YOUR_KEY',
});

// Devnet has same program structure but uses test oracle data
// Custody oracle returns simulated Empire attestations
// OFAC oracle uses test SDN list
// AML oracle returns configurable test scores
```

### Mainnet

```typescript
const client = new OtcmClient({
  network: 'mainnet-beta',
  rpcEndpoint: 'https://mainnet.helius-rpc.com/?api-key=YOUR_KEY',
  jitoEnabled: true,    // MEV protection for production trades
  commitment: 'confirmed',
  priorityFee: 'auto',  // Dynamic Jito tip
});
```

### Localnet (Development)

```typescript
const client = new OtcmClient({
  network: 'localnet',
  rpcEndpoint: 'http://localhost:8899',
});

// Deploy local programs first:
// anchor deploy --provider.cluster localnet
```

---

## 16. Examples

### Example 1: Verify an ST22 Token

```typescript
import { OtcmClient } from '@otcm-protocol/sdk';
import { PublicKey } from '@solana/web3.js';

const client = new OtcmClient({ network: 'mainnet-beta' });
const mint = new PublicKey('7xK...');

// 1. Verify Transfer Hook is attached
const hook = await client.hooks.verify(mint);
console.log(`Hook active: ${hook.isValid}`);
console.log(`Controls: ${hook.controlsActive}`);
console.log(`Bypass possible: ${hook.bypassPossible}`);

// 2. Check custody attestation
const custody = await client.custody.getAttestation(mint);
console.log(`Common B shares: ${custody.commonBBalance}`);
console.log(`Token supply: ${custody.tokenSupply}`);
console.log(`1:1 ratio: ${custody.ratio === 1.0}`);
console.log(`Ed25519 verified: ${custody.ed25519Verified}`);

// 3. Read security config
const config = await client.hooks.getSecurityConfig(mint);
console.log(`Max wallet: ${config.maxWalletPercent / 100}%`);
console.log(`Price impact limit: ${config.priceImpactMaxBps / 100}%`);
console.log(`Circuit breaker: ${config.circuitBreakerTriggered ? 'ACTIVE' : 'normal'}`);
```

### Example 2: Check Holding Period Before Selling

```typescript
import { OtcmClient, TransferHookError } from '@otcm-protocol/sdk';

const client = new OtcmClient({ network: 'mainnet-beta', wallet });

// Check if tokens are unlocked
const holding = await client.holdingPeriod.getStatus({
  mint: mintAddress,
  beneficiary: wallet.publicKey,
});

if (holding.isLocked) {
  console.log(`Tokens locked until ${holding.unlockDateISO}`);
  console.log(`${holding.secondsRemaining} seconds remaining`);
  console.log(`Jurisdiction: ${holding.jurisdiction}`);
  console.log(`Rule: ${holding.jurisdiction === 'US' ? 'Rule 144 (6 months)' : 'Reg S (12 months)'}`);
} else {
  // Safe to sell
  const order = await client.cedex.placeOrder({
    mint: mintAddress,
    side: 'sell',
    type: 'market',
    amount: holding.balance,
    slippageBps: 100,
  });
  console.log(`Sold: TX ${order.txSignature}`);
}
```

### Example 3: Real-Time Custody Monitoring

```typescript
import { OtcmClient } from '@otcm-protocol/sdk';

const client = new OtcmClient({ network: 'mainnet-beta' });
await client.ws.connect();

// Monitor all custody attestations for a mint
client.ws.subscribeCustody(mintAddress, (attestation) => {
  const { commonBBalance, tokenSupply, ratio, ed25519Verified } = attestation;

  if (ratio !== 1.0 || !ed25519Verified) {
    console.error(`[ALERT] Custody issue on ${mintAddress}`);
    console.error(`  Balance: ${commonBBalance}, Supply: ${tokenSupply}, Ratio: ${ratio}`);
    // All transfers will be halted by Transfer Hook Control 1
  }
});

// Monitor circuit breaker events
client.ws.subscribeCircuitBreaker(mintAddress, (event) => {
  console.warn(`[BREAKER] ${event.type} triggered on ${mintAddress}`);
  console.warn(`  Cooldown: ${event.cooldownSecs}s`);
});
```

### Example 4: Simulate Before Trading

```typescript
import { OtcmClient, TransferHookError, isRetryable } from '@otcm-protocol/sdk';

const client = new OtcmClient({ network: 'mainnet-beta', wallet });

// Step 1: Simulate the transfer
const sim = await client.hooks.simulateTransfer({
  mint:        mintAddress,
  source:      wallet.publicKey,
  destination: recipientWallet,
  amount:      50_000_000n,
});

if (!sim.wouldSucceed) {
  // Find which control failed
  for (const [id, result] of sim.controlResults) {
    if (!result.passed) {
      console.error(`Control ${id} failed: ${result.error} (${result.code})`);
      console.error(`  Details: ${JSON.stringify(result.details)}`);

      if (result.code === 6024) {
        console.log(`  Unlock in: ${result.details.secondsRemaining}s`);
      }
      if (result.code === 6020) {
        console.log(`  Current: ${result.details.currentPercent}%, Max: 4.99%`);
      }
    }
  }
  return;
}

// Step 2: Estimate the swap
const estimate = await client.cedex.estimateSwap({
  mint: mintAddress,
  side: 'sell',
  inputAmount: 50_000_000n,
});

console.log(`Output: ${estimate.outputAmount} SOL`);
console.log(`Impact: ${estimate.priceImpactBps} bps`);
console.log(`Fee: ${estimate.fee.totalBps} bps`);

// Step 3: Execute
if (!estimate.wouldTriggerCircuitBreaker) {
  const order = await client.cedex.placeOrder({
    mint: mintAddress,
    side: 'sell',
    type: 'market',
    amount: 50_000_000n,
    slippageBps: 100,
  });
  console.log(`Executed: ${order.txSignature}`);
}
```

---

## Changelog

### v1.0.0 (Q3 2026)

- Initial release — mainnet support
- Transfer Hook verification and simulation
- Custody oracle queries with Ed25519 verification
- Holding period status and batch queries
- CEDEX order placement, cancellation, and estimation
- Portfolio management
- Market data (order book, trades, OHLCV)
- WebSocket subscriptions (order book, trades, custody, circuit breakers)
- Full error code registry with recovery patterns
- PDA derivation utilities
- Anchor IDL exports
- Ledger hardware wallet support

---

## License

Business Source License 1.1 — See [LICENSE](LICENSE).

---

*@otcm-protocol/sdk · [GitHub](https://github.com/otcm-protocol/sdk) · [npm](https://www.npmjs.com/package/@otcm-protocol/sdk) · [otcm.io](https://otcm.io)*
