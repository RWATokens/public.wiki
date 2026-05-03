<html><head></head><body><h1>RWA Tokens Security Model</h1>
<p><strong>Threat Model · Trust Assumptions · Attack Surface Analysis · Formal Verification</strong></p>
<p>Security architecture documentation for engineers, auditors, institutional risk teams, and the Solana Foundation. This document defines what the system trusts, what it defends against, and how each defense is mathematically or architecturally guaranteed. The model applies uniformly across the three asset-class modules — Module 1 (ST22 Digital Securities), Module 2 (Real Estate Tokens), and Module 3 (CORECM Tokens) — with module-specific oracle and economic attack surfaces analyzed in Sections 8 and 9.</p>
<hr>
<h2>Table of Contents</h2>
<ol>
<li>Security Philosophy</li>
<li>Trust Assumptions</li>
<li>Threat Model</li>
<li>Attack Surface Analysis</li>
<li>Control-to-Threat Mapping</li>
<li>Key Management Architecture</li>
<li>Upgrade Security</li>
<li>Oracle Security</li>
<li>Economic Attack Analysis</li>
<li>Formal Verification</li>
<li>Pre-Rebrand Beta Incident Post-Mortems</li>
<li>Incident Response</li>
<li>Bug Bounty Program</li>
<li>Responsible Disclosure</li>
</ol>
<hr>
<h2>1. Security Philosophy</h2>
<p>RWA Tokens security is based on a single principle: <strong>mathematical impossibility, not policy prohibition.</strong></p>
<p>Policy can be circumvented — governance votes can be manipulated, admin keys can be compromised, legal agreements can be breached. Mathematical impossibility cannot be argued with. If a withdrawal function does not exist in the bytecode, no combination of keys, votes, or legal orders can execute it.</p>
<p>This principle drives every architectural decision:</p>

Design Decision | Policy Approach | RWA Tokens Approach
-- | -- | --
Liquidity lock | Governance vote to lock | No withdrawal function in code — mathematically impossible
Compliance enforcement | Application-layer checks | Solana runtime-enforced Transfer Hook — no bypass path
Holding period | Contractual agreement | On-chain timer — Control 24 rejects until elapsed
Wallet limits | Terms of service | Transfer Hook rejects > 4.99% — every transfer, every path
Transfer Hook permanence | Admin can disable | SPL Token-2022 stores hook in mint account — permanent
Module discriminator | Configuration flag | Module enum on SecurityConfig — immutable post-init
Module-specific oracle data | Trusted feed | Ed25519-signed by registered authority (Empire / appraiser / reserve engineer)


<h3>14.2 Disclosure Policy</h3>
<ul>
<li><strong>Embargo period:</strong> 90 days from report acknowledgment before public disclosure</li>
<li><strong>Coordination:</strong> Reporter and Groovy Company, Inc. agree on disclosure timeline</li>
<li><strong>Credit:</strong> Reporter credited in security advisory (unless anonymity requested)</li>
<li><strong>Safe harbor:</strong> Good-faith security research conducted within scope will not result in legal action</li>
</ul>
<h3>14.3 What to Include in a Report</h3>
<pre><code>- Description of vulnerability
- Affected program(s) and instruction(s)
- Affected module(s) (M1 / M2 / M3 / All)
- Steps to reproduce (localnet or devnet preferred)
- Proof of concept (code or transaction)
- Estimated severity and impact
- Suggested mitigation (if any)
</code></pre>
<hr>
<h2>Related Documentation</h2>
<ul>
<li><a href="https://claude.ai/chat/Smart-Contract-Reference">Smart Contract Reference V10</a> — Program instructions, accounts, error codes (rwa_* programs)</li>
<li><a href="https://claude.ai/chat/SDK-Reference">SDK Reference V10</a> — Error handling and recovery patterns; <code>client.equity</code> (M1), <code>client.appraisal</code> (M2), <code>client.reserves</code> (M3)</li>
<li><a href="https://claude.ai/chat/Whitepaper-V10">Whitepaper V10</a> — Comprehensive Technical Whitepaper
<ul>
<li><a href="https://claude.ai/chat/Whitepaper-V10#section-3">Section 3 — Transfer Hooks (42 Security Controls)</a></li>
<li><a href="https://claude.ai/chat/Whitepaper-V10#section-6">Section 6 — Oracle Network</a></li>
<li><a href="https://claude.ai/chat/Whitepaper-V10#section-13">Section 13 — Module 1: ST22 Equity Issuer Operations</a></li>
<li><a href="https://claude.ai/chat/Whitepaper-V10#section-14">Section 14 — Module 2: Real Estate Property Appraisal</a></li>
<li><a href="https://claude.ai/chat/Whitepaper-V10#section-15">Section 15 — Module 3: CORECM Reserve Attestation</a></li>
<li><a href="https://claude.ai/chat/Whitepaper-V10#section-17">Section 17 — Pre-Rebrand Empirical Validation</a></li>
</ul>
</li>
</ul>
<hr>
<p><em>RWA Tokens Security Model · V10.0 · May 2026 · Groovy Company, Inc.</em>
<em>Prepared by: Frank Yglesias, Chairman &amp; CTO, Groovy Company, Inc.</em></p></body></html># RWA Tokens Security Model

**Threat Model · Trust Assumptions · Attack Surface Analysis · Formal Verification**

Security architecture documentation for engineers, auditors, institutional risk teams, and the Solana Foundation. This document defines what the system trusts, what it defends against, and how each defense is mathematically or architecturally guaranteed. The model applies uniformly across the three asset-class modules — Module 1 (ST22 Digital Securities), Module 2 (Real Estate Tokens), and Module 3 (CORECM Tokens) — with module-specific oracle and economic attack surfaces analyzed in Sections 8 and 9.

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
11. Pre-Rebrand Beta Incident Post-Mortems
12. Incident Response
13. Bug Bounty Program
14. Responsible Disclosure

---

## 1. Security Philosophy

RWA Tokens security is based on a single principle: **mathematical impossibility, not policy prohibition.**

Policy can be circumvented — governance votes can be manipulated, admin keys can be compromised, legal agreements can be breached. Mathematical impossibility cannot be argued with. If a withdrawal function does not exist in the bytecode, no combination of keys, votes, or legal orders can execute it.

This principle drives every architectural decision:

| Design Decision | Policy Approach | RWA Tokens Approach |
|---|---|---|
| Liquidity lock | Governance vote to lock | No withdrawal function in code — mathematically impossible |
| Compliance enforcement | Application-layer checks | Solana runtime-enforced Transfer Hook — no bypass path |
| Holding period | Contractual agreement | On-chain timer — Control 24 rejects until elapsed |
| Wallet limits | Terms of service | Transfer Hook rejects > 4.99% — every transfer, every path |
| Transfer Hook permanence | Admin can disable | SPL Token-2022 stores hook in mint account — permanent |
| Module discriminator | Configuration flag | `Module` enum on `SecurityConfig` — immutable post-init |
| Module-specific oracle data | Trusted feed | Ed25519-signed by registered authority (Empire / appraiser / reserve engineer) |

### 1.1 Module Coverage

The same security model applies to all three modules. The 42 Transfer Hook controls execute identically across modules; module-specific behavior is isolated to oracle inputs:

| Module | Underlying Instrument | Module-Specific Oracle | Distinct Attack Surface |
|---|---|---|---|
| **Module 1: ST22** | Common Class B equity | `CommonBAuthAccount` — board-approved authorization | Common B authorization expiration / forgery |
| **Module 2: Real Estate** | Common Class B in property-holding Nevada corporation | `AppraisalOracle` — independent appraiser NAV attestations | NAV manipulation, stale appraisal exploitation |
| **Module 3: CORECM** | Royalty assignment or operator Common B | `ReserveOracle` + `ProductionReport` — SPE-PRMS reserve attestations and operator production reports | Reserve falsification, production report manipulation, JOA waterfall exploitation, distribution drainage |

---

## 2. Trust Assumptions

Every security model has trust boundaries. RWA Tokens explicitly documents what the system trusts and what it does not.

### 2.1 What the System Trusts

| Trusted Component | Why | Failure Consequence | Mitigation |
|---|---|---|---|
| **Solana validator consensus** | PoH + Tower BFT with 2,000+ validators | Chain halt or reorg | Multi-client diversity (Agave + Firedancer) |
| **SPL Token-2022 runtime** | Hook invocation is Solana-enforced | Hook bypass | Solana Labs-maintained; formally verified; multi-billion TVL |
| **Empire Stock Transfer** | SEC §17A registered; custody attestation source for all three modules | False attestation | Ed25519 signatures + quarterly third-party audit + 2-of-3 oracle consensus |
| **Registered independent appraisers (M2)** | Licensed real estate appraisers signing NAV attestations | Inflated / deflated NAV | Quarterly rotation requirement + on-chain artifact hash + cadence-window staleness check |
| **Registered reserve engineers (M3)** | SPE-PRMS-credentialed engineers signing reserve attestations | Inflated / deflated reserve volumes | Independent attestation rotation + 2-quarter freshness window + signed report hash |
| **Operators (M3)** | Mineral / oil / gas operators signing production reports | Falsified production figures | JOA-encoded waterfall enforces structural distribution; verified-engineer attestation independent of operator |
| **Ed25519 cryptography** | NIST-standardized signature algorithm | Signature forgery | Cryptographic standard — no known practical attack |
| **Anchor framework** | Smart contract development framework | Framework vulnerability | Coral-maintained; widely audited; Solana ecosystem standard |

### 2.2 What the System Does NOT Trust

| Untrusted Component | Attack Vector | Defense |
|---|---|---|
| **External DEXs** (Raydium, Orca, Jupiter) | Bypass Transfer Hook entirely | CEDEX is the only venue — tokens never leave RWA Tokens infrastructure |
| **Individual admin key holders** | Rogue key holder | 5-of-9 multi-sig — no single key can execute |
| **Groovy Company, Inc. itself** | Insider threat, compromised admin | Immutable Transfer Hook controls — the platform operator cannot weaken protections |
| **Governance voters** | Governance capture | 42 controls and the `Module` discriminator are outside governance scope — hard-coded immutability |
| **Oracle providers** (Chainalysis, TRM Labs) | False risk scores | Dual-provider cross-validation — both must agree |
| **Single appraiser (M2)** | Inflated NAV through repeated overstatement | Rotation requirement + cadence-window staleness alert; circuit breakers operate against most recent NAV regardless of source |
| **Single reserve engineer (M3)** | Inflated reserve volumes for higher token valuation | Independent attestation; freshness window forces re-attestation; reserve attestation is a backing record, not directly a price |
| **Operator self-reports (M3)** | Operator inflates production to drive token price, then dumps | JOA waterfall is structural; operator cannot bypass; reserve engineer attestation independent of operator |
| **Internet connectivity** | Network partition, DDoS | Fail-safe: oracle staleness → halt (custody) or degrade (AML/OFAC) or warn (M2 NAV) or halt (M3 reserve >2 quarters) |
| **Users** | Social engineering, compromised wallets | On-chain enforcement regardless of wallet behavior |
| **Frontend applications** | Spoofed UI, modified client | Transfer Hook enforced by Solana runtime — frontend is UX only |

### 2.3 Trust Boundary Diagram

```
TRUSTED                                    UNTRUSTED
─────────────────────────────────────────────────────────
Solana Runtime                          │  External DEXs
  ├─ Token-2022 program                 │  User frontends
  ├─ Transfer Hook invocation           │  Third-party wallets
  ├─ Ed25519 precompile                 │  Raw CLI transactions
  └─ Consensus (PoH + Tower BFT)        │  Governance voters
                                        │  Individual key holders
Empire Stock Transfer                   │
  ├─ Custody balance (all modules)      │  Oracle network (partial)
  ├─ Ed25519 attestation                │    ├─ Single provider failure
  ├─ M1: Common B authorization signing │    └─ Network latency
  └─ §17A regulatory obligations        │
                                        │  Module-specific signers
Registered Appraisers (M2)              │    ├─ Single-appraiser bias (M2)
  ├─ Licensed credentials               │    ├─ Single-engineer bias (M3)
  ├─ Ed25519 NAV attestation            │    └─ Operator self-reports (M3)
  └─ Reappraisal cadence                │
                                        │  Groovy Company, Inc. (operator)
Registered Reserve Engineers (M3)       │    ├─ Cannot weaken 42 controls
  ├─ SPE-PRMS credentials               │    ├─ Cannot extract from Global Pool
  ├─ Ed25519 reserve attestation        │    ├─ Cannot shorten holding periods
  └─ Quarterly cadence                  │    └─ Cannot change Module discriminator
                                        │
RWA Tokens On-Chain Programs            │
  ├─ Immutable Transfer Hook (42 ctrls) │
  ├─ Immutable Liquidity Pool            │
  ├─ Module discriminator immutability   │
  └─ Certora-verified invariants (8)     │
```

---

## 3. Threat Model

### 3.1 Threat Categories

| Category | Examples | Severity | Primary Defense Layer |
|---|---|---|---|
| **On-chain exploit** | Smart contract vulnerability, arithmetic overflow, reentrancy | Critical | Formal verification + audit + fuzz testing |
| **Oracle manipulation** | False custody attestation, stale OFAC data, AML score gaming, false appraisal (M2), false reserve attestation (M3), falsified production report (M3) | Critical | Ed25519 signatures, dual-provider, staleness halts, cadence rotation |
| **Economic attack** | Flash loan, sandwich attack, price manipulation, wash trading, NAV manipulation (M2), distribution drainage (M3) | High | Circuit breakers, TWAP / NAV / attestation references, price impact limits, Jito MEV protection, JOA waterfall |
| **Key compromise** | Admin key theft, multi-sig collusion, appraiser key theft, reserve engineer key theft | High | 5-of-9 geographic distribution, 24h timelock, key rotation, governance supermajority |
| **Infrastructure attack** | RPC DDoS, oracle network failure, Solana congestion | Medium | Helius dedicated cluster, Triton failover, fail-safe oracle design |
| **Social engineering** | Phishing, copycat tokens, impersonation, fake-property listings (M2), fake-reserve claims (M3) | Medium | On-chain issuer / operator verification, Empire KYC gate, single verified venue |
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
| **Module 2 — appraisal-fraud rings** | Paid-appraiser collusion, falsified property records | Inflate NAV before exit | Inflated appraisals, deflated reappraisals during distress |
| **Module 3 — operator self-dealing** | Operator signing key, production-report authority | Inflate production figures, drive price, dump | False production reports, reserve overstatement, JOA waterfall manipulation |

---

## 4. Attack Surface Analysis

### 4.1 On-Chain Attack Surface

| Surface | Attack | Mitigation | Verified By |
|---|---|---|---|
| CPMM arithmetic | Overflow/underflow in u64 multiplication | u128 checked arithmetic — all intermediates | Certora Prover (E.5) |
| Transfer Hook logic | Control bypass via unexpected account layout | CEI pattern enforcement — account owner, size, type verified | Quantstamp + Halborn audit |
| PDA derivation | PDA collision / substitution | Deterministic seeds with bump verification | Anchor framework standard |
| CPI reentrancy | Recursive call exploiting intermediate state | Solana runtime prevents CPI reentrancy by design | Solana architecture |
| Account confusion | Wrong account type passed as oracle | Account discriminator check (8-byte Anchor prefix) | Anchor framework |
| Mint authority | Unauthorized minting inflating supply | Mint authority disabled or held by multi-sig. Control 1 verifies supply ≤ custody on every transfer. | Certora Prover (E.1) |
| Global Pool extraction | Any instruction reducing pool balance | No withdrawal function exists. Immutable program (no upgrade authority). | Certora Prover (E.3) |
| Holding period bypass | Early unlock through governance or admin | Holding period parameters are immutable — governance cannot shorten. | Hard-coded constants |
| Transfer Hook removal | Removing hook after mint creation | SPL Token-2022 standard — hook address permanently stored in mint account. | Solana runtime property |
| Module discriminator change | Switch a mint's `Module` to bypass module-specific oracle | `Module` is immutable post-init in `SecurityConfig`. No instruction can mutate. | Certora Prover (E.7) |
| Module-conditional check bypass | Skip module-specific oracle read by passing wrong oracle account | `ExtraAccountMetaList` resolution is module-aware; account-type discriminator + module-mismatch error (7011) | Anchor framework + audit |
| Module 3 distribution drainage | Trigger duplicate distribution from same production report | `ProductionReport.distribution_executed` flag; Error 7014 on retry | Audit |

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
| TWAP oracle (M1) | Price manipulation to trigger/avoid breaker | 60-observation minimum + 30-min window + 3σ outlier rejection | Sustained manipulation required |
| EDGAR oracle | Tampered filing data | SEC-sourced via official RSS + EFTS API — signed at source | Last batch; IDOS flagged stale |
| **Common B Auth (M1)** | False board-resolution claim | Ed25519 signature against Empire-relay key; on-chain `board_resolution_ref` hash | Disposition flips to `Expired` → Error 6043 on issuance |
| **Common B Auth (M1)** | Authorization expiration unnoticed | `validity_window_secs` and `disposition` checked on every transfer involving issuance | Halt issuance; secondary trading continues |
| **Property Appraisal (M2)** | Inflated NAV via collusive appraiser | Independent appraiser registration; rotation requirement; on-chain document hash | NAV updates become public record; fraud surfaceable post-hoc |
| **Property Appraisal (M2)** | Stale appraisal past cadence window | `next_reappraisal_at` field; disposition flips to `Overdue` | Warn-only by default (Error 6044); operator can configure halt |
| **Property Appraisal (M2)** | Appraiser key theft | Ed25519 signature + key rotation protocol; emergency revocation via multi-sig | Old key deauthorized; new attestation required |
| **Reserve Attestation (M3)** | Falsified SPE-PRMS report | Reserve engineer registration + SPE-PRMS credential check at registration; signed report hash on-chain | Falsification detectable via independent audit; `quarters_since_attestation` forces refresh |
| **Reserve Attestation (M3)** | Stale attestation past 2 quarters | Hard-coded freshness gate at 2 quarters | Halt all transfers (Error 6045) |
| **Reserve Attestation (M3)** | Reserve engineer key theft | Ed25519 + key rotation; emergency revocation | Old key deauthorized; new attestation required |
| **Production Report (M3)** | Operator inflates production figures | JOA waterfall is structural — operator cannot bypass; reserve engineer attestation independent of operator | Inflation surfaces in next reserve attestation |
| **Production Report (M3)** | Operator key theft | Ed25519 + rotation; reports are time-stamped and idempotent | New operator key registered via multi-sig |
| **Production Report (M3)** | Replay of past production report to trigger duplicate distribution | `ProductionReport.distribution_executed` flag; Error 7014 | Single distribution per report |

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
| Token impersonation | Copycat tokens on external platforms | Only Empire-verified issuers create RWA Tokens mints on CEDEX. Single verified venue. | 19 copycats deployed across GRLF (6) + MSPC (13) — zero possible on CEDEX |
| Community confusion | "Which token is real?" | Mints require Empire custody deposit + on-chain issuer verification | Direct beta observation — community flooded with support requests |
| Phishing | Fake CEDEX frontend | Domain verification, certificate pinning, official links only from rwatokens.net | — |
| Insider trading | Employee front-running issuer launches | Insider Trading Policy (V10), restricted trading windows, compliance monitoring | — |
| **Module 2** — fake property listings | Fraudulent issuer claims to tokenize a property they do not own | Empire KYB at issuer onboarding includes title verification; property-corp Common B custody at Empire | — |
| **Module 3** — fake reserve claims | Operator overstates reserves at onboarding to attract investors | SPE-PRMS attestation by registered engineer required at issuance; quarterly re-attestation | — |
| **Module 3** — JOA misrepresentation | Operator claims JOA terms different from on-chain encoded waterfall | On-chain `WaterfallConfig` is the binding distribution logic; off-chain JOA disclosure must reconcile to on-chain | — |

---

## 5. Control-to-Threat Mapping

Every Transfer Hook control maps to a specific threat it mitigates. Module-conditional controls (6043, 6044, 6045) are additive on top of the 42 baseline controls.

| Threat | Controls | Error Codes | Defense Mechanism |
|---|---|---|---|
| **Unauthorized minting / supply inflation** | 1–6 | 6001, 6002 | Ed25519 custody oracle: supply ≤ custodied backing on every transfer (all modules) |
| **Unverified investor trading** | 7–10 | 6002, 6003 | Empire KYC/KYB whitelist gate on every transfer |
| **Sanctioned entity trading** | 11–13, 30–34 | 6003–6007 | Three-layer OFAC screening + dual AML scoring per transfer |
| **Whale accumulation** | 15–19 | 6004, 6020–6023 | 4.99% max per wallet + velocity + cross-wallet detection |
| **Flash crash / cascade dump** | 20–23 | 6005, 6006 | Circuit breaker: >10% in 5min → halt. >2% single impact → block. Volume spike detection. Module-specific reference: TWAP (M1) / NAV (M2) / attested (M3) |
| **Early resale (Rule 144 / Reg S)** | 24–29 | 6024 | On-chain `HoldingPeriodAccount` with jurisdiction-specific timer (uniform across modules) |
| **Issuer distress** | 35–38 | 6008 | Protective conversion triggers on bankruptcy, enforcement, loss of Empire |
| **Regulatory emergency** | 42 | 6042 | Immediate freeze — Legal Counsel + 3-of-5 multi-sig |
| **Audit trail integrity** | 39–40 | — | Immutable on-chain compliance record + hash chain verification |
| **Governance capture** | 41 | 6041 | Parameters bounded by hard-coded ranges. 42 controls + `Module` discriminator immutable. |
| **Module 1 — Common B authorization expiration** | M1-cond | **6043** | `CommonBAuthAccount.disposition` checked on issuance; `Active` required |
| **Module 2 — Stale NAV reference** | M2-cond | **6044** | `AppraisalOracle` cadence-window check; warn-only by default; configurable to halt |
| **Module 3 — Stale reserve attestation** | M3-cond | **6045** | `ReserveOracle.quarters_since_attestation > 2` → halt all transfers |
| **Module 3 — Distribution drainage** | AMM | 7014 | `ProductionReport.distribution_executed` flag; idempotent distribution |
| **Module 3 — JOA waterfall manipulation** | AMM | 7013 | `WaterfallConfig.layers` allocation_bps must sum to 10,000; immutable post-init |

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
| **Module 2 appraiser registration** | 3-of-5 | 5 | — | Appraiser key registration / rotation / revocation (48h timelock) |
| **Module 3 reserve engineer registration** | 3-of-5 | 5 | — | Engineer key registration / rotation / revocation (48h timelock) |
| **Module 3 operator registration** | 3-of-5 | 5 | — | Operator key registration / rotation / revocation (48h timelock) |

### 6.2 Key Storage

| Key Type | Storage | Backup | Rotation |
|---|---|---|---|
| Multi-sig signer keys | Ledger Enterprise HSM | Encrypted cold backup in geographically separate safe deposit | Annual or on personnel change |
| Empire attestation key | Empire internal HSM | Empire custody infrastructure | Empire-managed per §17A requirements |
| Module 2 appraiser keys | Appraiser-managed (HSM recommended) | Per-appraiser policy | On reappraisal cycle change or annual |
| Module 3 reserve engineer keys | Engineer-managed (HSM recommended) | Per-engineer policy | Quarterly or on engagement change |
| Module 3 operator keys | Operator-managed (HSM recommended) | Per-operator policy | On material organizational change or annual |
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
| Module 2 appraiser key stolen | False NAV attestations until detected | On-chain document hash mismatch with off-chain artifact; appraiser rotation cadence forces refresh | Multi-sig revokes appraiser key; appraiser engagement terminated; new appraiser registered |
| Module 3 reserve engineer key stolen | False reserve attestations until detected | 2-quarter freshness window forces re-attestation; independent third-party audit | Multi-sig revokes engineer key; new engineer registered with fresh SPE-PRMS attestation |
| Module 3 operator key stolen | False production reports → false distribution amounts | JOA waterfall is structural — operator cannot redirect distribution; reserve engineer attestation independent | Multi-sig revokes operator key; operator's signing authority transferred to authorized successor |
| Oracle relay key stolen | Stale/false oracle data injection | Signed payloads include slot — stale payloads rejected. 2-of-3 consensus catches mismatch. | Rotate relay key. Oracle continues via backup. |

### 6.4 Key Rotation Protocol

```
1. New key generated on Ledger Enterprise HSM (or appraiser/engineer/operator HSM)
2. New key proposed via governance (ParameterAdjustment or AppraiserRegistration etc.)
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
Step 4:  Certora re-verification — all 8 invariants must pass on new code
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
| Change `Module` discriminator on existing mints | `SecurityConfig.module` is immutable post-init — Certora invariant E.7 |
| Bypass multi-sig requirement | Multi-sig enforced at Solana program level — not application logic |

### 7.3 Immutable Programs

| Program | Upgrade Authority | Implication |
|---|---|---|
| `rwa_liquidity_pool` | **None** | Cannot be upgraded. Ever. By anyone. This is the Global Pool permanence guarantee. |

---

## 8. Oracle Security

### 8.1 Asymmetric Fail-Safe Design

Oracle failures are not treated equally. The consequence of each failure determines the response severity:

| Oracle | Failure Mode | Risk of Continuing | Fail-Safe Response |
|---|---|---|---|
| **Custody** | Stale attestation | **Catastrophic** — trading without verified backing | **Reject ALL transfers** (Error 6001/6002) |
| **OFAC** | Stale SDN list | **High** — potential sanctions violation | Cache <24h. Halt ALL transfers >48h stale. |
| **AML** | Stale risk score | **Medium** — elevated compliance risk | Cache <6h. Flag stale for manual review. |
| **TWAP (M1)** | No price feed | **Medium** — circuit breaker disabled | Use last confirmed price. Disable breaker >5 min. |
| **EDGAR** | Feed delay | **Low** — delayed intelligence | Continue with last batch. Flag stale in IDOS. |
| **Common B Auth (M1)** | Authorization expired | **High for issuance**; Low for secondary | Halt issuance (Error 6043); secondary trading proceeds |
| **Property Appraisal (M2)** | Stale NAV (past cadence) | **Medium** — pricing reference may be inaccurate | Warn-only by default (Error 6044); circuit breakers continue against last attested NAV |
| **Reserve Attestation (M3)** | Stale attestation (>2 quarters) | **High** — backing record not current | **Halt ALL transfers** (Error 6045) |

The custody oracle has the strictest fail-safe because a custody discrepancy threatens the 1:1 backing guarantee — the foundational property of every RWA Tokens mint regardless of module. A stale AML score is a manageable risk. A wrong custody count is an existential threat. Reserve attestation staleness in Module 3 is similarly treated as an existential threat because the backing instrument's value is meaningfully tied to the attested reserve volume.

### 8.2 Oracle Consensus Model

```
                   ┌──────────────┐
                   │ Empire API   │ Primary — Ed25519 signed per block
                   │ (Ed25519)    │ (custody, all modules)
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
           │ Backup   │  │ Quarterly    │
           │ Oracle   │  │ Third-Party  │
           │ Node     │  │ Audit        │
           └──────────┘  └──────────────┘

           ┌──────────────────────────┐
           │ Module 2 Appraisal Chain │
           │  Independent appraiser   │ Ed25519 NAV attestation
           │  ↓                       │ Signed report hash on-chain
           │  Cadence rotation        │ next_reappraisal_at enforced
           │  ↓                       │
           │  Disposition state       │ Active / Approaching / Overdue
           └──────────────────────────┘

           ┌──────────────────────────┐
           │ Module 3 Reserve Chain   │
           │  Reserve engineer        │ Ed25519 SPE-PRMS attestation
           │  ↓                       │ Signed report hash on-chain
           │  Quarterly cadence       │ quarters_since_attestation tracked
           │  ↓                       │
           │  Operator (independent)  │ Ed25519 production reports
           │  ↓                       │ JOA waterfall enforced on-chain
           │  Distribution            │ Idempotent (Error 7014 on retry)
           └──────────────────────────┘
```

### 8.3 Ed25519 Attestation Security

| Property | Implementation |
|---|---|
| **Signature algorithm** | Ed25519 (EdDSA on Curve25519) — NIST-standardized |
| **Key registration** | Each signing authority's public key registered on-chain at oracle initialization |
| **Custody payload structure (all modules)** | `mint (32B) + custody_balance (8B) + token_supply (8B) + slot (8B) + timestamp (8B)` = 64 bytes |
| **Appraisal payload (M2)** | `mint (32B) + attested_nav (8B) + appraisal_date (8B) + document_hash (32B)` = 80 bytes |
| **Reserve attestation payload (M3)** | `mint (32B) + reserve_volume_boe (8B) + attestation_date (8B) + document_hash (32B) + reserve_category (1B)` = 81 bytes |
| **Production report payload (M3)** | `mint (32B) + report_id (8B) + period_end (8B) + production_volume_boe (8B) + gross_revenue (8B) + report_hash (32B)` = 96 bytes |
| **Replay prevention** | Slot number / report_id in payload — past attestations rejected |
| **Verification** | Solana Ed25519 precompile — verified in same transaction as state update |
| **Key rotation** | Per-authority. New key registered on-chain via multi-sig. Old key deauthorized. |

### 8.4 Oracle Security Properties

| Property | Mechanism |
|---|---|
| Single-oracle compromise resistance | 2-of-3 consensus required for approval decisions (custody) |
| Replay attack prevention | Ed25519 signatures include slot + timestamp / report_id — stale rejected |
| Price manipulation resistance | TWAP (M1, 30-min window, 60 obs minimum, 3σ outlier rejection); NAV anchored to most recent attestation (M2); reserve-anchored reference (M3) |
| SDN evasion resistance | Three-layer screening: exact address + fuzzy entity + 2-hop graph clustering |
| AML score gaming | Dual-provider (Chainalysis + TRM Labs) — different ML models and training data |
| **Single-appraiser bias resistance (M2)** | Cadence-based rotation; on-chain artifact hash enables post-hoc audit |
| **Reserve falsification resistance (M3)** | Independent reserve engineer separate from operator; SPE-PRMS credential check; 2-quarter freshness gate |
| **Operator self-dealing resistance (M3)** | JOA waterfall is structural; operator cannot redirect distribution; reserve engineer attestation independent of operator |
| **Distribution replay resistance (M3)** | `ProductionReport.distribution_executed` flag; idempotent execution |

---

## 9. Economic Attack Analysis

### 9.1 Flash Loan Attack

**Attack:** Borrow massive capital in a single block, manipulate price, extract profit, repay loan — all atomically.

**Why it fails on CEDEX (all modules):**

| Defense | Mechanism | Control |
|---|---|---|
| Price impact limit | >2% single-trade impact → block | Control 21 (Error 6021) |
| Volume halt | >30% daily sell per wallet → 24h halt | Control 23 (Error 6037) |
| Reference deviation | Requires sustained manipulation across 60 observations / 30 minutes (M1) or against attested NAV (M2) / attested reserve reference (M3) | Control 20 |
| Circuit breaker | >10% price move in 5 min → 15-min halt | Control 20 (Error 6005) |

Flash loans require large single-block execution. The 2% price impact limit makes the profit margin insufficient after accounting for fees (5%) and slippage. The attack is economically irrational across all three modules.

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
| Immutable pool program | `rwa_liquidity_pool` has no upgrade authority — cannot add withdrawal. |
| Formal verification | Certora Prover invariant E.3: no instruction can reduce Global Pool balance. |
| Per-issuer isolation | Issuers do not control pool capital. Pool is protocol-owned. |

### 9.6 Module 2 — NAV Manipulation

**Attack:** Inflate NAV through paid-appraiser collusion to drive token price up, then dump tokens before next reappraisal corrects it.

**Why it is structurally constrained:**

| Defense | Mechanism |
|---|---|
| Independent appraiser registration | Appraiser keys registered via 3-of-5 multi-sig with credential review at registration |
| Cadence rotation requirement | Same appraiser cannot consecutively perform reappraisals beyond a defined cycle |
| On-chain artifact hash | `AppraisalOracle.document_hash` is the SHA-256 of the appraisal report — tampering is detectable post-hoc |
| Circuit breakers operate against current NAV | A sudden NAV jump triggers Control 20 circuit breaker (15-min halt) — limits cascade |
| 4.99% wallet limit | Even with inflated NAV, no single wallet can dump >4.99% — Control 15 |
| Reappraisal cycle correction | Next cycle's appraisal corrects the inflation; tokens revert to true NAV |

**Residual risk:** A single inflated cycle followed by immediate dumping by the inflater could extract value if the inflater holds <4.99% supply and exits within the cycle window. This is a known limitation of any NAV-anchored asset class. Mitigations beyond on-chain controls include: SEC enforcement against fraudulent appraisal disclosures (Reg D anti-fraud provisions), independent third-party audit of the appraisal artifact hash on-chain (anyone can recompute the SHA-256), and rotation requirements that prevent repeated inflation by the same appraiser.

### 9.7 Module 3 — Reserve / Distribution Manipulation

**Attack vectors specific to Module 3:**

| Attack | Mitigation | Residual Risk |
|---|---|---|
| **Inflated reserve attestation** by colluding engineer | SPE-PRMS credential required at registration; 2-quarter freshness gate forces refresh; independent audit possible via on-chain document hash | Single inflated cycle window — same as M2 NAV manipulation |
| **Falsified production report** to trigger oversized distribution | Reserve engineer attestation is independent of operator; production volume must be consistent with attested reserves; future attestations expose inconsistency | Operator can drain a single distribution within the freshness window before exposure |
| **Distribution drainage** via report replay | `ProductionReport.distribution_executed` flag; Error 7014 on duplicate execution | None — idempotent at protocol level |
| **JOA waterfall manipulation** at registration | `WaterfallConfig` is immutable post-init; allocation_bps must sum to 10,000; on-chain config is the binding distribution logic | Off-chain JOA disclosure must reconcile to on-chain waterfall — discrepancy detectable by any token holder |
| **Operator self-distribution** of token-holder share | Recipient pubkeys for "TokenHolders" RecipientType resolved from on-chain holder list at distribution time — operator cannot redirect | None — structural |
| **Coordinated dump after favorable production report** | Same circuit breakers and 4.99% limits as other modules; production-report ingestion does not bypass the 42 controls | Standard module-agnostic dump risk |

**Why CORECM remains structurally honest at the protocol level:** Reserve engineer attestation and operator production reports are authored by **different signing authorities**. The operator cannot self-attest reserves; the engineer cannot self-distribute production proceeds. The JOA waterfall is encoded at mint creation and cannot be silently changed. The protocol enforces structural separation that historically depends on contract law and audit in legacy CORECM operations.

---

## 10. Formal Verification

Eight invariants verified via Certora Prover symbolic execution. Each invariant provides a mathematical proof — not a test result — that a critical property holds under ALL possible execution conditions.

### 10.1 Invariant Registry

| ID | Property | Formal Statement | Implication |
|---|---|---|---|
| **E.1** | No Unauthorized Minting | `∀ s→s': mint_to ⟹ custody_oracle(s').custody_balance ≥ s'.supply ∧ Ed25519.valid` | Supply cannot increase without verified Empire custody deposit (all modules) |
| **E.2** | Custody Ratio | `∀ s, t: t executes ⟹ s.custody.custody_balance ≥ s.supply ∧ s.custody.slot ≥ current - 1` | Every transfer has verified 1:1 backing at execution time (all modules) |
| **E.3** | Pool Non-Extractability | `¬∃ i: execute(i, s) → s' where s'.pool_balance < s.pool_balance` | No instruction can reduce Global Pool balance. Withdrawal impossible. |
| **E.4** | Hook Completeness | `∀ t on hook-mint: Token2022.transfer(t) ⟹ hook(t) invoked ∧ (hook = Err ⟹ revert)` | Every transfer triggers hook. Rejection causes atomic revert. |
| **E.5** | Fee Accuracy | `∀ swap s: |actual_fee - (a × 500/10000)| ≤ 1` | Fee within 1 lamport of expected. Rounding floors (favors pool). |
| **E.6** | Circuit Breaker Correctness | `∀ t: (impact > θ) ⟺ rejected` | Breaker activates if and only if threshold exceeded against module-specific reference |
| **E.7** | Module Discriminator Immutability (NEW) | `∀ s, s', i: execute(i, s) → s' ⟹ s.security_config.module = s'.security_config.module` | A mint's `Module` cannot be changed after initialization by any instruction |
| **E.8** | Reserve Attestation Freshness Gate (NEW, M3) | `∀ t on M3-mint: transfer(t) ⟹ reserve_oracle.quarters_since_attestation ≤ 2 ∨ rejected(6045)` | M3 transfers require fresh reserve attestation; 2+ quarters stale → atomic reject |

### 10.2 Verification Scope

| Program | Certora | Quantstamp | Halborn | OtterSec |
|---|---|---|---|---|
| `rwa_transfer_hook` | E.1, E.2, E.4, E.6, E.7, E.8 | Full audit | Full audit | — |
| `rwa_amm` | E.5 (fee) | — | — | Full audit |
| `rwa_liquidity_pool` | E.3 (non-extract) | — | — | — |
| `rwa_governance` | — | — | Full audit | — |
| `rwa_oracle_aggregator` | — | Full audit | — | — |

---

## 11. Pre-Rebrand Beta Incident Post-Mortems

Three beta deployments on Solana Mainnet provided empirical validation of every security assumption. The deployments were conducted under the predecessor brand OTCM Protocol (dba cancelled May 1, 2026); the platform has since rebranded to RWA Tokens with corporate identity Groovy Company, Inc. The attacks were real, measured, and on-chain. The findings drove the Module 1 architecture; Modules 2 and 3 inherit the same Transfer Hook backbone and CEDEX-only venue restriction.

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

**Architectural response:** Built custom AMM (Layer 4) + CEDEX (Layer 5). RWA Tokens mints never leave platform infrastructure. All trades execute through Transfer Hook. Applies to all three modules.

### 11.2 GRLF — Bot Dominance + Copycats (December 2025)

| Metric | Value |
|---|---|
| Price collapse | -93.69% |
| Bot share of activity | 85% (34 of 40 post-launch transactions) |
| Human share | 15% (6 transactions) |
| Copycat tokens | 6 across Pump.fun, Raydium, Moonshot |
| Unauthorized LP | Created by third-party bot 54 min after mint |

**Root cause:** Same as GROO — external DEX bypass. Additional finding: unauthorized LP creation by adversary bots.

**Architectural response:** Protocol-controlled pool creation (only the platform can initialize CEDEX pools). Empire KYC/KYB required for token creation — copycat deployment structurally impossible. Module 2 and Module 3 inherit the same protocol-controlled-pool restriction.

### 11.3 MSPC — Infrastructure Bottleneck (November 2025)

| Metric | Value |
|---|---|
| Copycat tokens | 13 across external platforms |
| RPC bottleneck | 50 sendTx/sec exceeded — cooldown bypassed |
| Transactions beyond limit | Processed without security controls |

**Root cause:** Helius RPC tier (200 req/sec, 50 sendTx/sec) insufficient for launch volume. Bots consumed RPC capacity, legitimate users saw failures.

**Architectural response:** Dedicated Helius cluster (500+ req/sec) + Triton failover + transaction queuing. Capacity sufficient for all three modules at production scale.

### 11.4 Beta Summary

| Finding | Confirmed Across | V10 Mitigation |
|---|---|---|
| External DEXs bypass ALL 42 controls | GROO, GRLF, MSPC | CEDEX-only venue. Custom AMM with native Token-2022 support. |
| 85% of activity is automated bots | GRLF | Jito MEV protection, circuit breakers, commit-reveal |
| Unauthorized LP creation by bots | GRLF | Protocol-controlled pool initialization (all modules) |
| 19 copycat tokens across 3 launches | GRLF (6), MSPC (13) | Empire-verified issuers only. On-chain issuer / operator verification (all modules). |
| RPC capacity limits enable bypass | MSPC | Dedicated Helius cluster + Triton failover |
| Contract-level controls survive external DEX | All three | Confirms: liquidity lock + vesting work everywhere. Hook-dependent controls need CEDEX. |

See [[Whitepaper Section 17 — Pre-Rebrand Empirical Validation](https://claude.ai/chat/Whitepaper-V10#section-17)](Whitepaper-V10#section-17) for the complete on-chain forensic record.

---

## 12. Incident Response

### 12.1 Severity Classification

| Severity | Definition | Response SLA | Escalation |
|---|---|---|---|
| **P0 — Active Exploit** | Funds at risk, control bypass confirmed, custody discrepancy, M3 reserve attestation forgery, M2 appraiser key compromise | 15 minutes | CTO + Legal Counsel + all multi-sig holders |
| **P1 — Service Degradation** | Oracle stale, CEDEX latency >10s, RPC failover triggered, M2 appraisal cycle missed, M3 attestation approaching halt threshold | 1 hour | CTO + DevOps lead |
| **P2 — Partial Failure** | Single oracle degraded (cached serving), non-critical feature unavailable, M1 Common B authorization approaching expiry | 4 hours | On-call engineer |
| **P3 — Monitoring Alert** | Threshold warning, unusual pattern, non-exploitable anomaly | 24 hours | On-call engineer |

### 12.2 P0 Response Procedure

```
1. DETECT: Automated monitoring alerts (Datadog + PagerDuty)
     OR manual report via security@rwatokens.net

2. TRIAGE (15 min SLA):
   - Confirm exploit — on-chain evidence
   - Identify affected mints and module(s)
   - Estimate funds at risk

3. CONTAIN (immediate):
   - Control 42: Regulatory freeze on affected mint(s)
     Requires: Legal Counsel + 3-of-5 multi-sig
   - For M2: revoke compromised appraiser key (3-of-5 multi-sig)
   - For M3: revoke compromised engineer/operator key (3-of-5 multi-sig)
   - Notify Empire Stock Transfer compliance (15-min SLA)
   - Disable CEDEX trading for affected pairs

4. INVESTIGATE:
   - Full on-chain forensics — transaction trace
   - Oracle state audit — attestation history (custody + module-specific)
   - Smart contract review — identify vulnerability

5. REMEDIATE:
   - If program vulnerability → emergency upgrade (5-of-9 + Certora re-verify)
   - If oracle issue → rotate oracle keys, verify backup consensus
   - If key compromise → emergency key rotation
   - If M2 appraisal forgery → trigger emergency reappraisal by alternate appraiser
   - If M3 reserve forgery → trigger emergency re-attestation by alternate engineer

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
| Affected appraiser / engineer / operator (M2/M3) | Direct phone + encrypted email | 1-hour SLA on key-compromise P0 |
| Institutional investors | Direct notification via CEDEX portal | Within 1 hour of confirmed P0 |
| Public / community | Status page + social media | After containment (not during active response) |
| SEC / regulators | Formal notification if SAR threshold met | Per 31 CFR §1020.320 requirements |

---

## 13. Bug Bounty Program

### 13.1 Scope

| In Scope | Out of Scope |
|---|---|
| `rwa_transfer_hook` — all 42 controls + module-conditional checks | Third-party dependencies (Solana, Anchor, Token-2022) |
| `rwa_amm` — CPMM logic, fee routing, Module 3 distribution waterfall | Social engineering attacks |
| `rwa_liquidity_pool` — extraction attempts | Denial of service (volumetric) |
| `rwa_oracle_aggregator` — attestation verification (custody, OFAC, AML, M1 Common B Auth, M2 appraisal, M3 reserve, M3 production reports) | Frontend/UI issues |
| `rwa_governance` — proposal execution | Known issues already in remediation |
| CEDEX API — authentication, authorization | Rate limiting behavior |

### 13.2 Rewards

| Severity | Impact | Reward |
|---|---|---|
| **Critical** | Fund extraction, control bypass, supply inflation, Global Pool drainage, M3 distribution drainage | Up to $100,000 |
| **High** | Oracle manipulation, key compromise path, fee bypass, holding period bypass, M3 reserve attestation forgery, M2 appraisal forgery | Up to $25,000 |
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
| Module discriminator change | Switch a mint's `Module` to bypass module-specific oracle | $100,000 |
| **Module 3 distribution drainage** | Trigger duplicate or oversized distribution from a single production report | $100,000 |
| **Module 3 JOA waterfall manipulation** | Mutate `WaterfallConfig` post-init or redirect distribution recipients | $75,000 |
| **Module 2 appraisal signature forgery** | False NAV attestation without registered appraiser key | $75,000 |
| **Module 3 reserve attestation signature forgery** | False reserve attestation without registered engineer key | $75,000 |
| Fee routing bypass | Trade without 5% fee collection | $50,000 |
| Holding period early unlock | Transfer before Rule 144 / Reg S elapsed | $50,000 |
| Module-conditional check bypass | Trade exceeding M2 / M3 freshness gates without rejection | $25,000 |
| Circuit breaker bypass | Trade exceeding 2% impact without rejection | $25,000 |

---

## 14. Responsible Disclosure

### 14.1 Reporting

| Channel | Contact |
|---|---|
| **Email** | security@rwatokens.net |
| **Encrypted** | PGP key published at rwatokens.net/security/pgp |
| **Response SLA** | Acknowledgment within 24 hours. Triage within 72 hours. |

### 14.2 Disclosure Policy

- **Embargo period:** 90 days from report acknowledgment before public disclosure
- **Coordination:** Reporter and Groovy Company, Inc. agree on disclosure timeline
- **Credit:** Reporter credited in security advisory (unless anonymity requested)
- **Safe harbor:** Good-faith security research conducted within scope will not result in legal action

### 14.3 What to Include in a Report

```
- Description of vulnerability
- Affected program(s) and instruction(s)
- Affected module(s) (M1 / M2 / M3 / All)
- Steps to reproduce (localnet or devnet preferred)
- Proof of concept (code or transaction)
- Estimated severity and impact
- Suggested mitigation (if any)
```

---

## Related Documentation

- [[Smart Contract Reference V10](https://claude.ai/chat/Smart-Contract-Reference)](Smart-Contract-Reference) — Program instructions, accounts, error codes (rwa_* programs)
- [[SDK Reference V10](https://claude.ai/chat/SDK-Reference)](SDK-Reference) — Error handling and recovery patterns; `client.equity` (M1), `client.appraisal` (M2), `client.reserves` (M3)
- [[Whitepaper V10](https://claude.ai/chat/Whitepaper-V10)](Whitepaper-V10) — Comprehensive Technical Whitepaper
  - [[Section 3 — Transfer Hooks (42 Security Controls)](https://claude.ai/chat/Whitepaper-V10#section-3)](Whitepaper-V10#section-3)
  - [[Section 6 — Oracle Network](https://claude.ai/chat/Whitepaper-V10#section-6)](Whitepaper-V10#section-6)
  - [[Section 13 — Module 1: ST22 Equity Issuer Operations](https://claude.ai/chat/Whitepaper-V10#section-13)](Whitepaper-V10#section-13)
  - [[Section 14 — Module 2: Real Estate Property Appraisal](https://claude.ai/chat/Whitepaper-V10#section-14)](Whitepaper-V10#section-14)
  - [[Section 15 — Module 3: CORECM Reserve Attestation](https://claude.ai/chat/Whitepaper-V10#section-15)](Whitepaper-V10#section-15)
  - [[Section 17 — Pre-Rebrand Empirical Validation](https://claude.ai/chat/Whitepaper-V10#section-17)](Whitepaper-V10#section-17)

---

*RWA Tokens Security Model · V10.0 · May 2026 · Groovy Company, Inc.*
*Prepared by: Frank Yglesias, Chairman & CTO, Groovy Company, Inc.*