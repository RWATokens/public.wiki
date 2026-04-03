# OTCM Protocol Architecture Decision Records

**ADR-001 through ADR-010 · Evidence-Based Engineering Decisions**

Every major OTCM Protocol architectural decision is documented below with context, alternatives considered, decision rationale, consequences, and — where applicable — empirical evidence from beta deployments. This is how an engineering organization operates: decisions are deliberate, documented, and traceable.

---

## ADR Format

Each record follows a standard structure:

- **Status:** Accepted / Superseded / Deprecated
- **Date:** When the decision was finalized
- **Context:** The problem or constraint that required a decision
- **Decision:** What was decided
- **Consequences:** What follows from this decision (positive and negative)
- **Alternatives Considered:** What other options were evaluated and why they were rejected
- **Evidence:** Empirical data, regulatory citations, or technical measurements supporting the decision

---

## ADR Index

| ADR | Title | Status | Date |
|---|---|---|---|
| 001 | Solana over Ethereum | Accepted | June 2025 |
| 002 | Custom AMM over External DEXs | Accepted | December 2025 |
| 003 | Global Unified Pool over Per-Issuer Pools | Accepted | June 2025 |
| 004 | LP Tokens Burned — No Withdrawal Function | Accepted | June 2025 |
| 005 | Ed25519 Custody Attestation | Accepted | September 2025 |
| 006 | Dual-Provider AML (Chainalysis + TRM Labs) | Accepted | October 2025 |
| 007 | 5% Fee Structure | Accepted | June 2025 |
| 008 | Common Class B Replaces Series M | Accepted | March 2026 |
| 009 | GENIUS Act Stablecoin Settlement | Accepted | January 2026 |
| 010 | Jito Block Engine for MEV Protection | Accepted | December 2025 |

---

## ADR-001: Solana over Ethereum

**Status:** Accepted
**Date:** June 2025
**Deciders:** CTO (Frank Yglesias), CEO (Berj Abajian)

### Context

OTCM Protocol requires a blockchain that enforces compliance controls atomically on every token transfer — not as an application-layer overlay that can be bypassed. The January 28, 2026 Joint Staff Statement distinguishes Category 1 (issuer-sponsored, DLT in official records) from Category 2 (third-party sponsored, counterparty risk). Only runtime-enforced compliance achieves Category 1.

### Decision

Build exclusively on Solana Mainnet-Beta using SPL Token-2022 Transfer Hooks for compliance enforcement.

### Consequences

**Positive:**
- Transfer Hook enforcement is a Solana runtime property — no bypass path exists regardless of caller, frontend, or venue
- ~400ms block time matches Empire Stock Transfer's custody oracle refresh interval — real-time 1:1 verification
- ~$0.00025 per transaction vs $1–$50+ on Ethereum L1 — makes per-transfer compliance economically viable
- Sealevel parallel execution — concurrent Transfer Hook verifications across non-overlapping accounts
- 65,000+ TPS theoretical — headroom for thousands of compliance-verified trades

**Negative:**
- Smaller institutional ecosystem compared to Ethereum
- ERC-3643 (T-REX) has $32B+ in tokenized assets and 8+ years of market adoption
- Single-chain dependency until cross-chain bridge (Wormhole NTT) in Phase 2

### Alternatives Considered

| Alternative | Why Rejected |
|---|---|
| **Ethereum L1** | No native Transfer Hook equivalent. ERC-3643 compliance is an application-layer overlay — a direct EVM `transfer()` call bypasses all compliance. Gas cost ($1–$50+) makes per-transfer compliance economically unviable. 12-second block time too slow for real-time custody verification. |
| **Ethereum L2 (Arbitrum, Optimism, Base)** | Inherits ERC-3643 bypass vulnerability. L2 adds sequencer centralization risk. Compliance enforcement still at the application layer, not runtime. |
| **Polygon** | Same ERC-20 bypass path as Ethereum. No runtime-enforced compliance primitive. |
| **Avalanche** | Subnet architecture interesting but no equivalent to Transfer Hook enforcement. Smaller DeFi ecosystem than Solana. |
| **Aptos / Sui (Move-based)** | Move Prover enables formal verification, but neither chain has a Transfer Hook equivalent. Token transfer is a system call that doesn't natively invoke custom compliance logic. Nascent ecosystems with limited tooling. |

### Evidence

- **SEC Release No. 33-11412 (March 17, 2026):** Establishes Digital Securities as a recognized asset class. Category 1 Model B requires DLT in official shareholder records — runtime enforcement necessary.
- **ERC-3643 bypass risk:** Documented in Whitepaper V8 Section 11. Direct EVM `transfer()` call bypasses ONCHAINID compliance layer entirely. SPL Token-2022 has no such bypass path.
- **Cost comparison:** 42 control checks at $0.00025/tx (Solana) vs $5–$50/tx (Ethereum L1) = 20,000x–200,000x cost difference per compliance-verified transfer.

---

## ADR-002: Custom AMM over External DEXs

**Status:** Accepted
**Date:** December 2025
**Deciders:** CTO (Frank Yglesias)
**Supersedes:** Original assumption that Raydium would serve as post-graduation trading venue

### Context

The original architecture assumed ST22 tokens would graduate to Raydium CPMM pools after the bonding curve phase. Beta deployments (GROO, GRLF, MSPC) proved this assumption catastrophically wrong. External DEXs call the original SPL Token Program — all 42 Transfer Hook controls are bypassed at the swap instruction level.

### Decision

Build a custom CPMM AMM engine (Layer 4) that natively invokes SPL Token-2022 Transfer Hooks on every swap. ST22 tokens never leave OTCM infrastructure.

### Consequences

**Positive:**
- All 42 controls execute on every trade — zero bypass risk
- Protocol-controlled pool creation — unauthorized LP creation impossible
- Fee routing enforced at the program level — cannot be circumvented
- Full CEDEX integration — compliance pre-flight + on-chain enforcement in one execution path
- SEC Category 1 Model B compliance maintained throughout token lifecycle

**Negative:**
- Must build and maintain custom AMM code — cannot leverage existing DEX infrastructure
- No Jupiter aggregator integration — ST22 tokens not discoverable through standard DEX aggregators
- Development cost: ~80,000 LOC (Rust/TypeScript) for AMM engine
- Reduced liquidity from broader Solana DeFi ecosystem

### Alternatives Considered

| Alternative | Why Rejected |
|---|---|
| **Raydium** | Partial Token-2022 support. Transfer Hooks disabled at swap. Beta confirmed: GROO -95.8%, GRLF -93.69%. 85% bot activity. $5.75M extracted. |
| **Orca** | Limited Token-2022 (whitelist-only). Transfer Hooks not implemented. CLMM design amplifies JIT attack surface. |
| **Jupiter** | Aggregates underlying DEXs — inherits all limitations. No independent Token-2022 support. |
| **Meteora** | Basic Token-2022. Hooks bypassed at swap. |
| **Serum/OpenBook** | Order book DEX. No Transfer Hook support. Would require protocol-level fork to add compliance. |
| **Wait for DEXs to add Transfer Hook support** | No economic incentive for DEXs to support hooks — unprotected tokens generate more volume, more fees, more MEV. The Alesia Doctrine: do not outsource your walls to your enemies. |

### Evidence

**On-chain, empirically verified across three beta deployments:**

| Beta | Date | Result on External DEX | Controls Bypassed |
|---|---|---|---|
| GROO | October 2025 | -95.8% in 2 hours, $5.75M extracted by 1,000+ bots | 42 of 42 |
| GRLF | December 2025 | -93.69%, 85% bot activity, 6 copycat tokens, unauthorized LP by third-party bot | 42 of 42 |
| MSPC | November 2025 | 13 copycat tokens, RPC bypass of cooldown | 42 of 42 |

This ADR was the direct result of the Alesia Doctrine — the strategic framework produced by analyzing these incidents. See Whitepaper V8 Section 3, Beta Validation.

---

## ADR-003: Global Unified Pool over Per-Issuer Pools

**Status:** Accepted
**Date:** June 2025
**Deciders:** CTO (Frank Yglesias), CEO (Berj Abajian)

### Context

Microcap securities have a structural liquidity problem: individual issuers cannot attract dedicated market makers or liquidity providers. Per-issuer pools would require each tokenized company to source its own buy-side liquidity — the same barrier that makes OTC markets non-functional for these issuers today.

### Decision

Create a single Global Unified CEDEX Liquidity Pool that serves all ST22 issuers simultaneously. Protocol-owned. LP tokens burned at initialization.

### Consequences

**Positive:**
- Every new issuer inherits immediate secondary market depth on day one
- Network effect: more issuers → more trading → deeper pool → better prices → more issuers
- No dependency on external market makers or liquidity providers
- Self-reinforcing: 0.44% of every trade permanently deepens the pool
- Per-issuer pools unnecessary — eliminates bootstrapping problem

**Negative:**
- Single pool means correlated risk across issuers
- Pool depth per individual token is a fraction of total pool capital
- Large issuers subsidize small issuers during early phase
- If pool capital is insufficient at launch, all issuers experience thin markets

### Alternatives Considered

| Alternative | Why Rejected |
|---|---|
| **Per-issuer pools** | Bootstrapping problem: each issuer must source $25K–$75K/year in market making. Most OTC Microcap companies cannot afford this. The exact problem OTCM exists to solve. |
| **External market makers** | Market makers require guaranteed fees and can withdraw at any time. Their withdrawal creates the very liquidity crises microcap investors experience today. |
| **Uniswap V3-style concentrated liquidity** | Concentrated liquidity requires active management by LPs. Microcap tokens don't attract sophisticated LPs. JIT (just-in-time) liquidity attacks amplify MEV extraction. |
| **Hybrid: Global Pool + per-issuer optional** | Complexity without clear benefit. Splits liquidity rather than consolidating it. |

### Evidence

- **OTC Markets Group data:** ~12,000 OTC issuers. Fewer than 500 have active market makers. The remaining ~11,500 have zero or near-zero secondary market liquidity.
- **Pool economics:** At 50 issuers with $500K average daily volume and 5% fees, the 0.44% pool allocation generates ~$800K/year in permanent pool deepening.

---

## ADR-004: LP Tokens Burned — No Withdrawal Function

**Status:** Accepted
**Date:** June 2025
**Deciders:** CTO (Frank Yglesias)

### Context

The most common failure mode in DeFi is liquidity withdrawal — either malicious (rugpull) or panic-driven (bank run). The Global Pool must be permanent to serve as reliable infrastructure for Digital Securities markets.

### Decision

Burn LP tokens at Global Pool initialization. The withdrawal function was never written in the smart contract code. The `otcm_liquidity_pool` program has no upgrade authority — it is immutable.

### Consequences

**Positive:**
- Rugpull is mathematically impossible — not policy-prohibited, not governance-restricted, but structurally nonexistent
- No bank run risk — liquidity cannot be withdrawn under any condition
- Certora Prover invariant E.3 verifies this property formally
- Institutional evaluators can verify on-chain that `otcm_liquidity_pool` has `Authority: none`

**Negative:**
- Capital committed to the pool can never be recovered — even by OTCM Protocol
- If a catastrophic smart contract vulnerability is discovered in the pool, the code cannot be upgraded to fix it
- Inflexible: pool parameters cannot be adjusted post-deployment (only the AMM program, which is upgradeable, can change how the pool is used)

### Alternatives Considered

| Alternative | Why Rejected |
|---|---|
| **Timelock-protected withdrawal** | Timelocks can expire. Multi-sig holders can collude. Governance can be captured. Any withdrawal capability = non-zero rugpull risk. |
| **Governance-gated withdrawal** | Governance votes can be manipulated through capital concentration. A whale buying enough governance tokens could vote to drain the pool. |
| **Multi-sig withdrawal** | 5-of-9 collusion, while unlikely, is not mathematically impossible. The security guarantee must be mathematical, not probabilistic. |
| **Upgradeable pool with audit requirements** | Upgrades introduce the exact attack surface we need to eliminate. An upgrade could add a withdrawal function. |

### Evidence

- **Certora Prover invariant E.3:** Formally verified — no instruction in any OTCM program can reduce Global Pool balance.
- **On-chain verification:** `solana program show <POOL_PROGRAM_ID>` returns `Authority: none`.
- **GRLF beta incident:** Third-party bot created unauthorized Raydium pool and drained it to $0.65. This cannot happen on CEDEX because pool creation is protocol-controlled and LP is burned.

---

## ADR-005: Ed25519 Custody Attestation

**Status:** Accepted
**Date:** September 2025
**Deciders:** CTO (Frank Yglesias), COO (Patrick Mokros — Empire Stock Transfer)

### Context

Transfer Hook Control 1 must verify on every transfer that the circulating ST22 token supply does not exceed Empire Stock Transfer's custodied Common B share count. This requires a cryptographic attestation mechanism that is verifiable on-chain, tamper-proof, and refreshable at Solana block speed (~400ms).

### Decision

Empire Stock Transfer signs custody balance attestations using Ed25519 digital signatures. The attestation payload includes mint address, balance, supply, slot, and timestamp — verified on-chain via Solana's native Ed25519 precompile.

### Consequences

**Positive:**
- Ed25519 is NIST-standardized and verified natively by Solana — no custom crypto
- Per-block attestation (~400ms) provides near-real-time verification
- Replay protection built into payload (slot + timestamp)
- On-chain public key registration enables anyone to independently verify attestations
- Zero discrepancy events across 3 beta issuers and $7M+ processed

**Negative:**
- Depends on Empire's key management — key compromise would enable false attestation
- Requires always-on relay infrastructure to push attestations every block
- Single-source dependency (mitigated by 2-of-3 oracle consensus for discrepancy resolution)

### Alternatives Considered

| Alternative | Why Rejected |
|---|---|
| **Merkle proof of reserves** | Batch-oriented — cannot provide per-block attestation. Proof generation too slow for ~400ms cadence. Industry standard (e.g., Chainlink PoR) operates on minutes/hours, not milliseconds. |
| **Zero-knowledge proof** | Computationally expensive on Solana. ZK verification CU cost exceeds Transfer Hook budget. Unnecessary — Empire's balance is not private information. |
| **Oracle network (Chainlink, Pyth)** | Third-party dependency. No existing oracle provides SEC §17A transfer agent balance feeds. Would require custom integration anyway. Ed25519 direct signing is simpler and lower latency. |
| **Periodic audit only (quarterly)** | Quarterly verification leaves 90 days of unverified trading. Discrepancy detection delayed by months. Unacceptable for real-time securities compliance. |

### Evidence

- **Production record:** Zero discrepancy events across 3 beta issuers, $7M+ processed liquidity. 1:1 ratio maintained at every block.
- **Solana Ed25519 precompile:** Native instruction — no CPI overhead. ~120 CU per verification.
- **~400ms attestation cadence** matches Solana block time. Staleness threshold: 1 slot. Anything older triggers Error 6002 and halts transfers.

---

## ADR-006: Dual-Provider AML (Chainalysis + TRM Labs)

**Status:** Accepted
**Date:** October 2025
**Deciders:** CTO (Frank Yglesias), COO (Patrick Mokros)

### Context

Transfer Hook Control 11 requires real-time AML risk scoring on every transaction. A single-provider model creates a blind spot — if one provider's ML model has a false negative, a sanctioned or high-risk entity can trade freely.

### Decision

Integrate both Chainalysis KYT and TRM Labs as dual AML providers. Both scores are evaluated; the higher risk score determines disposition. Three-tier risk disposition: 0–30 approve, 31–70 enhanced review, 71–100 reject.

### Consequences

**Positive:**
- Different ML models and training data reduce false negative risk
- Chainalysis KYT: industry standard, widest coverage of known entities
- TRM Labs: 200+ behavioral features, strong in pattern detection for emerging threats
- Dual-provider satisfies institutional due diligence requirements
- Regulatory defensibility: BSA/AML program exceeds minimum FinCEN requirements

**Negative:**
- Higher per-transaction cost (~$0.50–$2.00 per dual query)
- Higher latency (300–400ms combined vs ~200ms single provider)
- Integration complexity — two APIs, two scoring models, two vendor relationships
- Potential for conflicting scores requiring reconciliation logic

### Alternatives Considered

| Alternative | Why Rejected |
|---|---|
| **Chainalysis only** | Single-provider blind spots. If Chainalysis misses a sanctioned entity's proxy wallet, no backup detection. |
| **TRM Labs only** | Smaller market share. Less institutional recognition. Same single-provider risk. |
| **Elliptic** | Strong in EMEA. Less Solana-native integration. Would add third provider rather than replace either. |
| **Build in-house** | Multi-year effort. No existing training data. Regulatory defensibility much weaker than established providers with law enforcement track records. |

### Evidence

- **BSA/AML regulatory framework:** 31 U.S.C. §5311 et seq. requires "effective" AML program. Dual-provider exceeds "reasonable" standard.
- **Risk disposition thresholds:** Calibrated against industry data — 30/70 boundaries align with FinCEN SAR filing thresholds (31 CFR §1020.320).

---

## ADR-007: 5% Fee Structure

**Status:** Accepted
**Date:** June 2025
**Deciders:** CEO (Berj Abajian), CTO (Frank Yglesias)

### Context

CEDEX must fund real compliance infrastructure: per-transfer oracle verification (~$2–5 in compliance costs), issuer revenue sharing, permanent pool deepening, and protocol operations. Standard DEX fees (0.3%) cannot fund securities-grade compliance.

### Decision

5% total fee (500 bps) on every ST22 transaction — primary offerings and secondary CEDEX trades. Distribution: 2% issuer treasury, 1.5% GROO staking pool, 1.06% protocol operations, 0.44% Global Pool (permanently locked).

### Consequences

**Positive:**
- Funds real compliance infrastructure (oracle costs, audit, monitoring)
- Issuer revenue sharing (2%) makes platform commercially viable for tokenizing companies
- 0.44% Global Pool allocation creates self-reinforcing liquidity deepening
- Staking rewards (1.5%) incentivize long-term GROO holding
- 5% compares favorably to 7–10% all-in cost of traditional broker-dealer execution

**Negative:**
- Significantly higher than standard DEX fees (0.3% Raydium, 0.25% Uniswap)
- Makes wash trading expensive (feature, not bug) but also increases friction for legitimate high-frequency trading
- Institutional traders accustomed to sub-1% execution costs may resist
- Fee discount tiers (via GROO staking) add complexity

### Alternatives Considered

| Alternative | Why Rejected |
|---|---|
| **0.3% (DEX standard)** | Cannot fund per-transfer compliance costs ($2–5/trade). Would require external subsidy. Unsustainable. |
| **1% flat fee** | Covers partial compliance costs but insufficient for issuer revenue sharing and pool deepening. No margin for oracle infrastructure. |
| **Variable fee by volume tier** | Added complexity without clear benefit. 5% with staking discounts (2.5%–4.5%) achieves the same tiering more simply. |
| **Separate compliance fee + trading fee** | Confusing UX. Users see one fee, not two. Single 5% is cleaner. |
| **Subscription model (monthly fee)** | Poor fit for retail accredited investors who trade infrequently. Per-transaction aligns costs with usage. |

### Evidence

- **Traditional securities cost comparison:** Broker-dealer all-in execution cost for OTC Microcap: 7–10% (commission + spread + clearing + settlement). CEDEX at 5% is 30–50% cheaper.
- **Compliance cost per transfer:** Empire oracle query + OFAC screening + AML scoring + TWAP feed = $2–5 per verified trade. At 0.3% fee on a $100 trade, revenue is $0.30 — does not cover compliance cost.

---

## ADR-008: Common Class B Replaces Series M

**Status:** Accepted
**Date:** March 2026
**Deciders:** CEO (Berj Abajian), CTO (Frank Yglesias), Legal Counsel
**Supersedes:** Series M Preferred as backing instrument for third-party ST22 tokens

### Context

The SEC Crypto Task Force, in a March 30, 2026 meeting, directed that the backing instrument for third-party ST22 tokens should be Common Class B shares rather than Preferred Series M. Common B shares carry full shareholder rights by operation of state law (voting, dividends, liquidation participation). Each issuer designates specific governance terms in their own Certificate of Designation filed with the Secretary of State of the issuer's jurisdiction of incorporation.

### Decision

Replace Preferred Series M with Common Class B shares as the sole backing instrument for all third-party ST22 Digital Securities tokens. Series M is now fully obsolete for issuer-facing tokenization.

### Consequences

**Positive:**
- Full shareholder rights by operation of state law — not dependent on contract interpretation
- Simpler corporate governance — Common stock is universally understood by counsel and courts
- SEC Crypto Task Force alignment — directly responsive to regulatory guidance
- Certificate of Designation filed with Secretary of State — publicly verifiable
- Removes Preferred share complexity (liquidation preferences, conversion rights, anti-dilution)

**Negative:**
- Requires updating all existing documents, smart contracts, oracle field names, and legal templates
- 45-item change register across 9 categories to track migration impacts
- Issuer counsel must file new Certificate of Designation
- Existing beta tokens (GROO, GRLF, MSPC) were issued under Series M — not retroactively changed

### Alternatives Considered

| Alternative | Why Rejected |
|---|---|
| **Keep Series M Preferred** | Directly contradicts SEC Crypto Task Force March 30, 2026 directive. Regulatory risk unacceptable. |
| **Common Class A** | Typically reserved for existing common shareholders with superior voting rights. Class B avoids conflict with existing capital structure. |
| **Convertible Note / SAFE** | Debt instrument, not equity. Does not satisfy Category 1 Model B requirement for direct beneficial ownership. |

### Evidence

- **SEC Crypto Task Force directive:** March 30, 2026 meeting. Common B shares specified as backing instrument.
- **Custody oracle update:** `series_m_balance` field renamed to `common_b_balance`. Error 6001 message updated to reference "Common B shares."
- **Change register:** 45 items across legal documents, SEC filings, offering documents, smart contracts, websites, Empire systems, marketing, GAAP/valuation, and internal operations.

---

## ADR-009: GENIUS Act Stablecoin Settlement

**Status:** Accepted
**Date:** January 2026
**Deciders:** CTO (Frank Yglesias), Legal Counsel

### Context

ST22 primary offerings and CEDEX secondary trades require a settlement medium. Options: fiat wire transfer, native cryptocurrency (SOL), or regulated stablecoins. The GENIUS Act (Guiding and Establishing National Innovation for U.S. Stablecoins) provides a legislative framework for compliant stablecoin usage in securities settlement.

### Decision

All ST22 purchases conducted via GENIUS Act-compliant stablecoin settlement — USDC (Circle) and PYUSD (PayPal/Paxos). Not fiat wire. Not SOL or other native cryptocurrency.

### Consequences

**Positive:**
- Regulatory clarity: GENIUS Act provides explicit legislative framework for stablecoin settlement
- 1:1 USD backing — no crypto volatility risk during settlement window
- On-chain settlement — atomic with Transfer Hook enforcement (compliance and settlement in one transaction)
- 24/7/365 settlement — no banking hours, no wire transfer delays
- Dual stablecoin (USDC + PYUSD) avoids single-issuer dependency
- Existing institutional familiarity with USDC

**Negative:**
- Stablecoin issuer risk (Circle/Paxos operational risk)
- USDC de-peg risk (2023 SVB event: USDC traded at $0.87 briefly)
- Excludes investors who prefer fiat wire or native crypto
- Regulatory dependency on GENIUS Act passage and implementation

### Alternatives Considered

| Alternative | Why Rejected |
|---|---|
| **Fiat wire transfer** | 3–5 business day settlement. Not atomic with on-chain execution. Would require separate clearing/settlement layer. 24/7 trading impossible with banking hours constraint. |
| **SOL (native)** | Volatile. 20–50% intraday swings common. Investor receiving ST22 tokens would be exposed to SOL price risk during offering period. Not suitable for securities settlement. |
| **USDT (Tether)** | Controversial reserve backing. Lower regulatory clarity than USDC. Not GENIUS Act-aligned. Reputational risk for institutional-grade platform. |
| **DAI / algorithmic stablecoins** | Algorithmic stability mechanisms have failed (UST/LUNA collapse, May 2022). Institutional risk teams reject algorithmic stablecoins for securities settlement. |

### Evidence

- **GENIUS Act:** Legislative framework establishing requirements for payment stablecoin issuers. USDC and PYUSD satisfy issuer reserve and reporting requirements.
- **CFTC Letters 25-39 and 26-05:** Identified as relevant to GENIUS Act stablecoin settlement layer and Empire custody architecture.
- **Atomic settlement:** Stablecoin transfer + ST22 token delivery + Transfer Hook verification execute in a single Solana transaction. Fiat wire cannot achieve this.

---

## ADR-010: Jito Block Engine for MEV Protection

**Status:** Accepted
**Date:** December 2025
**Deciders:** CTO (Frank Yglesias)

### Context

GROO and GRLF beta deployments confirmed that MEV bots (sniper bots, sandwich attackers, front-runners) were responsible for ~85% of post-launch trading activity. The primary attack vector: bots monitoring the public mempool detect pending transactions and front-run them with higher priority fees.

### Decision

Integrate Jito Block Engine for private transaction submission on CEDEX. Transactions are submitted directly to the Jito block producer — not visible in the public mempool until they are included in a block. Combined with Transfer Hook price impact limits (2% max) and TWAP deviation checks.

### Consequences

**Positive:**
- ~95% reduction in front-running opportunities (Jito documentation claim, consistent with beta observation)
- Bundled transactions execute atomically — no insertion between bundle components
- Dynamic priority fees based on network congestion (vs fixed fee overpayment)
- Complemented by on-chain defenses: 2% price impact (Control 21), circuit breakers (Controls 20–23), wallet limits (Control 15)

**Negative:**
- Jito dependency — if Jito Block Engine is unavailable, fallback to public mempool with degraded MEV protection
- Jito tip adds small cost to each transaction
- Not a complete solution alone — requires on-chain controls as secondary defense layer
- Centralization concern: Jito validator set is a subset of total Solana validators

### Alternatives Considered

| Alternative | Why Rejected |
|---|---|
| **Public mempool only** | Beta evidence: 85% bot activity, $5.75M extracted from GROO alone. Public mempool is the primary attack surface. |
| **Commit-reveal scheme (on-chain)** | Higher latency (two-phase: commit then reveal). Additional CU cost. Complex UX — users must submit two transactions. Jito achieves similar protection with single-phase submission. |
| **Flashbots Protect (Ethereum equivalent)** | Ethereum-only. No Solana equivalent. Jito is Solana's native MEV protection infrastructure. |
| **Dedicated validator (OTCM-operated)** | Significant infrastructure cost. Single point of failure. Regulatory complexity of operating validator infrastructure. Jito provides equivalent protection as a service. |
| **On-chain controls only (no MEV protection)** | Price impact limit (2%) and circuit breakers help but do not prevent the initial front-running. Bots can still extract value within the 2% window. Jito prevents them from seeing the transaction at all. |

### Evidence

- **GROO beta (October 2025):** ~1,000+ sniper bots, $5.75M extracted, 85% automated activity. All attacks leveraged public mempool visibility.
- **GRLF beta (December 2025):** 34 bot wallets detected. hswtMtZr wallet executed 200+ transactions in minutes — mempool monitoring pattern.
- **Jito architecture:** Transactions submitted to Jito relayer → block producer. Not broadcast to public mempool. Visible only upon block inclusion.
- **Fallback behavior:** CEDEX displays "MEV Protection Degraded" banner when Jito is unavailable. All fallback transactions logged for post-incident compliance review.

---

## ADR Governance

### Adding New ADRs

New architectural decisions are documented as ADRs when they meet any of these criteria:
- Affects more than one layer of the nine-layer stack
- Has security implications for Transfer Hook enforcement
- Changes the regulatory compliance posture
- Is irreversible (e.g., immutable program deployment, LP burn)
- Has cost implications exceeding $50,000

### Superseding ADRs

When a decision is reversed or replaced, the original ADR status changes to "Superseded" with a reference to the new ADR. The original record is preserved for historical context.

### ADR Review

ADRs are reviewed quarterly by the CTO. Any ADR whose context has materially changed (new regulation, technology update, competitive development) is flagged for reassessment.

---

## Related Documentation

- [Whitepaper V8](Whitepaper-V8) — Full technical specification referenced throughout
- [Security Model](Security-Model) — Threat model and formal verification
- [Smart Contract Reference](Smart-Contract-Reference) — Program details for decisions implemented on-chain
- [CEDEX API Reference](CEDEX-API-Reference) — Trading venue API specification

---

*OTCM Protocol Architecture Decision Records · V8.0 · March 2026*
