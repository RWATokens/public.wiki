# OTCM Protocol Testing Guide

**Unit · Integration · Fuzz · Formal Verification · Load · Chaos · CI/CD**

Complete testing methodology for all five OTCM Protocol on-chain programs. This guide defines test strategy, coverage targets, execution procedures, fixture data, and CI/CD pipeline configuration. Required reading for contributors, auditors verifying test coverage, and the QA team executing pre-deployment validation.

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
9. Test Fixtures & Data
10. Coverage Requirements
11. CI/CD Pipeline
12. Pre-Deployment Checklist
13. Troubleshooting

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
                ┌─┤ │  Fuzz    │ ├─┐  100,000+ random inputs
                │ │ │  Testing │ │ │  Transfer Hook + CPMM
                │ │ ├──────────┤ │ │
              ┌─┤ │ │Integration│ │ ├─┐  42 controls end-to-end
              │ │ │ │  Tests   │ │ │ │  Full lifecycle
              │ │ │ ├──────────┤ │ │ │
            ┌─┤ │ │ │  Unit    │ │ │ ├─┐  Per-control
            │ │ │ │ │  Tests   │ │ │ │ │  Per-function
            └─┴─┴─┴─┴──────────┴─┴─┴─┴─┘
              HIGH VOLUME ──────── LOW VOLUME
              FAST ──────────────── SLOW
```

### 1.2 Coverage Targets

| Test Type | Tool | Coverage Target | Run Time | Frequency |
|---|---|---|---|---|
| Unit | `cargo test` | 100% control logic | <60 seconds | Every commit |
| Integration | `anchor test` | All 42 controls E2E | <5 minutes | Every PR |
| Fuzz | `cargo fuzz` | Transfer Hook + CPMM | 100,000+ runs | Weekly + pre-release |
| Formal verification | Certora Prover | 6 invariants | ~30 minutes | Pre-release |
| Load | Custom generator | 600 TPS sustained | ~15 minutes | Pre-release |
| Chaos | Failure injection | All fail-safe paths | ~30 minutes | Monthly + pre-release |

### 1.3 What Gets Tested Where

| Component | Unit | Integration | Fuzz | Formal | Load | Chaos |
|---|---|---|---|---|---|---|
| Transfer Hook (42 controls) | Each control individually | Full 42-control execution | Random inputs | E.1, E.2, E.4, E.6 | 600 TPS with hooks | Oracle failure |
| CPMM arithmetic | `calculate_output_amount` | Buy/sell/fee flows | u128 overflow | E.5 (fee accuracy) | Concurrent swaps | — |
| Global Pool | Deposit function | Fee routing | Extraction attempts | E.3 (non-extract) | Fee accumulation | — |
| Custody Oracle | Signature verification | Attestation flow | Malformed payloads | E.1, E.2 | Per-block update | Relay killed |
| Circuit Breakers | Trigger/reset logic | Price impact + volume halt | Boundary values | E.6 (correctness) | Sustained load | TWAP stale |
| Holding Period | Timer logic | Lock/unlock lifecycle | Timestamp edge cases | — | — | — |
| Governance | Proposal/vote/execute | Timelock enforcement | — | — | — | — |

---

## 2. Environment Setup

### 2.1 Test Dependencies

```bash
# Core
rustup update stable
cargo install cargo-tarpaulin    # Coverage
cargo install cargo-fuzz         # Fuzz testing
cargo install cargo-nextest      # Fast test runner

# Anchor
anchor --version  # Must be 0.30+

# Node.js (integration tests)
yarn install

# Solana test validator
solana-test-validator --version
```

### 2.2 Local Test Validator

```bash
# Start with Token-2022 support
solana-test-validator \
  --bpf-program TokenzQdBNbLqP5VEhdkAS6EPFLC1PHnBqCXEpPxuEb \
    target/deploy/spl_token_2022.so \
  --reset \
  --quiet

# Verify
solana cluster-version
```

### 2.3 Test Configuration

```toml
# Anchor.toml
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
# All programs
cargo test --workspace

# Specific program
cargo test -p otcm-transfer-hook
cargo test -p otcm-amm
cargo test -p otcm-liquidity-pool
cargo test -p otcm-governance
cargo test -p otcm-oracle-aggregator

# Verbose output (shows print statements)
cargo test --workspace -- --nocapture

# Fast runner (parallel execution)
cargo nextest run --workspace
```

### 3.2 Transfer Hook Unit Tests

Each of the 42 controls has dedicated unit tests covering pass, fail, and boundary conditions.

#### Test Pattern

```rust
// tests/unit/transfer_hook/test_wallet_limit.rs

#[cfg(test)]
mod tests {
    use super::*;
    use crate::state::SecurityConfig;

    fn default_config() -> SecurityConfig {
        SecurityConfig {
            max_wallet_percent: 499, // 4.99%
            ..SecurityConfig::default()
        }
    }

    #[test]
    fn test_wallet_limit_under_threshold() {
        // Wallet holds 4.00% → transfer of 0.50% → total 4.50% → PASS
        let config = default_config();
        let current_balance = 40_000_000;   // 4.00% of 1B supply
        let transfer_amount = 5_000_000;    // 0.50%
        let total_supply = 1_000_000_000;

        let result = check_wallet_limit(
            current_balance,
            transfer_amount,
            total_supply,
            config.max_wallet_percent,
        );
        assert!(result.is_ok());
    }

    #[test]
    fn test_wallet_limit_at_exact_threshold() {
        // Wallet holds 0% → transfer of exactly 4.99% → PASS (≤ 4.99%)
        let config = default_config();
        let current_balance = 0;
        let transfer_amount = 49_900_000;   // 4.99% of 1B
        let total_supply = 1_000_000_000;

        let result = check_wallet_limit(
            current_balance,
            transfer_amount,
            total_supply,
            config.max_wallet_percent,
        );
        assert!(result.is_ok());
    }

    #[test]
    fn test_wallet_limit_exceeds_threshold() {
        // Wallet holds 0% → transfer of 5.00% → FAIL (> 4.99%)
        let config = default_config();
        let current_balance = 0;
        let transfer_amount = 50_000_000;   // 5.00% of 1B
        let total_supply = 1_000_000_000;

        let result = check_wallet_limit(
            current_balance,
            transfer_amount,
            total_supply,
            config.max_wallet_percent,
        );
        assert!(result.is_err());
        assert_eq!(
            result.unwrap_err(),
            TransferHookError::WalletLimitExceeded.into()
        );
    }

    #[test]
    fn test_wallet_limit_cumulative_exceeds() {
        // Wallet holds 4.50% → transfer of 0.50% → total 5.00% → FAIL
        let config = default_config();
        let current_balance = 45_000_000;   // 4.50%
        let transfer_amount = 5_000_000;    // 0.50%
        let total_supply = 1_000_000_000;

        let result = check_wallet_limit(
            current_balance,
            transfer_amount,
            total_supply,
            config.max_wallet_percent,
        );
        assert!(result.is_err());
    }

    #[test]
    fn test_wallet_limit_zero_supply() {
        // Edge case: total supply = 0 → should not panic
        let config = default_config();
        let result = check_wallet_limit(0, 1, 0, config.max_wallet_percent);
        assert!(result.is_err()); // Division by zero protected
    }

    #[test]
    fn test_wallet_limit_max_u64() {
        // Edge case: maximum u64 values → no overflow
        let config = default_config();
        let result = check_wallet_limit(
            u64::MAX / 2,
            u64::MAX / 2,
            u64::MAX,
            config.max_wallet_percent,
        );
        // Should not panic — u128 intermediate arithmetic
        assert!(result.is_ok() || result.is_err());
    }
}
```

#### Control Test Matrix

| Control | Pass Test | Fail Test | Boundary Test | Edge Case |
|---|---|---|---|---|
| 1 (Custody) | Supply = balance | Supply > balance | Supply = balance + 1 | Balance = 0, supply = 0 |
| 2 (Oracle fresh) | Slot age = 0 | Slot age = 5 | Slot age = 1 | Slot = 0 |
| 8 (OFAC sender) | Wallet not on SDN | Wallet on SDN | — | Empty SDN list |
| 11 (AML) | Score = 25 | Score = 75 | Score = 30, 31, 70, 71 | Score = 0, 100 |
| 15 (Wallet limit) | 4.50% post | 5.01% post | 4.99% exactly | Supply = 0, max u64 |
| 20 (Price halt) | 8% move in 5 min | 12% move in 5 min | 10.0% exactly | No previous price |
| 21 (Price impact) | 1.5% impact | 3.0% impact | 2.0% exactly | Pool reserve = 0 |
| 24 (Holding period) | 7 months elapsed (US) | 5 months elapsed (US) | 6 months exactly | Timestamp = 0 |
| 42 (Reg freeze) | Not paused | Paused by authority | — | Freeze + unfreeze |

### 3.3 CPMM Arithmetic Unit Tests

```rust
#[cfg(test)]
mod cpmm_tests {
    use super::*;

    #[test]
    fn test_basic_swap() {
        // 10 SOL into pool with 100 SOL / 1M tokens, 5% fee
        let result = calculate_output_amount(
            10_000_000_000,      // 10 SOL (lamports)
            100_000_000_000,     // 100 SOL reserve
            1_000_000_000_000,   // 1M tokens (9 decimals)
            500,                 // 5% fee
        ).unwrap();

        // Expected: ~86,758 tokens (after fee)
        assert!(result.output_amount > 86_000_000_000);
        assert!(result.output_amount < 87_000_000_000);

        // Fee should be 5% of input
        let expected_fee = 10_000_000_000 * 500 / 10_000;
        assert_eq!(result.fee_amount, expected_fee);
    }

    #[test]
    fn test_k_invariant_preserved() {
        let reserve_sol = 100_000_000_000u64;
        let reserve_token = 1_000_000_000_000u64;
        let k_before = reserve_sol as u128 * reserve_token as u128;

        let result = calculate_output_amount(
            10_000_000_000,
            reserve_sol,
            reserve_token,
            500,
        ).unwrap();

        let new_sol = reserve_sol + 10_000_000_000 - result.fee_amount;
        let new_token = reserve_token - result.output_amount;
        let k_after = new_sol as u128 * new_token as u128;

        // k should only increase (fees add to pool)
        assert!(k_after >= k_before);
    }

    #[test]
    fn test_rounding_favors_pool() {
        // Any rounding in output_amount should floor (pool keeps remainder)
        for i in 1..1000 {
            let result = calculate_output_amount(
                i * 1_000_000,       // Various small amounts
                100_000_000_000,
                1_000_000_000_000,
                500,
            ).unwrap();

            // Verify: actual output ≤ theoretical output (rounding floors)
            let theoretical = (i * 1_000_000) as f64 * 0.95
                * 1_000_000_000_000.0
                / (100_000_000_000.0 * 10_000.0 + (i * 1_000_000) as f64 * 9_500.0);
            assert!(result.output_amount <= theoretical.ceil() as u64);
        }
    }

    #[test]
    fn test_u128_no_overflow() {
        // Max u64 reserves — must not overflow
        let result = calculate_output_amount(
            u64::MAX / 100,       // Large but not max
            u64::MAX / 2,         // ~9.2 × 10^18
            u64::MAX / 2,
            500,
        );
        assert!(result.is_ok()); // u128 intermediate handles it
    }

    #[test]
    fn test_zero_input_rejected() {
        let result = calculate_output_amount(0, 100, 100, 500);
        assert!(result.is_err());
    }

    #[test]
    fn test_zero_reserve_rejected() {
        let result = calculate_output_amount(100, 0, 100, 500);
        assert!(result.is_err());
    }

    #[test]
    fn test_fee_accuracy_within_1_lamport() {
        // Certora invariant E.5: |actual_fee - expected_fee| ≤ 1
        for amount in [1, 100, 10_000, 1_000_000, u64::MAX / 1000] {
            let result = calculate_output_amount(
                amount,
                100_000_000_000,
                1_000_000_000_000,
                500,
            );
            if let Ok(r) = result {
                let expected_fee = (amount as u128 * 500 / 10_000) as u64;
                let diff = if r.fee_amount > expected_fee {
                    r.fee_amount - expected_fee
                } else {
                    expected_fee - r.fee_amount
                };
                assert!(diff <= 1, "Fee accuracy > 1 lamport for amount {}", amount);
            }
        }
    }
}
```

### 3.4 Holding Period Unit Tests

```rust
#[cfg(test)]
mod holding_period_tests {
    use super::*;

    #[test]
    fn test_us_locked_within_6_months() {
        let account = HoldingPeriodAccount {
            jurisdiction: Jurisdiction::US,
            purchase_timestamp: 1_700_000_000,
            holding_period_secs: RULE_144_HOLDING_SECS, // 15,778,800
            is_locked: true,
            ..Default::default()
        };

        // 5 months later — still locked
        let clock = mock_clock(1_700_000_000 + 13_000_000);
        let result = enforce_holding_period(&account, &clock);
        assert_eq!(result.unwrap_err(), TransferHookError::TokensLocked.into());
    }

    #[test]
    fn test_us_unlocked_after_6_months() {
        let account = HoldingPeriodAccount {
            jurisdiction: Jurisdiction::US,
            purchase_timestamp: 1_700_000_000,
            holding_period_secs: RULE_144_HOLDING_SECS,
            is_locked: true,
            ..Default::default()
        };

        // 7 months later — unlocked
        let clock = mock_clock(1_700_000_000 + 18_000_000);
        let result = enforce_holding_period(&account, &clock);
        assert!(result.is_ok());
    }

    #[test]
    fn test_us_exact_6_month_boundary() {
        let account = HoldingPeriodAccount {
            jurisdiction: Jurisdiction::US,
            purchase_timestamp: 1_700_000_000,
            holding_period_secs: RULE_144_HOLDING_SECS,
            is_locked: true,
            ..Default::default()
        };

        // Exactly 6 months — should PASS (≥ threshold)
        let clock = mock_clock(1_700_000_000 + RULE_144_HOLDING_SECS);
        let result = enforce_holding_period(&account, &clock);
        assert!(result.is_ok());

        // 1 second before — should FAIL
        let clock = mock_clock(1_700_000_000 + RULE_144_HOLDING_SECS - 1);
        let result = enforce_holding_period(&account, &clock);
        assert!(result.is_err());
    }

    #[test]
    fn test_non_us_12_month_holding() {
        let account = HoldingPeriodAccount {
            jurisdiction: Jurisdiction::NonUS,
            purchase_timestamp: 1_700_000_000,
            holding_period_secs: REG_S_COMPLIANCE_SECS, // 31,536,000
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
    fn test_already_unlocked() {
        let account = HoldingPeriodAccount {
            is_locked: false,
            ..Default::default()
        };
        // Already unlocked — always passes
        let clock = mock_clock(0);
        assert!(enforce_holding_period(&account, &clock).is_ok());
    }
}
```

---

## 4. Integration Tests

### 4.1 Running Integration Tests

```bash
# All integration tests (starts local validator)
anchor test

# Specific test file
anchor test -- --grep "transfer hook"
anchor test -- --grep "circuit breaker"
anchor test -- --grep "full lifecycle"

# Skip local validator (if already running)
anchor test --skip-local-validator
```

### 4.2 Full Lifecycle Test

The most important integration test — verifies the complete ST22 token lifecycle from mint to secondary trade.

```typescript
// tests/e2e/full-lifecycle.ts

describe('ST22 Full Lifecycle', () => {
  let mint: PublicKey;
  let issuerWallet: Keypair;
  let investorUS: Keypair;
  let investorNonUS: Keypair;

  before(async () => {
    // Setup: create wallets, fund with SOL
    issuerWallet = Keypair.generate();
    investorUS = Keypair.generate();
    investorNonUS = Keypair.generate();
    await airdrop(issuerWallet.publicKey, 100);
    await airdrop(investorUS.publicKey, 100);
    await airdrop(investorNonUS.publicKey, 100);
  });

  it('Step 1: Creates ST22 mint with Transfer Hook', async () => {
    mint = await createST22Mint({
      authority: issuerWallet,
      hookProgram: transferHookProgramId,
      decimals: 9,
    });

    // Verify hook is permanently attached
    const mintInfo = await getMint(connection, mint, 'confirmed', TOKEN_2022_PROGRAM_ID);
    const hookExt = getTransferHook(mintInfo);
    expect(hookExt.programId.toBase58()).to.equal(transferHookProgramId.toBase58());
  });

  it('Step 2: Initializes SecurityConfig', async () => {
    await program.methods
      .initializeSecurityConfig({
        maxWalletPercent: 499,
        circuitBreakerThreshold: 3000,
        circuitBreakerCooldown: new BN(86400),
        priceImpactMaxBps: 200,
        twapWindowSecs: 1800,
        holdingPeriodEnabled: true,
      })
      .accounts({ mint, authority: issuerWallet.publicKey })
      .signers([issuerWallet])
      .rpc();

    const config = await program.account.securityConfig.fetch(securityConfigPda);
    expect(config.maxWalletPercent).to.equal(499);
    expect(config.holdingPeriodConfig.enabled).to.be.true;
  });

  it('Step 3: Initializes CustodyOracle', async () => {
    await oracleProgram.methods
      .initializeCustodyOracle(empirePublicKey)
      .accounts({ mint, authority: issuerWallet.publicKey })
      .signers([issuerWallet])
      .rpc();

    const oracle = await oracleProgram.account.custodyOracle.fetch(custodyOraclePda);
    expect(oracle.empirePubkey.toBase58()).to.equal(empirePublicKey.toBase58());
  });

  it('Step 4: Mints ST22 tokens (1:1 with custody)', async () => {
    // Simulate Empire custody deposit
    await updateCustodyOracle(mint, { commonBBalance: 1_000_000_000, tokenSupply: 0 });

    // Mint tokens
    await mintTo(connection, issuerWallet, mint, issuerTokenAccount, issuerWallet, 1_000_000_000);

    // Update oracle to reflect supply
    await updateCustodyOracle(mint, { commonBBalance: 1_000_000_000, tokenSupply: 1_000_000_000 });

    const oracle = await oracleProgram.account.custodyOracle.fetch(custodyOraclePda);
    expect(oracle.commonBBalance.toNumber()).to.equal(oracle.tokenSupply.toNumber());
  });

  it('Step 5: Creates HoldingPeriodAccount for US investor', async () => {
    await program.methods
      .initializeHoldingPeriod({ us: {} })
      .accounts({
        mint,
        beneficiary: investorUS.publicKey,
        authority: empireAuthority.publicKey,
      })
      .signers([empireAuthority])
      .rpc();

    const holding = await program.account.holdingPeriodAccount.fetch(holdingPdaUS);
    expect(holding.jurisdiction).to.deep.equal({ us: {} });
    expect(holding.holdingPeriodSecs.toNumber()).to.equal(15_778_800);
    expect(holding.isLocked).to.be.true;
  });

  it('Step 6: Transfers tokens to investor (hook executes)', async () => {
    const tx = await transferChecked(
      connection, issuerWallet, issuerTokenAccount,
      mint, investorUSTokenAccount, issuerWallet, 50_000_000,
      9, [], undefined, TOKEN_2022_PROGRAM_ID,
    );

    // Transfer succeeded — all 42 controls passed
    expect(tx).to.be.a('string');
  });

  it('Step 7: Investor cannot sell during holding period (Control 24)', async () => {
    try {
      await transferChecked(
        connection, investorUS, investorUSTokenAccount,
        mint, someOtherAccount, investorUS, 10_000_000,
        9, [], undefined, TOKEN_2022_PROGRAM_ID,
      );
      expect.fail('Should have thrown TokensLocked');
    } catch (error) {
      expect(error.message).to.include('6024'); // TokensLocked
    }
  });

  it('Step 8: After holding period, investor can sell', async () => {
    // Fast-forward clock past 6 months
    await advanceClock(RULE_144_HOLDING_SECS + 1);

    const tx = await transferChecked(
      connection, investorUS, investorUSTokenAccount,
      mint, someOtherAccount, investorUS, 10_000_000,
      9, [], undefined, TOKEN_2022_PROGRAM_ID,
    );

    expect(tx).to.be.a('string'); // Success — holding period elapsed
  });

  it('Step 9: Wallet limit enforced (4.99%)', async () => {
    // Try to transfer 5% to a single wallet
    const fivePercent = 50_000_000; // 5% of 1B
    try {
      await transferChecked(
        connection, issuerWallet, issuerTokenAccount,
        mint, freshWalletAccount, issuerWallet, fivePercent,
        9, [], undefined, TOKEN_2022_PROGRAM_ID,
      );
      expect.fail('Should have thrown WalletLimitExceeded');
    } catch (error) {
      expect(error.message).to.include('6020');
    }
  });

  it('Step 10: Custody discrepancy halts all transfers', async () => {
    // Simulate discrepancy: reduce custody count below supply
    await updateCustodyOracle(mint, {
      commonBBalance: 999_999_999,  // 1 less than supply
      tokenSupply: 1_000_000_000,
    });

    try {
      await transferChecked(
        connection, issuerWallet, issuerTokenAccount,
        mint, investorUSTokenAccount, issuerWallet, 1,
        9, [], undefined, TOKEN_2022_PROGRAM_ID,
      );
      expect.fail('Should have thrown CustodyDiscrepancy');
    } catch (error) {
      expect(error.message).to.include('6001');
    }
  });
});
```

### 4.3 Circuit Breaker Integration Tests

```typescript
// tests/e2e/circuit-breaker.ts

describe('Circuit Breaker', () => {
  it('blocks trade exceeding 2% price impact', async () => {
    // Setup: pool with 100 SOL / 1M tokens
    // Trade: 3.1% of pool (should exceed 2% impact)
    const largeAmount = 31_000_000; // 3.1% of reserve

    try {
      await executeSwap(mint, largeAmount, 'buy');
      expect.fail('Should have thrown PriceImpactExceeded');
    } catch (error) {
      expect(error.message).to.include('6021');
    }
  });

  it('allows trade within 2% price impact', async () => {
    const safeAmount = 19_000_000; // 1.9% of reserve
    const tx = await executeSwap(mint, safeAmount, 'buy');
    expect(tx).to.be.a('string');
  });

  it('triggers 15-min halt on >10% move in 5 minutes', async () => {
    // Execute multiple trades causing >10% cumulative move
    for (let i = 0; i < 5; i++) {
      await executeSwap(mint, 20_000_000, 'sell'); // Each ~2% impact
    }

    // Next trade should fail — circuit breaker active
    try {
      await executeSwap(mint, 1_000_000, 'sell');
      expect.fail('Should have triggered circuit breaker');
    } catch (error) {
      expect(error.message).to.include('6005');
    }
  });

  it('resumes after 15-minute cooldown', async () => {
    await advanceClock(901); // 15 min + 1 second

    const tx = await executeSwap(mint, 1_000_000, 'buy');
    expect(tx).to.be.a('string'); // Circuit breaker reset
  });
});
```

### 4.4 Key Integration Test Scenarios

| Scenario | File | Controls Tested | Expected Outcome |
|---|---|---|---|
| Happy path: full lifecycle | `e2e/full-lifecycle.ts` | All 42 | Mint → transfer → hold → trade |
| Custody discrepancy halt | `e2e/full-lifecycle.ts` | 1–6 | Error 6001, all transfers halt |
| OFAC sender blocked | `transfer-hook.ts` | 8–10 | Error 6003 |
| AML high risk rejected | `transfer-hook.ts` | 11 | Error 6006 |
| Unaccredited blocked | `transfer-hook.ts` | 12–14 | Error 6003 |
| Wallet limit enforced | `transfer-hook.ts` | 15 | Error 6020 at 5.00% |
| Price impact blocked | `e2e/circuit-breaker.ts` | 21 | Error 6021 at >2% |
| Volume halt triggered | `e2e/circuit-breaker.ts` | 23 | Error 6037 at >30% daily |
| Holding period: US locked | `transfer-hook.ts` | 24 | Error 6024 within 6 months |
| Holding period: US unlocked | `transfer-hook.ts` | 24 | Success after 6 months |
| Holding period: NonUS 12mo | `transfer-hook.ts` | 24 | Error 6024 within 12 months |
| Regulatory freeze | `governance.ts` | 42 | Error 6042, all transfers halt |
| Fee distribution accuracy | `amm.ts` | — | 5% total, 0.44% to Global Pool |
| LP burn verification | `liquidity-pool.ts` | — | LP supply = 0, no withdrawal possible |
| Global Pool only grows | `liquidity-pool.ts` | — | Balance increases with every trade |
| Governance timelock | `governance.ts` | 41 | Proposal blocked before 48h |

---

## 5. Fuzz Testing

### 5.1 Setup

```bash
cd programs/transfer-hook
cargo fuzz init  # First time only
```

### 5.2 Transfer Hook Fuzz Target

```rust
// fuzz/fuzz_targets/transfer_hook_fuzz.rs

#![no_main]
use libfuzzer_sys::fuzz_target;
use otcm_transfer_hook::utils::validation::*;
use otcm_transfer_hook::state::*;

fuzz_target!(|data: &[u8]| {
    if data.len() < 32 { return; }

    // Fuzz wallet limit check
    let amount = u64::from_le_bytes(data[0..8].try_into().unwrap_or([0; 8]));
    let balance = u64::from_le_bytes(data[8..16].try_into().unwrap_or([0; 8]));
    let supply = u64::from_le_bytes(data[16..24].try_into().unwrap_or([0; 8]));
    let max_pct = u16::from_le_bytes(data[24..26].try_into().unwrap_or([0; 2]));

    // Must not panic — should return Ok or Err
    let _ = check_wallet_limit(balance, amount, supply, max_pct);
});
```

### 5.3 CPMM Arithmetic Fuzz Target

```rust
// fuzz/fuzz_targets/cpmm_fuzz.rs

#![no_main]
use libfuzzer_sys::fuzz_target;
use otcm_amm::utils::math::*;

fuzz_target!(|data: &[u8]| {
    if data.len() < 26 { return; }

    let input = u64::from_le_bytes(data[0..8].try_into().unwrap_or([0; 8]));
    let reserve_in = u64::from_le_bytes(data[8..16].try_into().unwrap_or([0; 8]));
    let reserve_out = u64::from_le_bytes(data[16..24].try_into().unwrap_or([0; 8]));
    let fee_bps = u16::from_le_bytes(data[24..26].try_into().unwrap_or([0; 2]));

    // Must not panic under ANY input combination
    let result = calculate_output_amount(input, reserve_in, reserve_out, fee_bps);

    if let Ok(r) = result {
        // Invariant: output < reserve_out (can't drain pool completely)
        assert!(r.output_amount < reserve_out || reserve_out == 0);

        // Invariant: fee ≤ input
        assert!(r.fee_amount <= input);

        // Invariant: k only grows
        if reserve_in > 0 && reserve_out > 0 && input > 0 {
            let k_before = reserve_in as u128 * reserve_out as u128;
            let new_in = reserve_in as u128 + input as u128 - r.fee_amount as u128;
            let new_out = reserve_out as u128 - r.output_amount as u128;
            let k_after = new_in * new_out;
            assert!(k_after >= k_before,
                "k decreased: {} → {}", k_before, k_after);
        }
    }
});
```

### 5.4 Running Fuzz Tests

```bash
# Transfer Hook fuzz — 100,000 runs
cd programs/transfer-hook
cargo fuzz run transfer_hook_fuzz -- -max_len=1024 -runs=100000

# CPMM fuzz — 100,000 runs
cd programs/amm
cargo fuzz run cpmm_fuzz -- -max_len=512 -runs=100000

# Extended fuzz (pre-release) — 1,000,000 runs
cargo fuzz run transfer_hook_fuzz -- -max_len=1024 -runs=1000000

# Reproduce a crash
cargo fuzz run transfer_hook_fuzz artifacts/transfer_hook_fuzz/crash-abc123
```

### 5.5 Fuzz Coverage Targets

| Target | Input Space | Runs (Weekly) | Runs (Pre-Release) |
|---|---|---|---|
| `check_wallet_limit` | u64 × 3 + u16 | 100,000 | 1,000,000 |
| `calculate_output_amount` | u64 × 3 + u16 | 100,000 | 1,000,000 |
| `enforce_holding_period` | i64 × 3 + bool | 100,000 | 1,000,000 |
| `verify_custody_oracle` | u64 × 4 + bool × 2 | 50,000 | 500,000 |
| `check_price_impact` | u64 × 3 + u16 | 50,000 | 500,000 |

---

## 6. Formal Verification (Certora)

### 6.1 Six Invariants

| ID | Property | Spec File | Program |
|---|---|---|---|
| E.1 | No unauthorized minting | `no_unauthorized_minting.spec` | transfer_hook |
| E.2 | Custody ratio maintained | `custody_ratio.spec` | transfer_hook |
| E.3 | Global Pool non-extractable | `pool_non_extractability.spec` | liquidity_pool |
| E.4 | Transfer Hook completeness | `hook_completeness.spec` | transfer_hook |
| E.5 | Fee accuracy (≤1 lamport) | `fee_accuracy.spec` | amm |
| E.6 | Circuit breaker correctness | `circuit_breaker.spec` | transfer_hook |

### 6.2 Running Certora

```bash
# All specs
cd specs
for spec in *.spec; do
  echo "Running: $spec"
  certoraRun "$spec" --solana
  echo "Result: $?"
done

# Individual spec
certoraRun no_unauthorized_minting.spec --solana
certoraRun pool_non_extractability.spec --solana
```

### 6.3 Verification Requirement

All 6 invariants must PASS before any deployment (devnet or mainnet). A FAIL on any invariant is a release blocker — no exceptions.

---

## 7. Load Testing

### 7.1 Target

600 TPS sustained with full 42-control Transfer Hook verification on every transaction.

### 7.2 Load Generator

```bash
# Run load test
npx ts-node scripts/load-test.ts \
  --rpc http://localhost:8899 \
  --target-tps 600 \
  --duration-secs 900 \
  --mint <TEST_MINT>
```

### 7.3 Metrics Collected

| Metric | Target | Alert |
|---|---|---|
| Sustained TPS | ≥600 | <500 |
| p50 latency | <500ms | >800ms |
| p99 latency | <2000ms | >5000ms |
| Error rate | <0.1% | >1% |
| CU per swap | <800,000 | >1,000,000 |
| Oracle update latency | <200ms | >500ms |

---

## 8. Chaos Testing

### 8.1 Failure Injection Scenarios

| Test | Injection Method | Expected Behavior |
|---|---|---|
| Kill custody relay | `pm2 stop custody-relay` | Transfers halt after 1 slot. Error 6002. |
| Empire API 500 | Mock error response | Relay retries 3x, then stale. Halt. |
| Inject custody discrepancy | Write `common_b ≠ supply` | Error 6001. P0 alert. |
| Kill OFAC indexer | `pm2 stop ofac-indexer` | Cache <24h. Halt >48h. |
| Both AML providers timeout | Network partition | Cache <6h. New wallets blocked. |
| Pyth feed stale | Mock stale data | Breaker disabled >5 min. P2. |
| RPC primary down | Block Helius endpoint | Failover to Triton. P2. |

### 8.2 Running Chaos Tests

```bash
./scripts/chaos/run-all.sh           # All scenarios
./scripts/chaos/kill-custody-relay.sh # Individual
./scripts/chaos/verify-recovery.sh   # Confirm recovery
```

---

## 9. Test Fixtures & Data

### 9.1 Standard Test Accounts

```typescript
// tests/fixtures/accounts.ts

export const TEST_FIXTURES = {
  mint: Keypair.generate(),
  issuer: Keypair.generate(),
  investorUS: Keypair.generate(),
  investorNonUS: Keypair.generate(),
  sanctionedWallet: Keypair.generate(),
  highRiskWallet: Keypair.generate(),

  // Oracle
  empireKeypair: Keypair.generate(), // Ed25519 test key
  relayKeypair: Keypair.generate(),

  // Pool
  initialSol: 100_000_000_000,        // 100 SOL
  initialTokens: 1_000_000_000_000,   // 1M tokens (9 decimals)
  totalSupply: 1_000_000_000_000_000, // 1B tokens
};
```

### 9.2 SecurityConfig Fixture

```typescript
export const DEFAULT_SECURITY_CONFIG = {
  maxWalletPercent: 499,            // 4.99%
  circuitBreakerThreshold: 3000,    // 30%
  circuitBreakerCooldown: 86400,    // 24h
  priceImpactMaxBps: 200,           // 2%
  twapWindowSecs: 1800,             // 30 min
  holdingPeriodEnabled: true,
};
```

---

## 10. Coverage Requirements

### 10.1 Generating Coverage

```bash
cargo tarpaulin --workspace --out Html --output-dir coverage/
open coverage/tarpaulin-report.html
```

### 10.2 Minimum Coverage

| Module | Target | Blocker? |
|---|---|---|
| Transfer Hook control logic | **100%** | Yes — release blocker |
| CPMM arithmetic | **100%** | Yes — release blocker |
| Error code paths | **100%** | Yes — release blocker |
| Oracle verification | **95%+** | Yes — release blocker |
| Governance proposal logic | **90%+** | No |
| SDK TypeScript | **80%+** | No |

---

## 11. CI/CD Pipeline

### 11.1 GitHub Actions Workflow

```yaml
# .github/workflows/test.yml
name: OTCM Protocol Tests
on: [push, pull_request]

jobs:
  unit-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@stable
      - run: cargo test --workspace
      - run: cargo tarpaulin --workspace --fail-under 95

  integration-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@stable
      - uses: coral-xyz/anchor-action@v0.30
      - run: anchor build
      - run: anchor test

  fuzz-tests:
    runs-on: ubuntu-latest
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@nightly
      - run: cargo install cargo-fuzz
      - run: |
          cd programs/transfer-hook
          cargo fuzz run transfer_hook_fuzz -- -runs=100000
          cd ../amm
          cargo fuzz run cpmm_fuzz -- -runs=100000

  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: dtolnay/rust-toolchain@stable
        with: { components: clippy, rustfmt }
      - run: cargo fmt --all -- --check
      - run: cargo clippy --workspace -- -D warnings
```

### 11.2 PR Merge Gates

| Gate | Required | Blocking? |
|---|---|---|
| Unit tests pass | Yes | Yes |
| Integration tests pass | Yes | Yes |
| Coverage ≥ 95% | Yes | Yes |
| `cargo fmt` clean | Yes | Yes |
| `cargo clippy` zero warnings | Yes | Yes |
| Code review (1+ approver) | Yes | Yes |
| Fuzz tests (main branch only) | Main only | Yes for release |
| Certora (pre-release only) | Release only | Yes for release |

---

## 12. Pre-Deployment Checklist

```
UNIT TESTS
[ ] cargo test --workspace — ALL PASS
[ ] cargo tarpaulin — coverage ≥ 95%
[ ] cargo clippy — zero warnings
[ ] cargo fmt — clean

INTEGRATION TESTS
[ ] anchor test — ALL PASS
[ ] Full lifecycle E2E — PASS
[ ] Circuit breaker E2E — PASS
[ ] All 42 controls individually tested — PASS

FUZZ TESTS
[ ] transfer_hook_fuzz — 100,000+ runs, zero crashes
[ ] cpmm_fuzz — 100,000+ runs, zero crashes

FORMAL VERIFICATION
[ ] E.1 No unauthorized minting — PASS
[ ] E.2 Custody ratio — PASS
[ ] E.3 Pool non-extractability — PASS
[ ] E.4 Hook completeness — PASS
[ ] E.5 Fee accuracy — PASS
[ ] E.6 Circuit breaker — PASS

LOAD TEST
[ ] 600 TPS sustained 15 min — PASS
[ ] p99 latency < 2000ms — PASS
[ ] Error rate < 0.1% — PASS

CHAOS TEST
[ ] Custody relay failure — fail-safe works
[ ] OFAC indexer failure — cache fallback works
[ ] AML provider failure — cache fallback works
[ ] RPC failover — automatic

BUILD
[ ] Build hash matches audited source
[ ] IDL matches program
```

---

## 13. Troubleshooting

| Issue | Cause | Fix |
|---|---|---|
| `anchor test` timeout | Validator slow to start | Increase `startup_wait` in Anchor.toml |
| `cargo test` linker errors | Missing system deps | `sudo apt install libudev-dev pkg-config libssl-dev` |
| Fuzz target won't compile | Nightly required | `rustup default nightly` for fuzz directory |
| Coverage below threshold | Untested error paths | Add explicit error-path unit tests |
| Integration test: `AccountNotFound` | PDAs not initialized | Check test setup initializes all required accounts |
| Load test: `TransactionExpired` | Localnet too slow | Use devnet for load tests, or increase validator slots |

---

## Related Documentation

- [Smart Contract Reference](Smart-Contract-Reference) — Program instructions and error codes
- [Deployment Guide](Deployment-Guide) — Pre-deployment checklist references this guide
- [Security Model](Security-Model) — Formal verification invariants
- [Oracle Integration Guide](Oracle-Integration-Guide) — Chaos testing oracle failures

---

*OTCM Protocol Testing Guide · V8.0 · March 2026*
