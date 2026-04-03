# OTCM Protocol Deployment Guide

**Build · Deploy · Verify · Monitor**

Step-by-step procedures for building, deploying, and verifying all five OTCM Protocol on-chain programs — from local development through mainnet production. This guide is the authoritative reference for contributors, auditors reproducing builds, and the operations team executing deployments.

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

---

## 2. Repository Structure

```
otcm-protocol/
├── Anchor.toml                    # Anchor workspace configuration
├── Cargo.toml                     # Rust workspace root
├── package.json                   # Node.js dependencies
├── programs/
│   ├── transfer-hook/             # otcm_transfer_hook — 42 security controls
│   │   ├── Cargo.toml
│   │   └── src/
│   │       ├── lib.rs
│   │       ├── instructions/
│   │       ├── state/
│   │       ├── errors.rs
│   │       └── utils/
│   ├── amm/                       # otcm_amm — CPMM engine
│   │   ├── Cargo.toml
│   │   └── src/
│   ├── liquidity-pool/            # otcm_liquidity_pool — Global Pool (IMMUTABLE)
│   │   ├── Cargo.toml
│   │   └── src/
│   ├── governance/                # otcm_governance
│   │   ├── Cargo.toml
│   │   └── src/
│   └── oracle-aggregator/         # otcm_oracle_aggregator
│       ├── Cargo.toml
│       └── src/
├── tests/
│   ├── transfer-hook.ts           # Integration tests
│   ├── amm.ts
│   ├── liquidity-pool.ts
│   ├── governance.ts
│   ├── oracle.ts
│   └── e2e/
│       ├── full-lifecycle.ts      # End-to-end: mint → offer → hold → trade
│       └── circuit-breaker.ts     # Circuit breaker trigger/recovery
├── sdk/                           # @otcm-protocol/sdk TypeScript package
├── scripts/
│   ├── deploy-devnet.sh
│   ├── deploy-mainnet.sh
│   ├── initialize-mint.ts
│   ├── initialize-pool.ts
│   ├── initialize-oracles.ts
│   ├── verify-deployment.sh
│   └── monitoring-setup.sh
├── migrations/                    # Anchor migration scripts
├── specs/                         # Certora formal verification specs
│   ├── no_unauthorized_minting.spec
│   ├── custody_ratio.spec
│   ├── pool_non_extractability.spec
│   ├── hook_completeness.spec
│   ├── fee_accuracy.spec
│   └── circuit_breaker.spec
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
git clone https://github.com/otcm-protocol/otcm-protocol.git
cd otcm-protocol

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
# target/deploy/otcm_transfer_hook.so
# target/deploy/otcm_amm.so
# target/deploy/otcm_liquidity_pool.so
# target/deploy/otcm_governance.so
# target/deploy/otcm_oracle_aggregator.so

# IDL outputs:
# target/idl/otcm_transfer_hook.json
# target/idl/otcm_amm.json
# target/idl/otcm_liquidity_pool.json
# target/idl/otcm_governance.json
# target/idl/otcm_oracle_aggregator.json
```

### Verify Build Determinism

Reproducible builds ensure auditors can verify the deployed bytecode matches the source code.

```bash
# Record build hash
sha256sum target/deploy/otcm_transfer_hook.so
# Expected: deterministic hash for given source + toolchain

# Compare with known hash (published in release notes)
echo "a1b2c3d4... target/deploy/otcm_transfer_hook.so" | sha256sum --check
```

### Build Individual Programs

```bash
# Build only the Transfer Hook
anchor build -p otcm_transfer_hook

# Build only the AMM
anchor build -p otcm_amm
```

### Verify IDL Generation

```bash
# Confirm IDL matches program
anchor idl parse --file programs/transfer-hook/src/lib.rs > /tmp/parsed_idl.json
diff target/idl/otcm_transfer_hook.json /tmp/parsed_idl.json
# Should show no differences
```

---

## 5. Testing

### Unit Tests

```bash
# Run all Rust unit tests
cargo test --workspace

# Run tests for a specific program
cargo test -p otcm-transfer-hook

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
```

### Key Test Scenarios

| Test | File | What It Verifies |
|---|---|---|
| All 42 controls pass | `transfer-hook.ts` | Successful transfer with valid accounts |
| Each control rejects individually | `transfer-hook.ts` | Error 6001–6042 for each violation |
| Boundary: 4.99% vs 5.00% | `transfer-hook.ts` | Wallet limit at exact threshold |
| Boundary: 30% circuit breaker | `transfer-hook.ts` | Trigger at threshold, pass below |
| Holding period: locked vs unlocked | `transfer-hook.ts` | Error 6024 before, success after |
| CPMM: u128 overflow | `amm.ts` | Max values don't overflow |
| CPMM: fee accuracy | `amm.ts` | Fee within 1 lamport of expected |
| Global Pool: no extraction | `liquidity-pool.ts` | Every possible instruction fails to reduce balance |
| Full lifecycle | `e2e/full-lifecycle.ts` | Mint → offer → hold → unlock → trade → fee distribution |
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
```

### Formal Verification (Certora)

```bash
# Run all Certora specs
cd specs
certoraRun no_unauthorized_minting.spec --solana
certoraRun custody_ratio.spec --solana
certoraRun pool_non_extractability.spec --solana
certoraRun hook_completeness.spec --solana
certoraRun fee_accuracy.spec --solana
certoraRun circuit_breaker.spec --solana

# All 6 specs must PASS before any deployment
```

### Test Coverage Report

```bash
# Generate coverage report
cargo tarpaulin --workspace --out Html
# Output: tarpaulin-report.html

# Coverage targets:
# Transfer Hook control logic: 100%
# CPMM arithmetic: 100%
# Error paths: 100%
# Oracle verification: 95%+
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
otcm_transfer_hook = "DEVNET_HOOK_PROGRAM_ID"
otcm_amm = "DEVNET_AMM_PROGRAM_ID"
otcm_liquidity_pool = "DEVNET_POOL_PROGRAM_ID"
otcm_governance = "DEVNET_GOV_PROGRAM_ID"
otcm_oracle_aggregator = "DEVNET_ORACLE_PROGRAM_ID"
```

### Deploy to Devnet

```bash
# Deploy all programs
anchor deploy --provider.cluster devnet

# Record deployed program IDs
solana program show --programs --url devnet

# Expected output:
# Program Id                                    Slot     Authority
# OTCMhookDev111111111111111111111111  285000100  <deployer>
# OTCMammDev1111111111111111111111111  285000101  <deployer>
# OTCMpoolDev111111111111111111111111  285000102  <deployer>
# OTCMgovDev1111111111111111111111111  285000103  <deployer>
# OTCMoracDev111111111111111111111111  285000104  <deployer>
```

### Devnet Post-Deploy Verification

```bash
# Run verification script
./scripts/verify-deployment.sh devnet

# Manual spot checks
solana program show OTCMhookDev111111111111111111111111 --url devnet
```

---

## 7. Mainnet Deployment

### Pre-Deployment Checklist

Every item must be confirmed before mainnet deployment proceeds.

```
[ ] All unit tests pass (cargo test --workspace)
[ ] All integration tests pass (anchor test)
[ ] Fuzz testing: 100,000+ runs with zero crashes
[ ] Certora: all 6 invariants verified
[ ] Security audit: Quantstamp — zero Critical/High findings
[ ] Security audit: Halborn — zero Critical/High findings
[ ] Security audit: OtterSec — zero Critical/High findings
[ ] Build hash matches audited source
[ ] Devnet deployment tested for 7+ days
[ ] Multi-sig wallet configured (5-of-9 for upgrades, 3-of-5 for params)
[ ] Timelock program deployed and tested
[ ] Oracle relay infrastructure tested
[ ] Empire Stock Transfer integration verified
[ ] Helius dedicated RPC cluster provisioned
[ ] Triton fallback RPC configured
[ ] Datadog monitoring dashboards created
[ ] PagerDuty escalation policies configured
[ ] Incident response runbooks reviewed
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
anchor deploy -p otcm_transfer_hook --provider.cluster mainnet

# Step 2: Oracle Aggregator (Transfer Hook reads oracle accounts)
anchor deploy -p otcm_oracle_aggregator --provider.cluster mainnet

# Step 3: Liquidity Pool (AMM deposits fees here)
anchor deploy -p otcm_liquidity_pool --provider.cluster mainnet

# Step 4: AMM (depends on Transfer Hook + Oracle + Pool)
anchor deploy -p otcm_amm --provider.cluster mainnet

# Step 5: Governance (can modify params on all above)
anchor deploy -p otcm_governance --provider.cluster mainnet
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

One-time initialization. Seeds the Global Unified CEDEX Liquidity Pool.

```bash
npx ts-node scripts/initialize-pool.ts \
  --network mainnet-beta \
  --initial-seed-sol 50000 \
  --keypair usb://ledger
```

```typescript
// scripts/initialize-pool.ts (key operations)
const tx = await program.methods
  .initializeGlobalPool(new BN(initialSeedLamports))
  .accounts({
    globalPool: globalPoolPda,
    solVault: solVaultAddress,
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

### 8.2 Initialize Oracle Accounts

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

### 8.3 Initialize ST22 Mint with Transfer Hook

For each new issuer onboarding. This is the most critical operation — **it is irreversible.**

```bash
npx ts-node scripts/initialize-mint.ts \
  --network mainnet-beta \
  --issuer-name "ACME Corporation" \
  --symbol "ACME-ST22" \
  --decimals 9 \
  --keypair usb://ledger
```

```typescript
// scripts/initialize-mint.ts (key operations)

// Step 1: Create mint with Transfer Hook extension — IRREVERSIBLE
const initHookIx = createInitializeTransferHookInstruction(
  mintKeypair.publicKey,
  authority,
  otcmTransferHookProgramId,
  TOKEN_2022_PROGRAM_ID,
);

const initMintIx = createInitializeMint2Instruction(
  mintKeypair.publicKey,
  decimals,
  mintAuthority,
  null,  // freeze authority (or Empire permanent delegate)
  TOKEN_2022_PROGRAM_ID,
);

// Step 2: Initialize SecurityConfig PDA
const initConfigTx = await hookProgram.methods
  .initializeSecurityConfig({
    maxWalletPercent: 499,           // 4.99%
    circuitBreakerThreshold: 3000,   // 30%
    circuitBreakerCooldown: new BN(86400),  // 24h
    priceImpactMaxBps: 200,          // 2%
    twapWindowSecs: 1800,            // 30 min
    holdingPeriodEnabled: true,
  })
  .accounts({
    mint: mintKeypair.publicKey,
    securityConfig: securityConfigPda,
    extraAccountMetaList: extraAccountMetaListPda,
    authority: wallet.publicKey,
    systemProgram: SystemProgram.programId,
  })
  .rpc();

// Step 3: Initialize ExtraAccountMetaList (for Token-2022 hook resolution)
const initMetaListTx = await hookProgram.methods
  .initializeExtraAccountMetaList()
  .accounts({
    mint: mintKeypair.publicKey,
    extraAccountMetaList: extraAccountMetaListPda,
    authority: wallet.publicKey,
    systemProgram: SystemProgram.programId,
  })
  .rpc();

// Step 4: Initialize CustodyOracle for this mint
const initOracleTx = await oracleProgram.methods
  .initializeCustodyOracle(empirePublicKey)
  .accounts({
    custodyOracle: custodyOraclePda,
    mint: mintKeypair.publicKey,
    authority: wallet.publicKey,
    systemProgram: SystemProgram.programId,
  })
  .rpc();

console.log(`Mint created: ${mintKeypair.publicKey.toBase58()}`);
console.log(`Transfer Hook: PERMANENTLY ATTACHED`);
console.log(`SecurityConfig: ${securityConfigPda.toBase58()}`);
console.log(`CustodyOracle: ${custodyOraclePda.toBase58()}`);
```

### 8.4 Initialize CEDEX Trading Pool

After mint creation and Empire custody deposit confirmed.

```bash
npx ts-node scripts/initialize-trading-pool.ts \
  --network mainnet-beta \
  --mint <ST22_MINT_ADDRESS> \
  --initial-sol 10000 \
  --initial-tokens 100000000000 \
  --keypair usb://ledger
```

### 8.5 Start Oracle Relay Services

```bash
# Start Empire custody relay
pm2 start oracle-services/custody-relay.js \
  --name custody-relay \
  --env production

# Start OFAC indexer
pm2 start oracle-services/ofac-indexer.js \
  --name ofac-indexer \
  --env production

# Start AML bridge (Chainalysis + TRM Labs)
pm2 start oracle-services/aml-bridge.js \
  --name aml-bridge \
  --env production

# Verify all services running
pm2 status
```

---

## 9. Verification Procedures

Run after every deployment (devnet or mainnet).

### Automated Verification Script

```bash
#!/bin/bash
# scripts/verify-deployment.sh
CLUSTER=${1:-mainnet-beta}

echo "=== OTCM Protocol Deployment Verification ==="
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

# 4. Verify SecurityConfig PDA
echo ""
echo "--- SecurityConfig ---"
CONFIG_DATA=$(anchor account otcm_transfer_hook SecurityConfig $SECURITY_CONFIG_PDA --provider.cluster $CLUSTER)
echo "  Max wallet %: $(echo $CONFIG_DATA | jq '.maxWalletPercent') bps"
echo "  Price impact: $(echo $CONFIG_DATA | jq '.priceImpactMaxBps') bps"
echo "  CB threshold: $(echo $CONFIG_DATA | jq '.circuitBreakerThreshold') bps"
echo "  Holding period enabled: $(echo $CONFIG_DATA | jq '.holdingPeriodConfig.enabled')"

# 5. Verify Custody Oracle updating
echo ""
echo "--- Custody Oracle ---"
ORACLE_DATA=$(anchor account otcm_oracle_aggregator CustodyOracle $CUSTODY_ORACLE_PDA --provider.cluster $CLUSTER)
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

# 6. Verify Global Pool LP burned
echo ""
echo "--- Global Pool ---"
POOL_DATA=$(anchor account otcm_liquidity_pool GlobalPool $GLOBAL_POOL_PDA --provider.cluster $CLUSTER)
LP_BURNED=$(echo $POOL_DATA | jq '.lpBurned')
echo "  LP burned: $LP_BURNED"
if [ "$LP_BURNED" == "true" ]; then
  echo "  ✓ LP tokens burned — pool permanently locked"
else
  echo "  ✗ LP NOT BURNED — CRITICAL ERROR"
  exit 1
fi

# 7. Verify Pool program is immutable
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

# Verify SecurityConfig exists and is configured
anchor account otcm_transfer_hook SecurityConfig \
  --provider.cluster mainnet

# Verify Custody Oracle is updating (should be within 1-2 slots)
anchor account otcm_oracle_aggregator CustodyOracle \
  --provider.cluster mainnet

# Verify a transfer triggers all 42 controls (devnet only)
spl-token transfer <MINT> 1 <RECIPIENT> \
  --program-id TokenzQdBNbLqP5VEhdkAS6EPFLC1PHnBqCXEpPxuEb \
  --url devnet

# Verify Global Pool balance only increases
# (Run before and after a test trade)
anchor account otcm_liquidity_pool GlobalPool --provider.cluster mainnet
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
| **Transfer Hook** | Control pass/fail rate, latency per control, error code distribution | Any Error 6001 (custody) → P0 |
| **CEDEX Trading** | Order volume, fill rate, pre-flight rejection rate, avg latency | Fill rate < 90% → P1 |
| **Oracle Health** | Attestation freshness (slot age), OFAC staleness, AML cache age | Custody > 5 slots stale → P0 |
| **Circuit Breakers** | Active breakers, trigger count, cooldown status | Any global breaker → P1 |
| **RPC Performance** | Request latency, error rate, sendTx throughput | Latency > 500ms → P2 |
| **Global Pool** | Total deposited, fee deposit count, balance (should only increase) | Balance decrease → P0 |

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
curl -s https://api.cedex.market/v1/health | jq '.oracle_status'
# All oracles should show "healthy"
```

---

## 11. Upgrade Procedures

### Parameter Update (48h Timelock)

```bash
# 1. Create governance proposal
npx ts-node scripts/governance/create-proposal.ts \
  --type parameter_adjustment \
  --target otcm_transfer_hook \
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
anchor build -p otcm_transfer_hook

# 2. Verify build hash matches audited source
sha256sum target/deploy/otcm_transfer_hook.so

# 3. Run all Certora specs on new code
certoraRun specs/*.spec --solana
# ALL 6 MUST PASS

# 4. Create upgrade proposal (requires 66.67% supermajority)
npx ts-node scripts/governance/propose-upgrade.ts \
  --program otcm_transfer_hook \
  --buffer <BUFFER_ADDRESS> \
  --audit-attestation <AUDIT_HASH>

# 5. Collect 5-of-9 multi-sig signatures
# (coordinated via secure channel — each signer on separate Ledger device)

# 6. Execute after 24h timelock
solana program deploy target/deploy/otcm_transfer_hook.so \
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

### What Cannot Be Rolled Back

| Action | Reversible? | Why |
|---|---|---|
| Transfer Hook attachment to mint | **No** | SPL Token-2022 standard — permanent |
| Global Pool LP burn | **No** | LP mint authority set to None |
| Liquidity Pool program removal of upgrade authority | **No** | `--final` flag is permanent |
| On-chain compliance audit trail | **No** | Immutable Solana ledger |

---

## 13. Environment Reference

### Mainnet Configuration

```bash
# Anchor.toml
[provider]
cluster = "mainnet-beta"
wallet = "usb://ledger"

[programs.mainnet]
otcm_transfer_hook    = "<MAINNET_HOOK_ID>"
otcm_amm              = "<MAINNET_AMM_ID>"
otcm_liquidity_pool   = "<MAINNET_POOL_ID>"
otcm_governance       = "<MAINNET_GOV_ID>"
otcm_oracle_aggregator = "<MAINNET_ORACLE_ID>"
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
FALLBACK_RPC=https://otcm-triton.rpcpool.com
JITO_ENABLED=true
JITO_TIP_ACCOUNT=<JITO_TIP_ACCOUNT>

# Oracle relay
EMPIRE_API_ENDPOINT=https://api.empirestocktransfer.com/v1
EMPIRE_ED25519_PUBKEY=<EMPIRE_PUBLIC_KEY>
OFAC_API_ENDPOINT=https://api.treasury.gov/ofac/sdn
CHAINALYSIS_API_KEY=<KEY>
TRM_API_KEY=<KEY>
PYTH_PRICE_FEED=<FEED_ID>

# Monitoring
DATADOG_API_KEY=<KEY>
PAGERDUTY_ROUTING_KEY=<KEY>

# Program IDs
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
| `AccountNotFound` | — | PDA not initialized | Run `initialize-oracles.ts` or `initialize-mint.ts` |
| `InstructionError: PrivilegeEscalation` | — | CPI authority mismatch | Verify PDA seeds and bump in `initialize_extra_account_meta_list` |

### Oracle Issues

| Symptom | Diagnosis | Resolution |
|---|---|---|
| All transfers failing with 6002 | Custody oracle stale | Restart custody relay: `pm2 restart custody-relay` |
| OFAC false positives | SDN list parsing error | Check OFAC indexer logs. Re-index: `pm2 restart ofac-indexer --update-env` |
| AML scores all returning 0 | API key expired | Rotate Chainalysis/TRM API keys in `.env` |
| Circuit breaker stuck active | Cooldown not expiring | Check `SecurityConfig.circuit_breaker_triggered_at` vs current time. If bug: governance parameter reset. |

---

## Related Documentation

- [Smart Contract Reference](Smart-Contract-Reference) — Program instructions, accounts, error codes
- [Security Model](Security-Model) — Threat model, key management, incident response
- [Network Configuration](Network-Configuration) — Program addresses, RPC endpoints
- [Testing Guide](Testing-Guide) — Detailed test procedures and coverage targets

---

*OTCM Protocol Deployment Guide · V8.0 · March 2026*
