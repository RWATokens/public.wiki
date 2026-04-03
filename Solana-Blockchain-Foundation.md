# Solana Blockchain Foundation

**Why Solana · How It Works · SPL Token-2022 · Transfer Hook Enforcement**

This page explains the blockchain foundation that OTCM Protocol is built on — Solana Mainnet-Beta and the SPL Token-2022 Transfer Hook extension. Written for institutional evaluators, developers coming from Ethereum/EVM, issuer counsel, and anyone who needs to understand why Solana is the only chain where the OTCM 42-control compliance architecture can exist today.

---

## Table of Contents

1. Why Solana
2. Solana Architecture
3. Consensus — Proof of History + Tower BFT
4. Execution — Sealevel Parallel Runtime
5. Transaction Model
6. SPL Token Program vs SPL Token-2022
7. Transfer Hook Extension — The Core Innovation
8. How Transfer Hooks Enforce Compliance
9. Why Ethereum Cannot Do This
10. Performance Comparison
11. Solana Network Stability
12. Key Solana Concepts for OTCM
13. Developer Quick Reference

---

## 1. Why Solana

OTCM Protocol chose Solana for one reason above all others: **SPL Token-2022 Transfer Hooks provide runtime-enforced compliance that cannot be bypassed.**

This is not a preference — it is the only blockchain where the OTCM 42-control compliance architecture can be built as specified. The decision is documented in ADR-001 (Architecture Decisions) with full alternatives analysis.

The secondary advantages — ~400ms block time matching Empire's custody attestation cadence, ~$0.00025 per transaction making per-transfer compliance economically viable, and 65,000+ TPS theoretical throughput — are significant but subordinate to the Transfer Hook capability.

| Requirement | Solana | Ethereum L1 | Ethereum L2 |
|---|---|---|---|
| Runtime-enforced compliance | **Yes** — Transfer Hook | No — application layer only | No — inherits L1 limitation |
| Compliance bypass path | **None** | Direct `transfer()` bypasses ERC-3643 | Same as L1 |
| Block time | **~400ms** | 12–15 seconds | 2–15 seconds |
| Per-transfer cost | **~$0.00025** | $1–$50+ | ~$0.01 |
| Per-transfer compliance viable | **Yes** — at any market cap | No — cost prohibitive below $10M | Marginal |
| Custody attestation cadence | **Per block** (~400ms) | Minutes–hours | Minutes |

---

## 2. Solana Architecture

Solana is a Layer 1 blockchain designed for high throughput and low latency. Unlike Ethereum's sequential execution model, Solana processes transactions in parallel across all available CPU cores.

### Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│                    SOLANA VALIDATOR                       │
├──────────────┬──────────────┬───────────────────────────┤
│  Gulf Stream │   Turbine    │     Cloudbreak            │
│  Mempool-    │   Block      │     Accounts              │
│  less tx     │   propagation│     Database              │
│  forwarding  │   (shreds)   │     (parallel I/O)        │
├──────────────┼──────────────┼───────────────────────────┤
│  Proof of    │   Tower BFT  │     Sealevel              │
│  History     │   Consensus  │     Parallel              │
│  (PoH)       │   (voting)   │     Runtime               │
└──────────────┴──────────────┴───────────────────────────┘
         │              │                  │
         ▼              ▼                  ▼
    Ordering        Finality          Execution
    (~400ms)        (~13s/32          (parallel
                    confirms)          programs)
```

### Key Properties

| Property | Value | OTCM Relevance |
|---|---|---|
| **Block time** | ~400ms | Matches Empire custody oracle refresh — 1:1 attestation per block |
| **Theoretical TPS** | 65,000+ | Headroom for thousands of compliance-verified trades |
| **Actual compliance-verified TPS** | 400–600 | Limited by oracle query latency, not Solana throughput |
| **Transaction cost** | ~$0.00025 | Makes 42-control verification economically viable per transfer |
| **Finality** | ~13 seconds (32 confirmations) | CEDEX uses `confirmed` for reads, `finalized` for settlement |
| **Validator count** | 2,000+ | Decentralized consensus — no single-entity control |
| **Client diversity** | Agave + Firedancer | Two independent validator implementations reduce correlated failure |

---

## 3. Consensus — Proof of History + Tower BFT

### Proof of History (PoH)

Solana's primary innovation. PoH is a cryptographic clock — a verifiable delay function (VDF) that produces a hash chain proving that time has passed between events. This eliminates the need for validators to communicate timestamps to each other.

```
hash_n = SHA-256(hash_{n-1})
hash_{n+1} = SHA-256(hash_n)
hash_{n+2} = SHA-256(hash_{n+1})
...

Each hash proves that computational work was performed sequentially.
Transactions are inserted at specific positions in the hash chain,
proving they occurred at a specific point in time relative to other
transactions.
```

**Why this matters for OTCM:** PoH provides the ~400ms block cadence that enables per-block custody attestation from Empire Stock Transfer. On Ethereum (12–15 second blocks), per-block attestation would mean custody verification every 12+ seconds — a 30x degradation in real-time backing verification.

### Tower BFT

Solana's consensus mechanism — a variant of Practical Byzantine Fault Tolerance (PBFT) optimized for PoH. Validators vote on the validity of PoH sequences. Once 2/3+ of stake has voted on a block, it is considered confirmed.

| Confirmation Level | Stake Threshold | Time | OTCM Usage |
|---|---|---|---|
| **Processed** | Leader confirms | ~400ms | Not used (too risky) |
| **Confirmed** | 2/3+ supermajority | ~400ms | CEDEX reads, oracle updates |
| **Finalized** | 31+ confirmed blocks | ~13 seconds | CEDEX settlement, fee distribution |

---

## 4. Execution — Sealevel Parallel Runtime

Sealevel is Solana's parallel transaction execution engine. Unlike Ethereum's EVM (which executes transactions sequentially), Sealevel can execute thousands of transactions simultaneously across all available CPU cores — as long as those transactions don't access the same accounts.

### How Parallel Execution Works

```
ETHEREUM (EVM) — Sequential:
  TX1 → TX2 → TX3 → TX4 → TX5
  Total: 5 × execution_time

SOLANA (Sealevel) — Parallel:
  TX1 ──►
  TX2 ──►  (different accounts — parallel)
  TX3 ──►
  TX4 ────► (shares account with TX5 — sequential with TX5)
  TX5 ────►
  Total: max(execution_time) — not sum
```

**Why this matters for OTCM:** Multiple ST22 transfers for different mints can execute in parallel because they access different SecurityConfig, CustodyOracle, and HoldingPeriodAccount PDAs. Transfers for the same mint are sequential (they share the SecurityConfig account), but cross-mint parallelism enables the 400–600 compliance-verified TPS target.

### Account Model

Solana uses an account-based model (not UTXO). Every piece of on-chain state is stored in an account. Programs (smart contracts) are stateless — they read from and write to accounts.

| Concept | Ethereum Equivalent | Solana |
|---|---|---|
| Smart contract | Contract with storage | Program (stateless) + Accounts (state) |
| State storage | Contract storage slots | Separate account per data structure |
| Execution | Sequential (EVM) | Parallel (Sealevel) |
| Deploy cost | Gas for contract bytecode | Rent for program account + data accounts |
| Upgrade | Proxy pattern (optional) | Native BPF upgrade instruction |

---

## 5. Transaction Model

### Transaction Structure

A Solana transaction contains one or more instructions. Each instruction specifies a program to invoke and the accounts it will read or write.

```
Transaction {
  signatures: [Ed25519Signature],     // One per signer
  message: {
    recent_blockhash: Hash,            // Prevents replay
    instructions: [
      Instruction {
        program_id: Pubkey,            // Program to invoke
        accounts: [AccountMeta],       // Read/write accounts
        data: Vec<u8>,                 // Instruction data
      },
      // ... more instructions
    ],
  },
}
```

### Compute Units

Every instruction consumes compute units (CU). Each transaction has a compute budget (default: 200,000 CU, max: 1,400,000 CU).

| Operation | Approximate CU | Context |
|---|---|---|
| Simple SOL transfer | ~300 CU | Baseline |
| SPL Token transfer | ~3,000 CU | Standard token operation |
| ST22 transfer with Transfer Hook | ~3,500 CU (hook only) | 42 control validation |
| Complete CEDEX swap (hook + AMM + fee distribution) | ~800,000 CU | 57% of max budget |
| Ed25519 signature verification | ~120 CU | Custody oracle attestation |

### Priority Fees

Solana supports priority fees — additional lamports per CU to incentivize validators to prioritize your transaction during congestion. CEDEX uses Jito Block Engine for priority fee optimization and MEV protection.

### Transaction Failure Atomicity

If any instruction in a transaction fails, the entire transaction reverts. No partial state changes persist. This property is critical for OTCM: if Transfer Hook Control 24 rejects a trade (holding period not elapsed), the entire swap reverts — no tokens move, no fees are collected, no pool state changes.

---

## 6. SPL Token Program vs SPL Token-2022

Solana has two token programs. The distinction between them is the foundation of OTCM Protocol's security architecture.

### SPL Token (Original)

- Program ID: `TokenkegQfeZyiNwAJbNbGKPFXCWuBvf9Ss623VQ5DA`
- The original Solana token standard
- Supports: mint, transfer, burn, approve, revoke
- **No Transfer Hook support** — transfers execute without any custom logic
- Used by: all major Solana DEXs (Raydium, Orca, Jupiter, Meteora)

### SPL Token-2022 (Next Generation)

- Program ID: `TokenzQdBNbLqP5VEhdkAS6EPFLC1PHnBqCXEpPxuEb`
- Solana Labs upgrade to the token standard (production since 2024)
- All original SPL Token functionality, plus programmable extensions
- **Transfer Hook extension** — custom program invoked on every transfer
- Used by: OTCM Protocol (ST22 tokens)

### Extensions Available in Token-2022

| Extension | Purpose | Used by OTCM? |
|---|---|---|
| **Transfer Hook** | Custom program executed on every transfer | **Yes** — the 42 controls |
| **Transfer Fee** | Protocol-level fee on every transfer | **Yes** — 5% CEDEX fee |
| **Metadata** | On-chain token name, symbol, URI | **Yes** — issuer/CUSIP metadata |
| **Permanent Delegate** | Irrevocable transfer authority | **Yes** — Empire emergency freeze |
| **Confidential Transfer** | Zero-knowledge encrypted balances | Not currently |
| **Interest-Bearing** | Token balance accrues interest | Not applicable |
| **Non-Transferable** | Soulbound tokens | Not applicable |
| **Default Account State** | Accounts created frozen by default | Not currently |

### Why External DEXs Cannot Support ST22

Raydium, Orca, Jupiter, and Meteora were built before Token-2022 existed. Their swap programs call the **original SPL Token Program** — which has no Transfer Hook extension. When an ST22 token is swapped on these DEXs, the DEX's program invokes the original Token Program for the transfer, and the Transfer Hook is never triggered.

```
EXTERNAL DEX SWAP (Raydium):
  user → Raydium swap program → SPL Token Program → transfer executes
                                      ↑
                               NO HOOK INVOCATION
                               All 42 controls bypassed

CEDEX SWAP:
  user → OTCM AMM program → SPL Token-2022 → Transfer Hook invoked via CPI
                                                     ↓
                                              ALL 42 CONTROLS EXECUTE
                                              Any failure → atomic revert
```

This is not a configuration issue — it is a fundamental architectural incompatibility. The DEX would need to rewrite its swap program to call Token-2022 instead of the original Token Program. No major Solana DEX has done this because there is no economic incentive: unprotected tokens generate more trading volume, more fees, and more MEV extraction opportunities.

---

## 7. Transfer Hook Extension — The Core Innovation

### What Is a Transfer Hook?

A Transfer Hook is a program address permanently stored in a Token-2022 mint account. When any transfer instruction is executed for tokens from that mint, the Token-2022 program automatically invokes the specified hook program via Cross-Program Invocation (CPI) before the transfer completes.

### Lifecycle

```
1. MINT CREATION (one-time, irreversible)
   createMint({
     ...
     extensions: [
       TransferHook { programId: OTCM_HOOK_PROGRAM }
     ]
   })
   → Hook address permanently stored in mint account
   → Cannot be removed, changed, or disabled after creation

2. EVERY SUBSEQUENT TRANSFER (automatic, mandatory)
   transferChecked(from, to, amount)
   → Token-2022 program receives instruction
   → Token-2022 reads hook program from mint account
   → Token-2022 invokes hook via CPI (MANDATORY)
   → Hook program executes (OTCM: 42 controls)
   → If hook returns Ok(()) → transfer completes
   → If hook returns Err → ENTIRE transaction reverts
```

### Key Properties

| Property | Description | Why It Matters |
|---|---|---|
| **Permanent** | Hook address stored in mint account at creation — cannot be removed | Once an ST22 token exists, compliance is permanent for its entire lifetime |
| **Mandatory** | Token-2022 runtime invokes the hook — not optional | No caller, wallet, DEX, or smart contract can skip the hook |
| **Atomic** | Hook rejection reverts the entire transaction | No partial state — either fully compliant or fully reverted |
| **Universal** | Executes regardless of caller identity or entry point | OTCM Protocol itself cannot bypass its own controls |
| **CPI-enforced** | Invocation is a Cross-Program Invocation by Token-2022 | The Solana runtime enforces the CPI — not application code |

### ExtraAccountMetaList

The Transfer Hook program may need to read additional accounts beyond the standard transfer accounts (source, destination, mint, authority). Token-2022 resolves these via an `ExtraAccountMetaList` account — a PDA that specifies which additional accounts the hook program requires.

For OTCM's Transfer Hook, the extra accounts include:

| Account | Purpose |
|---|---|
| SecurityConfig | Per-mint security parameters (42 control configuration) |
| CustodyOracle | Empire Ed25519 attestation (Control 1) |
| OFACOracle | SDN list status (Controls 8–10) |
| AMLOracle | Chainalysis + TRM risk score (Control 11) |
| HoldingPeriodAccount | Per-investor holding lock (Control 24) |
| Clock | Solana system clock (timestamp, slot) |

---

## 8. How Transfer Hooks Enforce Compliance

### The 42-Control Execution Flow

Every ST22 transfer triggers this sequence:

```
USER initiates transfer (any entry point: wallet, CEDEX, CLI, script)
  │
  ▼
TOKEN-2022 PROGRAM receives transfer instruction
  │
  ├─ Reads mint account → finds Transfer Hook extension
  ├─ Resolves ExtraAccountMetaList → loads additional accounts
  │
  ▼
TOKEN-2022 invokes OTCM TRANSFER HOOK via CPI (mandatory)
  │
  ├─ SEQUENTIAL (critical path):
  │    Control 1-6:   Custody verification (Empire Ed25519)     → 6001/6002
  │    Controls 8-10: OFAC/SDN screening                        → 6003-6005
  │    Control 11:    AML risk scoring                           → 6006
  │    Controls 12-14: KYC/Accreditation                         → 6003/6004
  │    Control 24:    Holding period (Rule 144 / Reg S)          → 6024
  │
  ├─ PARALLEL (remaining controls):
  │    Controls 15-19: Position limits (4.99% wallet)            → 6020-6023
  │    Controls 20-23: Circuit breakers                          → 6005/6021
  │    Controls 29-35: CEI integrity                             → 6007-6019
  │    Controls 35-38: Protective conversion                     → 6008
  │    Controls 39-42: Audit trail + governance                  → 6041/6042
  │
  ├─ ALL PASS → return Ok(()) → Token-2022 completes transfer
  │
  └─ ANY FAIL → return Err(specific_code) → ENTIRE transaction reverts
                 Zero state changes. Zero tokens moved. Zero fees collected.
```

### What "Runtime-Enforced" Means

The Transfer Hook is not a smart contract call that can be optionally included. It is executed by the Token-2022 program itself — a Solana system program — as part of the transfer instruction processing. This is analogous to how you cannot execute a Solana transaction without paying the base fee: the fee is part of the protocol, not a policy choice.

| Enforcement Level | Example | Bypass Path |
|---|---|---|
| **Policy** | Terms of service | User ignores ToS |
| **Application** | ERC-3643 compliance overlay | Direct EVM `transfer()` call |
| **Smart contract** | Token contract with transfer restrictions | Contract with admin override |
| **Runtime** | SPL Token-2022 Transfer Hook | **None** — enforced by the token program itself |

OTCM's 42 controls operate at the runtime level. There is no `transferWithoutHook()` function. There is no admin key that disables the hook. There is no governance vote that removes controls. The hook is permanent, mandatory, and atomic.

---

## 9. Why Ethereum Cannot Do This

### ERC-3643 (T-REX) — Application-Layer Compliance

Ethereum's leading security token standard, ERC-3643, adds compliance as a set of smart contract calls that wrap the ERC-20 `transfer()` function. The compliance checks (ONCHAINID, Identity Registry, Compliance Contract) execute before the transfer, but they are application-layer logic — not runtime enforcement.

```
ERC-3643 Architecture:
  T-REX Token Contract
    ├─ transfer(to, amount)
    │    ├─ Call IdentityRegistry → is receiver verified?
    │    ├─ Call ComplianceContract → does transfer comply?
    │    ├─ Call ONCHAINID → validate claims
    │    └─ If all pass → execute ERC-20 transfer
    │
    └─ BYPASS: Direct EVM call to underlying ERC-20 transfer()
               skips all compliance checks entirely
```

### The Bypass Problem

Any caller with direct EVM access — a smart contract, a script, a modified frontend — can call the underlying `transfer()` function on the ERC-20 token without going through the T-REX compliance wrapper. This is not a bug in ERC-3643 — it is a structural limitation of building compliance on top of a token standard rather than inside it.

### Admin Override Problem

ERC-3643 includes admin functions that do not exist in Token-2022:

| ERC-3643 Function | Purpose | Token-2022 Equivalent |
|---|---|---|
| `forceTransfer()` | Admin moves tokens without holder consent | **Does not exist** |
| `freezePartialTokens()` | Admin freezes portion of holdings | **Does not exist** |
| `recoveryAddress()` | Admin redirects tokens to recovery wallet | **Does not exist** |
| `updateIdentityRegistry()` | Admin modifies verified identity list | Empire verification is external — OTCM cannot modify |

These functions exist for legitimate reasons (regulatory freeze, lost key recovery), but they also create an attack surface where a compromised admin can move investor tokens. In OTCM's architecture, the equivalent of a regulatory freeze (Control 42) halts all transfers — it cannot selectively move tokens.

### Cost Problem

Even if Ethereum added a Transfer Hook equivalent, the gas cost of executing 42 compliance checks on every transfer would be prohibitive:

| Operation | Solana Cost | Ethereum L1 Cost | Ratio |
|---|---|---|---|
| Transfer with 42 compliance checks | ~$0.00025 | $5–$50+ | 20,000x–200,000x |
| Custody oracle read | ~$0.00001 | $0.50–$5 | 50,000x–500,000x |
| Annual cost at 1,000 transfers/day | ~$91 | $1.8M–$18M | Economically impossible on L1 |

---

## 10. Performance Comparison

| Metric | Solana | Ethereum L1 | Ethereum L2 (Arbitrum) | OTCM Requirement |
|---|---|---|---|---|
| Block time | ~400ms | 12–15s | 250ms (L2) + 12s (L1 finality) | Per-block custody attestation |
| Finality | ~13s (32 confirms) | ~13 min (64 slots) | Minutes–hours (challenge period) | Settlement within seconds |
| TPS (theoretical) | 65,000+ | ~15 | 100–4,000 | 400–600 compliance-verified |
| Transfer cost | ~$0.00025 | $1–$50+ | ~$0.01 | Per-transfer compliance viable |
| Transfer Hook | **Native** (Token-2022) | **Not available** | **Not available** | 42-control enforcement |
| Parallel execution | **Yes** (Sealevel) | No (sequential EVM) | No (sequential EVM) | Cross-mint parallelism |
| Program upgrade | Native BPF instruction | Proxy pattern (optional) | Proxy pattern | Multi-sig + timelock |

---

## 11. Solana Network Stability

### Historical Context

Solana experienced multiple network outages in 2022–2023, raising legitimate concerns about reliability for financial infrastructure. The situation has materially improved:

| Period | Outages | Longest Outage | Current Status |
|---|---|---|---|
| 2022 | Multiple (7+) | ~17 hours | Historical — pre-QUIC transition |
| 2023 | 2 | ~5 hours | Improved — QUIC networking deployed |
| 2024 | 0 major | N/A | Stable — Firedancer client in testing |
| 2025–2026 | 0 major | N/A | Production-ready — Firedancer on mainnet |

### Mitigations

| Risk | Mitigation |
|---|---|
| Solana network halt | On-chain state is preserved during halts. No data loss. CEDEX pauses and resumes automatically. |
| Validator client bug | Firedancer (Jump Crypto) provides independent validator client. Two-client diversity reduces correlated failure. |
| Congestion (priority fee spikes) | Jito Block Engine for priority fee optimization. Helius dedicated cluster avoids shared-tier congestion. |
| RPC provider failure | Helius primary + Triton failover. Automatic failover in SDK and relay services. |

### OTCM's Solana Dependency

| Dependency | Impact of Solana Halt | Recovery |
|---|---|---|
| CEDEX trading | Trading pauses | Automatic resume on network recovery |
| Oracle attestations | Attestations pause (custody oracle stales) | Automatic resume — first block triggers catch-up |
| Token balances | Preserved (on-chain state intact) | No action needed |
| Holding periods | Timer pauses (clock stops) | Timer resumes — no investor disadvantage |
| Global Pool | Balance preserved (immutable program) | No action needed |
| Off-chain services | Continue running, queue on-chain updates | Flush queue on recovery |

---

## 12. Key Solana Concepts for OTCM

### Programs

Solana smart contracts are called "programs." They are stateless — all state is stored in separate accounts. OTCM deploys five programs:

| Program | Purpose | Layer |
|---|---|---|
| `otcm_transfer_hook` | 42 security controls | Layer 2 |
| `otcm_amm` | CPMM trading engine | Layer 4 |
| `otcm_liquidity_pool` | Global Unified Pool (immutable) | Layer 3 |
| `otcm_governance` | Proposal/vote/execute | Layer 7 |
| `otcm_oracle_aggregator` | Oracle data validation | Layer 6 |

### Program Derived Addresses (PDAs)

Deterministic account addresses derived from seeds and a program ID. PDAs have no private key — they are owned by the program that derived them. OTCM uses PDAs for all state accounts:

```
// PDA derivation (deterministic — same seeds always produce same address)
[PublicKey, bump] = PublicKey.findProgramAddressSync(
  [Buffer.from("security-config"), mint.toBuffer()],
  TRANSFER_HOOK_PROGRAM_ID,
);
```

### Cross-Program Invocation (CPI)

One program calling another. Token-2022 invokes the Transfer Hook via CPI. The AMM program invokes Token-2022 (which invokes the Transfer Hook) via CPI. CPI preserves the security context — a program cannot gain privileges it doesn't have through CPI.

### Rent

Solana accounts must maintain a minimum SOL balance to remain on-chain (rent exemption). For OTCM accounts, rent is paid at creation and the account remains permanently. A SecurityConfig account requires ~0.003 SOL in rent-exempt balance.

### Anchor Framework

All five OTCM programs are built with Anchor — a Solana smart contract framework that provides account serialization/deserialization, instruction dispatch, PDA derivation helpers, and IDL generation. Anchor programs use the `#[program]`, `#[account]`, and `#[error_code]` macros.

---

## 13. Developer Quick Reference

### Solana CLI Basics

```bash
# Check Solana version
solana --version

# Set cluster
solana config set --url mainnet-beta    # Production
solana config set --url devnet          # Development
solana config set --url localhost        # Local validator

# Check current slot
solana slot

# Check balance
solana balance <WALLET_ADDRESS>

# Get account info (including Token-2022 extensions)
solana account <ACCOUNT_ADDRESS> --output json

# Verify a mint has Transfer Hook attached
solana account <MINT_ADDRESS> --output json | \
  jq '.data.parsed.info.extensions[] | select(.extension == "transferHook")'
```

### Token-2022 CLI

```bash
# Check ST22 token balance
spl-token balance <MINT_ADDRESS> \
  --program-id TokenzQdBNbLqP5VEhdkAS6EPFLC1PHnBqCXEpPxuEb

# Transfer ST22 tokens (triggers Transfer Hook)
spl-token transfer <MINT_ADDRESS> <AMOUNT> <RECIPIENT> \
  --program-id TokenzQdBNbLqP5VEhdkAS6EPFLC1PHnBqCXEpPxuEb

# Check mint extensions
spl-token display <MINT_ADDRESS> \
  --program-id TokenzQdBNbLqP5VEhdkAS6EPFLC1PHnBqCXEpPxuEb
```

### Key Addresses

| Program | Address |
|---|---|
| SPL Token-2022 | `TokenzQdBNbLqP5VEhdkAS6EPFLC1PHnBqCXEpPxuEb` |
| SPL Token (original) | `TokenkegQfeZyiNwAJbNbGKPFXCWuBvf9Ss623VQ5DA` |
| Associated Token | `ATokenGPvbdGVxr1b2hvZbsiqW5xWH25efTNsLJA8knL` |
| Ed25519 Precompile | `Ed25519SigVerify111111111111111111111111111` |
| System Program | `11111111111111111111111111111111` |

### Further Reading

| Resource | URL |
|---|---|
| Solana Documentation | docs.solana.com |
| SPL Token-2022 Specification | spl.solana.com/token-2022 |
| Transfer Hook Extension Guide | spl.solana.com/token-2022/extensions#transfer-hook |
| Anchor Framework | anchor-lang.com |
| Helius RPC Documentation | docs.helius.dev |
| Pyth Network (Price Oracle) | docs.pyth.network |
| Jito Block Engine (MEV) | jito.wtf |
| Firedancer (Validator Client) | firedancer.io |

---

## Related Documentation

- Architecture Decisions — ADR-001 (Solana over Ethereum) with full alternatives analysis
- Smart Contract Reference — All 5 OTCM programs with instruction specs and account schemas
- Competitive Analysis — ERC-3643 vs ST22 architectural comparison
- Whitepaper V8 Section 2 — Technical Architecture (nine-layer stack)
- Whitepaper V8 Section 3 — Transfer Hook specification (42 controls)
- Whitepaper V8 Section 11 — ERC-3643 vs ST22 deep dive

---

*OTCM Protocol — Solana Blockchain Foundation · V8.0 · March 2026*
