# OTCM Protocol Security Model

**Threat Model · Trust Assumptions · Attack Surface Analysis · Formal Verification**

Security architecture documentation for engineers, auditors, institutional risk teams, and the Solana Foundation. This document defines what the system trusts, what it defends against, and how each defense is mathematically or architecturally guaranteed.

---

## Table of Contents

1. Security Philosophy
2. Trust Assumptions
3. Threat Model
4. Attack Surface Analysis
5. Control-to-Threat Mapping
6. Key Management Architecture
7. Upgrade Security
8. Oracle Security
9. Economic Attack Analysis
10. Formal Verification
11. Beta Incident Post-Mortems
12. Incident Response
13. Bug Bounty Program
14. Responsible Disclosure

---

## 1. Security Philosophy

OTCM Protocol security is based on a single principle: **mathematical impossibility, not policy prohibition.**

Policy can be circumvented — governance votes can be manipulated, admin keys can be compromised, legal agreements can be breached. Mathematical impossibility cannot be argued with. If a withdrawal function does not exist in the bytecode, no combination of keys, votes, or legal orders can execute it.

This principle drives every architectural decision:

| Design Decision | Policy Approach | OTCM Approach |
|---|---|---|
| Liquidity lock | Governance vote to lock | No withdrawal function in code — mathematically impossible |
| Compliance enforcement | Application-layer checks | Solana runtime-enforced Transfer Hook — no bypass path |
| Holding period | Contractual agreement | On-chain timer — Control 24 rejects until elapsed |
| Wallet limits | Terms of service | Transfer Hook rejects > 4.99% — every transfer, every path |
| Transfer Hook permanence | Admin can disable | SPL Token-2022 stores hook in mint account — permanent |

---

## 2. Trust Assumptions

Every security model has trust boundaries. OTCM Protocol explicitly documents what the system trusts and what it does not.

### 2.1 What the System Trusts

| Trusted Component | Why | Failure Consequence | Mitigation |
|---|---|---|---|
| **Solana validator consensus** | PoH + Tower BFT with 2,000+ validators | Chain halt or reorg | Multi-client diversity (Agave + Firedancer) |
| **SPL Token-2022 runtime** | Hook invocation is Solana-enforced | Hook bypass | Solana Labs-maintained; formally verified; multi-billion TVL |
| **Empire Stock Transfer** | SEC §17A registered; custody attestation source | False attestation | Ed25519 signatures + quarterly third-party audit + 2-of-3 oracle consensus |
| **Ed25519 cryptography** | NIST-standardized signature algorithm | Signature forgery | Cryptographic standard — no known practical attack |
| **Anchor framework** | Smart contract development framework | Framework vulnerability | Coral-maintained; widely audited; Solana ecosystem standard |

### 2.2 What the System Does NOT Trust

| Untrusted Component | Attack Vector | Defense |
|---|---|---|
| **External DEXs** (Raydium, Orca, Jupiter) | Bypass Transfer Hook entirely | CEDEX is the only venue — tokens never leave OTCM infrastructure |
| **Individual admin key holders** | Rogue key holder | 5-of-9 multi-sig — no single key can execute |
| **OTCM Protocol itself** | Insider threat, compromised admin | Immutable Transfer Hook controls — OTCM cannot weaken protections |
| **Governance voters** | Governance capture | 42 controls are outside governance scope — hard-coded immutability |
| **Oracle providers** (Chainalysis, TRM Labs) | False risk scores | Dual-provider cross-validation — both must agree |
| **Internet connectivity** | Network partition, DDoS | Fail-safe: oracle staleness → halt (custody) or degrade (AML/OFAC) |
| **Users** | Social engineering, compromised wallets | On-chain enforcement regardless of wallet behavior |
| **Frontend applications** | Spoofed UI, modified client | Transfer Hook enforced by Solana runtime — frontend is UX only |

### 2.3 Trust Boundary Diagram

```
TRUSTED                              UNTRUSTED
─────────────────────────────────────────────────────
Solana Runtime                    │  External DEXs
  ├─ Token-2022 program           │  User frontends
  ├─ Transfer Hook invocation     │  Third-party wallets
  ├─ Ed25519 precompile           │  Raw CLI transactions
  └─ Consensus (PoH + Tower BFT) │  Governance voters
                                  │  Individual key holders
Empire Stock Transfer             │  Oracle network (partial)
  ├─ Custody balance              │    ├─ Single provider failure
  ├─ Ed25519 attestation          │    └─ Network latency
  └─ §17A regulatory obligations  │
                                  │  OTCM Protocol team
OTCM On-Chain Programs            │    ├─ Cannot weaken 42 controls
  ├─ Immutable Transfer Hook      │    ├─ Cannot extract from Global Pool
  ├─ Immutable Liquidity Pool     │    └─ Cannot shorten holding periods
  └─ Certora-verified invariants  │
```

---

## 3. Threat Model

### 3.1 Threat Categories

| Category | Examples | Severity | Primary Defense Layer |
|---|---|---|---|
| **On-chain exploit** | Smart contract vulnerability, arithmetic overflow, reentrancy | Critical | Formal verification + audit + fuzz testing |
| **Oracle manipulation** | False custody attestation, stale OFAC data, AML score gaming | Critical | Ed25519 signatures, dual-provider, staleness halts |
| **Economic attack** | Flash loan, sandwich attack, price manipulation, wash trading | High | Circuit breakers, TWAP, price impact limits, Jito MEV protection |
| **Key compromise** | Admin key theft, multi-sig collusion | High | 5-of-9 geographic distribution, 24h timelock, governance supermajority |
| **Infrastructure attack** | RPC DDoS, oracle network failure, Solana congestion | Medium | Helius dedicated cluster, Triton failover, fail-safe oracle design |
| **Social engineering** | Phishing, copycat tokens, impersonation | Medium | On-chain issuer verification, Empire KYC gate, single verified venue |
| **Regulatory action** | SEC enforcement, OFAC emergency designation | Low–Medium | Control 42 (immediate freeze), OFAC emergency push, compliance architecture |

### 3.2 Threat Actor Profiles

| Actor | Capability | Motivation | Primary Vectors |
|---|---|---|---|
| **MEV bots** | Mempool monitoring, Jito bundles, sandwich infrastructure | Profit extraction | Front-running, sandwich attacks, arbitrage |
| **Sniper bots** | Automated LP detection, priority fee bidding | First-mover extraction | LP creation sniping, mempool monitoring |
| **Coordinated dump groups** | Multi-wallet infrastructure, timing coordination | Market manipulation | Cascade selling, wash trading |
| **Nation-state actors** | Advanced persistent threats, zero-day exploits | Sanctions evasion, financial warfare | Proxy wallets, AML evasion, oracle manipulation |
| **Insider threats** | Admin access, key holder status | Financial gain, coercion | Key compromise, parameter manipulation |
| **Copycat deployers** | Token creation capability, social media access | Fraud | Name squatting, fake tokens, phishing |

---

## 4. Attack Surface Analysis

### 4.1 On-Chain Attack Surface

| Surface | Attack | Mitigation | Verified By |
|---|---|---|---|
| CPMM arithmetic | Overflow/underflow in u64 multiplication | u128 checked arithmetic — all intermediates | Certora Prover (E.5) |
| Transfer Hook logic | Control bypass via unexpected account layout | CEI pattern enforcement (Controls 29–35) — account owner, size, type verified | Quantstamp + Halborn audit |
| PDA derivation | PDA collision / substitution | Deterministic seeds with bump verification | Anchor framework standard |
| CPI reentrancy | Recursive call exploiting intermediate state | Solana runtime prevents CPI reentrancy by design | Solana architecture |
| Account confusion | Wrong account type passed as oracle | Account discriminator check (8-byte Anchor prefix) | Anchor framework |
| Mint authority | Unauthorized minting inflating supply | Mint authority disabled or held by multi-sig. Control 1 verifies supply ≤ custody on every transfer. | Certora Prover (E.1) |
| Global Pool extraction | Any instruction reducing pool balance | No withdrawal function exists. Immutable program (no upgrade authority). | Certora Prover (E.3) |
| Holding period bypass | Early unlock through governance or admin | Holding period parameters are immutable — governance cannot shorten. | Hard-coded constants |
| Transfer Hook removal | Removing hook after mint creation | SPL Token-2022 standard — hook address permanently stored in mint account. | Solana runtime property |

### 4.2 Oracle Attack Surface

| Surface | Attack | Mitigation | Fail-Safe |
|---|---|---|---|
| Custody oracle | False balance attestation | Ed25519 signature — Empire private key required | Reject ALL transfers (Error 6001) |
| Custody oracle | Stale attestation replayed | Slot + timestamp in signed payload — stale rejected | Reject ALL transfers (Error 6002) |
| Custody oracle | Empire relay compromised | 2-of-3 oracle consensus (primary + backup + quarterly audit) | Halt until consensus |
| OFAC oracle | Stale SDN list | Staleness threshold (24h cache / 48h halt) | Cache <24h; halt >48h |
| OFAC oracle | SDN list evasion via proxy wallet | Three-layer screening: exact + fuzzy + 2-hop clustering | Graph analysis catches proxy chains |
| AML oracle | Single-provider blind spot | Dual-provider (Chainalysis + TRM Labs) — different ML models | Cache <6h |
| AML oracle | Score gaming (just below threshold) | 0–30 approve / 31–70 review / 71–100 reject — manual review catches borderline | Enhanced review for 31–70 |
| TWAP oracle | Price manipulation to trigger/avoid breaker | 60-observation minimum + 30-min window + 3σ outlier rejection | Sustained manipulation required |
| EDGAR oracle | Tampered filing data | SEC-sourced via official RSS + EFTS API — signed at source | Last batch; IDOS flagged stale |

### 4.3 Off-Chain Attack Surface

| Surface | Attack | Mitigation |
|---|---|---|
| CEDEX backend | Order matching manipulation | Pre-flight compliance check + on-chain settlement atomicity — backend cannot alter on-chain outcome |
| RPC infrastructure | DDoS / degradation | Helius dedicated cluster + Triton failover + rate limiting (500 req/s) |
| WebSocket feeds | False market data | Market data is informational — all trades settle on-chain with Transfer Hook enforcement |
| API authentication | Stolen credentials | Empire wallet verification required — credentials alone insufficient without on-chain wallet |
| DNS/TLS | Domain hijacking | Certificate pinning + HSTS + DNSSEC |
| Key storage | HSM compromise | Ledger Enterprise HSM + geographic distribution + key rotation schedule |

### 4.4 Social / Operational Attack Surface

| Surface | Attack | Mitigation | Beta Evidence |
|---|---|---|---|
| Token impersonation | Copycat tokens on external platforms | Only Empire-verified issuers create ST22 tokens on CEDEX. Single verified venue. | 19 copycats deployed across GRLF (6) + MSPC (13) — zero possible on CEDEX |
| Community confusion | "Which token is real?" | ST22 tokens require Empire custody deposit + on-chain issuer verification | Direct beta observation — community flooded with support requests |
| Phishing | Fake CEDEX frontend | Domain verification, certificate pinning, official links only from otcm.io | — |
| Insider trading | Employee front-running issuer launches | Insider Trading Policy (V8), restricted trading windows, compliance monitoring | — |

---

## 5. Control-to-Threat Mapping

Every Transfer Hook control maps to a specific threat it mitigates:

| Threat | Controls | Error Codes | Defense Mechanism |
|---|---|---|---|
| **Unauthorized minting / supply inflation** | 1–6 | 6001, 6002 | Ed25519 custody oracle: supply ≤ custodied shares on every transfer |
| **Unverified investor trading** | 7–10 | 6002, 6003 | Empire KYC/KYB whitelist gate on every transfer |
| **Sanctioned entity trading** | 11–13, 30–34 | 6003–6007 | Three-layer OFAC screening + dual AML scoring per transfer |
| **Whale accumulation** | 15–19 | 6004, 6020–6023 | 4.99% max per wallet + velocity + cross-wallet detection |
| **Flash crash / cascade dump** | 20–23 | 6005, 6006 | Circuit breaker: >10% in 5min → halt. >2% single impact → block. Volume spike detection. |
| **Early resale (Rule 144 / Reg S)** | 24–29 | 6024 | On-chain HoldingPeriodAccount with jurisdiction-specific timer |
| **Issuer distress** | 35–38 | 6008 | Protective conversion triggers on bankruptcy, enforcement, loss of Empire |
| **Regulatory emergency** | 42 | 6042 | Immediate freeze — Legal Counsel + 3-of-5 multi-sig |
| **Audit trail integrity** | 39–40 | — | Immutable on-chain compliance record + hash chain verification |
| **Governance capture** | 41 | 6041 | Parameters bounded by hard-coded ranges. 42 controls immutable. |

---

## 6. Key Management Architecture

### 6.1 Multi-Signature Configuration

| Authority | Threshold | Total Signers | Geographic Distribution | Use |
|---|---|---|---|---|
| **Transfer Hook upgrade** | 5-of-9 | 9 | 5+ jurisdictions | Program upgrade (24h timelock) |
| **AMM upgrade** | 5-of-9 | 9 | 5+ jurisdictions | Program upgrade (24h timelock) |
| **Oracle upgrade** | 5-of-9 | 9 | 5+ jurisdictions | Program upgrade (24h timelock) |
| **Parameter adjustment** | 3-of-5 | 5 | 3+ jurisdictions | Fee, threshold, cooldown changes (48h timelock) |
| **Emergency freeze** | 3-of-5 + Legal Counsel | 5 + 1 | — | Control 42 (immediate) |
| **Governance** | 3-of-5 | 5 | — | Proposal execution (48h timelock) |

### 6.2 Key Storage

| Key Type | Storage | Backup | Rotation |
|---|---|---|---|
| Multi-sig signer keys | Ledger Enterprise HSM | Encrypted cold backup in geographically separate safe deposit | Annual or on personnel change |
| Empire attestation key | Empire internal HSM | Empire custody infrastructure | Empire-managed per §17A requirements |
| Oracle relay keys | AWS KMS (EKS service) | Cross-region replica | Quarterly |
| Deployer key | Ledger hardware wallet | Cold backup | Disabled post-deployment (single-use) |

### 6.3 Key Compromise Scenarios

| Scenario | Impact | Mitigation | Recovery |
|---|---|---|---|
| 1 of 9 signer key stolen | None — below threshold | Attacker cannot execute. Compromised key immediately rotated. | Rotate key. Notify other signers. |
| 2 of 9 signer keys stolen | None — below threshold | Same. | Rotate both. Review physical security. |
| 4 of 9 signer keys stolen | None — below threshold | 5-of-9 required. | Emergency rotation of all 9 keys via governance proposal. |
| 5 of 9 signer keys stolen | **Critical** — attacker can upgrade programs | 24h timelock visible on-chain. Remaining 4 signers or community can alert. | Cancel pending upgrade during timelock. Emergency governance response. Rotate all keys. |
| Empire attestation key stolen | False custody attestation | Quarterly audit detects discrepancy. Backup oracle cross-reference. | Empire revokes key. New key registered on-chain. |
| Oracle relay key stolen | Stale/false oracle data injection | Signed payloads include slot — stale payloads rejected. 2-of-3 consensus catches mismatch. | Rotate relay key. Oracle continues via backup. |

### 6.4 Key Rotation Protocol

```
1. New key generated on Ledger Enterprise HSM
2. New key proposed via governance (ParameterAdjustment type)
3. 48-hour timelock — visible on-chain
4. 3-of-5 (or 5-of-9 for upgrade authority) execute rotation
5. Old key deauthorized in same transaction
6. Confirmation: verify new key can sign, old key rejected
7. Documentation updated in Network Configuration wiki
```

---

## 7. Upgrade Security

### 7.1 Transfer Hook Upgrade Process

The Transfer Hook is the most security-sensitive program. Upgrades follow the most restrictive protocol:

```
Step 1:  Governance proposal (ProgramUpgrade type)
Step 2:  Voting period ≥ 48 hours
Step 3:  66.67% supermajority required (not simple majority)
Step 4:  Certora re-verification — all 6 invariants must pass on new code
Step 5:  Independent audit attestation (Quantstamp or Halborn)
Step 6:  24-hour timelock (cancellable by 2-of-5 during window)
Step 7:  5-of-9 multi-sig executes BPF upgrade instruction
```

### 7.2 What Upgrades CANNOT Do

| Prohibited Action | Enforcement Mechanism |
|---|---|
| Remove any of the 42 controls | Certora re-verification rejects — invariant E.4 violated |
| Lower holding period below statutory minimum | Hard-coded constants — not in adjustable parameter space |
| Add withdrawal to Global Pool | Pool program is immutable — no upgrade authority exists |
| Remove Transfer Hook from existing mints | SPL Token-2022 standard — hook address permanent in mint account |
| Bypass multi-sig requirement | Multi-sig enforced at Solana program level — not application logic |

### 7.3 Immutable Programs

| Program | Upgrade Authority | Implication |
|---|---|---|
| `otcm_liquidity_pool` | **None** | Cannot be upgraded. Ever. By anyone. This is the Global Pool permanence guarantee. |

---

## 8. Oracle Security

### 8.1 Asymmetric Fail-Safe Design

Oracle failures are not treated equally. The consequence of each failure determines the response severity:

| Oracle | Failure Mode | Risk of Continuing | Fail-Safe Response |
|---|---|---|---|
| **Custody** | Stale attestation | **Catastrophic** — trading without verified backing | **Reject ALL transfers** (Error 6001/6002) |
| **OFAC** | Stale SDN list | **High** — potential sanctions violation | Cache <24h. Halt ALL transfers >48h stale. |
| **AML** | Stale risk score | **Medium** — elevated compliance risk | Cache <6h. Flag stale for manual review. |
| **TWAP** | No price feed | **Medium** — circuit breaker disabled | Use last confirmed price. Disable breaker >5 min. |
| **EDGAR** | Feed delay | **Low** — delayed intelligence | Continue with last batch. Flag stale in IDOS. |

The custody oracle has the strictest fail-safe because a custody discrepancy threatens the 1:1 backing guarantee — the foundational property of every ST22 token. A stale AML score is a manageable risk. A wrong custody count is an existential threat.

### 8.2 Oracle Consensus Model

```
                   ┌──────────────┐
                   │ Empire API   │ Primary — Ed25519 signed per block
                   │ (Ed25519)    │
                   └──────┬───────┘
                          │
              ┌───────────▼───────────┐
              │  2-of-3 Consensus     │
              │  Required for:        │
              │  - Discrepancy        │
              │    resolution         │
              │  - Post-halt resume   │
              └───────────┬───────────┘
                    ┌─────┴─────┐
           ┌───────▼──┐  ┌─────▼────────┐
           │ OTCM     │  │ Quarterly    │
           │ Backup   │  │ Third-Party  │
           │ Node     │  │ Audit        │
           └──────────┘  └──────────────┘
```

### 8.3 Ed25519 Attestation Security

| Property | Implementation |
|---|---|
| **Signature algorithm** | Ed25519 (EdDSA on Curve25519) — NIST-standardized |
| **Key registration** | Empire public key registered on-chain at oracle initialization |
| **Payload structure** | `mint (32B) + common_b_balance (8B) + token_supply (8B) + slot (8B) + timestamp (8B)` = 64 bytes |
| **Replay prevention** | Slot number in payload — attestation for past slots rejected |
| **Verification** | Solana Ed25519 precompile — verified in same transaction as Transfer Hook |
| **Key rotation** | Empire-managed. New key registered on-chain via multi-sig. Old key deauthorized. |

### 8.4 Oracle Security Properties

| Property | Mechanism |
|---|---|
| Single-oracle compromise resistance | 2-of-3 consensus required for approval decisions |
| Replay attack prevention | Ed25519 signatures include slot + timestamp — stale rejected |
| Price manipulation resistance | TWAP (30-min window) + 60-observation minimum + 3σ outlier rejection |
| SDN evasion resistance | Three-layer screening: exact address + fuzzy entity + 2-hop graph clustering |
| AML score gaming | Dual-provider (Chainalysis + TRM Labs) — different ML models and training data |

---

## 9. Economic Attack Analysis

### 9.1 Flash Loan Attack

**Attack:** Borrow massive capital in a single block, manipulate price, extract profit, repay loan — all atomically.

**Why it fails on CEDEX:**

| Defense | Mechanism | Control |
|---|---|---|
| Price impact limit | >2% single-trade impact → block | Control 21 (Error 6021) |
| Volume halt | >30% daily sell per wallet → 24h halt | Control 23 (Error 6037) |
| TWAP deviation | Requires sustained manipulation across 60 observations / 30 minutes | Control 20 |
| Circuit breaker | >10% price move in 5 min → 15-min halt | Control 20 (Error 6005) |

Flash loans require large single-block execution. The 2% price impact limit makes the profit margin insufficient after accounting for fees (5%) and slippage. The attack is economically irrational.

### 9.2 Sandwich Attack

**Attack:** Bot detects pending trade, places buy before and sell after to extract MEV from price movement.

**Why it fails on CEDEX:**

| Defense | Mechanism |
|---|---|
| Jito Block Engine | Private transaction submission — trades not visible in mempool |
| Price impact limit | 2% max per trade — sandwich profit margin compressed below fee cost |
| Fallback (no Jito) | CEDEX displays degraded MEV protection banner. Fair-sequencing by commit time. |

### 9.3 Coordinated Dump

**Attack:** Multiple wallets coordinate to sell simultaneously, crashing price for community.

**Why it fails on CEDEX:**

| Defense | Mechanism | Control |
|---|---|---|
| Wallet limit | Max 4.99% per wallet — limits individual selling pressure | 15 |
| Volume halt | >30% daily sell per wallet → halt | 23 |
| Circuit breaker | >10% price move in 5 min → 15-min halt | 20 |
| Cross-wallet detection | Behavioral clustering identifies coordinated wallets | 18 |

**Beta evidence (GROO):** 1,000+ sniper bots used 200+ wallets to circumvent the 4.99% limit on Raydium. On CEDEX, Control 15 enforces 4.99% per wallet on every transfer at the Solana runtime level — multi-wallet strategies cannot bypass because the hook executes on every path.

### 9.4 Wash Trading

**Attack:** Self-trading to inflate volume metrics and attract investors.

**Why it fails on CEDEX:**

| Defense | Mechanism | Control |
|---|---|---|
| Self-transfer block | sender == receiver → Error 6015 | CEI |
| 5% fee | Every trade costs 5% — wash trading has real cost | Fee architecture |
| Timing correlation | Same-wallet buy-sell within window flagged | Analytics |
| Amount correlation | Matching amounts across wallets flagged | Analytics |

### 9.5 Rugpull

**Attack:** Issuer or LP provider withdraws liquidity, leaving token worthless.

**Why it is mathematically impossible on CEDEX:**

| Defense | Mechanism |
|---|---|
| LP burned | LP tokens burned at Global Pool initialization. No withdrawal function exists. |
| Immutable pool program | `otcm_liquidity_pool` has no upgrade authority — cannot add withdrawal. |
| Formal verification | Certora Prover invariant E.3: no instruction can reduce Global Pool balance. |
| Per-issuer isolation | Issuers do not control pool capital. Pool is protocol-owned. |

---

## 10. Formal Verification

Six invariants verified via Certora Prover symbolic execution. Each invariant provides a mathematical proof — not a test result — that a critical property holds under ALL possible execution conditions.

### 10.1 Invariant Registry

| ID | Property | Formal Statement | Implication |
|---|---|---|---|
| **E.1** | No Unauthorized Minting | `∀ s→s': mint_to ⟹ custody_oracle(s').common_b ≥ s'.supply ∧ Ed25519.valid` | Supply cannot increase without verified Empire custody deposit |
| **E.2** | Custody Ratio | `∀ s, t: t executes ⟹ s.custody.common_b ≥ s.supply ∧ s.custody.slot ≥ current - 1` | Every transfer has verified 1:1 backing at execution time |
| **E.3** | Pool Non-Extractability | `¬∃ i: execute(i, s) → s' where s'.pool_balance < s.pool_balance` | No instruction can reduce Global Pool balance. Withdrawal impossible. |
| **E.4** | Hook Completeness | `∀ t on hook-mint: Token2022.transfer(t) ⟹ hook(t) invoked ∧ (hook = Err ⟹ revert)` | Every transfer triggers hook. Rejection causes atomic revert. |
| **E.5** | Fee Accuracy | `∀ swap s: |actual_fee - (a × 500/10000)| ≤ 1` | Fee within 1 lamport of expected. Rounding floors (favors pool). |
| **E.6** | Circuit Breaker Correctness | `∀ t: (impact > θ) ⟺ rejected` | Breaker activates if and only if threshold exceeded. No false positives/negatives. |

### 10.2 Verification Scope

| Program | Certora | Quantstamp | Halborn | OtterSec |
|---|---|---|---|---|
| `otcm_transfer_hook` | 6 invariants | Full audit | Full audit | — |
| `otcm_amm` | E.5 (fee) | — | — | Full audit |
| `otcm_liquidity_pool` | E.3 (non-extract) | — | — | — |
| `otcm_governance` | — | — | Full audit | — |
| `otcm_oracle_aggregator` | — | Full audit | — | — |

---

## 11. Beta Incident Post-Mortems

Three beta deployments on Solana Mainnet provided empirical validation of every security assumption. The attacks were real, measured, and on-chain.

### 11.1 GROO — Sniper Attack (October 2025)

| Metric | Value |
|---|---|
| Peak market cap | $6,000,000 |
| Post-attack market cap | $250,000 (-95.8%) |
| Time to collapse | < 2 hours |
| Estimated bots | ~1,000+ wallets |
| Value extracted | ~$5,750,000 |

**Root cause:** Token traded on Raydium (external DEX). Raydium calls original SPL Token Program — Transfer Hook never invoked. All 42 controls bypassed.

**Attack vectors confirmed:** Mempool sniping (~300 bots), front-running (~400), sandwich attacks (~200), Jito bundle attacks (~100).

**Architectural response:** Built custom AMM (Layer 4) + CEDEX (Layer 5). ST22 tokens never leave OTCM infrastructure. All trades execute through Transfer Hook.

### 11.2 GRLF — Bot Dominance + Copycats (December 2025)

| Metric | Value |
|---|---|
| Price collapse | -93.69% |
| Bot share of activity | 85% (34 of 40 post-launch transactions) |
| Human share | 15% (6 transactions) |
| Copycat tokens | 6 across Pump.fun, Raydium, Moonshot |
| Unauthorized LP | Created by third-party bot 54 min after mint |

**Root cause:** Same as GROO — external DEX bypass. Additional finding: unauthorized LP creation by adversary bots.

**Architectural response:** Protocol-controlled pool creation (only OTCM can initialize CEDEX pools). Empire KYC/KYB required for token creation — copycat deployment structurally impossible.

### 11.3 MSPC — Infrastructure Bottleneck (November 2025)

| Metric | Value |
|---|---|
| Copycat tokens | 13 across external platforms |
| RPC bottleneck | 50 sendTx/sec exceeded — cooldown bypassed |
| Transactions beyond limit | Processed without security controls |

**Root cause:** Helius RPC tier (200 req/sec, 50 sendTx/sec) insufficient for launch volume. Bots consumed RPC capacity, legitimate users saw failures.

**Architectural response:** Dedicated Helius cluster (500+ req/sec) + Triton failover + transaction queuing.

### 11.4 Beta Summary

| Finding | Confirmed Across | V8 Mitigation |
|---|---|---|
| External DEXs bypass ALL 42 controls | GROO, GRLF, MSPC | CEDEX-only venue. Custom AMM with native Token-2022 support. |
| 85% of activity is automated bots | GRLF | Jito MEV protection, circuit breakers, commit-reveal |
| Unauthorized LP creation by bots | GRLF | Protocol-controlled pool initialization |
| 19 copycat tokens across 3 launches | GRLF (6), MSPC (13) | Empire-verified issuers only. On-chain issuer verification. |
| RPC capacity limits enable bypass | MSPC | Dedicated Helius cluster + Triton failover |
| Contract-level controls survive external DEX | All three | Confirms: liquidity lock + vesting work everywhere. Hook-dependent controls need CEDEX. |

---

## 12. Incident Response

### 12.1 Severity Classification

| Severity | Definition | Response SLA | Escalation |
|---|---|---|---|
| **P0 — Active Exploit** | Funds at risk, control bypass confirmed, custody discrepancy | 15 minutes | CTO + Legal Counsel + all multi-sig holders |
| **P1 — Service Degradation** | Oracle stale, CEDEX latency >10s, RPC failover triggered | 1 hour | CTO + DevOps lead |
| **P2 — Partial Failure** | Single oracle degraded (cached serving), non-critical feature unavailable | 4 hours | On-call engineer |
| **P3 — Monitoring Alert** | Threshold warning, unusual pattern, non-exploitable anomaly | 24 hours | On-call engineer |

### 12.2 P0 Response Procedure

```
1. DETECT: Automated monitoring alerts (Datadog + PagerDuty)
     OR manual report via security@otcm.io

2. TRIAGE (15 min SLA):
   - Confirm exploit — on-chain evidence
   - Identify affected mints
   - Estimate funds at risk

3. CONTAIN (immediate):
   - Control 42: Regulatory freeze on affected mint(s)
     Requires: Legal Counsel + 3-of-5 multi-sig
   - Notify Empire Stock Transfer compliance (15-min SLA)
   - Disable CEDEX trading for affected pairs

4. INVESTIGATE:
   - Full on-chain forensics — transaction trace
   - Oracle state audit — attestation history
   - Smart contract review — identify vulnerability

5. REMEDIATE:
   - If program vulnerability → emergency upgrade (5-of-9 + Certora re-verify)
   - If oracle issue → rotate oracle keys, verify backup consensus
   - If key compromise → emergency key rotation

6. RECOVER:
   - 2-of-3 oracle consensus confirms integrity restored
   - Lift Control 42 freeze
   - Resume CEDEX trading
   - Publish post-incident report

7. POST-MORTEM (within 72 hours):
   - Root cause analysis
   - Timeline reconstruction
   - Control effectiveness review
   - Remediation verification
   - Public disclosure (if warranted)
```

### 12.3 Communication Protocol

| Audience | Channel | Timing |
|---|---|---|
| Multi-sig holders | Encrypted channel (Signal) | Immediate on P0/P1 |
| Empire Stock Transfer | Dedicated compliance hotline | 15-min SLA on P0 |
| Institutional investors | Direct notification via CEDEX portal | Within 1 hour of confirmed P0 |
| Public / community | Status page + social media | After containment (not during active response) |
| SEC / regulators | Formal notification if SAR threshold met | Per 31 CFR §1020.320 requirements |

---

## 13. Bug Bounty Program

### 13.1 Scope

| In Scope | Out of Scope |
|---|---|
| `otcm_transfer_hook` — all 42 controls | Third-party dependencies (Solana, Anchor, Token-2022) |
| `otcm_amm` — CPMM logic, fee routing | Social engineering attacks |
| `otcm_liquidity_pool` — extraction attempts | Denial of service (volumetric) |
| `otcm_oracle_aggregator` — attestation verification | Frontend/UI issues |
| `otcm_governance` — proposal execution | Known issues already in remediation |
| CEDEX API — authentication, authorization | Rate limiting behavior |

### 13.2 Rewards

| Severity | Impact | Reward |
|---|---|---|
| **Critical** | Fund extraction, control bypass, supply inflation, Global Pool drainage | Up to $100,000 |
| **High** | Oracle manipulation, key compromise path, fee bypass, holding period bypass | Up to $25,000 |
| **Medium** | Information leak, partial control degradation, non-exploitable logic error | Up to $5,000 |
| **Low** | UX issue with security implications, documentation inconsistency | Up to $1,000 |

### 13.3 Priority Targets

Highest-reward vulnerabilities that would represent fundamental security failures:

| Target | Impact | Maximum Reward |
|---|---|---|
| CPMM invariant violation (k decreases) | Fund extraction via swap manipulation | $100,000 |
| Transfer Hook bypass on CEDEX | Any transfer without 42-control validation | $100,000 |
| Global Pool balance reduction | Any instruction that reduces pool capital | $100,000 |
| Custody oracle signature forgery | False attestation without Empire key | $100,000 |
| Fee routing bypass | Trade without 5% fee collection | $50,000 |
| Holding period early unlock | Transfer before Rule 144 / Reg S elapsed | $50,000 |
| Circuit breaker bypass | Trade exceeding 2% impact without rejection | $25,000 |

---

## 14. Responsible Disclosure

### 14.1 Reporting

| Channel | Contact |
|---|---|
| **Email** | security@otcm.io |
| **Encrypted** | PGP key published at otcm.io/security/pgp |
| **Response SLA** | Acknowledgment within 24 hours. Triage within 72 hours. |

### 14.2 Disclosure Policy

- **Embargo period:** 90 days from report acknowledgment before public disclosure
- **Coordination:** Reporter and OTCM Protocol agree on disclosure timeline
- **Credit:** Reporter credited in security advisory (unless anonymity requested)
- **Safe harbor:** Good-faith security research conducted within scope will not result in legal action

### 14.3 What to Include in a Report

```
- Description of vulnerability
- Affected program(s) and instruction(s)
- Steps to reproduce (localnet or devnet preferred)
- Proof of concept (code or transaction)
- Estimated severity and impact
- Suggested mitigation (if any)
```

---

## Related Documentation

- [Smart Contract Reference](Smart-Contract-Reference) — Program instructions, accounts, error codes
- [SDK Reference](SDK-Reference) — Error handling and recovery patterns
- [Whitepaper V8 Section 3](Whitepaper-V8) — Transfer Hook architecture and 42 controls
- [Whitepaper V8 Section 6](Whitepaper-V8) — Oracle Network architecture

---

*OTCM Protocol Security Model · V8.0 · March 2026*
*Prepared by: CTO, Frank Yglesias · frank@otcm.io*
