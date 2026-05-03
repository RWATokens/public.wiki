<html><head></head><body><h1>Architecture Decision Records</h1>
<p><strong>ADR-001 through ADR-011 · Evidence-Based Engineering Decisions</strong></p>
<p>Every major architectural decision behind the RWA Tokens platform is documented below with context, alternatives considered, decision rationale, consequences, and — where applicable — empirical evidence from pre-rebrand beta deployments. This is how an engineering organization operates: decisions are deliberate, documented, and traceable.</p>
<blockquote>
<p><strong>Brand transition note.</strong> The platform was developed under the predecessor brand "OTCM Protocol" through April 2026. The "OTCM Protocol" dba was cancelled on May 1, 2026; corporate identity is now Groovy Company, Inc. (Wyoming domicile; principal office Atlanta, GA). CEDEX, ST22, and GROO remain valid product/instrument names. ADRs below preserve the original decision dates as historical records; brand-specific names in the original records have been normalized to current product nomenclature where doing so does not alter the substance of the decision. Decisions apply across all three asset-class modules — Module 1 (ST22 Digital Securities), Module 2 (Real Estate Tokens), and Module 3 (CORECM Tokens) — unless explicitly module-specific.</p>
</blockquote>
<hr>
<h2>ADR Format</h2>
<p>Each record follows a standard structure:</p>
<ul>
<li><strong>Status:</strong> Accepted / Superseded / Deprecated</li>
<li><strong>Date:</strong> When the decision was finalized</li>
<li><strong>Context:</strong> The problem or constraint that required a decision</li>
<li><strong>Decision:</strong> What was decided</li>
<li><strong>Consequences:</strong> What follows from this decision (positive and negative)</li>
<li><strong>Alternatives Considered:</strong> What other options were evaluated and why they were rejected</li>
<li><strong>Evidence:</strong> Empirical data, regulatory citations, or technical measurements supporting the decision</li>
</ul>
<hr>
<h2>ADR Index</h2>

ADR | Title | Status | Date | Module Scope
-- | -- | -- | -- | --
001 | Solana over Ethereum | Accepted | June 2025 | All
002 | Custom AMM over External DEXs | Accepted | December 2025 | All
003 | Global Unified Pool over Per-Issuer Pools | Accepted | June 2025 | All
004 | LP Tokens Burned — No Withdrawal Function | Accepted | June 2025 | All
005 | Ed25519 Custody Attestation | Accepted | September 2025 | All
006 | Dual-Provider AML (Chainalysis + TRM Labs) | Accepted | October 2025 | All
007 | 5% Fee Structure | Accepted | June 2025 | All
008 | Common Class B Replaces Series M | Accepted | March 2026 | M1 (extended applicability M2/M3)
009 | GENIUS Act Stablecoin Settlement | Accepted | January 2026 | All
010 | Jito Block Engine for MEV Protection | Accepted | December 2025 | All
011 | Three-Module Architecture | Accepted | April 2026 | All


<h3>Evidence</h3>
<ul>
<li><strong><a href="https://claude.ai/chat/Whitepaper-V10#section-13">Whitepaper V10 Section 13</a>:</strong> Module 1 — ST22 Equity Issuer Operations</li>
<li><strong><a href="https://claude.ai/chat/Whitepaper-V10#section-14">Whitepaper V10 Section 14</a>:</strong> Module 2 — Real Estate Property Appraisal</li>
<li><strong><a href="https://claude.ai/chat/Whitepaper-V10#section-15">Whitepaper V10 Section 15</a>:</strong> Module 3 — CORECM Reserve Attestation</li>
<li><strong><a href="https://claude.ai/chat/Smart-Contract-Reference#1-program-registry">Smart Contract Reference V10 Section 1</a>:</strong> Program registry confirming five programs serve all three modules</li>
<li><strong><a href="https://claude.ai/chat/Security-Model#10-formal-verification">Security Model V10 Section 10</a>:</strong> Certora invariant E.7 (Module Discriminator Immutability) and E.8 (Reserve Attestation Freshness Gate, M3)</li>
<li><strong>Compute budget:</strong> 42 baseline controls cost ~3,500 CU; module-conditional checks add ~600 CU. Total under 5,000 CU (budget headroom against ~800,000 CU per swap allows substantial margin for future module additions).</li>
</ul>
<hr>
<h2>ADR Governance</h2>
<h3>Adding New ADRs</h3>
<p>New architectural decisions are documented as ADRs when they meet any of these criteria:</p>
<ul>
<li>Affects more than one layer of the nine-layer stack</li>
<li>Has security implications for Transfer Hook enforcement</li>
<li>Changes the regulatory compliance posture</li>
<li>Is irreversible (e.g., immutable program deployment, LP burn, module discriminator on existing mints)</li>
<li>Has cost implications exceeding $50,000</li>
</ul>
<h3>Superseding ADRs</h3>
<p>When a decision is reversed or replaced, the original ADR status changes to "Superseded" with a reference to the new ADR. The original record is preserved for historical context.</p>
<h3>ADR Review</h3>
<p>ADRs are reviewed quarterly by the CTO. Any ADR whose context has materially changed (new regulation, technology update, competitive development) is flagged for reassessment.</p>
<hr>
<h2>Related Documentation</h2>
<ul>
<li><a href="https://claude.ai/chat/Whitepaper-V10">Whitepaper V10</a> — Full technical specification referenced throughout</li>
<li><a href="https://claude.ai/chat/Smart-Contract-Reference">Smart Contract Reference V10</a> — Program details for decisions implemented on-chain</li>
<li><a href="https://claude.ai/chat/Security-Model">Security Model V10</a> — Threat model and formal verification (Certora invariants E.1–E.8)</li>
<li><a href="https://claude.ai/chat/SDK-Reference">SDK Reference V10</a> — TypeScript SDK; module-aware client interface</li>
<li><a href="https://claude.ai/chat/CEDEX-API-Reference">CEDEX API Reference V10</a> — Trading venue API specification</li>
</ul>
<hr>
<p><em>Architecture Decision Records · V10.0 · May 2026 · Groovy Company, Inc.</em></p></body></html># Architecture Decision Records

**ADR-001 through ADR-011 · Evidence-Based Engineering Decisions**

Every major architectural decision behind the RWA Tokens platform is documented below with context, alternatives considered, decision rationale, consequences, and — where applicable — empirical evidence from pre-rebrand beta deployments. This is how an engineering organization operates: decisions are deliberate, documented, and traceable.

> **Brand transition note.** The platform was developed under the predecessor brand "OTCM Protocol" through April 2026. The "OTCM Protocol" dba was cancelled on May 1, 2026; corporate identity is now Groovy Company, Inc. (Wyoming domicile; principal office Atlanta, GA). CEDEX, ST22, and GROO remain valid product/instrument names. ADRs below preserve the original decision dates as historical records; brand-specific names in the original records have been normalized to current product nomenclature where doing so does not alter the substance of the decision. Decisions apply across all three asset-class modules — Module 1 (ST22 Digital Securities), Module 2 (Real Estate Tokens), and Module 3 (CORECM Tokens) — unless explicitly module-specific.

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

| ADR | Title | Status | Date | Module Scope |
|---|---|---|---|---|
| 001 | Solana over Ethereum | Accepted | June 2025 | All |
| 002 | Custom AMM over External DEXs | Accepted | December 2025 | All |
| 003 | Global Unified Pool over Per-Issuer Pools | Accepted | June 2025 | All |
| 004 | LP Tokens Burned — No Withdrawal Function | Accepted | June 2025 | All |
| 005 | Ed25519 Custody Attestation | Accepted | September 2025 | All |
| 006 | Dual-Provider AML (Chainalysis + TRM Labs) | Accepted | October 2025 | All |
| 007 | 5% Fee Structure | Accepted | June 2025 | All |
| 008 | Common Class B Replaces Series M | Accepted | March 2026 | M1 (extended applicability M2/M3) |
| 009 | GENIUS Act Stablecoin Settlement | Accepted | January 2026 | All |
| 010 | Jito Block Engine for MEV Protection | Accepted | December 2025 | All |
| 011 | Three-Module Architecture | Accepted | April 2026 | All |

---

## ADR-001: Solana over Ethereum

**Status:** Accepted
**Date:** June 2025
**Deciders:** CTO (Frank Yglesias) and Executive Leadership

### Context

The platform requires a blockchain that enforces compliance controls atomically on every token transfer — not as an application-layer overlay that can be bypassed. The January 28, 2026 Joint Staff Statement distinguishes Category 1 (issuer-sponsored, DLT in official records) from Category 2 (third-party sponsored, counterparty risk). Only runtime-enforced compliance achieves Category 1.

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
- **ERC-3643 bypass risk:** Documented in [[Whitepaper V10 Section 11](https://claude.ai/chat/Whitepaper-V10#section-11)](Whitepaper-V10#section-11). Direct EVM `transfer()` call bypasses ONCHAINID compliance layer entirely. SPL Token-2022 has no such bypass path.
- **Cost comparison:** 42 control checks at $0.00025/tx (Solana) vs $5–$50/tx (Ethereum L1) = 20,000x–200,000x cost difference per compliance-verified transfer.

---

## ADR-002: Custom AMM over External DEXs

**Status:** Accepted
**Date:** December 2025
**Deciders:** CTO (Frank Yglesias)
**Supersedes:** Original assumption that Raydium would serve as post-graduation trading venue

### Context

The original architecture assumed Module 1 ST22 tokens would graduate to Raydium CPMM pools after the bonding curve phase. Pre-rebrand beta deployments (GROO, GRLF, MSPC) proved this assumption catastrophically wrong. External DEXs call the original SPL Token Program — all 42 Transfer Hook controls are bypassed at the swap instruction level.

### Decision

Build a custom CPMM AMM engine (Layer 4) that natively invokes SPL Token-2022 Transfer Hooks on every swap. RWA Tokens (across all three modules) never leave platform infrastructure.

### Consequences

**Positive:**
- All 42 controls + module-conditional checks execute on every trade — zero bypass risk
- Protocol-controlled pool creation — unauthorized LP creation impossible
- Fee routing enforced at the program level — cannot be circumvented
- Full CEDEX integration — compliance pre-flight + on-chain enforcement in one execution path
- SEC Category 1 Model B compliance maintained throughout token lifecycle, uniformly across modules

**Negative:**
- Must build and maintain custom AMM code — cannot leverage existing DEX infrastructure
- No Jupiter aggregator integration — RWA Tokens not discoverable through standard DEX aggregators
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

**On-chain, empirically verified across three pre-rebrand beta deployments:**

| Beta | Date | Result on External DEX | Controls Bypassed |
|---|---|---|---|
| GROO | October 2025 | -95.8% in 2 hours, $5.75M extracted by 1,000+ bots | 42 of 42 |
| GRLF | December 2025 | -93.69%, 85% bot activity, 6 copycat tokens, unauthorized LP by third-party bot | 42 of 42 |
| MSPC | November 2025 | 13 copycat tokens, RPC bypass of cooldown | 42 of 42 |

This ADR was the direct result of the Alesia Doctrine — the strategic framework produced by analyzing these incidents. See [[Whitepaper V10 Section 17 — Pre-Rebrand Empirical Validation](https://claude.ai/chat/Whitepaper-V10#section-17)](Whitepaper-V10#section-17).

---

## ADR-003: Global Unified Pool over Per-Issuer Pools

**Status:** Accepted
**Date:** June 2025
**Deciders:** CTO (Frank Yglesias) and Executive Leadership

### Context

Microcap securities have a structural liquidity problem: individual issuers cannot attract dedicated market makers or liquidity providers. Per-issuer pools would require each tokenized company to source its own buy-side liquidity — the same barrier that makes OTC markets non-functional for these issuers today. The same liquidity-bootstrapping problem applies to single-property real estate tokens (M2) and single-well or single-basin CORECM tokens (M3).

### Decision

Create a single Global Unified CEDEX Liquidity Pool that serves all RWA Tokens issuers across all three modules simultaneously. Protocol-owned. LP tokens burned at initialization.

### Consequences

**Positive:**
- Every new issuer (M1 / M2 / M3) inherits immediate secondary market depth on day one
- Network effect: more issuers → more trading → deeper pool → better prices → more issuers
- No dependency on external market makers or liquidity providers
- Self-reinforcing: 0.44% of every trade permanently deepens the pool, regardless of which module generated it
- Per-issuer pools unnecessary — eliminates bootstrapping problem across all asset classes

**Negative:**
- Single pool means correlated risk across issuers and across modules
- Pool depth per individual token is a fraction of total pool capital
- Large issuers subsidize small issuers during early phase
- Cross-module subsidization: ST22 trading volume effectively deepens the pool that serves M2 and M3 trading too
- If pool capital is insufficient at launch, all issuers experience thin markets

### Alternatives Considered

| Alternative | Why Rejected |
|---|---|
| **Per-issuer pools** | Bootstrapping problem: each issuer must source $25K–$75K/year in market making. Most OTC Microcap companies (M1), single-property LLCs (M2), and small operators (M3) cannot afford this. The exact problem the platform exists to solve. |
| **Per-module pools** | Three smaller pools instead of one large one. Cross-module liquidity benefits lost. Increased operational complexity without clear benefit — fee 0.44% allocation would still need accounting separation. |
| **External market makers** | Market makers require guaranteed fees and can withdraw at any time. Their withdrawal creates the very liquidity crises microcap investors experience today. |
| **Uniswap V3-style concentrated liquidity** | Concentrated liquidity requires active management by LPs. Microcap and single-asset tokens don't attract sophisticated LPs. JIT (just-in-time) liquidity attacks amplify MEV extraction. |
| **Hybrid: Global Pool + per-issuer optional** | Complexity without clear benefit. Splits liquidity rather than consolidating it. |

### Evidence

- **OTC Markets Group data:** ~12,000 OTC issuers. Fewer than 500 have active market makers. The remaining ~11,500 have zero or near-zero secondary market liquidity.
- **Pool economics:** At 50 issuers across all three modules with $500K average daily volume and 5% fees, the 0.44% pool allocation generates ~$800K/year in permanent pool deepening.

---

## ADR-004: LP Tokens Burned — No Withdrawal Function

**Status:** Accepted
**Date:** June 2025
**Deciders:** CTO (Frank Yglesias)

### Context

The most common failure mode in DeFi is liquidity withdrawal — either malicious (rugpull) or panic-driven (bank run). The Global Pool must be permanent to serve as reliable infrastructure for tokenized securities markets across all three modules.

### Decision

Burn LP tokens at Global Pool initialization. The withdrawal function was never written in the smart contract code. The `rwa_liquidity_pool` program has no upgrade authority — it is immutable.

### Consequences

**Positive:**
- Rugpull is mathematically impossible — not policy-prohibited, not governance-restricted, but structurally nonexistent
- No bank run risk — liquidity cannot be withdrawn under any condition
- Certora Prover invariant E.3 verifies this property formally
- Institutional evaluators can verify on-chain that `rwa_liquidity_pool` has `Authority: none`
- Same guarantee applies regardless of which module generated the deposited fees

**Negative:**
- Capital committed to the pool can never be recovered — even by Groovy Company, Inc.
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

- **Certora Prover invariant E.3:** Formally verified — no instruction in any RWA Tokens program can reduce Global Pool balance.
- **On-chain verification:** `solana program show <POOL_PROGRAM_ID>` returns `Authority: none`.
- **Pre-rebrand GRLF beta incident:** Third-party bot created unauthorized Raydium pool and drained it to $0.65. This cannot happen on CEDEX because pool creation is protocol-controlled and LP is burned.

---

## ADR-005: Ed25519 Custody Attestation

**Status:** Accepted
**Date:** September 2025
**Deciders:** CTO (Frank Yglesias) and Empire Stock Transfer

### Context

Transfer Hook Control 1 must verify on every transfer that the circulating supply does not exceed Empire Stock Transfer's custodied backing artifact count. The custody artifact differs by module — Common Class B equity shares (M1), Common B shares in the property-holding Nevada corporation (M2), royalty assignment units or operator Common B (M3) — but the verification mechanism is identical across modules. The mechanism requires a cryptographic attestation that is verifiable on-chain, tamper-proof, and refreshable at Solana block speed (~400ms).

### Decision

Empire Stock Transfer signs custody balance attestations using Ed25519 digital signatures. The attestation payload includes mint address, custody balance, supply, slot, and timestamp — verified on-chain via Solana's native Ed25519 precompile. Module-agnostic envelope; module-specific underlying artifact.

### Consequences

**Positive:**
- Ed25519 is NIST-standardized and verified natively by Solana — no custom crypto
- Per-block attestation (~400ms) provides near-real-time verification
- Replay protection built into payload (slot + timestamp)
- On-chain public key registration enables anyone to independently verify attestations
- Single attestation envelope serves all three modules — uniform mechanism, module-specific values
- Zero discrepancy events across 3 pre-rebrand beta issuers and $7M+ processed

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

- **Production record:** Zero discrepancy events across 3 pre-rebrand beta issuers, $7M+ processed liquidity. 1:1 ratio maintained at every block.
- **Solana Ed25519 precompile:** Native instruction — no CPI overhead. ~120 CU per verification.
- **~400ms attestation cadence** matches Solana block time. Staleness threshold: 1 slot. Anything older triggers Error 6002 and halts transfers.

---

## ADR-006: Dual-Provider AML (Chainalysis + TRM Labs)

**Status:** Accepted
**Date:** October 2025
**Deciders:** CTO (Frank Yglesias) and Empire Stock Transfer Compliance Leadership

### Context

Transfer Hook Control 11 requires real-time AML risk scoring on every transaction. A single-provider model creates a blind spot — if one provider's ML model has a false negative, a sanctioned or high-risk entity can trade freely. AML applies module-agnostically — every wallet trading any RWA Tokens mint must clear screening.

### Decision

Integrate both Chainalysis KYT and TRM Labs as dual AML providers. Both scores are evaluated; the higher risk score determines disposition. Three-tier risk disposition: 0–30 approve, 31–70 enhanced review, 71–100 reject.

### Consequences

**Positive:**
- Different ML models and training data reduce false negative risk
- Chainalysis KYT: industry standard, widest coverage of known entities
- TRM Labs: 200+ behavioral features, strong in pattern detection for emerging threats
- Dual-provider satisfies institutional due diligence requirements
- Regulatory defensibility: BSA/AML program exceeds minimum FinCEN requirements
- One AML pipeline serves all three modules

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
**Deciders:** Executive Leadership and CTO (Frank Yglesias)

### Context

CEDEX must fund real compliance infrastructure: per-transfer oracle verification (~$2–5 in compliance costs), issuer revenue sharing, permanent pool deepening, and protocol operations. Standard DEX fees (0.3%) cannot fund securities-grade compliance. The same fee structure applies uniformly across all three modules.

### Decision

5% total fee (500 bps) on every RWA Tokens transaction — primary offerings and secondary CEDEX trades, across all three modules. Distribution: 2% issuer treasury, 1.5% GROO staking pool, 1.06% protocol operations, 0.44% Global Pool (permanently locked).

### Consequences

**Positive:**
- Funds real compliance infrastructure (oracle costs, audit, monitoring) including module-specific oracles (appraisers for M2, reserve engineers for M3)
- Issuer revenue sharing (2%) makes the platform commercially viable for tokenizing companies, properties, and operators
- 0.44% Global Pool allocation creates self-reinforcing liquidity deepening across all modules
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
| **Per-module variable fees** | Operationally complex; allows arbitrage across modules; conflicts with the Global Pool's module-agnostic design (ADR-003). |
| **Variable fee by volume tier** | Added complexity without clear benefit. 5% with staking discounts (2.5%–4.5%) achieves the same tiering more simply. |
| **Separate compliance fee + trading fee** | Confusing UX. Users see one fee, not two. Single 5% is cleaner. |
| **Subscription model (monthly fee)** | Poor fit for retail accredited investors who trade infrequently. Per-transaction aligns costs with usage. |

### Evidence

- **Traditional securities cost comparison:** Broker-dealer all-in execution cost for OTC Microcap: 7–10% (commission + spread + clearing + settlement). CEDEX at 5% is 30–50% cheaper.
- **Compliance cost per transfer:** Empire oracle query + OFAC screening + AML scoring + module-specific reference (TWAP / NAV / attested) = $2–5 per verified trade. At 0.3% fee on a $100 trade, revenue is $0.30 — does not cover compliance cost.

---

## ADR-008: Common Class B Replaces Series M

**Status:** Accepted
**Date:** March 2026
**Deciders:** Executive Leadership, CTO (Frank Yglesias), Legal Counsel
**Supersedes:** Series M Preferred as backing instrument for third-party tokens

### Context

The SEC Crypto Task Force, in a March 30, 2026 meeting, directed that the backing instrument for third-party ST22 tokens should be Common Class B shares rather than Preferred Series M. Common B shares carry full shareholder rights by operation of state law (voting, dividends, liquidation participation). Each issuer designates specific governance terms in their own Certificate of Designation filed with the Secretary of State of the issuer's jurisdiction of incorporation.

The decision was originally framed against Module 1 (ST22 equity tokenization), but the underlying principle — that backing instruments should be standard equity carrying full shareholder rights by operation of state law, rather than preferred-share derivatives whose rights depend on contractual interpretation — extends to Module 2 and Module 3 with module-appropriate corporate structures.

### Decision

Replace Preferred Series M with Common Class B shares (or the module-specific equivalent) as the sole backing instrument for third-party tokens. Series M is fully obsolete for issuer-facing tokenization across all three modules.

| Module | Backing Instrument |
|---|---|
| Module 1 (ST22) | Issuer Common Class B shares (Certificate of Designation filed in issuer's state of incorporation) |
| Module 2 (Real Estate) | Common Class B shares in the property-holding Nevada corporation |
| Module 3 (CORECM) | Royalty assignment units OR operator Common Class B shares (per JOA structure) |

### Consequences

**Positive:**
- Full shareholder rights by operation of state law — not dependent on contract interpretation
- Simpler corporate governance — Common stock is universally understood by counsel and courts
- SEC Crypto Task Force alignment — directly responsive to regulatory guidance
- Certificate of Designation filed with Secretary of State — publicly verifiable
- Removes Preferred share complexity (liquidation preferences, conversion rights, anti-dilution)
- Uniform treatment principle across modules — same legal foundation, module-specific implementation

**Negative:**
- Required updating all existing documents, smart contracts, oracle field names, and legal templates
- 45-item change register across 9 categories tracked migration impacts
- Issuer counsel must file new Certificate of Designation
- Existing pre-rebrand beta tokens (GROO, GRLF, MSPC) were issued under Series M — not retroactively changed

### Alternatives Considered

| Alternative | Why Rejected |
|---|---|
| **Keep Series M Preferred** | Directly contradicts SEC Crypto Task Force March 30, 2026 directive. Regulatory risk unacceptable. |
| **Common Class A** | Typically reserved for existing common shareholders with superior voting rights. Class B avoids conflict with existing capital structure. |
| **Convertible Note / SAFE** | Debt instrument, not equity. Does not satisfy Category 1 Model B requirement for direct beneficial ownership. |
| **Module-specific bespoke instruments per asset class** | Adds legal review burden and complicates Empire custody onboarding. Common Class B (with module-appropriate corporate vehicle) achieves the same legal effect with a uniform pattern. |

### Evidence

- **SEC Crypto Task Force directive:** March 30, 2026 meeting. Common B shares specified as backing instrument.
- **Custody oracle update:** `series_m_balance` field renamed to `custody_balance` (module-agnostic). Error 6001 message updated to reference module-appropriate backing artifact.
- **Change register:** 45 items across legal documents, SEC filings, offering documents, smart contracts, websites, Empire systems, marketing, GAAP/valuation, and internal operations.

---

## ADR-009: GENIUS Act Stablecoin Settlement

**Status:** Accepted
**Date:** January 2026
**Deciders:** CTO (Frank Yglesias), Legal Counsel

### Context

Primary offerings and CEDEX secondary trades require a settlement medium. Options: fiat wire transfer, native cryptocurrency (SOL), or regulated stablecoins. The GENIUS Act (Guiding and Establishing National Innovation for U.S. Stablecoins) provides a legislative framework for compliant stablecoin usage in securities settlement. The same settlement currency choice applies uniformly across all three modules — there is no operational reason to settle Module 2 or Module 3 trades differently than Module 1.

### Decision

All RWA Tokens purchases conducted via GENIUS Act-compliant stablecoin settlement — USDC (Circle) and PYUSD (PayPal/Paxos). Not fiat wire. Not SOL or other native cryptocurrency. Module 3 distributions to token holders also denominated in USDC for the same reasons.

### Consequences

**Positive:**
- Regulatory clarity: GENIUS Act provides explicit legislative framework for stablecoin settlement
- 1:1 USD backing — no crypto volatility risk during settlement window
- On-chain settlement — atomic with Transfer Hook enforcement (compliance and settlement in one transaction)
- 24/7/365 settlement — no banking hours, no wire transfer delays
- Dual stablecoin (USDC + PYUSD) avoids single-issuer dependency
- Existing institutional familiarity with USDC
- Module 3 distributions are paid in the same currency holders bought tokens with — no currency-conversion friction

**Negative:**
- Stablecoin issuer risk (Circle/Paxos operational risk)
- USDC de-peg risk (2023 SVB event: USDC traded at $0.87 briefly)
- Excludes investors who prefer fiat wire or native crypto
- Regulatory dependency on GENIUS Act passage and implementation

### Alternatives Considered

| Alternative | Why Rejected |
|---|---|
| **Fiat wire transfer** | 3–5 business day settlement. Not atomic with on-chain execution. Would require separate clearing/settlement layer. 24/7 trading impossible with banking hours constraint. |
| **SOL (native)** | Volatile. 20–50% intraday swings common. Investor receiving tokens would be exposed to SOL price risk during offering period. Not suitable for securities settlement. |
| **USDT (Tether)** | Controversial reserve backing. Lower regulatory clarity than USDC. Not GENIUS Act-aligned. Reputational risk for institutional-grade platform. |
| **DAI / algorithmic stablecoins** | Algorithmic stability mechanisms have failed (UST/LUNA collapse, May 2022). Institutional risk teams reject algorithmic stablecoins for securities settlement. |

### Evidence

- **GENIUS Act:** Legislative framework establishing requirements for payment stablecoin issuers. USDC and PYUSD satisfy issuer reserve and reporting requirements.
- **CFTC Letters 25-39 and 26-05:** Identified as relevant to GENIUS Act stablecoin settlement layer and Empire custody architecture.
- **Atomic settlement:** Stablecoin transfer + token delivery + Transfer Hook verification execute in a single Solana transaction. Fiat wire cannot achieve this.

---

## ADR-010: Jito Block Engine for MEV Protection

**Status:** Accepted
**Date:** December 2025
**Deciders:** CTO (Frank Yglesias)

### Context

Pre-rebrand GROO and GRLF beta deployments confirmed that MEV bots (sniper bots, sandwich attackers, front-runners) were responsible for ~85% of post-launch trading activity. The primary attack vector: bots monitoring the public mempool detect pending transactions and front-run them with higher priority fees. The same attack surface applies module-agnostically — any high-volume launch on a public mempool is exposed.

### Decision

Integrate Jito Block Engine for private transaction submission on CEDEX. Transactions are submitted directly to the Jito block producer — not visible in the public mempool until they are included in a block. Combined with Transfer Hook price impact limits (2% max) and module-specific reference deviation checks (TWAP for M1, NAV for M2, attested reserve for M3).

### Consequences

**Positive:**
- ~95% reduction in front-running opportunities (Jito documentation claim, consistent with beta observation)
- Bundled transactions execute atomically — no insertion between bundle components
- Dynamic priority fees based on network congestion (vs fixed fee overpayment)
- Complemented by on-chain defenses: 2% price impact (Control 21), circuit breakers (Controls 20–23), wallet limits (Control 15) — all module-agnostic

**Negative:**
- Jito dependency — if Jito Block Engine is unavailable, fallback to public mempool with degraded MEV protection
- Jito tip adds small cost to each transaction
- Not a complete solution alone — requires on-chain controls as secondary defense layer
- Centralization concern: Jito validator set is a subset of total Solana validators

### Alternatives Considered

| Alternative | Why Rejected |
|---|---|
| **Public mempool only** | Pre-rebrand beta evidence: 85% bot activity, $5.75M extracted from GROO alone. Public mempool is the primary attack surface. |
| **Commit-reveal scheme (on-chain)** | Higher latency (two-phase: commit then reveal). Additional CU cost. Complex UX — users must submit two transactions. Jito achieves similar protection with single-phase submission. |
| **Flashbots Protect (Ethereum equivalent)** | Ethereum-only. No Solana equivalent. Jito is Solana's native MEV protection infrastructure. |
| **Dedicated validator (platform-operated)** | Significant infrastructure cost. Single point of failure. Regulatory complexity of operating validator infrastructure. Jito provides equivalent protection as a service. |
| **On-chain controls only (no MEV protection)** | Price impact limit (2%) and circuit breakers help but do not prevent the initial front-running. Bots can still extract value within the 2% window. Jito prevents them from seeing the transaction at all. |

### Evidence

- **Pre-rebrand GROO beta (October 2025):** ~1,000+ sniper bots, $5.75M extracted, 85% automated activity. All attacks leveraged public mempool visibility.
- **Pre-rebrand GRLF beta (December 2025):** 34 bot wallets detected. hswtMtZr wallet executed 200+ transactions in minutes — mempool monitoring pattern.
- **Jito architecture:** Transactions submitted to Jito relayer → block producer. Not broadcast to public mempool. Visible only upon block inclusion.
- **Fallback behavior:** CEDEX displays "MEV Protection Degraded" banner when Jito is unavailable. All fallback transactions logged for post-incident compliance review.

---

## ADR-011: Three-Module Architecture

**Status:** Accepted
**Date:** April 2026
**Deciders:** CTO (Frank Yglesias), Legal Counsel

### Context

The platform was initially scoped to Module 1 (ST22 Digital Securities — equity tokenization for OTC microcap issuers). Through 2025–Q1 2026, two additional asset classes emerged as immediate adjacent opportunities driven by issuer demand and SEC engagement:

- **Module 2 — Real Estate Tokens.** Commercial real estate tokenization use case fully documented through V1.2; Nevada LLC → Nevada corporation conversion required; CPMM price mechanics, circuit breaker architecture, reappraisal cycle, and fractionalization premium pricing model all specified.
- **Module 3 — CORECM Tokens.** Mineral and hydrocarbon revenue interests, backed by SPE-PRMS reserve attestations from registered reserve engineers and operator production reports under JOA waterfalls.

The architectural question: should each asset class run on its own platform with its own programs, or should a unified backbone serve all three with module-aware behavior at the seams?

### Decision

Unified five-program on-chain backbone with a `Module` enum discriminator on `SecurityConfig` and a corresponding `module` field on `Pool`:

1. `rwa_transfer_hook` — 42 baseline controls; module-conditional checks (6043 / 6044 / 6045) layered on top
2. `rwa_amm` — module-aware reference price selection (TWAP / NAV / attested); `distribute_module3` instruction for JOA waterfall execution
3. `rwa_liquidity_pool` — single Global Pool serving all modules (per ADR-003)
4. `rwa_governance` — module-agnostic
5. `rwa_oracle_aggregator` — hosts module-agnostic oracles (custody, OFAC, AML) and module-specific oracles (`CommonBAuthAccount` for M1; `AppraisalOracle` for M2; `ReserveOracle` and `ProductionReport` for M3) as additional PDAs and instructions

The `Module` discriminator is immutable post-init (Certora invariant E.7). Transfer Hook control logic is identical across modules; module-conditional checks are additive.

### Consequences

**Positive:**
- Shared compliance backbone — 42 controls written once, audited once, formally verified once, applied uniformly
- Single Global Pool (per ADR-003) provides liquidity for all modules without per-module bootstrapping
- Smaller audit surface — 5 programs total instead of 5 × N modules
- Cross-module portfolio support — investors hold and manage M1 / M2 / M3 positions in one place
- Module discriminator immutability prevents post-init reclassification attacks
- Future modules added by extending `rwa_oracle_aggregator` with additional oracle PDAs and adding a new `Module` enum value — no new core programs

**Negative:**
- Module-conditional checks add complexity to Transfer Hook logic and increase compute units (~600 CU per transfer) on top of the 42 baseline
- Bug or vulnerability in shared backbone affects all three modules simultaneously (mitigated by Certora invariants and audit coverage)
- Module-specific oracles co-located in `rwa_oracle_aggregator` mean the aggregator program's upgrade authority gates upgrades for all modules' oracle logic
- Cross-module liquidity correlation in Global Pool — module-specific stress event (e.g., M3 oil price collapse) creates pressure on M1 and M2 trading too

### Alternatives Considered

| Alternative | Why Rejected |
|---|---|
| **Separate platforms per module (rwa_equity, rwa_realestate, rwa_corecm)** | Triples the audit and formal verification burden. Three Global Pools (or none) — loses the network effect from ADR-003. Three separate compliance backbones to maintain. Cross-module portfolio UX requires platform stitching. |
| **Module-specific Transfer Hooks** | Each module would have its own 42-control implementation, leading to drift over time and inconsistent enforcement of module-agnostic rules (e.g., OFAC screening, holding period). Negates the formal verification value. |
| **Module-specific oracle programs (separate from rwa_oracle_aggregator)** | Adds 2-3 additional programs to the deployment graph (one per module's oracle). Each requires its own upgrade authority and audit. Considered seriously and rejected on operational simplicity grounds. The SDK Reference V10 internally exposes module-specific oracle types as logical IDs in the `ProgramIds` interface — these are documentation-layer abstractions, not separate on-chain programs. |
| **Generalized "any-RWA" Transfer Hook with config-driven module behavior** | Overgeneralization. A small fixed enum (3 modules) with clearly documented conditional checks is simpler to audit than a config-driven engine with arbitrary behavior. Adding a 4th module is a deliberate ADR-warranting decision; it should not happen by configuration alone. |

### Evidence

- **[[Whitepaper V10 Section 13](https://claude.ai/chat/Whitepaper-V10#section-13)](Whitepaper-V10#section-13):** Module 1 — ST22 Equity Issuer Operations
- **[[Whitepaper V10 Section 14](https://claude.ai/chat/Whitepaper-V10#section-14)](Whitepaper-V10#section-14):** Module 2 — Real Estate Property Appraisal
- **[[Whitepaper V10 Section 15](https://claude.ai/chat/Whitepaper-V10#section-15)](Whitepaper-V10#section-15):** Module 3 — CORECM Reserve Attestation
- **[[Smart Contract Reference V10 Section 1](https://claude.ai/chat/Smart-Contract-Reference#1-program-registry)](Smart-Contract-Reference#1-program-registry):** Program registry confirming five programs serve all three modules
- **[[Security Model V10 Section 10](https://claude.ai/chat/Security-Model#10-formal-verification)](Security-Model#10-formal-verification):** Certora invariant E.7 (Module Discriminator Immutability) and E.8 (Reserve Attestation Freshness Gate, M3)
- **Compute budget:** 42 baseline controls cost ~3,500 CU; module-conditional checks add ~600 CU. Total under 5,000 CU (budget headroom against ~800,000 CU per swap allows substantial margin for future module additions).

---

## ADR Governance

### Adding New ADRs

New architectural decisions are documented as ADRs when they meet any of these criteria:
- Affects more than one layer of the nine-layer stack
- Has security implications for Transfer Hook enforcement
- Changes the regulatory compliance posture
- Is irreversible (e.g., immutable program deployment, LP burn, module discriminator on existing mints)
- Has cost implications exceeding $50,000

### Superseding ADRs

When a decision is reversed or replaced, the original ADR status changes to "Superseded" with a reference to the new ADR. The original record is preserved for historical context.

### ADR Review

ADRs are reviewed quarterly by the CTO. Any ADR whose context has materially changed (new regulation, technology update, competitive development) is flagged for reassessment.

---

## Related Documentation

- [[Whitepaper V10](https://claude.ai/chat/Whitepaper-V10)](Whitepaper-V10) — Full technical specification referenced throughout
- [[Smart Contract Reference V10](https://claude.ai/chat/Smart-Contract-Reference)](Smart-Contract-Reference) — Program details for decisions implemented on-chain
- [[Security Model V10](https://claude.ai/chat/Security-Model)](Security-Model) — Threat model and formal verification (Certora invariants E.1–E.8)
- [[SDK Reference V10](https://claude.ai/chat/SDK-Reference)](SDK-Reference) — TypeScript SDK; module-aware client interface
- [[CEDEX API Reference V10](https://claude.ai/chat/CEDEX-API-Reference)](CEDEX-API-Reference) — Trading venue API specification

---

*Architecture Decision Records · V10.0 · May 2026 · Groovy Company, Inc.*