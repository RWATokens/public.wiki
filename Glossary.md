<html><head></head><body><h1>RWA Tokens Glossary</h1>
<p><strong>Authoritative Terminology Reference</strong></p>
<p>Every RWA Tokens-specific term, regulatory framework, technical concept, blockchain primitive, and module-specific overlay used across the documentation suite. This is the canonical glossary — every other document should link here rather than redefine terms.</p>
<blockquote>
<p><strong>Why a single canonical glossary matters.</strong> Inconsistent terminology across documents is the most common cause of compliance defects in tokenized-securities platforms — a "Series M" reference in one document and "Common Class B" in another tells a regulator that the issuer doesn't know what its own securities are. Every term below has exactly one canonical definition and one canonical replacement for any obsolete predecessor [1].</p>
</blockquote>
<p>Tags throughout: <strong>NEW</strong> = introduced in current generation; <strong>UPDATED</strong> = revised in current generation; <strong>MODULE</strong> = module-specific overlay term.</p>
<hr>
<h2>Table of Contents</h2>
<ol>
<li>Platform &amp; Architecture</li>
<li>Token Classes</li>
<li>Security Controls</li>
<li>On-Chain Programs &amp; Accounts</li>
<li>Regulatory Framework</li>
<li>Compliance &amp; Verification</li>
<li><strong>Three-Module Terms (Module 1 / Module 2 / Module 3)</strong></li>
<li>Trading &amp; Liquidity</li>
<li>Oracle Network</li>
<li>Blockchain &amp; Solana</li>
<li>Key Management &amp; Governance</li>
<li>Audit &amp; Formal Verification</li>
<li>People &amp; Entities</li>
<li><strong>Deprecated Terminology</strong></li>
<li>References</li>
</ol>
<hr>
<h2>1. Platform &amp; Architecture</h2>
<p><strong>RWA Tokens</strong> — The institutional-grade real-world asset tokenization platform operated by Groovy Company, Inc. (Wyoming Corporation, CIK 1499275, OTC: GROO; principal office 600 W Peachtree St NW, Suite 1700, Atlanta, GA 30308). Provides compliant tokenization and secondary trading infrastructure across three asset modules — equities (Module 1), real estate (Module 2), and CORECM critical minerals (Module 3) — through a nine-layer technology stack. Platform URL: rwatokens.net. Trading venue: cedex.market.</p>
<p><strong>Nine-Layer Architecture</strong> — RWA Tokens' complete technology stack: Layer 1 (Solana Foundation), Layer 2 (Transfer Hook Security Enforcement — 42 controls), Layer 3 (Global Unified CEDEX Liquidity Pool), Layer 4 (Custom AMM Engine — CPMM), Layer 5 (CEDEX Trading Infrastructure), Layer 6 (Oracle Network), Layer 7 (Protocol Governance), Layer 8 (Wallet Infrastructure), Layer 9 (Predictive AI Module — IDOS).</p>
<p><strong>CEDEX (Compliant Exchange for Digital Securities)</strong> — RWA Tokens' purpose-built <strong>non-exchange AMM trading venue</strong> at cedex.market. Combines centralized order matching efficiency with decentralized Solana settlement. The only venue that preserves all 42 Transfer Hook controls on every trade. CEDEX is <strong>not</strong> an exchange under Exchange Act §3(a)(1) and <strong>not</strong> an Alternative Trading System under Reg ATS — it is protocol-owned constant-product liquidity with no order matching, no market-maker bids, and no broker-dealer intermediation [2][3]. Foundation of Position I in the V11 consolidated no-action letter.</p>
<p><strong>Global Unified CEDEX Liquidity Pool</strong> — Single protocol-owned liquidity reserve shared by all ST22 issuers across all three modules. Seeded by Groovy Security Token (STO) proceeds via Solana Treasury, GROO Staking Pool allocation, the 0.44% permanent fee lock on every trade, investor secondary-sale proceeds, and 2% staking-reward reinvestment. LP tokens burned at initialization — liquidity withdrawal is mathematically impossible. Formally verified by Certora Prover invariant E.3 [4].</p>
<p><strong>Three-Module Architecture</strong> — The platform's organization across three asset modules: <strong>Module 1</strong> (Equities — OTC microcap, NASDAQ, AMEX, TSX, and global exchanges); <strong>Module 2</strong> (Real Estate — Nevada SPE conversion + tokenized CRE/multifamily/SFR); <strong>Module 3</strong> (CORECM — Carbon Ore, Rare Earth, and Critical Minerals — equity in US-domiciled critical minerals supply chain issuers). All three modules execute the identical 42-control runtime; module-specific behavior runs in off-chain overlay services [5]. <strong>NEW</strong></p>
<p><strong>Cross-Module Equivalence</strong> — The hard architectural constraint that all three modules execute the <strong>identical</strong> 42-control set on every transfer. Module-specific compliance behavior (FIRPTA queues, CFIUS pre-screen, USGS classification) is implemented in off-chain overlay services, never in the on-chain Transfer Hook program. Asserted in CI by <code>tests/e2e/cross-module-equivalence.ts</code> [5]. <strong>NEW</strong></p>
<blockquote>
<p><strong>Why cross-module equivalence is non-negotiable.</strong> Putting module-specific behavior in the on-chain program would (1) require redeploying the Transfer Hook for new module types, (2) violate Certora invariant E.4 (hook completeness), and (3) make the V11 no-action letter's runtime-enforcement claim model-dependent. Module 4 (e.g., infrastructure debt) must be addable through new overlays, not new on-chain logic.</p>
</blockquote>
<hr>
<h2>2. Token Classes</h2>
<p><strong>GROO Utility Token</strong> — The platform utility/governance token. <strong>NOT a security</strong>, NOT an STO, NOT backed by shares. Distribution is organic via a deterministic linear bonding curve starting at 0.000001 SOL — no founder allocation, no pre-sale, no treasury reserve. Functions: governance voting (formal activation 2028+), staking rewards (1.50% of CEDEX trading fees), platform feature access tiers. Under SEC Release No. 33-11412, GROO is classified as Category 1 (Digital Commodity) or Category 3 (Digital Tool) — formal counsel determination required [6].</p>
<p><strong>Groovy Security Token (STO)</strong> — Groovy Company, Inc. Common Class B share offering — a $20M Reg D capital raise. Proceeds fund the Solana Treasury, which seeds the Global Unified CEDEX Liquidity Pool. Distinct from GROO and from third-party ST22 Digital Securities. Distinct legal entity, distinct regulatory classification, distinct investor base. <strong>NEW</strong></p>
<p><strong>ST22 Digital Securities</strong> — RWA Tokens' digital security standard built on Solana SPL Token-2022 with Transfer Hook extensions. Each ST22 token represents direct beneficial ownership in Common Class B shares of a third-party issuer, held in irrevocable custody by Empire Stock Transfer (qualified custodian for the ST22 program). Issued under Reg D (US accredited), Reg S (non-US), and Reg CF (US retail crowdfunding). All 42 Transfer Hook controls execute on every transfer. Classified as Category 5 Digital Securities under Release No. 33-11412 [6].</p>
<p><strong>Common Class B Shares</strong> — A class of common stock created by an issuer via Certificate of Designation, filed with the Secretary of State of the issuer's state of incorporation. Common B shares carry full shareholder rights by operation of state law — issuer-designated voting, dividends, and liquidation participation. Deposited with Empire Stock Transfer under irrevocable, perpetual custody. Backing instrument for all third-party ST22 Digital Securities tokens. <strong>UPDATED</strong> (replaced obsolete "Series M" terminology)</p>
<p><strong>Certificate of Designation</strong> — Corporate governance document filed with the Secretary of State of the issuer's state of incorporation (not Wyoming — Wyoming is RWA Tokens' governing law, not the issuer's). Specifies Common Class B shareholder rights. A public document, verifiable by any party.</p>
<p><strong>Three Token Classes — Distinction Required</strong></p>
<blockquote>
<p><strong>Why the distinction matters.</strong> Conflating GROO with the Groovy Security Token (STO) or with ST22 Digital Securities is the <strong>primary internal communication risk</strong>. Each has different legal entity, regulatory framework, distribution mechanism, and investor base. Every external document and internal reference must be precise about which token class is in play.</p>
</blockquote>

Token | Issuer | Regulator | Distribution | Backing
-- | -- | -- | -- | --
GROO Utility Token | Groovy Company, Inc. | CFTC (pending) | Linear bonding curve, organic | None — utility only
Groovy Security Token (STO) | Groovy Company, Inc. | SEC | $20M Reg D (Common Class B) | Common Class B of Groovy Company
ST22 Digital Securities | Per-issuer (third-party) | SEC | Reg D / Reg S / Reg CF | 1:1 Common Class B at Empire


<hr>
<h2>15. References</h2>
<ul>
<li>[1] OWASP Top 10 — A06:2021 Vulnerable and Outdated Components. Single canonical source pattern.</li>
<li>[2] Securities Exchange Act of 1934, §3(a)(1) (definition of "exchange"); 17 CFR §242.300 <em>et seq.</em> (Regulation ATS).</li>
<li>[3] V11 consolidated no-action letter to SEC Division of Trading and Markets, Position I (CEDEX as non-exchange AMM trading venue).</li>
<li>[4] Certora Prover for Solana documentation. https://docs.certora.com/en/latest/docs/solana/index.html — invariants E.1 through E.6.</li>
<li>[5] Cross-module equivalence test, RWA Tokens repository at <code>tests/e2e/cross-module-equivalence.ts</code>.</li>
<li>[6] U.S. Securities and Exchange Commission and U.S. Commodity Futures Trading Commission. <em>Joint Release Nos. 33-11412 and 34-105020 — Project Crypto.</em> March 17, 2026.</li>
<li>[7] SPL Token-2022 Transfer Hook Extension specification. https://spl.solana.com/token-2022/extensions</li>
<li>[8] Securities Act Rule 144, 17 CFR §230.144.</li>
<li>[9] Regulation S, 17 CFR §230.901 <em>et seq.</em>; §903(b)(2) and §903(b)(3) holding-period bifurcation.</li>
<li>[10] Board Resolution No. 2026-BR-003 (Special Meeting, March 31, 2026) — covers REG-42 protocol, termination of former officers, release of outside counsel, and conflict-of-interest disclosure for Patrick Mokros.</li>
<li>[11] U.S. Securities and Exchange Commission. <em>Joint Staff Statement on Tokenized Securities.</em> January 28, 2026.</li>
<li>[12] U.S. Securities and Exchange Commission. <em>Staff Statement on Covered User Interface Providers.</em> File No. 4-894, April 13, 2026.</li>
<li>[13] Wyoming Statutes Title 34, Chapter 29 — Wyoming Digital Asset Statute.</li>
<li>[14] Bank Secrecy Act, 31 U.S.C. §5311 <em>et seq.</em>; 31 CFR §1010.</li>
<li>[15] U.S. Department of the Treasury, Office of Foreign Assets Control. <em>Specially Designated Nationals List.</em> https://www.treasury.gov/ofac/downloads/sdn.xml</li>
<li>[16] 26 U.S.C. §897 (FIRPTA); 26 U.S.C. §1445 (withholding); 26 CFR §1.1445.</li>
<li>[17] Nevada Revised Statutes Chapter 92A — Mergers, Conversions, Exchanges, and Domestications. §92A.105.</li>
<li>[18] U.S. Geological Survey. <em>2022 Final List of Critical Minerals.</em> 87 Fed. Reg. 10381 (Feb. 24, 2022).</li>
<li>[19] 31 CFR Part 800 — Regulations Pertaining to Certain Investments in the United States by Foreign Persons (CFIUS).</li>
<li>[20] Federal Mine Safety and Health Act of 1977, 30 U.S.C. §801 <em>et seq.</em> MSHA Pattern of Violations criteria, 30 CFR Part 104.</li>
<li>[21] Export Administration Regulations, 15 CFR Parts 730–774; International Traffic in Arms Regulations, 22 CFR Parts 120–130.</li>
<li>[22] Trade Expansion Act of 1962, §232 (19 U.S.C. §1862).</li>
<li>[23] Defense Production Act of 1950, Title III (50 U.S.C. §4531 <em>et seq.</em>).</li>
<li>[24] Inflation Reduction Act of 2022 §13401, codified at 26 U.S.C. §45X.</li>
<li>[25] Executive Order 14017 — <em>America's Supply Chains.</em> February 24, 2021.</li>
<li>[26] Jito Labs. <em>Block Engine and MEV protection for Solana.</em> https://jito.wtf</li>
<li>[27] <em>Guiding and Establishing National Innovation for U.S. Stablecoins (GENIUS) Act.</em> H.R. 4766, 118th Cong. (2024).</li>
<li>[28] Solana Ed25519 program documentation. https://docs.solana.com/developing/runtime-facilities/programs#ed25519-program</li>
<li>[29] Solana documentation. <em>Program-Derived Addresses.</em> https://docs.solana.com/developing/programming-model/calling-between-programs#program-derived-addresses</li>
<li>[30] Anthropic, <em>Multi-signature wallet best practices</em> — geographically distributed signers, hardware-backed keys, encrypted cold backups in geographically separate facilities.</li>
</ul>
<hr>
<h2>Related Documentation</h2>
<ul>
<li><a href="https://claude.ai/chat/Compliance-Integration-Guide">Compliance Integration Guide</a> — 42 controls mapped to CFR citations + three-module overlays</li>
<li><a href="https://claude.ai/chat/Smart-Contract-Reference">Smart Contract Reference</a> — Program instructions and full error code registry (6001–6042)</li>
<li><a href="https://claude.ai/chat/Security-Model">Security Model</a> — Threat model, key management, formal verification</li>
<li><a href="https://claude.ai/chat/Network-Configuration">Network Configuration</a> — Program IDs, multi-sig, oracle relay endpoints, module overlay services</li>
<li><a href="https://claude.ai/chat/Competitive-Analysis">Competitive Analysis</a> — Three-module market positioning</li>
<li><a href="https://claude.ai/chat/FAQ-Troubleshooting">FAQ Troubleshooting</a> — Investor / issuer / developer questions with module-specific troubleshooting</li>
</ul>
<hr>
<p><em>RWA Tokens Glossary · Groovy Company, Inc. · CIK 1499275 · Wyoming · Confidential</em></p></body></html># RWA Tokens Glossary

**Authoritative Terminology Reference**

Every RWA Tokens-specific term, regulatory framework, technical concept, blockchain primitive, and module-specific overlay used across the documentation suite. This is the canonical glossary — every other document should link here rather than redefine terms.

> **Why a single canonical glossary matters.** Inconsistent terminology across documents is the most common cause of compliance defects in tokenized-securities platforms — a "Series M" reference in one document and "Common Class B" in another tells a regulator that the issuer doesn't know what its own securities are. Every term below has exactly one canonical definition and one canonical replacement for any obsolete predecessor [1].

Tags throughout: **NEW** = introduced in current generation; **UPDATED** = revised in current generation; **MODULE** = module-specific overlay term.

---

## Table of Contents

1. Platform & Architecture
2. Token Classes
3. Security Controls
4. On-Chain Programs & Accounts
5. Regulatory Framework
6. Compliance & Verification
7. **Three-Module Terms (Module 1 / Module 2 / Module 3)**
8. Trading & Liquidity
9. Oracle Network
10. Blockchain & Solana
11. Key Management & Governance
12. Audit & Formal Verification
13. People & Entities
14. **Deprecated Terminology**
15. References

---

## 1. Platform & Architecture

**RWA Tokens** — The institutional-grade real-world asset tokenization platform operated by Groovy Company, Inc. (Wyoming Corporation, CIK 1499275, OTC: GROO; principal office 600 W Peachtree St NW, Suite 1700, Atlanta, GA 30308). Provides compliant tokenization and secondary trading infrastructure across three asset modules — equities (Module 1), real estate (Module 2), and CORECM critical minerals (Module 3) — through a nine-layer technology stack. Platform URL: rwatokens.net. Trading venue: cedex.market.

**Nine-Layer Architecture** — RWA Tokens' complete technology stack: Layer 1 (Solana Foundation), Layer 2 (Transfer Hook Security Enforcement — 42 controls), Layer 3 (Global Unified CEDEX Liquidity Pool), Layer 4 (Custom AMM Engine — CPMM), Layer 5 (CEDEX Trading Infrastructure), Layer 6 (Oracle Network), Layer 7 (Protocol Governance), Layer 8 (Wallet Infrastructure), Layer 9 (Predictive AI Module — IDOS).

**CEDEX (Compliant Exchange for Digital Securities)** — RWA Tokens' purpose-built **non-exchange AMM trading venue** at cedex.market. Combines centralized order matching efficiency with decentralized Solana settlement. The only venue that preserves all 42 Transfer Hook controls on every trade. CEDEX is **not** an exchange under Exchange Act §3(a)(1) and **not** an Alternative Trading System under Reg ATS — it is protocol-owned constant-product liquidity with no order matching, no market-maker bids, and no broker-dealer intermediation [2][3]. Foundation of Position I in the V11 consolidated no-action letter.

**Global Unified CEDEX Liquidity Pool** — Single protocol-owned liquidity reserve shared by all ST22 issuers across all three modules. Seeded by Groovy Security Token (STO) proceeds via Solana Treasury, GROO Staking Pool allocation, the 0.44% permanent fee lock on every trade, investor secondary-sale proceeds, and 2% staking-reward reinvestment. LP tokens burned at initialization — liquidity withdrawal is mathematically impossible. Formally verified by Certora Prover invariant E.3 [4].

**Three-Module Architecture** — The platform's organization across three asset modules: **Module 1** (Equities — OTC microcap, NASDAQ, AMEX, TSX, and global exchanges); **Module 2** (Real Estate — Nevada SPE conversion + tokenized CRE/multifamily/SFR); **Module 3** (CORECM — Carbon Ore, Rare Earth, and Critical Minerals — equity in US-domiciled critical minerals supply chain issuers). All three modules execute the identical 42-control runtime; module-specific behavior runs in off-chain overlay services [5]. **NEW**

**Cross-Module Equivalence** — The hard architectural constraint that all three modules execute the **identical** 42-control set on every transfer. Module-specific compliance behavior (FIRPTA queues, CFIUS pre-screen, USGS classification) is implemented in off-chain overlay services, never in the on-chain Transfer Hook program. Asserted in CI by `tests/e2e/cross-module-equivalence.ts` [5]. **NEW**

> **Why cross-module equivalence is non-negotiable.** Putting module-specific behavior in the on-chain program would (1) require redeploying the Transfer Hook for new module types, (2) violate Certora invariant E.4 (hook completeness), and (3) make the V11 no-action letter's runtime-enforcement claim model-dependent. Module 4 (e.g., infrastructure debt) must be addable through new overlays, not new on-chain logic.

---

## 2. Token Classes

**GROO Utility Token** — The platform utility/governance token. **NOT a security**, NOT an STO, NOT backed by shares. Distribution is organic via a deterministic linear bonding curve starting at 0.000001 SOL — no founder allocation, no pre-sale, no treasury reserve. Functions: governance voting (formal activation 2028+), staking rewards (1.50% of CEDEX trading fees), platform feature access tiers. Under SEC Release No. 33-11412, GROO is classified as Category 1 (Digital Commodity) or Category 3 (Digital Tool) — formal counsel determination required [6].

**Groovy Security Token (STO)** — Groovy Company, Inc. Common Class B share offering — a $20M Reg D capital raise. Proceeds fund the Solana Treasury, which seeds the Global Unified CEDEX Liquidity Pool. Distinct from GROO and from third-party ST22 Digital Securities. Distinct legal entity, distinct regulatory classification, distinct investor base. **NEW**

**ST22 Digital Securities** — RWA Tokens' digital security standard built on Solana SPL Token-2022 with Transfer Hook extensions. Each ST22 token represents direct beneficial ownership in Common Class B shares of a third-party issuer, held in irrevocable custody by Empire Stock Transfer (qualified custodian for the ST22 program). Issued under Reg D (US accredited), Reg S (non-US), and Reg CF (US retail crowdfunding). All 42 Transfer Hook controls execute on every transfer. Classified as Category 5 Digital Securities under Release No. 33-11412 [6].

**Common Class B Shares** — A class of common stock created by an issuer via Certificate of Designation, filed with the Secretary of State of the issuer's state of incorporation. Common B shares carry full shareholder rights by operation of state law — issuer-designated voting, dividends, and liquidation participation. Deposited with Empire Stock Transfer under irrevocable, perpetual custody. Backing instrument for all third-party ST22 Digital Securities tokens. **UPDATED** (replaced obsolete "Series M" terminology)

**Certificate of Designation** — Corporate governance document filed with the Secretary of State of the issuer's state of incorporation (not Wyoming — Wyoming is RWA Tokens' governing law, not the issuer's). Specifies Common Class B shareholder rights. A public document, verifiable by any party.

**Three Token Classes — Distinction Required**

> **Why the distinction matters.** Conflating GROO with the Groovy Security Token (STO) or with ST22 Digital Securities is the **primary internal communication risk**. Each has different legal entity, regulatory framework, distribution mechanism, and investor base. Every external document and internal reference must be precise about which token class is in play.

| Token | Issuer | Regulator | Distribution | Backing |
|---|---|---|---|---|
| **GROO Utility Token** | Groovy Company, Inc. | CFTC (pending) | Linear bonding curve, organic | None — utility only |
| **Groovy Security Token (STO)** | Groovy Company, Inc. | SEC | $20M Reg D (Common Class B) | Common Class B of Groovy Company |
| **ST22 Digital Securities** | Per-issuer (third-party) | SEC | Reg D / Reg S / Reg CF | 1:1 Common Class B at Empire |

---

## 3. Security Controls

**Transfer Hook** — SPL Token-2022 program extension that intercepts every ST22 token transfer and executes 42 sequential security controls before allowing the transaction to complete. Operates at the Solana validator runtime — cannot be disabled, bypassed, or routed around by any party, including Groovy Company itself. Permanently attached at mint creation. Any control failure causes atomic transaction reversion with a specific error code (6001–6042) [7].

**42 Controls** — The complete Transfer Hook security control set, organized into 10 categories with formal control IDs:

| Category | Control IDs | Count | Function |
|---|---|---|---|
| Custody Verification | CV-01 through CV-06 | 6 | 1:1 backing verification via Empire Ed25519 |
| Investor Verification | IV-07 through IV-14 | 8 | KYC/KYB/AML/accreditation, holding period jurisdiction flag |
| Position Limits | PL-15 through PL-19 | 5 | 4.99% wallet cap, velocity, concentration |
| Circuit Breakers | CB-20 through CB-23 | 4 | Price halt, price impact, oracle failure |
| Holding Period | HP-24 through HP-29 | 6 | Rule 144 / Reg S enforcement, jurisdiction bifurcation |
| Sanctions | SC-30 through SC-34 | 5 | Three-layer OFAC screening |
| Protective Conversion | PC-35 through PC-38 | 4 | Adverse-event automatic conversion to common stock |
| Record Keeping | RK-39 through RK-40 | 2 | Compliance audit trail |
| Governance | GOV-41 | 1 | Governance attestation |
| Regulatory | REG-42 | 1 | Regulatory freeze (Legal Counsel + 3-of-5 + Control 42) |

Total: **42**.

**CV-01 (Custody Balance)** — Verifies on every transfer that circulating ST22 token supply does not exceed Common Class B shares held in Empire custody. Uses Ed25519 attestation from the custody oracle. Zero-tolerance discrepancy threshold. Error 6001 (CustodyDiscrepancy).

**HP-24 (Holding Period Lock)** — Enforces Rule 144 6-month holding period (US accredited investors, Reg D) and Regulation S 6-month (reporting issuer) or 12-month (non-reporting issuer) distribution compliance period (non-US investors) on every transfer attempt. Records purchase timestamp on-chain at token delivery. Rejects with Error 6024 (TokensLocked) until the applicable period elapses. **No administrative override; timer cannot be shortened by governance** [8][9].

**REG-42 (Regulatory Freeze) — also "Control 42"** — Emergency halt of all transfers on a specific mint, wallet cluster, or platform-wide. Authorized by Legal Counsel + 3-of-5 emergency multi-sig. **No timelock — executes immediately**. Used for SEC enforcement actions, court orders, active exploit containment, OFAC emergency designations, and (for Module 3) CFIUS mitigation orders. Every invocation creates a permanent on-chain audit record per RK-39 [10].

**Circuit Breaker** — Automated trading halt triggered by predefined market conditions. **Price halt (CB-20)**: >10% move in 5 minutes → 15-minute cooldown. **Price impact (CB-21)**: >2% single-trade impact vs. TWAP → trade blocked (Error 6021). **Volume halt (CB-22)**: >30% daily sell by single wallet → 24-hour wallet suspension. **Oracle failure (CB-23)**: custody stale >5 slots → all transfers halt.

**Protective Conversion** — Controls PC-35 through PC-38. Automatic conversion of Common Class B shares to common stock upon adverse events: issuer bankruptcy (PC-35), SEC enforcement or criminal indictment (PC-36), loss of platform services (PC-37), title defect or material breach affecting backing integrity (PC-38). Ensures investor equity claim survives issuer distress.

---

## 4. On-Chain Programs & Accounts

**`rwa_transfer_hook`** — Solana program implementing 42 security controls. Invoked via CPI by SPL Token-2022 on every ST22 transfer. Upgrade authority: 5-of-9 multi-sig with 24-hour timelock. Controls cannot be weakened by upgrade. **UPDATED** (program name rebranded from `otcm_transfer_hook`)

**`rwa_amm`** — Solana program implementing the CPMM trading engine. Upgrade authority: 5-of-9 multi-sig with 24-hour timelock.

**`rwa_liquidity_pool`** — Solana program managing the Global Unified CEDEX Liquidity Pool. **Immutable — no upgrade authority**. Withdrawal function does not exist in bytecode.

**`rwa_governance`** — Solana program for on-chain proposal, voting, and execution. Upgrade authority: 3-of-5 multi-sig.

**`rwa_oracle_aggregator`** — Solana program aggregating and validating oracle data from five sources (custody, OFAC, AML, TWAP, EDGAR). Upgrade authority: 5-of-9 multi-sig with 24-hour timelock.

**SecurityConfig** — On-chain account (PDA: `[b"security-config", mint]`) storing all 42 Transfer Hook parameters for a specific ST22 mint. One per mint. Created at mint initialization.

**HoldingPeriodAccount** — On-chain account (PDA: `[b"holding-period", mint, beneficiary]`) recording an individual investor's holding period for a specific ST22 token. Created at token delivery. Contains purchase timestamp, jurisdiction (US/NonUS), holding period duration, and lock status. One per investor-mint pair.

**CustodyOracle** — On-chain account (PDA: `[b"custody-oracle", mint]`) storing Empire Stock Transfer's Ed25519 custody attestation. Updated every Solana block (~400 ms). Contains Common Class B share balance, token supply, attestation slot, signature, and discrepancy flag.

**OFACOracle** — On-chain account (PDA: `[b"ofac-oracle"]`) storing the global OFAC SDN list state. Singleton.

**AMLOracle** — On-chain account (PDA: `[b"aml-oracle", wallet]`) storing per-wallet AML risk score from Chainalysis KYT and TRM Labs.

**GlobalPool** — On-chain account (PDA: `[b"global-pool"]`) storing Global Unified CEDEX Liquidity Pool state. Singleton.

**FeeConfig** — On-chain account (PDA: `[b"fee-config"]`) storing the 5% fee invariant: 200 + 150 + 106 + 44 = 500 bps.

**ExtraAccountMetaList** — Token-2022 standard account specifying additional accounts the Transfer Hook needs to validate transfers. Per ST22 mint.

---

## 5. Regulatory Framework

**Digital Securities** — Financial instruments formatted as crypto assets with ownership recorded on a crypto network, as formally defined by SEC Release No. 33-11412 (March 17, 2026). ST22 tokens satisfy every element of this definition [6].

**SEC Category 1 Model B (Issuer-Sponsored Tokenization)** — The SEC's preferred tokenization architecture per the January 28, 2026 Joint Staff Statement on Tokenized Securities and Release No. 33-11412. Requires: (1) direct issuer authorization through board resolution, (2) integration with the official shareholder register through an SEC-registered transfer agent, (3) SEC-registered transfer agent custody, (4) DLT in official records, (5) compliance enforcement at issuance layer, (6) real-time recordkeeping, (7) no Category 2 counterparty risk. RWA Tokens satisfies all seven [11][12].

**Release No. 33-11412 (Project Crypto)** — SEC-CFTC joint interpretive release (March 17, 2026), 68 pages, establishing the first comprehensive federal token taxonomy with five categories. Effective upon Federal Register publication. Supersedes prior Staff statements on the topics it addresses. Jointly signed by SEC Chair Paul Atkins and CFTC Chair Michael Selig [6].

**Joint Staff Statement on Tokenized Securities** — SEC Staff statement of January 28, 2026 distinguishing Category 1 (issuer-sponsored, DLT in official records) from Category 2 (third-party middleware on public chains with counterparty risk). Foundational regulatory anchor for the platform's architecture [11].

**Reg D (Regulation D)** — SEC private placement exemption framework under 17 CFR §230.500 *et seq.* The platform supports the relevant exemptions per offering rather than committing to a single rule (e.g., 506(b), 506(c)). Used for US accredited investor offerings.

**Reg S (Regulation S)** — Offshore offerings exemption under 17 CFR §230.901 *et seq.* §903(b)(2) imposes a 6-month distribution compliance period for reporting issuers; §903(b)(3) imposes a 12-month period for non-reporting issuers [9].

**Reg CF (Regulation Crowdfunding)** — Crowdfunding exemption under 17 CFR §227. Used for US retail offerings with applicable per-investor and aggregate limits.

**Rule 144** — Resale safe harbor under 17 CFR §230.144. Imposes the 6-month holding period for affiliates of reporting issuers; basis for HP-24 enforcement on Reg D US accredited investor positions [8].

**Rule 506(d) Bad Actor Disqualification** — Disqualification framework for officers, directors, and 20%+ beneficial owners of issuers under 17 CFR §230.506(d). Standard Reg D requirement during issuer onboarding.

**UCC Article 8** — Uniform Commercial Code Article 8 governing investment securities. Each ST22 transfer notification to Empire Stock Transfer constitutes an effective entitlement order under UCC §8-102(a)(8), triggering a Master Securityholder File update.

**Wyoming Digital Asset Statute** — W.S. §34-29-101 *et seq.* Wyoming statutory framework providing additional support for digital asset perfection and recordkeeping. Applies because Wyoming is the platform's governing law jurisdiction [13].

**V11 Consolidated No-Action Letter** — Pending submission to SEC Division of Trading and Markets (`tradingandmarkets@sec.gov`) covering three positions: **Position I** (CEDEX as a non-exchange AMM trading venue, not an ATS or exchange); **Position II** (Empire Stock Transfer as qualified custodian for the ST22 program); **Position III** (liquidity provider status under Exchange Act §3(a)(5) and §15(a)). Probability assessment 7.5–7.7/10 after Galaxy Digital incorporation. **NEW**

---

## 6. Compliance & Verification

**Empire Stock Transfer** — SEC §17A-registered transfer agent. **Sole ST22 program qualified custodian and onboarding authority.** Maintains the authoritative Master Securityholder File for all Common Class B shares backing ST22 tokens. Performs all ST22 onboarding functions: KYC, KYB, AML, OFAC/SDN screening, Wallet Verification. Patrick Mokros (RWA Tokens COO) is the founder of Empire — conflict disclosed via Board Resolution No. 2026-BR-003. Empire is **not** the common stock transfer agent for GROO or PNXP — those are Pacific Stock Transfer and VStock Transfer respectively. **UPDATED**

**KYC (Know Your Customer)** — Identity verification process performed by Empire Stock Transfer for individual ST22 investors. Government-issued photo ID, residential address, liveness check, source of funds. Required before ST22 token delivery.

**KYB (Know Your Business)** — Entity verification process performed by Empire Stock Transfer for corporate, fund, trust, and other non-individual investors. Includes formation documents, UBO (Ultimate Beneficial Owner) identification, signatory authorization, entity accreditation. **NEW**

**AML (Anti-Money Laundering)** — Screening and monitoring program operated by Empire Stock Transfer. Includes risk scoring (Chainalysis KYT + TRM Labs dual-provider), source of funds analysis, transaction monitoring, SAR filing with FinCEN under the Bank Secrecy Act [14].

**OFAC/SDN Screening** — Real-time verification against the U.S. Treasury Office of Foreign Assets Control Specially Designated Nationals list. Three-layer screening on every transfer: (1) exact wallet address match, (2) fuzzy entity name matching, (3) 2-hop graph clustering (catches proxy wallets) [15].

**Wallet Verification** — The process by which Empire Stock Transfer registers and verifies an investor's Solana wallet address in the Master Securityholder File and Transfer Hook whitelist before any ST22 tokens are delivered. Wallet addresses not registered with Empire cannot receive ST22 tokens.

**Master Securityholder File (MSF)** — The authoritative, legally binding record of all Common Class B share ownership maintained by Empire Stock Transfer. Every ST22 Transfer Hook notification to Empire constitutes an effective entitlement order under UCC Article 8.

**1:1 Attestation Oracle** — Empire Stock Transfer's cryptographic custody verification feed, updated approximately every 400 ms (one Solana slot). Confirms that the total circulating supply of ST22 tokens does not exceed the number of Common Class B shares held in custody. Signed Ed25519. CV-01 rejects any transfer that would cause supply to exceed the custodied share count.

**Three-Layer OFAC Screening** — The OFAC compliance architecture: Layer 1 (SC-30) exact wallet match; Layer 2 (SC-31) fuzzy entity name match; Layer 3 (SC-32) 2-hop graph clustering. SDN list refreshes hourly with emergency push capability for priority designations.

---

## 7. Three-Module Terms

### 7.1 Module 1 (Equities)

**Module 1 — Equities** — The platform module covering OTC equity tokenization across US OTC markets (OTCID, Pink Limited, OTCQB, OTCQX), NASDAQ, AMEX, TSX, and global exchanges. Largest near-term addressable segment. **MODULE**

**OTCID** — OTC Markets Group's primary disclosure tier for OTC issuers (formerly named "Pink Current"). Used by HP-25 to flag reporting-issuer status for Reg S holding-period bifurcation. **NEW** (replaces deprecated "Pink Current")

**IDOS (Issuer Distress and Opportunity Score)** — Layer 9 AI module score evaluating issuer fundamentals from EDGAR filings. Used for tokenization readiness assessment and ongoing distress monitoring. **MODULE**

**OTC Tier Feed** — Off-chain overlay service `m1-otc-tier:3010` polling OTC Markets Group's API hourly to maintain accurate per-issuer tier classification. **MODULE**

### 7.2 Module 2 (Real Estate)

**Module 2 — Real Estate** — The platform module covering tokenization of real property assets through Common Class B equity in a US-domiciled SPE corporation (typically Nevada-domiciled post-conversion). **MODULE**

**FIRPTA (Foreign Investment in Real Property Tax Act)** — IRC §897 / §1445 framework imposing 15% withholding on non-US investor distributions from US real property interests. The off-chain `m2-firpta-queue:3013` overlay queues distributions and processes withholding within a 24–48h SLA [16]. **MODULE**

**NRS Chapter 92A** — Nevada Revised Statutes Chapter 92A (Mergers, Conversions, Exchanges, and Domestications). **§92A.105** specifically governs LLC-to-corporation conversion required before ST22 tokenization of a real estate SPE that was originally formed as an LLC. The off-chain `m2-nrs-conversion:3014` engine automates the conversion documentation [17]. **MODULE**

**Nevada SPE** — Special Purpose Entity (corporation) holding the real property as its sole asset. Common Class B shares of the Nevada SPE are deposited at Empire to back ST22 tokens. **MODULE**

**Title Insurance Bridge** — Off-chain overlay service `m2-title-bridge:3015` detecting title policy claims and recorded lis pendens (notices of pending lawsuit) on the underlying real property. Triggers PC-38 (Protective Conversion — title defect) when integrity of backing is at risk. **MODULE**

### 7.3 Module 3 (CORECM)

**Module 3 — CORECM** — The platform module covering equity tokenization for issuers in the strategic minerals supply chain. **CORECM = Carbon Ore + Rare Earth + Critical Minerals**. Greenfield segment with no comparable competitor [18]. **MODULE**

**USGS Critical Minerals List** — The 50-mineral list published by the U.S. Geological Survey at 87 Fed. Reg. 10381 (Feb. 24, 2022). Used by `m3-usgs-classify:3017` to map issuer SIC/NAICS codes to mineral categories. Determines applicable export controls and IRA §13401 tax-credit eligibility [18]. **MODULE**

**CFIUS (Committee on Foreign Investment in the United States)** — Inter-agency committee under 31 CFR Part 800 reviewing certain foreign investments for national security risk. **5% UBO threshold** (not the 25% FinCEN baseline) is the relevant trigger for Module 3. The off-chain `m3-cfius-prescreen:3016` overlay maintains a foreign-government-backing graph that flags wallet clusters whose cumulative UBO would trigger CFIUS jurisdiction [19]. **MODULE**

**Selective Control 42** — Module 3 extension of REG-42 allowing a CFIUS mitigation order to freeze only the flagged wallet cluster while non-flagged wallets continue trading. Platform-wide freeze is reserved for actual platform-wide events. **MODULE**

**MSHA (Mine Safety and Health Administration)** — Federal agency administering the Federal Mine Safety and Health Act of 1977 (30 U.S.C. §801 *et seq.*). **Pattern of Violations (POV)** under 30 CFR Part 104 — issuers in POV status are flagged by the off-chain `m3-msha-monitor:3018` overlay; flagged issuers' IDOS scores drop, triggering investor disclosure obligations [20]. **MODULE**

**EAR (Export Administration Regulations)** — 15 CFR Parts 730–774 governing dual-use export controls. **ITAR (International Traffic in Arms Regulations)** — 22 CFR Parts 120–130 governing defense article exports. The `m3-ear-prescreen:3019` overlay screens distribution flows for potential deemed exports tied to ECCN-classified rare-earth processing technology [21]. **MODULE**

**Section 232** — Trade Expansion Act of 1962 §232 (19 U.S.C. §1862). Authorizes import restrictions on national-security grounds. Applicable to certain Module 3 issuers' supply chains [22]. **MODULE**

**Defense Production Act Title III (DPA Title III)** — 50 U.S.C. §4531 *et seq.* Authorizes domestic production prioritization for national defense. Module 3 issuers receiving DPA Title III awards are flagged for IDOS scoring [23]. **MODULE**

**IRA §13401** — Inflation Reduction Act of 2022 §13401, codified at 26 U.S.C. §45X. Advanced Manufacturing Production Credit for critical minerals. Module 3 issuers eligible under §45X may have favorable IDOS adjustments [24]. **MODULE**

**EO 14017** — Executive Order 14017, *America's Supply Chains* (Feb. 24, 2021). Foundational executive policy underpinning Module 3's regulatory framework [25]. **MODULE**

---

## 8. Trading & Liquidity

**TWAP (Time-Weighted Average Price)** — Price calculated as the average across a 30-minute on-chain observation window. Used as the reference for circuit breaker calculations (CB-20, CB-21). 3σ outlier rejection prevents single-block manipulation. Minimum 60 observations required (immutable parameter).

**CPMM (Constant Product Market Maker)** — AMM math: `x · y = k`. The 5% fee is applied before the invariant calculation, which causes `k` to grow with every trade — the Global Pool mathematically deepens with every transaction. Floor rounding favors the pool (loss-of-precision rounding goes to the pool, not to the trader).

**Basis Points (bps)** — 1/100th of a percentage point. 100 bps = 1%. 499 bps = 4.99%. Used throughout for fee configuration, wallet limits, and price-impact thresholds.

**LP (Liquidity Provider) Token** — Token representing a share of a liquidity pool. In RWA Tokens, LP tokens are **burned at Global Pool initialization** — supply permanently zero. No LP holder exists. No withdrawal function exists.

**Fee Distribution** — 5.00% total (500 bps) per CEDEX trade: 2.00% issuer treasury (200 bps), 1.50% GROO staking pool (150 bps), 1.06% protocol operations (106 bps), 0.44% Global Pool — permanently locked (44 bps). Hard invariant: `200 + 150 + 106 + 44 = 500`.

**Jito Block Engine** — Solana MEV protection infrastructure. CEDEX submits transactions to the Jito relayer for private inclusion — transactions are not visible in the public mempool until block inclusion. Prevents front-running and sandwich attacks [26].

**GENIUS Act** — *Guiding and Establishing National Innovation for U.S. Stablecoins Act*, H.R. 4766 (118th Cong.). Federal regulatory framework for payment stablecoins. RWA Tokens uses GENIUS Act-compliant stablecoins (USDC, PYUSD) for all ST22 settlement [27]. **NEW**

**USDC** — Circle Internet Financial's payment stablecoin. Mainnet mint `EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v`. NYDFS BitLicense. GENIUS Act-compliant.

**PYUSD** — PayPal/Paxos Trust's payment stablecoin. Mainnet mint `2b1kV6DkPAnxd5ixfnxCpjxmKwqjjaYmCZfHsFu24GXo`. NYDFS-supervised. GENIUS Act-compliant.

**Solana Treasury** — Groovy Company's on-chain SOL/stablecoin treasury. Receives Groovy Security Token (STO) proceeds and seeds the Global Unified CEDEX Liquidity Pool.

---

## 9. Oracle Network

**Ed25519** — NIST-standardized digital signature algorithm (EdDSA on Curve25519). Used by Empire Stock Transfer to sign custody attestation payloads. Verified natively by Solana's Ed25519 precompile (~120 CU per check) [28]. Replay prevention via slot + timestamp in signed payload.

**Oracle Staleness** — Duration since the last oracle update. Each oracle has a defined staleness threshold beyond which its data is considered unreliable: Custody ≤1 slot (~400 ms); OFAC 24h cache / 48h halt; AML 6h cache; TWAP 5 minutes; EDGAR 36h.

**Byzantine Fault Tolerance (BFT)** — System property of operating correctly even when some nodes provide incorrect data. The oracle network requires 2-of-3 consensus for discrepancy resolution (primary Empire, backup RWA Tokens node, quarterly audit).

**Chainalysis KYT** — Know Your Transaction. Blockchain analytics platform for AML compliance. Integrated in IV-11/IV-12 for real-time risk scoring. Industry standard with widest entity coverage.

**TRM Labs** — Machine learning risk scoring for cryptocurrency transactions. 200+ behavioral features. Co-integrated with Chainalysis KYT as dual-provider AML to reduce single-provider blind spots.

**Pyth Network** — Pull-based high-frequency price oracle on Solana. First-party data publishers (institutional market makers). Provides SOL/USD and ST22/SOL price data for TWAP. Sub-second update cadence.

**Oracle Relay Service Endpoints** — Internal services translating external data sources into on-chain oracle updates: `custody-relay:3001`, `ofac-indexer:3002`, `aml-bridge:3003`, `twap-consumer:3004`, `edgar-pipeline:3005`. Module-specific overlays add `firpta-queue:3006` (M2) and `cfius-prescreen:3007` (M3). **UPDATED**

---

## 10. Blockchain & Solana

**Solana** — Layer 1 blockchain. Proof of History (PoH) + Tower BFT consensus. ~400 ms block time. ~65,000 TPS theoretical. ~$0.00025 average transaction cost. Home chain for all RWA Tokens programs and ST22 tokens.

**SPL Token-2022** — Solana's token standard with extensions, including Transfer Hook. The mint program ID `TokenzQdBNbLqP5VEhdkAS6EPFLC1PHnBqCXEpPxuEb`. Distinct from the legacy SPL Token program (`TokenkegQfeZyiNwAJbNbGKPFXCWuBvf9Ss623VQ5DA`) which does not support hooks. The Token-2022 vs Token distinction is the architectural foundation of why Raydium/Orca/Jupiter cannot trade ST22 [7].

**Transfer Hook Extension** — SPL Token-2022 mint extension that attaches a callback program to a mint. The Solana validator invokes the callback on every transfer. Cannot be disabled without burning the mint. Cannot be bypassed because every transfer path through Token-2022 invokes it [7].

**PDA (Program-Derived Address)** — Deterministic address derived from seeds + program ID. Used for all RWA Tokens stateful accounts. Cryptographically unique — there can never be a second `[b"global-pool"]` address [29].

**CPI (Cross-Program Invocation)** — Solana mechanism for one program to call another. SPL Token-2022 invokes `rwa_transfer_hook` via CPI on every ST22 transfer.

**Compute Units (CU)** — Solana's metering unit for program execution. The 42-control execution budget is ~150,000 CU per transfer; Ed25519 verification is ~120 CU.

**Slot** — Solana's smallest unit of time, ~400 ms. Used as the timestamp basis for oracle freshness, holding period calculation, and TWAP windowing.

---

## 11. Key Management & Governance

**5-of-9 Multi-Sig (Upgrade Authority)** — Multi-signature wallet authorizing program upgrades for `rwa_transfer_hook`, `rwa_amm`, and `rwa_oracle_aggregator`. Geographically distributed (minimum 5 jurisdictions). Hardware-backed (Ledger Enterprise HSM). 24-hour timelock on all actions [30].

**3-of-5 Multi-Sig (Parameter Authority)** — Multi-signature wallet for parameter adjustments within governance ranges and emergency actions. 48-hour timelock for parameters. **No timelock for REG-42 (Control 42)** which requires Legal Counsel co-authorization.

**Timelock** — Mandatory waiting period between authorization and execution. Parameter changes: 48 hours. Program upgrades: 24 hours. Emergency freeze (Control 42): none — immediate. Timelocked actions can be cancelled by 2-of-5 during the window.

**Ledger Enterprise** — Institutional-grade HSM platform for key management. All multi-sig signers use Ledger Enterprise HSMs with encrypted cold backups in geographically separate safe deposit facilities.

**Governance Proposal** — On-chain proposal for protocol changes. Three types: **ParameterAdjustment** (3-of-5, 48h timelock), **ProgramUpgrade** (5-of-9, 24h timelock + 66.67% supermajority + Certora re-verification + audit attestation), **EmergencyAction** (3-of-5 + Legal Counsel for REG-42, immediate).

---

## 12. Audit & Formal Verification

**Certora Prover** — Symbolic execution and formal verification tool for smart contracts. Verifies mathematical properties hold under ALL possible execution conditions — not just tested scenarios. Six invariants verified for RWA Tokens [4].

**Certora Invariant E.1** — No unauthorized minting: supply cannot increase without verified Empire custody deposit and Ed25519 signature.

**Certora Invariant E.2** — Custody ratio: every executed transfer has verified 1:1 backing at the moment of execution.

**Certora Invariant E.3** — Pool non-extractability: no instruction in any RWA Tokens program can reduce Global Pool balance. Withdrawal is mathematically impossible.

**Certora Invariant E.4** — Hook completeness: every transfer on a hook-enabled mint triggers the Transfer Hook. Rejection causes atomic revert.

**Certora Invariant E.5** — Fee accuracy: actual fee is within 1 lamport of expected (5% of input amount). Rounding floors (favors pool).

**Certora Invariant E.6** — Circuit breaker correctness: breaker activates if and only if the threshold is exceeded. No false positives or false negatives.

**Quantstamp** — Smart contract security audit firm. Engaged for Transfer Hook and Oracle Aggregator programs.

**Halborn** — Penetration testing and security assessment firm. Engaged for Transfer Hook and Governance programs.

**OtterSec** — Smart contract audit firm. Engaged for AMM program.

---

## 13. People & Entities

**Frank Yglesias** — Chairman & CTO, Groovy Company, Inc. **Sole director.** Technical authority over smart contract architecture and security decisions. Also serves as CEO & Chairman of Pineapple Express Cannabis Company (PNXP). Contact: frank@rwatokens.net. **UPDATED**

**Patrick Mokros** — COO, Groovy Company, Inc. Founder of Empire Stock Transfer. Dual role disclosed as conflict of interest via Board Resolution No. 2026-BR-003 (March 31, 2026). Empire serves as the sole ST22 program qualified custodian and onboarding authority — the conflict is material and disclosed. **UPDATED**

**Jhony Navarro** — Engineering (CTO-level). Not a director. Responsible for platform engineering execution. **NEW**

**Legal Counsel** — Legal advisory role for RWA Tokens. Authorizes REG-42 regulatory freeze. Reviews all regulatory filings and SEC engagement. Specific counsel identification is not published in platform documentation. **UPDATED**

**Groovy Company, Inc.** — Wyoming Corporation, CIK 1499275, OTC: GROO. Principal office: 600 W Peachtree St NW, Suite 1700, Atlanta, GA 30308. **No dba effective May 1, 2026** — the company is "Groovy Company, Inc." only. **UPDATED**

**Pineapple Express Cannabis Company (PNXP)** — Frank Yglesias's other public company (CEO & Chairman). Holds 51% of Groovy Company. Common stock transfer agent: VStock Transfer (Westwood, NJ).

**Empire Stock Transfer** — Independent SEC §17A-registered transfer agent. **Sole ST22 program qualified custodian and onboarding authority.** Patrick Mokros founder. **NOT** the common stock TA for GROO or PNXP. Operates since 2006; serves 530+ companies across 5 continents.

**Pacific Stock Transfer** — Common stock transfer agent for GROO (Groovy Company). Las Vegas, NV. **NOT** affiliated with Empire. **NEW**

**VStock Transfer** — Common stock transfer agent for PNXP (Pineapple Express). Westwood, NJ. **NOT** affiliated with Empire. **NEW**

> **Why three transfer agents matter.** Empire is the ST22 program custodian — it holds the Common Class B shares that back ST22 tokens. Pacific is the GROO common stock TA. VStock is the PNXP common stock TA. Confusing these creates compliance defects: e.g., a GROO common stock transfer is *not* an Empire matter, and an ST22 onboarding is *not* a Pacific matter. Each TA has distinct authority and distinct regulatory scope.

---

## 14. Deprecated Terminology

The following terms are obsolete and **must never appear in any current document**. They are listed here for historical reference and to prevent accidental reuse. Use the correct replacement in all output.

| Deprecated Term | Correct Replacement | Reason |
|---|---|---|
| **OTCM Protocol** (platform name) | RWA Tokens | Platform rebrand effective May 1, 2026 |
| **OTCM** (abbreviation, standalone) | *(do not use)* | Retired in all external documents |
| **OTCM Protocol Inc.** (as platform entity) | Groovy Company, Inc. | OTCM Protocol Inc. (Florida Corp.) is a separate entity under evaluation; never substitute for Groovy Company in platform documents |
| **dba "OTCM Protocol"** | Groovy Company, Inc. only | dba cancelled effective May 1, 2026 |
| **OTCM Security Token** | Groovy Security Token (STO) | Terminology corrected |
| **Series M / Preferred Series M** | Common Class B | SEC Crypto Task Force March 2026 directive |
| **Howey Shield** | *(removed entirely)* | Framework obsolete; Cat 1 Model B embraces Howey, does not avoid it |
| **Security Meme Token (SMT)** | ST22 Digital Securities (issuers) or GROO Utility Token (GROO) | Terminology fully replaced |
| **Pink Current** | OTCID | OTC Markets Group renamed the tier (2025) |
| **otcm.io** (domain) | rwatokens.net (platform) / cedex.market (trading venue) | Domain obsolete |
| **wiki.otcm.io** | wiki.rwatokens.net | Domain obsolete |
| **portal.otcm.io** | portal.rwatokens.net | Domain obsolete |
| **cedex.otcm.io** | cedex.market | URL obsolete |
| **otcm.vip** | cedex.market | URL obsolete |
| **frank@otcm.io / frank@otcmeme.com** | frank@rwatokens.net | Contact updated |
| **support@otcm.io** | support@rwatokens.net | Contact updated |
| **issuers@otcm.io** | issuers@rwatokens.net | Contact updated |
| **developers@otcm.io** | developers@rwatokens.net | Contact updated |
| **compliance@otcm.io** | compliance@rwatokens.net | Contact updated |
| **security@otcm.io** | security@rwatokens.net | Contact updated |
| **otcm_transfer_hook** (program name) | rwa_transfer_hook | Program crate rebranded |
| **otcm_amm / otcm_liquidity_pool / otcm_governance / otcm_oracle_aggregator** | rwa_* (rebranded) | Program crates rebranded |
| **@otcm-protocol/sdk** | @rwa-tokens/sdk | NPM package rebranded |
| **OtcmClient** | RwaTokensClient | SDK class rebranded |
| **OTCM_*** environment variables | RWA_* | Env var rebranded |
| **Berj Abajian** (as CEO/team) | *(remove all references)* | Terminated for Cause as CEO/Director effective May 1, 2026 |
| **John Morgan** (as VP Issuer Services / team) | *(remove all references)* | No longer on team |
| **Jeff Turner / JDT Legal / CLO** | Legal Counsel | Outside counsel released; attribution retired |
| **VestingConfig** (account name) | HoldingPeriodAccount | Account schema replaced |
| **VestingLocked** (Error 6024 name) | TokensLocked (Error 6024) | Error code retained, name corrected |
| **Per-issuer bonding curve / FLP** | Global Unified CEDEX Liquidity Pool | Architecture changed |
| **Five-layer architecture** | Nine-layer architecture | Layers 6–9 added |
| **Whitepaper V6 / V7** | Current whitepaper version | Prior versions superseded |
| **Rule 506(c)** or any 506(c) qualifier | Reg D | Do not append qualifiers to the exemption reference |
| **"Empire as just a transfer agent"** | Empire Stock Transfer — qualified custodian AND sole ST22 onboarding authority | Empire's role is broader than transfer agent alone |
| **"illiquid OTC microcap"** | Capability-led infrastructure framing | No distress narratives |
| **"trapped shareholders"** | Capability-led infrastructure framing | No broken-market narratives |
| **"abandoned by traditional finance"** | Capability-led infrastructure framing | No pity narratives |
| **New Jersey / Georgia / any non-Wyoming state** (as governing law) | Wyoming | Always Wyoming for governing law |
| **12 Daniel Rd East, Fairfield, NJ 07004** (as principal office) | 600 W Peachtree St NW, Suite 1700, Atlanta, GA 30308 | Address updated |
| **"OTCM's own STO/PPM"** in issuer-facing docs | *(remove)* | Issuer-facing documents are platform infrastructure, not Groovy Company corporate governance |

---

## 15. References

- [1] OWASP Top 10 — A06:2021 Vulnerable and Outdated Components. Single canonical source pattern.
- [2] Securities Exchange Act of 1934, §3(a)(1) (definition of "exchange"); 17 CFR §242.300 *et seq.* (Regulation ATS).
- [3] V11 consolidated no-action letter to SEC Division of Trading and Markets, Position I (CEDEX as non-exchange AMM trading venue).
- [4] Certora Prover for Solana documentation. https://docs.certora.com/en/latest/docs/solana/index.html — invariants E.1 through E.6.
- [5] Cross-module equivalence test, RWA Tokens repository at `tests/e2e/cross-module-equivalence.ts`.
- [6] U.S. Securities and Exchange Commission and U.S. Commodity Futures Trading Commission. *Joint Release Nos. 33-11412 and 34-105020 — Project Crypto.* March 17, 2026.
- [7] SPL Token-2022 Transfer Hook Extension specification. https://spl.solana.com/token-2022/extensions
- [8] Securities Act Rule 144, 17 CFR §230.144.
- [9] Regulation S, 17 CFR §230.901 *et seq.*; §903(b)(2) and §903(b)(3) holding-period bifurcation.
- [10] Board Resolution No. 2026-BR-003 (Special Meeting, March 31, 2026) — covers REG-42 protocol, termination of former officers, release of outside counsel, and conflict-of-interest disclosure for Patrick Mokros.
- [11] U.S. Securities and Exchange Commission. *Joint Staff Statement on Tokenized Securities.* January 28, 2026.
- [12] U.S. Securities and Exchange Commission. *Staff Statement on Covered User Interface Providers.* File No. 4-894, April 13, 2026.
- [13] Wyoming Statutes Title 34, Chapter 29 — Wyoming Digital Asset Statute.
- [14] Bank Secrecy Act, 31 U.S.C. §5311 *et seq.*; 31 CFR §1010.
- [15] U.S. Department of the Treasury, Office of Foreign Assets Control. *Specially Designated Nationals List.* https://www.treasury.gov/ofac/downloads/sdn.xml
- [16] 26 U.S.C. §897 (FIRPTA); 26 U.S.C. §1445 (withholding); 26 CFR §1.1445.
- [17] Nevada Revised Statutes Chapter 92A — Mergers, Conversions, Exchanges, and Domestications. §92A.105.
- [18] U.S. Geological Survey. *2022 Final List of Critical Minerals.* 87 Fed. Reg. 10381 (Feb. 24, 2022).
- [19] 31 CFR Part 800 — Regulations Pertaining to Certain Investments in the United States by Foreign Persons (CFIUS).
- [20] Federal Mine Safety and Health Act of 1977, 30 U.S.C. §801 *et seq.* MSHA Pattern of Violations criteria, 30 CFR Part 104.
- [21] Export Administration Regulations, 15 CFR Parts 730–774; International Traffic in Arms Regulations, 22 CFR Parts 120–130.
- [22] Trade Expansion Act of 1962, §232 (19 U.S.C. §1862).
- [23] Defense Production Act of 1950, Title III (50 U.S.C. §4531 *et seq.*).
- [24] Inflation Reduction Act of 2022 §13401, codified at 26 U.S.C. §45X.
- [25] Executive Order 14017 — *America's Supply Chains.* February 24, 2021.
- [26] Jito Labs. *Block Engine and MEV protection for Solana.* https://jito.wtf
- [27] *Guiding and Establishing National Innovation for U.S. Stablecoins (GENIUS) Act.* H.R. 4766, 118th Cong. (2024).
- [28] Solana Ed25519 program documentation. https://docs.solana.com/developing/runtime-facilities/programs#ed25519-program
- [29] Solana documentation. *Program-Derived Addresses.* https://docs.solana.com/developing/programming-model/calling-between-programs#program-derived-addresses
- [30] Anthropic, *Multi-signature wallet best practices* — geographically distributed signers, hardware-backed keys, encrypted cold backups in geographically separate facilities.

---

## Related Documentation

- [[Compliance Integration Guide](https://claude.ai/chat/Compliance-Integration-Guide)](Compliance-Integration-Guide) — 42 controls mapped to CFR citations + three-module overlays
- [[Smart Contract Reference](https://claude.ai/chat/Smart-Contract-Reference)](Smart-Contract-Reference) — Program instructions and full error code registry (6001–6042)
- [[Security Model](https://claude.ai/chat/Security-Model)](Security-Model) — Threat model, key management, formal verification
- [[Network Configuration](https://claude.ai/chat/Network-Configuration)](Network-Configuration) — Program IDs, multi-sig, oracle relay endpoints, module overlay services
- [[Competitive Analysis](https://claude.ai/chat/Competitive-Analysis)](Competitive-Analysis) — Three-module market positioning
- [[FAQ Troubleshooting](https://claude.ai/chat/FAQ-Troubleshooting)](FAQ-Troubleshooting) — Investor / issuer / developer questions with module-specific troubleshooting

---

*RWA Tokens Glossary · Groovy Company, Inc. · CIK 1499275 · Wyoming · Confidential*