<html><head></head><body><h1>RWA Tokens Expansion Items</h1>
<p><strong>Capability Expansion Roadmap · New Modules · Cross-Chain · Geographic · Regulatory · Product · Sequencing</strong></p>
<p>Comprehensive specification of every expansion vector available to the RWA Tokens platform — what new capabilities, modules, asset types, jurisdictions, custody arrangements, and product surfaces are on the horizon, when each is unlocked, and what prerequisites each requires. Where Scale Items documents how <em>existing components grow</em>, this document documents what <em>new components are added</em>.</p>
<blockquote>
<p><strong>Why scale and expansion are separate documents.</strong> Scale is doing more of the same; expansion is doing new things. A platform can be at scale without being expanded (e.g., 5,000 M1 issuers but no M2 / M3 / cross-chain), and a platform can be expanded without being at scale (e.g., M1+M2+M3 launched with 50 issuers each). These are orthogonal axes that demand independent planning. Expansion decisions are event-triggered just like scale decisions, but the events are typically regulatory, technological, or strategic milestones rather than capacity thresholds.</p>
</blockquote>
<hr>
<h2>Table of Contents</h2>
<ol>
<li>Expansion Philosophy</li>
<li>Expansion Categories Overview</li>
<li>Module Expansion (Module 4+)</li>
<li>Asset Type Expansion Within Existing Modules</li>
<li>Cross-Chain Expansion</li>
<li>Order Type Expansion</li>
<li>Geographic &amp; Regulatory Expansion</li>
<li>Investor Tier Expansion</li>
<li>Stablecoin Expansion</li>
<li>Custody Expansion</li>
<li>Trading Venue Format Expansion</li>
<li>Data Product Expansion</li>
<li>Governance Expansion</li>
<li>Compliance Framework Expansion</li>
<li>Product Expansion</li>
<li>Settlement Expansion</li>
<li>Expansion Sequencing &amp; Dependencies</li>
<li>Strategic Risk Register</li>
<li>Annual Expansion Review Process</li>
<li>References</li>
</ol>
<hr>
<h2>1. Expansion Philosophy</h2>
<p>Five principles drive expansion planning:</p>
<p><strong>1. Event-triggered, not calendar-driven.</strong> Every expansion has prerequisites — regulatory clearance, technical infrastructure, partnership agreements, or audit attestation. An expansion that ships when its trigger fires (e.g., MiCA framework live + EU legal counsel engaged + EU operations team hired) succeeds; one that ships on a calendar date despite missing prerequisites fails [1]. This document specifies the prerequisites, not the dates.</p>
<p><strong>2. Cross-module equivalence is non-negotiable.</strong> Every expansion that adds an asset type, a chain, or a settlement asset must preserve the cross-module equivalence property: identical 42-control execution on every transfer regardless of origin [2]. Adding Module 4 means deploying new off-chain overlay services — never adding module-specific on-chain logic. Adding cross-chain means bridging in a way that preserves Solana-side compliance enforcement. Expansions that would compromise cross-module equivalence are rejected at the architecture-review gate.</p>
<p><strong>3. Regulatory clearance precedes commercial launch.</strong> Every new jurisdiction, asset class, or investor tier has a documented regulatory framework. The platform does not enter a market hoping for after-the-fact clearance — the regulatory analysis is completed, legal counsel engaged, and (where applicable) regulatory pre-engagement done before any commercial activity [3]. This is the lesson of every securities-law enforcement action against tokenization platforms operating ahead of their regulatory clearance.</p>
<p><strong>4. Incremental, not big-bang.</strong> Expansion proceeds incrementally — pilot phase → limited production → full production → at-scale. Each phase is gated by metrics from the prior phase. Big-bang launches concentrate risk; incremental launches distribute it across observable inflection points where issues are detectable and recoverable.</p>
<p><strong>5. Reversible by default.</strong> Where technically possible, expansions are designed to be reversible — feature flags, opt-in pathways, isolated deployments. An M2 issuer onboarding pipeline that proves problematic can be paused without affecting M1; a cross-chain bridge that experiences degradation can be temporarily disabled without affecting Solana-native trading. Irreversibility is reserved for the immutable runtime layer (the 42 controls, LP burn, etc.) — everything in the expansion layer should have an off-switch.</p>
<hr>
<h2>2. Expansion Categories Overview</h2>

Category | Primary Driver | First Activation Phase | Maturity State
-- | -- | -- | --
Module Expansion | New asset class strategic opportunity | Bootstrap (M2 pilot) → Growth (M3 production) | M4+ at Maturity
Asset Type within Module | Within-module market expansion | Genesis (OTC) → Bootstrap (NASDAQ/AMEX) → Growth (global) | Full universe
Cross-Chain | Liquidity discovery, multi-chain investor reach | Growth (read bridges) | Full bidirectional
Order Type | Institutional trading sophistication | Bootstrap (limit) → Growth (advanced) | Full institutional suite
Geographic / Regulatory | Regulatory framework readiness | Growth (EU/UK) → Maturity (APAC) | Full international matrix
Investor Tier | Investor base sophistication | Genesis (accredited) → Growth (QIB) → Maturity (retail tiers) | Full investor matrix
Stablecoin | Settlement asset diversity | Genesis (USDC, PYUSD) → Bootstrap (regulated stablecoins) → Maturity (regional) | Full regulated stablecoin matrix
Custody | Institutional custody options | Genesis (Empire sole) → Maturity (multi-custodian) | Multi-custodian matrix
Venue Format | Liquidity-quality differentiation | Growth (RFQ) → Maturity (dark pool evaluation) | Full venue suite
Data Product | Issuer / investor analytics | Bootstrap (basic feeds) → Maturity (institutional API) | Full data marketplace
Governance | Operational maturity | Growth (token vote advisory) → Maturity (full GROO governance) | Hybrid corporate + token
Compliance Framework | International regulatory expansion | Growth (MiCA) → Maturity (FCA, MAS, FSA) | Full international compliance
Product | Commercial offering breadth | Genesis (issuer + secondary) → Maturity (white-label TaaS) | Full platform-as-product
Settlement | Cross-border + speed | Growth (T+0 cross-border) → Maturity (CBDC eval) | Full settlement matrix


<hr>
<h2>19. Annual Expansion Review Process</h2>
<p>Once per year (Q2, after Q1 financial close + Q2 strategic offsite), the platform conducts an Expansion Review:</p>
<pre><code>ANNUAL EXPANSION REVIEW (Q2 each year)
    │
    ├─ STAGE 1: Market analysis (2 weeks)
    │    ├─ TAM updates per expansion category
    │    ├─ Competitive landscape shifts
    │    └─ Regulatory framework evolution
    │
    ├─ STAGE 2: Prerequisite audit (2 weeks)
    │    ├─ For each candidate expansion:
    │    │    ├─ Regulatory prerequisites status
    │    │    ├─ Technical prerequisites status
    │    │    ├─ Operational prerequisites status
    │    │    └─ Partnership prerequisites status
    │    └─ Identify expansions whose prerequisites are now satisfied
    │
    ├─ STAGE 3: Strategic prioritization (2 weeks)
    │    ├─ Rank by strategic value × prerequisite readiness
    │    ├─ Confirm dependency graph (this document §17)
    │    └─ Allocate engineering / compliance / legal capacity
    │
    ├─ STAGE 4: Approval (1 week)
    │    ├─ Chairman &amp; CTO + Sole-director resolution for major expansions
    │    ├─ Legal Counsel sign-off on regulatory expansions
    │    └─ Update strategic roadmap
    │
    └─ STAGE 5: Documentation
         ├─ Update this wiki page with new expansion targets
         ├─ Update Infrastructure Overview §15 roadmap
         └─ File annual expansion report in document register
</code></pre>
<blockquote>
<p><strong>Why annual rather than quarterly.</strong> Most expansion items have 6–18 month lead times (regulatory engagement, partnership negotiation, technical architecture). Quarterly review would generate noise without actionable changes — most quarters, the prerequisite status of any given expansion would not have materially shifted. Annual cadence aligns to strategic-planning cycles. Off-cycle activations are handled by trigger events (§17 dependency graph), not by scheduled reviews.</p>
</blockquote>
<hr>
<h2>20. References</h2>
<ul>
<li>[1] Christensen, C. M. (1997). <em>The Innovator's Dilemma.</em> Harvard Business School Press — empirical patterns of failed expansion when prerequisites are not satisfied.</li>
<li>[2] Cross-module equivalence test, RWA Tokens repository at <code>tests/e2e/cross-module-equivalence.ts</code>.</li>
<li>[3] U.S. Securities and Exchange Commission enforcement actions against tokenization platforms operating without regulatory clearance (representative cases include LBRY Inc., Ripple Labs, Telegram TON, Block.one, etc.).</li>
<li>[4] Whitepaper V8 Section 13 — Roadmap. Cross-chain expansion phases; infrastructure scaling; regulatory expansion timeline.</li>
<li>[5] Executive Order 14017 — <em>America's Supply Chains.</em> February 24, 2021.</li>
<li>[6] Investment Company Act of 1940, §8(b) and Rule 22e-4 — fund liquidity management requirements.</li>
<li>[7] U.S. Securities and Exchange Commission and Canadian Securities Administrators. <em>Multijurisdictional Disclosure System (MJDS).</em> 17 CFR §230.140 <em>et seq.</em></li>
<li>[8] Nuclear Regulatory Commission. <em>Source Materials, Special Nuclear Materials, and Byproduct Materials regulations.</em> 10 CFR Parts 30, 40, 70.</li>
<li>[9] Tokeny / European Union Blockchain Observatory. <em>ERC-3643 Token Standard for Regulated Exchanges (T-REX).</em> Architectural comparison vs. ST22 in project archives — ERC-3643 scores 3/7 vs. ST22's 7/7 on Cat 1 Model B requirements.</li>
<li>[10] U.S. Securities and Exchange Commission. <em>Regulation NMS — Order Execution Obligations (Rules 605 and 606).</em> 17 CFR §242.605, §242.606.</li>
<li>[11] V11 consolidated no-action letter to SEC Division of Trading and Markets — Position I (CEDEX as non-exchange AMM trading venue).</li>
<li>[12] U.S. Securities and Exchange Commission and U.S. Commodity Futures Trading Commission. <em>Joint Release Nos. 33-11412 and 34-105020 — Project Crypto.</em> March 17, 2026.</li>
<li>[13] Regulation (EU) 2023/1114 of the European Parliament and of the Council on Markets in Crypto-Assets (MiCA). Full application December 30, 2024.</li>
<li>[14] UK Financial Conduct Authority. <em>Digital Securities Sandbox.</em> https://www.fca.org.uk/firms/innovation/digital-securities-sandbox</li>
<li>[15] Monetary Authority of Singapore. <em>Payment Services Act 2019; Digital Payment Token (DPT) framework.</em></li>
<li>[16] Japan Financial Services Agency. <em>Payment Services Act + Financial Instruments and Exchange Act (FIEA).</em></li>
<li>[17] Swiss FINMA. <em>Distributed Ledger Technology (DLT) Act, in force February 1, 2021.</em></li>
<li>[18] Hong Kong Securities and Futures Commission. <em>Virtual Asset Trading Platform regime.</em></li>
<li>[19] Securities Act Rule 501(a), 17 CFR §230.501(a) — accredited investor definition.</li>
<li>[20] Regulation S, 17 CFR §230.901 <em>et seq.</em> — offshore offerings.</li>
<li>[21] Regulation Crowdfunding, 17 CFR §227.300 <em>et seq.</em></li>
<li>[22] Securities Act Rule 144A, 17 CFR §230.144A — Qualified Institutional Buyer resale exemption.</li>
<li>[23] Federal Reserve Bank of Boston and MIT Digital Currency Initiative. <em>Project Hamilton: A Mission-Oriented Research Effort.</em> 2020 — initial US CBDC technical exploration.</li>
<li>[24] V11 consolidated no-action letter — Position II (Empire Stock Transfer as qualified custodian).</li>
<li>[25] Investment Company Act of 1940, Section 17(f) — qualified custody requirements.</li>
<li>[26] U.S. Securities and Exchange Commission. <em>Regulation NMS — Disclosure of Order Execution Information (Rule 605) and Disclosure of Order Routing Information (Rule 606).</em> 17 CFR §242.605, §242.606.</li>
<li>[27] U.S. Commodity Futures Trading Commission v. Ooki DAO, Case No. 3:22-cv-05416 (N.D. Cal. 2022); SEC v. Mango Markets DAO governance proposal, 2023.</li>
<li>[28] Bank Secrecy Act, 31 U.S.C. §5311 <em>et seq.</em></li>
<li>[29] 26 U.S.C. §897 (FIRPTA); 26 U.S.C. §1445 (withholding); 26 CFR §1.1445.</li>
<li>[30] 31 CFR Part 800 — CFIUS regulations, §800.302 (covered transactions).</li>
<li>[31] American Institute of Certified Public Accountants. <em>SOC 2 Reporting on an Examination of Controls at a Service Organization.</em> Trust Service Criteria.</li>
<li>[32] Securities Exchange Act Rule 17a-5, 17 CFR §240.17a-5 — broker-dealer reports of financial condition.</li>
</ul>
<hr>
<h2>Related Documentation</h2>
<ul>
<li><a href="https://claude.ai/chat/Scale-Items">Scale Items</a> — Component-level scale roadmap (orthogonal to expansion)</li>
<li><a href="https://claude.ai/chat/Infrastructure-Overview">Infrastructure Overview</a> — §15 Infrastructure Roadmap</li>
<li><a href="https://claude.ai/chat/Priority-Governance">Priority Governance</a> — Governance expansion details (§17 FAQ on GROO governance)</li>
<li><a href="https://claude.ai/chat/AI-IDOS-Module">AI IDOS Module</a> — §14 Module-specific extensions architecture</li>
<li><a href="https://claude.ai/chat/Compliance-Integration-Guide">Compliance Integration Guide</a> — Three-module compliance frameworks</li>
<li><a href="https://claude.ai/chat/Architecture-Decisions">Architecture Decisions</a> — Foundational decisions that constrain expansion options</li>
<li><a href="https://claude.ai/chat/Tokenomics-Deep-Dive">Tokenomics Deep Dive</a> — GROO bonding curve graduation prerequisite for governance expansion</li>
</ul>
<hr>
<p><em>RWA Tokens Expansion Items · Groovy Company, Inc. · CIK 1499275 · Wyoming · Confidential</em></p></body></html># RWA Tokens Expansion Items

**Capability Expansion Roadmap · New Modules · Cross-Chain · Geographic · Regulatory · Product · Sequencing**

Comprehensive specification of every expansion vector available to the RWA Tokens platform — what new capabilities, modules, asset types, jurisdictions, custody arrangements, and product surfaces are on the horizon, when each is unlocked, and what prerequisites each requires. Where Scale Items documents how *existing components grow*, this document documents what *new components are added*.

> **Why scale and expansion are separate documents.** Scale is doing more of the same; expansion is doing new things. A platform can be at scale without being expanded (e.g., 5,000 M1 issuers but no M2 / M3 / cross-chain), and a platform can be expanded without being at scale (e.g., M1+M2+M3 launched with 50 issuers each). These are orthogonal axes that demand independent planning. Expansion decisions are event-triggered just like scale decisions, but the events are typically regulatory, technological, or strategic milestones rather than capacity thresholds.

---

## Table of Contents

1. Expansion Philosophy
2. Expansion Categories Overview
3. Module Expansion (Module 4+)
4. Asset Type Expansion Within Existing Modules
5. Cross-Chain Expansion
6. Order Type Expansion
7. Geographic & Regulatory Expansion
8. Investor Tier Expansion
9. Stablecoin Expansion
10. Custody Expansion
11. Trading Venue Format Expansion
12. Data Product Expansion
13. Governance Expansion
14. Compliance Framework Expansion
15. Product Expansion
16. Settlement Expansion
17. Expansion Sequencing & Dependencies
18. Strategic Risk Register
19. Annual Expansion Review Process
20. References

---

## 1. Expansion Philosophy

Five principles drive expansion planning:

**1. Event-triggered, not calendar-driven.** Every expansion has prerequisites — regulatory clearance, technical infrastructure, partnership agreements, or audit attestation. An expansion that ships when its trigger fires (e.g., MiCA framework live + EU legal counsel engaged + EU operations team hired) succeeds; one that ships on a calendar date despite missing prerequisites fails [1]. This document specifies the prerequisites, not the dates.

**2. Cross-module equivalence is non-negotiable.** Every expansion that adds an asset type, a chain, or a settlement asset must preserve the cross-module equivalence property: identical 42-control execution on every transfer regardless of origin [2]. Adding Module 4 means deploying new off-chain overlay services — never adding module-specific on-chain logic. Adding cross-chain means bridging in a way that preserves Solana-side compliance enforcement. Expansions that would compromise cross-module equivalence are rejected at the architecture-review gate.

**3. Regulatory clearance precedes commercial launch.** Every new jurisdiction, asset class, or investor tier has a documented regulatory framework. The platform does not enter a market hoping for after-the-fact clearance — the regulatory analysis is completed, legal counsel engaged, and (where applicable) regulatory pre-engagement done before any commercial activity [3]. This is the lesson of every securities-law enforcement action against tokenization platforms operating ahead of their regulatory clearance.

**4. Incremental, not big-bang.** Expansion proceeds incrementally — pilot phase → limited production → full production → at-scale. Each phase is gated by metrics from the prior phase. Big-bang launches concentrate risk; incremental launches distribute it across observable inflection points where issues are detectable and recoverable.

**5. Reversible by default.** Where technically possible, expansions are designed to be reversible — feature flags, opt-in pathways, isolated deployments. An M2 issuer onboarding pipeline that proves problematic can be paused without affecting M1; a cross-chain bridge that experiences degradation can be temporarily disabled without affecting Solana-native trading. Irreversibility is reserved for the immutable runtime layer (the 42 controls, LP burn, etc.) — everything in the expansion layer should have an off-switch.

---

## 2. Expansion Categories Overview

| Category | Primary Driver | First Activation Phase | Maturity State |
|---|---|---|---|
| Module Expansion | New asset class strategic opportunity | Bootstrap (M2 pilot) → Growth (M3 production) | M4+ at Maturity |
| Asset Type within Module | Within-module market expansion | Genesis (OTC) → Bootstrap (NASDAQ/AMEX) → Growth (global) | Full universe |
| Cross-Chain | Liquidity discovery, multi-chain investor reach | Growth (read bridges) | Full bidirectional |
| Order Type | Institutional trading sophistication | Bootstrap (limit) → Growth (advanced) | Full institutional suite |
| Geographic / Regulatory | Regulatory framework readiness | Growth (EU/UK) → Maturity (APAC) | Full international matrix |
| Investor Tier | Investor base sophistication | Genesis (accredited) → Growth (QIB) → Maturity (retail tiers) | Full investor matrix |
| Stablecoin | Settlement asset diversity | Genesis (USDC, PYUSD) → Bootstrap (regulated stablecoins) → Maturity (regional) | Full regulated stablecoin matrix |
| Custody | Institutional custody options | Genesis (Empire sole) → Maturity (multi-custodian) | Multi-custodian matrix |
| Venue Format | Liquidity-quality differentiation | Growth (RFQ) → Maturity (dark pool evaluation) | Full venue suite |
| Data Product | Issuer / investor analytics | Bootstrap (basic feeds) → Maturity (institutional API) | Full data marketplace |
| Governance | Operational maturity | Growth (token vote advisory) → Maturity (full GROO governance) | Hybrid corporate + token |
| Compliance Framework | International regulatory expansion | Growth (MiCA) → Maturity (FCA, MAS, FSA) | Full international compliance |
| Product | Commercial offering breadth | Genesis (issuer + secondary) → Maturity (white-label TaaS) | Full platform-as-product |
| Settlement | Cross-border + speed | Growth (T+0 cross-border) → Maturity (CBDC eval) | Full settlement matrix |

---

## 3. Module Expansion (Module 4+)

The platform's three-module overlay (M1 Equities, M2 Real Estate, M3 CORECM) covers asset classes representing roughly $50B–$5T+ in addressable market across phases (Whitepaper §13 [4]). **Module 4 and beyond extend this surface to additional asset categories.**

### Candidate Modules

| Module | Asset Class | Estimated TAM | Regulatory Framework | Earliest Activation |
|---|---|---|---|---|
| **M4 — Infrastructure Debt** | Project finance, infrastructure bonds, public-private partnership debt | $2T+ | Securities Act + state PPP frameworks | Growth |
| **M5 — Carbon Credits & ESG** | Voluntary carbon credit pools, RECs, green bond securities | $500B+ | EPA, CFTC (carbon as commodity), state programs | Growth |
| **M6 — Treasury Bills** | US Treasury bills, agency notes (GSE) | $25T (US Treasuries outstanding) | SEC + Treasury Direct integration | Maturity |
| **M7 — Private Equity Secondaries** | LP-interest secondaries from PE/VC funds | $130B+ (annual secondary market) | Reg D + qualified purchaser tiers | Maturity |
| **M8 — Insurance-Linked Securities** | Catastrophe bonds, insurance derivatives | $50B+ | NAIC + state insurance commissioners | Maturity |
| **M9 — Fund Interests** | Mutual fund tokenization, ETF tokenization | $30T (US fund AUM) | SEC + Investment Company Act §8(b) | Maturity+ |

### Module Expansion Pattern

```
DECISION: Add Module N
    │
    ├─ STAGE 1: Strategic justification
    │    ├─ Addressable market analysis ($X TAM)
    │    ├─ Competitive landscape (Module N-specific incumbents)
    │    └─ Strategic fit assessment
    │
    ├─ STAGE 2: Regulatory analysis
    │    ├─ Applicable federal frameworks
    │    ├─ State-by-state analysis (if applicable)
    │    ├─ Cross-module-equivalence preservation analysis
    │    └─ Pre-engagement with relevant regulators
    │
    ├─ STAGE 3: Technical architecture
    │    ├─ Off-chain overlay services design
    │    ├─ External API integrations identified
    │    ├─ NO on-chain logic changes (cross-module equivalence)
    │    └─ Module-specific IDOS extension (per AI Module §14)
    │
    ├─ STAGE 4: Pilot
    │    ├─ 2–5 pilot issuers
    │    ├─ Production deployment in shadow mode (no real trading)
    │    └─ 90-day observation
    │
    └─ STAGE 5: General availability
         └─ Full Module N production launch
```

> **Why Module 4 is Infrastructure Debt rather than something else.** Strategic ordering: M1 (equities) is the base case; M2 (real estate) is the most adjacent traditional asset class; M3 (critical minerals) is the strategic priority under EO 14017 [5]. Module 4 should be the asset class with (a) the largest gap between current tokenization options and what RWA Tokens can offer, (b) the cleanest regulatory framework, and (c) institutional demand that maps onto the existing investor base. Infrastructure debt scores highest on all three — $2T+ TAM, well-understood securities-law treatment, and direct demand from the same accredited investors who participate in M1/M2.

> **Why M9 (fund tokenization) is at Maturity+.** The Investment Company Act §8(b) framework [6] for fund tokenization is among the most complex in US securities law — it requires SEC Rule 22e-4 liquidity-management compliance, fund-of-funds limitations, and specific investor protection provisions. Premature M9 launch creates substantial regulatory risk. Maturity+ activation lets the platform's Maturity-phase regulatory engagement (ATS evaluation, MiCA, FCA) demonstrate the compliance posture that an SEC inquiry on fund tokenization would require.

---

## 4. Asset Type Expansion Within Existing Modules

Each module can be expanded incrementally without requiring a new module designation.

### Module 1 (Equities) Asset Type Expansion

| Asset Type | Genesis | Bootstrap | Growth | Maturity |
|---|---|---|---|---|
| **OTC microcap (US)** | ✓ | ✓ | ✓ | ✓ |
| **NASDAQ-listed** | — | ✓ (pilot) | ✓ | ✓ |
| **AMEX-listed (NYSE American)** | — | ✓ (pilot) | ✓ | ✓ |
| **TSX (Canada)** | — | — | ✓ (CSA framework) | ✓ |
| **ADRs (American Depositary Receipts)** | — | — | ✓ | ✓ |
| **LSE (UK)** | — | — | — | ✓ (FCA framework) |
| **Euronext (EU)** | — | — | — | ✓ (MiCA framework) |
| **APAC exchanges** | — | — | — | ✓ |

### Module 2 (Real Estate) Asset Type Expansion

| Asset Type | Genesis | Bootstrap | Growth | Maturity |
|---|---|---|---|---|
| **Single-family rental (SFR)** | — | ✓ (pilot) | ✓ | ✓ |
| **Multifamily (5+ units)** | — | ✓ (pilot) | ✓ | ✓ |
| **Commercial office** | — | — | ✓ | ✓ |
| **Industrial / logistics** | — | — | ✓ | ✓ |
| **Hospitality (hotels, resorts)** | — | — | — | ✓ |
| **Mixed-use developments** | — | — | ✓ | ✓ |
| **REITs** | — | — | — | ✓ |
| **Cross-border real estate (with FIRPTA + foreign withholding)** | — | — | — | ✓ |

### Module 3 (CORECM) Asset Type Expansion

| Asset Type | Genesis | Bootstrap | Growth | Maturity |
|---|---|---|---|---|
| **USGS-listed critical minerals (50)** | — | ✓ (CFIUS pre-flight) | ✓ | ✓ |
| **Lithium (battery materials)** | — | — | ✓ | ✓ |
| **Rare earth elements** | — | — | ✓ | ✓ |
| **Uranium** | — | — | — | ✓ (NRC framework) |
| **Carbon ore / metallurgical coal** | — | — | ✓ | ✓ |
| **Allied-nation critical minerals (Australia, Canada)** | — | — | — | ✓ |
| **Renewable energy infrastructure** | — | — | — | ✓ |

> **Why TSX (Canada) launches before LSE (UK).** Canada's CSA (Canadian Securities Administrators) and the SEC operate under Multijurisdictional Disclosure System (MJDS) [7] — a long-established cross-border framework that allows Canadian-listed issuers to register with the SEC using Canadian disclosure documents. UK FCA does not have an equivalent integration with the SEC; LSE expansion requires building a UK-specific regulatory pipeline. The MJDS shortcut makes TSX dramatically less expensive than LSE at equivalent scale.

> **Why uranium is at Maturity-phase only.** Uranium tokenization triggers Nuclear Regulatory Commission (NRC) jurisdiction in addition to SEC + CFTC + USGS. The NRC framework for nuclear-fuel-cycle materials [8] adds licensing, security, and material-control requirements that no other M3 asset has. Maturity-phase activation lets the platform absorb that regulatory load on top of an established compliance baseline rather than as a launch-blocker.

---

## 5. Cross-Chain Expansion

Per Whitepaper §13.8.1 [4], cross-chain expansion proceeds in phases starting Q1 2027.

| Phase | Cross-Chain Capability | Trust Model |
|---|---|---|
| **Cross-chain Phase 1 (Q1 2027)** | Wormhole read bridge — custody attestation visible on EVM chains | Read-only; on-chain compliance still enforced on Solana |
| **Cross-chain Phase 2 (2027–2028)** | Wrapped-ST22 on Ethereum/Base/Arbitrum with off-chain compliance enforcement | Trust-minimized — compliance state mirrored from Solana |
| **Cross-chain Phase 3 (2028+)** | Bidirectional ST22 with cross-chain compliance attestation | Full bidirectional with multi-chain verification |
| **ERC-3643 interoperability (Maturity)** | Read interop with ERC-3643-compliant tokens on EVM chains | Independent; not platform replacement |

### Why Read-Bridge Before Write-Bridge

A read-bridge exposes Solana-side custody attestations (Ed25519 signatures from Empire) on EVM chains, allowing EVM-native applications to verify ST22 ownership without bridging the tokens themselves. This is technically straightforward (signature verification on EVM is well-established) and security-bounded (read-only operations cannot affect Solana-side compliance enforcement).

A write-bridge would let users hold ST22 tokens on EVM chains directly, which means EVM transactions would need to satisfy the 42 Transfer Hook controls — but EVM does not have native Transfer Hooks. This would require either:
- (a) Off-chain compliance enforcement before write-bridge submission (introduces a centralized gate), or
- (b) Replicating the full 42-control runtime on EVM (massive engineering investment with novel security frontier).

The Phase 2 approach mirrors Solana-side compliance state to off-chain compliance enforcers on EVM, similar to the architecture used by ERC-3643 [9]. **The trust trade-off is documented and time-bounded — full bidirectional compliance attestation is the Phase 3 goal.**

> **Why ERC-3643 interop is *evaluation* rather than *adoption*.** SWOT analysis (per project archives) shows ERC-3643 scores 3/7 on Cat 1 Model B requirements vs. ST22's 7/7 — the platforms are not architecturally substitutable. The question is not "should RWA Tokens use ERC-3643?" — it is "should RWA Tokens build interop bridges to ERC-3643 tokens?" The answer is conditional: if ERC-3643 tokens reach institutional adoption levels that make EVM-side liquidity economically meaningful, interop is justified. If they don't, interop is overhead. Maturity-phase evaluation lets the answer be empirical.

---

## 6. Order Type Expansion

| Order Type | Genesis (CEDEX v1.0) | Bootstrap (CEDEX v1.5) | Growth (CEDEX v2.0) | Maturity |
|---|---|---|---|---|
| **Market order (CPMM swap)** | ✓ | ✓ | ✓ | ✓ |
| **Limit order** | — | ✓ (Q4 2026) | ✓ | ✓ |
| **Stop order** | — | — | ✓ | ✓ |
| **Conditional order (e.g., stop-limit)** | — | — | ✓ | ✓ |
| **VWAP execution algorithm** | — | — | — | ✓ |
| **TWAP execution algorithm** | — | — | — | ✓ |
| **Iceberg order** | — | — | — | ✓ (institutional only) |
| **RFQ (Request for Quote)** | — | — | ✓ | ✓ |
| **Dark pool evaluation** | — | — | — | ✓ (subject to ATS evaluation) |

> **Why limit orders at v1.5 specifically, not v1.0.** Initial CPMM-only architecture is sufficient for Genesis-phase trading volume — investors get continuous liquidity at the AMM curve, which is a strict UX improvement over OTC quote-and-haggle. Limit orders add complexity (order book infrastructure, partial fills, cancellation flows, quote freshness) without substantially improving the institutional value proposition until the platform has the trade volume that justifies it. Bootstrap-phase launch of limit orders coincides with the trading volume tier where institutional traders begin demanding them.

> **Why dark pool evaluation is at Maturity, not earlier.** Dark pools are a regulated market structure under SEC Rule 605/606 [10] requiring ATS registration. ATS registration would change CEDEX's V11 Position I classification from "non-exchange AMM trading venue" to "ATS" — fundamentally restructuring the regulatory analysis [11]. The trade-off is justified only when (a) institutional dark-pool demand is provable, and (b) the platform has the operational maturity to operate a regulated ATS. Both are Maturity-phase conditions.

---

## 7. Geographic & Regulatory Expansion

| Jurisdiction | Regulatory Framework | Phase | Prerequisites |
|---|---|---|---|
| **United States (SEC + CFTC)** | Cat 1 Model B per Release No. 33-11412 [12] | Genesis | V11 no-action letter response |
| **Canada (CSA)** | MJDS [7] + CSA Crypto Asset Trading Platform framework | Bootstrap | CSA pre-engagement; M1 issuer pilot |
| **EU (MiCA)** | Markets in Crypto-Assets Regulation (EU) 2023/1114 [13] | Growth | EU operations entity; MiCA Article 16 classification analysis |
| **United Kingdom (FCA)** | FCA Digital Securities Sandbox [14] | Growth | FCA sandbox application; UK legal counsel |
| **Singapore (MAS)** | MAS Payment Services Act + DPT framework [15] | Maturity | MAS engagement; SG operations entity |
| **Japan (FSA)** | FSA Payment Services Act + Financial Instruments and Exchange Act (FIEA) [16] | Maturity | FSA registration; JP operations entity |
| **Australia (ASIC)** | ASIC Crypto Asset Sandbox + Australian Financial Services License | Maturity | ASIC engagement; AU operations entity |
| **Switzerland (FINMA)** | FINMA DLT Act [17] | Maturity | FINMA pre-engagement; CH operations entity |
| **Hong Kong (SFC)** | SFC Virtual Asset Trading Platform regime [18] | Maturity+ | SFC license application |
| **Brazil, India, UAE, Mexico** | Per-jurisdiction emerging frameworks | Maturity+ | Per-jurisdiction analysis |

> **Why MiCA (EU) precedes FCA (UK) chronologically despite both being Growth-phase.** MiCA is a unified EU framework with single-point-of-entry under the relevant national competent authority [13] — once the platform is MiCA-compliant in any one EU member state, passporting across the EU is straightforward. UK FCA Digital Securities Sandbox [14] is a pilot framework that requires UK-specific application and operates on a longer timeline. MiCA-first sequencing produces broader market access faster.

> **Why Hong Kong is at Maturity+ rather than Maturity.** Hong Kong's SFC Virtual Asset Trading Platform regime [18] is the most operationally demanding among Asia-Pacific frameworks — requiring local licensing, segregated custody, and significant capital requirements. The institutional ROI is high (HK is a primary gateway to mainland-Asia institutional investors), but the operational lift is high enough that it should follow successful operation in Singapore (MAS) and Japan (FSA), not lead them.

---

## 8. Investor Tier Expansion

| Investor Tier | Current Status | Phase Activated | Regulatory Basis |
|---|---|---|---|
| **US Accredited (Reg D)** | ✓ Genesis | Genesis | 17 CFR §230.501(a) [19] |
| **Non-US per Reg S** | ✓ Genesis | Genesis | 17 CFR §230.901 [20] |
| **US Retail crowdfunding (Reg CF)** | ✓ Genesis | Genesis | 17 CFR §227.300 [21] |
| **Qualified Institutional Buyer (Rule 144A)** | — | Growth | 17 CFR §230.144A [22] |
| **Foreign Institutional Investor** | — | Growth | Per-jurisdiction frameworks |
| **Sovereign wealth funds** | — | Maturity | Bilateral institutional onboarding |
| **Pension funds** | — | Maturity | ERISA + state pension framework analysis |
| **Family offices (US accredited subset)** | ✓ Genesis (within accredited) | Genesis | (Already covered) |
| **Endowments / foundations** | ✓ Genesis (within accredited) | Genesis | (Already covered) |
| **Retail tier expansion (post-Reg CF)** | — | Maturity+ | Conditional on regulatory framework evolution |

> **Why QIB (Rule 144A) tier is Growth-phase, not Genesis.** Rule 144A allows resale of restricted securities to QIBs without Form D filing — a powerful mechanism for institutional secondary markets. Activating QIB resale on the platform requires (a) issuer Common Class B authorization for 144A resale (typically requires Certificate of Designation amendment), and (b) Empire's KYB capability extended to verify QIB eligibility (different from accredited individual). Both are achievable but not Genesis-launch priorities. Growth-phase activation aligns with the institutional-investor expansion timeline.

---

## 9. Stablecoin Expansion

Per the platform's GENIUS Act-compliant settlement architecture, settlement assets are restricted to regulated stablecoins.

| Stablecoin | Status | Phase | Issuer | Regulatory Basis |
|---|---|---|---|---|
| **USDC** | ✓ Genesis | Genesis | Circle | GENIUS Act-compliant |
| **PYUSD** | ✓ Genesis | Genesis | Paxos / PayPal | GENIUS Act-compliant |
| **USDM** | Evaluating | Bootstrap | Mountain Protocol | Bermuda DABA-licensed |
| **GUSD** | Evaluating | Bootstrap | Gemini Trust Company | NYDFS-regulated |
| **FDUSD** | Under evaluation | Growth | First Digital | HKMA + DABA |
| **EURC** | Required for EU expansion | Growth | Circle | MiCA-compliant EUR stablecoin |
| **EURS** | Alternative for EU | Growth | STASIS | MiCA-compliant EUR stablecoin |
| **Singapore SGD-pegged** | Required for MAS market | Maturity | TBD (MAS-licensed issuer) | MAS PS Act framework |
| **Japan JPY-pegged** | Required for FSA market | Maturity | TBD (FSA-licensed issuer) | FSA Payment Services Act |
| **CBDC integration evaluation** | Evaluating | Maturity+ | Federal Reserve / ECB / BoE | Conditional on issuance |

> **Why CBDC integration is "evaluating" with no firm timeline.** Central Bank Digital Currencies are subject to substantial policy uncertainty — US digital dollar timelines have shifted multiple times since the Federal Reserve Bank of Boston's Project Hamilton paper (2020) [23]. Provisioning settlement infrastructure for a not-yet-issued CBDC is premature; tracking the policy environment and being ready to integrate within 6–12 months of a CBDC launch decision is the appropriate posture.

> **Why EUR stablecoin is required (not optional) for EU expansion.** MiCA Article 16 [13] classifies EUR-pegged stablecoins as "asset-referenced tokens" and imposes specific reserve, redemption, and disclosure requirements. EU investors paying in USDC creates currency-conversion friction and may trigger additional MiCA classification questions. Native EURC or EURS settlement is the path of least regulatory friction.

---

## 10. Custody Expansion

| Custody Arrangement | Status | Phase | Use Case |
|---|---|---|---|
| **Empire Stock Transfer (sole)** | ✓ Genesis | Genesis | Single qualified custodian for all ST22 backing |
| **Multi-custodian (parallel)** | — | Maturity | Institutional investors requiring alternate qualified custodian |
| **BNY Mellon partnership** | Evaluating | Maturity | Top-tier institutional custody for largest issuers |
| **State Street partnership** | Evaluating | Maturity | Alternative top-tier custody |
| **Self-custody for institutional investors** | — | Growth (qualified investors only) | Institutions with own qualified custody arrangements |
| **HSM-backed custody attestation** | ✓ Genesis (Ledger Enterprise) | Genesis | Multi-sig keys |

> **Why multi-custodian model is at Maturity rather than earlier.** Empire as sole qualified custodian is the foundation of V11 Position II [24]. Adding a second qualified custodian is operationally and regulatorily significant — it requires bilateral attestation between custodians, dual KYC/KYB pipelines, and a no-action update if the original Position II argument depends on Empire's exclusivity. The benefit (institutional investor optionality) only justifies the cost at Maturity-phase scale where significant institutional capital depends on custodian diversification. Pre-Maturity, the operational simplicity of a single custodian outweighs the diversification benefit.

> **Why self-custody for institutional investors is Growth-phase, not Genesis.** Institutional self-custody requires the investor's own custody arrangement to satisfy Section 17(f) of the Investment Company Act [25] (for funds) or equivalent qualified-custody standards. The platform's role is to verify the investor's custodian satisfies the standard — which requires legal counsel review per investor and an Empire integration to the investor's custodian. Doable, but operationally expensive per investor; only worth offering at Growth-phase when the institutional investor count justifies it.

---

## 11. Trading Venue Format Expansion

| Venue Format | Status | Phase | Regulatory Implication |
|---|---|---|---|
| **CEDEX (non-exchange AMM trading venue)** | ✓ Genesis | Genesis | V11 Position I — non-exchange classification preserved |
| **Limit order book (within CEDEX)** | — | Bootstrap | Same — limit orders alongside CPMM in same venue |
| **RFQ desk (Request for Quote)** | — | Growth | Bilateral institutional trading; not a registered venue |
| **Dark pool evaluation** | — | Maturity | Would require ATS registration if launched |
| **Direct OTC desk** | Evaluating | Maturity | Bilateral block trades for institutional |
| **Cross-platform liquidity bridges** | — | Maturity | Aggregated liquidity from multiple compliant venues |

> **Why CEDEX-as-non-exchange is a strategic choice, not a limitation.** CEDEX is structurally an automated market maker, not an exchange [11]. This classification produces favorable regulatory treatment under V11 Position I but limits some venue features (e.g., dark pools). The platform could evolve toward ATS registration to unlock dark pool capability, but doing so changes the regulatory posture across every existing capability. The ATS evaluation is deliberately Maturity-phase — early ATS registration would surrender V11 Position I's non-exchange classification before institutional dark-pool demand justifies it.

---

## 12. Data Product Expansion

| Data Product | Status | Phase | Description |
|---|---|---|---|
| **IDOS scoring (internal)** | ✓ Genesis | Genesis | Used for issuer prioritization |
| **Wallet behavioral profiling (internal)** | ✓ Genesis | Genesis | Used for investor targeting |
| **Public market data feed (CEDEX trades)** | — | Bootstrap | Real-time CEDEX trade data, freely accessible |
| **Institutional data feed (subscription)** | — | Growth | Premium analytics for institutional investors |
| **Regulatory reporting API** | — | Growth | Issuer-facing API for SEC reporting workflows |
| **Issuer analytics SaaS** | — | Maturity | White-label analytics for issuers (their own holders, secondary trading) |
| **Module-specific data products (M2 RDI, M3 CMDOI)** | — | Bootstrap-Growth | Real Estate Distress Index + Critical Minerals Distress and Opportunity Index commercialized |

> **Why public market data feed is Bootstrap-phase, not Genesis.** A public market data feed is regulatory-meaningful — it brings the platform under data-vendor frameworks (e.g., Reg NMS Rule 603 [26] for equity market data, though Reg NMS does not directly apply to non-exchange venues, the principles inform expectations). Bootstrap-phase launch with documented latency, fairness, and access policies follows the Genesis-phase establishment of CEDEX as a non-exchange AMM trading venue per V11 Position I.

---

## 13. Governance Expansion

Governance expansion is documented in detail in Priority Governance §17. Summary:

| Governance Mechanism | Status | Phase |
|---|---|---|
| **Corporate governance (sole director)** | ✓ Genesis | Genesis |
| **Multi-sig governance (5-of-9 / 3-of-5)** | ✓ Genesis | Genesis |
| **Expanded multi-sig (7-of-13 / 4-of-7)** | — | Growth |
| **GROO governance activation** | — | Growth (2028+) per Priority-Governance |
| **Hybrid governance (corporate + token-weighted advisory)** | — | Maturity |
| **Investor council (institutional advisory)** | — | Maturity |
| **Full GROO delegation** | — | Maturity+ |

> **Why GROO governance activation is firmly Maturity-phase.** Per Priority Governance §17, two prerequisites must hold simultaneously: (a) GROO bonding curve graduation (deterministic linear curve completion → CPMM transition), and (b) minimum 2 years of operational history before delegating governance to token holders. Both conditions naturally land in 2028+. **Activating GROO governance prematurely creates SEC enforcement exposure** — anonymous DAO voting on regulated-securities-platform parameters has been the trigger for SEC enforcement actions (Ooki DAO, Mango Markets) [27]. The 2028+ timing is structural, not arbitrary.

---

## 14. Compliance Framework Expansion

| Framework | Phase | Trigger |
|---|---|---|
| **SEC Cat 1 Model B (US)** | ✓ Genesis | V11 no-action letter [12] |
| **BSA / AML (US)** | ✓ Genesis | 31 U.S.C. §5311 *et seq.* [28] |
| **OFAC / SDN screening (US)** | ✓ Genesis | 31 CFR Parts 501-598 |
| **FIRPTA (US, M2)** | ✓ Genesis (M2-bound) | 26 U.S.C. §897 / §1445 [29] |
| **CFIUS (US, M3)** | ✓ Genesis (M3-bound) | 31 CFR Part 800 [30] |
| **MJDS (US-Canada)** | Bootstrap | TSX expansion |
| **MiCA (EU)** | Growth | Regulation (EU) 2023/1114 [13] |
| **FCA Digital Securities Sandbox (UK)** | Growth | FCA framework [14] |
| **MAS DPT framework (Singapore)** | Maturity | MAS Payment Services Act [15] |
| **FSA FIEA (Japan)** | Maturity | FIEA [16] |
| **ASIC Crypto Asset Sandbox (Australia)** | Maturity | ASIC framework |
| **FINMA DLT Act (Switzerland)** | Maturity | FINMA framework [17] |
| **CFTC Letter 25-39 / 26-05 alignment** | Bootstrap | CFTC rulemaking comment period (Aug 2026 target) |
| **ATS registration evaluation** | Maturity | Conditional on dark pool launch decision |
| **SOC 2 Type II** | Bootstrap | Audit window opens at Genesis launch [31] |
| **ISO 27001** | Growth | Per Whitepaper §13.8.3 |

---

## 15. Product Expansion

| Product | Status | Phase | Description |
|---|---|---|---|
| **Issuer onboarding** | ✓ Genesis | Genesis | Direct issuer signup → ST22 deployment |
| **Secondary trading (CEDEX)** | ✓ Genesis | Genesis | Continuous liquidity for ST22 |
| **GROO bonding curve** | ✓ Genesis | Genesis | Utility token distribution |
| **Primary issuance through CEDEX** | — | Maturity | Direct primary market on the platform (subject to regulatory) |
| **Tokenization-as-a-Service (white-label)** | — | Maturity | Brokerages / issuers white-labeling RWA Tokens infrastructure |
| **Listing services** | — | Growth | Premium listing tier for issuers |
| **IRO tooling (Investor Relations Officer)** | — | Growth | Issuer-facing tooling for shareholder communication |
| **Analytics SaaS for issuers** | — | Maturity | Per-issuer dashboard with M1/M2/M3-specific metrics |
| **Insurance products (institutional)** | — | Maturity+ | Counterparty risk insurance, business interruption coverage for issuers |
| **Lending products (collateralized by ST22)** | — | Maturity+ | ST22-backed lending; subject to extensive regulatory analysis |

> **Why TaaS (tokenization-as-a-service) is at Maturity, not earlier.** White-labeling the RWA Tokens infrastructure for use by other brokerages or issuers is operationally and regulatorily significant — it transforms the platform from a direct-issuer service into a regulated infrastructure provider serving regulated counterparties. This requires (a) institutional service-level agreements, (b) per-customer compliance verification, (c) potentially additional regulatory registrations (e.g., as a service provider to broker-dealers under SEC Rule 17a-5 [32]). The economic opportunity is significant; the regulatory complexity is correspondingly significant. Maturity-phase is the right point for this expansion — when the platform's compliance maturity is established and the institutional counterparty universe is willing to white-label.

---

## 16. Settlement Expansion

| Settlement Capability | Status | Phase |
|---|---|---|
| **Stablecoin settlement on Solana (T+0)** | ✓ Genesis | Genesis |
| **Cross-region settlement parity** | — | Bootstrap | Active-active US East + US West |
| **Cross-border T+0 with regulated foreign stablecoins** | — | Growth | Per-jurisdiction stablecoin matrix (§9) |
| **Same-day fiat off-ramp (US)** | — | Bootstrap | Via licensed banking partner |
| **Same-day fiat off-ramp (international)** | — | Growth | Per-jurisdiction banking partners |
| **Batched settlement (high-frequency)** | — | Growth | For institutional volume |
| **L2 settlement evaluation** | — | Maturity | If Solana congestion drives need; conditional |
| **CBDC integration** | — | Maturity+ | Conditional on CBDC issuance |

---

## 17. Expansion Sequencing & Dependencies

Expansions have dependencies — some require the prior completion of others. The dependency graph:

```
GENESIS (Q3 2026)
├─ M1 Equities
├─ Empire as sole qualified custodian
├─ USDC + PYUSD settlement
├─ US accredited / Reg S / Reg CF investor tiers
└─ V11 no-action letter response

      │
      ▼
BOOTSTRAP (Q4 2026 – Q1 2027)
├─ M2 Real Estate (pilot) [requires: county recorder API integrations]
├─ NASDAQ / AMEX listed (M1) [requires: tier-extension regulatory analysis]
├─ Limit orders (CEDEX v1.5) [requires: order book infrastructure]
├─ TSX / MJDS [requires: CSA pre-engagement]
├─ SOC 2 Type II audit window [requires: Genesis steady-state]
└─ Public market data feed [requires: latency / fairness / access policy]

      │
      ▼
GROWTH (2027–2028)
├─ M3 CORECM (production) [requires: CFIUS pre-screen production-ready]
├─ Cross-chain Phase 1 (Wormhole read bridge) [requires: EVM signature verification]
├─ MiCA (EU) [requires: EU operations entity, EUR stablecoin (EURC/EURS)]
├─ FCA Digital Securities Sandbox (UK) [requires: UK operations entity]
├─ QIB / Rule 144A investor tier [requires: Empire QIB-KYB extension]
├─ Stop / conditional orders (CEDEX v2.0) [requires: limit order book maturity]
├─ Module 4 (Infrastructure Debt) pilot
├─ Expanded multi-sig (7-of-13)
└─ Listing services + IRO tooling

      │
      ▼
MATURITY (2028+)
├─ MAS / FSA / ASIC / FINMA frameworks
├─ Multi-custodian (BNY Mellon / State Street partnerships)
├─ GROO governance activation [requires: bonding curve graduation + 2yr operational history]
├─ ATS registration evaluation [conditional on dark pool decision]
├─ Tokenization-as-a-Service white-label
├─ Cross-chain Phase 3 (full bidirectional)
├─ M5–M8 modules (carbon, treasury, PE secondaries, ILS)
├─ CBDC integration evaluation
└─ Insurance / lending products
```

---

## 18. Strategic Risk Register

Each expansion category carries strategic risks. The dominant risks per phase:

### Genesis Risks (already documented in Scale Items §18)

### Bootstrap Risks (Expansion-Specific)

| Risk | Mitigation |
|---|---|
| M2 pilot regulatory inquiry | NRS 92A.105 conversion documentation; FIRPTA queue audit trail |
| Limit order book bug at launch | A/B traffic shift from market-only; rollback capability |
| TSX MJDS application delay | Parallel pursuit of MJDS + standalone CSA registration as fallback |

### Growth Risks (Expansion-Specific)

| Risk | Mitigation |
|---|---|
| MiCA classification dispute (asset-referenced vs. e-money) | Pre-engagement with relevant national competent authority; classification analysis in legal opinion |
| M3 first CFIUS mitigation order | Selective Control 42 protocol per Priority Governance §12.3 |
| Cross-chain bridge exploit | Read-only architecture limits attack surface; Phase 2/3 deferred until trust-minimized model proven |
| EU operations team capability gap | EU legal counsel + EU compliance officer hired before MiCA application |

### Maturity Risks (Expansion-Specific)

| Risk | Mitigation |
|---|---|
| ATS registration changes V11 Position I classification | Decision deferred until institutional dark-pool demand is provable |
| Multi-custodian operational complexity | Bilateral attestation framework documented before BNY/State Street engagement |
| GROO governance attack vectors | 2-year operational history + bounded parameter ranges + immutable controls |
| TaaS counterparty regulatory exposure | Per-customer compliance verification; service-provider agreements with indemnification |

---

## 19. Annual Expansion Review Process

Once per year (Q2, after Q1 financial close + Q2 strategic offsite), the platform conducts an Expansion Review:

```
ANNUAL EXPANSION REVIEW (Q2 each year)
    │
    ├─ STAGE 1: Market analysis (2 weeks)
    │    ├─ TAM updates per expansion category
    │    ├─ Competitive landscape shifts
    │    └─ Regulatory framework evolution
    │
    ├─ STAGE 2: Prerequisite audit (2 weeks)
    │    ├─ For each candidate expansion:
    │    │    ├─ Regulatory prerequisites status
    │    │    ├─ Technical prerequisites status
    │    │    ├─ Operational prerequisites status
    │    │    └─ Partnership prerequisites status
    │    └─ Identify expansions whose prerequisites are now satisfied
    │
    ├─ STAGE 3: Strategic prioritization (2 weeks)
    │    ├─ Rank by strategic value × prerequisite readiness
    │    ├─ Confirm dependency graph (this document §17)
    │    └─ Allocate engineering / compliance / legal capacity
    │
    ├─ STAGE 4: Approval (1 week)
    │    ├─ Chairman & CTO + Sole-director resolution for major expansions
    │    ├─ Legal Counsel sign-off on regulatory expansions
    │    └─ Update strategic roadmap
    │
    └─ STAGE 5: Documentation
         ├─ Update this wiki page with new expansion targets
         ├─ Update Infrastructure Overview §15 roadmap
         └─ File annual expansion report in document register
```

> **Why annual rather than quarterly.** Most expansion items have 6–18 month lead times (regulatory engagement, partnership negotiation, technical architecture). Quarterly review would generate noise without actionable changes — most quarters, the prerequisite status of any given expansion would not have materially shifted. Annual cadence aligns to strategic-planning cycles. Off-cycle activations are handled by trigger events (§17 dependency graph), not by scheduled reviews.

---

## 20. References

- [1] Christensen, C. M. (1997). *The Innovator's Dilemma.* Harvard Business School Press — empirical patterns of failed expansion when prerequisites are not satisfied.
- [2] Cross-module equivalence test, RWA Tokens repository at `tests/e2e/cross-module-equivalence.ts`.
- [3] U.S. Securities and Exchange Commission enforcement actions against tokenization platforms operating without regulatory clearance (representative cases include LBRY Inc., Ripple Labs, Telegram TON, Block.one, etc.).
- [4] Whitepaper V8 Section 13 — Roadmap. Cross-chain expansion phases; infrastructure scaling; regulatory expansion timeline.
- [5] Executive Order 14017 — *America's Supply Chains.* February 24, 2021.
- [6] Investment Company Act of 1940, §8(b) and Rule 22e-4 — fund liquidity management requirements.
- [7] U.S. Securities and Exchange Commission and Canadian Securities Administrators. *Multijurisdictional Disclosure System (MJDS).* 17 CFR §230.140 *et seq.*
- [8] Nuclear Regulatory Commission. *Source Materials, Special Nuclear Materials, and Byproduct Materials regulations.* 10 CFR Parts 30, 40, 70.
- [9] Tokeny / European Union Blockchain Observatory. *ERC-3643 Token Standard for Regulated Exchanges (T-REX).* Architectural comparison vs. ST22 in project archives — ERC-3643 scores 3/7 vs. ST22's 7/7 on Cat 1 Model B requirements.
- [10] U.S. Securities and Exchange Commission. *Regulation NMS — Order Execution Obligations (Rules 605 and 606).* 17 CFR §242.605, §242.606.
- [11] V11 consolidated no-action letter to SEC Division of Trading and Markets — Position I (CEDEX as non-exchange AMM trading venue).
- [12] U.S. Securities and Exchange Commission and U.S. Commodity Futures Trading Commission. *Joint Release Nos. 33-11412 and 34-105020 — Project Crypto.* March 17, 2026.
- [13] Regulation (EU) 2023/1114 of the European Parliament and of the Council on Markets in Crypto-Assets (MiCA). Full application December 30, 2024.
- [14] UK Financial Conduct Authority. *Digital Securities Sandbox.* https://www.fca.org.uk/firms/innovation/digital-securities-sandbox
- [15] Monetary Authority of Singapore. *Payment Services Act 2019; Digital Payment Token (DPT) framework.*
- [16] Japan Financial Services Agency. *Payment Services Act + Financial Instruments and Exchange Act (FIEA).*
- [17] Swiss FINMA. *Distributed Ledger Technology (DLT) Act, in force February 1, 2021.*
- [18] Hong Kong Securities and Futures Commission. *Virtual Asset Trading Platform regime.*
- [19] Securities Act Rule 501(a), 17 CFR §230.501(a) — accredited investor definition.
- [20] Regulation S, 17 CFR §230.901 *et seq.* — offshore offerings.
- [21] Regulation Crowdfunding, 17 CFR §227.300 *et seq.*
- [22] Securities Act Rule 144A, 17 CFR §230.144A — Qualified Institutional Buyer resale exemption.
- [23] Federal Reserve Bank of Boston and MIT Digital Currency Initiative. *Project Hamilton: A Mission-Oriented Research Effort.* 2020 — initial US CBDC technical exploration.
- [24] V11 consolidated no-action letter — Position II (Empire Stock Transfer as qualified custodian).
- [25] Investment Company Act of 1940, Section 17(f) — qualified custody requirements.
- [26] U.S. Securities and Exchange Commission. *Regulation NMS — Disclosure of Order Execution Information (Rule 605) and Disclosure of Order Routing Information (Rule 606).* 17 CFR §242.605, §242.606.
- [27] U.S. Commodity Futures Trading Commission v. Ooki DAO, Case No. 3:22-cv-05416 (N.D. Cal. 2022); SEC v. Mango Markets DAO governance proposal, 2023.
- [28] Bank Secrecy Act, 31 U.S.C. §5311 *et seq.*
- [29] 26 U.S.C. §897 (FIRPTA); 26 U.S.C. §1445 (withholding); 26 CFR §1.1445.
- [30] 31 CFR Part 800 — CFIUS regulations, §800.302 (covered transactions).
- [31] American Institute of Certified Public Accountants. *SOC 2 Reporting on an Examination of Controls at a Service Organization.* Trust Service Criteria.
- [32] Securities Exchange Act Rule 17a-5, 17 CFR §240.17a-5 — broker-dealer reports of financial condition.

---

## Related Documentation

- [[Scale Items](https://claude.ai/chat/Scale-Items)](Scale-Items) — Component-level scale roadmap (orthogonal to expansion)
- [[Infrastructure Overview](https://claude.ai/chat/Infrastructure-Overview)](Infrastructure-Overview) — §15 Infrastructure Roadmap
- [[Priority Governance](https://claude.ai/chat/Priority-Governance)](Priority-Governance) — Governance expansion details (§17 FAQ on GROO governance)
- [[AI IDOS Module](https://claude.ai/chat/AI-IDOS-Module)](AI-IDOS-Module) — §14 Module-specific extensions architecture
- [[Compliance Integration Guide](https://claude.ai/chat/Compliance-Integration-Guide)](Compliance-Integration-Guide) — Three-module compliance frameworks
- [[Architecture Decisions](https://claude.ai/chat/Architecture-Decisions)](Architecture-Decisions) — Foundational decisions that constrain expansion options
- [[Tokenomics Deep Dive](https://claude.ai/chat/Tokenomics-Deep-Dive)](Tokenomics-Deep-Dive) — GROO bonding curve graduation prerequisite for governance expansion

---

*RWA Tokens Expansion Items · Groovy Company, Inc. · CIK 1499275 · Wyoming · Confidential*