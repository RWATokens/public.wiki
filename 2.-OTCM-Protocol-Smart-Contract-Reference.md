# OTCM Protocol Smart Contract Reference

**On-Chain Program Documentation · Rust / Anchor · Solana Mainnet-Beta**

Complete reference for all five OTCM Protocol on-chain programs — instruction indexes, account schemas, PDA derivations, CPI interfaces, state machines, events, error codes, and upgrade authority documentation.

---

## Table of Contents

1. Program Registry
2. otcm_transfer_hook
3. otcm_amm
4. otcm_liquidity_pool
5. otcm_governance
6. otcm_oracle_aggregator
7. PDA Registry (All Programs)
8. Event Registry (All Programs)
9. State Machines
10. Upgrade Authority Model
11. Cross-Program Invocation Map
12. Deployment Verification

---

## 1. Program Registry

| Program | Program ID | Language | Upgrade Authority | Audit |
|---|---|---|---|---|
| `otcm_transfer_hook` | `OTCMhook1111111111111111111111111111111` | Rust / Anchor | 5-of-9 multi-sig + 24h timelock | Certora + Quantstamp + Halborn |
| `otcm_amm` | `OTCMamm11111111111111111111111111111111` | Rust / Anchor | 5-of-9 multi-sig + 24h timelock | Certora + OtterSec |
| `otcm_liquidity_pool` | `OTCMpool1111111111111111111111111111111` | Rust / Anchor | **Immutable** (no upgrade authority) | Certora |
| `otcm_governance` | `OTCMgov11111111111111111111111111111111` | Rust / Anchor | 3-of-5 multi-sig | Halborn |
| `otcm_oracle_aggregator` | `OTCMorac1111111111111111111111111111111` | Rust / Anchor | 5-of-9 multi-sig + 24h timelock | Quantstamp |

> Program IDs above are placeholders. Production addresses published at mainnet deployment (Q3 2026) in the Network Configuration wiki page.

### Dependencies

```
[dependencies]
anchor-lang = "0.30.1"
anchor-spl = "0.30.1"
spl-token-2022 = "3.0"
spl-transfer-hook-interface = "0.7"
```

---

## 2. otcm_transfer_hook

**Purpose:** Enforce 42 sequential security controls on every ST22 token transfer via SPL Token-2022 CPI. The foundational security layer — all other programs depend on this.

### 2.1 Program Structure

```
programs/transfer-hook/src/
├── lib.rs                       // Program entrypoint + Anchor dispatch
├── instructions/
│   ├── mod.rs
│   ├── initialize.rs            // SecurityConfig + ExtraAccountMetaList init
│   ├── initialize_holding.rs    // HoldingPeriodAccount creation
│   ├── transfer_hook.rs         // Main hook — 42 controls
│   └── admin.rs                 // Parameter updates (governance-gated)
├── state/
│   ├── mod.rs
│   ├── security_config.rs       // Per-mint security parameters
│   ├── holding_period.rs        // Per-investor-mint holding lock
│   ├── circuit_breaker.rs       // Circuit breaker state
│   └── volume_tracker.rs        // 24h rolling volume window
├── errors.rs                    // TransferHookError (6001–6042)
└── utils/
    ├── validation.rs            // Control logic implementations
    └── math.rs                  // u128 overflow-safe arithmetic
```

### 2.2 Instructions

#### `initialize_security_config`

Creates the SecurityConfig PDA for a new ST22 mint. Called once at mint creation. Irreversible — cannot be re-initialized.

```rust
pub fn initialize_security_config(
    ctx: Context<InitializeSecurityConfig>,
    params: SecurityConfigParams,
) -> Result<()>;
```

**Accounts:**

| Account | Type | Signer | Writable | Description |
|---|---|---|---|---|
| `mint` | `Account<Mint>` | No | No | ST22 mint (Token-2022) |
| `security_config` | `Account<SecurityConfig>` | No | Yes | PDA: `[b"security-config", mint]` |
| `extra_account_meta_list` | `Account<ExtraAccountMetaList>` | No | Yes | PDA: Token-2022 resolution list |
| `authority` | `Signer` | Yes | No | 5-of-9 multi-sig |
| `system_program` | `Program<System>` | No | No | |

**Parameters:**

```rust
pub struct SecurityConfigParams {
    pub max_wallet_percent:        u16,   // Default: 499 (4.99%)
    pub circuit_breaker_threshold: u16,   // Default: 3000 (30%)
    pub circuit_breaker_cooldown:  i64,   // Default: 86400 (24h)
    pub price_impact_max_bps:      u16,   // Default: 200 (2%)
    pub twap_window_secs:          u32,   // Default: 1800 (30 min)
    pub holding_period_enabled:    bool,  // Default: true
}
```

**Constraints:**
- Mint must be Token-2022 with Transfer Hook extension pointing to this program
- Authority must be the registered 5-of-9 multi-sig
- Can only be called once per mint — re-initialization returns `AlreadyInitialized`

---

#### `initialize_holding_period`

Creates a HoldingPeriodAccount PDA when ST22 tokens are delivered to an investor. Called by Empire Stock Transfer's onboarding flow.

```rust
pub fn initialize_holding_period(
    ctx: Context<InitializeHoldingPeriod>,
    jurisdiction: Jurisdiction,
) -> Result<()>;
```

**Accounts:**

| Account | Type | Signer | Writable | Description |
|---|---|---|---|---|
| `mint` | `Account<Mint>` | No | No | ST22 mint |
| `beneficiary` | `UncheckedAccount` | No | No | Investor wallet receiving tokens |
| `holding_period_account` | `Account<HoldingPeriodAccount>` | No | Yes | PDA: `[b"holding-period", mint, beneficiary]` |
| `authority` | `Signer` | Yes | No | Empire Stock Transfer authority |
| `clock` | `Sysvar<Clock>` | No | No | |
| `system_program` | `Program<System>` | No | No | |

**Behavior:**
- Sets `purchase_timestamp` to `Clock::unix_timestamp`
- Sets `holding_period_secs` based on jurisdiction: 15,778,800 (US / Rule 144) or 31,536,000 (NonUS / Reg S)
- Sets `is_locked = true`
- One account per investor-mint pair — re-initialization returns `AlreadyInitialized`

---

#### `transfer_hook`

The main hook entry point. Invoked automatically by Token-2022 on every ST22 transfer via CPI. **Not callable directly** — Token-2022 runtime enforces invocation.

```rust
pub fn transfer_hook(
    ctx: Context<TransferHook>,
    amount: u64,
) -> Result<()>;
```

**Accounts (resolved via ExtraAccountMetaList):**

| Account | Type | Signer | Writable | Description |
|---|---|---|---|---|
| `source` | `Account<TokenAccount>` | No | No | Sender token account |
| `mint` | `Account<Mint>` | No | No | ST22 mint |
| `destination` | `Account<TokenAccount>` | No | No | Receiver token account |
| `authority` | `UncheckedAccount` | No | No | Transfer authority (wallet) |
| `extra_account_meta_list` | `UncheckedAccount` | No | No | Token-2022 resolution list |
| `security_config` | `Account<SecurityConfig>` | No | Yes | PDA: `[b"security-config", mint]` |
| `custody_oracle` | `Account<CustodyOracle>` | No | No | PDA: `[b"custody-oracle", mint]` |
| `ofac_oracle` | `Account<OFACOracle>` | No | No | PDA: `[b"ofac-oracle"]` |
| `aml_oracle` | `Account<AMLOracle>` | No | No | PDA: `[b"aml-oracle", source_authority]` |
| `holding_period_account` | `Account<HoldingPeriodAccount>` | No | No | PDA: `[b"holding-period", mint, source_authority]` |
| `clock` | `Sysvar<Clock>` | No | No | |

**Execution Flow:**

```
SEQUENTIAL (critical path — each must pass before next):
  Control 1-6:   verify_custody_backing()        → Error 6001/6002
  Control 7-14:  verify_investor_eligibility()    → Error 6002/6003/6007
  Control 24:    enforce_holding_period()          → Error 6024

PARALLEL (remaining controls — all execute, any failure reverts all):
  Control 15-19: check_position_limits()           → Error 6004/6020-6023
  Control 20-23: check_circuit_breakers()          → Error 6005/6006
  Control 30-34: check_sanctions_compliance()      → Error 6007
  Control 35-38: check_protective_conversion()     → Error 6008
  Control 39-42: write_audit_check_governance()    → Error 6041/6042

EMIT:
  TransferValidated { mint, from, to, amount, timestamp, all_controls_passed: true }
```

**Compute Budget:** ~3,500 CU for hook logic. ~800,000 CU total including CPI overhead, oracle reads, and event emission.

---

#### `update_security_params`

Adjusts operating parameters within hard-coded governance bounds. Requires multi-sig + 48-hour timelock.

```rust
pub fn update_security_params(
    ctx: Context<UpdateSecurityParams>,
    params: SecurityParamUpdate,
) -> Result<()>;
```

**Accounts:**

| Account | Type | Signer | Writable | Description |
|---|---|---|---|---|
| `security_config` | `Account<SecurityConfig>` | No | Yes | PDA: `[b"security-config", mint]` |
| `authority` | `Signer` | Yes | No | 5-of-9 multi-sig |
| `timelock` | `Account<TimelockState>` | No | No | Must show 48h elapsed |

**Adjustable Parameters and Hard-Coded Bounds:**

| Parameter | Min | Max | Default | Immutable? |
|---|---|---|---|---|
| `max_wallet_percent` | 100 (1%) | 999 (9.99%) | 499 (4.99%) | No |
| `circuit_breaker_threshold` | 1000 (10%) | 5000 (50%) | 3000 (30%) | No |
| `circuit_breaker_cooldown` | 3600 (1h) | 259200 (72h) | 86400 (24h) | No |
| `price_impact_max_bps` | 100 (1%) | 500 (5%) | 200 (2%) | No |
| `twap_window_secs` | 900 (15m) | 3600 (1h) | 1800 (30m) | No |
| `twap_min_observations` | — | — | 60 | **Yes** |
| `holding_period_secs` (Rule 144) | — | — | 15,778,800 | **Yes** |
| `holding_period_secs` (Reg S) | — | — | 31,536,000 | **Yes** |

---

#### `regulatory_freeze`

Control 42 — halt all transfers on a specified mint. Immediate execution (no timelock).

```rust
pub fn regulatory_freeze(
    ctx: Context<RegulatoryFreeze>,
    freeze: bool,
) -> Result<()>;
```

**Accounts:**

| Account | Type | Signer | Writable | Description |
|---|---|---|---|---|
| `security_config` | `Account<SecurityConfig>` | No | Yes | PDA: `[b"security-config", mint]` |
| `legal_counsel` | `Signer` | Yes | No | Legal Counsel authorization |
| `authority` | `Signer` | Yes | No | 3-of-5 multi-sig |

**Behavior:** Sets `security_config.is_paused = freeze`. When paused, `transfer_hook()` returns Error 6042 on every transfer for the affected mint.

---

### 2.3 Account Schemas

#### SecurityConfig (376+ bytes)

```rust
#[account]
pub struct SecurityConfig {
    pub mint:                        Pubkey,    // 32 bytes
    pub authority:                   Pubkey,    // 32 bytes
    pub version:                     u8,        //  1 byte  — Schema v8

    pub max_wallet_percent:          u16,       //  2 bytes — bps
    pub max_single_transfer_percent: u16,       //  2 bytes — bps

    pub circuit_breaker_threshold:   u16,       //  2 bytes — bps
    pub circuit_breaker_cooldown:    i64,       //  8 bytes — seconds
    pub circuit_breaker_triggered:   bool,      //  1 byte
    pub circuit_breaker_triggered_at: i64,      //  8 bytes
    pub price_impact_max_bps:        u16,       //  2 bytes

    pub reference_price:             u64,       //  8 bytes — lamports
    pub twap_window_secs:            u32,       //  4 bytes
    pub twap_min_observations:       u32,       //  4 bytes

    pub holding_period_config:       HoldingPeriodConfig, // 17 bytes
    pub volume_tracker:              VolumeTracker,        // 217 bytes

    pub blacklisted_wallets:         Vec<Pubkey>,  // 4 + (32 × n)
    pub is_paused:                   bool,         //  1 byte
    pub pause_authority:             Pubkey,        // 32 bytes
    pub bump:                        u8,           //  1 byte
}
// Base: ~376 bytes. Max account: 10,240 bytes. Max blacklist: ~308 addresses.
```

#### HoldingPeriodAccount (84 bytes)

```rust
#[account]
pub struct HoldingPeriodAccount {
    pub version:             u8,            //  1 byte
    pub beneficiary:         Pubkey,        // 32 bytes
    pub mint:                Pubkey,        // 32 bytes
    pub purchase_timestamp:  i64,           //  8 bytes
    pub jurisdiction:        Jurisdiction,  //  1 byte
    pub holding_period_secs: i64,           //  8 bytes
    pub is_locked:           bool,          //  1 byte
    pub bump:                u8,            //  1 byte
}

#[derive(AnchorSerialize, AnchorDeserialize, Clone, PartialEq)]
pub enum Jurisdiction {
    US    = 0,  // Rule 144 — 15,778,800 secs (6 months)
    NonUS = 1,  // Reg S — 31,536,000 secs (12 months)
}

pub const RULE_144_HOLDING_SECS: i64 = 15_778_800;
pub const REG_S_COMPLIANCE_SECS: i64 = 31_536_000;
```

#### HoldingPeriodConfig (17 bytes)

```rust
#[derive(AnchorSerialize, AnchorDeserialize, Clone)]
pub struct HoldingPeriodConfig {
    pub enabled:      bool,  //  1 byte
    pub rule_144_secs: i64,  //  8 bytes
    pub reg_s_secs:    i64,  //  8 bytes
}
```

#### VolumeTracker (217 bytes)

```rust
#[derive(AnchorSerialize, AnchorDeserialize, Clone, Default)]
pub struct VolumeTracker {
    pub volume_window:        [u64; 24],  // 192 bytes — hourly buckets
    pub current_hour_index:   u8,         //   1 byte
    pub last_update_slot:     u64,        //   8 bytes
    pub average_daily_volume: u64,        //   8 bytes
    pub spike_multiplier:     u64,        //   8 bytes — 100 = 100x threshold
}
```

### 2.4 Error Codes

| Code | Name | Category | Trigger |
|---|---|---|---|
| 6001 | `CustodyDiscrepancy` | Custody | supply > custodied Common B |
| 6002 | `CustodyOracleUnavailable` | Custody | Attestation stale (>1 slot) |
| 6003 | `SenderSanctioned` | Sanctions | Sender on SDN list |
| 6004 | `ReceiverSanctioned` | Sanctions | Receiver on SDN list |
| 6005 | `OfacOracleStale` | Sanctions | OFAC data > staleness_threshold |
| 6006 | `AMLHighRisk` | AML | Risk score > 70/100 |
| 6007 | `InvalidSigner` | CEI | Unauthorized signer |
| 6008 | `WrongAccountOwner` | CEI | Account not owned by Token-2022 |
| 6009 | `MintMismatch` | CEI | Accounts reference different mints |
| 6010 | `CorruptAccountSize` | CEI | Unexpected data length |
| 6011 | `AccountTypeConfusion` | CEI | PDA type mismatch |
| 6012 | `AccountFrozen` | CEI | Regulatory freeze active |
| 6013 | `DelegationExceeded` | CEI | Amount > approved delegation |
| 6014 | `ZeroTransfer` | CEI | Amount must be > 0 |
| 6015 | `SelfTransfer` | CEI | sender == receiver |
| 6016 | `ArithmeticOverflow` | CEI | Checked math failure |
| 6017 | `AtomicRevert` | CEI | Partial state change detected |
| 6018 | `HookOrderViolation` | CEI | Hook execution sequence error |
| 6019 | `StaleAttestation` | CEI | Oracle data beyond cache window |
| 6020 | `WalletLimitExceeded` | Position | Destination > 4.99% supply |
| 6021 | `PriceImpactExceeded` | Circuit Breaker | > max_price_impact_bps vs TWAP |
| 6022 | `VelocityExceeded` | Position | Accumulation rate exceeded |
| 6023 | `CrossWalletDetected` | Position | Clustered wallets > aggregate limit |
| 6024 | `TokensLocked` | Holding Period | Rule 144 / Reg S not elapsed |
| 6036 | `GlobalCircuitBreaker` | Emergency | All ST22 trading halted |
| 6037 | `DailySellLimitExceeded` | Volume | Wallet > 30% daily sell |
| 6038 | `CustodyDiscrepancyHalt` | Emergency | Awaiting oracle consensus |
| 6039 | `OFACEmergencyBlock` | Emergency | Treasury push SDN update |
| 6040 | `OracleConsensusFail` | Emergency | 2-of-3 not reached |
| 6041 | `ControlledMigration` | Governance | Upgrade in progress |
| 6042 | `RegulatoryOverride` | Regulatory | Legal Counsel + 3-of-5 freeze |

---

## 3. otcm_amm

**Purpose:** Constant Product Market Maker (CPMM) engine with native SPL Token-2022 Transfer Hook support. Every swap triggers all 42 Transfer Hook controls. This is why external DEXs (Raydium, Orca, Jupiter) cannot serve ST22 tokens — they call the original SPL Token Program, bypassing the hook.

### 3.1 Program Structure

```
programs/amm/src/
├── lib.rs
├── instructions/
│   ├── mod.rs
│   ├── initialize_pool.rs       // Create trading pair
│   ├── swap.rs                  // CPMM swap with hook enforcement
│   └── update_pool.rs           // Parameter adjustment (governance)
├── state/
│   ├── mod.rs
│   ├── pool.rs                  // Pool state per trading pair
│   └── fee_config.rs            // Fee distribution parameters
├── errors.rs                    // AmmError codes
└── utils/
    ├── math.rs                  // u128 CPMM arithmetic
    └── fee.rs                   // Fee calculation + distribution
```

### 3.2 Instructions

#### `initialize_pool`

Creates a CEDEX trading pool for an ST22 mint. Protocol-controlled — only OTCM can initialize pools.

```rust
pub fn initialize_pool(
    ctx: Context<InitializePool>,
    initial_sol: u64,
    initial_tokens: u64,
) -> Result<()>;
```

**Accounts:**

| Account | Type | Signer | Writable | Description |
|---|---|---|---|---|
| `pool` | `Account<Pool>` | No | Yes | PDA: `[b"pool", mint]` |
| `mint` | `Account<Mint>` | No | No | ST22 mint (must have Transfer Hook) |
| `sol_vault` | `Account<TokenAccount>` | No | Yes | Pool SOL reserve |
| `token_vault` | `Account<TokenAccount>` | No | Yes | Pool ST22 reserve |
| `lp_mint` | `Account<Mint>` | No | Yes | LP token mint (burned immediately) |
| `authority` | `Signer` | Yes | No | Protocol authority |
| `global_pool` | `Account<GlobalPool>` | No | Yes | Global Unified CEDEX Liquidity Pool |
| `token_program` | `Program<Token2022>` | No | No | |
| `system_program` | `Program<System>` | No | No | |

**Behavior:**
1. Verify `mint` has OTCM Transfer Hook extension attached
2. Initialize pool with `k = initial_sol × initial_tokens`
3. Mint LP tokens → immediately burn (no withdrawal function)
4. Link pool to Global Unified CEDEX Liquidity Pool

**Constraint:** Only callable by protocol authority. Third parties cannot create pools for ST22 tokens. This prevents the unauthorized LP creation attack observed in the GRLF beta (see Whitepaper Section 3, Beta Validation).

---

#### `swap`

Execute a CPMM swap with full Transfer Hook enforcement.

```rust
pub fn swap(
    ctx: Context<Swap>,
    amount_in: u64,
    minimum_amount_out: u64,
    side: SwapSide,
) -> Result<SwapResult>;
```

**Accounts:**

| Account | Type | Signer | Writable | Description |
|---|---|---|---|---|
| `pool` | `Account<Pool>` | No | Yes | PDA: `[b"pool", mint]` |
| `user_authority` | `Signer` | Yes | No | Trader wallet |
| `user_sol_account` | `Account<TokenAccount>` | No | Yes | Trader SOL account |
| `user_token_account` | `Account<TokenAccount>` | No | Yes | Trader ST22 account |
| `sol_vault` | `Account<TokenAccount>` | No | Yes | Pool SOL reserve |
| `token_vault` | `Account<TokenAccount>` | No | Yes | Pool ST22 reserve |
| `mint` | `Account<Mint>` | No | No | ST22 mint |
| `fee_config` | `Account<FeeConfig>` | No | No | Fee distribution params |
| `global_pool` | `Account<GlobalPool>` | No | Yes | Receives 0.44% allocation |
| `issuer_treasury` | `Account<TokenAccount>` | No | Yes | Receives 2% |
| `staking_pool` | `Account<TokenAccount>` | No | Yes | Receives 1.5% |
| `protocol_treasury` | `Account<TokenAccount>` | No | Yes | Receives 1.06% |
| `transfer_hook_program` | `Program` | No | No | OTCM Transfer Hook |
| `security_config` | `Account<SecurityConfig>` | No | No | PDA: `[b"security-config", mint]` |
| *...additional hook accounts* | | | | Via ExtraAccountMetaList |
| `token_program` | `Program<Token2022>` | No | No | |

**CPMM Formula:**

```rust
// x × y = k  (constant product)
// Fee deducted BEFORE invariant calculation

pub fn calculate_swap(
    amount_in: u64,
    reserve_in: u64,
    reserve_out: u64,
    fee_bps: u16,        // 500 = 5%
) -> Result<SwapResult> {
    let fee_multiplier = (10_000u128 - fee_bps as u128);
    let input_with_fee = (amount_in as u128)
        .checked_mul(fee_multiplier)
        .ok_or(AmmError::Overflow)?;

    let numerator = input_with_fee
        .checked_mul(reserve_out as u128)
        .ok_or(AmmError::Overflow)?;

    let denominator = (reserve_in as u128)
        .checked_mul(10_000u128)
        .ok_or(AmmError::Overflow)?
        .checked_add(input_with_fee)
        .ok_or(AmmError::Overflow)?;

    let amount_out = numerator
        .checked_div(denominator)
        .ok_or(AmmError::ZeroDivision)? as u64;

    let fee_amount = amount_in
        .checked_sub(
            (amount_in as u128)
                .checked_mul(fee_multiplier)
                .ok_or(AmmError::Overflow)?
                .checked_div(10_000)
                .ok_or(AmmError::ZeroDivision)? as u64
        )
        .ok_or(AmmError::Overflow)?;

    Ok(SwapResult { amount_out, fee_amount })
}
```

**Rounding Policy:**

| Operation | Direction | Rationale |
|---|---|---|
| `amount_out` | Floor (truncate) | Pool never overpays — k only increases |
| `amount_in` (exact output) | Ceiling | Pool never under-receives |
| Fee calculation | Floor | Conservative accounting |

**Execution sequence:**
1. Calculate swap output using CPMM formula
2. Check price impact vs TWAP — reject if > `price_impact_max_bps` (Control 21)
3. Execute Token-2022 transfer (triggers Transfer Hook → all 42 controls)
4. If hook passes → update pool reserves, distribute fees
5. If hook fails → entire transaction reverts atomically (zero state changes)
6. Emit `SwapExecuted` event

---

### 3.3 Account Schemas

#### Pool

```rust
#[account]
pub struct Pool {
    pub version:         u8,
    pub mint:            Pubkey,     // ST22 mint
    pub sol_vault:       Pubkey,     // SOL reserve account
    pub token_vault:     Pubkey,     // ST22 reserve account
    pub lp_mint:         Pubkey,     // LP mint (burned)
    pub lp_burned:       bool,       // true (always)
    pub sol_reserve:     u64,        // Current SOL in pool
    pub token_reserve:   u64,        // Current ST22 in pool
    pub k:               u128,       // Constant product invariant
    pub total_volume:    u128,       // Cumulative SOL volume
    pub total_fees:      u128,       // Cumulative fees collected
    pub last_trade_slot: u64,
    pub is_active:       bool,
    pub authority:       Pubkey,     // Protocol authority
    pub bump:            u8,
}
```

#### FeeConfig

```rust
#[account]
pub struct FeeConfig {
    pub total_fee_bps:      u16,   // 500 (5%)
    pub pool_bps:           u16,   //  44 (0.44% → Global Pool, LOCKED)
    pub issuer_bps:         u16,   // 200 (2% → issuer treasury)
    pub staking_bps:        u16,   // 150 (1.5% → GROO staking)
    pub protocol_bps:       u16,   // 106 (1.06% → protocol ops)
    pub bump:               u8,
}
// Invariant: pool_bps + issuer_bps + staking_bps + protocol_bps == total_fee_bps
```

### 3.4 Error Codes

| Code | Name | Trigger |
|---|---|---|
| 7001 | `InsufficientLiquidity` | Pool reserves too low for swap |
| 7002 | `SlippageExceeded` | Output below `minimum_amount_out` |
| 7003 | `PoolNotActive` | Pool paused or not initialized |
| 7004 | `Overflow` | u128 arithmetic overflow |
| 7005 | `ZeroDivision` | Division by zero in CPMM calc |
| 7006 | `InvalidMint` | Mint missing Transfer Hook extension |
| 7007 | `UnauthorizedPoolCreation` | Non-protocol authority attempted init |
| 7008 | `PoolAlreadyExists` | Pool PDA already initialized for mint |
| 7009 | `LPNotBurned` | LP tokens not burned (should never occur) |
| 7010 | `FeeMismatch` | Fee config bps don't sum to total |

---

## 4. otcm_liquidity_pool

**Purpose:** Global Unified CEDEX Liquidity Pool — single protocol-owned capital reserve serving all ST22 issuers. LP tokens burned at initialization. **No upgrade authority — immutable program.**

### 4.1 Instructions

#### `initialize_global_pool`

One-time initialization. Called at protocol deployment.

```rust
pub fn initialize_global_pool(
    ctx: Context<InitializeGlobalPool>,
    initial_seed_sol: u64,
) -> Result<()>;
```

**Accounts:**

| Account | Type | Signer | Writable | Description |
|---|---|---|---|---|
| `global_pool` | `Account<GlobalPool>` | No | Yes | PDA: `[b"global-pool"]` |
| `sol_vault` | `Account<TokenAccount>` | No | Yes | Pool SOL reserve |
| `lp_mint` | `Account<Mint>` | No | Yes | LP mint — burned immediately |
| `authority` | `Signer` | Yes | No | Protocol deployer (one-time) |
| `system_program` | `Program<System>` | No | No | |

**Critical property:** After initialization, the LP mint authority is set to `None`. No function exists to withdraw from `sol_vault`. The pool can only grow — it cannot shrink.

---

#### `deposit_fee`

Called by the AMM program after every swap to deposit the 0.44% fee allocation.

```rust
pub fn deposit_fee(
    ctx: Context<DepositFee>,
    amount: u64,
) -> Result<()>;
```

**Accounts:**

| Account | Type | Signer | Writable | Description |
|---|---|---|---|---|
| `global_pool` | `Account<GlobalPool>` | No | Yes | PDA: `[b"global-pool"]` |
| `sol_vault` | `Account<TokenAccount>` | No | Yes | Pool SOL reserve |
| `source` | `Account<TokenAccount>` | No | Yes | AMM fee collection account |
| `amm_authority` | `Signer` | Yes | No | AMM program PDA authority |

**Constraint:** Only callable via CPI from `otcm_amm`. Direct external calls rejected.

---

### 4.2 Account Schema

#### GlobalPool

```rust
#[account]
pub struct GlobalPool {
    pub version:          u8,
    pub sol_vault:        Pubkey,
    pub lp_mint:          Pubkey,
    pub lp_burned:        bool,     // Always true
    pub total_deposited:  u128,     // Cumulative deposits (SOL lamports)
    pub total_fees:       u128,     // Cumulative fee deposits
    pub deposit_count:    u64,      // Number of fee deposits
    pub initialized_at:   i64,      // Initialization timestamp
    pub bump:             u8,
}
```

### 4.3 Formal Verification

**Certora Invariant (E.3 — Global Pool Non-Extractability):**

```
∀ state s, instruction i:
  ¬∃ i : execute(i, s) → s' where
    s'.global_pool_balance < s.global_pool_balance
```

No instruction in any OTCM program can reduce the Global Pool balance. The withdrawal function does not exist in the code. This is verified by Certora Prover as a mathematical proof — not a test.

---

## 5. otcm_governance

**Purpose:** On-chain proposal and voting system for adjustable protocol parameters. The 42 Transfer Hook controls are immutable — governance cannot weaken investor protections.

### 5.1 Instructions

#### `create_proposal`

```rust
pub fn create_proposal(
    ctx: Context<CreateProposal>,
    params: ProposalParams,
) -> Result<()>;
```

**ProposalParams:**

```rust
pub struct ProposalParams {
    pub title:          String,          // Max 128 chars
    pub description:    String,          // Max 1024 chars
    pub proposal_type:  ProposalType,
    pub target_program: Pubkey,          // Program to modify
    pub instruction:    Vec<u8>,         // Serialized instruction data
    pub voting_period:  i64,             // Seconds (min: 172800 = 48h)
}

pub enum ProposalType {
    ParameterAdjustment,   // Fee, threshold, cooldown changes
    ProgramUpgrade,        // Requires 66.67% supermajority
    EmergencyAction,       // Control 42 — immediate
}
```

#### `cast_vote`

```rust
pub fn cast_vote(
    ctx: Context<CastVote>,
    vote: Vote,
) -> Result<()>;

pub enum Vote { For, Against, Abstain }
```

#### `execute_proposal`

```rust
pub fn execute_proposal(
    ctx: Context<ExecuteProposal>,
) -> Result<()>;
```

**Execution constraints:**
- `ParameterAdjustment`: Simple majority + 48h timelock
- `ProgramUpgrade`: 66.67% supermajority + 24h timelock + schema attestation
- `EmergencyAction`: 3-of-5 multi-sig + Legal Counsel — immediate

### 5.2 Account Schema

#### Proposal

```rust
#[account]
pub struct Proposal {
    pub id:              u64,
    pub proposer:        Pubkey,
    pub proposal_type:   ProposalType,
    pub title:           String,
    pub description:     String,
    pub target_program:  Pubkey,
    pub instruction:     Vec<u8>,
    pub votes_for:       u64,
    pub votes_against:   u64,
    pub votes_abstain:   u64,
    pub status:          ProposalStatus,
    pub created_at:      i64,
    pub voting_ends_at:  i64,
    pub executed_at:     Option<i64>,
    pub timelock_ends:   Option<i64>,
    pub bump:            u8,
}

pub enum ProposalStatus {
    Active,
    Passed,
    Failed,
    Executed,
    Cancelled,
    TimelockPending,
}
```

---

## 6. otcm_oracle_aggregator

**Purpose:** Aggregates and validates oracle data from five sources before feeding to the Transfer Hook. Manages Ed25519 signature verification, staleness checks, and consensus logic.

### 6.1 Instructions

#### `update_custody_oracle`

Called by Empire Stock Transfer relay on every Solana block (~400ms).

```rust
pub fn update_custody_oracle(
    ctx: Context<UpdateCustodyOracle>,
    payload: CustodyAttestationPayload,
    signature: [u8; 64],
) -> Result<()>;
```

**Accounts:**

| Account | Type | Signer | Writable | Description |
|---|---|---|---|---|
| `custody_oracle` | `Account<CustodyOracle>` | No | Yes | PDA: `[b"custody-oracle", mint]` |
| `mint` | `Account<Mint>` | No | No | ST22 mint |
| `relay_authority` | `Signer` | Yes | No | Empire relay service |
| `clock` | `Sysvar<Clock>` | No | No | |
| `ed25519_program` | `Program` | No | No | Solana Ed25519 precompile |

**Behavior:**
1. Verify Ed25519 signature against registered Empire public key
2. Verify payload slot is current (within 1 slot)
3. Check `common_b_balance >= token_supply` — set `discrepancy_detected` if not
4. Update oracle account state
5. If discrepancy → emit `CustodyDiscrepancyDetected` event

#### `update_ofac_oracle`

```rust
pub fn update_ofac_oracle(
    ctx: Context<UpdateOfacOracle>,
    list_hash: [u8; 32],
    entry_count: u32,
) -> Result<()>;
```

#### `update_aml_oracle`

```rust
pub fn update_aml_oracle(
    ctx: Context<UpdateAmlOracle>,
    wallet: Pubkey,
    risk_score: u8,
    provider: AMLProvider,
) -> Result<()>;
```

### 6.2 Account Schemas

#### CustodyOracle (164 bytes)

```rust
#[account]
pub struct CustodyOracle {
    pub version:               u8,
    pub mint:                  Pubkey,     // 32 bytes
    pub common_b_balance:      u64,        //  8 bytes
    pub token_supply:          u64,        //  8 bytes
    pub attestation_slot:      u64,        //  8 bytes
    pub attestation_timestamp: i64,        //  8 bytes
    pub empire_pubkey:         Pubkey,     // 32 bytes
    pub signature:             [u8; 64],   // 64 bytes
    pub is_valid:              bool,       //  1 byte
    pub discrepancy_detected:  bool,       //  1 byte
    pub bump:                  u8,         //  1 byte
}
```

#### OFACOracle

```rust
#[account]
pub struct OFACOracle {
    pub version:             u8,
    pub last_refresh:        i64,
    pub list_hash:           [u8; 32],
    pub entry_count:         u32,
    pub staleness_threshold: i64,       // 86,400 (24h)
    pub halt_threshold:      i64,       // 172,800 (48h)
    pub bump:                u8,
}
```

#### AMLOracle

```rust
#[account]
pub struct AMLOracle {
    pub version:          u8,
    pub wallet:           Pubkey,
    pub risk_score:       u8,        // 0–100
    pub provider:         AMLProvider,
    pub scored_at:        i64,
    pub cache_valid_secs: i64,       // 21,600 (6h)
    pub bump:             u8,
}

pub enum AMLProvider { Chainalysis = 0, TRMLabs = 1 }

pub const AML_APPROVE_MAX: u8 = 30;  // 0–30 approve
pub const AML_REVIEW_MAX:  u8 = 70;  // 31–70 review
// 71–100 reject
```

---

## 7. PDA Registry (All Programs)

Complete registry of every PDA derivation across all five programs.

| PDA | Seeds | Program | One Per |
|---|---|---|---|
| `SecurityConfig` | `[b"security-config", mint]` | transfer_hook | ST22 mint |
| `HoldingPeriodAccount` | `[b"holding-period", mint, beneficiary]` | transfer_hook | Investor × mint |
| `CustodyOracle` | `[b"custody-oracle", mint]` | oracle_aggregator | ST22 mint |
| `OFACOracle` | `[b"ofac-oracle"]` | oracle_aggregator | Global singleton |
| `AMLOracle` | `[b"aml-oracle", wallet]` | oracle_aggregator | Wallet |
| `Pool` | `[b"pool", mint]` | amm | ST22 mint |
| `FeeConfig` | `[b"fee-config"]` | amm | Global singleton |
| `GlobalPool` | `[b"global-pool"]` | liquidity_pool | Global singleton |
| `Proposal` | `[b"proposal", id.to_le_bytes()]` | governance | Proposal |
| `ExtraAccountMetaList` | Token-2022 standard derivation | transfer_hook | ST22 mint |

---

## 8. Event Registry (All Programs)

### otcm_transfer_hook Events

```rust
#[event]
pub struct TransferValidated {
    pub mint:                Pubkey,
    pub from:                Pubkey,
    pub to:                  Pubkey,
    pub amount:              u64,
    pub timestamp:           i64,
    pub all_controls_passed: bool,
}

#[event]
pub struct CircuitBreakerTriggered {
    pub mint:      Pubkey,
    pub trigger:   CircuitBreakerType,
    pub value:     u64,       // Triggering value (price impact bps, volume, etc.)
    pub threshold: u64,       // Configured threshold
    pub timestamp: i64,
}

#[event]
pub struct RegulatoryFreezeEvent {
    pub mint:      Pubkey,
    pub frozen:    bool,
    pub authority: Pubkey,
    pub timestamp: i64,
}

#[event]
pub struct HoldingPeriodUnlocked {
    pub mint:         Pubkey,
    pub beneficiary:  Pubkey,
    pub jurisdiction: Jurisdiction,
    pub locked_at:    i64,
    pub unlocked_at:  i64,
}
```

### otcm_amm Events

```rust
#[event]
pub struct SwapExecuted {
    pub pool:           Pubkey,
    pub mint:           Pubkey,
    pub user:           Pubkey,
    pub side:           SwapSide,
    pub amount_in:      u64,
    pub amount_out:     u64,
    pub fee_total:      u64,
    pub fee_pool:       u64,       // 0.44% → Global Pool
    pub fee_issuer:     u64,       // 2%
    pub fee_staking:    u64,       // 1.5%
    pub fee_protocol:   u64,       // 1.06%
    pub price_impact_bps: u16,
    pub new_k:          u128,
    pub tx_signature:   [u8; 64],
    pub timestamp:      i64,
}

#[event]
pub struct PoolInitialized {
    pub pool:            Pubkey,
    pub mint:            Pubkey,
    pub initial_sol:     u64,
    pub initial_tokens:  u64,
    pub k:               u128,
    pub lp_burned:       bool,
    pub timestamp:       i64,
}
```

### otcm_oracle_aggregator Events

```rust
#[event]
pub struct CustodyAttestationUpdated {
    pub mint:              Pubkey,
    pub common_b_balance:  u64,
    pub token_supply:      u64,
    pub slot:              u64,
    pub ed25519_verified:  bool,
}

#[event]
pub struct CustodyDiscrepancyDetected {
    pub mint:              Pubkey,
    pub common_b_balance:  u64,
    pub token_supply:      u64,
    pub delta:             u64,
    pub slot:              u64,
    pub timestamp:         i64,
}

#[event]
pub struct OFACListRefreshed {
    pub list_hash:   [u8; 32],
    pub entry_count: u32,
    pub timestamp:   i64,
}
```

---

## 9. State Machines

### 9.1 ST22 Token Lifecycle

```
                        ┌─────────────────┐
                        │  Board Resolution │
                        │  (Common B auth)  │
                        └────────┬──────────┘
                                 │
                        ┌────────▼──────────┐
                        │  Empire Custody    │
                        │  Deposit           │
                        └────────┬──────────┘
                                 │
                        ┌────────▼──────────┐
                        │  ST22 Mint Created │
                        │  + Transfer Hook   │
                        │  (IRREVERSIBLE)    │
                        └────────┬──────────┘
                                 │
                ┌────────────────▼────────────────┐
                │  Reg D / Reg S Offering          │
                │  Empire KYC/KYB → Stablecoin     │
                │  settlement → Token delivery     │
                └────────────────┬────────────────┘
                                 │
                        ┌────────▼──────────┐
                        │  HOLDING PERIOD    │
                        │  Rule 144: 6 mo    │
                        │  Reg S: 12 mo      │
                        │  (Control 24)      │
                        └────────┬──────────┘
                                 │ Timer elapses
                        ┌────────▼──────────┐
                        │  TRADEABLE         │
                        │  Secondary on CEDEX│
                        │  42 controls/trade │
                        └───────────────────┘
```

### 9.2 CEDEX Order Lifecycle

```
PLACED ──► PRE-FLIGHT COMPLIANCE (2-3s)
              │
              ├─ ANY control fails → REJECTED (Error 6xxx)
              │
              ▼
         VALIDATED ──► ON-CHAIN EXECUTION (400-600ms)
              │
              ├─ Slippage exceeded → REVERTED (7002)
              ├─ Insufficient liquidity → REVERTED (7001)
              │
              ▼
         FILLED ──► FEE DISTRIBUTION
              │        ├─ 0.44% → Global Pool (LOCKED)
              │        ├─ 2.00% → Issuer Treasury
              │        ├─ 1.50% → GROO Staking Pool
              │        └─ 1.06% → Protocol Operations
              │
              ▼
         SETTLED ──► AUDIT TRAIL EMITTED
```

### 9.3 Governance Proposal Lifecycle

```
CREATED ──► ACTIVE (voting period: ≥48h)
              │
              ├─ Votes ≥ threshold → PASSED
              ├─ Votes < threshold → FAILED
              ├─ Proposer cancels  → CANCELLED
              │
              ▼
         PASSED ──► TIMELOCK PENDING
              │        ParameterAdjustment: 48h
              │        ProgramUpgrade: 24h
              │        EmergencyAction: 0h (immediate)
              │
              ├─ 2-of-5 cancel during timelock → CANCELLED
              │
              ▼
         EXECUTED ──► On-chain state change applied
```

---

## 10. Upgrade Authority Model

| Program | Authority Type | Signers | Timelock | Additional Requirement |
|---|---|---|---|---|
| `transfer_hook` | 5-of-9 multi-sig | Geographically distributed | 24 hours | 66.67% governance supermajority + schema compatibility attestation |
| `amm` | 5-of-9 multi-sig | Geographically distributed | 24 hours | 66.67% supermajority |
| `liquidity_pool` | **None — immutable** | — | — | Cannot be upgraded. Ever. |
| `governance` | 3-of-5 multi-sig | — | 48 hours | — |
| `oracle_aggregator` | 5-of-9 multi-sig | Geographically distributed | 24 hours | — |

**Upgrade process (transfer_hook):**

```
1. Governance proposal (ProgramUpgrade type)
2. Voting period ≥ 48 hours
3. 66.67% supermajority required
4. Schema compatibility attestation (Certora re-verification)
5. 24-hour timelock (cancellable by 2-of-5)
6. 5-of-9 multi-sig executes BPF upgrade instruction
7. Transfer Hook controls CANNOT be weakened — only parameter adjustments within bounds
```

---

## 11. Cross-Program Invocation Map

```
Token-2022 ───CPI──► otcm_transfer_hook
                         │
                         ├──reads──► otcm_oracle_aggregator (CustodyOracle, OFACOracle, AMLOracle)
                         │
                         └──emits──► TransferValidated event

CEDEX Backend ──tx──► otcm_amm
                         │
                         ├──CPI──► Token-2022 ───CPI──► otcm_transfer_hook (42 controls)
                         │
                         ├──CPI──► otcm_liquidity_pool (deposit_fee: 0.44%)
                         │
                         └──emits──► SwapExecuted event

Empire Relay ──tx──► otcm_oracle_aggregator
                         │
                         ├──verify──► Ed25519 precompile
                         │
                         └──emits──► CustodyAttestationUpdated / CustodyDiscrepancyDetected

Governance ──tx──► otcm_governance
                         │
                         └──CPI──► target program (parameter update or BPF upgrade)
```

---

## 12. Deployment Verification

After deployment, verify every program is correctly configured:

```bash
# 1. Verify Transfer Hook is attached to mint
solana account <MINT_ADDRESS> --output json | jq '.data.parsed.info.extensions'
# Should show: { "transferHook": { "programId": "<OTCM_HOOK_PROGRAM>" } }

# 2. Verify SecurityConfig PDA exists
anchor account otcm_transfer_hook SecurityConfig --provider.cluster mainnet

# 3. Verify Custody Oracle is updating
anchor account otcm_oracle_aggregator CustodyOracle --provider.cluster mainnet
# Check: attestation_slot is within 1 of current slot

# 4. Verify Pool is initialized with LP burned
anchor account otcm_amm Pool --provider.cluster mainnet
# Check: lp_burned == true, is_active == true

# 5. Verify Global Pool has no upgrade authority
solana program show <LIQUIDITY_POOL_PROGRAM>
# Should show: "Authority: none"

# 6. Verify Transfer Hook works end-to-end
# Attempt a transfer — should trigger all 42 controls
spl-token transfer <MINT> 1 <RECIPIENT> --program-id TokenzQdBNbLqP5VEhdkAS6EPFLC1PHnBqCXEpPxuEb
```

---

## Related Documentation

- [SDK Reference](SDK-Reference) — TypeScript SDK for interacting with these programs
- [Whitepaper V8 Section 3](Whitepaper-V8#section-3) — Transfer Hook architecture and beta validation
- [Whitepaper V8 Section 5](Whitepaper-V8#section-5) — AMM math and CEDEX specification
- [Security Model](Security-Model) — Threat model and formal verification details

---

*OTCM Protocol Smart Contract Reference · V8.0 · March 2026*
