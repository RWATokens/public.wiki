# OTCM Protocol Stablecoin Settlement Guide

**USDC · PYUSD · GENIUS Act Compliance · End-to-End Purchase Flow · On-Chain Settlement**

How ST22 Digital Securities purchases are settled on OTCM Protocol. All transactions — primary offerings and secondary CEDEX trades — settle via GENIUS Act-compliant stablecoins. No fiat wire transfers. No SOL or other cryptocurrency. This page explains what stablecoins are accepted, why stablecoins were chosen over alternatives, how an investor goes from dollars in a bank to ST22 tokens in a wallet, and the on-chain settlement mechanics.

---

## Table of Contents

1. Settlement Architecture
2. Accepted Stablecoins
3. Why Stablecoins — Not Fiat, Not Crypto
4. GENIUS Act Compliance
5. End-to-End Purchase Flow — Primary Offering
6. End-to-End Purchase Flow — Secondary Trade
7. Fiat On-Ramp Options
8. On-Chain Settlement Mechanics
9. Settlement Finality
10. Fee Application During Settlement
11. Stablecoin Risk Framework
12. CTR and BSA Implications
13. Developer Integration
14. Investor FAQ

---

## 1. Settlement Architecture

```
INVESTOR'S BANK ACCOUNT (USD)
  │
  ├─ Fiat on-ramp (Coinbase, Kraken, MoonPay, or similar)
  │    └─ Investor purchases USDC or PYUSD
  │    └─ Stablecoin delivered to investor's Solana wallet
  │
  ▼
INVESTOR'S SOLANA WALLET (USDC or PYUSD)
  │
  ├─ PRIMARY OFFERING: Investor submits subscription via CEDEX
  │    └─ Stablecoin transferred to issuer treasury (minus 5% fee)
  │    └─ ST22 tokens delivered to investor wallet
  │
  ├─ SECONDARY TRADE: Investor places order on CEDEX
  │    └─ CPMM swap executes against Global Pool
  │    └─ Stablecoin ↔ ST22 exchange at algorithmic price
  │    └─ 5% fee distributed on-chain
  │
  ▼
SETTLEMENT COMPLETE
  │
  ├─ ST22 tokens in investor wallet (Transfer Hook enforced)
  ├─ Stablecoin in counterparty wallet (seller or issuer)
  ├─ Fee distributed to 4 recipients (on-chain, atomic)
  └─ Empire MSF updated (UCC Article 8 entitlement order)
```

### Key Property

Settlement is atomic. The stablecoin transfer and the ST22 token transfer execute in the same Solana transaction. If either side fails (Transfer Hook rejection, insufficient balance, oracle error), the entire transaction reverts. No partial settlement is possible.

---

## 2. Accepted Stablecoins

| Stablecoin | Issuer | Backing | Solana Mint Address | Program | Decimals |
|---|---|---|---|---|---|
| **USDC** | Circle | USD reserves + short-duration US Treasuries | `EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v` | SPL Token | 6 |
| **PYUSD** | Paxos (for PayPal) | USD deposits + US Treasuries + overnight repos | `2b1kV6DkPAnxd5ixfnxCpjxmKwqjjaYmCZfHsFu24GXo` | SPL Token | 6 |

### Why These Two

| Criterion | USDC | PYUSD | USDT (not accepted) |
|---|---|---|---|
| **GENIUS Act compliant** | Yes — Circle is a registered money transmitter | Yes — Paxos is NYDFS-regulated trust company | Pending — Tether's reserves composition is less transparent |
| **US-regulated issuer** | Yes — Circle (US entity) | Yes — Paxos (NY-regulated) | No — Tether (BVI-domiciled) |
| **Reserve transparency** | Monthly attestations by Deloitte | Monthly attestations by WithumSmith+Brown | Quarterly reports, historically contested |
| **Solana native** | Yes — native SPL Token mint | Yes — native SPL Token mint | Yes, but regulatory profile insufficient |
| **Institutional acceptance** | Widest — used by BlackRock, Coinbase, institutional DeFi | Growing — PayPal distribution network | Limited institutional adoption in regulated products |

OTCM Protocol accepts only GENIUS Act-compliant stablecoins from US-regulated issuers with transparent reserve attestations. This is a regulatory architecture decision, not a technical limitation.

---

## 3. Why Stablecoins — Not Fiat, Not Crypto

### Why Not Fiat Wire Transfer

| Issue | Detail |
|---|---|
| **Speed** | Wire transfers take 1–5 business days. Stablecoin settlement: ~13 seconds. |
| **Availability** | Wire transfers operate business hours only (M–F, banking hours). CEDEX trades 24/7/365. |
| **Atomic settlement** | Wire + token delivery cannot execute atomically. Creates settlement risk (investor sends wire, tokens not delivered, or vice versa). Stablecoin + ST22 settle in the same Solana transaction. |
| **Global access** | International wire transfers are expensive ($25–$50), slow (3–5 days), and involve correspondent banking friction. USDC/PYUSD are global by design. |
| **Reconciliation** | Wire transfers require manual reconciliation between bank statements and on-chain records. Stablecoin settlement is self-reconciling — on-chain record IS the settlement record. |

### Why Not SOL or Other Cryptocurrency

| Issue | Detail |
|---|---|
| **Price volatility** | SOL, BTC, and ETH fluctuate significantly. An investor subscribing $100,000 in SOL could receive $90,000 or $110,000 of value depending on the hour. Stablecoins maintain $1.00 ± 0.01 parity. |
| **Issuer proceeds** | Issuers need predictable USD proceeds for operations. Receiving volatile crypto creates treasury management complexity and FX risk. |
| **Reg D compliance** | Subscription amounts must be denominated in USD for Form D filing and accreditation verification ($200K income / $1M net worth thresholds are in USD). |
| **Accounting** | GAAP accounting for cryptocurrency is complex (ASC 350-60 intangible asset treatment). Stablecoins are treated as cash equivalents. |
| **GENIUS Act alignment** | The GENIUS Act establishes a federal framework for payment stablecoins. Using compliant stablecoins positions OTCM Protocol within this framework. |

### Why Stablecoins Are the Right Answer

Stablecoins provide the speed and atomicity of on-chain settlement with the price stability of USD. This combination is unique — no other instrument provides sub-second, 24/7, globally accessible, programmatically settleable, price-stable value transfer.

```
SETTLEMENT COMPARISON

Fiat Wire:    1-5 days  ·  business hours  ·  non-atomic  ·  $25-50 fee
SOL/BTC/ETH:  ~13 sec   ·  24/7            ·  atomic      ·  VOLATILE
USDC/PYUSD:   ~13 sec   ·  24/7            ·  atomic      ·  $1.00 STABLE  ✓
```

---

## 4. GENIUS Act Compliance

### What Is the GENIUS Act

The Guiding and Establishing National Innovation for U.S. Stablecoins Act (GENIUS Act) establishes a federal framework for "payment stablecoins" — digital assets pegged to the US dollar, issued by regulated entities, backed by qualifying reserves, and redeemable at par.

### GENIUS Act Requirements for Payment Stablecoins

| Requirement | USDC | PYUSD |
|---|---|---|
| **Issued by licensed entity** | Circle — state money transmitter licenses + pending federal registration | Paxos — NYDFS-regulated trust company |
| **Backed by qualifying reserves** | USD deposits, US Treasury bills, overnight repos | USD deposits, US Treasury bills, overnight repos |
| **1:1 redeemable at par** | Yes — redeem USDC for $1.00 USD on demand | Yes — redeem PYUSD for $1.00 USD on demand |
| **Regular reserve attestations** | Monthly by Deloitte (Big Four) | Monthly by WithumSmith+Brown (CPA firm) |
| **Segregated reserves** | Yes — reserves held separate from operating funds | Yes — held at regulated custodians |

### Why GENIUS Act Compliance Matters for OTCM Protocol

Using GENIUS Act-compliant stablecoins means that the settlement layer of OTCM Protocol operates within a recognized federal framework — not in a regulatory grey area. When an investor purchases ST22 tokens with USDC, every component of the transaction has a regulatory home: the token (SEC Release No. 33-11412), the custody (Empire Stock Transfer §17A), the compliance (42 Transfer Hook controls), and now the settlement currency (GENIUS Act).

---

## 5. End-to-End Purchase Flow — Primary Offering

Step-by-step: an accredited investor subscribes to an ST22 offering.

```
STEP 1: INVESTOR COMPLETES EMPIRE VERIFICATION
  ├─ KYC/KYB + accreditation + AML + OFAC + wallet verification
  └─ Investor is Empire-verified — wallet whitelisted

STEP 2: INVESTOR ACQUIRES STABLECOIN
  ├─ Option A: Buy USDC on Coinbase/Kraken → withdraw to Solana wallet
  ├─ Option B: Buy PYUSD via PayPal → transfer to Solana wallet
  ├─ Option C: Buy USDC via MoonPay/Transak directly in wallet app
  └─ Result: Investor holds USDC or PYUSD in their verified Solana wallet

STEP 3: INVESTOR SUBSCRIBES VIA CEDEX
  ├─ Select ST22 offering on cedex.market
  ├─ Enter subscription amount (e.g., $100,000 USDC)
  ├─ CEDEX pre-flight compliance check:
  │    ├─ Empire verification confirmed ✓
  │    ├─ Accreditation valid ✓
  │    ├─ OFAC screening passed ✓
  │    ├─ AML score acceptable ✓
  │    └─ Wallet concentration check ✓
  └─ Investor signs transaction with wallet

STEP 4: ON-CHAIN SETTLEMENT (single Solana transaction)
  ├─ USDC transferred from investor wallet:
  │    ├─ $95,000 → Issuer treasury wallet
  │    ├─ $2,000  → Issuer fee allocation (2%)
  │    ├─ $1,500  → GROO staking pool (1.5%)
  │    ├─ $1,060  → Protocol operations (1.06%)
  │    └─ $440    → Global Pool (0.44% — PERMANENTLY LOCKED)
  │
  ├─ ST22 tokens minted and delivered to investor wallet
  │    └─ 1:1 with Common B shares in Empire custody
  │
  ├─ Transfer Hook executes all 42 controls ✓
  │
  ├─ HoldingPeriodAccount created:
  │    ├─ purchase_timestamp = now
  │    ├─ jurisdiction = US (Rule 144: 6mo) or NonUS (Reg S: 12mo)
  │    └─ is_locked = true
  │
  └─ Empire MSF updated (UCC Article 8 entitlement order)

STEP 5: SETTLEMENT CONFIRMATION
  ├─ Solana transaction confirmed (~400ms)
  ├─ Finalized (~13 seconds / 32 confirmations)
  ├─ Investor sees ST22 tokens in wallet
  └─ Holding period countdown begins
```

---

## 6. End-to-End Purchase Flow — Secondary Trade

After the holding period expires, investors trade ST22 tokens on CEDEX. Settlement is stablecoin-denominated.

### Sell Flow

```
SELLER places sell order on CEDEX
  │
  ├─ CEDEX pre-flight: all 42 controls simulated
  │    └─ Control 24: holding period elapsed ✓
  │
  ├─ CPMM calculates output:
  │    Input: 1,000 ST22 tokens
  │    Pool reserves: 50,000 SOL / 10,000,000 ST22
  │    Output: X USDC (after 5% fee)
  │
  ├─ Single Solana transaction:
  │    ├─ ST22 tokens from seller → Global Pool
  │    ├─ USDC from Global Pool → seller wallet (minus fee)
  │    ├─ Fee distributed to 4 recipients
  │    └─ Transfer Hook: all 42 controls on the ST22 transfer ✓
  │
  └─ Settlement complete in ~13 seconds
```

### Buy Flow

```
BUYER places buy order on CEDEX
  │
  ├─ CEDEX pre-flight: buyer verification
  │    └─ Empire verified, accredited, OFAC clear ✓
  │
  ├─ Single Solana transaction:
  │    ├─ USDC from buyer → Global Pool
  │    ├─ ST22 tokens from Global Pool → buyer wallet
  │    ├─ Fee distributed to 4 recipients
  │    ├─ Transfer Hook: all 42 controls on the ST22 transfer ✓
  │    └─ New HoldingPeriodAccount created for buyer
  │
  └─ Settlement complete. Buyer's holding period starts NOW.
```

---

## 7. Fiat On-Ramp Options

OTCM Protocol does not operate a fiat on-ramp directly. Investors acquire stablecoins through regulated third-party providers before interacting with CEDEX.

### Recommended On-Ramp Providers

| Provider | Stablecoins | Methods | Solana Native? | Speed |
|---|---|---|---|---|
| **Coinbase** | USDC | Bank transfer (ACH), wire, debit card | Yes — direct Solana USDC withdrawal | ACH: 1–3 days. Wire: same day. Card: instant. |
| **Kraken** | USDC | Bank transfer, wire, crypto deposit | Yes — Solana USDC withdrawal | Wire: same day. ACH: 1–3 days. |
| **PayPal** | PYUSD | PayPal balance, bank, debit card | Yes — native PYUSD on Solana | Instant with PayPal balance. |
| **MoonPay** | USDC | Credit/debit card, bank transfer, Apple Pay | Yes — direct to Solana wallet | Card: instant. Bank: 1–3 days. |
| **Transak** | USDC | Bank, card, Apple Pay, Google Pay | Yes — direct to Solana wallet | Card: instant. Bank: 1–3 days. |

### On-Ramp Flow

```
INVESTOR (has USD in bank)
  │
  ├─ Opens Coinbase / Kraken / PayPal / MoonPay account
  ├─ Completes provider's KYC (separate from Empire KYC)
  ├─ Purchases USDC or PYUSD with USD
  ├─ Withdraws to their verified Solana wallet address
  │    └─ Must be the same wallet registered with Empire
  │
  ▼
INVESTOR'S SOLANA WALLET
  │
  └─ USDC/PYUSD balance ready for CEDEX trading
```

### Important: On-Ramp KYC Is Separate from Empire KYC

The KYC performed by Coinbase, Kraken, or MoonPay satisfies those platforms' regulatory requirements — it does NOT satisfy Empire Stock Transfer's investor verification requirements. Investors must complete Empire's full KYC/KYB/AML/OFAC/accreditation verification separately before trading on CEDEX. Holding stablecoins in a Solana wallet does not grant CEDEX access.

---

## 8. On-Chain Settlement Mechanics

### Token Programs Involved

| Token | Program | Mint Address | Role in Settlement |
|---|---|---|---|
| **USDC** | SPL Token (original) | `EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v` | Payment currency |
| **PYUSD** | SPL Token (original) | `2b1kV6DkPAnxd5ixfnxCpjxmKwqjjaYmCZfHsFu24GXo` | Payment currency |
| **ST22** | SPL Token-2022 | Per-issuer mint address | Security being traded |

USDC and PYUSD use the original SPL Token Program (no Transfer Hook). ST22 tokens use SPL Token-2022 (with Transfer Hook). A CEDEX swap involves both programs in a single transaction.

### Transaction Composition

A complete CEDEX swap transaction contains multiple instructions:

```
Transaction {
  instructions: [
    // 1. Priority fee (Jito tip for MEV protection)
    ComputeBudgetProgram.setComputeUnitLimit(800_000),
    ComputeBudgetProgram.setComputeUnitPrice(dynamic_tip),

    // 2. OTCM AMM swap instruction
    otcm_amm::swap {
      input_mint: USDC_MINT,        // or PYUSD_MINT
      output_mint: ST22_MINT,
      amount_in: 100_000_000_000,   // 100,000 USDC (6 decimals)
      min_amount_out: 95_000_000,   // slippage protection
    },

    // Within the AMM swap, via CPI:
    //   ├─ SPL Token: transfer USDC from buyer to pool
    //   ├─ SPL Token-2022: transfer ST22 from pool to buyer
    //   │    └─ Transfer Hook invoked (42 controls)
    //   └─ Fee distribution (4 recipients)
  ],
  signers: [buyer_wallet],
}
```

### Atomicity

Every instruction in the transaction executes or none do. If the Transfer Hook rejects the ST22 transfer (e.g., holding period not elapsed, OFAC match, wallet limit exceeded), the USDC transfer also reverts. The investor keeps their stablecoins. No partial settlement.

---

## 9. Settlement Finality

| Stage | Timing | Meaning |
|---|---|---|
| **Transaction submitted** | 0ms | Submitted to Solana via Jito Block Engine |
| **Processed** | ~400ms | Leader validator has processed — not yet safe |
| **Confirmed** | ~400ms | 2/3+ stake supermajority voted — CEDEX considers settled |
| **Finalized** | ~13 seconds | 32 confirmations — irreversible under all conditions |

CEDEX uses `confirmed` commitment for displaying trade results to users and `finalized` commitment for fee distribution and Empire MSF updates. The practical settlement time for an investor is ~400ms (trade appears in portfolio) with full finality at ~13 seconds.

### Comparison to Traditional Settlement

| Venue | Settlement Time | Finality |
|---|---|---|
| NYSE / NASDAQ | T+1 (next business day) | DTCC settlement |
| OTC Markets | T+2 (two business days) | Transfer agent |
| Securitize ATS | T+0 to T+1 | Platform-dependent |
| **CEDEX** | **~13 seconds** | **Solana blockchain — irreversible** |

---

## 10. Fee Application During Settlement

The 5% fee is applied within the settlement transaction — not as a separate charge.

### Primary Offering

```
Investor subscribes: $100,000 USDC

On-chain (single transaction):
  USDC transfers:
    $95,000.00  →  Issuer treasury
    $2,000.00   →  Issuer fee wallet (2.00%)
    $1,500.00   →  GROO staking pool (1.50%)
    $1,060.00   →  Protocol operations (1.06%)
    $440.00     →  Global Pool (0.44% — locked)

  ST22 tokens:
    Minted and delivered to investor wallet
    Amount: 100% of subscribed tokens (fee is cost of access, not dilution)
```

### Secondary Trade

```
Buyer purchases 10,000 USDC worth of ST22 on CEDEX

On-chain (single transaction):
  USDC from buyer → Pool (input side of CPMM)
  ST22 from pool → buyer (output side of CPMM)

  Fee (5% of input, deducted before CPMM calculation):
    $200.00  →  Issuer treasury (2.00%)
    $150.00  →  GROO staking pool (1.50%)
    $106.00  →  Protocol operations (1.06%)
    $44.00   →  Global Pool (0.44% — locked)

  Net input to CPMM: $9,500 USDC
  ST22 output: calculated by CPMM formula (x × y = k)
```

---

## 11. Stablecoin Risk Framework

Stablecoins are not risk-free. OTCM Protocol mitigates stablecoin-specific risks through architectural choices.

### Risk Assessment

| Risk | Description | Mitigation |
|---|---|---|
| **De-peg risk** | USDC or PYUSD trading below $1.00 | Two accepted stablecoins — if one de-pegs, investors can use the other. CEDEX displays real-time peg status. |
| **Issuer insolvency** | Circle or Paxos becomes insolvent | Both are US-regulated with segregated reserves. GENIUS Act requires qualifying reserve composition. Monthly attestations. |
| **Regulatory freeze** | US government freezes stablecoin addresses | OFAC compliance — OTCM screens all wallets. Frozen stablecoin addresses cannot interact with CEDEX. |
| **Smart contract exploit** | Vulnerability in USDC or PYUSD token program | Both use the battle-tested original SPL Token Program (not Token-2022). Years of production usage. |
| **Blacklisting** | Circle or Paxos blacklists a wallet address | Both stablecoins have issuer-level blacklist capability. OTCM cannot prevent this. Investors should maintain compliance with stablecoin issuer terms. |
| **Redemption risk** | Unable to convert back to USD | Both offer direct redemption. Coinbase, Kraken, and other exchanges provide liquid off-ramp. |

### De-Peg Circuit Breaker

If either accepted stablecoin deviates more than 2% from the $1.00 peg (as measured by Pyth oracle), CEDEX automatically halts acceptance of that stablecoin for new orders until the peg is restored. Existing positions are unaffected — the circuit breaker prevents new trades from executing at distorted prices.

---

## 12. CTR and BSA Implications

### When Do Currency Transaction Reports Apply?

CTR requirements (31 CFR §1010.311) apply when fiat currency is involved. Most OTCM transactions are stablecoin-based and do not trigger CTR filing.

| Transaction Type | Fiat Involved? | CTR Applicable? |
|---|---|---|
| Investor buys USDC on Coinbase with bank transfer | Yes — at Coinbase | Coinbase files if ≥$10,000 |
| Investor transfers USDC to Solana wallet | No — stablecoin transfer | No CTR |
| Investor buys ST22 on CEDEX with USDC | No — stablecoin settlement | No CTR |
| Investor sells ST22 on CEDEX, receives USDC | No — stablecoin settlement | No CTR |
| Investor sells USDC on Coinbase for USD bank deposit | Yes — at Coinbase | Coinbase files if ≥$10,000 |

### BSA Obligations

Empire Stock Transfer's BSA obligations apply to all OTCM transactions regardless of settlement currency. SAR filing thresholds (≥$5,000 suspicious activity) are evaluated on the USD-equivalent value of stablecoin transactions — not only on fiat transactions.

---

## 13. Developer Integration

### Checking Investor's Stablecoin Balance

```typescript
import { getAssociatedTokenAddress, getAccount } from '@solana/spl-token';

const USDC_MINT = new PublicKey('EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v');
const PYUSD_MINT = new PublicKey('2b1kV6DkPAnxd5ixfnxCpjxmKwqjjaYmCZfHsFu24GXo');

// Get USDC balance
const usdcAta = await getAssociatedTokenAddress(USDC_MINT, walletPubkey);
const usdcAccount = await getAccount(connection, usdcAta);
const usdcBalance = Number(usdcAccount.amount) / 1e6; // 6 decimals

// Get PYUSD balance
const pyusdAta = await getAssociatedTokenAddress(PYUSD_MINT, walletPubkey);
const pyusdAccount = await getAccount(connection, pyusdAta);
const pyusdBalance = Number(pyusdAccount.amount) / 1e6; // 6 decimals
```

### Executing a CEDEX Swap via SDK

```typescript
import { OtcmClient } from '@otcm-protocol/sdk';

const client = new OtcmClient({ network: 'mainnet-beta' });

// Buy ST22 tokens with USDC
const result = await client.cedex.swap({
  inputMint: 'EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v', // USDC
  outputMint: '<ST22_MINT_ADDRESS>',
  amountIn: 100_000_000_000n,  // 100,000 USDC (6 decimals)
  slippageBps: 100,            // 1% slippage tolerance
});

// result.outputAmount: ST22 tokens received
// result.feesPaid: { issuer, staking, protocol, pool }
// result.txSignature: Solana transaction signature
```

### Estimating a Swap Before Execution

```typescript
const estimate = await client.cedex.estimateSwap({
  inputMint: 'EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v',
  outputMint: '<ST22_MINT_ADDRESS>',
  amountIn: 100_000_000_000n,
});

// estimate.expectedOutput: ST22 tokens
// estimate.priceImpactBps: price impact in basis points
// estimate.feeBreakdown: { issuer, staking, protocol, pool }
// estimate.wouldSucceed: boolean (pre-flight compliance check)
// estimate.failureReason?: string (if wouldSucceed is false)
```

---

## 14. Investor FAQ

**Q: Can I pay with a credit card?**

Not directly on CEDEX. You can purchase USDC via MoonPay or Transak using a credit/debit card, then use that USDC on CEDEX. Card purchases may incur the on-ramp provider's fees (typically 1–3%).

**Q: Can I pay with SOL?**

No. ST22 purchases settle exclusively in USDC or PYUSD. This is a regulatory architecture decision — stablecoins provide price stability required for Reg D subscription amounts and issuer USD proceeds.

**Q: Can I pay with Bitcoin or Ethereum?**

No. Convert BTC or ETH to USDC on any exchange (Coinbase, Kraken, etc.), then use USDC on CEDEX.

**Q: What if USDC de-pegs?**

If USDC deviates >2% from $1.00, CEDEX halts USDC acceptance for new orders. You can use PYUSD instead (or vice versa). Existing positions are unaffected.

**Q: How do I get my money back as USD?**

Sell your ST22 tokens on CEDEX (after holding period) → receive USDC/PYUSD → transfer to Coinbase/Kraken/PayPal → withdraw as USD to your bank. The off-ramp process is the reverse of the on-ramp.

**Q: Are stablecoin transactions reported to the IRS?**

OTCM Protocol does not provide tax advice. Generally, stablecoin-to-ST22 swaps may be taxable events. Consult a qualified tax advisor. CEDEX provides transaction history exports for tax reporting purposes.

**Q: Why not just use a bank wire?**

Bank wires cannot settle atomically with on-chain token delivery. A wire takes 1–5 business days, operates during banking hours only, and creates settlement risk (investor sends wire but tokens aren't delivered, or vice versa). Stablecoin settlement is instant, 24/7, and atomic — both sides of the trade complete in the same Solana transaction or neither does.

**Q: Is there a minimum purchase amount?**

The minimum is determined by the issuer's offering terms and CEDEX's minimum order size (configurable per ST22 token). There is no platform-wide minimum imposed by the stablecoin settlement layer.

**Q: Do I need both USDC and PYUSD?**

No. Either one works. CEDEX accepts both interchangeably. Most investors use whichever stablecoin is easiest for them to acquire.

---

## Related Documentation

- CEDEX API Reference — Swap endpoints, estimate endpoints, order types
- SDK Reference — OtcmClient swap and estimate methods
- Tokenomics Deep Dive — 5% fee structure and distribution
- Compliance Integration Guide — BSA/AML implications, CTR filing
- FAQ and Troubleshooting — Common trading issues and error resolution
- Architecture Decisions — ADR-009 (GENIUS Act stablecoin settlement)

---

*OTCM Protocol Stablecoin Settlement Guide · V8.0 · March 2026*
