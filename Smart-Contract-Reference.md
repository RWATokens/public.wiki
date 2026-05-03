<html><head></head><body><h1>RWA Tokens Smart Contract Reference</h1>
<p><strong>On-Chain Program Documentation · Rust / Anchor · Solana Mainnet-Beta</strong></p>
<p>Complete reference for all five RWA Tokens on-chain programs — instruction indexes, account schemas, PDA derivations, CPI interfaces, state machines, events, error codes, and upgrade authority documentation. Three-module coverage: Module 1 (ST22 Digital Securities), Module 2 (Real Estate Tokens), and Module 3 (CORECM Tokens) — all served by the same five-program backbone.</p>
<hr>
<blockquote>
<p>⚠️ <strong>Pre-mainnet status.</strong> Program IDs in this document are placeholders (<code>RWAhook...</code>, <code>RWAamm...</code>, etc.). Replace with real deployed program IDs before publishing to mainnet, before pointing the SDK at this reference, and before any external auditor-facing release. See <a href="https://claude.ai/chat/4e62aa69-321c-4a25-a82a-9bfc924b89bd#1-program-registry">Section 1 Program Registry</a> for the full placeholder block.</p>
</blockquote>
<hr>
<h2>Table of Contents</h2>
<ol>
<li>Program Registry</li>
<li>rwa_transfer_hook</li>
<li>rwa_amm</li>
<li>rwa_liquidity_pool</li>
<li>rwa_governance</li>
<li>rwa_oracle_aggregator</li>
<li>PDA Registry (All Programs)</li>
<li>Event Registry (All Programs)</li>
<li>State Machines</li>
<li>Upgrade Authority Model</li>
<li>Cross-Program Invocation Map</li>
<li>Deployment Verification</li>
</ol>
<hr>
<h2>1. Program Registry</h2>

Program | Program ID (placeholder) | Language | Upgrade Authority | Audit
-- | -- | -- | -- | --
rwa_transfer_hook | RWAhook1111111111111111111111111111111 | Rust / Anchor | 5-of-9 multi-sig + 24h timelock | Certora + Quantstamp + Halborn
rwa_amm | RWAamm11111111111111111111111111111111 | Rust / Anchor | 5-of-9 multi-sig + 24h timelock | Certora + OtterSec
rwa_liquidity_pool | RWApool1111111111111111111111111111111 | Rust / Anchor | Immutable (no upgrade authority) | Certora
rwa_governance | RWAgov11111111111111111111111111111111 | Rust / Anchor | 3-of-5 multi-sig | Halborn
rwa_oracle_aggregator | RWAorac1111111111111111111111111111111 | Rust / Anchor | 5-of-9 multi-sig + 24h timelock | Quantstamp


<p><strong>Upgrade process (<code>rwa_transfer_hook</code>):</strong></p>
<pre><code>1. Governance proposal (ProgramUpgrade type)
2. Voting period ≥ 48 hours
3. 66.67% supermajority required
4. Schema compatibility attestation (Certora re-verification)
5. 24-hour timelock (cancellable by 2-of-5)
6. 5-of-9 multi-sig executes BPF upgrade instruction
7. Transfer Hook controls CANNOT be weakened — only parameter adjustments within bounds
8. Module discriminator on existing SecurityConfig accounts CANNOT be changed
</code></pre>
<hr>
<h2>11. Cross-Program Invocation Map</h2>
<pre><code>Token-2022 ───CPI──► rwa_transfer_hook
                         │
                         ├──reads──► rwa_oracle_aggregator (CustodyOracle, OFACOracle, AMLOracle)
                         ├──reads──► rwa_oracle_aggregator (CommonBAuthAccount [M1], AppraisalOracle [M2], ReserveOracle [M3])
                         │
                         └──emits──► TransferValidated event

CEDEX Backend ──tx──► rwa_amm
                         │
                         ├──reads──► rwa_oracle_aggregator (module-specific reference oracle)
                         │
                         ├──CPI──► Token-2022 ───CPI──► rwa_transfer_hook (42 controls + module-conditional)
                         │
                         ├──CPI──► rwa_liquidity_pool (deposit_fee: 0.44%)
                         │
                         └──emits──► SwapExecuted event

Empire Relay ──tx──► rwa_oracle_aggregator
                         │
                         ├──verify──► Ed25519 precompile
                         │
                         ├──instructions: update_custody_oracle, update_common_b_auth (M1)
                         │
                         └──emits──► CustodyAttestationUpdated, CommonBAuthorizationUpdated (M1), CorporateActionAnchored (M1)

Independent Appraiser ──tx──► rwa_oracle_aggregator
                         │
                         ├──verify──► Ed25519 precompile (appraiser pubkey)
                         │
                         ├──instruction: update_property_appraisal (M2)
                         │
                         └──emits──► PropertyReappraised

Reserve Engineer / Operator ──tx──► rwa_oracle_aggregator
                         │
                         ├──verify──► Ed25519 precompile (engineer / operator pubkey)
                         │
                         ├──instructions: update_reserve_attestation, ingest_production_report (M3)
                         │
                         ├──CPI──► rwa_amm::distribute_module3 (M3 distribution waterfall)
                         │
                         └──emits──► ReserveAttestationAnchored, ProductionReportIngested, DistributionExecuted

Governance ──tx──► rwa_governance
                         │
                         └──CPI──► target program (parameter update or BPF upgrade)
</code></pre>
<hr>
<h2>12. Deployment Verification</h2>
<p>After deployment, verify every program is correctly configured. Run on each module mint to confirm the module-specific PDA is initialized.</p>
<pre><code class="language-bash"># 1. Verify Transfer Hook is attached to mint
solana account &lt;MINT_ADDRESS&gt; --output json | jq '.data.parsed.info.extensions'
# Should show: { "transferHook": { "programId": "&lt;RWA_HOOK_PROGRAM&gt;" } }

# 2. Verify SecurityConfig PDA exists with correct module
anchor account rwa_transfer_hook SecurityConfig --provider.cluster mainnet
# Check: module field == M1 / M2 / M3 as expected for the issuer

# 3. Verify Custody Oracle is updating
anchor account rwa_oracle_aggregator CustodyOracle --provider.cluster mainnet
# Check: attestation_slot is within 1 of current slot

# 4. Verify module-specific oracle is initialized
# Module 1 (ST22):
anchor account rwa_oracle_aggregator CommonBAuthAccount --provider.cluster mainnet
# Check: disposition == Active, authorized_shares &gt;= outstanding_tokens

# Module 2 (Real Estate):
anchor account rwa_oracle_aggregator AppraisalOracle --provider.cluster mainnet
# Check: signature_valid == true, attested_nav &gt; 0, next_reappraisal_at in future

# Module 3 (CORECM):
anchor account rwa_oracle_aggregator ReserveOracle --provider.cluster mainnet
# Check: signature_valid == true, quarters_since_attestation &lt;= 2

# 5. Verify Pool is initialized with LP burned and correct module
anchor account rwa_amm Pool --provider.cluster mainnet
# Check: lp_burned == true, is_active == true, module matches SecurityConfig

# 6. Verify Global Pool has no upgrade authority
solana program show &lt;LIQUIDITY_POOL_PROGRAM&gt;
# Should show: "Authority: none"

# 7. Verify Transfer Hook works end-to-end on each module
# Attempt a transfer — should trigger all 42 controls + module-conditional checks
spl-token transfer &lt;MINT&gt; 1 &lt;RECIPIENT&gt; --program-id TokenzQdBNbLqP5VEhdkAS6EPFLC1PHnBqCXEpPxuEb
</code></pre>
<hr>
<h2>Related Documentation</h2>
<ul>
<li><a href="https://claude.ai/chat/Whitepaper-V10">Whitepaper V10</a> — Comprehensive Technical Whitepaper V10.0
<ul>
<li><a href="https://claude.ai/chat/Whitepaper-V10#section-2">Section 2 — Technical Architecture</a></li>
<li><a href="https://claude.ai/chat/Whitepaper-V10#section-3">Section 3 — Transfer Hooks (42 Security Controls)</a></li>
<li><a href="https://claude.ai/chat/Whitepaper-V10#section-6">Section 6 — Oracle Network</a></li>
<li><a href="https://claude.ai/chat/Whitepaper-V10#section-13">Section 13 — Module 1: ST22 Equity Issuer Operations</a></li>
<li><a href="https://claude.ai/chat/Whitepaper-V10#section-14">Section 14 — Module 2: Real Estate Property Appraisal</a></li>
<li><a href="https://claude.ai/chat/Whitepaper-V10#section-15">Section 15 — Module 3: CORECM Reserve Attestation</a></li>
<li><a href="https://claude.ai/chat/Whitepaper-V10#section-17">Section 17 — Pre-Rebrand Empirical Validation</a></li>
</ul>
</li>
<li><a href="https://claude.ai/chat/SDK-Reference">SDK Reference V10</a> — TypeScript SDK for interacting with these programs</li>
<li><a href="https://claude.ai/chat/Security-Model">Security Model</a> — Threat model and formal verification details</li>
</ul>
<hr>
<p><em>RWA Tokens Smart Contract Reference · V10.0 · May 2026 · Groovy Company, Inc.</em></p></body></html># RWA Tokens Smart Contract Reference

**On-Chain Program Documentation · Rust / Anchor · Solana Mainnet-Beta**

Complete reference for all five RWA Tokens on-chain programs — instruction indexes, account schemas, PDA derivations, CPI interfaces, state machines, events, error codes, and upgrade authority documentation. Three-module coverage: Module 1 (ST22 Digital Securities), Module 2 (Real Estate Tokens), and Module 3 (CORECM Tokens) — all served by the same five-program backbone.

---

> ⚠️ **Pre-mainnet status.** Program IDs in this document are placeholders (`RWAhook...`, `RWAamm...`, etc.). Replace with real deployed program IDs before publishing to mainnet, before pointing the SDK at this reference, and before any external auditor-facing release. See [[Section 1 Program Registry](https://claude.ai/chat/4e62aa69-321c-4a25-a82a-9bfc924b89bd#1-program-registry)](#1-program-registry) for the full placeholder block.

---

## Table of Contents

1. Program Registry
2. rwa_transfer_hook
3. rwa_amm
4. rwa_liquidity_pool
5. rwa_governance
6. rwa_oracle_aggregator
7. PDA Registry (All Programs)
8. Event Registry (All Programs)
9. State Machines
10. Upgrade Authority Model
11. Cross-Program Invocation Map
12. Deployment Verification

---

## 1. Program Registry

| Program | Program ID (placeholder) | Language | Upgrade Authority | Audit |
|---|---|---|---|---|
| `rwa_transfer_hook` | `RWAhook1111111111111111111111111111111` | Rust / Anchor | 5-of-9 multi-sig + 24h timelock | Certora + Quantstamp + Halborn |
| `rwa_amm` | `RWAamm11111111111111111111111111111111` | Rust / Anchor | 5-of-9 multi-sig + 24h timelock | Certora + OtterSec |
| `rwa_liquidity_pool` | `RWApool1111111111111111111111111111111` | Rust / Anchor | **Immutable** (no upgrade authority) | Certora |
| `rwa_governance` | `RWAgov11111111111111111111111111111111` | Rust / Anchor | 3-of-5 multi-sig | Halborn |
| `rwa_oracle_aggregator` | `RWAorac1111111111111111111111111111111` | Rust / Anchor | 5-of-9 multi-sig + 24h timelock | Quantstamp |

> ⚠️ The placeholder strings above (`RWAhook...`, etc.) are not valid Solana base58 program IDs. They are stand-ins for the real deployed addresses. Replace every entry with the actual mainnet deployment addresses before publishing this document publicly, before tooling integrations consume these IDs, and before any external audit report references them. Production addresses will be published at mainnet deployment (Q3 2026) in the Network Configuration wiki page.

### Module Coverage

All five programs serve all three asset-class modules. Module-specific behavior is isolated to:

- The `Module` discriminator on the `SecurityConfig` PDA (Section 2.3)
- The `module` field on the `Pool` PDA (Section 3.3)
- Module-specific oracle instructions and PDAs within `rwa_oracle_aggregator` (Section 6) — `CommonBAuthAccount` (Module 1), `AppraisalOracle` (Module 2), `ReserveOracle` and `ProductionReport` (Module 3)

The 42 Transfer Hook controls execute identically across modules. The `Module` discriminator routes to the appropriate oracle source for module-specific reference data (e.g., NAV for Module 2, reserve attestation for Module 3) without altering the control logic itself.

### Dependencies

```toml
[dependencies]
anchor-lang = "0.30.1"
anchor-spl = "0.30.1"
spl-token-2022 = "3.0"
spl-transfer-hook-interface = "0.7"
```

---

## 2. rwa_transfer_hook

**Purpose:** Enforce 42 sequential security controls on every RWA Tokens transfer via SPL Token-2022 CPI. The foundational security layer — all other programs depend on this. The hook is module-agnostic at the control level; module-specific behavior is driven by oracle inputs.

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
│   ├── security_config.rs       // Per-mint security parameters (with Module enum)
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

Creates the `SecurityConfig` PDA for a new RWA Tokens mint. Called once at mint creation. Irreversible — cannot be re-initialized.

```rust
pub fn initialize_security_config(
    ctx: Context<InitializeSecurityConfig>,
    params: SecurityConfigParams,
) -> Result<()>;
```

**Accounts:**

| Account | Type | Signer | Writable | Description |
|---|---|---|---|---|
| `mint` | `Account<Mint>` | No | No | RWA Tokens mint (Token-2022) |
| `security_config` | `Account<SecurityConfig>` | No | Yes | PDA: `[b"security-config", mint]` |
| `extra_account_meta_list` | `Account<ExtraAccountMetaList>` | No | Yes | PDA: Token-2022 resolution list |
| `authority` | `Signer` | Yes | No | 5-of-9 multi-sig |
| `system_program` | `Program<System>` | No | No | |

**Parameters:**

```rust
pub struct SecurityConfigParams {
    pub module:                    Module, // M1 ST22 | M2 RealEstate | M3 CORECM
    pub max_wallet_percent:        u16,    // Default: 499 (4.99%)
    pub circuit_breaker_threshold: u16,    // Default: 3000 (30%)
    pub circuit_breaker_cooldown:  i64,    // Default: 86400 (24h)
    pub price_impact_max_bps:      u16,    // Default: 200 (2%)
    pub twap_window_secs:          u32,    // Default: 1800 (30 min) — M1 only
    pub holding_period_enabled:    bool,   // Default: true
}
```

**Constraints:**
- Mint must be Token-2022 with Transfer Hook extension pointing to this program.
- `Module` discriminator is immutable after initialization.
- Authority must be the registered 5-of-9 multi-sig.
- Can only be called once per mint — re-initialization returns `AlreadyInitialized`.
- `twap_window_secs` is only meaningful for `Module::ST22`; for `Module::RealEstate`, the reference price is anchored to the `AppraisalOracle` NAV, and for `Module::CORECM`, to the most recent attestation-anchored reference.

---

#### `initialize_holding_period`

Creates a `HoldingPeriodAccount` PDA when tokens are delivered to an investor. Module-agnostic — the same instruction is used for all three modules. Called by Empire Stock Transfer's onboarding flow.

```rust
pub fn initialize_holding_period(
    ctx: Context<InitializeHoldingPeriod>,
    jurisdiction: Jurisdiction,
) -> Result<()>;
```

**Accounts:**

| Account | Type | Signer | Writable | Description |
|---|---|---|---|---|
| `mint` | `Account<Mint>` | No | No | RWA Tokens mint |
| `beneficiary` | `UncheckedAccount` | No | No | Investor wallet receiving tokens |
| `holding_period_account` | `Account<HoldingPeriodAccount>` | No | Yes | PDA: `[b"holding-period", mint, beneficiary]` |
| `authority` | `Signer` | Yes | No | Empire Stock Transfer authority |
| `clock` | `Sysvar<Clock>` | No | No | |
| `system_program` | `Program<System>` | No | No | |

**Behavior:**
- Sets `purchase_timestamp` to `Clock::unix_timestamp`.
- Sets `holding_period_secs` based on jurisdiction: 15,778,800 (US / Rule 144) or 31,536,000 (NonUS / Reg S).
- Sets `is_locked = true`.
- One account per investor-mint pair — re-initialization returns `AlreadyInitialized`.

---

#### `transfer_hook`

The main hook entry point. Invoked automatically by Token-2022 on every transfer via CPI. **Not callable directly** — Token-2022 runtime enforces invocation.

```rust
pub fn transfer_hook(
    ctx: Context<TransferHook>,
    amount: u64,
) -> Result<()>;
```

**Accounts (resolved via `ExtraAccountMetaList`):**

| Account | Type | Signer | Writable | Description |
|---|---|---|---|---|
| `source` | `Account<TokenAccount>` | No | No | Sender token account |
| `mint` | `Account<Mint>` | No | No | RWA Tokens mint |
| `destination` | `Account<TokenAccount>` | No | No | Receiver token account |
| `authority` | `UncheckedAccount` | No | No | Transfer authority (wallet) |
| `extra_account_meta_list` | `UncheckedAccount` | No | No | Token-2022 resolution list |
| `security_config` | `Account<SecurityConfig>` | No | Yes | PDA: `[b"security-config", mint]` |
| `custody_oracle` | `Account<CustodyOracle>` | No | No | PDA: `[b"custody-oracle", mint]` |
| `ofac_oracle` | `Account<OFACOracle>` | No | No | PDA: `[b"ofac-oracle"]` |
| `aml_oracle` | `Account<AMLOracle>` | No | No | PDA: `[b"aml-oracle", source_authority]` |
| `holding_period_account` | `Account<HoldingPeriodAccount>` | No | No | PDA: `[b"holding-period", mint, source_authority]` |
| `clock` | `Sysvar<Clock>` | No | No | |

**Module-conditional accounts** (resolved via `ExtraAccountMetaList` based on `security_config.module`):

| Module | Additional Account | Type | Description |
|---|---|---|---|
| `M1` ST22 | `common_b_auth_account` | `Account<CommonBAuthAccount>` | PDA: `[b"common-b-auth", mint]` — gates issuance against board-approved authorization |
| `M2` Real Estate | `appraisal_oracle` | `Account<AppraisalOracle>` | PDA: `[b"appraisal-oracle", mint]` — provides NAV reference for circuit breakers |
| `M3` CORECM | `reserve_oracle` | `Account<ReserveOracle>` | PDA: `[b"reserve-oracle", mint]` — gates transferability on attestation freshness |

**Execution Flow:**

```
SEQUENTIAL (critical path — each must pass before next):
  Control 1-6:   verify_custody_backing()         → Error 6001/6002
                   reads custody_oracle (module-agnostic)
  Control 7-14:  verify_investor_eligibility()    → Error 6002/6003/6007
  Control 24:    enforce_holding_period()          → Error 6024

PARALLEL (remaining controls — all execute, any failure reverts all):
  Control 15-19: check_position_limits()           → Error 6004/6020-6023
  Control 20-23: check_circuit_breakers()          → Error 6005/6006
                   reads module-specific reference (TWAP / NAV / attestation)
  Control 30-34: check_sanctions_compliance()      → Error 6007
  Control 35-38: check_protective_conversion()     → Error 6008
  Control 39-42: write_audit_check_governance()    → Error 6041/6042

MODULE-CONDITIONAL CHECKS (additive, after the 42 baseline):
  Module 1: verify_common_b_authorization_active() → Error 6043
  Module 2: verify_appraisal_freshness()           → Error 6044 (warn-only by default)
  Module 3: verify_reserve_attestation_freshness() → Error 6045

EMIT:
  TransferValidated { mint, module, from, to, amount, timestamp, all_controls_passed: true }
```

**Compute Budget:** ~3,500 CU for the 42 baseline controls. ~600 CU for module-conditional checks. ~800,000 CU total including CPI overhead, oracle reads, and event emission.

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
| `module` | — | — | (set at init) | **Yes** |

---

#### `regulatory_freeze`

Control 42 — halt all transfers on a specified mint. Immediate execution (no timelock). Module-agnostic.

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

#### SecurityConfig (377+ bytes)

```rust
#[account]
pub struct SecurityConfig {
    pub mint:                        Pubkey,    // 32 bytes
    pub authority:                   Pubkey,    // 32 bytes
    pub version:                     u8,        //  1 byte  — Schema v10
    pub module:                      Module,    //  1 byte  — M1 / M2 / M3 (immutable post-init)

    pub max_wallet_percent:          u16,       //  2 bytes — bps
    pub max_single_transfer_percent: u16,       //  2 bytes — bps

    pub circuit_breaker_threshold:   u16,       //  2 bytes — bps
    pub circuit_breaker_cooldown:    i64,       //  8 bytes — seconds
    pub circuit_breaker_triggered:   bool,      //  1 byte
    pub circuit_breaker_triggered_at: i64,      //  8 bytes
    pub price_impact_max_bps:        u16,       //  2 bytes

    pub reference_price:             u64,       //  8 bytes — TWAP (M1) / NAV (M2) / last attested (M3)
    pub twap_window_secs:            u32,       //  4 bytes — M1 only; ignored for M2/M3
    pub twap_min_observations:       u32,       //  4 bytes — M1 only; ignored for M2/M3

    pub holding_period_config:       HoldingPeriodConfig, // 17 bytes
    pub volume_tracker:              VolumeTracker,        // 217 bytes

    pub blacklisted_wallets:         Vec<Pubkey>,  // 4 + (32 × n)
    pub is_paused:                   bool,         //  1 byte
    pub pause_authority:             Pubkey,        // 32 bytes
    pub bump:                        u8,           //  1 byte
}
// Base: ~377 bytes. Max account: 10,240 bytes. Max blacklist: ~308 addresses.

#[derive(AnchorSerialize, AnchorDeserialize, Clone, Copy, PartialEq)]
pub enum Module {
    ST22       = 0,  // Module 1 — Global equities
    RealEstate = 1,  // Module 2 — Commercial real estate
    CORECM     = 2,  // Module 3 — Mineral / hydrocarbon
}
```

#### HoldingPeriodAccount (84 bytes)

```rust
#[account]
pub struct HoldingPeriodAccount {
    pub version:             u8,            //  1 byte — Schema v10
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
| 6001 | `CustodyDiscrepancy` | Custody | supply > custodied backing |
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
| 6021 | `PriceImpactExceeded` | Circuit Breaker | > max_price_impact_bps vs reference |
| 6022 | `VelocityExceeded` | Position | Accumulation rate exceeded |
| 6023 | `CrossWalletDetected` | Position | Clustered wallets > aggregate limit |
| 6024 | `TokensLocked` | Holding Period | Rule 144 / Reg S not elapsed |
| 6036 | `GlobalCircuitBreaker` | Emergency | All trading halted |
| 6037 | `DailySellLimitExceeded` | Volume | Wallet > 30% daily sell |
| 6038 | `CustodyDiscrepancyHalt` | Emergency | Awaiting oracle consensus |
| 6039 | `OFACEmergencyBlock` | Emergency | Treasury push SDN update |
| 6040 | `OracleConsensusFail` | Emergency | 2-of-3 not reached |
| 6041 | `ControlledMigration` | Governance | Upgrade in progress |
| 6042 | `RegulatoryOverride` | Regulatory | Legal Counsel + 3-of-5 freeze |
| 6043 | `CommonBAuthInactive` | Module 1 | Common B authorization expired or pending |
| 6044 | `AppraisalStaleWarning` | Module 2 | NAV reappraisal overdue (warn-only by default) |
| 6045 | `ReserveAttestationStale` | Module 3 | Reserve attestation > 2 quarters stale |

---

## 3. rwa_amm

**Purpose:** Constant Product Market Maker (CPMM) engine with native SPL Token-2022 Transfer Hook support. Every swap triggers all 42 Transfer Hook controls. This is why external DEXs (Raydium, Orca, Jupiter) cannot serve RWA Tokens — they call the original SPL Token Program, bypassing the hook entirely. See [[Whitepaper Section 17 — Pre-Rebrand Empirical Validation](https://claude.ai/chat/Whitepaper-V10#section-17)](Whitepaper-V10#section-17) for the on-chain forensic record of this bypass during the GROO / GRLF / MSPC beta deployments.

### 3.1 Program Structure

```
programs/amm/src/
├── lib.rs
├── instructions/
│   ├── mod.rs
│   ├── initialize_pool.rs       // Create trading pair (per-module config)
│   ├── swap.rs                  // CPMM swap with hook enforcement
│   ├── update_pool.rs           // Parameter adjustment (governance)
│   └── distribute.rs            // Module 3 — JOA-aware distribution waterfalls
├── state/
│   ├── mod.rs
│   ├── pool.rs                  // Pool state per trading pair (with module discriminator)
│   ├── fee_config.rs            // Fee distribution parameters
│   └── waterfall.rs             // Module 3 — encoded JOA terms
├── errors.rs                    // AmmError codes
└── utils/
    ├── math.rs                  // u128 CPMM arithmetic
    ├── fee.rs                   // Fee calculation + distribution
    └── reference_price.rs       // Module-aware reference price selection
```

### 3.2 Instructions

#### `initialize_pool`

Creates a CEDEX trading pool for a mint. Protocol-controlled — only the protocol authority can initialize pools. The third-party-bot unauthorized LP creation observed during the GRLF beta is structurally impossible at this layer.

```rust
pub fn initialize_pool(
    ctx: Context<InitializePool>,
    initial_quote: u64,    // USDC quote-side reserve (6 decimals)
    initial_tokens: u64,
    waterfall_config: Option<WaterfallConfig>,  // Module 3 only
) -> Result<()>;
```

**Accounts:**

| Account | Type | Signer | Writable | Description |
|---|---|---|---|---|
| `pool` | `Account<Pool>` | No | Yes | PDA: `[b"pool", mint]` |
| `mint` | `Account<Mint>` | No | No | RWA Tokens mint (must have Transfer Hook) |
| `security_config` | `Account<SecurityConfig>` | No | No | Read for `module` discriminator |
| `quote_vault` | `Account<TokenAccount>` | No | Yes | Pool USDC reserve |
| `token_vault` | `Account<TokenAccount>` | No | Yes | Pool token reserve |
| `lp_mint` | `Account<Mint>` | No | Yes | LP token mint (burned immediately) |
| `authority` | `Signer` | Yes | No | Protocol authority |
| `global_pool` | `Account<GlobalPool>` | No | Yes | Global Unified CEDEX Liquidity Pool |
| `token_program` | `Program<Token2022>` | No | No | |
| `system_program` | `Program<System>` | No | No | |

**Behavior:**
1. Verify `mint` has the RWA Tokens Transfer Hook extension attached.
2. Read `security_config.module` to set `pool.module`.
3. Initialize pool with `k = initial_quote × initial_tokens`.
4. Mint LP tokens → immediately burn (no withdrawal function).
5. Link pool to Global Unified CEDEX Liquidity Pool.
6. If `module == Module::CORECM`, persist `waterfall_config` to `WaterfallAccount` (PDA: `[b"waterfall", mint]`).

**Constraint:** Only callable by protocol authority. Third parties cannot create pools for RWA Tokens mints. This prevents the unauthorized Raydium pool creation observed in the GRLF beta — see [[Whitepaper Section 17.4](https://claude.ai/chat/Whitepaper-V10#section-17)](Whitepaper-V10#section-17).

---

#### `swap`

Execute a CPMM swap with full Transfer Hook enforcement. Module-aware reference-price selection.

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
| `user_quote_account` | `Account<TokenAccount>` | No | Yes | Trader USDC account |
| `user_token_account` | `Account<TokenAccount>` | No | Yes | Trader RWA Tokens account |
| `quote_vault` | `Account<TokenAccount>` | No | Yes | Pool USDC reserve |
| `token_vault` | `Account<TokenAccount>` | No | Yes | Pool token reserve |
| `mint` | `Account<Mint>` | No | No | RWA Tokens mint |
| `fee_config` | `Account<FeeConfig>` | No | No | Fee distribution params |
| `global_pool` | `Account<GlobalPool>` | No | Yes | Receives 0.44% allocation |
| `issuer_treasury` | `Account<TokenAccount>` | No | Yes | Receives 2% |
| `staking_pool` | `Account<TokenAccount>` | No | Yes | Receives 1.5% |
| `protocol_treasury` | `Account<TokenAccount>` | No | Yes | Receives 1.06% |
| `transfer_hook_program` | `Program` | No | No | RWA Tokens Transfer Hook |
| `security_config` | `Account<SecurityConfig>` | No | No | PDA: `[b"security-config", mint]` |
| *...module-specific reference oracle* | | | | M1 TWAP / M2 AppraisalOracle / M3 ReserveOracle (via ExtraAccountMetaList) |
| *...additional hook accounts* | | | | Via ExtraAccountMetaList |
| `token_program` | `Program<Token2022>` | No | No | |

**CPMM Formula (module-agnostic):**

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

**Module-Specific Reference Price Selection:**

```rust
pub fn select_reference_price(
    pool: &Pool,
    config: &SecurityConfig,
    accounts: &SwapReferenceAccounts,
) -> Result<u64> {
    match config.module {
        Module::ST22 => {
            // M1 — TWAP from Pyth Network
            read_twap_from_pyth(&accounts.pyth_feed, config.twap_window_secs)
        }
        Module::RealEstate => {
            // M2 — NAV from most recent independent appraisal
            let appraisal = AppraisalOracle::try_from(&accounts.appraisal_oracle)?;
            require!(appraisal.signature_valid, AmmError::OracleSignatureInvalid);
            Ok(appraisal.attested_nav)
        }
        Module::CORECM => {
            // M3 — last-attested reference; quote-side discovery occurs via CPMM
            let reserve = ReserveOracle::try_from(&accounts.reserve_oracle)?;
            require!(reserve.signature_valid, AmmError::OracleSignatureInvalid);
            require!(
                reserve.quarters_since_attestation <= 2,
                AmmError::ReserveAttestationStale
            );
            Ok(reserve.last_reference_price)
        }
    }
}
```

**Rounding Policy:**

| Operation | Direction | Rationale |
|---|---|---|
| `amount_out` | Floor (truncate) | Pool never overpays — k only increases |
| `amount_in` (exact output) | Ceiling | Pool never under-receives |
| Fee calculation | Floor | Conservative accounting |

**Execution sequence:**
1. Calculate swap output using CPMM formula.
2. Select module-specific reference price (TWAP / NAV / last-attested).
3. Check price impact vs reference — reject if > `price_impact_max_bps` (Control 21).
4. Execute Token-2022 transfer (triggers Transfer Hook → all 42 controls + module-conditional checks).
5. If hook passes → update pool reserves, distribute fees.
6. If hook fails → entire transaction reverts atomically (zero state changes).
7. Emit `SwapExecuted` event with `module` field.

---

#### `distribute_module3`

Module 3 only — distribute production-report proceeds across token holders per JOA-encoded waterfall. Triggered by ingestion of a production report on `rwa_oracle_aggregator`.

```rust
pub fn distribute_module3(
    ctx: Context<DistributeModule3>,
    production_report_id: u64,
) -> Result<()>;
```

**Accounts:**

| Account | Type | Signer | Writable | Description |
|---|---|---|---|---|
| `pool` | `Account<Pool>` | No | No | PDA: `[b"pool", mint]` (must be Module 3) |
| `mint` | `Account<Mint>` | No | No | CORECM mint |
| `waterfall_account` | `Account<WaterfallAccount>` | No | No | PDA: `[b"waterfall", mint]` |
| `production_report` | `Account<ProductionReport>` | No | Yes | PDA: `[b"production-report", mint, id]` |
| `distribution_vault` | `Account<TokenAccount>` | No | Yes | USDC distribution source |
| `recipient_list` | `UncheckedAccount` | No | No | Token-holder list (off-chain indexed) |
| `oracle_authority` | `Signer` | Yes | No | rwa_oracle_aggregator PDA authority |
| `token_program` | `Program<Token2022>` | No | No | |

**Behavior:**
1. Read encoded `WaterfallConfig` from `WaterfallAccount`.
2. Apply waterfall layers in sequence: lifting costs → working interest → royalty waterfall → operator carry → token-holder net.
3. Per-token distribution amount = `net_to_token_holders / current_supply`.
4. Pro-rata USDC transfers to token holders.
5. Mark `production_report.distribution_executed = true`.
6. Emit `DistributionExecuted` event.

**Constraint:** Callable only via CPI from `rwa_oracle_aggregator` after a production report is ingested and signed by the registered reserve engineer. Direct external invocation is rejected.

---

### 3.3 Account Schemas

#### Pool

```rust
#[account]
pub struct Pool {
    pub version:         u8,         // Schema v10
    pub mint:            Pubkey,     // RWA Tokens mint
    pub module:          Module,     // M1 / M2 / M3 (read from SecurityConfig at init)
    pub quote_vault:     Pubkey,     // USDC reserve account
    pub token_vault:     Pubkey,     // Token reserve account
    pub lp_mint:         Pubkey,     // LP mint (burned)
    pub lp_burned:       bool,       // true (always)
    pub quote_reserve:   u64,        // Current USDC in pool
    pub token_reserve:   u64,        // Current tokens in pool
    pub k:               u128,       // Constant product invariant
    pub total_volume:    u128,       // Cumulative USDC volume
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

#### WaterfallAccount (Module 3 only)

```rust
#[account]
pub struct WaterfallAccount {
    pub version:           u8,
    pub mint:              Pubkey,
    pub config:            WaterfallConfig,
    pub bump:              u8,
}

#[derive(AnchorSerialize, AnchorDeserialize, Clone)]
pub struct WaterfallConfig {
    pub layers: Vec<WaterfallLayer>,  // Up to 8 layers
}

#[derive(AnchorSerialize, AnchorDeserialize, Clone)]
pub struct WaterfallLayer {
    pub name:           [u8; 32],     // 'Lifting costs', 'Working interest', etc.
    pub recipient_type: RecipientType,
    pub allocation_bps: u16,          // Percentage of input to this layer
    pub cap:            Option<u64>,  // Hard cap in USDC (0 = no cap)
}

#[derive(AnchorSerialize, AnchorDeserialize, Clone, Copy, PartialEq)]
pub enum RecipientType {
    Operator      = 0,
    TokenHolders  = 1,
    Royalty       = 2,
    Reserve       = 3,
}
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
| 7011 | `ModuleMismatch` | Instruction called on wrong-module pool |
| 7012 | `OracleSignatureInvalid` | Module-specific oracle signature check failed |
| 7013 | `WaterfallConfigInvalid` | Module 3 waterfall layers don't sum to 10000 bps |
| 7014 | `DistributionAlreadyExecuted` | Production report already triggered distribution |

---

## 4. rwa_liquidity_pool

**Purpose:** Global Unified CEDEX Liquidity Pool — single protocol-owned capital reserve serving all RWA Tokens issuers across all three modules. LP tokens burned at initialization. **No upgrade authority — immutable program.**

### 4.1 Instructions

#### `initialize_global_pool`

One-time initialization. Called at protocol deployment.

```rust
pub fn initialize_global_pool(
    ctx: Context<InitializeGlobalPool>,
    initial_seed_quote: u64,
) -> Result<()>;
```

**Accounts:**

| Account | Type | Signer | Writable | Description |
|---|---|---|---|---|
| `global_pool` | `Account<GlobalPool>` | No | Yes | PDA: `[b"global-pool"]` |
| `quote_vault` | `Account<TokenAccount>` | No | Yes | Pool USDC reserve |
| `lp_mint` | `Account<Mint>` | No | Yes | LP mint — burned immediately |
| `authority` | `Signer` | Yes | No | Protocol deployer (one-time) |
| `system_program` | `Program<System>` | No | No | |

**Critical property:** After initialization, the LP mint authority is set to `None`. No function exists to withdraw from `quote_vault`. The pool can only grow — it cannot shrink.

---

#### `deposit_fee`

Called by the AMM program after every swap to deposit the 0.44% fee allocation. Module-agnostic — fees from M1 / M2 / M3 trades all flow into the same global pool.

```rust
pub fn deposit_fee(
    ctx: Context<DepositFee>,
    amount: u64,
    source_module: Module,
) -> Result<()>;
```

**Accounts:**

| Account | Type | Signer | Writable | Description |
|---|---|---|---|---|
| `global_pool` | `Account<GlobalPool>` | No | Yes | PDA: `[b"global-pool"]` |
| `quote_vault` | `Account<TokenAccount>` | No | Yes | Pool USDC reserve |
| `source` | `Account<TokenAccount>` | No | Yes | AMM fee collection account |
| `amm_authority` | `Signer` | Yes | No | AMM program PDA authority |

**Constraint:** Only callable via CPI from `rwa_amm`. Direct external calls rejected.

---

### 4.2 Account Schema

#### GlobalPool

```rust
#[account]
pub struct GlobalPool {
    pub version:          u8,         // Schema v10
    pub quote_vault:      Pubkey,
    pub lp_mint:          Pubkey,
    pub lp_burned:        bool,       // Always true
    pub total_deposited:  u128,       // Cumulative deposits (USDC, 6 decimals)
    pub total_fees:       u128,       // Cumulative fee deposits
    pub deposits_by_module: [u128; 3], // Per-module fee tracking [M1, M2, M3]
    pub deposit_count:    u64,        // Number of fee deposits
    pub initialized_at:   i64,        // Initialization timestamp
    pub bump:             u8,
}
```

### 4.3 Formal Verification

**Certora Invariant (Global Pool Non-Extractability):**

```
∀ state s, instruction i:
  ¬∃ i : execute(i, s) → s' where
    s'.global_pool_balance < s.global_pool_balance
```

No instruction in any RWA Tokens program can reduce the Global Pool balance. The withdrawal function does not exist in the code. This is verified by Certora Prover as a mathematical proof — not a test. The same invariant holds across all three modules; module-specific deposits only add to the pool.

---

## 5. rwa_governance

**Purpose:** On-chain proposal and voting system for adjustable protocol parameters. The 42 Transfer Hook controls are immutable — governance cannot weaken investor protections. Governance is module-agnostic; governance proposals affect protocol-wide parameters or specific programs, never module-specific oracle data.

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

## 6. rwa_oracle_aggregator

**Purpose:** Aggregates and validates oracle data from all sources before feeding to the Transfer Hook. Manages Ed25519 signature verification, staleness checks, and consensus logic. Hosts the module-agnostic oracles (Custody / OFAC / AML) and the module-specific oracles (Common B authorization for M1, Property Appraisal for M2, Reserve Attestation + Production Reports for M3).

### 6.1 Instructions — Module-Agnostic

#### `update_custody_oracle`

Called by Empire Stock Transfer relay on every Solana block (~400ms). Module-agnostic — the same instruction handles custody for all three modules; the underlying custody artifact differs but the verification mechanism is identical.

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
| `mint` | `Account<Mint>` | No | No | RWA Tokens mint |
| `relay_authority` | `Signer` | Yes | No | Empire relay service |
| `clock` | `Sysvar<Clock>` | No | No | |
| `ed25519_program` | `Program` | No | No | Solana Ed25519 precompile |

**Behavior:**
1. Verify Ed25519 signature against registered Empire public key.
2. Verify payload slot is current (within 1 slot).
3. Check `custody_balance >= token_supply` — set `discrepancy_detected` if not.
4. Update oracle account state.
5. If discrepancy → emit `CustodyDiscrepancyDetected` event.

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

### 6.2 Instructions — Module 1 (ST22)

#### `update_common_b_auth`

Records the issuer's board-approved Common Class B authorization for an ST22 mint. Called when an issuer's board passes a new authorization or an authorization is renewed.

```rust
pub fn update_common_b_auth(
    ctx: Context<UpdateCommonBAuth>,
    payload: CommonBAuthPayload,
    signature: [u8; 64],
) -> Result<()>;
```

**Accounts:**

| Account | Type | Signer | Writable | Description |
|---|---|---|---|---|
| `common_b_auth_account` | `Account<CommonBAuthAccount>` | No | Yes | PDA: `[b"common-b-auth", mint]` |
| `mint` | `Account<Mint>` | No | No | ST22 mint |
| `relay_authority` | `Signer` | Yes | No | Empire relay (signs issuer board resolutions) |
| `clock` | `Sysvar<Clock>` | No | No | |
| `ed25519_program` | `Program` | No | No | |

**Behavior:** Updates `authorized_shares`, `board_resolution_ref`, `authorization_date`. Sets `disposition` to `Active`, `PendingRenewal`, or `Expired` based on validity-window checks.

---

### 6.3 Instructions — Module 2 (Real Estate)

#### `update_property_appraisal`

Records an independent appraiser's NAV attestation for a Real Estate Token mint. Triggers an on-chain NAV reference update consumed by `rwa_amm` and the Transfer Hook circuit-breaker calculation.

```rust
pub fn update_property_appraisal(
    ctx: Context<UpdatePropertyAppraisal>,
    payload: AppraisalPayload,
    signature: [u8; 64],
) -> Result<()>;
```

**Accounts:**

| Account | Type | Signer | Writable | Description |
|---|---|---|---|---|
| `appraisal_oracle` | `Account<AppraisalOracle>` | No | Yes | PDA: `[b"appraisal-oracle", mint]` |
| `security_config` | `Account<SecurityConfig>` | No | Yes | Updates `reference_price` to new NAV |
| `mint` | `Account<Mint>` | No | No | Real Estate Token mint (must be Module 2) |
| `appraiser_authority` | `Signer` | Yes | No | Registered independent appraiser |
| `clock` | `Sysvar<Clock>` | No | No | |
| `ed25519_program` | `Program` | No | No | |

**Behavior:**
1. Verify Ed25519 signature against the appraiser's registered public key.
2. Verify `security_config.module == Module::RealEstate`.
3. Hash the appraisal artifact and anchor the hash on-chain.
4. Update `appraisal_oracle.attested_nav`, `attestation_date`, `appraiser_name`, `document_hash`, `signature`.
5. Atomically update `security_config.reference_price` to the new NAV (so circuit breakers operate against the new reference).
6. Emit `PropertyReappraised` event with previous NAV, new NAV, change percent.

---

### 6.4 Instructions — Module 3 (CORECM)

#### `update_reserve_attestation`

Records an SPE-PRMS-compliant reserve attestation from a registered reserve engineer for a CORECM mint. Quarterly cadence; freshness >2 quarters triggers transfer halts via `Error 6045`.

```rust
pub fn update_reserve_attestation(
    ctx: Context<UpdateReserveAttestation>,
    payload: ReserveAttestationPayload,
    signature: [u8; 64],
) -> Result<()>;
```

**Accounts:**

| Account | Type | Signer | Writable | Description |
|---|---|---|---|---|
| `reserve_oracle` | `Account<ReserveOracle>` | No | Yes | PDA: `[b"reserve-oracle", mint]` |
| `mint` | `Account<Mint>` | No | No | CORECM mint (must be Module 3) |
| `engineer_authority` | `Signer` | Yes | No | Registered SPE-PRMS reserve engineer |
| `clock` | `Sysvar<Clock>` | No | No | |
| `ed25519_program` | `Program` | No | No | |

**Behavior:**
1. Verify Ed25519 signature against the registered engineer's public key.
2. Verify `security_config.module == Module::CORECM`.
3. Hash the SPE-PRMS report and anchor the hash on-chain.
4. Update `reserve_oracle.attestation_date`, `engineer_name`, `document_hash`, `reserve_category`, `reserve_volume_boe`.
5. Reset `quarters_since_attestation = 0`.
6. Emit `ReserveAttestationAnchored` event.

---

#### `ingest_production_report`

Ingests a periodic production report from the registered operator. Triggers an on-chain stablecoin distribution via `rwa_amm::distribute_module3` per the encoded JOA waterfall.

```rust
pub fn ingest_production_report(
    ctx: Context<IngestProductionReport>,
    payload: ProductionReportPayload,
    signature: [u8; 64],
) -> Result<()>;
```

**Accounts:**

| Account | Type | Signer | Writable | Description |
|---|---|---|---|---|
| `production_report` | `Account<ProductionReport>` | No | Yes | PDA: `[b"production-report", mint, id]` |
| `reserve_oracle` | `Account<ReserveOracle>` | No | No | PDA: `[b"reserve-oracle", mint]` |
| `mint` | `Account<Mint>` | No | No | CORECM mint |
| `operator_authority` | `Signer` | Yes | No | Registered operator |
| `amm_program` | `Program` | No | No | rwa_amm — for CPI to distribute |
| `clock` | `Sysvar<Clock>` | No | No | |
| `ed25519_program` | `Program` | No | No | |

**Behavior:**
1. Verify Ed25519 signature against the registered operator's public key.
2. Verify reserve attestation freshness (≤2 quarters).
3. Persist production report on-chain (period, volume BOE, gross revenue, etc.).
4. CPI to `rwa_amm::distribute_module3` to execute the JOA waterfall and pro-rata distribution.
5. Emit `ProductionReportIngested` event.

---

### 6.5 Account Schemas

#### CustodyOracle (164 bytes — module-agnostic)

```rust
#[account]
pub struct CustodyOracle {
    pub version:               u8,         // Schema v10
    pub mint:                  Pubkey,     // 32 bytes
    pub module:                Module,     //  1 byte — read-only mirror of SecurityConfig
    pub custody_balance:       u64,        //  8 bytes — module-specific backing artifact count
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

#### CommonBAuthAccount (Module 1 — 144 bytes)

```rust
#[account]
pub struct CommonBAuthAccount {
    pub version:              u8,           // Schema v10
    pub mint:                 Pubkey,       // 32 bytes
    pub authorized_shares:    u64,          //  8 bytes — board-approved
    pub outstanding_tokens:   u64,          //  8 bytes — current on-chain supply
    pub board_resolution_ref: [u8; 32],     // 32 bytes — hash of the resolution
    pub authorization_date:   i64,          //  8 bytes
    pub validity_window_secs: i64,          //  8 bytes — 0 = perpetual
    pub disposition:          AuthDisposition, //  1 byte
    pub last_verified_slot:   u64,          //  8 bytes
    pub authority_pubkey:     Pubkey,       // 32 bytes — issuer or relay signer
    pub bump:                 u8,           //  1 byte
}

#[derive(AnchorSerialize, AnchorDeserialize, Clone, Copy, PartialEq)]
pub enum AuthDisposition {
    Active          = 0,
    PendingRenewal  = 1,
    Expired         = 2,
}
```

#### AppraisalOracle (Module 2 — 232 bytes)

```rust
#[account]
pub struct AppraisalOracle {
    pub version:              u8,           // Schema v10
    pub mint:                 Pubkey,       // 32 bytes
    pub attested_nav:         u64,          //  8 bytes — USDC, 6 decimals
    pub previous_nav:         u64,          //  8 bytes
    pub attestation_date:     i64,          //  8 bytes
    pub appraiser_pubkey:     Pubkey,       // 32 bytes
    pub appraiser_name:       [u8; 64],     // 64 bytes — UTF-8
    pub document_hash:        [u8; 32],     // 32 bytes — SHA-256 of report
    pub signature:            [u8; 64],     // 64 bytes — Ed25519
    pub cadence:              ReappraisalCadence, //  1 byte
    pub next_reappraisal_at:  i64,          //  8 bytes
    pub signature_valid:      bool,         //  1 byte
    pub bump:                 u8,           //  1 byte
}

#[derive(AnchorSerialize, AnchorDeserialize, Clone, Copy, PartialEq)]
pub enum ReappraisalCadence {
    Quarterly  = 0,  // 90 days
    SemiAnnual = 1,  // 180 days
    Annual     = 2,  // 365 days
}
```

#### ReserveOracle (Module 3 — 264 bytes)

```rust
#[account]
pub struct ReserveOracle {
    pub version:                  u8,         // Schema v10
    pub mint:                     Pubkey,     // 32 bytes
    pub last_reference_price:     u64,        //  8 bytes — USDC, 6 decimals
    pub attestation_date:         i64,        //  8 bytes
    pub engineer_pubkey:          Pubkey,     // 32 bytes
    pub engineer_name:            [u8; 64],   // 64 bytes
    pub document_hash:            [u8; 32],   // 32 bytes — SHA-256 of SPE-PRMS report
    pub signature:                [u8; 64],   // 64 bytes — Ed25519
    pub reserve_category:         ReserveCategory, //  1 byte
    pub reserve_volume_boe:       u64,        //  8 bytes
    pub quarters_since_attestation: u8,       //  1 byte — 0 = current, 3+ = halt-imminent
    pub last_attestation_slot:    u64,        //  8 bytes
    pub signature_valid:          bool,       //  1 byte
    pub bump:                     u8,         //  1 byte
}

#[derive(AnchorSerialize, AnchorDeserialize, Clone, Copy, PartialEq)]
pub enum ReserveCategory {
    Proved   = 0,
    Probable = 1,
    Possible = 2,
}
```

#### ProductionReport (Module 3)

```rust
#[account]
pub struct ProductionReport {
    pub version:                u8,
    pub mint:                   Pubkey,
    pub report_id:              u64,
    pub period_start:           i64,
    pub period_end:             i64,
    pub production_volume_boe:  u64,
    pub gross_revenue:          u64,    // USDC, 6 decimals
    pub distribution_triggered: bool,
    pub distribution_amount:    u64,
    pub distribution_tx:        Option<[u8; 64]>,
    pub operator_pubkey:        Pubkey,
    pub signature:              [u8; 64],
    pub ingested_at:            i64,
    pub bump:                   u8,
}
```

---

## 7. PDA Registry (All Programs)

Complete registry of every PDA derivation across all five programs.

| PDA | Seeds | Program | One Per | Module |
|---|---|---|---|---|
| `SecurityConfig` | `[b"security-config", mint]` | transfer_hook | mint | All |
| `HoldingPeriodAccount` | `[b"holding-period", mint, beneficiary]` | transfer_hook | Investor × mint | All |
| `ExtraAccountMetaList` | Token-2022 standard derivation | transfer_hook | mint | All |
| `Pool` | `[b"pool", mint]` | amm | mint | All |
| `FeeConfig` | `[b"fee-config"]` | amm | Global singleton | All |
| `WaterfallAccount` | `[b"waterfall", mint]` | amm | mint | M3 only |
| `GlobalPool` | `[b"global-pool"]` | liquidity_pool | Global singleton | All |
| `Proposal` | `[b"proposal", id.to_le_bytes()]` | governance | Proposal | All |
| `CustodyOracle` | `[b"custody-oracle", mint]` | oracle_aggregator | mint | All |
| `OFACOracle` | `[b"ofac-oracle"]` | oracle_aggregator | Global singleton | All |
| `AMLOracle` | `[b"aml-oracle", wallet]` | oracle_aggregator | Wallet | All |
| `CommonBAuthAccount` | `[b"common-b-auth", mint]` | oracle_aggregator | mint | M1 |
| `AppraisalOracle` | `[b"appraisal-oracle", mint]` | oracle_aggregator | mint | M2 |
| `ReserveOracle` | `[b"reserve-oracle", mint]` | oracle_aggregator | mint | M3 |
| `ProductionReport` | `[b"production-report", mint, id]` | oracle_aggregator | Report × mint | M3 |

---

## 8. Event Registry (All Programs)

### rwa_transfer_hook Events

```rust
#[event]
pub struct TransferValidated {
    pub mint:                Pubkey,
    pub module:              Module,
    pub from:                Pubkey,
    pub to:                  Pubkey,
    pub amount:              u64,
    pub timestamp:           i64,
    pub all_controls_passed: bool,
}

#[event]
pub struct CircuitBreakerTriggered {
    pub mint:      Pubkey,
    pub module:    Module,
    pub trigger:   CircuitBreakerType,
    pub value:     u64,       // Triggering value (price impact bps, volume, etc.)
    pub threshold: u64,       // Configured threshold
    pub reference: u64,       // Reference price at trigger (TWAP / NAV / attestation)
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

### rwa_amm Events

```rust
#[event]
pub struct SwapExecuted {
    pub pool:             Pubkey,
    pub mint:             Pubkey,
    pub module:           Module,
    pub user:             Pubkey,
    pub side:             SwapSide,
    pub amount_in:        u64,
    pub amount_out:       u64,
    pub fee_total:        u64,
    pub fee_pool:         u64,       // 0.44% → Global Pool
    pub fee_issuer:       u64,       // 2%
    pub fee_staking:      u64,       // 1.5%
    pub fee_protocol:     u64,       // 1.06%
    pub price_impact_bps: u16,
    pub reference_price:  u64,       // TWAP (M1) / NAV (M2) / last-attested (M3)
    pub new_k:            u128,
    pub tx_signature:     [u8; 64],
    pub timestamp:        i64,
}

#[event]
pub struct PoolInitialized {
    pub pool:            Pubkey,
    pub mint:            Pubkey,
    pub module:          Module,
    pub initial_quote:   u64,
    pub initial_tokens:  u64,
    pub k:               u128,
    pub lp_burned:       bool,
    pub timestamp:       i64,
}

#[event]
pub struct DistributionExecuted {
    pub mint:                Pubkey,
    pub production_report:   Pubkey,
    pub total_distribution:  u64,
    pub recipient_count:     u32,
    pub per_token_amount:    u64,
    pub timestamp:           i64,
}
```

### rwa_oracle_aggregator Events

```rust
#[event]
pub struct CustodyAttestationUpdated {
    pub mint:              Pubkey,
    pub module:            Module,
    pub custody_balance:   u64,
    pub token_supply:      u64,
    pub slot:              u64,
    pub ed25519_verified:  bool,
}

#[event]
pub struct CustodyDiscrepancyDetected {
    pub mint:              Pubkey,
    pub module:            Module,
    pub custody_balance:   u64,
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

// Module 1 events
#[event]
pub struct CommonBAuthorizationUpdated {
    pub mint:                 Pubkey,
    pub authorized_shares:    u64,
    pub board_resolution_ref: [u8; 32],
    pub authorization_date:   i64,
    pub disposition:          AuthDisposition,
    pub timestamp:            i64,
}

#[event]
pub struct CorporateActionAnchored {
    pub mint:                  Pubkey,
    pub action_type:           CorporateActionType,
    pub effective_slot:        u64,
    pub per_token_amount:      u64,        // Dividend amount per token (0 for non-cash)
    pub ratio_numerator:       u32,        // For splits / reverse splits
    pub ratio_denominator:     u32,
    pub recipient_count:       u32,
    pub timestamp:             i64,
}

// Module 2 events
#[event]
pub struct PropertyReappraised {
    pub mint:              Pubkey,
    pub previous_nav:      u64,
    pub new_nav:           u64,
    pub change_bps:        i32,        // signed — can be negative
    pub appraiser_pubkey:  Pubkey,
    pub document_hash:     [u8; 32],
    pub timestamp:         i64,
}

// Module 3 events
#[event]
pub struct ReserveAttestationAnchored {
    pub mint:               Pubkey,
    pub engineer_pubkey:    Pubkey,
    pub document_hash:      [u8; 32],
    pub reserve_category:   ReserveCategory,
    pub reserve_volume_boe: u64,
    pub timestamp:          i64,
}

#[event]
pub struct ProductionReportIngested {
    pub mint:                  Pubkey,
    pub report_id:             u64,
    pub period_start:          i64,
    pub period_end:            i64,
    pub production_volume_boe: u64,
    pub gross_revenue:         u64,
    pub distribution_triggered: bool,
    pub timestamp:             i64,
}
```

---

## 9. State Machines

### 9.1 RWA Tokens Lifecycle (All Modules)

The lifecycle below applies to all three modules. Module-specific differences are in the underlying instrument deposited into custody and in the post-mint oracle anchoring (Common B authorization for M1, appraisal cycle for M2, reserve attestation + production reports for M3).

```
                        ┌─────────────────────┐
                        │  Issuer / Operator   │
                        │  Authorization        │
                        │  (M1: Common B board │
                        │   resolution; M2:     │
                        │   property-corp board │
                        │   resolution; M3:     │
                        │   royalty assignment  │
                        │   or operator Common B)│
                        └───────────┬───────────┘
                                    │
                        ┌───────────▼───────────┐
                        │  Empire Custody Deposit│
                        │  (module-specific      │
                        │   custody artifact)    │
                        └───────────┬───────────┘
                                    │
                        ┌───────────▼───────────┐
                        │  Mint Created          │
                        │  + Transfer Hook       │
                        │  + Module discriminator│
                        │  (IRREVERSIBLE)        │
                        └───────────┬───────────┘
                                    │
                ┌───────────────────▼───────────────────┐
                │  Module-Specific Oracle Initialization │
                │  M1: CommonBAuthAccount                │
                │  M2: AppraisalOracle (initial NAV)     │
                │  M3: ReserveOracle (initial SPE-PRMS)  │
                └───────────────────┬───────────────────┘
                                    │
                ┌───────────────────▼───────────────────┐
                │  Reg D / Reg S Offering                │
                │  Empire KYC/KYB → USDC/PYUSD settlement│
                │  → Token delivery                      │
                └───────────────────┬───────────────────┘
                                    │
                        ┌───────────▼───────────┐
                        │  HOLDING PERIOD        │
                        │  Rule 144: 6 mo (US)   │
                        │  Reg S: 12 mo (NonUS)  │
                        │  (Control 24)          │
                        └───────────┬───────────┘
                                    │ Timer elapses
                        ┌───────────▼───────────┐
                        │  TRADEABLE             │
                        │  Secondary on CEDEX    │
                        │  42 controls/trade     │
                        │  + module-conditional  │
                        │    oracle freshness    │
                        └───────────────────────┘
```

### 9.2 CEDEX Order Lifecycle (All Modules)

```
PLACED ──► PRE-FLIGHT COMPLIANCE (2-3s)
              │
              ├─ ANY of 42 controls fails       → REJECTED (Error 6xxx)
              ├─ Module 1 Common B inactive     → REJECTED (Error 6043)
              ├─ Module 2 NAV stale (warn-only) → ALLOWED with warning
              ├─ Module 3 attestation stale     → REJECTED (Error 6045)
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
                     (TransferValidated + SwapExecuted, both with module field)
```

### 9.3 Module 2 Reappraisal Cycle

```
ACTIVE ──► next_reappraisal_at approaches
              │
              ├─ T-7d: Approaching disposition
              ├─ T-0:  Overdue disposition (warn-only by default)
              │
              ▼
         APPRAISER SUBMITS ──► update_property_appraisal()
              │                  ├─ Ed25519 verify
              │                  ├─ Hash + anchor artifact
              │                  └─ Update SecurityConfig.reference_price
              │
              ▼
         REAPPRAISED ──► PropertyReappraised event emitted
              │           Circuit breakers continue against new NAV
              │
              ▼
         ACTIVE (cycle repeats per cadence: 90/180/365 days)
```

### 9.4 Module 3 Reserve Attestation + Distribution Cycle

```
QUARTER N ──► RESERVE ENGINEER ATTESTATION
                  │  update_reserve_attestation()
                  │  ├─ Ed25519 verify
                  │  ├─ Hash SPE-PRMS report
                  │  └─ Reset quarters_since_attestation = 0
                  │
                  ▼
              QUARTER N — ACTIVE
                  │  Trading proceeds normally
                  │
              QUARTER N+1 ──► OPERATOR PRODUCTION REPORT
                  │           ingest_production_report()
                  │           ├─ Verify reserve fresh (≤2 quarters)
                  │           ├─ Persist report on-chain
                  │           └─ CPI to rwa_amm::distribute_module3
                  │
                  ▼
              DISTRIBUTION EXECUTED
                  │  JOA waterfall layers applied
                  │  Pro-rata USDC to token holders
                  │  DistributionExecuted event emitted
                  │
              QUARTER N+2 ──► QUARTERLY ATTESTATION DUE
                  │           If no new attestation: quarters_since_attestation = 1
                  │           If 2 quarters elapsed without refresh: HALT (Error 6045)
                  ▼
              (cycle repeats)
```

### 9.5 Governance Proposal Lifecycle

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
| `rwa_transfer_hook` | 5-of-9 multi-sig | Geographically distributed | 24 hours | 66.67% governance supermajority + schema compatibility attestation |
| `rwa_amm` | 5-of-9 multi-sig | Geographically distributed | 24 hours | 66.67% supermajority |
| `rwa_liquidity_pool` | **None — immutable** | — | — | Cannot be upgraded. Ever. |
| `rwa_governance` | 3-of-5 multi-sig | — | 48 hours | — |
| `rwa_oracle_aggregator` | 5-of-9 multi-sig | Geographically distributed | 24 hours | — |

**Upgrade process (`rwa_transfer_hook`):**

```
1. Governance proposal (ProgramUpgrade type)
2. Voting period ≥ 48 hours
3. 66.67% supermajority required
4. Schema compatibility attestation (Certora re-verification)
5. 24-hour timelock (cancellable by 2-of-5)
6. 5-of-9 multi-sig executes BPF upgrade instruction
7. Transfer Hook controls CANNOT be weakened — only parameter adjustments within bounds
8. Module discriminator on existing SecurityConfig accounts CANNOT be changed
```

---

## 11. Cross-Program Invocation Map

```
Token-2022 ───CPI──► rwa_transfer_hook
                         │
                         ├──reads──► rwa_oracle_aggregator (CustodyOracle, OFACOracle, AMLOracle)
                         ├──reads──► rwa_oracle_aggregator (CommonBAuthAccount [M1], AppraisalOracle [M2], ReserveOracle [M3])
                         │
                         └──emits──► TransferValidated event

CEDEX Backend ──tx──► rwa_amm
                         │
                         ├──reads──► rwa_oracle_aggregator (module-specific reference oracle)
                         │
                         ├──CPI──► Token-2022 ───CPI──► rwa_transfer_hook (42 controls + module-conditional)
                         │
                         ├──CPI──► rwa_liquidity_pool (deposit_fee: 0.44%)
                         │
                         └──emits──► SwapExecuted event

Empire Relay ──tx──► rwa_oracle_aggregator
                         │
                         ├──verify──► Ed25519 precompile
                         │
                         ├──instructions: update_custody_oracle, update_common_b_auth (M1)
                         │
                         └──emits──► CustodyAttestationUpdated, CommonBAuthorizationUpdated (M1), CorporateActionAnchored (M1)

Independent Appraiser ──tx──► rwa_oracle_aggregator
                         │
                         ├──verify──► Ed25519 precompile (appraiser pubkey)
                         │
                         ├──instruction: update_property_appraisal (M2)
                         │
                         └──emits──► PropertyReappraised

Reserve Engineer / Operator ──tx──► rwa_oracle_aggregator
                         │
                         ├──verify──► Ed25519 precompile (engineer / operator pubkey)
                         │
                         ├──instructions: update_reserve_attestation, ingest_production_report (M3)
                         │
                         ├──CPI──► rwa_amm::distribute_module3 (M3 distribution waterfall)
                         │
                         └──emits──► ReserveAttestationAnchored, ProductionReportIngested, DistributionExecuted

Governance ──tx──► rwa_governance
                         │
                         └──CPI──► target program (parameter update or BPF upgrade)
```

---

## 12. Deployment Verification

After deployment, verify every program is correctly configured. Run on each module mint to confirm the module-specific PDA is initialized.

```bash
# 1. Verify Transfer Hook is attached to mint
solana account <MINT_ADDRESS> --output json | jq '.data.parsed.info.extensions'
# Should show: { "transferHook": { "programId": "<RWA_HOOK_PROGRAM>" } }

# 2. Verify SecurityConfig PDA exists with correct module
anchor account rwa_transfer_hook SecurityConfig --provider.cluster mainnet
# Check: module field == M1 / M2 / M3 as expected for the issuer

# 3. Verify Custody Oracle is updating
anchor account rwa_oracle_aggregator CustodyOracle --provider.cluster mainnet
# Check: attestation_slot is within 1 of current slot

# 4. Verify module-specific oracle is initialized
# Module 1 (ST22):
anchor account rwa_oracle_aggregator CommonBAuthAccount --provider.cluster mainnet
# Check: disposition == Active, authorized_shares >= outstanding_tokens

# Module 2 (Real Estate):
anchor account rwa_oracle_aggregator AppraisalOracle --provider.cluster mainnet
# Check: signature_valid == true, attested_nav > 0, next_reappraisal_at in future

# Module 3 (CORECM):
anchor account rwa_oracle_aggregator ReserveOracle --provider.cluster mainnet
# Check: signature_valid == true, quarters_since_attestation <= 2

# 5. Verify Pool is initialized with LP burned and correct module
anchor account rwa_amm Pool --provider.cluster mainnet
# Check: lp_burned == true, is_active == true, module matches SecurityConfig

# 6. Verify Global Pool has no upgrade authority
solana program show <LIQUIDITY_POOL_PROGRAM>
# Should show: "Authority: none"

# 7. Verify Transfer Hook works end-to-end on each module
# Attempt a transfer — should trigger all 42 controls + module-conditional checks
spl-token transfer <MINT> 1 <RECIPIENT> --program-id TokenzQdBNbLqP5VEhdkAS6EPFLC1PHnBqCXEpPxuEb
```

---

## Related Documentation

- [[Whitepaper V10](https://claude.ai/chat/Whitepaper-V10)](Whitepaper-V10) — Comprehensive Technical Whitepaper V10.0
  - [[Section 2 — Technical Architecture](https://claude.ai/chat/Whitepaper-V10#section-2)](Whitepaper-V10#section-2)
  - [[Section 3 — Transfer Hooks (42 Security Controls)](https://claude.ai/chat/Whitepaper-V10#section-3)](Whitepaper-V10#section-3)
  - [[Section 6 — Oracle Network](https://claude.ai/chat/Whitepaper-V10#section-6)](Whitepaper-V10#section-6)
  - [[Section 13 — Module 1: ST22 Equity Issuer Operations](https://claude.ai/chat/Whitepaper-V10#section-13)](Whitepaper-V10#section-13)
  - [[Section 14 — Module 2: Real Estate Property Appraisal](https://claude.ai/chat/Whitepaper-V10#section-14)](Whitepaper-V10#section-14)
  - [[Section 15 — Module 3: CORECM Reserve Attestation](https://claude.ai/chat/Whitepaper-V10#section-15)](Whitepaper-V10#section-15)
  - [[Section 17 — Pre-Rebrand Empirical Validation](https://claude.ai/chat/Whitepaper-V10#section-17)](Whitepaper-V10#section-17)
- [[SDK Reference V10](https://claude.ai/chat/SDK-Reference)](SDK-Reference) — TypeScript SDK for interacting with these programs
- [[Security Model](https://claude.ai/chat/Security-Model)](Security-Model) — Threat model and formal verification details

---

*RWA Tokens Smart Contract Reference · V10.0 · May 2026 · Groovy Company, Inc.*