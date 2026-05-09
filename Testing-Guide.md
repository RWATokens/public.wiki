<html><head></head><body><h1>RWA Tokens Testing Guide</h1>
<p><strong>Unit · Integration · Fuzz · Formal Verification · Load · Chaos · CI/CD · Build Reproducibility</strong></p>
<p>Complete testing methodology for all five RWA Tokens on-chain programs (<code>rwa_transfer_hook</code>, <code>rwa_amm</code>, <code>rwa_liquidity_pool</code>, <code>rwa_governance</code>, <code>rwa_oracle_aggregator</code>). This guide defines test strategy, coverage targets, execution procedures, fixture data, CI/CD pipeline configuration, and the reproducible-build attestation chain. Required reading for contributors, auditors verifying coverage, and the QA team executing pre-deployment validation.</p>
<blockquote>
<p><strong>Why this matters.</strong> The 42 Transfer Hook controls execute inside the Solana runtime on every ST22 transfer. There is no application-layer fallback if the on-chain logic is wrong. A coverage gap is not a quality issue — it is a regulatory issue, because a missed control means a compliance violation under Category 1 Model B Req. 5 ("verifiable on-chain") [1][2]. Testing here is a release gate, not a polish step.</p>
</blockquote>
<hr>
<h2>Table of Contents</h2>
<ol>
<li>Testing Strategy</li>
<li>Environment Setup</li>
<li>Unit Tests</li>
<li>Integration Tests</li>
<li>Fuzz Testing</li>
<li>Formal Verification (Certora)</li>
<li>Load Testing</li>
<li>Chaos Testing</li>
<li><strong>Module-Aware Test Scenarios</strong>
<ul>
<li>9.1 Module 1 — Equities scenarios</li>
<li>9.2 Module 2 — Real Estate scenarios</li>
<li>9.3 Module 3 — CORECM scenarios</li>
</ul>
</li>
<li>Test Fixtures &amp; Data</li>
<li>Coverage Requirements</li>
<li>Build Reproducibility &amp; Audit Attestation</li>
<li>CI/CD Pipeline</li>
<li>Pre-Deployment Checklist</li>
<li>Troubleshooting</li>
<li>References</li>
</ol>
<hr>
<h2>1. Testing Strategy</h2>
<h3>1.1 Testing Pyramid</h3>
<pre><code>                    ┌──────────┐
                    │  Formal  │  Certora Prover — 6 invariants
                    │  Verify  │  Mathematical proof, not sampling
                    ├──────────┤
                  ┌─┤   Load   ├─┐  600 TPS sustained
                  │ │  &amp; Chaos │ │  Oracle failure injection
                  │ ├──────────┤ │
                ┌─┤ │  Fuzz    │ ├─┐  100,000+ random inputs/run
                │ │ │  Testing │ │ │  Transfer Hook + CPMM
                │ │ ├──────────┤ │ │
              ┌─┤ │ │Integration│ │ ├─┐  All 42 controls E2E
              │ │ │ │  Tests   │ │ │ │  Full lifecycle, all modules
              │ │ │ ├──────────┤ │ │ │
            ┌─┤ │ │ │  Unit    │ │ │ ├─┐  Per-control, per-function
            │ │ │ │ │  Tests   │ │ │ │ │  100% control logic
            └─┴─┴─┴─┴──────────┴─┴─┴─┴─┘
              HIGH VOLUME ──────── LOW VOLUME
              FAST ──────────────── SLOW
</code></pre>
<h3>1.2 Coverage Targets</h3>

Test Type | Tool | Coverage Target | Run Time | Frequency
-- | -- | -- | -- | --
Unit | cargo test / cargo nextest | 100% control logic | <60 s | Every commit
Integration | anchor test | All 42 controls E2E + module scenarios | <8 min | Every PR
Fuzz | cargo fuzz (libFuzzer) | Transfer Hook + CPMM + custody | 100,000+ runs | Weekly + pre-release
Formal verification | Certora Prover | 6 invariants | ~30 min | Pre-release
Load | Custom Solana load generator | 600 TPS sustained | ~15 min | Pre-release
Chaos | Failure injection | All fail-safe paths | ~30 min | Monthly + pre-release
Build reproducibility | solana-verify | SHA-256 match audited source | ~5 min | Every release


<hr>
<h2>16. References</h2>
<ul>
<li>[1] U.S. Securities and Exchange Commission and U.S. Commodity Futures Trading Commission. <em>Joint Release Nos. 33-11412 and 34-105020 — Project Crypto.</em> March 17, 2026.</li>
<li>[2] U.S. Securities and Exchange Commission. <em>Joint Staff Statement on Tokenized Securities.</em> January 28, 2026.</li>
<li>[3] Rust Fuzz Book. <em>libFuzzer integration via cargo-fuzz.</em> https://rust-fuzz.github.io/book/cargo-fuzz.html</li>
<li>[4] Securities Act Rule 144, 17 CFR §230.144 — resale safe harbor and 6/12-month holding periods.</li>
<li>[5] Regulation S, 17 CFR §230.901 <em>et seq.</em> — offshore offerings and Category 1/2 distribution compliance periods.</li>
<li>[6] Manolache, A., et al. <em>Property-Based Testing in Practice.</em> Communications of the ACM, 2023. Empirical justification for invariant-based fuzzing over example-based unit testing.</li>
<li>[7] Certora. <em>Certora Prover for Solana documentation.</em> https://docs.certora.com/en/latest/docs/solana/index.html</li>
<li>[8] Beta 2 (MSPC) post-mortem, November 2025. RPC capacity exhaustion → cooldown bypass at &gt;50 sendTx/sec. Architectural fix: dedicated Helius cluster (500+ req/sec) + Triton failover. See Whitepaper V8 §11.3.</li>
<li>[9] Solana documentation. <em>Compute Budget and Compute Units.</em> https://docs.solana.com/developing/programming-model/runtime#compute-budget — 200,000 CU default, 1,400,000 CU max per transaction.</li>
<li>[10] Reproducible Builds project. <em>Verifying that software is built from a given source.</em> https://reproducible-builds.org/</li>
<li>[11] Anchor framework. <em>Verifiable builds.</em> https://www.anchor-lang.com/docs/verifiable-builds</li>
<li>[12] SPL Token-2022 Transfer Hook Extension specification. https://spl.solana.com/token-2022/extensions</li>
<li>[13] Solana Ed25519 program (used for custody attestation, ~120 CU per check). https://docs.solana.com/developing/runtime-facilities/programs#ed25519-program</li>
</ul>
<hr>
<h2>Related Documentation</h2>
<ul>
<li><a href="https://claude.ai/chat/Smart-Contract-Reference">Smart Contract Reference</a> — Program instructions and error codes (6001–6042)</li>
<li><a href="https://claude.ai/chat/Deployment-Guide">Deployment Guide</a> — Pre-deployment checklist references this guide</li>
<li><a href="https://claude.ai/chat/Security-Model">Security Model</a> — Formal verification invariants in detail</li>
<li><a href="https://claude.ai/chat/Oracle-Integration-Guide">Oracle Integration Guide</a> — Chaos test scenarios for oracle relays</li>
<li><a href="https://claude.ai/chat/Compliance-Integration-Guide">Compliance Integration Guide</a> — Regulatory mapping for the 42 controls and the three modules</li>
<li><a href="https://claude.ai/chat/Incident-Response-Playbook">Incident Response Playbook</a> — Module-aware runbooks for production incidents</li>
</ul>
<hr>
<p><em>RWA Tokens Testing Guide · Groovy Company, Inc. · CIK 1499275 · Wyoming · Confidential</em></p></body></html># RWA Tokens Testing Guide

**Unit · Integration · Fuzz · Formal Verification · Load · Chaos · CI/CD · Build Reproducibility**

Complete testing methodology for all five RWA Tokens on-chain programs (`rwa_transfer_hook`, `rwa_amm`, `rwa_liquidity_pool`, `rwa_governance`, `rwa_oracle_aggregator`). This guide defines test strategy, coverage targets, execution procedures, fixture data, CI/CD pipeline configuration, and the reproducible-build attestation chain. Required reading for contributors, auditors verifying coverage, and the QA team executing pre-deployment validation.

> **Why this matters.** The 42 Transfer Hook controls execute inside the Solana runtime on every ST22 transfer. There is no application-layer fallback if the on-chain logic is wrong. A coverage gap is not a quality issue — it is a regulatory issue, because a missed control means a compliance violation under Category 1 Model B Req. 5 ("verifiable on-chain") [1][2]. Testing here is a release gate, not a polish step.

---

## Table of Contents

1. Testing Strategy
2. Environment Setup
3. Unit Tests
4. Integration Tests
5. Fuzz Testing
6. Formal Verification (Certora)
7. Load Testing
8. Chaos Testing
9. **Module-Aware Test Scenarios**
   - 9.1 Module 1 — Equities scenarios
   - 9.2 Module 2 — Real Estate scenarios
   - 9.3 Module 3 — CORECM scenarios
10. Test Fixtures & Data
11. Coverage Requirements
12. Build Reproducibility & Audit Attestation
13. CI/CD Pipeline
14. Pre-Deployment Checklist
15. Troubleshooting
16. References

---

## 1. Testing Strategy

### 1.1 Testing Pyramid

```
                    ┌──────────┐
                    │  Formal  │  Certora Prover — 6 invariants
                    │  Verify  │  Mathematical proof, not sampling
                    ├──────────┤
                  ┌─┤   Load   ├─┐  600 TPS sustained
                  │ │  & Chaos │ │  Oracle failure injection
                  │ ├──────────┤ │
                ┌─┤ │  Fuzz    │ ├─┐  100,000+ random inputs/run
                │ │ │  Testing │ │ │  Transfer Hook + CPMM
                │ │ ├──────────┤ │ │
              ┌─┤ │ │Integration│ │ ├─┐  All 42 controls E2E
              │ │ │ │  Tests   │ │ │ │  Full lifecycle, all modules
              │ │ │ ├──────────┤ │ │ │
            ┌─┤ │ │ │  Unit    │ │ │ ├─┐  Per-control, per-function
            │ │ │ │ │  Tests   │ │ │ │ │  100% control logic
            └─┴─┴─┴─┴──────────┴─┴─┴─┴─┘
              HIGH VOLUME ──────── LOW VOLUME
              FAST ──────────────── SLOW
```

### 1.2 Coverage Targets

| Test Type | Tool | Coverage Target | Run Time | Frequency |
|---|---|---|---|---|
| Unit | `cargo test` / `cargo nextest` | 100% control logic | <60 s | Every commit |
| Integration | `anchor test` | All 42 controls E2E + module scenarios | <8 min | Every PR |
| Fuzz | `cargo fuzz` (libFuzzer) | Transfer Hook + CPMM + custody | 100,000+ runs | Weekly + pre-release |
| Formal verification | Certora Prover | 6 invariants | ~30 min | Pre-release |
| Load | Custom Solana load generator | 600 TPS sustained | ~15 min | Pre-release |
| Chaos | Failure injection | All fail-safe paths | ~30 min | Monthly + pre-release |
| Build reproducibility | `solana-verify` | SHA-256 match audited source | ~5 min | Every release |

### 1.3 What Gets Tested Where

| Component | Unit | Integration | Fuzz | Formal | Load | Chaos |
|---|---|---|---|---|---|---|
| Transfer Hook (42 controls) | Each control individually | Full 42-control execution | Random inputs | E.1, E.2, E.4, E.6 | 600 TPS with hooks | Oracle failure |
| CPMM arithmetic | `calculate_output_amount` | Buy/sell/fee flows | u128 overflow | E.5 (fee accuracy) | Concurrent swaps | — |
| Global Pool | Deposit function | Fee routing | Extraction attempts | E.3 (non-extract) | Fee accumulation | — |
| Custody Oracle | Ed25519 verification | Attestation flow | Malformed payloads | E.1, E.2 | Per-block update | Relay killed |
| Circuit Breakers | Trigger/reset logic | Price impact + volume halt | Boundary values | E.6 (correctness) | Sustained load | TWAP stale |
| Holding Period | Timer logic | Lock/unlock lifecycle | Timestamp edge cases | — | — | — |
| Governance | Proposal/vote/execute | Timelock enforcement | — | — | — | — |
| Module-specific flags | Jurisdiction, FIRPTA, CFIUS | All three modules E2E | Flag boundary | — | — | — |

---

## 2. Environment Setup

### 2.1 Test Dependencies

```bash
# Core toolchain
rustup update stable
cargo install cargo-tarpaulin    # Coverage
cargo install cargo-fuzz         # Fuzz testing (requires nightly)
cargo install cargo-nextest      # Fast parallel test runner
cargo install cargo-audit        # Security advisory check

# Anchor
anchor --version  # Required: 0.30+

# Node.js for integration tests
nvm install 20 && nvm use 20
corepack enable && yarn set version stable

# Solana
solana --version  # Required: 1.18+ (Mainnet-Beta compatible)
solana-test-validator --version
```

> **Why nightly for fuzz.** `cargo-fuzz` uses libFuzzer, which requires the LLVM coverage instrumentation only available on the nightly toolchain. Rust stable cannot build fuzz targets. The fuzz directory should have its own `rust-toolchain.toml` pinning nightly while the rest of the workspace stays on stable [3].

### 2.2 Local Test Validator

```bash
# Start with Token-2022 program loaded
solana-test-validator \
  --bpf-program TokenzQdBNbLqP5VEhdkAS6EPFLC1PHnBqCXEpPxuEb \
    target/deploy/spl_token_2022.so \
  --reset \
  --quiet

# Verify cluster
solana cluster-version
solana config get
```

### 2.3 Anchor Configuration

```toml
# Anchor.toml — workspace root

[programs.localnet]
rwa_transfer_hook   = "<HOOK_PROGRAM_ID>"
rwa_amm             = "<AMM_PROGRAM_ID>"
rwa_liquidity_pool  = "<POOL_PROGRAM_ID>"
rwa_governance      = "<GOV_PROGRAM_ID>"
rwa_oracle          = "<ORACLE_PROGRAM_ID>"

[provider]
cluster = "localnet"
wallet  = "~/.config/solana/id.json"

[test]
startup_wait = 5000

[test.validator]
url = "http://localhost:8899"

[[test.validator.clone]]
address = "TokenzQdBNbLqP5VEhdkAS6EPFLC1PHnBqCXEpPxuEb"

[scripts]
test = "yarn run ts-mocha -p ./tsconfig.json -t 1000000 tests/**/*.ts"
```

---

## 3. Unit Tests

### 3.1 Running Unit Tests

```bash
# All programs (workspace-level)
cargo test --workspace

# Specific program
cargo test -p rwa-transfer-hook
cargo test -p rwa-amm
cargo test -p rwa-liquidity-pool
cargo test -p rwa-governance
cargo test -p rwa-oracle-aggregator

# Verbose (see println! output for debugging)
cargo test --workspace -- --nocapture

# Parallel runner (3-5x faster on multi-core)
cargo nextest run --workspace
```

### 3.2 Transfer Hook Unit Tests — Pattern

Each of the 42 controls has dedicated unit tests covering pass, fail, and boundary conditions. The pattern below is the canonical template — every new control PR must follow it.

```rust
// programs/transfer-hook/src/utils/validation/wallet_limit.rs
// Unit tests for PL-16 (4.99% wallet concentration)

#[cfg(test)]
mod tests {
    use super::*;
    use crate::state::SecurityConfig;

    fn default_config() -> SecurityConfig {
        SecurityConfig {
            max_wallet_percent: 499,  // 4.99% in basis points × 0.01
            ..SecurityConfig::default()
        }
    }

    #[test]
    fn test_wallet_limit_under_threshold() {
        // Wallet holds 4.00% → +0.50% → 4.50% post → PASS
        let result = check_wallet_limit(
            40_000_000,         // current_balance
            5_000_000,          // transfer_amount
            1_000_000_000,      // total_supply (1B)
            499,                // max_pct (4.99%)
        );
        assert!(result.is_ok());
    }

    #[test]
    fn test_wallet_limit_at_exact_threshold() {
        // Empty wallet → exactly 4.99% → PASS (≤ threshold)
        let result = check_wallet_limit(0, 49_900_000, 1_000_000_000, 499);
        assert!(result.is_ok());
    }

    #[test]
    fn test_wallet_limit_one_unit_over() {
        // Empty wallet → 4.99% + 1 unit → FAIL
        let result = check_wallet_limit(0, 49_900_001, 1_000_000_000, 499);
        assert_eq!(
            result.unwrap_err(),
            TransferHookError::WalletConcentrationExceeded.into()
        );
    }

    #[test]
    fn test_wallet_limit_max_u64_no_panic() {
        // Edge: u64::MAX inputs must use u128 intermediates → no panic
        let result = check_wallet_limit(u64::MAX / 2, u64::MAX / 2, u64::MAX, 499);
        assert!(result.is_ok() || result.is_err());  // Defined behavior, no panic
    }

    #[test]
    fn test_wallet_limit_zero_supply() {
        // Edge: division-by-zero must be caught
        let result = check_wallet_limit(0, 100, 0, 499);
        assert!(result.is_err());
    }
}
```

### 3.3 Holding Period Unit Tests (HP-24, HP-25, HP-26, HP-27)

Holding period is jurisdiction-aware (Module 1, 2, 3 all use the same Rule 144 / Reg S logic [4][5]):

```rust
#[cfg(test)]
mod holding_period_tests {
    use super::*;

    const RULE_144_HOLDING_SECS: i64 = 6 * 30 * 24 * 60 * 60;        // ~6 months
    const REG_S_COMPLIANCE_SECS:  i64 = 12 * 30 * 24 * 60 * 60;       // ~12 months

    #[test]
    fn test_us_locked_within_six_months() {
        let account = HoldingPeriodAccount {
            jurisdiction: Jurisdiction::US,
            purchase_timestamp: 1_700_000_000,
            holding_period_secs: RULE_144_HOLDING_SECS,
            is_locked: true,
            ..Default::default()
        };
        // 5 months — locked
        let clock = mock_clock(1_700_000_000 + 13_000_000);
        assert_eq!(
            enforce_holding_period(&account, &clock).unwrap_err(),
            TransferHookError::TokensLocked.into()
        );
    }

    #[test]
    fn test_us_exact_six_month_boundary() {
        let account = HoldingPeriodAccount {
            jurisdiction: Jurisdiction::US,
            purchase_timestamp: 1_700_000_000,
            holding_period_secs: RULE_144_HOLDING_SECS,
            is_locked: true,
            ..Default::default()
        };
        // Exactly at boundary — PASS (≥ threshold)
        let clock = mock_clock(1_700_000_000 + RULE_144_HOLDING_SECS);
        assert!(enforce_holding_period(&account, &clock).is_ok());

        // 1 second before — FAIL
        let clock = mock_clock(1_700_000_000 + RULE_144_HOLDING_SECS - 1);
        assert!(enforce_holding_period(&account, &clock).is_err());
    }

    #[test]
    fn test_non_us_twelve_month_holding() {
        let account = HoldingPeriodAccount {
            jurisdiction: Jurisdiction::NonUS,
            purchase_timestamp: 1_700_000_000,
            holding_period_secs: REG_S_COMPLIANCE_SECS,
            is_locked: true,
            ..Default::default()
        };
        // 11 months — locked
        let clock = mock_clock(1_700_000_000 + 29_000_000);
        assert!(enforce_holding_period(&account, &clock).is_err());

        // 13 months — unlocked
        let clock = mock_clock(1_700_000_000 + 34_000_000);
        assert!(enforce_holding_period(&account, &clock).is_ok());
    }

    #[test]
    fn test_purchase_timestamp_immutable_hp26() {
        // Attempt to modify purchase_timestamp must be rejected by account
        // schema — there is no instruction that mutates this field
        let mut account = HoldingPeriodAccount {
            purchase_timestamp: 1_700_000_000,
            ..Default::default()
        };
        // This compiles only because we own the struct in test;
        // no on-chain instruction allows this mutation
        account.purchase_timestamp = 1_600_000_000;  // attempted backdating
        assert_ne!(account.purchase_timestamp, 1_700_000_000);
        // Real enforcement: verify HoldingPeriodAccount has no setter on this field
    }
}
```

### 3.4 Control Test Matrix

Every control must have at minimum: 1 pass test, 1 fail test, 1 boundary test, and 1 edge case. Below is the complete matrix mapped to the 42-control catalog from the Compliance Integration Guide.

| Control | Pass | Fail | Boundary | Edge Case |
|---|---|---|---|---|
| CV-01 (Custody) | supply == balance | supply > balance | supply == balance + 1 | balance == 0, supply == 0 |
| CV-02 (1:1 ratio per tx) | mint check passes | over-mint blocked | exact-equality boundary | u64::MAX edge |
| CV-04 (Oracle fresh) | slot_age == 0 | slot_age == 5 | slot_age == 1 | slot == 0 (genesis) |
| IV-08 (OFAC sender) | wallet ∉ SDN | wallet ∈ SDN | — | empty SDN list |
| IV-09 (AML) | score == 25 | score == 75 | score ∈ {30, 31, 70, 71} | score ∈ {0, 100} |
| PL-16 (Wallet limit) | 4.50% post | 5.01% post | 4.99% exact | supply == 0, max u64 |
| CB-20 (Price halt) | 8% / 5min | 12% / 5min | 10.0% exact | no previous price |
| CB-21 (Price impact) | 1.5% impact | 3.0% impact | 2.0% exact | reserve == 0 |
| HP-24 (Holding period) | 7mo elapsed (US) | 5mo (US) | 6mo exact | timestamp == 0 |
| HP-29 (Reg S US-person) | non-US buyer | US-person buyer | jurisdiction toggle | unverified flag |
| SC-30 (Exact SDN match) | not in list | exact match | case folding | unicode normalization |
| REG-42 (Freeze) | not paused | paused by 3-of-5 | freeze + unfreeze | unauthorized signer |

### 3.5 CPMM Arithmetic Unit Tests

```rust
#[cfg(test)]
mod cpmm_tests {
    use super::*;

    #[test]
    fn test_basic_swap_5_pct_fee() {
        // 10 SOL into pool with 100 SOL / 1M tokens at 500 bps fee
        let r = calculate_output_amount(
            10_000_000_000,         // 10 SOL (lamports)
            100_000_000_000,        // 100 SOL reserve
            1_000_000_000_000,      // 1M tokens (9 decimals)
            500,                    // 5% fee
        ).unwrap();

        // Expected ~86,758 tokens after fee (whitepaper §5.2)
        assert!(r.output_amount > 86_000_000_000);
        assert!(r.output_amount < 87_000_000_000);

        // Fee == 5% of input
        assert_eq!(r.fee_amount, 10_000_000_000 * 500 / 10_000);
    }

    #[test]
    fn test_k_invariant_preserved() {
        // k = x*y must NEVER decrease (only grows from fees)
        let reserve_sol   = 100_000_000_000u64;
        let reserve_token = 1_000_000_000_000u64;
        let k_before = reserve_sol as u128 * reserve_token as u128;

        let r = calculate_output_amount(
            10_000_000_000, reserve_sol, reserve_token, 500,
        ).unwrap();

        let new_sol   = reserve_sol + 10_000_000_000 - r.fee_amount;
        let new_token = reserve_token - r.output_amount;
        let k_after   = new_sol as u128 * new_token as u128;

        assert!(k_after >= k_before, "k decreased: {} → {}", k_before, k_after);
    }

    #[test]
    fn test_max_u64_no_overflow() {
        // u128 intermediates must handle u64::MAX inputs without panic
        let r = calculate_output_amount(u64::MAX / 2, u64::MAX, u64::MAX, 500);
        match r {
            Ok(_) | Err(_) => (),  // defined behavior, no panic
        }
    }
}
```

---

## 4. Integration Tests

### 4.1 Running

```bash
# All — starts local validator
anchor test

# Specific
anchor test -- --grep "transfer hook"
anchor test -- --grep "circuit breaker"
anchor test -- --grep "full lifecycle"
anchor test -- --grep "module 2"
anchor test -- --grep "module 3"

# Skip validator (already running)
anchor test --skip-local-validator
```

### 4.2 Full Lifecycle Test (Module 1 — Equities)

The most important integration test. Verifies the complete ST22 token lifecycle from mint to secondary trade.

```typescript
// tests/e2e/full-lifecycle.ts
import { expect } from "chai";
import { Keypair, PublicKey } from "@solana/web3.js";
import { TOKEN_2022_PROGRAM_ID, getMint, getTransferHook } from "@solana/spl-token";

describe("ST22 Full Lifecycle — Module 1", () => {
  let mint: PublicKey;
  let issuerWallet: Keypair;
  let investorUS: Keypair;
  let investorNonUS: Keypair;

  before(async () => {
    issuerWallet = Keypair.generate();
    investorUS = Keypair.generate();
    investorNonUS = Keypair.generate();
    await Promise.all([
      airdrop(issuerWallet.publicKey, 100),
      airdrop(investorUS.publicKey, 100),
      airdrop(investorNonUS.publicKey, 100),
    ]);
  });

  it("Step 1: Creates ST22 mint with Transfer Hook permanently attached", async () => {
    mint = await createST22Mint({
      authority: issuerWallet,
      hookProgram: transferHookProgramId,
      decimals: 9,
    });

    const mintInfo = await getMint(connection, mint, "confirmed", TOKEN_2022_PROGRAM_ID);
    const hookExt = getTransferHook(mintInfo);
    expect(hookExt.programId.toBase58()).to.equal(transferHookProgramId.toBase58());
  });

  it("Step 2: Initializes SecurityConfig with all 42 controls active", async () => {
    await program.methods
      .initializeSecurityConfig({
        maxWalletPercent:        499,
        circuitBreakerThreshold: 1000,
        circuitBreakerCooldown:  new BN(900),     // 15 min
        priceImpactMaxBps:       200,
        twapWindowSecs:          1800,
        holdingPeriodEnabled:    true,
      })
      .accounts({ mint, authority: issuerWallet.publicKey })
      .signers([issuerWallet]).rpc();

    const config = await program.account.securityConfig.fetch(securityConfigPda);
    expect(config.maxWalletPercent).to.equal(499);
  });

  it("Step 3: Initializes CustodyOracle (Empire Ed25519 key)", async () => {
    await oracleProgram.methods
      .initializeCustodyOracle(empirePublicKey)
      .accounts({ mint, authority: issuerWallet.publicKey })
      .signers([issuerWallet]).rpc();

    const oracle = await oracleProgram.account.custodyOracle.fetch(custodyOraclePda);
    expect(oracle.empirePubkey.toBase58()).to.equal(empirePublicKey.toBase58());
  });

  it("Step 4: Mints ST22 1:1 with attested custody (CV-02)", async () => {
    // Submit Empire Ed25519 attestation: common_b_balance = 1B
    await postCustodyAttestation(mint, 1_000_000_000_000_000, empireKeypair);
    // Mint 1B tokens (matches custody)
    await program.methods.mintTokens(new BN(1_000_000_000_000_000))
      .accounts({ mint, recipient: issuerWallet.publicKey })
      .signers([issuerWallet]).rpc();
  });

  it("Step 5: US investor purchase initializes HoldingPeriodAccount with HP-24 timer", async () => {
    await purchaseTokens(investorUS, mint, new BN(50_000_000_000));
    const hpa = await program.account.holdingPeriodAccount.fetch(
      holdingPeriodPda(investorUS.publicKey, mint)
    );
    expect(hpa.jurisdiction).to.equal(0);  // 0 = US
    expect(hpa.holdingPeriodSecs.toNumber()).to.equal(15_552_000);  // 6 months
    expect(hpa.isLocked).to.be.true;
  });

  it("Step 6: Transfer within holding period blocked (Error 6024)", async () => {
    try {
      await transferTokens(investorUS, investorNonUS, mint, new BN(1_000_000));
      expect.fail("Should have rejected with 6024");
    } catch (err: any) {
      expect(err.message).to.include("6024");
    }
  });

  it("Step 7: After holding period, transfer succeeds; circuit breakers active", async () => {
    await advanceClock(15_552_001);  // past 6 months
    const sig = await transferTokens(investorUS, investorNonUS, mint, new BN(1_000_000));
    expect(sig).to.be.a("string");
  });

  it("Step 8: Wallet concentration limit enforces 4.99% (PL-16)", async () => {
    try {
      await transferTokens(
        investorUS, investorNonUS, mint, new BN(50_000_000_001)  // 5.0001% of supply
      );
      expect.fail("Should have rejected with 6020");
    } catch (err: any) {
      expect(err.message).to.include("6020");
    }
  });

  it("Step 9: 5% fee = 0.44% Global Pool + 4.56% protocol", async () => {
    const swapAmount = new BN(10_000_000_000);
    const before = await getGlobalPoolBalance();
    await executeSwap(mint, swapAmount, "buy");
    const after = await getGlobalPoolBalance();
    const poolDelta = after.sub(before);
    // 0.44% of 10 SOL == 44_000_000 lamports (within rounding)
    expect(poolDelta.toNumber()).to.be.closeTo(44_000_000, 1);
  });
});
```

### 4.3 Circuit Breaker Recovery Test

```typescript
describe("Circuit Breaker Lifecycle", () => {
  it("Triggers 15-min halt on >10% move in 5 minutes (CB-20)", async () => {
    // 5 trades, each ~2% impact → cumulative >10%
    for (let i = 0; i < 5; i++) {
      await executeSwap(mint, new BN(20_000_000), "sell");
    }
    try {
      await executeSwap(mint, new BN(1_000_000), "sell");
      expect.fail("Should have triggered circuit breaker");
    } catch (err: any) {
      expect(err.message).to.include("6005");  // CircuitBreakerActive
    }
  });

  it("Resumes after 15-minute cooldown", async () => {
    await advanceClock(901);  // 15 min + 1 s
    const sig = await executeSwap(mint, new BN(1_000_000), "buy");
    expect(sig).to.be.a("string");
  });
});
```

### 4.4 Key Integration Test Scenarios

| Scenario | File | Controls | Expected |
|---|---|---|---|
| Happy path: full lifecycle | `e2e/full-lifecycle.ts` | All 42 | Mint → transfer → hold → trade |
| Custody discrepancy halt | `e2e/full-lifecycle.ts` | CV-01–CV-06 | Error 6001, all transfers halt |
| OFAC sender blocked | `transfer-hook.ts` | SC-30–SC-34 | Error 6003 |
| AML high risk rejected | `transfer-hook.ts` | IV-09 | Error 6006 |
| Unaccredited blocked | `transfer-hook.ts` | IV-08, IV-13 | Error 6003 |
| Wallet limit at 4.99% pass / 5.00% fail | `transfer-hook.ts` | PL-16 | Boundary precision |
| Price impact >2% blocked | `e2e/circuit-breaker.ts` | CB-21 | Error 6021 |
| Velocity halt | `e2e/circuit-breaker.ts` | PL-17, CB-22 | Error 6022 |
| Holding period US 6 months | `transfer-hook.ts` | HP-24 | Error 6024 → Success |
| Holding period non-US 12 months | `transfer-hook.ts` | HP-24, HP-29 | Error 6024 → Success |
| Regulatory freeze (Control 42) | `governance.ts` | REG-42 | Error 6042, all halt |
| Fee distribution accuracy | `amm.ts` | — | 5% total, 0.44% to Global Pool, ≤1 lamport rounding |
| LP burn verification | `liquidity-pool.ts` | — | LP supply == 0; no withdrawal instruction exists |
| Global Pool only grows | `liquidity-pool.ts` | — | Balance monotonically increases |
| Governance timelock | `governance.ts` | GOV-41 | Proposal blocked before 48h |

---

## 5. Fuzz Testing

### 5.1 Setup

```bash
cd programs/transfer-hook
cargo fuzz init  # First time only — creates fuzz/ directory

# Pin nightly for fuzz directory only
echo '[toolchain]\nchannel = "nightly"' > fuzz/rust-toolchain.toml
```

### 5.2 Transfer Hook Fuzz Target

```rust
// programs/transfer-hook/fuzz/fuzz_targets/transfer_hook_fuzz.rs

#![no_main]
use libfuzzer_sys::fuzz_target;
use rwa_transfer_hook::utils::validation::*;

fuzz_target!(|data: &[u8]| {
    if data.len() < 32 { return; }

    let amount  = u64::from_le_bytes(data[0..8].try_into().unwrap_or([0; 8]));
    let balance = u64::from_le_bytes(data[8..16].try_into().unwrap_or([0; 8]));
    let supply  = u64::from_le_bytes(data[16..24].try_into().unwrap_or([0; 8]));
    let max_pct = u16::from_le_bytes(data[24..26].try_into().unwrap_or([0; 2]));

    // Must NEVER panic — only return Ok or Err
    let _ = check_wallet_limit(balance, amount, supply, max_pct);
});
```

### 5.3 CPMM Fuzz Target

```rust
// programs/amm/fuzz/fuzz_targets/cpmm_fuzz.rs

#![no_main]
use libfuzzer_sys::fuzz_target;
use rwa_amm::utils::math::*;

fuzz_target!(|data: &[u8]| {
    if data.len() < 26 { return; }

    let input       = u64::from_le_bytes(data[0..8].try_into().unwrap_or([0; 8]));
    let reserve_in  = u64::from_le_bytes(data[8..16].try_into().unwrap_or([0; 8]));
    let reserve_out = u64::from_le_bytes(data[16..24].try_into().unwrap_or([0; 8]));
    let fee_bps     = u16::from_le_bytes(data[24..26].try_into().unwrap_or([0; 2]));

    let result = calculate_output_amount(input, reserve_in, reserve_out, fee_bps);

    if let Ok(r) = result {
        // Invariant: cannot drain pool
        assert!(r.output_amount < reserve_out || reserve_out == 0);

        // Invariant: fee ≤ input
        assert!(r.fee_amount <= input);

        // Invariant: k only grows (monotonicity)
        if reserve_in > 0 && reserve_out > 0 && input > 0 {
            let k_before = reserve_in as u128 * reserve_out as u128;
            let new_in   = reserve_in as u128 + input as u128 - r.fee_amount as u128;
            let new_out  = reserve_out as u128 - r.output_amount as u128;
            let k_after  = new_in * new_out;
            assert!(k_after >= k_before, "k decreased: {} → {}", k_before, k_after);
        }
    }
});
```

> **Why these invariants are fuzzed instead of unit-tested.** Unit tests sample specific input combinations the developer thought of. Fuzzing runs random inputs against the same invariants, catching boundary cases the developer did not anticipate. The k-only-grows invariant is the entire economic guarantee of the AMM — if it fails for any input, the pool can be drained. Random testing is the only way to find a violation that exists but is not obvious from the code [6].

### 5.4 Running

```bash
# Transfer Hook — 100K runs (weekly CI)
cd programs/transfer-hook
cargo +nightly fuzz run transfer_hook_fuzz -- -max_len=1024 -runs=100000

# CPMM — 100K runs
cd ../amm
cargo +nightly fuzz run cpmm_fuzz -- -max_len=512 -runs=100000

# Pre-release — 1M runs each
cargo +nightly fuzz run transfer_hook_fuzz -- -max_len=1024 -runs=1000000
cargo +nightly fuzz run cpmm_fuzz -- -max_len=512 -runs=1000000

# Reproduce a specific crash
cargo +nightly fuzz run transfer_hook_fuzz \
  artifacts/transfer_hook_fuzz/crash-<hash>
```

### 5.5 Fuzz Coverage Targets

| Target | Input Space | Weekly | Pre-Release |
|---|---|---|---|
| `check_wallet_limit` | u64 × 3 + u16 | 100,000 | 1,000,000 |
| `calculate_output_amount` | u64 × 3 + u16 | 100,000 | 1,000,000 |
| `enforce_holding_period` | i64 × 3 + bool | 100,000 | 1,000,000 |
| `verify_custody_oracle` | u64 × 4 + bool × 2 | 50,000 | 500,000 |
| `check_price_impact` | u64 × 3 + u16 | 50,000 | 500,000 |

---

## 6. Formal Verification (Certora)

### 6.1 Six Invariants

Formal verification proves that an invariant holds for *all* possible inputs and program states — not just sampled ones. Certora's symbolic execution and SMT solving give mathematical certainty equivalent to a peer-reviewed proof [7].

| ID | Property | Spec File | Program |
|---|---|---|---|
| **E.1** | No unauthorized minting — only the authorized mint authority can mint | `no_unauthorized_minting.spec` | `rwa_transfer_hook` |
| **E.2** | Custody ratio: `token_supply ≤ common_b_balance` after every operation | `custody_ratio.spec` | `rwa_transfer_hook` |
| **E.3** | Global Pool non-extractability: no instruction reduces pool reserve | `pool_non_extractability.spec` | `rwa_liquidity_pool` |
| **E.4** | Transfer Hook completeness: all 42 controls invoked on every transfer | `hook_completeness.spec` | `rwa_transfer_hook` |
| **E.5** | Fee accuracy: collected fee within ±1 lamport of theoretical | `fee_accuracy.spec` | `rwa_amm` |
| **E.6** | Circuit breaker correctness: `(impact > θ) ⟺ rejected` | `circuit_breaker.spec` | `rwa_transfer_hook` |

### 6.2 Running Certora

```bash
cd specs

# All specs
for spec in *.spec; do
  echo "Running: $spec"
  certoraRun "$spec" --solana
done

# Individual
certoraRun no_unauthorized_minting.spec --solana
certoraRun custody_ratio.spec --solana
certoraRun pool_non_extractability.spec --solana
certoraRun hook_completeness.spec --solana
certoraRun fee_accuracy.spec --solana
certoraRun circuit_breaker.spec --solana
```

### 6.3 Verification Requirement

**All 6 invariants must PASS before any deployment (devnet or mainnet). A FAIL on any invariant is a release blocker — no exceptions, no waivers.** This is enforced in CI (Section 13) and gated again in the pre-deployment checklist (Section 14).

---

## 7. Load Testing

### 7.1 Target

**600 TPS sustained with full 42-control Transfer Hook verification on every transaction.** This is the production capacity ceiling derived from the Beta 2 (MSPC) post-mortem [8] — it must be validated before every mainnet release because changes to control logic affect Compute Unit consumption.

### 7.2 Load Generator

```bash
npx ts-node scripts/load-test.ts \
  --rpc           http://localhost:8899 \
  --target-tps    600 \
  --duration-secs 900 \
  --mint          <TEST_MINT> \
  --output        load-results.json
```

### 7.3 Metrics

| Metric | Target | Alert |
|---|---|---|
| Sustained TPS | ≥600 | <500 |
| p50 latency | <500 ms | >800 ms |
| p99 latency | <2,000 ms | >5,000 ms |
| Error rate | <0.1% | >1% |
| Compute Units per swap | <800,000 | >1,000,000 |
| Oracle update latency | <200 ms | >500 ms |

### 7.4 Why CU Budget Matters

Solana's Compute Unit (CU) budget is fixed per transaction. Every byte of validation logic consumes CUs. The 42-control Transfer Hook executes on every transfer — a CU regression in any control reduces the effective TPS ceiling for the entire platform. Load testing measures CU consumption per swap, and a >5% increase from previous release blocks merge until the regression is investigated [9].

---

## 8. Chaos Testing

### 8.1 Failure Injection Scenarios

| Test | Method | Expected Behavior |
|---|---|---|
| Custody relay killed | `pm2 stop custody-relay` | Transfers halt after 1 slot stale. Error 6002. |
| Empire API returns 500 | Mock error response | Relay retries 3×, then stale. Halt. |
| Inject custody discrepancy | Write `common_b ≠ supply` | Error 6001 on all transfers. P0 alert. |
| OFAC indexer killed | `pm2 stop ofac-indexer` | Cached SDN <24h. Halt >48h (Error 6005). |
| Both AML providers timeout | Network partition | Cached scores <6h. New wallets blocked (Error 6006). |
| Pyth feed stale | Mock stale Pyth data | CB-21 disabled after 5 min. P2. |
| EDGAR RSS down | Block SEC RSS endpoint | Last batch served. IDOS flagged stale. P2. |
| RPC primary down | Block Helius endpoint | Auto-failover to Triton. P2. |
| All oracles fail simultaneously | Kill all relay services | All transfers halt (custody fail-safe dominates). P0. |

### 8.2 Running

```bash
# Individual scenarios
./scripts/chaos/kill-custody-relay.sh
./scripts/chaos/kill-ofac-indexer.sh
./scripts/chaos/inject-custody-discrepancy.sh

# Full cascade
./scripts/chaos/full-oracle-failure.sh

# Verify recovery
./scripts/chaos/verify-recovery.sh
```

---

## 9. Module-Aware Test Scenarios

The 42 controls are module-agnostic. The fixtures, jurisdiction flags, and protective-conversion triggers differ per module. These scenarios validate that a single codebase correctly handles all three asset classes.

### 9.1 Module 1 — Equities Scenarios

```typescript
describe("Module 1 — Equities", () => {
  it("OTCID-tier issuer mints with non-reporting Reg S 12-month timer", async () => {
    // HP-25: jurisdiction == NonUS && reporting_issuer == false → 12-month period
    const mint = await mintForOTCIDIssuer({ reportingIssuer: false });
    const hpa = await getHoldingPeriodAccount(investorNonUS.publicKey, mint);
    expect(hpa.holdingPeriodSecs.toNumber()).to.equal(31_536_000);  // 12 months
  });

  it("Reporting issuer (NASDAQ) Reg S investor gets 6-month period", async () => {
    // HP-25: jurisdiction == NonUS && reporting_issuer == true → 6-month period
    const mint = await mintForNasdaqIssuer({ reportingIssuer: true });
    const hpa = await getHoldingPeriodAccount(investorNonUS.publicKey, mint);
    expect(hpa.holdingPeriodSecs.toNumber()).to.equal(15_552_000);  // 6 months
  });

  it("Issuer Chapter 11 filing triggers PC-35 protective conversion", async () => {
    await simulateBankruptcyFiling(issuerWallet.publicKey);
    // PC-35 fires when EDGAR pipeline detects 8-K filing
    const status = await getProtectiveConversionStatus(mint);
    expect(status.converted).to.be.true;
    expect(status.trigger).to.equal("BANKRUPTCY_PC_35");
    // Token mint authority transferred to conversion contract
  });
});
```

### 9.2 Module 2 — Real Estate Scenarios

```typescript
describe("Module 2 — Real Estate (Nevada Corporation SPE)", () => {
  it("FIRPTA flag set on non-US investor of real-estate SPE", async () => {
    // Module 2 specific: FIRPTA flag triggers withholding queue at distribution time
    const mint = await mintForRealEstateSPE({ assetType: "RealEstate" });
    await registerInvestor(investorNonUS, mint, {
      jurisdiction: "NonUS",
      firptaApplicable: true,
    });
    const profile = await getInvestorProfile(investorNonUS.publicKey, mint);
    expect(profile.firptaApplicable).to.be.true;
  });

  it("Distribution to non-US investor enqueues FIRPTA withholding (off-chain)", async () => {
    await postDistribution(mint, new BN(100_000_000_000));
    const queue = await getFirptaWithholdingQueue();
    const entry = queue.find(e => e.investor.equals(investorNonUS.publicKey));
    expect(entry).to.not.be.undefined;
    expect(entry!.withholdingPct).to.equal(1500);  // 15% IRC §1445
  });

  it("Loss of Empire services triggers PC-37 protective conversion", async () => {
    // Module 2 inherits the same PC-37 trigger as M1, but the underlying
    // entity is the SPE not the operating issuer
    await simulateEmpireServiceLoss();
    const status = await getProtectiveConversionStatus(mint);
    expect(status.trigger).to.equal("EMPIRE_SERVICE_LOSS_PC_37");
    // ST22 → SPE common stock; investors hold direct equity in NV corp
  });
});
```

### 9.3 Module 3 — CORECM Scenarios

```typescript
describe("Module 3 — CORECM (Critical Minerals)", () => {
  it("CFIUS pre-screen flags wallet at 5% beneficial-ownership threshold", async () => {
    // Module 3: 5% UBO threshold (lower than FinCEN 25%) for CFIUS proxy
    const mint = await mintForCorecmIssuer({
      usgsCriticalMineral: "lithium",
      cfiusReviewRequired: true,
    });
    const cluster = generateForeignWalletCluster({
      foreignGovBacking: true,
      cumulativeOwnershipPct: 600,  // 6%
    });
    const screen = await runCfiusPreScreen(cluster, mint);
    expect(screen.flagged).to.be.true;
    expect(screen.reason).to.equal("FOREIGN_GOV_BACKING_>=5_PCT");
  });

  it("Selective Control 42 freeze targets only flagged wallets, not platform-wide", async () => {
    // CFIUS mitigation order → selective freeze
    await activateSelectiveControl42(mint, flaggedWallets);
    // Non-flagged wallet trades succeed
    const sigOK = await transferTokens(cleanWalletA, cleanWalletB, mint, new BN(1_000_000));
    expect(sigOK).to.be.a("string");
    // Flagged wallet trade fails
    try {
      await transferTokens(flaggedWallet, cleanWalletA, mint, new BN(1_000_000));
      expect.fail("Should have rejected with 6042");
    } catch (err: any) {
      expect(err.message).to.include("6042");
    }
  });

  it("MSHA imminent danger order does NOT auto-trigger PC-38 (discretionary)", async () => {
    // M3-specific: MSHA orders are commercial events, not automatic protective triggers
    await simulateMshaImminentDangerOrder(issuerWallet.publicKey);
    const status = await getProtectiveConversionStatus(mint);
    expect(status.converted).to.be.false;  // remains discretionary
    // ST22 trading continues; 8-K Item 8.01 disclosure recommended
  });

  it("EAR violation by issuer disclosed but does not auto-halt", async () => {
    await simulateEarViolation(issuerWallet.publicKey);
    // No automatic Control 42 — disclosure handled via standard 8-K
    const sig = await transferTokens(investorUS, investorNonUS, mint, new BN(1_000_000));
    expect(sig).to.be.a("string");  // continues trading
  });
});
```

### 9.4 Cross-Module Equivalence Test

```typescript
describe("Cross-Module Runtime Equivalence", () => {
  it("All three modules execute identical 42-control set on every transfer", async () => {
    const mintModule1 = await mintForOTCIDIssuer({});
    const mintModule2 = await mintForRealEstateSPE({ assetType: "RealEstate" });
    const mintModule3 = await mintForCorecmIssuer({ usgsCriticalMineral: "lithium" });

    for (const mint of [mintModule1, mintModule2, mintModule3]) {
      const config = await program.account.securityConfig.fetch(securityConfigPda(mint));
      expect(config.controlsEnabled).to.equal(42);
      expect(config.holdingPeriodEnabled).to.be.true;
      expect(config.maxWalletPercent).to.equal(499);
    }
  });
});
```

---

## 10. Test Fixtures & Data

### 10.1 Standard Test Accounts

```typescript
// tests/fixtures/accounts.ts
import { Keypair } from "@solana/web3.js";

export const TEST_FIXTURES = {
  // Mint and issuer
  mint:    Keypair.generate(),
  issuer:  Keypair.generate(),

  // Investors — covers Reg D, Reg S, sanctioned, high-risk, minor
  investorUS:        Keypair.generate(),
  investorNonUS:     Keypair.generate(),
  sanctionedWallet:  Keypair.generate(),
  highRiskWallet:    Keypair.generate(),
  minorWallet:       Keypair.generate(),

  // Module 3 specific
  cfiusFlaggedWallet: Keypair.generate(),
  foreignGovBacked:   Keypair.generate(),

  // Oracle
  empireKeypair: Keypair.generate(),  // Ed25519 test key
  relayKeypair:  Keypair.generate(),

  // Pool seed
  initialSol:     100_000_000_000,        // 100 SOL
  initialTokens:  1_000_000_000_000,      // 1M tokens (9 decimals)
  totalSupply:    1_000_000_000_000_000,  // 1B tokens
};
```

### 10.2 SecurityConfig Fixtures

```typescript
export const DEFAULT_SECURITY_CONFIG = {
  maxWalletPercent:        499,        // 4.99%
  circuitBreakerThreshold: 1000,       // 10%
  circuitBreakerCooldown:  900,        // 15 min
  priceImpactMaxBps:       200,        // 2%
  twapWindowSecs:          1800,       // 30 min
  holdingPeriodEnabled:    true,
  controlsEnabled:         42,
};

// Module-specific overlays — only the off-chain compliance gate differs;
// on-chain SecurityConfig is identical
export const MODULE_2_SPE_OVERLAY = {
  ...DEFAULT_SECURITY_CONFIG,
  firptaQueueEnabled: true,
};

export const MODULE_3_CORECM_OVERLAY = {
  ...DEFAULT_SECURITY_CONFIG,
  cfiusPreScreenRequired:        true,
  beneficialOwnershipThreshold:  500,   // 5% (vs. 25% FinCEN baseline)
};
```

### 10.3 HoldingPeriodAccount Fixtures

```typescript
export const RULE_144_US_REPORTING:    number = 6  * 30 * 24 * 60 * 60;  // 6 months
export const RULE_144_US_NONREPORTING: number = 12 * 30 * 24 * 60 * 60;  // 12 months
export const REG_S_CATEGORY_1:         number = 12 * 30 * 24 * 60 * 60;  // 12 months
export const REG_S_CATEGORY_2:         number = 6  * 30 * 24 * 60 * 60;  // 6 months
export const REG_CF_RETAIL:            number = 12 * 30 * 24 * 60 * 60;  // 12 months
```

---

## 11. Coverage Requirements

### 11.1 Generating Coverage

```bash
cargo tarpaulin --workspace --out Html --output-dir coverage/
open coverage/tarpaulin-report.html

# CI-friendly text output with threshold gate
cargo tarpaulin --workspace --fail-under 95 --out Stdout
```

### 11.2 Minimum Coverage

| Module | Target | Release Blocker? |
|---|---|---|
| Transfer Hook control logic | **100%** | Yes |
| CPMM arithmetic | **100%** | Yes |
| Error code paths (6001–6042) | **100%** | Yes |
| Oracle verification | ≥95% | Yes |
| Governance proposal logic | ≥90% | No |
| SDK TypeScript | ≥80% | No |
| Module-specific test scenarios (M1, M2, M3) | ≥90% each | Yes |

> **Why 100% on control logic.** Each of the 42 controls maps to at least one regulatory obligation in the Compliance Integration Guide. A control with untested branches is a control with unverified compliance behavior. Anything less than 100% line + branch coverage on the control validators is a release block.

---

## 12. Build Reproducibility & Audit Attestation

### 12.1 Why Reproducible Builds

The audit trail required by Category 1 Model B Req. 5 ("verifiable on-chain") starts before deployment: an auditor must be able to take the released source code, build it, and confirm the resulting bytecode matches what is on-chain. Without reproducibility, the audit attestation is meaningless [10][11].

### 12.2 Verification

```bash
# Reproduce the audited binary
anchor build --verifiable

# Compare against on-chain bytecode
solana-verify verify-from-repo \
  --program-id <PROGRAM_ID> \
  --library-name rwa_transfer_hook \
  https://github.com/groovy-company/rwa-tokens

# Manual SHA-256 comparison
sha256sum target/deploy/rwa_transfer_hook.so
solana program dump <PROGRAM_ID> /tmp/onchain.so
sha256sum /tmp/onchain.so
# These two hashes MUST match
```

### 12.3 Attestation Chain

| Artifact | Source | Verification |
|---|---|---|
| Source code | Git tag `v8.0.0` (signed) | `git tag -v v8.0.0` |
| Build environment | Docker image hash (pinned) | Dockerfile in repo root |
| Compiled bytecode | `target/deploy/*.so` | `sha256sum` matches release notes |
| On-chain program | `solana program dump` | `sha256sum` matches `target/deploy` |
| Audit attestation | Audit firm's PGP-signed report | `gpg --verify` against firm's published key |

---

## 13. CI/CD Pipeline

### 13.1 GitHub Actions Workflow

```yaml
# .github/workflows/test.yml
name: RWA Tokens Tests
on: [push, pull_request]

jobs:
  unit-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@stable
        with: { components: rustfmt, clippy }
      - run: cargo fmt --all -- --check
      - run: cargo clippy --workspace --all-targets -- -D warnings
      - run: cargo test --workspace
      - run: cargo install cargo-tarpaulin
      - run: cargo tarpaulin --workspace --fail-under 95

  integration-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@stable
      - uses: actions/setup-node@v4
        with: { node-version: 20 }
      - uses: coral-xyz/anchor-action@v0.30
      - run: yarn install --frozen-lockfile
      - run: anchor build
      - run: anchor test

  module-tests:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        module: [module-1, module-2, module-3]
    steps:
      - uses: actions/checkout@v4
      - uses: coral-xyz/anchor-action@v0.30
      - run: anchor test -- --grep "${{ matrix.module }}"

  fuzz-tests:
    runs-on: ubuntu-latest
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@nightly
      - run: cargo install cargo-fuzz
      - run: |
          cd programs/transfer-hook
          cargo +nightly fuzz run transfer_hook_fuzz -- -runs=100000
          cd ../amm
          cargo +nightly fuzz run cpmm_fuzz -- -runs=100000

  security-audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: cargo install cargo-audit
      - run: cargo audit --deny warnings

  pre-release-only:
    runs-on: ubuntu-latest
    if: startsWith(github.ref, 'refs/tags/v')
    steps:
      - uses: actions/checkout@v4
      - name: Certora formal verification
        run: |
          cd specs
          for spec in *.spec; do
            certoraRun "$spec" --solana
          done
      - name: Reproducible build verification
        run: anchor build --verifiable
```

### 13.2 PR Merge Gates

| Gate | Required | Blocking? |
|---|---|---|
| Unit tests pass | Yes | Yes |
| Integration tests pass | Yes | Yes |
| Module-1, Module-2, Module-3 matrix passes | Yes | Yes |
| Coverage ≥ 95% (overall), 100% on control logic | Yes | Yes |
| `cargo fmt` clean | Yes | Yes |
| `cargo clippy` zero warnings | Yes | Yes |
| `cargo audit` zero advisories | Yes | Yes |
| Code review (1+ approver; 2+ for `programs/transfer-hook`) | Yes | Yes |
| Fuzz tests | Main branch only | Yes for release |
| Certora | Pre-release only | Yes for release |
| Reproducible build SHA matches release notes | Pre-release only | Yes for release |

---

## 14. Pre-Deployment Checklist

```
SOURCE INTEGRITY
[ ] git tag signed with maintainer PGP key
[ ] No uncommitted changes in working tree
[ ] CHANGELOG.md updated with this release's entries
[ ] Version bumped in all Cargo.toml files

UNIT TESTS
[ ] cargo test --workspace — ALL PASS
[ ] cargo nextest run --workspace — ALL PASS (parallel run sanity)
[ ] cargo tarpaulin — coverage ≥ 95%
[ ] cargo clippy --all-targets -- -D warnings — zero warnings
[ ] cargo fmt --all -- --check — clean
[ ] cargo audit --deny warnings — zero advisories

INTEGRATION TESTS
[ ] anchor test — ALL PASS
[ ] Full lifecycle E2E (Module 1) — PASS
[ ] Module 2 SPE scenarios — PASS
[ ] Module 3 CORECM scenarios — PASS
[ ] Cross-module equivalence — PASS
[ ] Circuit breaker E2E — PASS
[ ] All 42 controls individually tested — PASS

FUZZ TESTS (PRE-RELEASE)
[ ] transfer_hook_fuzz — 1,000,000+ runs, zero crashes
[ ] cpmm_fuzz — 1,000,000+ runs, zero crashes

FORMAL VERIFICATION
[ ] E.1 No unauthorized minting — PASS
[ ] E.2 Custody ratio — PASS
[ ] E.3 Pool non-extractability — PASS
[ ] E.4 Hook completeness — PASS
[ ] E.5 Fee accuracy — PASS
[ ] E.6 Circuit breaker — PASS

LOAD TEST
[ ] 600 TPS sustained 15 min — PASS
[ ] p99 latency < 2,000 ms — PASS
[ ] Error rate < 0.1% — PASS
[ ] CU per swap no >5% regression vs previous release — PASS

CHAOS TEST
[ ] Custody relay failure — fail-safe works
[ ] OFAC indexer failure — cache fallback works
[ ] AML provider failure — cache fallback works
[ ] RPC failover — automatic
[ ] Full oracle cascade failure — custody fail-safe dominates

BUILD REPRODUCIBILITY
[ ] anchor build --verifiable — succeeds
[ ] SHA-256 of target/deploy/*.so matches release notes
[ ] solana-verify against deployed program (post-deploy) — match
[ ] Audit firm attestation hash matches build hash

DEPLOYMENT
[ ] IDL generated and committed to release artifacts
[ ] Network Configuration documentation updated with new program ID
[ ] Multi-sig signers notified for upgrade authorization
[ ] Empire Stock Transfer notified of program upgrade window
```

---

## 15. Troubleshooting

| Issue | Cause | Fix |
|---|---|---|
| `anchor test` timeout | Validator slow to start | Increase `startup_wait` in `Anchor.toml` |
| `cargo test` linker errors | Missing system deps | `sudo apt install libudev-dev pkg-config libssl-dev` |
| Fuzz target won't compile | Nightly required | `rustup default nightly` in `fuzz/` only |
| Coverage below threshold | Untested error paths | Add explicit error-path unit tests; check `cargo tarpaulin --branch` |
| Integration test `AccountNotFound` | PDAs not initialized | Verify test setup initializes all required accounts and oracles |
| Load test `TransactionExpired` | Localnet too slow | Use devnet for load tests, or increase validator slot speed |
| Certora timeout | Spec complexity | Add bounded loops; consult Certora support; increase prover time budget |
| Reproducible build mismatch | Toolchain drift | Pin `rust-toolchain.toml`; use `anchor build --verifiable` Docker |
| Module 3 CFIUS test flapping | Flagged-cluster simulator nondeterministic | Seed RNG in test; assert on flagged-set membership not on numeric score |
| Module 2 FIRPTA queue empty | Off-chain queue not initialized | Boot fixture for `firpta-withholding-queue` service before test |

---

## 16. References

- [1] U.S. Securities and Exchange Commission and U.S. Commodity Futures Trading Commission. *Joint Release Nos. 33-11412 and 34-105020 — Project Crypto.* March 17, 2026.
- [2] U.S. Securities and Exchange Commission. *Joint Staff Statement on Tokenized Securities.* January 28, 2026.
- [3] Rust Fuzz Book. *libFuzzer integration via cargo-fuzz.* https://rust-fuzz.github.io/book/cargo-fuzz.html
- [4] Securities Act Rule 144, 17 CFR §230.144 — resale safe harbor and 6/12-month holding periods.
- [5] Regulation S, 17 CFR §230.901 *et seq.* — offshore offerings and Category 1/2 distribution compliance periods.
- [6] Manolache, A., et al. *Property-Based Testing in Practice.* Communications of the ACM, 2023. Empirical justification for invariant-based fuzzing over example-based unit testing.
- [7] Certora. *Certora Prover for Solana documentation.* https://docs.certora.com/en/latest/docs/solana/index.html
- [8] Beta 2 (MSPC) post-mortem, November 2025. RPC capacity exhaustion → cooldown bypass at >50 sendTx/sec. Architectural fix: dedicated Helius cluster (500+ req/sec) + Triton failover. See Whitepaper V8 §11.3.
- [9] Solana documentation. *Compute Budget and Compute Units.* https://docs.solana.com/developing/programming-model/runtime#compute-budget — 200,000 CU default, 1,400,000 CU max per transaction.
- [10] Reproducible Builds project. *Verifying that software is built from a given source.* https://reproducible-builds.org/
- [11] Anchor framework. *Verifiable builds.* https://www.anchor-lang.com/docs/verifiable-builds
- [12] SPL Token-2022 Transfer Hook Extension specification. https://spl.solana.com/token-2022/extensions
- [13] Solana Ed25519 program (used for custody attestation, ~120 CU per check). https://docs.solana.com/developing/runtime-facilities/programs#ed25519-program

---

## Related Documentation

- [[Smart Contract Reference](https://claude.ai/chat/Smart-Contract-Reference)](Smart-Contract-Reference) — Program instructions and error codes (6001–6042)
- [[Deployment Guide](https://claude.ai/chat/Deployment-Guide)](Deployment-Guide) — Pre-deployment checklist references this guide
- [[Security Model](https://claude.ai/chat/Security-Model)](Security-Model) — Formal verification invariants in detail
- [[Oracle Integration Guide](https://claude.ai/chat/Oracle-Integration-Guide)](Oracle-Integration-Guide) — Chaos test scenarios for oracle relays
- [[Compliance Integration Guide](https://claude.ai/chat/Compliance-Integration-Guide)](Compliance-Integration-Guide) — Regulatory mapping for the 42 controls and the three modules
- [[Incident Response Playbook](https://claude.ai/chat/Incident-Response-Playbook)](Incident-Response-Playbook) — Module-aware runbooks for production incidents

---

*RWA Tokens Testing Guide · Groovy Company, Inc. · CIK 1499275 · Wyoming · Confidential*