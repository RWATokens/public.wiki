# OTCM Protocol FAQ & Troubleshooting

**Issuers · Investors · Developers · Compliance · Error Resolution**

Answers to the most common questions about the OTCM Protocol ST22 Digital Securities platform, organized by audience. The Troubleshooting section provides step-by-step error resolution for every Transfer Hook error code and common operational issues.

---

## Table of Contents

**Part 1 — Frequently Asked Questions**
1. Platform Overview
2. For Investors
3. For Issuers
4. For Developers
5. Regulatory & Compliance
6. GROO Utility Token

**Part 2 — Troubleshooting**
7. Transfer Hook Error Code Reference
8. CEDEX Trading Issues
9. Wallet & Connection Issues
10. Oracle & System Issues
11. SDK & API Issues

---

# Part 1 — Frequently Asked Questions

---

## 1. Platform Overview

**Q: What is OTCM Protocol?**

OTCM Protocol is global institutional infrastructure for tokenizing OTC Microcap equity securities and foreign exchange issuances as ST22 Digital Securities on Solana. The platform provides a nine-layer architecture with 42 immutable Transfer Hook security controls, a permanently locked Global Unified CEDEX Liquidity Pool, and real-time Ed25519 custody attestation from Empire Stock Transfer — the SEC §17A-registered qualified custodian.

**Q: What is an ST22 Digital Security?**

An ST22 Digital Security is a token on Solana (SPL Token-2022 standard) representing direct equity ownership in a company via Common Class B shares. Each ST22 token is backed 1:1 by Common B shares held in irrevocable custody at Empire Stock Transfer. ST22 tokens are classified as Category 5 Digital Securities under SEC Release No. 33-11412 (March 17, 2026).

**Q: What is CEDEX?**

CEDEX (Compliant Exchange for Digital Securities) is the exclusive trading venue for ST22 tokens, available at cedex.market. It is the only exchange that preserves all 42 Transfer Hook security controls on every trade. CEDEX combines Web2-grade order matching with Web3-grade Solana settlement. Trading operates 24/7/365.

**Q: Why can't ST22 tokens trade on Raydium, Jupiter, or other DEXs?**

External DEXs call the original SPL Token Program — not SPL Token-2022. This bypasses the Transfer Hook entirely, disabling all 42 security controls including custody verification, OFAC/SDN screening, AML scoring, accreditation checks, and holding period enforcement. Without these controls, ST22 tokens would become non-compliant securities. CEDEX was purpose-built to solve this problem (see ADR-002).

**Q: What is the Global Unified CEDEX Liquidity Pool?**

A single protocol-owned capital reserve shared by all ST22 issuers. LP tokens were burned at initialization — meaning withdrawal is mathematically impossible (no withdrawal function exists in the code, the code is immutable, and Certora Prover formally verified this property). Every new issuer inherits immediate secondary market depth. Every trade deepens the pool via a 0.44% fee allocation.

**Q: What happens to my tokens if OTCM Protocol goes out of business?**

Your Common Class B shares remain in Empire Stock Transfer's irrevocable custody regardless of OTCM Protocol's status. Empire is an independent, SEC §17A-registered entity. Your direct equity ownership claim is protected through the Certificate of Designation. Protective conversion triggers (Controls 35–38) automatically convert Common B to common stock upon material adverse events including loss of OTCM services.

---

## 2. For Investors

**Q: Who can invest in ST22 Digital Securities?**

Currently, ST22 tokens are available exclusively to accredited investors (US, under Reg D) and non-US persons (under Reg S). All investors must complete KYC/KYB/AML verification through Empire Stock Transfer. Non-accredited US individuals are not eligible at this time.

**Q: How do I become a verified investor?**

Complete the verification process through the OTCM Portal (portal.otcm.io), which routes to Empire Stock Transfer's verification dashboard. You will need government-issued photo ID, proof of address, and proof of accreditation (income documentation, net worth verification, or professional certification). Entity investors need formation documents and UBO identification.

**Q: What is the holding period?**

US accredited investors (Reg D): 6 months under SEC Rule 144. Non-US investors (Reg S): 12 months. These periods are enforced on-chain by Transfer Hook Control 24 — they cannot be shortened, bypassed, or overridden by anyone, including OTCM Protocol. The timer starts at the moment tokens are delivered to your wallet.

**Q: How do I check when my holding period ends?**

Via the CEDEX portfolio dashboard at cedex.market, or via the API:

```
GET https://api.cedex.market/v1/portfolio
→ positions[].holding_period.unlock_date
→ positions[].holding_period.seconds_remaining
```

**Q: What is the 4.99% wallet limit?**

No single wallet can hold more than 4.99% of any ST22 token's total supply. This prevents whale accumulation and market manipulation. Transfer Hook Control 15 enforces this on every transfer — if your post-transfer balance would exceed 4.99%, the transaction is rejected with Error 6020.

**Q: What are the trading fees?**

5% total per trade (500 basis points), distributed automatically on-chain: 2% to the issuer treasury, 1.5% to GROO staking pool, 1.06% to protocol operations, 0.44% to the Global Pool (permanently locked). Fees are deducted from each trade — they are not charged separately.

**Q: What wallet do I need?**

Any Solana-compatible wallet that supports SPL Token-2022 tokens. Phantom, Solflare, and Backpack are recommended. Your wallet must be registered with Empire Stock Transfer before you can receive ST22 tokens.

**Q: What payment methods are accepted?**

All ST22 purchases are settled via GENIUS Act-compliant stablecoins: USDC (Circle) or PYUSD (PayPal/Paxos). No fiat wire transfer. No SOL or other cryptocurrency.

**Q: What are circuit breakers?**

Automated trading halts modeled on traditional exchange mechanisms (NYSE Rule 80B). If price moves >10% in 5 minutes, trading halts for 15 minutes. If a single trade would cause >2% price impact vs. the TWAP, the trade is blocked. These protections operate at the smart contract level — there is no administrative override.

**Q: Can I lose my tokens?**

Your tokens are in your Solana wallet — you control them. However, you must safeguard your wallet private key and seed phrase. If you lose your seed phrase, there is no recovery mechanism (OTCM Protocol cannot access your wallet). Transfer Hook controls protect against market manipulation and fraud, but they do not protect against loss of wallet access.

---

## 3. For Issuers

**Q: What does tokenization cost?**

One-time minting fee: $1,000–$25,000 (tiered by market cap). No exchange listing fee. No market maker fee. No ongoing platform fee (the 5% trading fee is paid by traders, not issuers). Legal documentation costs vary based on issuer counsel.

**Q: How long does onboarding take?**

Approximately 8–12 weeks from application to live CEDEX trading. The primary variable is legal documentation preparation (Certificate of Designation, board resolution), which depends on issuer counsel responsiveness.

**Q: What does the issuer earn from secondary trading?**

2% of every CEDEX trade flows automatically to the issuer's designated treasury wallet. At $1M daily volume, the issuer earns $20,000/day in passive fee revenue. This is on-chain and automatic — no action required.

**Q: Do we need a market maker?**

No. The Global Unified CEDEX Liquidity Pool serves all issuers simultaneously. Protocol-owned. LP burned. No market maker required, no market maker fees, no risk of market maker withdrawal.

**Q: Do we need blockchain developers?**

No. OTCM handles all blockchain infrastructure. The issuer's technical involvement is zero. You provide corporate authorization and securities — OTCM provides the technology.

**Q: What corporate actions are required?**

Board resolution authorizing Common Class B share creation, Certificate of Designation filed with the Secretary of State of your jurisdiction of incorporation (not Wyoming), and execution of the tripartite agreement with OTCM Protocol and Empire Stock Transfer. OTCM provides templates; your counsel customizes them.

**Q: What happens if our SEC reporting lapses?**

Transfer Hook Control 12 monitors issuer eligibility via the EDGAR oracle. If SEC registration lapses or an enforcement action is detected, ST22 transfers may be halted for the affected mint until the condition is resolved.

**Q: Can we create more tokens later?**

Additional ST22 tokens can only be minted if additional Common B shares are deposited with Empire Stock Transfer. Token supply always equals 1:1 with custodied shares. The custody oracle verifies this on every Solana block (~400ms).

---

## 4. For Developers

**Q: How do I integrate with CEDEX?**

Three options: the TypeScript SDK (`@otcm-protocol/sdk`), the REST API (`api.cedex.market/v1`), or WebSocket streams (`wss://api.cedex.market/ws/v1`). See the [SDK Reference](SDK-Reference) and [CEDEX API Reference](CEDEX-API-Reference) for complete documentation.

**Q: What SDK is available?**

```bash
npm install @otcm-protocol/sdk
```

The SDK provides typed clients for Transfer Hook operations, CEDEX trading, portfolio queries, oracle monitoring, and WebSocket subscriptions. Full TypeScript support with JSDoc documentation.

**Q: How do I simulate a transfer without executing it?**

```typescript
const simulation = await client.hooks.simulateTransfer({
  mint: mintAddress,
  from: sourceWallet,
  to: destinationWallet,
  amount: 50_000_000_000n,
});
// Returns: { wouldSucceed: boolean, failedControl?: string, errorCode?: number }
```

Or via the API:

```
POST https://api.cedex.market/v1/estimate
```

**Q: How do I derive PDAs for OTCM accounts?**

```typescript
import { PublicKey } from '@solana/web3.js';

// SecurityConfig
const [securityConfig] = PublicKey.findProgramAddressSync(
  [Buffer.from('security-config'), mint.toBuffer()],
  TRANSFER_HOOK_PROGRAM_ID,
);

// HoldingPeriodAccount
const [holdingPeriod] = PublicKey.findProgramAddressSync(
  [Buffer.from('holding-period'), mint.toBuffer(), beneficiary.toBuffer()],
  TRANSFER_HOOK_PROGRAM_ID,
);

// CustodyOracle
const [custodyOracle] = PublicKey.findProgramAddressSync(
  [Buffer.from('custody-oracle'), mint.toBuffer()],
  ORACLE_AGGREGATOR_PROGRAM_ID,
);
```

Full PDA registry in [Network Configuration](Network-Configuration).

**Q: Can I build a frontend for ST22 tokens?**

Yes, but all trades must route through CEDEX. A custom frontend can display market data, portfolio information, and order history via the CEDEX API. However, the Transfer Hook ensures compliance regardless of which frontend is used — compliance is enforced at the Solana runtime level, not the application layer.

**Q: How do I handle Transfer Hook errors programmatically?**

```typescript
import { TransferHookError, isRecoverable } from '@otcm-protocol/sdk';

try {
  await client.cedex.placeOrder(params);
} catch (error) {
  if (error instanceof TransferHookError) {
    console.log(`Control ${error.controlId} failed: ${error.code}`);
    console.log(`Recoverable: ${isRecoverable(error.code)}`);

    if (error.code === 6024) {
      console.log(`Tokens locked until: ${error.details.unlock_timestamp}`);
    }
    if (error.code === 6020) {
      console.log(`Reduce amount below: ${error.details.max_allowed}`);
    }
  }
}
```

**Q: What is the Anchor IDL?**

The Anchor Interface Description Language files define the program instruction schemas, account types, and error codes. Available at:

```typescript
import { IDL as TransferHookIDL } from '@otcm-protocol/sdk/idl/otcm_transfer_hook';
import { IDL as AmmIDL } from '@otcm-protocol/sdk/idl/otcm_amm';
```

Or fetch directly from on-chain: `anchor idl fetch <PROGRAM_ID>`.

**Q: How do I subscribe to real-time custody attestations?**

```typescript
const ws = new WebSocket('wss://api.cedex.market/ws/v1');
ws.send(JSON.stringify({ action: 'subscribe', channel: 'custody', mint: '7xK9p2...' }));

ws.onmessage = (event) => {
  const msg = JSON.parse(event.data);
  if (msg.discrepancy_detected) {
    console.error('CUSTODY DISCREPANCY — all transfers halted');
  }
};
```

---

## 5. Regulatory & Compliance

**Q: Are ST22 tokens securities?**

Yes. ST22 tokens are Category 5 Digital Securities under SEC Release No. 33-11412 (March 17, 2026). OTCM Protocol embraces securities classification under Category 1 Model B — not an avoidance strategy.

**Q: What is Category 1 Model B?**

The SEC framework (January 28, 2026 Joint Staff Statement) for compliant tokenization where the issuer directly authorizes tokenization, DLT is used in official shareholder records, and a regulated custodian holds the backing assets. OTCM Protocol satisfies all 7 requirements.

**Q: Who handles investor verification?**

Empire Stock Transfer is the sole investor onboarding authority. Empire performs KYC (individuals), KYB (entities), AML (Chainalysis KYT + TRM Labs), OFAC/SDN screening, and wallet verification. OTCM Protocol does not perform investor onboarding.

**Q: How does OFAC screening work?**

Three-layer screening on every transfer (not just at onboarding): Layer 1 — exact wallet address match. Layer 2 — fuzzy entity name matching. Layer 3 — 2-hop graph clustering (catches proxy wallets). The SDN list is refreshed hourly with emergency push capability.

**Q: What happens if my wallet gets flagged by OFAC after onboarding?**

Controls 8–10 re-screen every wallet on every transfer. If your wallet is added to the SDN list after onboarding, your next transfer attempt is blocked immediately (Error 6003 or 6004). Contact compliance@otcm.io.

**Q: What is the regulatory freeze (Control 42)?**

An immediate halt of all transfers on a specific mint, authorized by Legal Counsel + 3-of-5 multi-sig. Used for SEC enforcement actions, court orders, active exploit containment, or OFAC emergency designations. No timelock — executes immediately.

---

## 6. GROO Utility Token

**Q: Is GROO a security?**

No. GROO is a Utility Token — NOT an STO, NOT a security, NOT backed by shares. GROO and ST22 are two distinct token classes with entirely different regulatory frameworks. GROO funds the Solana Treasury (which seeds the Global Pool). Under Release No. 33-11412, GROO is classified as either Category 1 (Digital Commodity) or Category 3 (Digital Tool) — formal counsel determination required.

**Q: What does GROO do?**

GROO provides ecosystem utility: governance voting rights, staking rewards (1.5% of all CEDEX trading fees distributed to stakers), platform feature access tiers, and future functionality per the protocol roadmap. It does not represent equity ownership in any company.

**Q: Can I stake GROO?**

Yes. GROO staking earns a share of the 1.5% staking allocation from all CEDEX trading fees. Staking tiers unlock additional platform features including fee discounts, enhanced analytics, and governance voting weight.

---

# Part 2 — Troubleshooting

---

## 7. Transfer Hook Error Code Reference

Every Transfer Hook error has a specific cause and resolution. When a transfer is rejected, the error code identifies exactly which control failed.

### Custody Errors (6001–6002)

| Code | Name | Cause | Resolution |
|---|---|---|---|
| **6001** | `CustodyDiscrepancy` | Token supply exceeds Common B shares in Empire custody | **System-level.** All transfers halted automatically. Wait for 2-of-3 oracle consensus to resolve. This has never occurred in production. If you see this, a P0 incident is already in progress. |
| **6002** | `CustodyOracleUnavailable` | Ed25519 attestation stale (>1 Solana slot) | **Transient.** Retry after ~400ms (1 block). If persistent >30 seconds, the custody relay may be down — check system status at status.cedex.market. |

### Sanctions & AML Errors (6003–6006)

| Code | Name | Cause | Resolution |
|---|---|---|---|
| **6003** | `SenderSanctioned` | Sender wallet matches OFAC SDN list | **Permanent.** Wallet is blocked. Contact compliance@otcm.io if you believe this is a false positive. Resolution: 1–4 hours for false positives. |
| **6004** | `ReceiverSanctioned` | Receiver wallet matches SDN list or KYC/accreditation invalid | **Check:** If KYC-related, complete verification at portal.otcm.io. If OFAC-related, contact compliance. |
| **6005** | `OfacOracleStale` | OFAC SDN list data older than staleness threshold | **System-level.** If >48h stale, all transfers halt. Check status.cedex.market. Usually resolves within minutes as the OFAC indexer refreshes. |
| **6006** | `AMLHighRisk` | AML risk score exceeds 70/100 | **Not automatically recoverable.** Your wallet has been flagged by Chainalysis KYT or TRM Labs. Contact compliance@otcm.io for review. |

### Holding Period Error (6024)

| Code | Name | Cause | Resolution |
|---|---|---|---|
| **6024** | `TokensLocked` | Holding period not elapsed (Rule 144: 6mo US / Reg S: 12mo non-US) | **Wait.** Check your unlock date via the portfolio endpoint. This cannot be shortened or overridden. The CEDEX portfolio page shows your exact unlock date and countdown. |

**How to check your holding period:**

```bash
curl -s https://api.cedex.market/v1/portfolio \
  -H "Authorization: Bearer <TOKEN>" | jq '.positions[].holding_period'
```

### Position Limit Errors (6020–6023)

| Code | Name | Cause | Resolution |
|---|---|---|---|
| **6020** | `WalletLimitExceeded` | Post-transfer balance would exceed 4.99% of supply | **Reduce amount.** Calculate: `max_allowed = total_supply × 0.0499 - current_balance`. |
| **6021** | `PriceImpactExceeded` | Single trade would move price >2% vs TWAP | **Split your order** into smaller trades. Each trade must cause <2% impact individually. |
| **6022** | `VelocityExceeded` | Exceeding 50 transactions/hour for this wallet | **Wait.** Slow down transaction frequency. Velocity window resets after the limit period. |
| **6023** | `CrossWalletDetected` | Behavioral clustering flagged coordinated activity | **Not automatically recoverable.** Your wallet has been flagged for coordinated trading patterns. Contact compliance@otcm.io. |

### Circuit Breaker Errors (6005, 6036–6038)

| Code | Name | Cause | Resolution |
|---|---|---|---|
| **6005** | `CircuitBreakerTriggered` | Price moved >10% in 5 minutes | **Wait 15 minutes.** Circuit breaker resets automatically when the TWAP normalizes. Check cedex.market for live status. |
| **6036** | `GlobalCircuitBreaker` | Platform-wide trading halt | **System-level.** All ST22 trading is paused. Activated by 3-of-5 multi-sig. Check status.cedex.market for updates and ETA. |
| **6037** | `DailySellLimitExceeded` | Single wallet sold >30% of circulating supply in 24h | **Wait 24 hours.** Your wallet-level daily sell limit has been reached. Other wallets are unaffected. |
| **6038** | `CustodyDiscrepancyHalt` | Custody discrepancy confirmed, awaiting oracle consensus | **System-level.** Trading halted for the affected mint. Incident response in progress. Check status.cedex.market. |

### Emergency Errors (6039–6042)

| Code | Name | Cause | Resolution |
|---|---|---|---|
| **6039** | `OFACEmergencyBlock` | Treasury emergency SDN designation matched your wallet | **Permanent.** Contact compliance@otcm.io immediately. |
| **6040** | `OracleConsensusFail` | 2-of-3 oracle consensus not reached | **System-level.** Retry after a few minutes. If persistent, oracle services are being investigated. |
| **6041** | `ControlledMigration` | Smart contract upgrade in progress | **Temporary.** Wait for the upgrade to complete (typically <1 hour). Check status.cedex.market. |
| **6042** | `RegulatoryOverride` | Legal Counsel + 3-of-5 multi-sig regulatory freeze | **System-level.** Trading halted by regulatory authority. Duration varies by situation. No user action available. |

### CEI / Integrity Errors (6007–6019)

| Code | Name | Likely Cause | Resolution |
|---|---|---|---|
| **6007** | `InvalidSigner` | Transaction not signed by wallet owner | Verify you are signing with the correct wallet |
| **6008** | `WrongAccountOwner` | Account not owned by Token-2022 program | Verify you are using the correct token accounts |
| **6009** | `MintMismatch` | Source and destination reference different mints | Verify both accounts are for the same ST22 token |
| **6010** | `CorruptAccountSize` | Account data length unexpected | Account may be corrupted — contact support |
| **6014** | `ZeroTransfer` | Transfer amount is 0 | Amount must be greater than 0 |
| **6015** | `SelfTransfer` | Source and destination are the same wallet | Cannot transfer tokens to yourself |
| **6016** | `ArithmeticOverflow` | Internal calculation overflow | Reduce transfer amount and retry |

---

## 8. CEDEX Trading Issues

**My order was rejected before going on-chain.**

The CEDEX pre-flight compliance check rejected your order before submitting it to Solana. This saves you gas fees. The error response includes the specific control that failed and details about why. Address the specific issue (see error code table above) and retry.

**My order shows "filled" but I don't see tokens.**

Check your Solana wallet (Phantom, Solflare) for the specific ST22 token. You may need to add the token mint address manually. Tokens appear after block finality (~13 seconds / 32 confirmations).

**My limit order expired without filling.**

Limit orders execute only when the CPMM pool price reaches your specified price. If the market didn't reach your limit price before expiry, the order expires unfilled. No fees are charged for unfilled orders.

**Trading shows "Circuit Breaker Active."**

A circuit breaker has been triggered for this token. Wait for the cooldown period (15 minutes for price halt, 24 hours for volume halt). Circuit breakers reset automatically — no manual action needed.

**I'm getting rate limited (429 errors).**

You are exceeding the API rate limit for your tier. Standard: 120 req/min, 30 orders/min. Verified (Empire KYC complete): 600 req/min, 120 orders/min. Reduce request frequency or contact support for institutional tier access.

---

## 9. Wallet & Connection Issues

**My wallet won't connect to CEDEX.**

Verify your wallet supports SPL Token-2022 (Phantom, Solflare, Backpack). Ensure you are on Solana Mainnet-Beta (not devnet). Clear browser cache and retry. If using a hardware wallet (Ledger), ensure the Solana app is open and "blind signing" is enabled.

**I see my ST22 tokens in my wallet but can't trade.**

Your wallet must be registered with Empire Stock Transfer. Complete KYC/KYB at portal.otcm.io. If already verified, your accreditation or KYC may have expired — check your verification status.

**My wallet shows 0 balance but I purchased tokens.**

The token may not be automatically added to your wallet display. Manually add the ST22 mint address in your wallet's "Add Token" feature. If balance is still 0, check the transaction on Solana Explorer using your wallet address.

**I lost my seed phrase / private key.**

OTCM Protocol cannot recover your wallet. Solana wallets are self-custodial — only the seed phrase holder can access the wallet. Your Common B share ownership is recorded in Empire's Master Securityholder File, but without wallet access, you cannot trade your ST22 tokens. Contact Empire Stock Transfer to discuss share-level recovery options.

---

## 10. Oracle & System Issues

**Status page shows "Custody Oracle: Degraded."**

The custody oracle relay is experiencing latency. Transfers may be temporarily slower or rejected with Error 6002. This typically resolves within minutes. If transfers are halted, an incident is in progress — check status.cedex.market for updates.

**Status page shows "OFAC: Stale."**

The OFAC SDN list has not refreshed within the expected window. If stale <24h, trading continues on the cached list. If stale >48h, all transfers halt (Error 6005). The operations team is actively refreshing the oracle.

**Status page shows "MEV Protection: Degraded."**

Jito Block Engine is unavailable. Trading continues but without private transaction submission — your trades are visible in the public mempool. Consider waiting for MEV protection to be restored before executing large orders. All other 42 controls remain active.

**Solana network is congested.**

During Solana congestion, transactions may fail with `TransactionExpiredBlockheightExceeded`. Retry with a higher priority fee. The SDK handles this automatically with exponential backoff (1s, 2s, 4s, up to 3 retries).

---

## 11. SDK & API Issues

**SDK: `@otcm-protocol/sdk` installation fails.**

```bash
# Verify Node.js 20+
node --version

# Clear npm cache
npm cache clean --force

# Install with explicit registry
npm install @otcm-protocol/sdk --registry https://registry.npmjs.org
```

**API: Authentication returns 401.**

Your bearer token has expired (24-hour lifetime). Complete the challenge/verify flow again:

```bash
# Step 1: Get challenge
curl -X POST https://api.cedex.market/v1/auth/challenge \
  -H "Content-Type: application/json" \
  -d '{"wallet": "YOUR_WALLET_ADDRESS"}'

# Step 2: Sign challenge with wallet and submit
curl -X POST https://api.cedex.market/v1/auth/verify \
  -H "Content-Type: application/json" \
  -d '{"wallet": "...", "challenge": "...", "signature": "..."}'
```

**API: Getting `EMPIRE_VERIFICATION_REQUIRED`.**

Your wallet has not completed Empire Stock Transfer KYC/KYB. Complete verification at portal.otcm.io before accessing authenticated endpoints.

**SDK: `simulateTransfer` returns unexpected error.**

Ensure you are passing the correct mint address (base58), valid wallet addresses, and amount in raw units (with decimals applied). For a token with 9 decimals, 1.0 token = `1_000_000_000n` (BigInt).

**WebSocket: Connection drops frequently.**

Ensure your client responds to ping frames within 10 seconds. The server sends a ping every 30 seconds — if no pong is received, the connection is terminated. Implement automatic reconnection with exponential backoff.

```typescript
ws.onclose = () => {
  setTimeout(() => reconnect(), Math.min(1000 * 2 ** retryCount, 30000));
};
```

**SDK: TypeScript types not resolving.**

```bash
# Ensure tsconfig.json includes:
{
  "compilerOptions": {
    "moduleResolution": "node",
    "esModuleInterop": true,
    "target": "ES2020"
  }
}
```

---

## Quick Reference: Error Resolution

| Symptom | Most Likely Error | Action |
|---|---|---|
| "Transfer failed" on sell | **6024** (TokensLocked) | Check holding period — wait for unlock |
| "Transfer failed" on large buy | **6020** (WalletLimit) | Reduce amount below 4.99% |
| "Transfer failed" on large trade | **6021** (PriceImpact) | Split into smaller orders |
| All transfers failing for a token | **6001/6002** (Custody) | System issue — check status page |
| All transfers failing platform-wide | **6036** (GlobalBreaker) or **6042** (RegFreeze) | System issue — check status page |
| "Not verified" on authenticated endpoint | `EMPIRE_VERIFICATION_REQUIRED` | Complete KYC at portal.otcm.io |
| Trade rejected before on-chain | Pre-flight compliance failure | Read error code in response |
| Wallet not showing tokens | Token not added to wallet | Add ST22 mint address manually |
| 429 Too Many Requests | Rate limit exceeded | Reduce request frequency |
| WebSocket disconnects | Missed pong | Implement ping/pong handler |

---

## Getting Help

| Channel | Use |
|---|---|
| **Status page** | status.cedex.market — system health, active incidents |
| **Investor support** | support@otcm.io — account, KYC, trading questions |
| **Issuer support** | issuers@otcm.io — onboarding, tokenization, revenue |
| **Developer support** | developers@otcm.io — SDK, API, integration |
| **Compliance** | compliance@otcm.io — OFAC flags, AML reviews, regulatory |
| **Security** | security@otcm.io — vulnerability reports (NEVER in public issues) |
| **Documentation** | GitHub Wiki — wiki.otcm.io |

---

## Related Documentation

- [CEDEX API Reference](CEDEX-API-Reference) — Full API documentation with error codes
- [SDK Reference](SDK-Reference) — TypeScript SDK with error handling patterns
- [Smart Contract Reference](Smart-Contract-Reference) — Transfer Hook error code registry
- [Issuer Onboarding Guide](Issuer-Onboarding-Guide) — Issuer-specific questions
- [Compliance Integration Guide](Compliance-Integration-Guide) — Regulatory framework

---

*OTCM Protocol FAQ & Troubleshooting · V8.0 · March 2026*
