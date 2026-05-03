<html><head></head><body><h1>RWA Tokens Deployment Guide</h1>
<p><strong>Build · Deploy · Verify · Monitor</strong></p>
<p>Step-by-step procedures for building, deploying, and verifying all five RWA Tokens on-chain programs — from local development through mainnet production. This guide is the authoritative reference for contributors, auditors reproducing builds, and the operations team executing deployments. The five-program backbone serves all three asset-class modules — Module 1 (ST22 Digital Securities), Module 2 (Real Estate Tokens), and Module 3 (CORECM Tokens) — with module-specific oracle initialization in Section 8.</p>
<hr>
<blockquote>
<p>⚠️ <strong>Pre-mainnet status.</strong> Program IDs in this document are placeholders (<code>RWAhook...</code>, <code>RWAamm...</code>, etc.). Replace with real deployed program IDs before publishing publicly, before pointing the SDK at this reference, and before any external auditor-facing release.</p>
</blockquote>
<hr>
<h2>Table of Contents</h2>
<ol>
<li>Prerequisites</li>
<li>Repository Structure</li>
<li>Local Development Setup</li>
<li>Building</li>
<li>Testing</li>
<li>Devnet Deployment</li>
<li>Mainnet Deployment</li>
<li>Post-Deployment Initialization</li>
<li>Verification Procedures</li>
<li>Monitoring Setup</li>
<li>Upgrade Procedures</li>
<li>Rollback</li>
<li>Environment Reference</li>
<li>Troubleshooting</li>
</ol>
<hr>
<h2>1. Prerequisites</h2>
<h3>Required Tools</h3>

Tool | Version | Install | Purpose
-- | -- | -- | --
Rust | 1.75+ | curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs \| sh | Smart contract compilation
Solana CLI | 1.18+ | sh -c "$(curl -sSfL https://release.anza.xyz/stable/install)" | Cluster interaction, key management
Anchor | 0.30+ | cargo install --git https://github.com/coral-xyz/anchor anchor-cli | Framework build/test/deploy
Node.js | 20 LTS | nvm install 20 | SDK, tests, scripts
Yarn | 4+ | corepack enable && yarn set version stable | Package management
jq | Latest | brew install jq / apt install jq | JSON parsing in verification scripts


<hr>
<h2>Related Documentation</h2>
<ul>
<li><a href="https://claude.ai/chat/Smart-Contract-Reference">Smart Contract Reference V10</a> — Program instructions, accounts, error codes</li>
<li><a href="https://claude.ai/chat/Security-Model">Security Model V10</a> — Threat model, key management, incident response</li>
<li><a href="https://claude.ai/chat/SDK-Reference">SDK Reference V10</a> — TypeScript SDK methods and module-aware client interface</li>
<li><a href="https://claude.ai/chat/CEDEX-API-Reference">CEDEX API Reference V10</a> — Trading venue API specification</li>
<li><a href="https://claude.ai/chat/Architecture-Decisions">Architecture Decision Records V10</a> — Engineering decisions including ADR-011 (Three-Module Architecture)</li>
<li><a href="https://claude.ai/chat/Network-Configuration">Network Configuration</a> — Program addresses, RPC endpoints</li>
<li><a href="https://claude.ai/chat/Testing-Guide">Testing Guide</a> — Detailed test procedures and coverage targets</li>
</ul>
<hr>
<p><em>RWA Tokens Deployment Guide · V10.0 · May 2026 · Groovy Company, Inc.</em></p></body></html># RWA Tokens Deployment Guide

**Build · Deploy · Verify · Monitor**

Step-by-step procedures for building, deploying, and verifying all five RWA Tokens on-chain programs — from local development through mainnet production. This guide is the authoritative reference for contributors, auditors reproducing builds, and the operations team executing deployments. The five-program backbone serves all three asset-class modules — Module 1 (ST22 Digital Securities), Module 2 (Real Estate Tokens), and Module 3 (CORECM Tokens) — with module-specific oracle initialization in Section 8.

---

> ⚠️ **Pre-mainnet status.** Program IDs in this document are placeholders (`RWAhook...`, `RWAamm...`, etc.). Replace with real deployed program IDs before publishing publicly, before pointing the SDK at this reference, and before any external auditor-facing release.

---

## Table of Contents

1. Prerequisites
2. Repository Structure
3. Local Development Setup
4. Building
5. Testing
6. Devnet Deployment
7. Mainnet Deployment
8. Post-Deployment Initialization
9. Verification Procedures
10. Monitoring Setup
11. Upgrade Procedures
12. Rollback
13. Environment Reference
14. Troubleshooting

---

## 1. Prerequisites

### Required Tools

| Tool | Version | Install | Purpose |
|---|---|---|---|
| Rust | 1.75+ | `curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs \| sh` | Smart contract compilation |
| Solana CLI | 1.18+ | `sh -c "$(curl -sSfL https://release.anza.xyz/stable/install)"` | Cluster interaction, key management |
| Anchor | 0.30+ | `cargo install --git https://github.com/coral-xyz/anchor anchor-cli` | Framework build/test/deploy |
| Node.js | 20 LTS | `nvm install 20` | SDK, tests, scripts |
| Yarn | 4+ | `corepack enable && yarn set version stable` | Package management |
| jq | Latest | `brew install jq` / `apt install jq` | JSON parsing in verification scripts |

### Verify Installation

```bash
rustc --version          # rustc 1.75.0 or higher
solana --version         # solana-cli 1.18.x
anchor --version         # anchor-cli 0.30.x
node --version           # v20.x.x
yarn --version           # 4.x.x
jq --version             # jq-1.7+
```

### Hardware Requirements

| Environment | CPU | RAM | Disk | Network |
|---|---|---|---|---|
| Local development | 4+ cores | 16 GB | 50 GB SSD | — |
| Devnet deployment | 4+ cores | 16 GB | 50 GB SSD | Stable internet |
| Mainnet deployment | 8+ cores | 32 GB | 100 GB SSD | Redundant connectivity |

### Key Requirements

| Operation | Key Type | Where |
|---|---|---|
| Local testing | File system keypair | `~/.config/solana/id.json` |
| Devnet deployment | File system keypair (funded via airdrop) | `~/.config/solana/devnet-deployer.json` |
| Mainnet deployment | Ledger hardware wallet | Physical Ledger device |
| Program upgrade | 5-of-9 multi-sig | Distributed Ledger Enterprise HSMs |
| M2 appraiser registration | 3-of-5 multi-sig (per ADR-008 / ADR-011) | Distributed Ledger HSMs |
| M3 reserve engineer registration | 3-of-5 multi-sig | Distributed Ledger HSMs |
| M3 operator registration | 3-of-5 multi-sig | Distributed Ledger HSMs |

---

## 2. Repository Structure

```
rwa-tokens/
├── Anchor.toml                    # Anchor workspace configuration
├── Cargo.toml                     # Rust workspace root
├── package.json                   # Node.js dependencies
├── programs/
│   ├── transfer-hook/             # rwa_transfer_hook — 42 controls + module-conditional
│   │   ├── Cargo.toml
│   │   └── src/
│   │       ├── lib.rs
│   │       ├── instructions/
│   │       ├── state/             # SecurityConfig with Module enum (v10 schema)
│   │       ├── errors.rs          # Includes 6043 / 6044 / 6045
│   │       └── utils/
│   ├── amm/                       # rwa_amm — CPMM + module-aware reference + M3 distribute
│   │   ├── Cargo.toml
│   │   └── src/
│   ├── liquidity-pool/            # rwa_liquidity_pool — Global Pool (IMMUTABLE)
│   │   ├── Cargo.toml
│   │   └── src/
│   ├── governance/                # rwa_governance
│   │   ├── Cargo.toml
│   │   └── src/
│   └── oracle-aggregator/         # rwa_oracle_aggregator — module-agnostic + module-specific
│       ├── Cargo.toml
│       └── src/                   # Hosts CommonBAuth (M1), Appraisal (M2), Reserve+Production (M3)
├── tests/
│   ├── transfer-hook.ts           # Integration tests
│   ├── amm.ts
│   ├── liquidity-pool.ts
│   ├── governance.ts
│   ├── oracle.ts
│   ├── module-equity.ts           # M1-specific integration tests
│   ├── module-realestate.ts       # M2-specific integration tests
│   ├── module-corecm.ts           # M3-specific integration tests (incl. JOA waterfall)
│   └── e2e/
│       ├── full-lifecycle-m1.ts   # ST22: mint → offer → hold → trade
│       ├── full-lifecycle-m2.ts   # Real Estate: mint → reappraisal cycle → trade
│       ├── full-lifecycle-m3.ts   # CORECM: mint → reserve attestation → production → distribution
│       └── circuit-breaker.ts     # Circuit breaker trigger/recovery (module-agnostic)
├── sdk/                           # @rwa-tokens/sdk TypeScript package
├── scripts/
│   ├── deploy-devnet.sh
│   ├── deploy-mainnet.sh
│   ├── initialize-mint.ts         # Module-aware (--module flag)
│   ├── initialize-pool.ts
│   ├── initialize-oracles.ts
│   ├── initialize-appraisal.ts    # M2 — first appraisal anchoring
│   ├── initialize-reserve.ts      # M3 — first reserve attestation
│   ├── initialize-waterfall.ts    # M3 — JOA waterfall config
│   ├── verify-deployment.sh
│   └── monitoring-setup.sh
├── migrations/                    # Anchor migration scripts
├── specs/                         # Certora formal verification specs
│   ├── no_unauthorized_minting.spec               # E.1
│   ├── custody_ratio.spec                         # E.2
│   ├── pool_non_extractability.spec               # E.3
│   ├── hook_completeness.spec                     # E.4
│   ├── fee_accuracy.spec                          # E.5
│   ├── circuit_breaker.spec                       # E.6
│   ├── module_discriminator_immutability.spec     # E.7 (NEW in V10)
│   └── reserve_attestation_freshness.spec         # E.8 (NEW in V10, M3)
└── audits/                        # Published audit reports
    ├── quantstamp/
    ├── halborn/
    ├── ottersec/
    └── certora/
```

---

## 3. Local Development Setup

### Clone and Install

```bash
git clone https://github.com/groovy-company/rwa-tokens.git
cd rwa-tokens

# Install Node.js dependencies
yarn install

# Build Rust programs
anchor build

# Verify build artifacts
ls -la target/deploy/*.so
# Expected: 5 .so files (one per program)
```

### Configure Solana CLI for Localnet

```bash
# Set to localnet
solana config set --url localhost

# Generate a local keypair (if none exists)
solana-keygen new --no-bip39-passphrase -o ~/.config/solana/id.json

# Start local validator with Token-2022 support
solana-test-validator \
  --bpf-program TokenzQdBNbLqP5VEhdkAS6EPFLC1PHnBqCXEpPxuEb \
    target/deploy/spl_token_2022.so \
  --reset

# In a separate terminal — verify validator is running
solana cluster-version
solana balance
```

### Local Deploy

```bash
# Deploy all programs to localnet
anchor deploy --provider.cluster localnet

# Verify deployed programs
solana program show --programs

# Run tests against localnet
anchor test --skip-local-validator
```

---

## 4. Building

### Full Build

```bash
# Clean build
anchor build

# Build outputs:
# target/deploy/rwa_transfer_hook.so
# target/deploy/rwa_amm.so
# target/deploy/rwa_liquidity_pool.so
# target/deploy/rwa_governance.so
# target/deploy/rwa_oracle_aggregator.so

# IDL outputs:
# target/idl/rwa_transfer_hook.json
# target/idl/rwa_amm.json
# target/idl/rwa_liquidity_pool.json
# target/idl/rwa_governance.json
# target/idl/rwa_oracle_aggregator.json
```

### Verify Build Determinism

Reproducible builds ensure auditors can verify the deployed bytecode matches the source code.

```bash
# Record build hash
sha256sum target/deploy/rwa_transfer_hook.so
# Expected: deterministic hash for given source + toolchain

# Compare with known hash (published in release notes)
echo "a1b2c3d4... target/deploy/rwa_transfer_hook.so" | sha256sum --check
```

### Build Individual Programs

```bash
# Build only the Transfer Hook
anchor build -p rwa_transfer_hook

# Build only the AMM
anchor build -p rwa_amm
```

### Verify IDL Generation

```bash
# Confirm IDL matches program
anchor idl parse --file programs/transfer-hook/src/lib.rs > /tmp/parsed_idl.json
diff target/idl/rwa_transfer_hook.json /tmp/parsed_idl.json
# Should show no differences
```

---

## 5. Testing

### Unit Tests

```bash
# Run all Rust unit tests
cargo test --workspace

# Run tests for a specific program
cargo test -p rwa-transfer-hook

# Run with verbose output
cargo test --workspace -- --nocapture
```

### Integration Tests

```bash
# Run all Anchor integration tests (starts localnet automatically)
anchor test

# Run specific test file
anchor test --skip-local-validator -- --grep "transfer hook"
anchor test --skip-local-validator -- --grep "circuit breaker"

# Module-specific test suites
anchor test --skip-local-validator -- --grep "module 1"   # ST22
anchor test --skip-local-validator -- --grep "module 2"   # Real Estate
anchor test --skip-local-validator -- --grep "module 3"   # CORECM (incl. JOA waterfall)
```

### Key Test Scenarios

| Test | File | What It Verifies |
|---|---|---|
| All 42 controls pass | `transfer-hook.ts` | Successful transfer with valid accounts (module-agnostic) |
| Each control rejects individually | `transfer-hook.ts` | Error 6001–6042 for each violation |
| Module discriminator immutability | `transfer-hook.ts` | Module field cannot be changed after init |
| Boundary: 4.99% vs 5.00% | `transfer-hook.ts` | Wallet limit at exact threshold |
| Boundary: 30% circuit breaker | `transfer-hook.ts` | Trigger at threshold, pass below |
| Holding period: locked vs unlocked | `transfer-hook.ts` | Error 6024 before, success after |
| **M1: Common B authorization gates issuance** | `module-equity.ts` | Error 6043 when authorization expired |
| **M2: NAV reference selection** | `module-realestate.ts` | Circuit breaker uses appraisal NAV, not TWAP |
| **M2: Stale appraisal warning** | `module-realestate.ts` | Error 6044 emitted (warn-only by default) |
| **M3: Reserve freshness gate** | `module-corecm.ts` | Error 6045 when quarters_since_attestation > 2 |
| **M3: JOA waterfall execution** | `module-corecm.ts` | Distribution amount matches waterfall config |
| **M3: Distribution idempotency** | `module-corecm.ts` | Error 7014 on duplicate report distribution |
| CPMM: u128 overflow | `amm.ts` | Max values don't overflow |
| CPMM: fee accuracy | `amm.ts` | Fee within 1 raw unit of expected |
| Global Pool: no extraction | `liquidity-pool.ts` | Every possible instruction fails to reduce balance |
| Full lifecycle M1 | `e2e/full-lifecycle-m1.ts` | Mint → offer → hold → unlock → trade → fee distribution |
| Full lifecycle M2 | `e2e/full-lifecycle-m2.ts` | Mint → first appraisal → trade → reappraisal cycle |
| Full lifecycle M3 | `e2e/full-lifecycle-m3.ts` | Mint → reserve attestation → production report → JOA distribution |
| Circuit breaker recovery | `e2e/circuit-breaker.ts` | Trigger → halt → cooldown → resume |

### Fuzz Testing

```bash
# Install cargo-fuzz
cargo install cargo-fuzz

# Run fuzz targets
cd programs/transfer-hook
cargo fuzz run transfer_hook_fuzz -- -max_len=1024 -runs=100000

cd ../amm
cargo fuzz run cpmm_arithmetic_fuzz -- -max_len=512 -runs=100000
cargo fuzz run waterfall_distribution_fuzz -- -max_len=512 -runs=100000  # M3
```

### Formal Verification (Certora)

```bash
# Run all Certora specs — 8 invariants total in V10
cd specs
certoraRun no_unauthorized_minting.spec --solana            # E.1
certoraRun custody_ratio.spec --solana                      # E.2
certoraRun pool_non_extractability.spec --solana            # E.3
certoraRun hook_completeness.spec --solana                  # E.4
certoraRun fee_accuracy.spec --solana                       # E.5
certoraRun circuit_breaker.spec --solana                    # E.6
certoraRun module_discriminator_immutability.spec --solana  # E.7 (NEW in V10)
certoraRun reserve_attestation_freshness.spec --solana      # E.8 (NEW in V10, M3)

# All 8 specs must PASS before any deployment
```

### Test Coverage Report

```bash
# Generate coverage report
cargo tarpaulin --workspace --out Html
# Output: tarpaulin-report.html

# Coverage targets:
# Transfer Hook control logic: 100% (42 baseline + 3 module-conditional)
# CPMM arithmetic + waterfall distribution: 100%
# Error paths: 100%
# Oracle verification (custody + 4 module-specific): 95%+
# Governance: 90%+
```

---

## 6. Devnet Deployment

### Configure for Devnet

```bash
# Switch Solana CLI to devnet
solana config set --url devnet

# Create or use devnet deployer keypair
solana-keygen new -o ~/.config/solana/devnet-deployer.json
solana config set --keypair ~/.config/solana/devnet-deployer.json

# Fund deployer (2 SOL minimum for all programs)
solana airdrop 5
solana balance
```

### Update Anchor.toml

```toml
[provider]
cluster = "devnet"
wallet = "~/.config/solana/devnet-deployer.json"

[programs.devnet]
rwa_transfer_hook    = "<DEVNET_HOOK_PROGRAM_ID>"
rwa_amm              = "<DEVNET_AMM_PROGRAM_ID>"
rwa_liquidity_pool   = "<DEVNET_POOL_PROGRAM_ID>"
rwa_governance       = "<DEVNET_GOV_PROGRAM_ID>"
rwa_oracle_aggregator = "<DEVNET_ORACLE_PROGRAM_ID>"
```

### Deploy to Devnet

```bash
# Deploy all programs
anchor deploy --provider.cluster devnet

# Record deployed program IDs
solana program show --programs --url devnet

# Expected output:
# Program Id                                    Slot     Authority
# RWAhookDev1111111111111111111111111  285000100  <deployer>
# RWAammDev11111111111111111111111111  285000101  <deployer>
# RWApoolDev1111111111111111111111111  285000102  <deployer>
# RWAgovDev11111111111111111111111111  285000103  <deployer>
# RWAoracDev1111111111111111111111111  285000104  <deployer>
```

### Devnet Post-Deploy Verification

```bash
# Run verification script
./scripts/verify-deployment.sh devnet

# Manual spot checks
solana program show RWAhookDev1111111111111111111111111 --url devnet
```

---

## 7. Mainnet Deployment

### Pre-Deployment Checklist

Every item must be confirmed before mainnet deployment proceeds.

```
[ ] All unit tests pass (cargo test --workspace)
[ ] All integration tests pass (anchor test)
[ ] Module 1 / 2 / 3 e2e lifecycles all green
[ ] Fuzz testing: 100,000+ runs with zero crashes (incl. waterfall_distribution_fuzz)
[ ] Certora: all 8 invariants verified (E.1–E.8)
[ ] Security audit: Quantstamp — zero Critical/High findings
[ ] Security audit: Halborn — zero Critical/High findings
[ ] Security audit: OtterSec — zero Critical/High findings
[ ] Build hash matches audited source
[ ] Devnet deployment tested for 7+ days
[ ] All three module e2e flows tested on devnet
[ ] Multi-sig wallets configured:
      [ ] 5-of-9 for program upgrades
      [ ] 3-of-5 for parameter adjustment + module-authority registration
[ ] Timelock program deployed and tested
[ ] Oracle relay infrastructure tested:
      [ ] Custody relay (Empire)
      [ ] OFAC indexer
      [ ] AML bridge (Chainalysis + TRM Labs)
      [ ] Appraisal relay (M2)
      [ ] Reserve attestation relay (M3)
      [ ] Production report bridge (M3)
[ ] Empire Stock Transfer integration verified across all three modules
[ ] M2 appraiser registration multi-sig flow tested
[ ] M3 reserve engineer registration multi-sig flow tested
[ ] M3 operator registration multi-sig flow tested
[ ] Helius dedicated RPC cluster provisioned
[ ] Triton fallback RPC configured
[ ] Datadog monitoring dashboards created
[ ] PagerDuty escalation policies configured
[ ] Incident response runbooks reviewed (incl. M2 appraiser key compromise, M3 engineer/operator key compromise)
[ ] Legal Counsel sign-off on deployment
[ ] CTO sign-off on deployment
```

### Configure for Mainnet

```bash
# Switch to mainnet
solana config set --url mainnet-beta

# Use Ledger hardware wallet for deployment
solana config set --keypair usb://ledger

# Verify Ledger connection
solana balance
```

### Deployment Sequence

Programs must be deployed in this exact order due to cross-program dependencies.

```bash
# Step 1: Transfer Hook (foundation — no dependencies)
anchor deploy -p rwa_transfer_hook --provider.cluster mainnet

# Step 2: Oracle Aggregator (Transfer Hook reads oracle accounts)
anchor deploy -p rwa_oracle_aggregator --provider.cluster mainnet

# Step 3: Liquidity Pool (AMM deposits fees here)
anchor deploy -p rwa_liquidity_pool --provider.cluster mainnet

# Step 4: AMM (depends on Transfer Hook + Oracle + Pool; M3 distribute_module3 CPIs back to Oracle)
anchor deploy -p rwa_amm --provider.cluster mainnet

# Step 5: Governance (can modify params on all above)
anchor deploy -p rwa_governance --provider.cluster mainnet
```

### Transfer Upgrade Authority

After deployment, transfer upgrade authority from deployer to multi-sig.

```bash
# Transfer Hook → 5-of-9 multi-sig
solana program set-upgrade-authority <HOOK_PROGRAM_ID> \
  --new-upgrade-authority <5_OF_9_MULTISIG_ADDRESS> \
  --keypair usb://ledger

# AMM → 5-of-9 multi-sig
solana program set-upgrade-authority <AMM_PROGRAM_ID> \
  --new-upgrade-authority <5_OF_9_MULTISIG_ADDRESS> \
  --keypair usb://ledger

# Oracle Aggregator → 5-of-9 multi-sig
solana program set-upgrade-authority <ORACLE_PROGRAM_ID> \
  --new-upgrade-authority <5_OF_9_MULTISIG_ADDRESS> \
  --keypair usb://ledger

# Governance → 3-of-5 multi-sig
solana program set-upgrade-authority <GOV_PROGRAM_ID> \
  --new-upgrade-authority <3_OF_5_MULTISIG_ADDRESS> \
  --keypair usb://ledger

# Liquidity Pool → REMOVE upgrade authority (IRREVERSIBLE)
solana program set-upgrade-authority <POOL_PROGRAM_ID> \
  --final \
  --keypair usb://ledger
# WARNING: This makes the Liquidity Pool program PERMANENTLY IMMUTABLE.
# There is no undo. Confirm with CTO before executing.
```

### Verify Authority Transfer

```bash
# Verify each program's authority
for PROG in <HOOK> <AMM> <ORACLE> <GOV> <POOL>; do
  echo "Program: $PROG"
  solana program show $PROG | grep -E "Authority|Upgradeable"
done

# Expected:
# Transfer Hook:      Authority: <5-of-9 multisig>
# AMM:                Authority: <5-of-9 multisig>
# Oracle Aggregator:  Authority: <5-of-9 multisig>
# Governance:         Authority: <3-of-5 multisig>
# Liquidity Pool:     Authority: none    ← IMMUTABLE
```

---

## 8. Post-Deployment Initialization

After programs are deployed, initialize the system accounts.

### 8.1 Initialize Global Pool

One-time initialization. Seeds the Global Unified CEDEX Liquidity Pool. Settlement currency is USDC (per ADR-009).

```bash
npx ts-node scripts/initialize-pool.ts \
  --network mainnet-beta \
  --initial-seed-usdc 2000000 \
  --keypair usb://ledger
```

```typescript
// scripts/initialize-pool.ts (key operations)
const tx = await program.methods
  .initializeGlobalPool(new BN(initialSeedUsdcRaw)) // 6 decimals: 2_000_000 USDC = 2_000_000_000_000 raw
  .accounts({
    globalPool: globalPoolPda,
    quoteVault: quoteVaultAddress,
    lpMint: lpMintAddress,
    authority: wallet.publicKey,
    systemProgram: SystemProgram.programId,
  })
  .rpc();

// LP tokens are BURNED in this transaction
// After this point: no withdrawal function exists
console.log(`Global Pool initialized: ${tx}`);
console.log(`LP burned: true`);
console.log(`WARNING: Pool is now permanently locked`);
```

### 8.2 Initialize Module-Agnostic Oracle Accounts

```bash
npx ts-node scripts/initialize-oracles.ts \
  --network mainnet-beta \
  --empire-pubkey <EMPIRE_ED25519_PUBLIC_KEY> \
  --keypair usb://ledger
```

This creates:
- OFAC Oracle (global singleton): `[b"ofac-oracle"]`
- Sets initial staleness thresholds (24h cache, 48h halt)
- Registers Empire public key for Ed25519 attestation verification

### 8.3 Initialize Mint with Transfer Hook (Module-Aware)

For each new issuer onboarding. This is the most critical operation — **it is irreversible.** The `--module` flag determines which module-specific oracle PDAs are seeded after the SecurityConfig is created.

#### Module 1 (ST22 Equity)

```bash
npx ts-node scripts/initialize-mint.ts \
  --network mainnet-beta \
  --module ST22 \
  --issuer-name "ACME Corporation" \
  --symbol "ACME-ST22" \
  --decimals 9 \
  --board-resolution-hash 0xa1b2c3... \
  --authorized-shares 50000000 \
  --keypair usb://ledger
```

#### Module 2 (Real Estate)

```bash
npx ts-node scripts/initialize-mint.ts \
  --network mainnet-beta \
  --module RealEstate \
  --issuer-name "CRE Holdings 001 LLC" \
  --symbol "CRE-001-RE" \
  --decimals 9 \
  --initial-nav-usdc 95.00 \
  --appraiser-pubkey <APPRAISER_ED25519> \
  --appraisal-document-hash 0xd4e5f6... \
  --reappraisal-cadence Quarterly \
  --keypair usb://ledger
```

#### Module 3 (CORECM)

```bash
npx ts-node scripts/initialize-mint.ts \
  --network mainnet-beta \
  --module CORECM \
  --issuer-name "Permian Operator Series 001" \
  --symbol "OPER-001-CRM" \
  --decimals 9 \
  --reserve-volume-boe 2500000 \
  --reserve-category Proved \
  --engineer-pubkey <ENGINEER_ED25519> \
  --reserve-document-hash 0xa7b8c9... \
  --operator-pubkey <OPERATOR_ED25519> \
  --waterfall-config waterfall-spec.json \
  --keypair usb://ledger
```

#### Initialization Flow (`scripts/initialize-mint.ts`)

```typescript
// Step 1: Create mint with Transfer Hook extension — IRREVERSIBLE
const initHookIx = createInitializeTransferHookInstruction(
  mintKeypair.publicKey,
  authority,
  rwaTransferHookProgramId,
  TOKEN_2022_PROGRAM_ID,
);

const initMintIx = createInitializeMint2Instruction(
  mintKeypair.publicKey,
  decimals,
  mintAuthority,
  null,  // freeze authority (or Empire permanent delegate)
  TOKEN_2022_PROGRAM_ID,
);

// Step 2: Initialize SecurityConfig PDA with Module discriminator (IMMUTABLE post-init)
const initConfigTx = await hookProgram.methods
  .initializeSecurityConfig({
    module:                  Module[args.module],  // ST22 | RealEstate | CORECM — IMMUTABLE
    maxWalletPercent:        499,                  // 4.99%
    circuitBreakerThreshold: 3000,                 // 30%
    circuitBreakerCooldown:  new BN(86400),        // 24h
    priceImpactMaxBps:       200,                  // 2%
    twapWindowSecs:          1800,                 // M1 only; ignored for M2/M3
    holdingPeriodEnabled:    true,
  })
  .accounts({
    mint: mintKeypair.publicKey,
    securityConfig: securityConfigPda,
    extraAccountMetaList: extraAccountMetaListPda,
    authority: wallet.publicKey,
    systemProgram: SystemProgram.programId,
  })
  .rpc();

// Step 3: Initialize ExtraAccountMetaList (module-aware account resolution for hook)
const initMetaListTx = await hookProgram.methods
  .initializeExtraAccountMetaList()
  .accounts({
    mint: mintKeypair.publicKey,
    extraAccountMetaList: extraAccountMetaListPda,
    authority: wallet.publicKey,
    systemProgram: SystemProgram.programId,
  })
  .rpc();

// Step 4: Initialize CustodyOracle for this mint (module-agnostic)
const initOracleTx = await oracleProgram.methods
  .initializeCustodyOracle(empirePublicKey)
  .accounts({
    custodyOracle: custodyOraclePda,
    mint: mintKeypair.publicKey,
    authority: wallet.publicKey,
    systemProgram: SystemProgram.programId,
  })
  .rpc();

// Step 5: Initialize MODULE-SPECIFIC oracle PDA(s)
switch (args.module) {
  case 'ST22': {
    // M1 — CommonBAuthAccount with initial board-approved authorization
    await oracleProgram.methods
      .initializeCommonBAuth({
        authorizedShares:    new BN(args.authorizedShares),
        boardResolutionRef:  args.boardResolutionHash,
        validityWindowSecs:  new BN(31_536_000),     // 1 year default
      })
      .accounts({
        commonBAuthAccount: commonBAuthPda,
        mint: mintKeypair.publicKey,
        authority: wallet.publicKey,
        systemProgram: SystemProgram.programId,
      })
      .rpc();
    break;
  }
  case 'RealEstate': {
    // M2 — AppraisalOracle seeded with the initial appraisal
    await oracleProgram.methods
      .initializeAppraisalOracle({
        attestedNav:       toUsdcRaw(args.initialNavUsdc),
        appraiserPubkey:   new PublicKey(args.appraiserPubkey),
        documentHash:      args.appraisalDocumentHash,
        cadence:           ReappraisalCadence[args.reappraisalCadence],
      })
      .accounts({
        appraisalOracle: appraisalOraclePda,
        securityConfig: securityConfigPda,
        mint: mintKeypair.publicKey,
        authority: wallet.publicKey,
        systemProgram: SystemProgram.programId,
      })
      .rpc();
    break;
  }
  case 'CORECM': {
    // M3 — ReserveOracle seeded with initial SPE-PRMS attestation
    await oracleProgram.methods
      .initializeReserveOracle({
        reserveVolumeBoe: new BN(args.reserveVolumeBoe),
        reserveCategory:  ReserveCategory[args.reserveCategory],
        engineerPubkey:   new PublicKey(args.engineerPubkey),
        documentHash:     args.reserveDocumentHash,
      })
      .accounts({
        reserveOracle: reserveOraclePda,
        mint: mintKeypair.publicKey,
        authority: wallet.publicKey,
        systemProgram: SystemProgram.programId,
      })
      .rpc();

    // M3 — WaterfallAccount with operator pubkey and JOA-encoded waterfall layers
    const waterfallConfig = JSON.parse(fs.readFileSync(args.waterfallConfig, 'utf-8'));
    await ammProgram.methods
      .initializeWaterfall({
        operatorPubkey: new PublicKey(args.operatorPubkey),
        config: waterfallConfig,
      })
      .accounts({
        waterfallAccount: waterfallPda,
        mint: mintKeypair.publicKey,
        authority: wallet.publicKey,
        systemProgram: SystemProgram.programId,
      })
      .rpc();
    break;
  }
}

console.log(`Mint created: ${mintKeypair.publicKey.toBase58()}`);
console.log(`Module: ${args.module}`);
console.log(`Transfer Hook: PERMANENTLY ATTACHED`);
console.log(`SecurityConfig: ${securityConfigPda.toBase58()}`);
console.log(`CustodyOracle: ${custodyOraclePda.toBase58()}`);
if (args.module === 'ST22')       console.log(`CommonBAuthAccount: ${commonBAuthPda.toBase58()}`);
if (args.module === 'RealEstate') console.log(`AppraisalOracle: ${appraisalOraclePda.toBase58()}`);
if (args.module === 'CORECM')     console.log(`ReserveOracle: ${reserveOraclePda.toBase58()}, WaterfallAccount: ${waterfallPda.toBase58()}`);
```

### 8.4 Initialize CEDEX Trading Pool

After mint creation and Empire custody deposit confirmed. The pool inherits the mint's `module` discriminator from `SecurityConfig`. M3 pools additionally read from `WaterfallAccount` for distribution operations.

```bash
# Module 1 / 2 / 3 pool initialization is the same command — module is inherited
npx ts-node scripts/initialize-trading-pool.ts \
  --network mainnet-beta \
  --mint <RWA_TOKENS_MINT_ADDRESS> \
  --initial-quote-usdc 250000 \
  --initial-tokens 100000000000 \
  --keypair usb://ledger
```

### 8.5 Start Oracle Relay Services

```bash
# Module-agnostic relays
pm2 start oracle-services/custody-relay.js   --name custody-relay   --env production
pm2 start oracle-services/ofac-indexer.js    --name ofac-indexer    --env production
pm2 start oracle-services/aml-bridge.js      --name aml-bridge      --env production

# Module-specific relays
pm2 start oracle-services/appraisal-relay.js          --name appraisal-relay          --env production  # M2
pm2 start oracle-services/reserve-relay.js            --name reserve-relay            --env production  # M3
pm2 start oracle-services/production-report-bridge.js --name production-report-bridge --env production  # M3

# Verify all services running
pm2 status
```

The M2 `appraisal-relay` listens for appraiser-signed attestations submitted via the platform's appraiser portal and anchors them on-chain via `update_property_appraisal`. The M3 `reserve-relay` does the same for reserve engineers via `update_reserve_attestation`. The M3 `production-report-bridge` accepts operator-signed production reports via `ingest_production_report`, which in turn CPIs into `rwa_amm::distribute_module3` to execute the JOA waterfall.

---

## 9. Verification Procedures

Run after every deployment (devnet or mainnet).

### Automated Verification Script

```bash
#!/bin/bash
# scripts/verify-deployment.sh
CLUSTER=${1:-mainnet-beta}

echo "=== RWA Tokens Deployment Verification ==="
echo "Cluster: $CLUSTER"
echo ""

# 1. Verify all 5 programs deployed
echo "--- Program Deployment ---"
for PROG in $HOOK_ID $AMM_ID $POOL_ID $GOV_ID $ORACLE_ID; do
  STATUS=$(solana program show $PROG --url $CLUSTER 2>&1)
  if echo "$STATUS" | grep -q "Program Id"; then
    echo "  ✓ $PROG — deployed"
  else
    echo "  ✗ $PROG — NOT FOUND"
    exit 1
  fi
done

# 2. Verify upgrade authorities
echo ""
echo "--- Upgrade Authorities ---"
echo "  Transfer Hook: $(solana program show $HOOK_ID --url $CLUSTER | grep Authority)"
echo "  AMM:           $(solana program show $AMM_ID --url $CLUSTER | grep Authority)"
echo "  Liquidity Pool:$(solana program show $POOL_ID --url $CLUSTER | grep Authority)"
echo "  Governance:    $(solana program show $GOV_ID --url $CLUSTER | grep Authority)"
echo "  Oracle:        $(solana program show $ORACLE_ID --url $CLUSTER | grep Authority)"

# 3. Verify Transfer Hook on mint
echo ""
echo "--- Transfer Hook Verification ---"
MINT_DATA=$(solana account $MINT_ADDRESS --url $CLUSTER --output json)
HOOK_PROGRAM=$(echo $MINT_DATA | jq -r '.data.parsed.info.extensions[] | select(.extension == "transferHook") | .state.programId')
if [ "$HOOK_PROGRAM" == "$HOOK_ID" ]; then
  echo "  ✓ Transfer Hook attached: $HOOK_PROGRAM"
else
  echo "  ✗ Transfer Hook MISSING or WRONG"
  exit 1
fi

# 4. Verify SecurityConfig PDA + Module discriminator
echo ""
echo "--- SecurityConfig ---"
CONFIG_DATA=$(anchor account rwa_transfer_hook SecurityConfig $SECURITY_CONFIG_PDA --provider.cluster $CLUSTER)
MODULE=$(echo $CONFIG_DATA | jq -r '.module')
echo "  Module:           $MODULE"
echo "  Schema version:   $(echo $CONFIG_DATA | jq '.version')"  # expect 10
echo "  Max wallet %:     $(echo $CONFIG_DATA | jq '.maxWalletPercent') bps"
echo "  Price impact:     $(echo $CONFIG_DATA | jq '.priceImpactMaxBps') bps"
echo "  CB threshold:     $(echo $CONFIG_DATA | jq '.circuitBreakerThreshold') bps"
echo "  Holding period enabled: $(echo $CONFIG_DATA | jq '.holdingPeriodConfig.enabled')"

# 5. Verify Custody Oracle updating
echo ""
echo "--- Custody Oracle ---"
ORACLE_DATA=$(anchor account rwa_oracle_aggregator CustodyOracle $CUSTODY_ORACLE_PDA --provider.cluster $CLUSTER)
ORACLE_SLOT=$(echo $ORACLE_DATA | jq '.attestationSlot')
CURRENT_SLOT=$(solana slot --url $CLUSTER)
SLOT_AGE=$((CURRENT_SLOT - ORACLE_SLOT))
echo "  Oracle slot: $ORACLE_SLOT"
echo "  Current slot: $CURRENT_SLOT"
echo "  Age: $SLOT_AGE slots"
if [ $SLOT_AGE -le 5 ]; then
  echo "  ✓ Oracle is FRESH"
else
  echo "  ⚠ Oracle is STALE ($SLOT_AGE slots behind)"
fi

# 6. Verify MODULE-SPECIFIC oracle PDA based on Module discriminator
echo ""
echo "--- Module-Specific Oracle ---"
case $MODULE in
  ST22)
    DISP=$(anchor account rwa_oracle_aggregator CommonBAuthAccount $COMMON_B_AUTH_PDA --provider.cluster $CLUSTER | jq -r '.disposition')
    echo "  CommonBAuthAccount disposition: $DISP"
    [ "$DISP" == "Active" ] && echo "  ✓ M1 authorization Active" || echo "  ✗ M1 authorization NOT ACTIVE"
    ;;
  RealEstate)
    NEXT=$(anchor account rwa_oracle_aggregator AppraisalOracle $APPRAISAL_ORACLE_PDA --provider.cluster $CLUSTER | jq '.nextReappraisalAt')
    NOW=$(date +%s)
    if [ $NEXT -gt $NOW ]; then echo "  ✓ M2 next reappraisal in future ($((NEXT - NOW))s)"; else echo "  ⚠ M2 reappraisal OVERDUE"; fi
    ;;
  CORECM)
    Q=$(anchor account rwa_oracle_aggregator ReserveOracle $RESERVE_ORACLE_PDA --provider.cluster $CLUSTER | jq '.quartersSinceAttestation')
    echo "  ReserveOracle quarters_since_attestation: $Q"
    [ $Q -le 2 ] && echo "  ✓ M3 attestation within freshness window" || echo "  ✗ M3 ATTESTATION STALE — Error 6045 will trigger"
    ;;
esac

# 7. Verify Global Pool LP burned
echo ""
echo "--- Global Pool ---"
POOL_DATA=$(anchor account rwa_liquidity_pool GlobalPool $GLOBAL_POOL_PDA --provider.cluster $CLUSTER)
LP_BURNED=$(echo $POOL_DATA | jq '.lpBurned')
echo "  LP burned: $LP_BURNED"
if [ "$LP_BURNED" == "true" ]; then
  echo "  ✓ LP tokens burned — pool permanently locked"
else
  echo "  ✗ LP NOT BURNED — CRITICAL ERROR"
  exit 1
fi

# 8. Verify Pool program is immutable
POOL_AUTH=$(solana program show $POOL_ID --url $CLUSTER | grep "Authority" | awk '{print $2}')
if [ "$POOL_AUTH" == "none" ]; then
  echo "  ✓ Liquidity Pool program: IMMUTABLE (no upgrade authority)"
else
  echo "  ✗ Liquidity Pool has upgrade authority: $POOL_AUTH — SHOULD BE NONE"
  exit 1
fi

echo ""
echo "=== Verification COMPLETE ==="
```

### Manual Verification Commands

```bash
# Verify Transfer Hook is attached to a mint
solana account <MINT_ADDRESS> --output json | \
  jq '.data.parsed.info.extensions[] | select(.extension == "transferHook")'

# Verify SecurityConfig exists, module discriminator set, schema v10
anchor account rwa_transfer_hook SecurityConfig \
  --provider.cluster mainnet | jq '{module, version, mint}'

# Verify Custody Oracle is updating (should be within 1-2 slots)
anchor account rwa_oracle_aggregator CustodyOracle \
  --provider.cluster mainnet

# Verify M1 Common B authorization
anchor account rwa_oracle_aggregator CommonBAuthAccount \
  --provider.cluster mainnet | jq '{authorizedShares, disposition, validityWindowSecs}'

# Verify M2 appraisal oracle freshness
anchor account rwa_oracle_aggregator AppraisalOracle \
  --provider.cluster mainnet | jq '{attestedNav, appraisalDate, nextReappraisalAt, signatureValid}'

# Verify M3 reserve attestation freshness
anchor account rwa_oracle_aggregator ReserveOracle \
  --provider.cluster mainnet | jq '{reserveVolumeBoe, reserveCategory, quartersSinceAttestation}'

# Verify a transfer triggers all 42 controls + module-conditional check (devnet only)
spl-token transfer <MINT> 1 <RECIPIENT> \
  --program-id TokenzQdBNbLqP5VEhdkAS6EPFLC1PHnBqCXEpPxuEb \
  --url devnet

# Verify Global Pool balance only increases
# (Run before and after a test trade)
anchor account rwa_liquidity_pool GlobalPool --provider.cluster mainnet
```

---

## 10. Monitoring Setup

### Datadog Integration

```bash
# Install Datadog agent
DD_API_KEY=<YOUR_KEY> bash -c \
  "$(curl -L https://s3.amazonaws.com/dd-agent/scripts/install_script.sh)"

# Configure custom metrics
./scripts/monitoring-setup.sh
```

### Key Dashboards

| Dashboard | Metrics | Alert Threshold |
|---|---|---|
| **Transfer Hook** | Control pass/fail rate, latency per control, error code distribution (incl. 6043 / 6044 / 6045) | Any Error 6001 (custody) → P0; Error 6045 (M3 reserve stale) → P0 |
| **CEDEX Trading** | Order volume per module, fill rate, pre-flight rejection rate, avg latency | Fill rate < 90% → P1 |
| **Oracle Health** | Attestation freshness (slot age), OFAC staleness, AML cache age, M2 cadence countdown, M3 quarters_since_attestation | Custody > 5 slots stale → P0; M3 quarters ≥ 2 → P0 |
| **Module-Specific Oracles** | M1 disposition flips, M2 NAV deltas per cycle, M3 production-to-distribution lag | M1 disposition → Expired → P0; M2 NAV change > 25% → P1; M3 distribution failure → P0 |
| **Circuit Breakers** | Active breakers per module, trigger count, cooldown status | Any global breaker → P1 |
| **RPC Performance** | Request latency, error rate, sendTx throughput | Latency > 500ms → P2 |
| **Global Pool** | Total deposited, fee deposit count, balance (should only increase), per-module deposit breakdown | Balance decrease → P0 |

### PagerDuty Escalation

| Severity | Response SLA | Escalation |
|---|---|---|
| P0 | 15 minutes | CTO + Legal Counsel + all multi-sig holders |
| P1 | 1 hour | CTO + DevOps lead |
| P2 | 4 hours | On-call engineer |
| P3 | 24 hours | On-call engineer |

### Health Check Endpoint

```bash
# Automated health check (runs every 60 seconds)
curl -s https://api.cedex.market/v1/health | jq '.oracle_status, .module_status'
# All oracles should show "healthy"; all modules "operational"
```

---

## 11. Upgrade Procedures

### Parameter Update (48h Timelock)

```bash
# 1. Create governance proposal
npx ts-node scripts/governance/create-proposal.ts \
  --type parameter_adjustment \
  --target rwa_transfer_hook \
  --param price_impact_max_bps \
  --value 300 \
  --keypair usb://ledger

# 2. Wait for voting period (≥48h) and confirmation

# 3. Execute after timelock
npx ts-node scripts/governance/execute-proposal.ts \
  --proposal-id <PROPOSAL_ID> \
  --keypair usb://ledger
```

### Program Upgrade (24h Timelock + 5-of-9)

```bash
# 1. Build new version
anchor build -p rwa_transfer_hook

# 2. Verify build hash matches audited source
sha256sum target/deploy/rwa_transfer_hook.so

# 3. Run all 8 Certora specs on new code
certoraRun specs/*.spec --solana
# ALL 8 MUST PASS

# 4. Create upgrade proposal (requires 66.67% supermajority)
npx ts-node scripts/governance/propose-upgrade.ts \
  --program rwa_transfer_hook \
  --buffer <BUFFER_ADDRESS> \
  --audit-attestation <AUDIT_HASH>

# 5. Collect 5-of-9 multi-sig signatures
# (coordinated via secure channel — each signer on separate Ledger device)

# 6. Execute after 24h timelock
solana program deploy target/deploy/rwa_transfer_hook.so \
  --program-id <HOOK_PROGRAM_ID> \
  --upgrade-authority <5_OF_9_MULTISIG> \
  --keypair usb://ledger
```

---

## 12. Rollback

### Program Rollback (Emergency)

If a deployed upgrade introduces a critical issue:

```bash
# 1. Identify the previous buffer address from deployment logs
PREVIOUS_BUFFER=<PREVIOUS_PROGRAM_BUFFER>

# 2. Deploy previous version (requires same multi-sig threshold)
solana program deploy $PREVIOUS_BUFFER \
  --program-id <PROGRAM_ID> \
  --upgrade-authority <5_OF_9_MULTISIG>

# 3. Verify rollback
solana program show <PROGRAM_ID>
sha256sum <PROGRAM_ID_BINARY>  # Compare with known-good hash
```

### Emergency Halt (No Rollback Needed)

If immediate action is needed before a rollback can be coordinated:

```bash
# Control 42: Regulatory freeze on affected mint
# Requires: Legal Counsel authorization + 3-of-5 multi-sig
npx ts-node scripts/emergency/regulatory-freeze.ts \
  --mint <AFFECTED_MINT> \
  --freeze true \
  --keypair usb://ledger
```

### Module-Specific Emergency Procedures

| Scenario | Procedure |
|---|---|
| **M2 appraiser key compromise** | Revoke appraiser key via 3-of-5 multi-sig (`scripts/emergency/revoke-appraiser.ts`); trigger emergency reappraisal by alternate appraiser |
| **M3 reserve engineer key compromise** | Revoke engineer key via 3-of-5 multi-sig (`scripts/emergency/revoke-engineer.ts`); trigger emergency re-attestation by alternate engineer |
| **M3 operator key compromise** | Revoke operator key via 3-of-5 multi-sig (`scripts/emergency/revoke-operator.ts`); transfer signing authority to authorized successor |
| **M1 Common B authorization expired before renewal** | Issuer board-resolution renewal → multi-sig anchors new authorization via `update_common_b_auth`; secondary trading is unaffected during the window (Error 6043 only blocks new issuance) |
| **M3 reserve attestation > 2 quarters stale** | Schedule emergency engagement with reserve engineer; all transfers on the affected mint are halted until fresh attestation anchored (Error 6045 — protocol-enforced, no override) |

### What Cannot Be Rolled Back

| Action | Reversible? | Why |
|---|---|---|
| Transfer Hook attachment to mint | **No** | SPL Token-2022 standard — permanent |
| Module discriminator on `SecurityConfig` | **No** | Certora invariant E.7 — immutable post-init |
| Global Pool LP burn | **No** | LP mint authority set to None |
| Liquidity Pool program removal of upgrade authority | **No** | `--final` flag is permanent |
| On-chain compliance audit trail | **No** | Immutable Solana ledger |

---

## 13. Environment Reference

### Mainnet Configuration

```toml
# Anchor.toml
[provider]
cluster = "mainnet-beta"
wallet = "usb://ledger"

[programs.mainnet]
rwa_transfer_hook    = "<MAINNET_HOOK_ID>"
rwa_amm              = "<MAINNET_AMM_ID>"
rwa_liquidity_pool   = "<MAINNET_POOL_ID>"
rwa_governance       = "<MAINNET_GOV_ID>"
rwa_oracle_aggregator = "<MAINNET_ORACLE_ID>"
```

### RPC Configuration

| Parameter | Mainnet | Devnet |
|---|---|---|
| Primary RPC | Helius dedicated cluster | Helius shared devnet |
| Fallback RPC | Triton backup | Solana public devnet |
| WebSocket | Helius enhanced WebSocket | Helius devnet WebSocket |
| Commitment | `confirmed` reads / `finalized` settlement | `confirmed` |
| Priority fee | Dynamic (Jito tip) | None |
| Max retries | 3 (exponential backoff: 1s, 2s, 4s) | 3 |

### Environment Variables

```bash
# .env.mainnet
SOLANA_CLUSTER=mainnet-beta
RPC_ENDPOINT=https://mainnet.helius-rpc.com/?api-key=<KEY>
WS_ENDPOINT=wss://mainnet.helius-rpc.com/?api-key=<KEY>
FALLBACK_RPC=https://rwa-triton.rpcpool.com
JITO_ENABLED=true
JITO_TIP_ACCOUNT=<JITO_TIP_ACCOUNT>

# Module-agnostic oracle relays
EMPIRE_API_ENDPOINT=https://api.empirestocktransfer.com/v1
EMPIRE_ED25519_PUBKEY=<EMPIRE_PUBLIC_KEY>
OFAC_API_ENDPOINT=https://api.treasury.gov/ofac/sdn
CHAINALYSIS_API_KEY=<KEY>
TRM_API_KEY=<KEY>
PYTH_PRICE_FEED=<FEED_ID>

# Module-specific relays
APPRAISAL_PORTAL_ENDPOINT=https://appraisers.rwatokens.net/api/v1   # M2
RESERVE_PORTAL_ENDPOINT=https://engineers.rwatokens.net/api/v1     # M3
OPERATOR_PORTAL_ENDPOINT=https://operators.rwatokens.net/api/v1    # M3

# Monitoring
DATADOG_API_KEY=<KEY>
PAGERDUTY_ROUTING_KEY=<KEY>

# Program IDs (placeholders — replace with mainnet values before launch)
HOOK_PROGRAM_ID=<MAINNET_HOOK_ID>
AMM_PROGRAM_ID=<MAINNET_AMM_ID>
POOL_PROGRAM_ID=<MAINNET_POOL_ID>
GOV_PROGRAM_ID=<MAINNET_GOV_ID>
ORACLE_PROGRAM_ID=<MAINNET_ORACLE_ID>
```

---

## 14. Troubleshooting

### Build Failures

| Error | Cause | Fix |
|---|---|---|
| `anchor build` fails with BPF error | Wrong Solana CLI version | `solana-install init 1.18.x` |
| `cargo build` linking errors | Missing system deps | `sudo apt install libudev-dev pkg-config libssl-dev` |
| IDL generation mismatch | Stale Anchor cache | `anchor clean && anchor build` |
| Program too large (>BPF limit) | Exceeds 10MB BPF program size | Enable `overflow-checks = false` in release profile, optimize with `opt-level = "z"` |

### Deployment Failures

| Error | Cause | Fix |
|---|---|---|
| `Insufficient funds` | Deployer wallet underfunded | Add SOL. Mainnet deployment needs ~5 SOL per program. |
| `Program already exists` | Program ID collision | Use `anchor keys list` to verify, or generate new keypair |
| `Custom program error: 0x0` | Uninitialized account | Run initialization scripts (Section 8) |
| `TransactionExpiredBlockheightExceeded` | Solana congestion | Retry with higher priority fee. Use Jito for mainnet. |

### Runtime Errors

| Error | Code | Cause | Fix |
|---|---|---|---|
| `CustodyOracleUnavailable` | 6002 | Oracle relay not running or RPC issue | Check `pm2 status custody-relay`. Verify RPC connectivity. |
| `OfacOracleStale` | 6005 | OFAC indexer behind | Check `pm2 status ofac-indexer`. Verify Treasury API access. |
| `CommonBAuthInactive` | 6043 | M1 board authorization expired or pending renewal | Issuer must anchor new authorization via `update_common_b_auth`. Secondary trading is unaffected. |
| `AppraisalStaleWarning` | 6044 | M2 appraisal cycle past `next_reappraisal_at` | Schedule appraiser; warn-only by default. Operator may configure halt. |
| `ReserveAttestationStale` | 6045 | M3 `quarters_since_attestation > 2` | Schedule reserve engineer. All transfers halted on the affected mint until fresh attestation anchored. |
| `ModuleMismatch` | 7011 | Instruction routed to wrong-module pool / mint | Verify SecurityConfig.module matches expected; check ExtraAccountMetaList resolution |
| `OracleSignatureInvalid` | 7012 | Module-specific oracle Ed25519 verification failed | Verify registered signer pubkey on-chain; rotate key via 3-of-5 multi-sig if compromised |
| `WaterfallConfigInvalid` | 7013 | M3 waterfall layers don't sum to 10000 bps | Re-validate `waterfall-spec.json`; redeploy via `initialize-waterfall.ts` (only allowed at mint init) |
| `DistributionAlreadyExecuted` | 7014 | M3 production report ID already triggered distribution | Idempotent — original distribution stands. Use a new `report_id` for next period. |
| `AccountNotFound` | — | PDA not initialized | Run `initialize-oracles.ts`, `initialize-mint.ts`, or module-specific initialization |
| `InstructionError: PrivilegeEscalation` | — | CPI authority mismatch | Verify PDA seeds and bump in `initialize_extra_account_meta_list` |

### Oracle Issues

| Symptom | Diagnosis | Resolution |
|---|---|---|
| All transfers failing with 6002 | Custody oracle stale | Restart custody relay: `pm2 restart custody-relay` |
| OFAC false positives | SDN list parsing error | Check OFAC indexer logs. Re-index: `pm2 restart ofac-indexer --update-env` |
| AML scores all returning 0 | API key expired | Rotate Chainalysis/TRM API keys in `.env` |
| M2 appraisal not updating | Appraisal relay not running or appraiser portal unreachable | `pm2 status appraisal-relay`; verify `APPRAISAL_PORTAL_ENDPOINT` |
| M3 reserve attestation not updating | Reserve relay not running or engineer portal unreachable | `pm2 status reserve-relay`; verify `RESERVE_PORTAL_ENDPOINT` |
| M3 production report submitted but no distribution | Production report bridge not invoking AMM CPI | Check `production-report-bridge` logs; verify `WaterfallAccount` is initialized for the mint |
| Circuit breaker stuck active | Cooldown not expiring | Check `SecurityConfig.circuit_breaker_triggered_at` vs current time. If bug: governance parameter reset. |

---

## Related Documentation

- [[Smart Contract Reference V10](https://claude.ai/chat/Smart-Contract-Reference)](Smart-Contract-Reference) — Program instructions, accounts, error codes
- [[Security Model V10](https://claude.ai/chat/Security-Model)](Security-Model) — Threat model, key management, incident response
- [[SDK Reference V10](https://claude.ai/chat/SDK-Reference)](SDK-Reference) — TypeScript SDK methods and module-aware client interface
- [[CEDEX API Reference V10](https://claude.ai/chat/CEDEX-API-Reference)](CEDEX-API-Reference) — Trading venue API specification
- [[Architecture Decision Records V10](https://claude.ai/chat/Architecture-Decisions)](Architecture-Decisions) — Engineering decisions including ADR-011 (Three-Module Architecture)
- [[Network Configuration](https://claude.ai/chat/Network-Configuration)](Network-Configuration) — Program addresses, RPC endpoints
- [[Testing Guide](https://claude.ai/chat/Testing-Guide)](Testing-Guide) — Detailed test procedures and coverage targets

---

*RWA Tokens Deployment Guide · V10.0 · May 2026 · Groovy Company, Inc.*