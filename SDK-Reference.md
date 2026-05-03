<html><head></head><body><h1>RWA Tokens SDK Reference</h1>
<p><strong>@rwa-tokens/sdk · TypeScript · v1.0.0</strong></p>
<p>Complete TypeScript SDK for interacting with the RWA Tokens nine-layer infrastructure — token operations across three asset-class modules (ST22 Digital Securities, Real Estate Tokens, CORECM Tokens), Transfer Hook verification, custody oracle queries, CEDEX trading, and real-time data subscriptions.</p>
<hr>
<blockquote>
<p>⚠️ <strong>Pre-mainnet status.</strong> Program IDs in this document are placeholders (<code>RWAhook...</code>, <code>RWAamm...</code>, etc.). Replace with real deployed program IDs before publishing the SDK to npm or pointing it at mainnet. See <a href="https://claude.ai/chat/4e62aa69-321c-4a25-a82a-9bfc924b89bd#3-client-initialization">Section 3</a> for the full placeholder block.</p>
</blockquote>
<hr>
<h2>Table of Contents</h2>
<ol>
<li>Installation</li>
<li>Configuration</li>
<li>Client Initialization</li>
<li>Module Coverage</li>
<li>Core Types</li>
<li>Transfer Hook Operations</li>
<li>Custody Oracle</li>
<li>Holding Period</li>
<li>Module 1: ST22 — Equity Issuer Operations</li>
<li>Module 2: Real Estate — Property Appraisal</li>
<li>Module 3: CORECM — Reserve Attestation</li>
<li>CEDEX Trading</li>
<li>Portfolio Management</li>
<li>Market Data</li>
<li>WebSocket Subscriptions</li>
<li>Error Handling</li>
<li>Utilities</li>
<li>Security Best Practices</li>
<li>Network Configuration</li>
<li>Examples</li>
</ol>
<hr>
<h2>1. Installation</h2>
<pre><code class="language-bash"># npm
npm install @rwa-tokens/sdk

# yarn
yarn add @rwa-tokens/sdk

# pnpm
pnpm add @rwa-tokens/sdk
</code></pre>
<h3>Peer Dependencies</h3>
<pre><code class="language-json">{
  "@solana/web3.js": "^1.95.0",
  "@solana/spl-token": "^0.4.0",
  "@coral-xyz/anchor": "^0.30.0"
}
</code></pre>
<h3>Requirements</h3>

Requirement | Version
-- | --
Node.js | 20 LTS+
TypeScript | 5.0+
Solana CLI | 1.18+ (for local development)


<h3>Error Recovery Pattern</h3>
<pre><code class="language-typescript">import { RwaTokensError, TransferHookError, isRetryable } from '@rwa-tokens/sdk';

async function executeWithRetry(fn: () =&gt; Promise&lt;void&gt;, maxRetries = 3) {
  for (let attempt = 0; attempt &lt; maxRetries; attempt++) {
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
        await new Promise(r =&gt; setTimeout(r, delay));
        continue;
      }
      throw error;
    }
  }
  throw new Error('Max retries exceeded');
}
</code></pre>
<hr>
<h2>17. Utilities</h2>
<h3>PDA Derivation</h3>
<pre><code class="language-typescript">import { derivePDA } from '@rwa-tokens/sdk';

// SecurityConfig PDA — same across all modules
const [securityConfig, bump] = derivePDA.securityConfig(mintAddress);
// Seeds: [b"security-config", mint]

// HoldingPeriodAccount PDA — same across all modules
const [holdingPeriod, bump] = derivePDA.holdingPeriod(mintAddress, beneficiaryWallet);
// Seeds: [b"holding-period", mint, beneficiary]

// CustodyOracle PDA — same across all modules
const [custodyOracle, bump] = derivePDA.custodyOracle(mintAddress);
// Seeds: [b"custody-oracle", mint]

// OFACOracle PDA — global (one for the platform)
const [ofacOracle, bump] = derivePDA.ofacOracle();
// Seeds: [b"ofac-oracle"]

// AMLOracle PDA — per wallet
const [amlOracle, bump] = derivePDA.amlOracle(walletAddress);
// Seeds: [b"aml-oracle", wallet]

// Module 1: CommonBAuthAccount PDA — per ST22 mint
const [commonBAuth, bump] = derivePDA.commonBAuthAccount(st22Mint);
// Seeds: [b"common-b-auth", mint]

// Module 2: AppraisalOracle PDA — per real-estate mint
const [appraisalOracle, bump] = derivePDA.appraisalOracle(realEstateMint);
// Seeds: [b"appraisal-oracle", mint]

// Module 3: ReserveOracle PDA — per CORECM mint
const [reserveOracle, bump] = derivePDA.reserveOracle(corecmMint);
// Seeds: [b"reserve-oracle", mint]
</code></pre>
<h3>Format Helpers</h3>
<pre><code class="language-typescript">import { format } from '@rwa-tokens/sdk';

format.bpsToPercent(499);                    // '4.99%'
format.bpsToPercent(200);                    // '2.00%'
format.usdcToHuman(10_000_000n);             // '10.00 USDC'
format.tokenAmount(1_000_000_000n, 9);       // '1.000000000'
format.holdingPeriod(15_778_800);            // '6 months (Rule 144)'
format.holdingPeriod(31_536_000);            // '12 months (Reg S)'
format.secondsToHuman(1572300);              // '18d 4h 45m'
format.controlId(24);                        // 'HP-24'
format.errorCode(6024);                      // 'TokensLocked (6024): Holding Period'
format.module('M1');                         // 'ST22 Digital Securities'
format.module('M2');                         // 'Real Estate Tokens'
format.module('M3');                         // 'CORECM Tokens'
</code></pre>
<h3>Anchor IDL</h3>
<p>Access the raw Anchor IDL for advanced use cases.</p>
<pre><code class="language-typescript">import { IDL } from '@rwa-tokens/sdk';

const hookIdl       = IDL.transferHook;
const ammIdl        = IDL.amm;
const equityIdl     = IDL.commonBAuth;       // Module 1
const appraisalIdl  = IDL.appraisalOracle;   // Module 2
const reserveIdl    = IDL.reserveOracle;     // Module 3

// Use with Anchor Program
import { Program } from '@coral-xyz/anchor';
const hookProgram = new Program(hookIdl, programId, provider);
</code></pre>
<hr>
<h2>18. Security Best Practices</h2>
<h3>Wallet Key Management</h3>
<pre><code class="language-typescript">// NEVER hardcode private keys
// ❌ Bad
const wallet = Keypair.fromSecretKey(new Uint8Array([1, 2, 3, /* ... */]));

// ✅ Use environment variables
const wallet = Keypair.fromSecretKey(
  Uint8Array.from(JSON.parse(process.env.WALLET_PRIVATE_KEY!))
);

// ✅ Use Ledger hardware wallet for institutional operations
import { LedgerWallet } from '@rwa-tokens/sdk/ledger';
const wallet = await LedgerWallet.connect();
</code></pre>
<h3>Transaction Verification</h3>
<pre><code class="language-typescript">// Always verify Transfer Hook status before interacting with a mint
const status = await client.hooks.verify(mintAddress);
if (!status.isValid || status.controlsActive !== 42) {
  throw new Error('Mint does not have valid RWA Tokens Transfer Hook');
}

// Always verify custody before trading
const custody = await client.custody.getAttestation(mintAddress);
if (custody.ratio !== 1.0 || custody.discrepancyDetected) {
  throw new Error('Custody discrepancy — do not trade');
}

// Module 1: Verify Common B authorization is current before placing equity orders
if (status.module === 'M1') {
  const auth = await client.equity.getCommonBAuthStatus(mintAddress);
  if (!auth.isActive) {
    throw new Error('Common B authorization expired or pending renewal');
  }
}

// Module 2: Verify NAV freshness before placing real-estate orders
if (status.module === 'M2') {
  const freshness = await client.appraisal.checkFreshness(mintAddress);
  if (freshness.disposition === 'Overdue') {
    console.warn('NAV reference is past reappraisal cadence — pricing may be stale');
  }
}

// Module 3: Verify reserve attestation freshness before placing CORECM orders
if (status.module === 'M3') {
  const freshness = await client.reserves.checkFreshness(mintAddress);
  if (freshness.disposition === 'CriticalHaltImminent') {
    throw new Error('Reserve attestation past acceptable freshness — transfers will halt');
  }
}
</code></pre>
<h3>Rate Limiting</h3>
<pre><code class="language-typescript">// SDK enforces rate limits to prevent RPC throttling
// Default: 100 requests/second, 50 sendTransaction/second
const client = new RwaTokensClient({
  network: 'mainnet-beta',
  rateLimits: {
    requestsPerSecond: 100,
    sendTxPerSecond:   50,
  },
});
</code></pre>
<hr>
<h2>19. Network Configuration</h2>
<h3>Devnet</h3>
<pre><code class="language-typescript">const client = new RwaTokensClient({
  network: 'devnet',
  rpcEndpoint: 'https://devnet.helius-rpc.com/?api-key=YOUR_KEY',
});

// Devnet has same program structure but uses test oracle data
// Custody oracle returns simulated Empire attestations
// OFAC oracle uses test SDN list
// AML oracle returns configurable test scores
// Module 2: appraisal oracle returns scripted reappraisal cycles
// Module 3: reserve oracle returns synthetic SPE-PRMS attestations
</code></pre>
<h3>Mainnet</h3>
<pre><code class="language-typescript">const client = new RwaTokensClient({
  network: 'mainnet-beta',
  rpcEndpoint: 'https://mainnet.helius-rpc.com/?api-key=YOUR_KEY',
  jitoEnabled: true,    // MEV protection for production trades
  commitment: 'confirmed',
  priorityFee: 'auto',  // Dynamic Jito tip
});
</code></pre>
<h3>Localnet (Development)</h3>
<pre><code class="language-typescript">const client = new RwaTokensClient({
  network: 'localnet',
  rpcEndpoint: 'http://localhost:8899',
});

// Deploy local programs first:
// anchor deploy --provider.cluster localnet
</code></pre>
<hr>
<h2>20. Examples</h2>
<h3>Example 1: Verify a Token Across Any Module</h3>
<pre><code class="language-typescript">import { RwaTokensClient, isST22, isRealEstate, isCORECM } from '@rwa-tokens/sdk';
import { PublicKey } from '@solana/web3.js';

const client = new RwaTokensClient({ network: 'mainnet-beta' });
const mintAddress = new PublicKey('7xK...');

// 1. Verify Transfer Hook is attached (uniform across modules)
const hook = await client.hooks.verify(mintAddress);
console.log(`Module: ${hook.module}`);
console.log(`Hook active: ${hook.isValid}`);
console.log(`Controls: ${hook.controlsActive}`);
console.log(`Bypass possible: ${hook.bypassPossible}`);

// 2. Check custody attestation (uniform across modules)
const custody = await client.custody.getAttestation(mintAddress);
console.log(`Custody artifact: ${custody.custodyArtifact}`);
console.log(`Backing units: ${custody.custodyBalance}`);
console.log(`Token supply: ${custody.tokenSupply}`);
console.log(`1:1 ratio: ${custody.ratio === 1.0}`);
console.log(`Ed25519 verified: ${custody.ed25519Verified}`);

// 3. Read security config (uniform across modules)
const config = await client.hooks.getSecurityConfig(mintAddress);
console.log(`Module: ${config.module}`);
console.log(`Max wallet: ${config.maxWalletPercent / 100}%`);
console.log(`Price impact limit: ${config.priceImpactMaxBps / 100}%`);
console.log(`Circuit breaker: ${config.circuitBreakerTriggered ? 'ACTIVE' : 'normal'}`);

// 4. Module-specific deep-dive
const mint = await client.markets.getMint(mintAddress);

if (isST22(mint)) {
  const issuer = await client.equity.getIssuerMetadata(mintAddress);
  console.log(`Equity issuer: ${issuer.issuerName} (${issuer.listingVenue})`);
  console.log(`Transfer agent: ${issuer.transferAgent}`);
  console.log(`Authorized: ${issuer.authorizedShares}, Outstanding: ${issuer.outstandingTokens}`);
  console.log(`Headroom: ${issuer.headroom}`);
}
else if (isRealEstate(mint)) {
  const nav = await client.appraisal.getCurrentNAV(mintAddress);
  console.log(`Real estate: ${mint.metadata.propertyAddress}`);
  console.log(`Current NAV: ${nav.referenceNAV}`);
  console.log(`Days to next reappraisal: ${nav.daysUntilReappraisal}`);
}
else if (isCORECM(mint)) {
  const attestation = await client.reserves.getLatestAttestation(mintAddress);
  console.log(`Operator: ${mint.metadata.operatorName}`);
  console.log(`Reserve volume: ${attestation.reserveVolumeBOE} BOE`);
  console.log(`Last attestation: ${attestation.attestationQuarter}`);
}
</code></pre>
<h3>Example 2: Check Holding Period Before Selling (Any Module)</h3>
<pre><code class="language-typescript">import { RwaTokensClient, TransferHookError } from '@rwa-tokens/sdk';

const client = new RwaTokensClient({ network: 'mainnet-beta', wallet });

const holding = await client.holdingPeriod.getStatus({
  mint:        mintAddress,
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
    mint:        mintAddress,
    side:        'sell',
    type:        'market',
    amount:      holding.balance,
    slippageBps: 100,
  });
  console.log(`Sold: TX ${order.txSignature}`);
}
</code></pre>
<h3>Example 3: Real Estate Token — Pre-Trade NAV Check</h3>
<pre><code class="language-typescript">import { RwaTokensClient, isRealEstate } from '@rwa-tokens/sdk';

const client = new RwaTokensClient({ network: 'mainnet-beta', wallet });

const mint = await client.markets.getMint(realEstateMintAddress);
if (!isRealEstate(mint)) throw new Error('Not a Module 2 token');

// Get current NAV reference
const nav = await client.appraisal.getCurrentNAV(realEstateMintAddress);
console.log(`Current NAV: ${nav.referenceNAV}`);
console.log(`Reappraisal cadence: ${nav.cadence}`);
console.log(`Next reappraisal: ${nav.daysUntilReappraisal} days`);

// Check freshness disposition
const freshness = await client.appraisal.checkFreshness(realEstateMintAddress);
if (freshness.disposition === 'Overdue') {
  console.warn('NAV is overdue for reappraisal — pricing may be stale');
}

// Estimate the trade vs current NAV
const estimate = await client.cedex.estimateSwap({
  mint:        realEstateMintAddress,
  side:        'buy',
  inputAmount: 100_000_000n,  // 100 USDC
});

if (estimate.module === 'M2') {
  console.log(`Effective price: ${estimate.effectivePrice}`);
  console.log(`Premium/discount to NAV: ${estimate.priceVsNAVBps} bps`);
}

// Place limit order at NAV +2%
const navPlus2 = nav.referenceNAV * 102n / 100n;
const order = await client.cedex.placeOrder({
  mint:       realEstateMintAddress,
  side:       'buy',
  type:       'limit',
  amount:     1_000_000n,
  limitPrice: Number(navPlus2),
  expiry:     Math.floor(Date.now() / 1000) + 7 * 86400,  // 7 days
});

console.log(`Order placed: ${order.orderId}`);
</code></pre>
<h3>Example 4: CORECM Token — Reserve Attestation + Distribution Preview</h3>
<pre><code class="language-typescript">import { RwaTokensClient, isCORECM } from '@rwa-tokens/sdk';

const client = new RwaTokensClient({ network: 'mainnet-beta', wallet });

const mint = await client.markets.getMint(corecmMintAddress);
if (!isCORECM(mint)) throw new Error('Not a Module 3 token');

// Get latest reserve attestation
const attestation = await client.reserves.getLatestAttestation(corecmMintAddress);
console.log(`Engineer: ${attestation.engineerName}`);
console.log(`Quarter: ${attestation.attestationQuarter}`);
console.log(`Reserve category: ${attestation.reserveCategory}`);
console.log(`Reserve volume: ${attestation.reserveVolumeBOE} BOE`);
console.log(`SPE-PRMS hash: ${attestation.documentHash}`);
console.log(`Signature valid: ${attestation.signatureValid}`);

// Check freshness
const freshness = await client.reserves.checkFreshness(corecmMintAddress);
if (freshness.disposition === 'CriticalHaltImminent') {
  throw new Error(`Attestation overdue — transfer halt at ${freshness.transferHaltAt}`);
}

// Preview the distribution waterfall against $1M hypothetical revenue
const waterfall = await client.reserves.previewWaterfall({
  mint:                     corecmMintAddress,
  hypotheticalGrossRevenue: 1_000_000n * 1_000_000n,  // 1M USDC
});

for (const layer of waterfall.layers) {
  console.log(`${layer.name}: ${layer.amount} → ${layer.recipientType}`);
}

console.log(`Net to token holders: ${waterfall.netToTokenHolders}`);
console.log(`Per token: ${waterfall.perTokenAmount}`);

// Get production reports for the past 90 days
const reports = await client.reserves.getProductionReports(corecmMintAddress, {
  fromDate: Math.floor(Date.now() / 1000) - 90 * 86400,
});

for (const report of reports) {
  console.log(`Period ${report.periodStart}–${report.periodEnd}: ${report.productionVolumeBOE} BOE`);
  if (report.distributionTriggered) {
    console.log(`  Distributed ${report.distributionAmount} USDC (TX ${report.distributionTxSignature})`);
  }
}
</code></pre>
<h3>Example 5: Real-Time Custody + Reappraisal Monitoring</h3>
<pre><code class="language-typescript">import { RwaTokensClient } from '@rwa-tokens/sdk';

const client = new RwaTokensClient({ network: 'mainnet-beta' });
await client.ws.connect();

// Monitor custody attestations across all modules
client.ws.subscribeCustody(mintAddress, (attestation) =&gt; {
  const { module, custodyBalance, tokenSupply, ratio, ed25519Verified } = attestation;

  if (ratio !== 1.0 || !ed25519Verified) {
    console.error(`[ALERT] [${module}] Custody issue on ${mintAddress}`);
    console.error(`  Backing: ${custodyBalance}, Supply: ${tokenSupply}, Ratio: ${ratio}`);
  }
});

// Module 2: Watch for reappraisal events
client.ws.subscribeReappraisal(realEstateMint, (event) =&gt; {
  console.log(`[M2 REAPPRAISAL] ${event.previousNAV} → ${event.newNAV} (${event.changePercent}%)`);
});

// Module 3: Watch for production reports and distributions
client.ws.subscribeReserveEvents(corecmMint, (event) =&gt; {
  if (event.type === 'DistributionExecuted') {
    console.log(`[M3 DISTRIBUTION] ${event.totalDistribution} USDC paid to ${event.recipientCount} holders`);
  }
});

// Monitor circuit breaker events (uniform across modules)
client.ws.subscribeCircuitBreaker(mintAddress, (event) =&gt; {
  console.warn(`[BREAKER] ${event.type} triggered on ${mintAddress}`);
  console.warn(`  Cooldown: ${event.cooldownSecs}s`);
});
</code></pre>
<h3>Example 6: Simulate Before Trading (Any Module)</h3>
<pre><code class="language-typescript">import { RwaTokensClient, TransferHookError, isRetryable } from '@rwa-tokens/sdk';

const client = new RwaTokensClient({ network: 'mainnet-beta', wallet });

// Step 1: Simulate the transfer (works uniformly across modules)
const sim = await client.hooks.simulateTransfer({
  mint:        mintAddress,
  source:      wallet.publicKey,
  destination: recipientWallet,
  amount:      50_000_000n,
});

if (!sim.wouldSucceed) {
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
  mint:        mintAddress,
  side:        'sell',
  inputAmount: 50_000_000n,
});

console.log(`Module: ${estimate.module}`);
console.log(`Output: ${estimate.outputAmount}`);
console.log(`Impact: ${estimate.priceImpactBps} bps`);
console.log(`Fee: ${estimate.fee.totalBps} bps`);

// Step 3: Module-specific pre-trade gates
if (estimate.module === 'M2' &amp;&amp; estimate.daysUntilReappraisal &lt; 7) {
  console.warn('NAV reappraisal is imminent — consider waiting');
}
if (estimate.module === 'M3' &amp;&amp; estimate.attestationDisposition === 'Overdue') {
  console.warn('Reserve attestation is overdue — pricing may not reflect current backing');
}

// Step 4: Execute
if (!estimate.wouldTriggerCircuitBreaker) {
  const order = await client.cedex.placeOrder({
    mint:        mintAddress,
    side:        'sell',
    type:        'market',
    amount:      50_000_000n,
    slippageBps: 100,
  });
  console.log(`Executed: ${order.txSignature}`);
}
</code></pre>
<hr>
<h2>Changelog</h2>
<h3>v1.0.0 (Q3 2026)</h3>
<ul>
<li>Initial release — mainnet support</li>
<li>Three-module coverage: Module 1 (ST22 Digital Securities), Module 2 (Real Estate Tokens), Module 3 (CORECM Tokens)</li>
<li><code>module</code> discriminator on all token types with <code>isST22</code> / <code>isRealEstate</code> / <code>isCORECM</code> narrowing helpers</li>
<li>Transfer Hook verification and simulation (uniform across modules)</li>
<li>Custody oracle queries with Ed25519 verification (uniform across modules)</li>
<li>Holding period status and batch queries (uniform across modules)</li>
<li>Module 1: Equity issuer subclient (<code>client.equity</code>) — issuer metadata, Common B authorization status, historical and real-time corporate-action queries (dividends, splits, reverse splits, special distributions, authorization updates)</li>
<li>Module 2: Property appraisal subclient (<code>client.appraisal</code>) — current NAV, last appraisal artifact, reappraisal freshness, reappraisal-event subscriptions</li>
<li>Module 3: Reserve attestation subclient (<code>client.reserves</code>) — SPE-PRMS attestation queries, production-report ingestion status, JOA-aware distribution waterfall preview, attestation/production event subscriptions</li>
<li>CEDEX order placement, cancellation, and estimation (with module-aware context: NAV reference for M2, attestation freshness for M3)</li>
<li>Portfolio management with module-grouped views</li>
<li>Market data (order book, trades, OHLCV)</li>
<li>WebSocket subscriptions (order book, trades, custody, circuit breakers, M1 issuer events, M2 reappraisal, M3 reserve/production events)</li>
<li>Full error code registry with recovery patterns</li>
<li><code>ModuleMismatchError</code> for type-safe subclient calls</li>
<li>PDA derivation utilities (including M1 Common B authorization account, M2 appraisal oracle, M3 reserve oracle)</li>
<li>Anchor IDL exports</li>
<li>Ledger hardware wallet support</li>
</ul>
<hr>
<h2>License</h2>
<p>Business Source License 1.1 — See <a href="https://claude.ai/chat/LICENSE">LICENSE</a>.</p>
<hr>
<p><em>@rwa-tokens/sdk · <a href="https://github.com/groovy-company/rwa-sdk">GitHub</a> · <a href="https://www.npmjs.com/package/@rwa-tokens/sdk">npm</a> · <a href="https://rwatokens.net/">rwatokens.net</a></em></p></body></html># RWA Tokens SDK Reference

**@rwa-tokens/sdk · TypeScript · v1.0.0**

Complete TypeScript SDK for interacting with the RWA Tokens nine-layer infrastructure — token operations across three asset-class modules (ST22 Digital Securities, Real Estate Tokens, CORECM Tokens), Transfer Hook verification, custody oracle queries, CEDEX trading, and real-time data subscriptions.

---

> ⚠️ **Pre-mainnet status.** Program IDs in this document are placeholders (`RWAhook...`, `RWAamm...`, etc.). Replace with real deployed program IDs before publishing the SDK to npm or pointing it at mainnet. See [[Section 3](https://claude.ai/chat/4e62aa69-321c-4a25-a82a-9bfc924b89bd#3-client-initialization)](#3-client-initialization) for the full placeholder block.

---

## Table of Contents

1. Installation
2. Configuration
3. Client Initialization
4. Module Coverage
5. Core Types
6. Transfer Hook Operations
7. Custody Oracle
8. Holding Period
9. Module 1: ST22 — Equity Issuer Operations
10. Module 2: Real Estate — Property Appraisal
11. Module 3: CORECM — Reserve Attestation
12. CEDEX Trading
13. Portfolio Management
14. Market Data
15. WebSocket Subscriptions
16. Error Handling
17. Utilities
18. Security Best Practices
19. Network Configuration
20. Examples

---

## 1. Installation

```bash
# npm
npm install @rwa-tokens/sdk

# yarn
yarn add @rwa-tokens/sdk

# pnpm
pnpm add @rwa-tokens/sdk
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
import { RwaTokensConfig } from '@rwa-tokens/sdk';

const config: RwaTokensConfig = {
  // Required
  network: 'mainnet-beta',           // 'mainnet-beta' | 'devnet' | 'localnet'

  // Optional — defaults shown
  rpcEndpoint: undefined,            // Custom RPC (default: Helius cluster)
  wsEndpoint: undefined,             // Custom WebSocket endpoint
  commitment: 'confirmed',           // 'processed' | 'confirmed' | 'finalized'
  preflight: true,                   // Simulate transactions before sending
  maxRetries: 3,                     // Retry count with exponential backoff
  timeoutMs: 30_000,                 // Request timeout
  priorityFee: 'auto',               // 'auto' | 'none' | number (microlamports)
  jitoEnabled: true,                 // Use Jito Block Engine for MEV protection
};
```

### Environment Variables

```bash
# .env
RWA_NETWORK=mainnet-beta
RWA_RPC_ENDPOINT=https://mainnet.helius-rpc.com/?api-key=YOUR_KEY
RWA_WS_ENDPOINT=wss://mainnet.helius-rpc.com/?api-key=YOUR_KEY
RWA_JITO_ENABLED=true
```

---

## 3. Client Initialization

```typescript
import { RwaTokensClient } from '@rwa-tokens/sdk';
import { Keypair, Connection } from '@solana/web3.js';

// Basic initialization (uses environment variables)
const client = new RwaTokensClient({ network: 'mainnet-beta' });

// With custom RPC
const client = new RwaTokensClient({
  network: 'mainnet-beta',
  rpcEndpoint: 'https://mainnet.helius-rpc.com/?api-key=YOUR_KEY',
});

// With wallet for signing (trading operations)
const wallet = Keypair.fromSecretKey(/* ... */);
const client = new RwaTokensClient({
  network: 'mainnet-beta',
  wallet,
});

// With existing Connection object
const connection = new Connection('https://mainnet.helius-rpc.com/?api-key=YOUR_KEY');
const client = RwaTokensClient.fromConnection(connection);
```

### Client Properties

```typescript
class RwaTokensClient {
  readonly connection: Connection;
  readonly network: Network;
  readonly programIds: ProgramIds;

  // Sub-clients for cross-module operations
  readonly hooks:         TransferHookClient;
  readonly custody:       CustodyOracleClient;
  readonly holdingPeriod: HoldingPeriodClient;
  readonly cedex:         CedexClient;
  readonly portfolio:     PortfolioClient;
  readonly markets:       MarketDataClient;
  readonly ws:            WebSocketClient;

  // Module-specific subclients
  readonly equity:        EquityIssuerClient;        // Module 1 (ST22)
  readonly appraisal:     PropertyAppraisalClient;   // Module 2 (Real Estate)
  readonly reserves:      ReserveAttestationClient;  // Module 3 (CORECM)
}
```

### Program IDs

> ⚠️ **The placeholder strings below (`RWAhook...`, etc.) are not valid Solana base58 program IDs.** They are stand-ins for the real deployed program addresses. Replace every entry in `MAINNET_PROGRAMS` with the actual mainnet deployment addresses before publishing this SDK to npm or running it against mainnet. The same applies to devnet placeholders if you operate a separate devnet cluster.

```typescript
interface ProgramIds {
  transferHook:     PublicKey;  // RWA Tokens Transfer Hook program
  amm:              PublicKey;  // Custom CPMM AMM
  liquidityPool:    PublicKey;  // Global Unified CEDEX Liquidity Pool
  governance:       PublicKey;  // Protocol governance
  oracleAggregator: PublicKey;  // Oracle aggregation program
  appraisalOracle:  PublicKey;  // Module 2 — Property appraisal feed
  reserveOracle:    PublicKey;  // Module 3 — SPE-PRMS reserve attestation feed
  token2022:        PublicKey;  // SPL Token-2022 program (canonical)
}

// PLACEHOLDERS — replace before mainnet deployment
const MAINNET_PROGRAMS: ProgramIds = {
  transferHook:     new PublicKey('RWAhook...'),          // TODO: replace
  amm:              new PublicKey('RWAamm...'),           // TODO: replace
  liquidityPool:    new PublicKey('RWApool...'),          // TODO: replace
  governance:       new PublicKey('RWAgov...'),           // TODO: replace
  oracleAggregator: new PublicKey('RWAorac...'),          // TODO: replace
  appraisalOracle:  new PublicKey('RWAapprais...'),       // TODO: replace
  reserveOracle:    new PublicKey('RWAresrv...'),         // TODO: replace
  token2022:        new PublicKey('TokenzQdBNbLqP5VEhdkAS6EPFLC1PHnBqCXEpPxuEb'),
};
```

The Token-2022 program ID is the canonical Solana SPL Token-2022 address and does not change.

---

## 4. Module Coverage

The RWA Tokens platform supports three asset-class modules sharing a single nine-layer compliance backbone:

| Module | Asset Class | SDK Coverage in v1.0 |
|---|---|---|
| **Module 1: ST22 Digital Securities** | Global equities — Common Class B equity tokens | Full |
| **Module 2: Real Estate Tokens** | Income-producing commercial real estate via Nevada corporation pathway | Full + property-appraisal subclient |
| **Module 3: CORECM Tokens** | Royalty and project-equity instruments for mineral, oil, and gas operators | Full + reserve-attestation subclient |

The Transfer Hook (42 controls), custody verification, holding-period enforcement, CEDEX order placement, portfolio management, market data, and WebSocket subscriptions all operate uniformly across the three modules. Module-specific behavior is exposed through:

- The `module` discriminator on every token type (see [[Core Types](https://claude.ai/chat/4e62aa69-321c-4a25-a82a-9bfc924b89bd#5-core-types)](#5-core-types))
- The `client.equity` subclient for Module 1 issuer metadata, Common B authorization status, and corporate-action queries (see [[Section 9](https://claude.ai/chat/4e62aa69-321c-4a25-a82a-9bfc924b89bd#9-module-1-st22--equity-issuer-operations)](#9-module-1-st22--equity-issuer-operations))
- The `client.appraisal` subclient for Module 2 NAV / reappraisal cycle queries (see [[Section 10](https://claude.ai/chat/4e62aa69-321c-4a25-a82a-9bfc924b89bd#10-module-2-real-estate--property-appraisal)](#10-module-2-real-estate--property-appraisal))
- The `client.reserves` subclient for Module 3 SPE-PRMS reserve-attestation queries (see [[Section 11](https://claude.ai/chat/4e62aa69-321c-4a25-a82a-9bfc924b89bd#11-module-3-corecm--reserve-attestation)](#11-module-3-corecm--reserve-attestation))

When you are implementing against the SDK, you typically narrow on `mint.module` and route to the appropriate subclient or pricing model.

```typescript
import { isST22, isRealEstate, isCORECM } from '@rwa-tokens/sdk';

const mint = await client.markets.getMint(mintAddress);

if (isST22(mint))         { /* equity-specific UI */ }
else if (isRealEstate(mint)) { /* render NAV + reappraisal countdown */ }
else if (isCORECM(mint))     { /* render reserve attestation freshness */ }
```

---

## 5. Core Types

### Module Discriminator

```typescript
/** Asset-class module identifier */
type Module = 'M1' | 'M2' | 'M3';

/** Human-readable module names */
const MODULE_NAMES: Record<Module, string> = {
  M1: 'ST22 Digital Securities',
  M2: 'Real Estate Tokens',
  M3: 'CORECM Tokens',
};
```

### Token Types — Discriminated Union

```typescript
/** Common fields across all RWA Tokens mints */
interface RwaTokenMintBase {
  address:       PublicKey;
  symbol:        string;
  name:          string;
  decimals:      number;
  supply:        bigint;
  issuer:        PublicKey;       // Issuer authority
  transferHook:  PublicKey;       // RWA Tokens Transfer Hook program ID
  hookAttached:  boolean;         // true (always — irreversible)
  classification: 'Category1_ModelB_DigitalSecurity';
}

/** Module 1 — ST22 Digital Securities (global equities) */
interface ST22Mint extends RwaTokenMintBase {
  module: 'M1';
  metadata: {
    issuerName:    string;
    cusip:         string | null;
    commonBAuth:   string;        // Common B authorization reference
    listingVenue:  ListingVenue;  // 'OTC' | 'NASDAQ' | 'NYSE' | 'AMEX' | 'TSX' | 'LSE' | 'TYO' | 'HKEX' | 'Other'
    transferAgent: string;        // Issuer's transfer agent of record
  };
}

/** Module 2 — Real Estate Tokens */
interface RealEstateTokenMint extends RwaTokenMintBase {
  module: 'M2';
  metadata: {
    issuerName:        string;    // Property-holding Nevada corporation
    propertyAddress:   string;
    propertyType:      PropertyType;  // 'Office' | 'Retail' | 'Industrial' | 'Multifamily' | 'Mixed'
    nevadaEntityType:  'Corporation';
    conversionFromLLC: boolean;       // true if converted from Nevada LLC
    initialNAV:        bigint;        // NAV at mint (lamports of USDC, 6 decimals)
    fractionalizationPremiumBps: number;  // 2200 = +22%
    reappraisalCadence: ReappraisalCadence; // 'Quarterly' | 'SemiAnnual' | 'Annual'
  };
}

/** Module 3 — CORECM Tokens */
interface CORECMTokenMint extends RwaTokenMintBase {
  module: 'M3';
  metadata: {
    operatorName:      string;
    instrumentType:    'RoyaltyInterest' | 'ProjectEquityCommonB';
    asset:             'Mineral' | 'Oil' | 'Gas';
    tractIdentifier:   string;          // Tract / lease / well identifier
    jurisdiction:      string;          // U.S. state or international jurisdiction
    joaReference:      string | null;   // Joint Operating Agreement identifier
    reserveAttestation: {
      engineerName:    string;
      attestationDate: number;          // Unix timestamp
      attestationHash: string;          // SHA-256 of the SPE-PRMS report
      reserveCategory: 'Proved' | 'Probable' | 'Possible';
      reserveVolumeBOE: bigint;         // Barrels of oil equivalent
    };
  };
}

/** Discriminated union — every mint on the platform */
type RwaTokenMint = ST22Mint | RealEstateTokenMint | CORECMTokenMint;

/** Type narrowing helpers */
function isST22(mint: RwaTokenMint): mint is ST22Mint { return mint.module === 'M1'; }
function isRealEstate(mint: RwaTokenMint): mint is RealEstateTokenMint { return mint.module === 'M2'; }
function isCORECM(mint: RwaTokenMint): mint is CORECMTokenMint { return mint.module === 'M3'; }
```

### Transfer Hook Status

```typescript
/** Transfer Hook verification result — same shape across all modules */
interface TransferHookStatus {
  mint:              PublicKey;
  module:            Module;
  hookProgramId:     PublicKey;
  controlsActive:    42;            // Always 42
  bypassPossible:    false;         // Always false
  securityConfig:    SecurityConfig;
  isValid:           boolean;
}
```

### Trading Types

```typescript
/** Jurisdiction for holding period */
type Jurisdiction = 'US' | 'NonUS';

/** Order side */
type OrderSide = 'buy' | 'sell';

/** Order type */
type OrderType = 'market' | 'limit';

/** Order status */
type OrderStatus = 'open' | 'filled' | 'partially_filled' | 'cancelled' | 'expired';

/** Listing venue (Module 1 ST22 only) */
type ListingVenue = 'OTC' | 'NASDAQ' | 'NYSE' | 'AMEX' | 'TSX' | 'LSE' | 'TYO' | 'HKEX' | 'Other';

/** Property type (Module 2 only) */
type PropertyType = 'Office' | 'Retail' | 'Industrial' | 'Multifamily' | 'Mixed';

/** Reappraisal cadence (Module 2 only) */
type ReappraisalCadence = 'Quarterly' | 'SemiAnnual' | 'Annual';
```

### Account Types

```typescript
/** SecurityConfig PDA — one per mint, shared schema across modules */
interface SecurityConfig {
  mint:                      PublicKey;
  module:                    Module;     // 'M1' | 'M2' | 'M3'
  authority:                 PublicKey;  // 5-of-9 multi-sig
  version:                   number;     // Schema version (10)
  maxWalletPercent:          number;     // 499 = 4.99% (bps)
  maxSingleTransferPercent:  number;
  circuitBreakerThreshold:   number;     // 3000 = 30% (bps)
  circuitBreakerCooldown:    number;     // Seconds (86400)
  circuitBreakerTriggered:   boolean;
  circuitBreakerTriggeredAt: number | null;
  priceImpactMaxBps:         number;     // 200 = 2%
  referencePrice:            bigint;     // TWAP baseline (M1) | NAV (M2) | last attested price (M3)
  twapWindowSecs:            number;     // 1800 = 30 min (M1); inactive for M2/M3
  twapMinObservations:       number;     // 60 (immutable, M1 only)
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

/** Custody oracle state — module-specific custody artifact */
interface CustodyOracleState {
  mint:                  PublicKey;
  module:                Module;
  custodyBalance:        bigint;     // Empire-custodied backing units
  tokenSupply:           bigint;     // On-chain circulating supply
  ratio:                 number;     // Must be exactly 1.0
  attestationSlot:       bigint;
  attestationTimestamp:  number;
  empirePubkey:          PublicKey;
  ed25519Verified:       boolean;
  discrepancyDetected:   boolean;
  /** Custody artifact differs by module:
   *   M1 — Common Class B shares of equity issuer
   *   M2 — Common Class B shares of property-holding Nevada corporation
   *   M3 — Royalty assignment or project-equity Common B in operator
   */
  custodyArtifact: 'CommonB_Equity' | 'CommonB_PropertyCorp' | 'RoyaltyAssignment' | 'CommonB_Operator';
}

/** Holding period account — one per investor-mint pair */
interface HoldingPeriodAccount {
  beneficiary:        PublicKey;
  mint:               PublicKey;
  purchaseTimestamp:  number;        // Unix seconds
  jurisdiction:       Jurisdiction;
  holdingPeriodSecs:  number;
  isLocked:           boolean;
  unlockTimestamp:    number;        // Computed: purchaseTimestamp + holdingPeriodSecs
  secondsRemaining:   number;        // Computed: max(0, unlockTimestamp - now)
}
```

---

## 6. Transfer Hook Operations

The Transfer Hook (42 controls) is identical across all three modules. The hook verification, simulation, and eligibility-check operations work uniformly — the underlying control logic is module-agnostic at the protocol level.

### Verify Transfer Hook

Confirm a mint has the RWA Tokens Transfer Hook permanently attached.

```typescript
const status = await client.hooks.verify(mintAddress);

console.log(status.hookProgramId.toBase58());  // RWA Tokens hook program
console.log(status.controlsActive);             // 42
console.log(status.bypassPossible);             // false
console.log(status.module);                     // 'M1' | 'M2' | 'M3'
console.log(status.isValid);                    // true
```

### Get SecurityConfig

Read the full security configuration for a mint.

```typescript
const config = await client.hooks.getSecurityConfig(mintAddress);

console.log(config.module);                      // 'M1' | 'M2' | 'M3'
console.log(config.maxWalletPercent);            // 499 (4.99%)
console.log(config.priceImpactMaxBps);           // 200 (2%)
console.log(config.circuitBreakerTriggered);     // false
console.log(config.holdingPeriodConfig.enabled); // true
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

Verify if a wallet can receive tokens (passes investor verification controls 7–14). Eligibility is module-agnostic — the same KYC/AML/OFAC stack gates all three modules.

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

## 7. Custody Oracle

The custody oracle returns Empire Stock Transfer's Ed25519-signed attestation. The verification mechanism is identical across modules; the underlying custody artifact differs (see `CustodyOracleState.custodyArtifact`).

### Get Custody Attestation

```typescript
const custody = await client.custody.getAttestation(mintAddress);

console.log(custody.module);               // 'M1' | 'M2' | 'M3'
console.log(custody.custodyArtifact);      // 'CommonB_Equity' | 'CommonB_PropertyCorp' | etc.
console.log(custody.custodyBalance);       // 1_000_000_000n (Empire-custodied backing units)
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

console.log(verified.valid);         // boolean
console.log(verified.empirePubkey);  // PublicKey
console.log(verified.payload);       // CustodyAttestationPayload
console.log(verified.signature);     // Uint8Array (64 bytes)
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

## 8. Holding Period

Rule 144 (US, Reg D) and Reg S (non-US) holding periods are enforced uniformly across all three modules at the Solana runtime level.

### Get Holding Period Status

```typescript
const holding = await client.holdingPeriod.getStatus({
  mint:        mintAddress,
  beneficiary: investorWallet,
});

console.log(holding.jurisdiction);      // 'US' | 'NonUS'
console.log(holding.holdingPeriodSecs); // 15_778_800 (US) or 31_536_000 (non-US)
console.log(holding.purchaseTimestamp); // 1711929600
console.log(holding.unlockTimestamp);   // 1727708400
console.log(holding.isLocked);          // true
console.log(holding.secondsRemaining);  // 1572300

// Human-readable unlock date
console.log(holding.unlockDate);        // Date object
console.log(holding.unlockDateISO);     // '2026-09-30T00:00:00Z'
```

### Batch Holding Period Query

Check holding status across multiple mints (any combination of M1/M2/M3) for a single wallet.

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

```typescript
const [holdingPda, bump] = client.holdingPeriod.derivePDA(mintAddress, investorWallet);
// Seeds: [b"holding-period", mint, beneficiary]
```

---

## 9. Module 1: ST22 — Equity Issuer Operations

The `client.equity` subclient exposes Module 1-specific operations: structured access to ST22 issuer metadata, Common B authorization status verification, and historical / real-time corporate action queries (dividends, splits, reverse splits, special distributions, authorization updates). **This subclient is only valid for Module 1 mints.** Calling it on Module 2 or Module 3 mints throws `ModuleMismatchError`.

### Get Issuer Metadata

Returns structured metadata for the ST22 mint's underlying equity issuer.

```typescript
const issuer = await client.equity.getIssuerMetadata(st22Mint);

console.log(issuer.issuerName);            // 'Acme Corp'
console.log(issuer.cusip);                 // '00770F104' or null
console.log(issuer.listingVenue);          // 'OTC' | 'NASDAQ' | 'NYSE' | 'AMEX' | 'TSX' | 'LSE' | 'TYO' | 'HKEX' | 'Other'
console.log(issuer.transferAgent);         // 'Pacific Stock Transfer'
console.log(issuer.commonBAuthRef);        // Board resolution reference
console.log(issuer.commonBAuthDate);       // Unix timestamp of authorization
console.log(issuer.authorizedShares);      // bigint — board-authorized Common B
console.log(issuer.outstandingTokens);     // bigint — current on-chain supply (== custodyBalance)
console.log(issuer.headroom);              // bigint — authorized minus outstanding
```

### Verify Common B Authorization Status

The Layer 6 oversight stack continuously verifies that on-chain ST22 issuance does not exceed the issuer's board-approved Common B authorization. This call returns the current authorization state.

```typescript
const auth = await client.equity.getCommonBAuthStatus(st22Mint);

console.log(auth.isActive);               // boolean
console.log(auth.authorizedShares);       // bigint
console.log(auth.boardResolutionRef);     // string
console.log(auth.authorizationDate);      // Unix timestamp
console.log(auth.lastVerifiedSlot);       // bigint
console.log(auth.disposition);            // 'Active' | 'PendingRenewal' | 'Expired'
```

### Get Corporate Actions

Returns historical corporate actions affecting an ST22 mint. Action types include dividends, stock splits, reverse splits, special distributions, and authorization updates. Optional `type` filter narrows to a single action class.

```typescript
const actions = await client.equity.getCorporateActions(st22Mint, {
  from: Math.floor(Date.now() / 1000) - 365 * 86400,  // last year
  to:   Math.floor(Date.now() / 1000),
  type: 'Dividend',  // Optional — filter by action type
});

for (const action of actions) {
  console.log(`${action.date} [${action.type}]: ${action.description}`);
  console.log(`  Effective slot: ${action.effectiveSlot}`);
  console.log(`  Recipient count: ${action.recipientCount}`);

  if (action.type === 'Dividend' && action.distributionTxSignature) {
    console.log(`  Per-token amount: ${action.perTokenAmount}`);
    console.log(`  Total distribution: ${action.distributionAmount} (USDC)`);
    console.log(`  TX: ${action.distributionTxSignature}`);
  }

  if (action.type === 'Split' || action.type === 'ReverseSplit') {
    console.log(`  Ratio: ${action.ratioNumerator}:${action.ratioDenominator}`);
  }
}
```

**`CorporateActionType`:**

```typescript
type CorporateActionType =
  | 'Dividend'
  | 'Split'
  | 'ReverseSplit'
  | 'SpecialDistribution'
  | 'AuthorizationUpdate';
```

### Subscribe to Issuer Events

Real-time notification when a corporate action is anchored on-chain or when the Common B authorization changes.

```typescript
const unsubscribe = client.equity.watchIssuerEvents(st22Mint, (event) => {
  switch (event.type) {
    case 'Dividend':
      console.log(`Dividend declared: ${event.perTokenAmount} per token`);
      console.log(`  Effective slot: ${event.effectiveSlot}`);
      break;
    case 'Split':
    case 'ReverseSplit':
      console.log(`${event.type}: ${event.ratioNumerator}:${event.ratioDenominator}`);
      break;
    case 'AuthorizationUpdate':
      console.log(`Authorization updated to ${event.newAuthorizedShares} shares`);
      break;
  }
});
```

---

## 10. Module 2: Real Estate — Property Appraisal

The `client.appraisal` subclient exposes Module 2-specific operations: NAV reference price, last appraisal artifact, reappraisal-cycle freshness, and reappraisal-event subscriptions. **This subclient is only valid for Module 2 mints.** Calling it on Module 1 or Module 3 mints throws `ModuleMismatchError`.

### Get Current NAV

```typescript
const nav = await client.appraisal.getCurrentNAV(realEstateMint);

console.log(nav.referenceNAV);         // bigint (USDC lamports, 6 decimals)
console.log(nav.lastAppraisalDate);    // Unix timestamp
console.log(nav.cadence);              // 'Quarterly' | 'SemiAnnual' | 'Annual'
console.log(nav.nextReappraisalDate);  // Unix timestamp of next scheduled appraisal
console.log(nav.daysUntilReappraisal); // number
console.log(nav.appraiserName);        // string
```

### Get Last Appraisal Artifact

```typescript
const artifact = await client.appraisal.getLastArtifact(realEstateMint);

console.log(artifact.appraiserName);   // Independent appraiser identity
console.log(artifact.appraisalDate);   // Unix timestamp
console.log(artifact.attestedNAV);     // bigint
console.log(artifact.documentHash);    // SHA-256 of the appraisal report
console.log(artifact.signature);       // Ed25519 signature on the hash
console.log(artifact.signatureValid);  // boolean — independently verified
```

### Check Reappraisal Freshness

The Layer 2 circuit breakers operate against the most recent appraisal NAV. Stale appraisals (past the configured cadence with no refresh) trigger heightened oversight at Layer 6 — though they do not by themselves halt transfers.

```typescript
const freshness = await client.appraisal.checkFreshness(realEstateMint);

console.log(freshness.isFresh);             // boolean
console.log(freshness.daysSinceAppraisal);  // number
console.log(freshness.cadenceWindowDays);   // 90 (Quarterly), 180 (SemiAnnual), 365 (Annual)
console.log(freshness.daysOverdue);         // number, 0 if within cadence
console.log(freshness.disposition);         // 'Fresh' | 'Approaching' | 'Overdue'
```

### Subscribe to Reappraisal Events

Real-time notification when an independent appraisal is anchored on-chain and the NAV reference is updated.

```typescript
const unsubscribe = client.appraisal.watchReappraisal(realEstateMint, (event) => {
  console.log(`New NAV: ${event.newNAV}`);
  console.log(`Previous NAV: ${event.previousNAV}`);
  console.log(`Change: ${event.changePercent}%`);
  console.log(`Appraiser: ${event.appraiserName}`);
  console.log(`Effective slot: ${event.attestationSlot}`);
});
```

---

## 11. Module 3: CORECM — Reserve Attestation

The `client.reserves` subclient exposes Module 3-specific operations: SPE-PRMS-compliant reserve attestation queries, production-report ingestion status, and JOA-aware distribution waterfall preview. **This subclient is only valid for Module 3 mints.** Calling it on Module 1 or Module 2 mints throws `ModuleMismatchError`.

### Get Latest Reserve Attestation

```typescript
const attestation = await client.reserves.getLatestAttestation(corecmMint);

console.log(attestation.engineerName);     // Independent reserve engineer
console.log(attestation.attestationDate);  // Unix timestamp
console.log(attestation.documentHash);     // SHA-256 of the SPE-PRMS report
console.log(attestation.signature);        // Ed25519 signature
console.log(attestation.signatureValid);   // boolean — independently verified
console.log(attestation.reserveCategory);  // 'Proved' | 'Probable' | 'Possible'
console.log(attestation.reserveVolumeBOE); // bigint — barrels of oil equivalent
console.log(attestation.attestationQuarter); // 'Q1-2026', 'Q2-2026', etc.
```

### Check Attestation Freshness

CORECM tokens require quarterly attestations. Attestations stale by more than 2 quarters trigger transfer halts via Layer 6 fail-safe behavior.

```typescript
const freshness = await client.reserves.checkFreshness(corecmMint);

console.log(freshness.isFresh);                   // boolean
console.log(freshness.daysSinceAttestation);      // number
console.log(freshness.quartersSinceAttestation);  // number
console.log(freshness.disposition);               // 'Fresh' | 'Approaching' | 'Overdue' | 'CriticalHaltImminent'
console.log(freshness.transferHaltAt);            // Unix timestamp when halt triggers (>2 quarters stale)
```

### Get Production Report Status

```typescript
const reports = await client.reserves.getProductionReports(corecmMint, {
  fromDate: Math.floor(Date.now() / 1000) - 90 * 86400,  // last 90 days
});

for (const report of reports) {
  console.log(`Period: ${report.periodStart} → ${report.periodEnd}`);
  console.log(`  Production (BOE): ${report.productionVolumeBOE}`);
  console.log(`  Gross revenue: ${report.grossRevenue}`);
  console.log(`  Distribution triggered: ${report.distributionTriggered}`);
  console.log(`  Distribution amount: ${report.distributionAmount} (USDC)`);
  console.log(`  Distribution tx: ${report.distributionTxSignature}`);
}
```

### Preview JOA-Aware Distribution Waterfall

Show how a future production report would distribute across token holders given the encoded Joint Operating Agreement waterfall logic. Useful for investor-facing UIs that display expected distributions.

```typescript
const waterfall = await client.reserves.previewWaterfall({
  mint:                  corecmMint,
  hypotheticalGrossRevenue: 1_000_000n * 1_000_000n,  // $1M USDC, 6 decimals
});

console.log(waterfall.layers);
// Array of waterfall steps:
//   - { name: 'Lifting costs',         amount: ..., recipientType: 'Operator' }
//   - { name: 'Working interest',      amount: ..., recipientType: 'TokenHolders' }
//   - { name: 'Royalty waterfall',     amount: ..., recipientType: 'TokenHolders' }
//   - { name: 'Operator carry',        amount: ..., recipientType: 'Operator' }
//   - { name: 'Token holder net',      amount: ..., recipientType: 'TokenHolders' }

console.log(waterfall.netToTokenHolders); // bigint — final net after JOA waterfall
console.log(waterfall.perTokenAmount);    // bigint — amount per token at current supply
```

### Subscribe to Production / Attestation Events

```typescript
const unsubscribe = client.reserves.watchEvents(corecmMint, (event) => {
  switch (event.type) {
    case 'AttestationAnchored':
      console.log(`New SPE-PRMS attestation: ${event.documentHash}`);
      break;
    case 'ProductionReport':
      console.log(`Production report: ${event.productionVolumeBOE} BOE`);
      break;
    case 'DistributionExecuted':
      console.log(`Distribution: ${event.totalDistribution} USDC to ${event.recipientCount} holders`);
      break;
  }
});
```

---

## 12. CEDEX Trading

All CEDEX trading operations require an authenticated wallet that has passed Empire Stock Transfer KYC/KYB verification. CEDEX trades all three modules through a uniform order interface — module-specific behavior (NAV reference for M2, attestation gating for M3) is handled transparently by the protocol.

### Place Order

```typescript
// Module 1 — Market buy of an ST22 equity token
const equityOrder = await client.cedex.placeOrder({
  mint:        st22MintAddress,
  side:        'buy',
  type:        'market',
  amount:      50_000_000n,   // raw token amount with decimals
  slippageBps: 100,            // 1% max slippage
});

// Module 2 — Limit sell of a Real Estate Token at NAV +5%
const reOrder = await client.cedex.placeOrder({
  mint:        realEstateMintAddress,
  side:        'sell',
  type:        'limit',
  amount:      100_000_000n,
  limitPrice:  /* USDC per token */ navPlus5Percent,
  expiry:      Math.floor(Date.now() / 1000) + 86400,
});

// Module 3 — Market buy of a CORECM royalty token
const corecmOrder = await client.cedex.placeOrder({
  mint:        corecmMintAddress,
  side:        'buy',
  type:        'market',
  amount:      25_000_000n,
  slippageBps: 200,
});

console.log(equityOrder.orderId);
console.log(equityOrder.module);             // 'M1'
console.log(equityOrder.status);             // 'filled'
console.log(equityOrder.executedAmount);     // bigint
console.log(equityOrder.executedPrice);      // number (USDC per token)
console.log(equityOrder.txSignature);        // Solana transaction signature
console.log(equityOrder.complianceCheck);    // 'passed'
console.log(equityOrder.controlsExecuted);   // 42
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
  module: 'M2',          // Optional — filter by module
});

for (const order of orders) {
  console.log(`${order.orderId} [${order.module}]: ${order.side} ${order.amount} @ ${order.limitPrice}`);
}
```

### Estimate Swap Output

Preview a swap without executing — returns expected output, price impact, and fee breakdown.

```typescript
const estimate = await client.cedex.estimateSwap({
  mint:        mintAddress,
  side:        'buy',
  inputAmount: 10_000_000_000n,  // 10,000 USDC (6 decimals)
});

console.log(estimate.module);           // 'M1' | 'M2' | 'M3'
console.log(estimate.outputAmount);     // bigint — tokens received
console.log(estimate.effectivePrice);   // number — USDC per token
console.log(estimate.priceImpactBps);   // number — basis points impact
console.log(estimate.fee);              // { total: bigint, pool: bigint, ... }
console.log(estimate.wouldTriggerCircuitBreaker);  // boolean

// Fee breakdown (uniform across modules)
console.log(estimate.fee.totalBps);    // 500 (5%)
console.log(estimate.fee.poolBps);     // 44 (0.44% → Global Pool, permanently locked)
console.log(estimate.fee.issuerBps);   // 200 (2% → issuer treasury)
console.log(estimate.fee.stakingBps);  // 150 (1.5% → GROO staking pool)
console.log(estimate.fee.protocolBps); // 106 (1.06% → protocol operations)

// For Module 2 (Real Estate), additional NAV context:
if (estimate.module === 'M2') {
  console.log(estimate.navReference);          // bigint — current NAV
  console.log(estimate.priceVsNAVBps);          // number — premium/discount to NAV
  console.log(estimate.daysUntilReappraisal);  // number
}

// For Module 3 (CORECM), attestation context:
if (estimate.module === 'M3') {
  console.log(estimate.attestationDisposition); // 'Fresh' | 'Approaching' | 'Overdue'
  console.log(estimate.daysSinceAttestation);   // number
}
```

---

## 13. Portfolio Management

Returns all RWA Tokens holdings for a wallet across all three modules with holding period status.

### Get Portfolio

```typescript
const portfolio = await client.portfolio.get(myWallet);

for (const position of portfolio.positions) {
  console.log(`[${position.module}] ${position.symbol}: ${position.balance} tokens`);
  console.log(`  Value: ${position.valueUSDC} USDC`);
  console.log(`  Locked: ${position.isLocked}`);
  console.log(`  Unlock: ${position.unlockDateISO ?? 'unlocked'}`);
  console.log(`  Jurisdiction: ${position.jurisdiction}`);
  console.log(`  Custody verified: ${position.custodyVerified}`);
  console.log(`  % of supply: ${position.percentOfSupply}%`);

  // Module-specific position context
  if (position.module === 'M2') {
    console.log(`  NAV reference: ${position.navReference}`);
    console.log(`  Days to reappraisal: ${position.daysUntilReappraisal}`);
  }
  if (position.module === 'M3') {
    console.log(`  Reserve attestation: ${position.attestationDisposition}`);
    console.log(`  Last distribution: ${position.lastDistributionAmount}`);
  }
}

console.log(`Total positions: ${portfolio.positions.length}`);
console.log(`  Module 1 (ST22): ${portfolio.byModule.M1.length}`);
console.log(`  Module 2 (RE):   ${portfolio.byModule.M2.length}`);
console.log(`  Module 3 (CORECM): ${portfolio.byModule.M3.length}`);
console.log(`Total value: ${portfolio.totalValueUSDC} USDC`);
console.log(`Locked positions: ${portfolio.lockedCount}`);
console.log(`Tradeable positions: ${portfolio.tradeableCount}`);
```

### Get Position Detail

```typescript
const position = await client.portfolio.getPosition({
  wallet: myWallet,
  mint:   mintAddress,
});

console.log(position.module);             // 'M1' | 'M2' | 'M3'
console.log(position.balance);            // bigint
console.log(position.holdingPeriod);      // HoldingPeriodAccount
console.log(position.custodyAttestation); // CustodyOracleState
console.log(position.securityConfig);     // SecurityConfig
```

---

## 14. Market Data

### List Markets

```typescript
// All markets across all modules
const markets = await client.markets.list();

// Filter by module
const equityMarkets    = await client.markets.list({ module: 'M1' });
const realEstateMarkets = await client.markets.list({ module: 'M2' });
const corecmMarkets    = await client.markets.list({ module: 'M3' });

for (const market of markets) {
  console.log(`[${market.module}] ${market.symbol}: $${market.price} | Vol: ${market.volume24h}`);
  console.log(`  Mint: ${market.mint}`);
  console.log(`  Issuer: ${market.issuerName}`);
  console.log(`  Pool depth: ${market.poolDepthUSDC} USDC`);
}
```

### Get Mint Detail

Returns the typed `RwaTokenMint` for a given mint address (use type narrowing to access module-specific metadata).

```typescript
const mint = await client.markets.getMint(mintAddress);

if (isST22(mint)) {
  console.log(`Equity issuer: ${mint.metadata.issuerName}`);
  console.log(`Listing venue: ${mint.metadata.listingVenue}`);
  console.log(`CUSIP: ${mint.metadata.cusip ?? '—'}`);
}

if (isRealEstate(mint)) {
  console.log(`Property: ${mint.metadata.propertyAddress}`);
  console.log(`Type: ${mint.metadata.propertyType}`);
  console.log(`Initial NAV: ${mint.metadata.initialNAV}`);
}

if (isCORECM(mint)) {
  console.log(`Operator: ${mint.metadata.operatorName}`);
  console.log(`Asset: ${mint.metadata.asset}`);
  console.log(`Reserve volume (BOE): ${mint.metadata.reserveAttestation.reserveVolumeBOE}`);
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
  from:     Math.floor(Date.now() / 1000) - 86400,  // 24h ago
  to:       Math.floor(Date.now() / 1000),
});

for (const c of candles) {
  console.log(`${c.timestamp}: O=${c.open} H=${c.high} L=${c.low} C=${c.close} V=${c.volume}`);
}
```

---

## 15. WebSocket Subscriptions

Real-time data via WebSocket connection to CEDEX. Available for all three modules.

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
  console.log(`[${attestation.module}] Ratio: ${attestation.ratio}`);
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

### Subscribe to Module 1 Issuer Events

```typescript
client.ws.subscribeIssuerEvents(st22Mint, (event) => {
  switch (event.type) {
    case 'Dividend':
      console.log(`Dividend: ${event.perTokenAmount} per token`);
      break;
    case 'Split':
    case 'ReverseSplit':
      console.log(`${event.type}: ${event.ratioNumerator}:${event.ratioDenominator}`);
      break;
    case 'AuthorizationUpdate':
      console.log(`New authorization: ${event.newAuthorizedShares}`);
      break;
  }
});
```

### Subscribe to Module 2 Reappraisal Events

```typescript
client.ws.subscribeReappraisal(realEstateMint, (event) => {
  console.log(`New NAV: ${event.newNAV} (was ${event.previousNAV})`);
  console.log(`Change: ${event.changePercent}%`);
});
```

### Subscribe to Module 3 Reserve / Production Events

```typescript
client.ws.subscribeReserveEvents(corecmMint, (event) => {
  console.log(`Event: ${event.type}`);  // 'AttestationAnchored' | 'ProductionReport' | 'DistributionExecuted'
});
```

### Disconnect

```typescript
client.ws.disconnect();
```

---

## 16. Error Handling

### RwaTokensError Class

All SDK errors extend `RwaTokensError` with structured error data.

```typescript
import { RwaTokensError, TransferHookError, ModuleMismatchError } from '@rwa-tokens/sdk';

try {
  await client.cedex.placeOrder({ /* ... */ });
} catch (error) {
  if (error instanceof TransferHookError) {
    console.log(error.code);        // 6024
    console.log(error.name);        // 'TokensLocked'
    console.log(error.message);     // 'Tokens locked — Rule 144 (6mo) / Reg S (12mo) not elapsed'
    console.log(error.controlId);   // 'HP-24'
    console.log(error.category);    // 'HoldingPeriod'
    console.log(error.details);     // { secondsRemaining, jurisdiction, unlockTimestamp }
    console.log(error.recoverable); // true (will unlock after holding period)
  }

  if (error instanceof ModuleMismatchError) {
    console.log(error.expected);  // 'M2'
    console.log(error.actual);    // 'M1'
    console.log(error.message);   // 'appraisal subclient called on Module 1 mint — use client.markets instead'
  }
}
```

### Error Code Registry

| Code | Name | Category | Recoverable | Action |
|---|---|---|---|---|
| 6001 | CustodyDiscrepancy | Custody | No — system-level | Wait for oracle consensus. Contact platform support. |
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

### SDK-Level Errors (Not On-Chain)

| Class | Description |
|---|---|
| `ModuleMismatchError` | Subclient called on wrong module (e.g., `client.appraisal` on Module 1 mint). |
| `RpcRateLimitError` | RPC rate limit exceeded; SDK auto-retries with backoff. Surface only after `maxRetries`. |
| `OracleStaleError` | Module-specific oracle (M2 appraisal, M3 reserve attestation) past acceptable freshness window. |

### Error Recovery Pattern

```typescript
import { RwaTokensError, TransferHookError, isRetryable } from '@rwa-tokens/sdk';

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

## 17. Utilities

### PDA Derivation

```typescript
import { derivePDA } from '@rwa-tokens/sdk';

// SecurityConfig PDA — same across all modules
const [securityConfig, bump] = derivePDA.securityConfig(mintAddress);
// Seeds: [b"security-config", mint]

// HoldingPeriodAccount PDA — same across all modules
const [holdingPeriod, bump] = derivePDA.holdingPeriod(mintAddress, beneficiaryWallet);
// Seeds: [b"holding-period", mint, beneficiary]

// CustodyOracle PDA — same across all modules
const [custodyOracle, bump] = derivePDA.custodyOracle(mintAddress);
// Seeds: [b"custody-oracle", mint]

// OFACOracle PDA — global (one for the platform)
const [ofacOracle, bump] = derivePDA.ofacOracle();
// Seeds: [b"ofac-oracle"]

// AMLOracle PDA — per wallet
const [amlOracle, bump] = derivePDA.amlOracle(walletAddress);
// Seeds: [b"aml-oracle", wallet]

// Module 1: CommonBAuthAccount PDA — per ST22 mint
const [commonBAuth, bump] = derivePDA.commonBAuthAccount(st22Mint);
// Seeds: [b"common-b-auth", mint]

// Module 2: AppraisalOracle PDA — per real-estate mint
const [appraisalOracle, bump] = derivePDA.appraisalOracle(realEstateMint);
// Seeds: [b"appraisal-oracle", mint]

// Module 3: ReserveOracle PDA — per CORECM mint
const [reserveOracle, bump] = derivePDA.reserveOracle(corecmMint);
// Seeds: [b"reserve-oracle", mint]
```

### Format Helpers

```typescript
import { format } from '@rwa-tokens/sdk';

format.bpsToPercent(499);                    // '4.99%'
format.bpsToPercent(200);                    // '2.00%'
format.usdcToHuman(10_000_000n);             // '10.00 USDC'
format.tokenAmount(1_000_000_000n, 9);       // '1.000000000'
format.holdingPeriod(15_778_800);            // '6 months (Rule 144)'
format.holdingPeriod(31_536_000);            // '12 months (Reg S)'
format.secondsToHuman(1572300);              // '18d 4h 45m'
format.controlId(24);                        // 'HP-24'
format.errorCode(6024);                      // 'TokensLocked (6024): Holding Period'
format.module('M1');                         // 'ST22 Digital Securities'
format.module('M2');                         // 'Real Estate Tokens'
format.module('M3');                         // 'CORECM Tokens'
```

### Anchor IDL

Access the raw Anchor IDL for advanced use cases.

```typescript
import { IDL } from '@rwa-tokens/sdk';

const hookIdl       = IDL.transferHook;
const ammIdl        = IDL.amm;
const equityIdl     = IDL.commonBAuth;       // Module 1
const appraisalIdl  = IDL.appraisalOracle;   // Module 2
const reserveIdl    = IDL.reserveOracle;     // Module 3

// Use with Anchor Program
import { Program } from '@coral-xyz/anchor';
const hookProgram = new Program(hookIdl, programId, provider);
```

---

## 18. Security Best Practices

### Wallet Key Management

```typescript
// NEVER hardcode private keys
// ❌ Bad
const wallet = Keypair.fromSecretKey(new Uint8Array([1, 2, 3, /* ... */]));

// ✅ Use environment variables
const wallet = Keypair.fromSecretKey(
  Uint8Array.from(JSON.parse(process.env.WALLET_PRIVATE_KEY!))
);

// ✅ Use Ledger hardware wallet for institutional operations
import { LedgerWallet } from '@rwa-tokens/sdk/ledger';
const wallet = await LedgerWallet.connect();
```

### Transaction Verification

```typescript
// Always verify Transfer Hook status before interacting with a mint
const status = await client.hooks.verify(mintAddress);
if (!status.isValid || status.controlsActive !== 42) {
  throw new Error('Mint does not have valid RWA Tokens Transfer Hook');
}

// Always verify custody before trading
const custody = await client.custody.getAttestation(mintAddress);
if (custody.ratio !== 1.0 || custody.discrepancyDetected) {
  throw new Error('Custody discrepancy — do not trade');
}

// Module 1: Verify Common B authorization is current before placing equity orders
if (status.module === 'M1') {
  const auth = await client.equity.getCommonBAuthStatus(mintAddress);
  if (!auth.isActive) {
    throw new Error('Common B authorization expired or pending renewal');
  }
}

// Module 2: Verify NAV freshness before placing real-estate orders
if (status.module === 'M2') {
  const freshness = await client.appraisal.checkFreshness(mintAddress);
  if (freshness.disposition === 'Overdue') {
    console.warn('NAV reference is past reappraisal cadence — pricing may be stale');
  }
}

// Module 3: Verify reserve attestation freshness before placing CORECM orders
if (status.module === 'M3') {
  const freshness = await client.reserves.checkFreshness(mintAddress);
  if (freshness.disposition === 'CriticalHaltImminent') {
    throw new Error('Reserve attestation past acceptable freshness — transfers will halt');
  }
}
```

### Rate Limiting

```typescript
// SDK enforces rate limits to prevent RPC throttling
// Default: 100 requests/second, 50 sendTransaction/second
const client = new RwaTokensClient({
  network: 'mainnet-beta',
  rateLimits: {
    requestsPerSecond: 100,
    sendTxPerSecond:   50,
  },
});
```

---

## 19. Network Configuration

### Devnet

```typescript
const client = new RwaTokensClient({
  network: 'devnet',
  rpcEndpoint: 'https://devnet.helius-rpc.com/?api-key=YOUR_KEY',
});

// Devnet has same program structure but uses test oracle data
// Custody oracle returns simulated Empire attestations
// OFAC oracle uses test SDN list
// AML oracle returns configurable test scores
// Module 2: appraisal oracle returns scripted reappraisal cycles
// Module 3: reserve oracle returns synthetic SPE-PRMS attestations
```

### Mainnet

```typescript
const client = new RwaTokensClient({
  network: 'mainnet-beta',
  rpcEndpoint: 'https://mainnet.helius-rpc.com/?api-key=YOUR_KEY',
  jitoEnabled: true,    // MEV protection for production trades
  commitment: 'confirmed',
  priorityFee: 'auto',  // Dynamic Jito tip
});
```

### Localnet (Development)

```typescript
const client = new RwaTokensClient({
  network: 'localnet',
  rpcEndpoint: 'http://localhost:8899',
});

// Deploy local programs first:
// anchor deploy --provider.cluster localnet
```

---

## 20. Examples

### Example 1: Verify a Token Across Any Module

```typescript
import { RwaTokensClient, isST22, isRealEstate, isCORECM } from '@rwa-tokens/sdk';
import { PublicKey } from '@solana/web3.js';

const client = new RwaTokensClient({ network: 'mainnet-beta' });
const mintAddress = new PublicKey('7xK...');

// 1. Verify Transfer Hook is attached (uniform across modules)
const hook = await client.hooks.verify(mintAddress);
console.log(`Module: ${hook.module}`);
console.log(`Hook active: ${hook.isValid}`);
console.log(`Controls: ${hook.controlsActive}`);
console.log(`Bypass possible: ${hook.bypassPossible}`);

// 2. Check custody attestation (uniform across modules)
const custody = await client.custody.getAttestation(mintAddress);
console.log(`Custody artifact: ${custody.custodyArtifact}`);
console.log(`Backing units: ${custody.custodyBalance}`);
console.log(`Token supply: ${custody.tokenSupply}`);
console.log(`1:1 ratio: ${custody.ratio === 1.0}`);
console.log(`Ed25519 verified: ${custody.ed25519Verified}`);

// 3. Read security config (uniform across modules)
const config = await client.hooks.getSecurityConfig(mintAddress);
console.log(`Module: ${config.module}`);
console.log(`Max wallet: ${config.maxWalletPercent / 100}%`);
console.log(`Price impact limit: ${config.priceImpactMaxBps / 100}%`);
console.log(`Circuit breaker: ${config.circuitBreakerTriggered ? 'ACTIVE' : 'normal'}`);

// 4. Module-specific deep-dive
const mint = await client.markets.getMint(mintAddress);

if (isST22(mint)) {
  const issuer = await client.equity.getIssuerMetadata(mintAddress);
  console.log(`Equity issuer: ${issuer.issuerName} (${issuer.listingVenue})`);
  console.log(`Transfer agent: ${issuer.transferAgent}`);
  console.log(`Authorized: ${issuer.authorizedShares}, Outstanding: ${issuer.outstandingTokens}`);
  console.log(`Headroom: ${issuer.headroom}`);
}
else if (isRealEstate(mint)) {
  const nav = await client.appraisal.getCurrentNAV(mintAddress);
  console.log(`Real estate: ${mint.metadata.propertyAddress}`);
  console.log(`Current NAV: ${nav.referenceNAV}`);
  console.log(`Days to next reappraisal: ${nav.daysUntilReappraisal}`);
}
else if (isCORECM(mint)) {
  const attestation = await client.reserves.getLatestAttestation(mintAddress);
  console.log(`Operator: ${mint.metadata.operatorName}`);
  console.log(`Reserve volume: ${attestation.reserveVolumeBOE} BOE`);
  console.log(`Last attestation: ${attestation.attestationQuarter}`);
}
```

### Example 2: Check Holding Period Before Selling (Any Module)

```typescript
import { RwaTokensClient, TransferHookError } from '@rwa-tokens/sdk';

const client = new RwaTokensClient({ network: 'mainnet-beta', wallet });

const holding = await client.holdingPeriod.getStatus({
  mint:        mintAddress,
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
    mint:        mintAddress,
    side:        'sell',
    type:        'market',
    amount:      holding.balance,
    slippageBps: 100,
  });
  console.log(`Sold: TX ${order.txSignature}`);
}
```

### Example 3: Real Estate Token — Pre-Trade NAV Check

```typescript
import { RwaTokensClient, isRealEstate } from '@rwa-tokens/sdk';

const client = new RwaTokensClient({ network: 'mainnet-beta', wallet });

const mint = await client.markets.getMint(realEstateMintAddress);
if (!isRealEstate(mint)) throw new Error('Not a Module 2 token');

// Get current NAV reference
const nav = await client.appraisal.getCurrentNAV(realEstateMintAddress);
console.log(`Current NAV: ${nav.referenceNAV}`);
console.log(`Reappraisal cadence: ${nav.cadence}`);
console.log(`Next reappraisal: ${nav.daysUntilReappraisal} days`);

// Check freshness disposition
const freshness = await client.appraisal.checkFreshness(realEstateMintAddress);
if (freshness.disposition === 'Overdue') {
  console.warn('NAV is overdue for reappraisal — pricing may be stale');
}

// Estimate the trade vs current NAV
const estimate = await client.cedex.estimateSwap({
  mint:        realEstateMintAddress,
  side:        'buy',
  inputAmount: 100_000_000n,  // 100 USDC
});

if (estimate.module === 'M2') {
  console.log(`Effective price: ${estimate.effectivePrice}`);
  console.log(`Premium/discount to NAV: ${estimate.priceVsNAVBps} bps`);
}

// Place limit order at NAV +2%
const navPlus2 = nav.referenceNAV * 102n / 100n;
const order = await client.cedex.placeOrder({
  mint:       realEstateMintAddress,
  side:       'buy',
  type:       'limit',
  amount:     1_000_000n,
  limitPrice: Number(navPlus2),
  expiry:     Math.floor(Date.now() / 1000) + 7 * 86400,  // 7 days
});

console.log(`Order placed: ${order.orderId}`);
```

### Example 4: CORECM Token — Reserve Attestation + Distribution Preview

```typescript
import { RwaTokensClient, isCORECM } from '@rwa-tokens/sdk';

const client = new RwaTokensClient({ network: 'mainnet-beta', wallet });

const mint = await client.markets.getMint(corecmMintAddress);
if (!isCORECM(mint)) throw new Error('Not a Module 3 token');

// Get latest reserve attestation
const attestation = await client.reserves.getLatestAttestation(corecmMintAddress);
console.log(`Engineer: ${attestation.engineerName}`);
console.log(`Quarter: ${attestation.attestationQuarter}`);
console.log(`Reserve category: ${attestation.reserveCategory}`);
console.log(`Reserve volume: ${attestation.reserveVolumeBOE} BOE`);
console.log(`SPE-PRMS hash: ${attestation.documentHash}`);
console.log(`Signature valid: ${attestation.signatureValid}`);

// Check freshness
const freshness = await client.reserves.checkFreshness(corecmMintAddress);
if (freshness.disposition === 'CriticalHaltImminent') {
  throw new Error(`Attestation overdue — transfer halt at ${freshness.transferHaltAt}`);
}

// Preview the distribution waterfall against $1M hypothetical revenue
const waterfall = await client.reserves.previewWaterfall({
  mint:                     corecmMintAddress,
  hypotheticalGrossRevenue: 1_000_000n * 1_000_000n,  // 1M USDC
});

for (const layer of waterfall.layers) {
  console.log(`${layer.name}: ${layer.amount} → ${layer.recipientType}`);
}

console.log(`Net to token holders: ${waterfall.netToTokenHolders}`);
console.log(`Per token: ${waterfall.perTokenAmount}`);

// Get production reports for the past 90 days
const reports = await client.reserves.getProductionReports(corecmMintAddress, {
  fromDate: Math.floor(Date.now() / 1000) - 90 * 86400,
});

for (const report of reports) {
  console.log(`Period ${report.periodStart}–${report.periodEnd}: ${report.productionVolumeBOE} BOE`);
  if (report.distributionTriggered) {
    console.log(`  Distributed ${report.distributionAmount} USDC (TX ${report.distributionTxSignature})`);
  }
}
```

### Example 5: Real-Time Custody + Reappraisal Monitoring

```typescript
import { RwaTokensClient } from '@rwa-tokens/sdk';

const client = new RwaTokensClient({ network: 'mainnet-beta' });
await client.ws.connect();

// Monitor custody attestations across all modules
client.ws.subscribeCustody(mintAddress, (attestation) => {
  const { module, custodyBalance, tokenSupply, ratio, ed25519Verified } = attestation;

  if (ratio !== 1.0 || !ed25519Verified) {
    console.error(`[ALERT] [${module}] Custody issue on ${mintAddress}`);
    console.error(`  Backing: ${custodyBalance}, Supply: ${tokenSupply}, Ratio: ${ratio}`);
  }
});

// Module 2: Watch for reappraisal events
client.ws.subscribeReappraisal(realEstateMint, (event) => {
  console.log(`[M2 REAPPRAISAL] ${event.previousNAV} → ${event.newNAV} (${event.changePercent}%)`);
});

// Module 3: Watch for production reports and distributions
client.ws.subscribeReserveEvents(corecmMint, (event) => {
  if (event.type === 'DistributionExecuted') {
    console.log(`[M3 DISTRIBUTION] ${event.totalDistribution} USDC paid to ${event.recipientCount} holders`);
  }
});

// Monitor circuit breaker events (uniform across modules)
client.ws.subscribeCircuitBreaker(mintAddress, (event) => {
  console.warn(`[BREAKER] ${event.type} triggered on ${mintAddress}`);
  console.warn(`  Cooldown: ${event.cooldownSecs}s`);
});
```

### Example 6: Simulate Before Trading (Any Module)

```typescript
import { RwaTokensClient, TransferHookError, isRetryable } from '@rwa-tokens/sdk';

const client = new RwaTokensClient({ network: 'mainnet-beta', wallet });

// Step 1: Simulate the transfer (works uniformly across modules)
const sim = await client.hooks.simulateTransfer({
  mint:        mintAddress,
  source:      wallet.publicKey,
  destination: recipientWallet,
  amount:      50_000_000n,
});

if (!sim.wouldSucceed) {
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
  mint:        mintAddress,
  side:        'sell',
  inputAmount: 50_000_000n,
});

console.log(`Module: ${estimate.module}`);
console.log(`Output: ${estimate.outputAmount}`);
console.log(`Impact: ${estimate.priceImpactBps} bps`);
console.log(`Fee: ${estimate.fee.totalBps} bps`);

// Step 3: Module-specific pre-trade gates
if (estimate.module === 'M2' && estimate.daysUntilReappraisal < 7) {
  console.warn('NAV reappraisal is imminent — consider waiting');
}
if (estimate.module === 'M3' && estimate.attestationDisposition === 'Overdue') {
  console.warn('Reserve attestation is overdue — pricing may not reflect current backing');
}

// Step 4: Execute
if (!estimate.wouldTriggerCircuitBreaker) {
  const order = await client.cedex.placeOrder({
    mint:        mintAddress,
    side:        'sell',
    type:        'market',
    amount:      50_000_000n,
    slippageBps: 100,
  });
  console.log(`Executed: ${order.txSignature}`);
}
```

---

## Changelog

### v1.0.0 (Q3 2026)

- Initial release — mainnet support
- Three-module coverage: Module 1 (ST22 Digital Securities), Module 2 (Real Estate Tokens), Module 3 (CORECM Tokens)
- `module` discriminator on all token types with `isST22` / `isRealEstate` / `isCORECM` narrowing helpers
- Transfer Hook verification and simulation (uniform across modules)
- Custody oracle queries with Ed25519 verification (uniform across modules)
- Holding period status and batch queries (uniform across modules)
- Module 1: Equity issuer subclient (`client.equity`) — issuer metadata, Common B authorization status, historical and real-time corporate-action queries (dividends, splits, reverse splits, special distributions, authorization updates)
- Module 2: Property appraisal subclient (`client.appraisal`) — current NAV, last appraisal artifact, reappraisal freshness, reappraisal-event subscriptions
- Module 3: Reserve attestation subclient (`client.reserves`) — SPE-PRMS attestation queries, production-report ingestion status, JOA-aware distribution waterfall preview, attestation/production event subscriptions
- CEDEX order placement, cancellation, and estimation (with module-aware context: NAV reference for M2, attestation freshness for M3)
- Portfolio management with module-grouped views
- Market data (order book, trades, OHLCV)
- WebSocket subscriptions (order book, trades, custody, circuit breakers, M1 issuer events, M2 reappraisal, M3 reserve/production events)
- Full error code registry with recovery patterns
- `ModuleMismatchError` for type-safe subclient calls
- PDA derivation utilities (including M1 Common B authorization account, M2 appraisal oracle, M3 reserve oracle)
- Anchor IDL exports
- Ledger hardware wallet support

---

## License

Business Source License 1.1 — See [[LICENSE](https://claude.ai/chat/LICENSE)](LICENSE).

---

*@rwa-tokens/sdk · [[GitHub](https://github.com/groovy-company/rwa-sdk)](https://github.com/groovy-company/rwa-sdk) · [[npm](https://www.npmjs.com/package/@rwa-tokens/sdk)](https://www.npmjs.com/package/@rwa-tokens/sdk) · [[rwatokens.net](https://rwatokens.net/)](https://rwatokens.net)*