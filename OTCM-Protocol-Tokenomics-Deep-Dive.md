# OTCM Protocol Tokenomics Deep Dive

**Two-Token Architecture · Fee Flows · Staking Mechanics · Global Pool Economics**

Complete economic architecture of OTCM Protocol — how value is created, distributed, locked, and burned across the platform. This page expands on Whitepaper V8 Section 12 with flow diagrams, worked examples, and on-chain verification for every economic claim.

---

## Table of Contents

1. Two-Token Architecture
2. Token Class Comparison
3. The 5% Fee Architecture
4. Fee Flow Diagram
5. Primary Offering Economics
6. Secondary Trading Economics
7. Issuer Revenue Model
8. Staking Mechanics
9. Staking Reward Calculation
10. 2% Staking Reinvestment
11. GROO Bonding Curve
12. GROO Graduation
13. Global Pool Funding Sources
14. Global Pool Growth Model
15. Deflationary Burn Mechanics
16. Fee Justification — Traditional vs OTCM
17. On-Chain Verification

---

## 1. Two-Token Architecture

OTCM Protocol operates exactly two token classes. They are architecturally, legally, and economically distinct. They are not interchangeable.

```
┌──────────────────────────────────┬──────────────────────────────────┐
│        GROO UTILITY TOKEN        │     ST22 DIGITAL SECURITIES      │
├──────────────────────────────────┼──────────────────────────────────┤
│  Issued by: Groovy Company, Inc. │  Issued by: Third-party issuer   │
│  Backing: None                   │  Backing: 1:1 Common Class B     │
│  Type: Utility Token             │  Type: Category 5 Digital        │
│  Regulator: CFTC (pending)       │        Security (SEC)            │
│  Venue: CEDEX + CEXs             │  Venue: CEDEX exclusively        │
│  Supply: Fixed + burns           │  Supply: Fixed per offering      │
│  Fee: CEX fee schedule           │  Fee: 5% on every transaction    │
│  Purpose: Ecosystem utility      │  Purpose: Equity tokenization    │
└──────────────────────────────────┴──────────────────────────────────┘
```

**GROO is NOT a security.** GROO is NOT an STO. GROO is NOT backed by shares. Under Release No. 33-11412, GROO is classified as either Category 1 (Digital Commodity) or Category 3 (Digital Tool) — formal counsel determination pending. GROO funds the Solana Treasury, which seeds the Global Unified CEDEX Liquidity Pool.

**ST22 tokens ARE securities.** Each ST22 token represents 1:1 beneficial ownership in Common Class B shares held in irrevocable custody at Empire Stock Transfer. Classified as Category 5 Digital Securities under SEC Release No. 33-11412. Issued exclusively under Reg D (US accredited investors) and Reg S (non-US investors).

---

## 2. Token Class Comparison

| Attribute | GROO Utility Token | ST22 Digital Securities |
|---|---|---|
| **Issuer** | Groovy Company, Inc. dba OTCM Protocol | Third-party OTC company (per issuer) |
| **Backing** | None | 1:1 Common Class B shares (Empire custody) |
| **Custodian** | N/A | Empire Stock Transfer (§17A) |
| **Regulatory basis** | CFTC (pending determination) | SEC Release No. 33-11412, Reg D / Reg S |
| **Primary function** | Governance, staking rewards, fee discounts, AI Module access, Solana Treasury funding | Equity tokenization for OTC Microcap companies and foreign exchanges |
| **Secondary market** | Centralized exchanges (Binance, Kraken, Coinbase) — not CEDEX | CEDEX exclusively |
| **Supply model** | Fixed issuance with ongoing burns from AI Module operations | Fixed per offering — 100% distributed to investors |
| **5% fee applies?** | No — trades on CEXs under their fee structures | Yes — 5% on primary offering + all CEDEX secondary trades |
| **Transfer Hook** | 42 controls enforced | 42 controls enforced |
| **Holding period** | Rule 144 (6 months US) / Reg S (12 months non-US) | Same |
| **Bonding curve** | Yes — GROO only (linear, graduates to CPMM) | No — third-party issuers trade via CPMM immediately |

---

## 3. The 5% Fee Architecture

A single unified 5% transaction fee (500 basis points) applies to every ST22 Digital Securities transaction — both primary offering purchases and secondary CEDEX trades. The fee is enforced at the SPL Token-2022 Transfer Fee Extension level — it cannot be bypassed by any wallet, DEX, or smart contract.

### Fee Distribution

| Recipient | Rate | BPS | Purpose | Lock Status |
|---|---|---|---|---|
| **Issuer treasury** | 2.00% | 200 | Direct revenue to the tokenizing company | Withdrawable by issuer |
| **GROO staking pool** | 1.50% | 150 | Distributed to GROO stakers per epoch | Distributed to stakers |
| **Protocol operations** | 1.06% | 106 | Infrastructure, compliance oracles, development | Withdrawable by OTCM Protocol |
| **Global Unified CEDEX Pool** | 0.44% | 44 | Permanent pool depth accumulation | **PERMANENTLY LOCKED** |
| **TOTAL** | **5.00%** | **500** | | |

### On-Chain Invariant

```rust
// Enforced in fee distribution logic — verified by Certora E.5
assert!(
    pool_fee + issuer_fee + staking_fee + protocol_fee == total_fee
);
// 44 + 200 + 150 + 106 == 500 BPS
```

Certora Prover invariant E.5 formally verifies that the actual fee deducted on every trade is within 1 lamport of the expected 5%. Rounding floors (favors the pool — k only increases).

---

## 4. Fee Flow Diagram

```
INVESTOR buys or sells ST22 on CEDEX
  │
  │  Trade amount: $10,000
  │  Fee (5%): $500
  │
  ▼
FEE DISTRIBUTION (atomic, on-chain, per transaction)
  │
  ├──► ISSUER TREASURY ────────────── $200.00  (2.00%)
  │    └─ Issuer's designated Solana wallet
  │       Withdrawable. No lock. Passive revenue.
  │
  ├──► GROO STAKING POOL ─────────── $150.00  (1.50%)
  │    └─ Distributed to stakers per 2.6-day epoch
  │       8–60% APY depending on staking tier
  │
  ├──► PROTOCOL OPERATIONS ────────── $106.00  (1.06%)
  │    └─ Infrastructure, oracles, compliance, development
  │       Withdrawable by OTCM Protocol multi-sig
  │
  └──► GLOBAL POOL ────────────────── $44.00   (0.44%)
       └─ PERMANENTLY LOCKED
          No withdrawal function exists
          Pool program is immutable
          LP tokens burned at initialization
          Certora E.3 proves non-extractability
```

---

## 5. Primary Offering Economics

When an accredited investor purchases ST22 tokens during the Reg D offering, the 5% fee is deducted from the gross subscription.

### Worked Example — Primary Purchase

```
Investor subscribes:                    $100,000

Fee (5%):                               $5,000
  ├─ Issuer treasury (2.00%):           $2,000
  ├─ GROO staking pool (1.50%):         $1,500
  ├─ Protocol operations (1.06%):       $1,060
  └─ Global Pool (0.44%):              $440 (PERMANENTLY LOCKED)

Net to issuer:                          $95,000
Tokens to investor:                     100% of purchased amount
```

The investor receives 100% of the tokens purchased — the fee is a cost of platform access, not dilution. The issuer receives 95 cents of every dollar invested (the remaining 5 cents funds the ecosystem).

### ST22 Token Distribution — Primary Offering

| Allocation | Percentage | Recipient |
|---|---|---|
| Verified accredited investors | 100% | Empire-verified wallets |
| OTCM Protocol | 0% | No platform token allocation |
| Issuer retention | 0% | No issuer holdback |
| Team / advisor | 0% | No team allocation from offering |
| Vesting | 0% | No vesting schedule imposed |

Every ST22 token minted is delivered to an Empire-verified accredited investor. No tokens are withheld by the platform, the issuer, or any team. This is a distinctive property — most tokenization platforms retain 10–20% for the team and advisors.

---

## 6. Secondary Trading Economics

After the mandatory holding period (Rule 144: 6 months US / Reg S: 12 months non-US), investors sell ST22 tokens on CEDEX. The same 5% fee applies to every secondary trade.

### Worked Example — CEDEX Trade

```
Investor A sells 1,000 ST22 tokens at $5.00 each

Gross trade value:                      $5,000.00
Fee (5%):                               $250.00
  ├─ Issuer treasury (2.00%):           $100.00
  ├─ GROO staking pool (1.50%):         $75.00
  ├─ Protocol operations (1.06%):       $53.00
  └─ Global Pool (0.44%):              $22.00 (PERMANENTLY LOCKED)

Net to seller (Investor A):             $4,750.00
Tokens to buyer (Investor B):           1,000 ST22

Investor B's holding period starts NOW
  └─ US (Reg D): locked 6 months
  └─ NonUS (Reg S): locked 12 months
```

### Fee Application in CPMM

The 5% fee is applied before the CPMM invariant calculation:

```rust
pub fn calculate_swap(
    input_amount: u64,
    input_reserve: u64,
    output_reserve: u64,
) -> Result<SwapResult> {
    // Fee deducted FIRST — 500 bps (5%)
    let fee_amount = input_amount
        .checked_mul(500).unwrap()
        .checked_div(10_000).unwrap();

    let input_with_fee = (input_amount - fee_amount) as u128;

    // CPMM: x × y = k (with u128 intermediate)
    let numerator = input_with_fee
        .checked_mul(output_reserve as u128).unwrap();
    let denominator = (input_reserve as u128)
        .checked_mul(10_000).unwrap()
        .checked_add(input_with_fee).unwrap();

    // Floor rounding — trader receives slightly less, k never decreases
    let output_amount = (numerator / denominator) as u64;

    Ok(SwapResult {
        output_amount,
        fee_amount,
        new_input_reserve: input_reserve + input_amount,
        new_output_reserve: output_reserve - output_amount,
    })
}
```

Because the fee increases the effective input before the invariant calculation, k grows with every trade. The Global Pool mathematically deepens with every ST22 transaction — this is a mathematical property, not a policy.

---

## 7. Issuer Revenue Model

Issuers earn 2% of every CEDEX trade (200 bps) — automatically routed to their designated treasury wallet on every transaction. This is passive, perpetual revenue that requires zero action from the issuer.

### Issuer Revenue Projections

| Daily CEDEX Volume (per issuer) | Annual Trades | Issuer Revenue (2%) | Annualized |
|---|---|---|---|
| $10,000 | $3.65M | $200/day | $73,000 |
| $50,000 | $18.25M | $1,000/day | $365,000 |
| $100,000 | $36.5M | $2,000/day | $730,000 |
| $500,000 | $182.5M | $10,000/day | $3,650,000 |
| $1,000,000 | $365M | $20,000/day | $7,300,000 |

### Issuer Cost vs Revenue

| Expense | Cost | Frequency |
|---|---|---|
| Issuer onboarding fee | $1,000–$25,000 | One-time |
| Market maker | $0 | Never — Global Pool eliminates |
| Exchange listing fee | $0 | Never — CEDEX listing included |
| Ongoing platform fee | $0 | Never — traders pay the 5% fee |
| **Revenue from 2% issuer allocation** | **$73K–$7.3M/year** | **Automatic, perpetual** |

The economic proposition for issuers is straightforward: a one-time fee of $1K–$25K buys permanent access to a 24/7 secondary market with automatic passive revenue. No issuer on any traditional OTC market receives revenue from secondary trading of their own shares.

---

## 8. Staking Mechanics

### Overview

GROO stakers earn a share of the 1.50% staking allocation from every ST22 trade on CEDEX. Rewards are distributed per epoch (2.6 days / ~563,000 Solana slots). APY ranges from 8% to 60% depending on staking tier and total staked supply.

### Staking Tiers

| Tier | Minimum Stake | APY Range | Platform Benefits |
|---|---|---|---|
| **Bronze** | 1,000 GROO | 8–15% | Basic CEDEX access, standard API rate limits |
| **Silver** | 10,000 GROO | 15–30% | Reduced CEDEX fees, enhanced API tier, AI Module basic access |
| **Gold** | 50,000 GROO | 30–45% | Priority CEDEX execution, full AI Module access, governance voting |
| **Platinum** | 250,000 GROO | 45–60% | Institutional API tier, IDOS pipeline access, weighted governance |

### Epoch Structure

| Parameter | Value |
|---|---|
| Epoch duration | ~563,000 Solana slots (~2.6 days) |
| Epochs per year | ~140 |
| Reward distribution | End of each epoch — automatic on-chain |
| Compounding | Automatic if auto-compound enabled |
| Unstaking cooldown | 1 epoch (2.6 days) |
| Minimum stake duration | 1 epoch |

### Staking Fee Source

```
EVERY ST22 TRADE ON CEDEX
  │
  ├─ 1.50% of trade value (150 bps) → GROO Staking Pool
  │
  ▼
EPOCH END (~every 2.6 days)
  │
  ├─ Total staking pool balance calculated
  ├─ Distributed pro-rata to all stakers based on:
  │    ├─ Staked amount (weight)
  │    ├─ Staking tier (multiplier)
  │    └─ Epoch participation (full epoch required)
  │
  ├─ 98% → to staker wallets (or auto-compound)
  └─ 2% → to Global Unified CEDEX Liquidity Pool (PERMANENTLY LOCKED)
```

---

## 9. Staking Reward Calculation

### Formula

```rust
pub fn calculate_epoch_reward(
    staked_amount: u64,
    apy_basis_points: u16,   // 800–6000 (8%–60%)
    epoch_duration_slots: u64,
    slots_per_year: u64,
) -> Result<u64> {
    require!(
        apy_basis_points >= 800 && apy_basis_points <= 6000,
        StakingError::ApyOutOfBounds
    );

    let reward = (staked_amount as u128)
        .checked_mul(apy_basis_points as u128)?
        .checked_mul(epoch_duration_slots as u128)?
        .checked_div(slots_per_year as u128 * 10_000)?;

    u64::try_from(reward).map_err(|_| error!(StakingError::Overflow))
}
```

### Worked Example

```
Staker: 50,000 GROO (Gold tier)
APY: 35% (3,500 bps)
Epoch: 563,000 slots
Slots/year: ~78,840,000

Epoch reward = (50,000 × 3,500 × 563,000) / (78,840,000 × 10,000)
             = 98,525,000,000,000 / 788,400,000,000
             = 124.97 GROO per epoch

Pre-reinvestment:    124.97 GROO
2% to Global Pool:    -2.50 GROO
Net to staker:       122.47 GROO

Annualized (140 epochs): 122.47 × 140 = 17,145.8 GROO
Effective APY:           17,145.8 / 50,000 = 34.29%
  (Slightly below 35% nominal due to 2% reinvestment)
```

### APY Bounds

| Bound | Value | Enforcement |
|---|---|---|
| Minimum APY | 8% (800 bps) | Hard-coded — governance cannot reduce below |
| Maximum APY | 60% (6,000 bps) | Hard-coded — governance cannot increase above |
| APY adjustment | Via governance proposal | 48-hour timelock, max 10% change per proposal |

---

## 10. 2% Staking Reinvestment

Two percent of every staking reward distribution is automatically routed to the Global Unified CEDEX Liquidity Pool before rewards reach staker wallets.

### Enforcement

```rust
pub const LP_REINVESTMENT_BPS: u16 = 200; // 2% — HARDCODED — NOT CONFIGURABLE
```

This is immutable Transfer Hook logic. There is no administrative function, upgrade path, or governance mechanism to disable or reduce the 2% reinvestment. It is mathematically inevitable that 2% of all staking rewards flow to the Global Pool every epoch.

### Growth Effect

| Total GROO Staked | Average APY | Annual Staking Rewards | 2% to Global Pool |
|---|---|---|---|
| 10,000,000 GROO | 25% | 2,500,000 GROO | 50,000 GROO |
| 50,000,000 GROO | 25% | 12,500,000 GROO | 250,000 GROO |
| 100,000,000 GROO | 25% | 25,000,000 GROO | 500,000 GROO |

This creates a structural link between staking participation and secondary market liquidity — as more GROO is staked, more capital flows to the pool, deepening liquidity for all ST22 issuers.

---

## 11. GROO Bonding Curve

The bonding curve applies exclusively to the GROO token during its initial price discovery phase. Third-party ST22 issuers do NOT have a bonding curve — their tokens trade via CPMM against the Global Pool immediately after the holding period.

### Linear Formula

```
P(n) = P₀ + (g × n)

Where:
  P₀ = 0.000001 SOL  (1,000 lamports)  — initial price
  g  = 0.0000000079 SOL per token       — price gradient
  n  = tokens issued (current supply)
```

### Bonding Curve Account

```rust
pub struct BondingCurve {
    pub token_mint:           Pubkey,
    pub initial_price:        u64,     // lamports (1,000)
    pub price_gradient:       u64,     // lamports per token
    pub tokens_issued:        u64,     // current circulating supply
    pub sol_reserve:          u64,     // SOL collected in curve
    pub is_graduated:         bool,    // false until graduation
    pub graduation_timestamp: Option<i64>,
}
```

### Price Progression

| Tokens Issued | Price (SOL) | Price (USD at $150/SOL) |
|---|---|---|
| 0 | 0.000001 | $0.00015 |
| 1,000,000 | 0.00891 | $1.34 |
| 5,000,000 | 0.04051 | $6.08 |
| 10,000,000 | 0.07901 | $11.85 |
| 25,000,000 | 0.19851 | $29.78 |
| 50,000,000 | 0.39601 | $59.40 |

### Key Properties

| Property | Detail |
|---|---|
| Predictable | Linear formula — price appreciation is deterministic based on supply |
| Transparent | On-chain — anyone can calculate the exact price at any supply level |
| Irreversible | Once tokens are sold into the curve, the SOL reserve grows monotonically |
| GROO only | No third-party issuer uses a bonding curve |

---

## 12. GROO Graduation

The GROO token graduates from bonding curve to permanent CPMM trading upon satisfying any one of three criteria (OR logic):

### Graduation Criteria

| Criterion | Threshold | Rationale |
|---|---|---|
| **Market cap** | ≥$250,000 USD | Sufficient depth for stable CPMM operation |
| **Holder count** | ≥127,000 unique wallets | ~0.5% of Solana active wallets — genuine community |
| **Time elapsed** | ≥72 hours since deployment | Minimum stabilization period |

### Graduation State Transition (Atomic, Irreversible)

```
GRADUATION TRIGGER MET (any one criterion)
  │
  ├─ Step 1: BONDING CURVE DEACTIVATED
  │    └─ is_graduated = true (immutable state flag)
  │    └─ Buy/sell via curve permanently disabled
  │
  ├─ Step 2: LIQUIDITY MIGRATION
  │    └─ ALL SOL accumulated in bonding curve reserve
  │       transfers to Global Unified CEDEX Liquidity Pool
  │
  ├─ Step 3: CPMM POOL INITIALIZED
  │    └─ Pool initializes with graduated supply + migrated SOL
  │    └─ liquidity_locked = true (permanent)
  │    └─ LP tokens minted and immediately burned
  │
  └─ Step 4: SECONDARY TRADING ACTIVATED
       └─ GROO trades on CEDEX via CPMM
       └─ All 42 Transfer Hook controls enforced
       └─ 5% fee applies to all trades
```

### Post-Graduation

After graduation, GROO trades identically to any ST22 token on CEDEX — the same CPMM engine, the same 42 Transfer Hook controls, the same 5% fee distribution. The bonding curve ceases to exist.

---

## 13. Global Pool Funding Sources

The Global Unified CEDEX Liquidity Pool is funded by multiple protocol-owned, continuously compounding sources. No single source is dependent on any individual issuer.

### Source 1: OTCM Protocol Solana Treasury

| Attribute | Detail |
|---|---|
| Type | One-time seed at launch |
| Source | OTCM Protocol SOL treasury |
| Amount | Target: $2M at launch |
| Lock | LP tokens burned — permanent |
| Purpose | Founding liquidity depth — ensures day-one secondary market |

### Source 2: OTCM Staking Pool (2% Reinvestment)

| Attribute | Detail |
|---|---|
| Type | Continuous, per-epoch |
| Source | 2% of all staking rewards across all GROO stakers |
| Lock | Permanent — immutable Transfer Hook logic |
| Enforcement | `LP_REINVESTMENT_BPS: u16 = 200` — hardcoded, not configurable |
| Purpose | Continuous pool deepening tied to staking participation |

### Source 3: 0.44% Fee Lock (Per Transaction)

| Attribute | Detail |
|---|---|
| Type | Continuous, per-trade |
| Source | 0.44% of every ST22 trade across all issuers on CEDEX |
| Lock | Permanent — routed to locked Global Pool |
| Ceiling | None — grows with trading volume indefinitely |
| Purpose | Primary ongoing accumulation mechanism |

### Source 4: Investor Secondary Sales

| Attribute | Detail |
|---|---|
| Type | Continuous, post-holding-period |
| Source | Accredited investor sell orders route through CPMM |
| Lock | Trading proceeds add buy-side depth to pool |
| Purpose | Natural liquidity deepening from Reg D/S holding period expiry |

### Source 5: GROO Graduation Migration

| Attribute | Detail |
|---|---|
| Type | One-time (at GROO graduation) |
| Source | All SOL accumulated in GROO bonding curve reserve |
| Lock | Permanent — migrated to locked pool |
| Purpose | Bootstrapped GROO liquidity becomes permanent pool depth |

### Funding Diagram

```
                    GLOBAL UNIFIED CEDEX LIQUIDITY POOL
                    ┌─────────────────────────────────┐
                    │                                 │
   TREASURY SEED ──►│                                 │
   ($2M at launch)  │                                 │
                    │      PERMANENTLY LOCKED          │
   STAKING 2% ────►│      LP tokens burned            │
   (per epoch)      │      No withdrawal function      │
                    │      Program immutable            │
   0.44% FEE ─────►│      Certora E.3 verified        │
   (per trade)      │                                 │
                    │                                 │
   INVESTOR ───────►│                                 │
   SALES            │                                 │
   (post-holding)   │                                 │
                    │                                 │
   GROO ───────────►│                                 │
   GRADUATION       │                                 │
   (one-time)       └─────────────────────────────────┘
                              │
                              ▼
                    Available to ALL ST22 issuers
                    simultaneously via CPMM
```

---

## 14. Global Pool Growth Model

### Base Case Assumptions

| Assumption | Value |
|---|---|
| Issuer onboardings | 8 in Year 1, growing 25% annually |
| Initial annual CEDEX volume | $500M |
| Volume growth | 80% annually |
| GROO staking participation | 50% of circulating supply |
| Treasury seed | $2M at launch |

### Five-Year TVL Projection

| Period | Treasury + Staking | Fee (0.44%) | Staking 2% | Investor Sales | Year Total | Cumulative TVL |
|---|---|---|---|---|---|---|
| **Launch** | $2.00M | — | — | — | $2.00M | $2.00M |
| **Year 1** | — | $2.39M | $0.10M | $0.50M | $2.99M | $4.99M |
| **Year 2** | — | $2.55M | $0.30M | $1.20M | $4.05M | $9.04M |
| **Year 3** | — | $6.38M | $0.80M | $2.50M | $9.68M | $18.72M |
| **Year 4** | — | $12.76M | $1.50M | $4.00M | $18.26M | $36.98M |
| **Year 5** | — | $25.51M | $2.00M | $5.00M | $32.51M | **$65.29M+** |

### Capital Source Evolution

In Year 1, the treasury seed dominates pool TVL ($2M of $4.99M = 40%). By Year 3, cumulative fee accumulation surpasses the initial seed. By Year 5, the perpetual fee mechanism alone has contributed ~$50M in locked depth — the pool is self-sustaining at institutional scale.

### Network Effect

```
MORE ISSUERS → MORE TRADING VOLUME → MORE FEES → DEEPER POOL
     ↑                                                  │
     └──── DEEPER POOL → BETTER PRICES → ATTRACTS ─────┘
                                          MORE ISSUERS
```

Every new issuer inherits the existing pool's depth immediately — no bootstrapping, no dedicated market maker, no per-issuer liquidity sourcing. The pool grows with every trade across every issuer, creating a self-reinforcing network effect.

---

## 15. Deflationary Burn Mechanics

GROO supply is subject to ongoing deflationary pressure through per-operation burns on AI Module usage. Burns are irreversible and auditable on-chain.

### Burn Triggers

| Operation | Burn Amount | Frequency |
|---|---|---|
| **IDOS score query** | Fixed GROO per query | Per issuer analyzed |
| **Wallet profiling** | Fixed GROO per batch | Per investor targeting batch |
| **EDGAR NLP pipeline** | Fixed GROO per filing processed | Per SEC filing analyzed |
| **AI Module advanced features** | Tier-dependent GROO | Per feature invocation |

### Burn Mechanics

```rust
// Burns execute at the smart contract level — irreversible
pub fn burn_for_ai_operation(
    ctx: Context<AiBurn>,
    amount: u64,
    operation_type: AiOperationType,
) -> Result<()> {
    // Transfer GROO from user to burn address
    token::burn(
        CpiContext::new(
            ctx.accounts.token_program.to_account_info(),
            Burn {
                mint: ctx.accounts.groo_mint.to_account_info(),
                from: ctx.accounts.user_groo_account.to_account_info(),
                authority: ctx.accounts.user.to_account_info(),
            },
        ),
        amount,
    )?;

    emit!(AiBurnEvent {
        user: ctx.accounts.user.key(),
        amount,
        operation: operation_type,
        remaining_supply: ctx.accounts.groo_mint.supply - amount,
    });

    Ok(())
}
```

### Deflationary Impact

As AI Module usage grows (more issuers analyzed, more investors targeted), circulating GROO supply decreases permanently. Combined with the 2% staking reinvestment lock, the effective circulating supply trends downward while demand for staking (to earn the 1.5% fee allocation) trends upward.

---

## 16. Fee Justification — Traditional vs OTCM

### Traditional OTC Market Costs

| Cost | Traditional OTC | OTCM Protocol |
|---|---|---|
| Market maker | $5,000–$20,000/month | **$0** (Global Pool) |
| Exchange listing | $10,000–$100,000+ | **$0** (included) |
| Annual maintenance | $5,000–$50,000/year | **$0** |
| Compliance / legal | $10,000–$50,000/year | **Built into platform** |
| Transfer agent | $3,000–$10,000/year | **Empire — integrated** |
| Trading fee (per trade) | 0.5–2% (broker-dependent) | **5%** (transparent, fixed) |
| **Total annual cost** | **$33,000–$230,000+** | **$1,000–$25,000 one-time** |
| **Revenue to issuer** | **$0** | **2% of all trading volume** |

### Fee Comparison — What You Get

| Feature | Traditional 0.5–2% Fee | OTCM 5% Fee |
|---|---|---|
| 42 compliance controls per trade | No | Yes |
| Real-time custody attestation (~400ms) | No | Yes |
| OFAC screening per trade | No | Yes |
| AML scoring per trade | No | Yes |
| Holding period enforcement | Manual / honor system | On-chain, immutable |
| Circuit breakers | Exchange-dependent | Automated, on-chain |
| Anti-rugpull guarantee | No | Yes (LP burned) |
| Issuer revenue from secondary trading | No | Yes (2% per trade) |
| 24/7/365 trading | No | Yes |
| Permanent liquidity | No | Yes |

The 5% fee is not a premium over traditional infrastructure — it is the cost of 42 compliance controls, permanent liquidity, and a level of investor protection that does not exist anywhere in traditional OTC markets.

---

## 17. On-Chain Verification

### Verify Fee Configuration

```bash
# Read SecurityConfig for a specific mint — check fee parameters
anchor account otcm_transfer_hook SecurityConfig <PDA> \
  --provider.cluster mainnet | jq '{
    total_fee_bps: .totalFeeBps,
    pool_fee_bps: .poolFeeBps,
    issuer_fee_bps: .issuerFeeBps,
    staking_fee_bps: .stakingFeeBps,
    protocol_fee_bps: .protocolFeeBps
  }'
# Expected: 500, 44, 200, 150, 106
```

### Verify Global Pool Is Permanently Locked

```bash
# LP supply must be 0
spl-token supply <LP_MINT> \
  --program-id TokenzQdBNbLqP5VEhdkAS6EPFLC1PHnBqCXEpPxuEb
# Expected: 0

# Pool program must have no upgrade authority (immutable)
solana program show <POOL_PROGRAM_ID> | grep "Authority"
# Expected: "Authority: none"
```

### Verify 2% Staking Reinvestment Is Hardcoded

```bash
# This value is in the deployed program bytecode — not adjustable
# Certora formal verification confirms it cannot be changed
# Auditors can verify by examining the program binary
```

### Verify CPMM Invariant Growth

```bash
# Check that k (product invariant) only increases
curl -s https://api.cedex.market/v1/pool/<MINT>/stats | jq '{
  k_current: .k_value,
  k_at_initialization: .k_initial,
  k_growth_pct: .k_growth_percentage,
  total_trades: .total_trades
}'
# k_current >= k_initial (always — mathematically guaranteed)
```

---

## Related Documentation

- Whitepaper V8 Section 4 — Global Unified CEDEX Liquidity Pool
- Whitepaper V8 Section 5 — AMM and CEDEX (CPMM math, bonding curve)
- Whitepaper V8 Section 12 — Tokenomics (complete economic architecture)
- Architecture Decisions — ADR-003 (Global Pool), ADR-004 (LP burned), ADR-007 (5% fee)
- Smart Contract Reference — Fee distribution instruction, staking program
- Network Configuration — Fee BPS parameters, staking configuration

---

*OTCM Protocol Tokenomics Deep Dive · V8.0 · March 2026*
