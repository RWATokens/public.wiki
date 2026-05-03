<html><head></head><body><h1>RWA Tokens Issuer Onboarding Technical Guide</h1>
<p><strong>Three-Module Tokenization · 9 Stages · Board Resolution to CEDEX Trading</strong></p>
<blockquote>
<p><strong>Brand transition note.</strong> Releases up to and including V8.0.0 (March 2026) shipped under the predecessor brand "OTCM Protocol." The "OTCM Protocol" dba was cancelled May 1, 2026; corporate identity is now Groovy Company, Inc. (Wyoming domicile, Atlanta GA principal office). The platform brand is RWA Tokens. CEDEX, ST22, and GROO remain valid product / instrument names.</p>
</blockquote>
<p>Complete technical guide for issuers tokenizing real-world assets across three asset-class modules through the RWA Tokens platform: <strong>Module 1 (ST22 Digital Securities — equity)</strong>, <strong>Module 2 (Real Estate Tokens)</strong>, and <strong>Module 3 (CORECM Tokens — mineral / hydrocarbon revenue interests)</strong>. Covers corporate prerequisites, Empire Stock Transfer custody, on-chain token creation, offering mechanics, and secondary market activation. Module-specific guidance is embedded in every stage.</p>
<hr>
<h2>Table of Contents</h2>
<ol>
<li>Overview</li>
<li>Prerequisites (Per Module)</li>
<li>Stage 1 — Application</li>
<li>Stage 2 — Due Diligence</li>
<li>Stage 3 — Legal Documentation</li>
<li>Stage 4 — Empire Custody Agreement</li>
<li>Stage 5 — Backing Instrument Deposit</li>
<li>Stage 6 — Reg D / Reg S Filing</li>
<li>Stage 7 — Token Minting (Module-Aware)</li>
<li>Stage 8 — CEDEX Listing</li>
<li>Stage 9 — Live Trading</li>
<li>Post-Launch Operations</li>
<li>Costs and Timeline</li>
<li>Technical Requirements for Issuer Counsel</li>
<li>Frequently Asked Questions</li>
</ol>
<hr>
<h2>1. Overview</h2>
<h3>What Happens</h3>
<p>An issuer authorizes a backing instrument appropriate to their asset class, deposits it with Empire Stock Transfer under irrevocable custody, and Groovy Company, Inc. mints a 1:1 module-specific token on Solana via SPL Token-2022 with the <code>rwa_transfer_hook</code> extension permanently attached. Tokens trade 24/7 on CEDEX (cedex.market) with all 42 baseline Transfer Hook security controls plus module-conditional checks enforced on every transfer.</p>
<h3>The Three Tokenization Modules</h3>
<p>The RWA Tokens platform is organized into three asset-class <strong>tokenization modules</strong>. Each module is a discrete product line with its own backing instrument, reference price source, oracle infrastructure, and compliance posture. An issuer selects one module per mint at Stage 1 (Application). The selection is encoded as the <code>Module</code> discriminator on <code>SecurityConfig</code> at mint initialization and is mathematically immutable for the life of the token (Certora invariant E.7). All three modules share the same five-program Solana backbone (<code>rwa_transfer_hook</code>, <code>rwa_amm</code>, <code>rwa_liquidity_pool</code>, <code>rwa_governance</code>, <code>rwa_oracle_aggregator</code>); module-specific behavior is dispatched off the discriminator. A multi-asset issuer (e.g., an operating company that also owns commercial real estate and holds mineral leases) deploys multiple mints — one per asset class.</p>
<h3>Module 1 — ST22 Digital Securities (Equity Tokenization)</h3>
<p><strong>What it tokenizes.</strong> Common equity of an OTC Microcap company or foreign-exchange-listed issuer.</p>
<p><strong>Typical issuer.</strong> A US OTC-listed company (OTCQB / OTCID / Expert Market tier), or a foreign-exchange-listed issuer tokenizing for US accredited distribution under Reg D. Concrete examples: an OTCQB-tier industrial company with $30M float seeking liquidity without uplisting to NASDAQ; a London AIM-listed mining company tokenizing its US allocation; a profitable but private-market-only operating company seeking accredited capital.</p>
<p><strong>What the token represents to the holder.</strong> 1:1 beneficial ownership of one Common Class B share, held in irrevocable Empire custody. Common B sits alongside the issuer's existing Common A as a separate share class with its own voting / dividend / liquidation terms specified in the issuer's Certificate of Designation.</p>
<p><strong>Distinctive compliance posture.</strong></p>
<ul>
<li><strong>Reference price: Pyth TWAP.</strong> Equity has continuous secondary-market price discovery, so a market-derived 30-minute TWAP is the natural reference for circuit breakers and price-impact controls.</li>
<li><strong>Module-specific oracle:</strong> <code>CommonBAuthAccount</code> — encodes the issuer's board-approved Common B share authorization, including authorized share count and validity window (typically 1 year per board resolution).</li>
<li><strong>Module-conditional check: Error 6043</strong> (<code>CommonBAuthInactive</code>). When authorization expires or moves to PendingRenewal, <strong>new issuance halts</strong>; secondary trading is unaffected. Renewal: issuer board passes a renewal resolution; Empire-relay anchors via <code>update_common_b_auth</code>.</li>
<li><strong>Layer 9 IDOS scoring</strong> uses the issuer's EDGAR feed (10-K, 10-Q, 8-K) for distress / opportunity signals; SEC reporting lapses or enforcement actions can trigger Control 37.</li>
</ul>
<p><strong>What this module does not do.</strong></p>
<ul>
<li>Not for tokenizing real estate held in a property entity → use Module 2.</li>
<li>Not for tokenizing revenue streams from mineral / hydrocarbon production → use Module 3.</li>
<li>Does not accommodate special-event distributions (rental income, property-sale proceeds, production-revenue waterfalls). The only on-chain economic flow back to the issuer is the 2% secondary-trading fee revenue.</li>
</ul>
<h3>Module 2 — Real Estate Tokens</h3>
<p><strong>What it tokenizes.</strong> A specific commercial real estate asset — multi-family, industrial, office, or retail — held in a Nevada Corporation.</p>
<p><strong>Typical issuer.</strong> A real estate operator who owns a specific commercial property and wants to fractionalize ownership. Concrete examples: a 200-unit multi-family in Atlanta with $25M NAV; a 50,000 sqft industrial warehouse in Phoenix; a Class B office building in Charlotte; a 75,000 sqft retail center in Dallas. <strong>The property must be held in a Nevada Corporation.</strong> If currently held in an LLC (the most common case), conversion to Nevada Corp is a 2–4 week prerequisite executed by issuer counsel before share deposit (Stage 5).</p>
<p><strong>What the token represents to the holder.</strong> 1:1 beneficial ownership of one Common Class B share in the property-holding Nevada Corporation. Each token is a fractional interest in the property's NAV, with cash distributions for rental income and capital events (property-sale proceeds) flowing through the property-corp's Certificate of Designation.</p>
<p><strong>Distinctive compliance posture.</strong></p>
<ul>
<li><strong>Reference price: independent appraiser NAV</strong> (cadence-based). Real estate does not have continuous secondary-market price discovery, so the reference is anchored to the most recent USPAP-compliant appraisal from a state-licensed appraiser.</li>
<li><strong>Module-specific oracle:</strong> <code>AppraisalOracle</code> — anchors appraisal reports including attested NAV, appraiser pubkey (Ed25519), document hash, cadence (Quarterly / SemiAnnual / Annual), and <code>next_reappraisal_at</code> timestamp.</li>
<li><strong>Module-conditional check: Error 6044</strong> (<code>AppraisalStaleWarning</code>). When <code>next_reappraisal_at &lt; current_time</code>, the warning fires. <strong>Warn-only by default</strong>; the operator may configure halt-on-stale in the Cert of Designation. Renewal: independent appraiser performs reappraisal per cadence, Ed25519-signs the attestation, appraisal-relay anchors via <code>update_property_appraisal</code>.</li>
<li><strong>Distinctive: special-event distributions.</strong> Net rental income (typically quarterly), property-sale proceeds (one-time), and capital-event distributions are paid off-chain via Empire-mediated USDC distribution per Cert of Designation, separate from the 2% secondary-trading fee revenue.</li>
</ul>
<p><strong>What this module does not do.</strong></p>
<ul>
<li>Not for residential property held by an individual — commercial real estate only.</li>
<li>One mint per property. A portfolio is multiple mints, not one mint covering multiple properties.</li>
<li>Does not generate the appraisal — the platform anchors the attestation; the valuation must come from a state-licensed independent appraiser, USPAP-compliant.</li>
<li>Does not bypass lender consent — encumbered properties may require mortgagee consent before tokenization.</li>
</ul>
<h3>Module 3 — CORECM Tokens (Carbon Ore, Rare Earth, and Critical Minerals)</h3>
<p><strong>What it tokenizes.</strong> A revenue interest in a producing or developable <strong>basin-asset</strong> within the US strategic minerals supply chain — including hydrocarbons (oil, gas), rare earth elements (REE), critical minerals on the USGS Critical Minerals List (lithium, cobalt, nickel, manganese, etc.), and DOE-eligible carbon-ore REE recovery operations.</p>
<p><strong>Typical issuer.</strong> An operator with working interest in producing wells or active / developable mining concessions; or a royalty holder seeking to monetize a future revenue stream. Concrete examples: a 1,000-acre Permian basin working interest with 2.5M BOE proved reserves; a North Carolina lithium claim with USGS-listed deposit; a DOE-funded West Virginia carbon-ore REE recovery operation; a Bakken oil &amp; gas operator with an existing JOA structure across multiple working-interest partners.</p>
<p><strong>What the token represents to the holder.</strong> A revenue interest entitled to a pro-rata share of a designated layer in the JOA (Joint Operating Agreement) waterfall distribution — typically the WorkingInterest or TokenHolders layer. <strong>Token holders do not hold deed to the underlying mineral rights.</strong> They are recipients of a designated waterfall layer, with periodic distributions denominated in USDC.</p>
<p><strong>Distinctive compliance posture.</strong></p>
<ul>
<li><strong>Reference price: SPE-PRMS reserve engineer attestation.</strong> Mineral interests do not have market-quoted secondary prices; they are valued by reserves × commodity-price benchmark. The Society of Petroleum Engineers' Petroleum Resources Management System (SPE-PRMS) is the canonical reserve attestation framework.</li>
<li><strong>Module-specific oracles</strong> (three): <code>ReserveOracle</code> (engineer-signed quarterly SPE-PRMS attestation) + <code>WaterfallAccount</code> (operator-signed JOA-encoded distribution layers, up to 8 layers, must total exactly 10000 bps) + <code>ProductionReport</code> (operator-signed periodic production reports, idempotent per <code>report_id</code>).</li>
<li><strong>Module-conditional check: Error 6045</strong> (<code>ReserveAttestationStale</code>). When <code>quarters_since_attestation &gt; 2</code>, <strong>all transfers halt</strong>. There is no warn-only mode and no operator override. This is a hard protocol-enforced gate — engineers are not optional.</li>
<li><strong>Distribution architecture.</strong> Operator submits Ed25519-signed production report → <code>production-report-bridge</code> ingests → CPI to <code>rwa_amm::distribute_module3</code> → USDC distributed pro-rata per <code>WaterfallAccount</code> layers. Distribution is idempotent per <code>report_id</code> (Error 7014 prevents double-distribution on duplicate submissions).</li>
<li><strong>Distinctive disclosure framework.</strong> The platform recognizes the USGS Critical Minerals List, DOE Critical Materials Strategy, Section 232 of the Trade Expansion Act, Defense Production Act Title III, IRA critical-minerals provisions, EO 14017 (resilient supply chains), and the Energy Act of 2020 as canonical regulatory references for M3 issuers.</li>
</ul>
<p><strong>What this module does not do.</strong></p>
<ul>
<li>Does not transfer ownership of the underlying mineral / hydrocarbon rights — token holders receive revenue waterfall entitlement, not deed.</li>
<li>Does not tokenize physical commodity inventory (gold bars, silver coins, copper ingots) — those are not basin-asset / production-revenue structures.</li>
<li>Does not accommodate operator-defined waterfalls that don't sum to exactly 10000 bps (Error 7013 prevents misconfigured waterfalls at deployment).</li>
<li>Does not relax the freshness gate — Error 6045 is a hard halt with no operator-configurable warn-only mode (unlike Module 2's Error 6044).</li>
</ul>
<h3>Three Modules at a Glance</h3>

  | Module 1 (ST22) | Module 2 (Real Estate) | Module 3 (CORECM)
-- | -- | -- | --
What is tokenized | Equity of an operating company | A specific commercial property | Revenue interest in a basin-asset
Issuer Type | OTC microcap company / foreign exchange | Commercial real estate operator (property-holding corporation) | Operator of mineral rights, oil & gas working interests, or royalty assignments
Backing Instrument | Issuer Common Class B shares | Common Class B in property-holding Nevada corporation | Royalty assignment units OR operator Common B (per JOA structure)
Token = Holder receives | 1:1 beneficial Common B ownership | 1:1 beneficial ownership of property-corp Common B | Revenue waterfall layer entitlement (NOT deed)
Reference Price Source | Pyth TWAP | Independent appraiser NAV (cadence-based) | SPE-PRMS reserve engineer attestation
Module-Specific Oracle PDA(s) | CommonBAuthAccount | AppraisalOracle | ReserveOracle + ProductionReport + WaterfallAccount
Module-Conditional Error | 6043 — halts new issuance only | 6044 — warn-only by default | 6045 — hard halt, no override
Distribution Mechanism | Pro-rata via fee allocation (issuer 2% of trading volume) | Pro-rata via fee allocation + off-chain special-event distributions (rental net income, property-sale proceeds) | JOA waterfall via distribute_module3 (operator-signed production reports trigger pro-rata USDC distribution)
Counsel Specialization | Corporate / securities law | Real estate + corporate law (REIT considerations) | Oil & gas / mineral rights + JOA agreements + securities law
Token Symbol Convention | <TICKER>-ST22 | <PROPERTY-ID>-RE | <OPERATOR>-<SERIES>-CRM
Module Discriminator (SecurityConfig.module) | Module::ST22 (= 0) | Module::RealEstate (= 1) | Module::CORECM (= 2)
Typical end-to-end timeline | 8–12 weeks | 14–20 weeks (incl. LLC→Corp + initial appraisal) | 18–26 weeks (incl. SPE-PRMS attestation + JOA encoding)


<hr>
<h2>15. Frequently Asked Questions</h2>
<h3>Corporate</h3>
<p><strong>Q: Does tokenization change our corporate structure?</strong></p>
<p>A: For Module 1, no — tokenization creates a new share class (Common B) alongside existing shares. Your existing Common A shareholders, board structure, and corporate governance are unchanged. For Module 2, if the property is held in an LLC, conversion to a Nevada Corporation is required, which is a discrete legal step performed by your counsel before share deposit. For Module 3, the operator entity structure is unchanged; what changes is the registration of royalty assignments or the issuance of operator Common B for tokenization.</p>
<p><strong>Q: Can we control how many tokens are created?</strong></p>
<p>A: Token supply is always exactly 1:1 with the deposited backing instrument. If you deposit 10,000,000 shares (M1 or M2) or register 1,000,000 royalty units (M3), exactly that many tokens are created. You control the supply by controlling the deposit.</p>
<p><strong>Q: What happens if we want to stop?</strong></p>
<p>A: The backing instrument is in irrevocable custody. You cannot withdraw it. However, protective conversion triggers (Controls 35–38, plus M2-specific 39 and M3-specific 40) can convert the backing instrument back to underlying shares / interests under defined conditions (bankruptcy, enforcement action, loss of Empire, etc.). This is a feature protecting investors, not a limitation — it ensures token-holder rights survive issuer distress.</p>
<h3>Financial</h3>
<p><strong>Q: What does the issuer earn from secondary trading?</strong></p>
<p>A: 2% of every CEDEX trade (out of the 5% total fee) flows automatically to the issuer's treasury wallet in USDC. On $1M daily volume, the issuer earns $20,000/day in passive fee revenue. This applies uniformly across all three modules.</p>
<p><strong>Q: M2 — How are rental income distributions handled?</strong></p>
<p>A: Net rental income distributions are made off-chain by the issuer to token holders via Empire-mediated USDC distribution per the Certificate of Designation. This is separate from the 2% secondary-market fee revenue (which is automatic and on-chain).</p>
<p><strong>Q: M3 — How does the JOA waterfall work on-chain?</strong></p>
<p>A: When the operator submits an Ed25519-signed production report to the production-report-bridge, the bridge CPIs into <code>rwa_amm::distribute_module3</code>. The instruction reads the <code>WaterfallAccount</code> config (encoded JOA layers summing to 10000 bps) and distributes USDC pro-rata to each layer's recipients. Token holders receive their layer's allocation pro-rata to their token holdings. Distributions are idempotent per <code>report_id</code> (Error 7014 prevents double-distribution).</p>
<p><strong>Q: Who pays the 5% fee?</strong></p>
<p>A: Traders pay the fee — it is deducted from each CEDEX trade. Issuers do not pay the 5% fee. Issuers pay only the one-time minting fee and (M2/M3) ongoing reappraisal / reserve attestation costs.</p>
<p><strong>Q: Do we need a market maker?</strong></p>
<p>A: No. The Global Unified CEDEX Liquidity Pool serves all issuers across all three modules simultaneously. Protocol-owned. LP burned. No market maker required, no market maker fees, no risk of market maker withdrawal.</p>
<h3>Regulatory</h3>
<p><strong>Q: Is this an STO?</strong></p>
<p>A: Tokens across all three modules are Digital Securities under SEC Release No. 33-11412 (Category 5). Offerings are conducted under Reg D (US accredited) and Reg S (non-US) exemptions. All investors must be accredited (US) or non-US persons verified by Empire Stock Transfer with appropriate per-module eligibility.</p>
<p><strong>Q: Who handles investor verification?</strong></p>
<p>A: Empire Stock Transfer is the sole investor onboarding authority across all three modules. Empire handles KYC (individuals), KYB (entities), AML (Chainalysis KYT + TRM Labs), OFAC/SDN screening, and wallet verification. Per-module wallet eligibility is verified at first transaction in each module — wallets verified for one module are not automatically eligible for another.</p>
<p><strong>Q: M1 — What if our SEC reporting lapses?</strong></p>
<p>A: Transfer Hook Control 37 monitors issuer eligibility via the EDGAR oracle. If SEC registration lapses or an enforcement action is detected, transfers may be halted for the affected mint until the condition is resolved. M2 and M3 operate independently of SEC reporting status (their reference oracle is appraisal / reserve attestation, not EDGAR).</p>
<p><strong>Q: M2 — What happens if our appraiser becomes unavailable?</strong></p>
<p>A: An alternate appraiser must be registered via 3-of-5 multi-sig governance proposal before the next reappraisal cycle. Until alternate registration, the AppraisalOracle remains current with the last appraisal; if the next reappraisal date passes, Error 6044 triggers (warn-only by default; halt if so configured).</p>
<p><strong>Q: M3 — What happens if our reserve engineer becomes unavailable?</strong></p>
<p>A: Critical. An alternate SPE-PRMS engineer must be registered via 3-of-5 multi-sig governance before the <code>quarters_since_attestation</code> counter exceeds 2. If the counter reaches 3 before alternate registration, Error 6045 triggers and ALL transfers halt — no override exists. Onboarding includes explicit planning for engineer continuity.</p>
<h3>Technical</h3>
<p><strong>Q: Do we need blockchain developers?</strong></p>
<p>A: No. The platform handles all blockchain infrastructure. The issuer's technical involvement is zero — you provide corporate authorization and the backing instrument; the platform provides the technology.</p>
<p><strong>Q: Can someone copy our token on another platform?</strong></p>
<p>A: Not on CEDEX. Token creation across all three modules requires Empire Stock Transfer KYC/KYB verification AND a custody deposit AND module-specific oracle initialization. Copycat deployment is structurally impossible because token creation requires on-chain issuer verification. On external platforms, anyone can create a token with any name — this is why CEDEX is the only official venue.</p>
<p><strong>Q: What is the holding period?</strong></p>
<p>A: US accredited investors (Reg D): 6 months under Rule 144. Non-US investors (Reg S): 12 months. Enforced on-chain by Transfer Hook Control 24 — uniform across all three modules. No early unlock. No exceptions. The timer starts at token delivery and is recorded in the investor's HoldingPeriodAccount PDA.</p>
<p><strong>Q: What is the difference between baseline controls and module-conditional checks?</strong></p>
<p>A: The 42 baseline Transfer Hook controls run on every transfer across all three modules (custody verification, sanctions screening, position limits, holding period, etc.). On top of those, three module-conditional checks run only for the relevant module: Error 6043 (M1 Common B authorization), Error 6044 (M2 appraisal staleness), Error 6045 (M3 reserve attestation freshness). The module-conditional check is selected by the <code>module</code> discriminator on <code>SecurityConfig</code>.</p>
<hr>
<h2>Related Documentation</h2>
<ul>
<li><a href="https://claude.ai/chat/Smart-Contract-Reference">Smart Contract Reference V10</a> — Technical details of token minting and Transfer Hook initialization</li>
<li><a href="https://claude.ai/chat/SDK-Reference">SDK Reference V10</a> — Module-aware client interface for issuer-side integrations</li>
<li><a href="https://claude.ai/chat/CEDEX-API-Reference">CEDEX API Reference V10</a> — Trading API for institutional integrations</li>
<li><a href="https://claude.ai/chat/Security-Model">Security Model V10</a> — Threat model and investor protection architecture</li>
<li><a href="https://claude.ai/chat/Architecture-Decisions">Architecture Decision Records V10</a> — Including ADR-011 (Three-Module Architecture)</li>
<li><a href="https://claude.ai/chat/Deployment-Guide">Deployment Guide V10</a> — Module-aware mint initialization (issuer-side reference)</li>
<li><a href="https://claude.ai/chat/Whitepaper-V10">Whitepaper V10 Section 1</a> — Platform overview and three-module token lifecycle</li>
<li><a href="https://claude.ai/chat/Whitepaper-V10">Whitepaper V10 Section 10</a> — Regulatory compliance architecture</li>
<li><a href="https://claude.ai/chat/Whitepaper-V10">Whitepaper V10 Sections 13–15</a> — Module 1 / 2 / 3 deep dives</li>
</ul>
<hr>
<p><em>RWA Tokens Issuer Onboarding Technical Guide · V10.0 · May 2026 · Groovy Company, Inc.</em></p>
<p><em>Contact: Issuer Services · issuers@rwatokens.net</em></p></body></html># RWA Tokens Issuer Onboarding Technical Guide

**Three-Module Tokenization · 9 Stages · Board Resolution to CEDEX Trading**

> **Brand transition note.** Releases up to and including V8.0.0 (March 2026) shipped under the predecessor brand "OTCM Protocol." The "OTCM Protocol" dba was cancelled May 1, 2026; corporate identity is now Groovy Company, Inc. (Wyoming domicile, Atlanta GA principal office). The platform brand is RWA Tokens. CEDEX, ST22, and GROO remain valid product / instrument names.

Complete technical guide for issuers tokenizing real-world assets across three asset-class modules through the RWA Tokens platform: **Module 1 (ST22 Digital Securities — equity)**, **Module 2 (Real Estate Tokens)**, and **Module 3 (CORECM Tokens — mineral / hydrocarbon revenue interests)**. Covers corporate prerequisites, Empire Stock Transfer custody, on-chain token creation, offering mechanics, and secondary market activation. Module-specific guidance is embedded in every stage.

---

## Table of Contents

1. Overview
2. Prerequisites (Per Module)
3. Stage 1 — Application
4. Stage 2 — Due Diligence
5. Stage 3 — Legal Documentation
6. Stage 4 — Empire Custody Agreement
7. Stage 5 — Backing Instrument Deposit
8. Stage 6 — Reg D / Reg S Filing
9. Stage 7 — Token Minting (Module-Aware)
10. Stage 8 — CEDEX Listing
11. Stage 9 — Live Trading
12. Post-Launch Operations
13. Costs and Timeline
14. Technical Requirements for Issuer Counsel
15. Frequently Asked Questions

---

## 1. Overview

### What Happens

An issuer authorizes a backing instrument appropriate to their asset class, deposits it with Empire Stock Transfer under irrevocable custody, and Groovy Company, Inc. mints a 1:1 module-specific token on Solana via SPL Token-2022 with the `rwa_transfer_hook` extension permanently attached. Tokens trade 24/7 on CEDEX (cedex.market) with all 42 baseline Transfer Hook security controls plus module-conditional checks enforced on every transfer.

### The Three Tokenization Modules

The RWA Tokens platform is organized into three asset-class **tokenization modules**. Each module is a discrete product line with its own backing instrument, reference price source, oracle infrastructure, and compliance posture. An issuer selects one module per mint at Stage 1 (Application). The selection is encoded as the `Module` discriminator on `SecurityConfig` at mint initialization and is mathematically immutable for the life of the token (Certora invariant E.7). All three modules share the same five-program Solana backbone (`rwa_transfer_hook`, `rwa_amm`, `rwa_liquidity_pool`, `rwa_governance`, `rwa_oracle_aggregator`); module-specific behavior is dispatched off the discriminator. A multi-asset issuer (e.g., an operating company that also owns commercial real estate and holds mineral leases) deploys multiple mints — one per asset class.

### Module 1 — ST22 Digital Securities (Equity Tokenization)

**What it tokenizes.** Common equity of an OTC Microcap company or foreign-exchange-listed issuer.

**Typical issuer.** A US OTC-listed company (OTCQB / OTCID / Expert Market tier), or a foreign-exchange-listed issuer tokenizing for US accredited distribution under Reg D. Concrete examples: an OTCQB-tier industrial company with $30M float seeking liquidity without uplisting to NASDAQ; a London AIM-listed mining company tokenizing its US allocation; a profitable but private-market-only operating company seeking accredited capital.

**What the token represents to the holder.** 1:1 beneficial ownership of one Common Class B share, held in irrevocable Empire custody. Common B sits alongside the issuer's existing Common A as a separate share class with its own voting / dividend / liquidation terms specified in the issuer's Certificate of Designation.

**Distinctive compliance posture.**
- **Reference price: Pyth TWAP.** Equity has continuous secondary-market price discovery, so a market-derived 30-minute TWAP is the natural reference for circuit breakers and price-impact controls.
- **Module-specific oracle:** `CommonBAuthAccount` — encodes the issuer's board-approved Common B share authorization, including authorized share count and validity window (typically 1 year per board resolution).
- **Module-conditional check: Error 6043** (`CommonBAuthInactive`). When authorization expires or moves to PendingRenewal, **new issuance halts**; secondary trading is unaffected. Renewal: issuer board passes a renewal resolution; Empire-relay anchors via `update_common_b_auth`.
- **Layer 9 IDOS scoring** uses the issuer's EDGAR feed (10-K, 10-Q, 8-K) for distress / opportunity signals; SEC reporting lapses or enforcement actions can trigger Control 37.

**What this module does not do.**
- Not for tokenizing real estate held in a property entity → use Module 2.
- Not for tokenizing revenue streams from mineral / hydrocarbon production → use Module 3.
- Does not accommodate special-event distributions (rental income, property-sale proceeds, production-revenue waterfalls). The only on-chain economic flow back to the issuer is the 2% secondary-trading fee revenue.

### Module 2 — Real Estate Tokens

**What it tokenizes.** A specific commercial real estate asset — multi-family, industrial, office, or retail — held in a Nevada Corporation.

**Typical issuer.** A real estate operator who owns a specific commercial property and wants to fractionalize ownership. Concrete examples: a 200-unit multi-family in Atlanta with $25M NAV; a 50,000 sqft industrial warehouse in Phoenix; a Class B office building in Charlotte; a 75,000 sqft retail center in Dallas. **The property must be held in a Nevada Corporation.** If currently held in an LLC (the most common case), conversion to Nevada Corp is a 2–4 week prerequisite executed by issuer counsel before share deposit (Stage 5).

**What the token represents to the holder.** 1:1 beneficial ownership of one Common Class B share in the property-holding Nevada Corporation. Each token is a fractional interest in the property's NAV, with cash distributions for rental income and capital events (property-sale proceeds) flowing through the property-corp's Certificate of Designation.

**Distinctive compliance posture.**
- **Reference price: independent appraiser NAV** (cadence-based). Real estate does not have continuous secondary-market price discovery, so the reference is anchored to the most recent USPAP-compliant appraisal from a state-licensed appraiser.
- **Module-specific oracle:** `AppraisalOracle` — anchors appraisal reports including attested NAV, appraiser pubkey (Ed25519), document hash, cadence (Quarterly / SemiAnnual / Annual), and `next_reappraisal_at` timestamp.
- **Module-conditional check: Error 6044** (`AppraisalStaleWarning`). When `next_reappraisal_at < current_time`, the warning fires. **Warn-only by default**; the operator may configure halt-on-stale in the Cert of Designation. Renewal: independent appraiser performs reappraisal per cadence, Ed25519-signs the attestation, appraisal-relay anchors via `update_property_appraisal`.
- **Distinctive: special-event distributions.** Net rental income (typically quarterly), property-sale proceeds (one-time), and capital-event distributions are paid off-chain via Empire-mediated USDC distribution per Cert of Designation, separate from the 2% secondary-trading fee revenue.

**What this module does not do.**
- Not for residential property held by an individual — commercial real estate only.
- One mint per property. A portfolio is multiple mints, not one mint covering multiple properties.
- Does not generate the appraisal — the platform anchors the attestation; the valuation must come from a state-licensed independent appraiser, USPAP-compliant.
- Does not bypass lender consent — encumbered properties may require mortgagee consent before tokenization.

### Module 3 — CORECM Tokens (Carbon Ore, Rare Earth, and Critical Minerals)

**What it tokenizes.** A revenue interest in a producing or developable **basin-asset** within the US strategic minerals supply chain — including hydrocarbons (oil, gas), rare earth elements (REE), critical minerals on the USGS Critical Minerals List (lithium, cobalt, nickel, manganese, etc.), and DOE-eligible carbon-ore REE recovery operations.

**Typical issuer.** An operator with working interest in producing wells or active / developable mining concessions; or a royalty holder seeking to monetize a future revenue stream. Concrete examples: a 1,000-acre Permian basin working interest with 2.5M BOE proved reserves; a North Carolina lithium claim with USGS-listed deposit; a DOE-funded West Virginia carbon-ore REE recovery operation; a Bakken oil & gas operator with an existing JOA structure across multiple working-interest partners.

**What the token represents to the holder.** A revenue interest entitled to a pro-rata share of a designated layer in the JOA (Joint Operating Agreement) waterfall distribution — typically the WorkingInterest or TokenHolders layer. **Token holders do not hold deed to the underlying mineral rights.** They are recipients of a designated waterfall layer, with periodic distributions denominated in USDC.

**Distinctive compliance posture.**
- **Reference price: SPE-PRMS reserve engineer attestation.** Mineral interests do not have market-quoted secondary prices; they are valued by reserves × commodity-price benchmark. The Society of Petroleum Engineers' Petroleum Resources Management System (SPE-PRMS) is the canonical reserve attestation framework.
- **Module-specific oracles** (three): `ReserveOracle` (engineer-signed quarterly SPE-PRMS attestation) + `WaterfallAccount` (operator-signed JOA-encoded distribution layers, up to 8 layers, must total exactly 10000 bps) + `ProductionReport` (operator-signed periodic production reports, idempotent per `report_id`).
- **Module-conditional check: Error 6045** (`ReserveAttestationStale`). When `quarters_since_attestation > 2`, **all transfers halt**. There is no warn-only mode and no operator override. This is a hard protocol-enforced gate — engineers are not optional.
- **Distribution architecture.** Operator submits Ed25519-signed production report → `production-report-bridge` ingests → CPI to `rwa_amm::distribute_module3` → USDC distributed pro-rata per `WaterfallAccount` layers. Distribution is idempotent per `report_id` (Error 7014 prevents double-distribution on duplicate submissions).
- **Distinctive disclosure framework.** The platform recognizes the USGS Critical Minerals List, DOE Critical Materials Strategy, Section 232 of the Trade Expansion Act, Defense Production Act Title III, IRA critical-minerals provisions, EO 14017 (resilient supply chains), and the Energy Act of 2020 as canonical regulatory references for M3 issuers.

**What this module does not do.**
- Does not transfer ownership of the underlying mineral / hydrocarbon rights — token holders receive revenue waterfall entitlement, not deed.
- Does not tokenize physical commodity inventory (gold bars, silver coins, copper ingots) — those are not basin-asset / production-revenue structures.
- Does not accommodate operator-defined waterfalls that don't sum to exactly 10000 bps (Error 7013 prevents misconfigured waterfalls at deployment).
- Does not relax the freshness gate — Error 6045 is a hard halt with no operator-configurable warn-only mode (unlike Module 2's Error 6044).

### Three Modules at a Glance

| | **Module 1 (ST22)** | **Module 2 (Real Estate)** | **Module 3 (CORECM)** |
|---|---|---|---|
| **What is tokenized** | Equity of an operating company | A specific commercial property | Revenue interest in a basin-asset |
| **Issuer Type** | OTC microcap company / foreign exchange | Commercial real estate operator (property-holding corporation) | Operator of mineral rights, oil & gas working interests, or royalty assignments |
| **Backing Instrument** | Issuer Common Class B shares | Common Class B in property-holding Nevada corporation | Royalty assignment units OR operator Common B (per JOA structure) |
| **Token = Holder receives** | 1:1 beneficial Common B ownership | 1:1 beneficial ownership of property-corp Common B | Revenue waterfall layer entitlement (NOT deed) |
| **Reference Price Source** | Pyth TWAP | Independent appraiser NAV (cadence-based) | SPE-PRMS reserve engineer attestation |
| **Module-Specific Oracle PDA(s)** | `CommonBAuthAccount` | `AppraisalOracle` | `ReserveOracle` + `ProductionReport` + `WaterfallAccount` |
| **Module-Conditional Error** | 6043 — halts new issuance only | 6044 — warn-only by default | 6045 — hard halt, no override |
| **Distribution Mechanism** | Pro-rata via fee allocation (issuer 2% of trading volume) | Pro-rata via fee allocation + off-chain special-event distributions (rental net income, property-sale proceeds) | JOA waterfall via `distribute_module3` (operator-signed production reports trigger pro-rata USDC distribution) |
| **Counsel Specialization** | Corporate / securities law | Real estate + corporate law (REIT considerations) | Oil & gas / mineral rights + JOA agreements + securities law |
| **Token Symbol Convention** | `<TICKER>-ST22` | `<PROPERTY-ID>-RE` | `<OPERATOR>-<SERIES>-CRM` |
| **Module Discriminator** (`SecurityConfig.module`) | `Module::ST22` (= 0) | `Module::RealEstate` (= 1) | `Module::CORECM` (= 2) |
| **Typical end-to-end timeline** | 8–12 weeks | 14–20 weeks (incl. LLC→Corp + initial appraisal) | 18–26 weeks (incl. SPE-PRMS attestation + JOA encoding) |

### Choosing the Right Module

The decision tree below resolves to one of the three modules. Edge cases — multi-asset issuers, portfolio fractionalization, ambiguous asset types — should be discussed with the platform during Stage 1 (Application).

```
Q1: What is the primary asset being tokenized?
   ├── Equity in an operating company             → Q2
   ├── A specific commercial real property        → Q3
   └── A revenue interest in mineral / hydrocarbon production
                                                   → Q4

Q2 (Equity path):
   ├── Operating company tokenizing its own equity → MODULE 1 (ST22)
   └── Edge case: holding company / SPV / fund    → discuss with platform

Q3 (Real estate path):
   ├── Property held in a Nevada Corporation       → MODULE 2 (Real Estate)
   ├── Property held in an LLC                     → Convert to Nevada Corp,
   │                                                  then MODULE 2
   ├── Owner-occupied residential                  → NOT ELIGIBLE
   └── Multi-property portfolio                    → One MODULE 2 mint per property
                                                     (multiple mints; not one mint
                                                     covering many)

Q4 (Revenue interest path):
   ├── Producing / developable basin-asset
   │     (oil & gas, REE, USGS critical minerals,
   │      DOE carbon ore REE recovery)              → MODULE 3 (CORECM)
   ├── JOA-structured revenue waterfall available  → MODULE 3
   ├── Pure mineral title (no production /
   │   no revenue stream)                          → discuss with platform
   └── Physical commodity inventory                 → NOT ELIGIBLE
                                                     (M3 is for basin-assets, not
                                                     stored commodities)

Q5 (Multi-asset issuer):
   "I want to tokenize my company AND its real estate AND its mineral leases"
   → Multiple mints, one per asset class:
     • Operating company equity         → MODULE 1
     • Each commercial property         → MODULE 2 (one mint each)
     • Each mineral / hydrocarbon basin → MODULE 3 (one mint each)
```

### What Issuers Provide

| Issuer Responsibility | Across All Modules | Module-Specific Additions |
|---|---|---|
| Board resolution authorizing backing instrument | Yes (M1: Common B; M2: property-corp Common B; M3: royalty assignments / operator Common B) | M2: property-corp board (post-Nevada LLC→Corp conversion if required); M3: operator board + JOA counterparty consents |
| Certificate of Designation filed with state | Yes — issuer's jurisdiction of incorporation | M2: property dividend mechanics; M3: JOA waterfall / royalty assignment terms |
| Backing instrument deposit to Empire custody | Yes | M2: Nevada-corp shares; M3: registered royalty assignment units or operator Common B |
| Reg D / Reg S offering documents | Yes — uniform across all three modules | None |
| Ongoing reporting | Yes | M1: SEC 10-K / 10-Q (if reporting); M2: quarterly property operating reports + appraisal renewals; M3: SPE-PRMS reserve attestations + operator production reports |

### What Groovy Company, Inc. Provides

| Component | Status |
|---|---|
| Solana Mainnet-Beta programs (5 `rwa_*` programs) | Deployed and audited |
| Transfer Hook program | 42 baseline + 3 module-conditional controls operational |
| Empire custody oracle | Ed25519 attestation per Solana block (~400ms cadence) |
| Module-specific oracle infrastructure | M1 CommonBAuthAccount; M2 AppraisalOracle + appraiser portal; M3 ReserveOracle + reserve engineer portal + production report bridge |
| CEDEX trading venue | Live at cedex.market — module discriminator on every market/order |
| Global Unified CEDEX Liquidity Pool | Funded (USDC quote), LP burned, permanently locked |
| Investor onboarding portal | Empire Stock Transfer dashboard (per-module wallet eligibility) |

### What Issuers Do NOT Provide

Issuers do not need blockchain expertise, smart contract development capability, market makers, liquidity providers, or exchange listing fees. The platform handles all technical infrastructure.

### End-to-End Flow

```
Stage 1: Application (issuer selects --module ST22 | RealEstate | CORECM)
  ↓
Stage 2: Due Diligence (module-specific scope)
  ↓
Stage 3: Legal Documentation (module-specific Certificate of Designation)
  ↓
Stage 4: Empire Custody Agreement (Tripartite — module-specific terms)
  ↓
Stage 5: Backing Instrument Deposit
  M1: Issuer Common B → Empire
  M2: Nevada Corp Common B → Empire (after LLC→Corp conversion if needed)
  M3: Royalty assignment / operator Common B → Empire
  ↓
Stage 6: Reg D / Reg S Filing (uniform across all three modules)
  ↓
Stage 7: Token Minting (--module flag — IRREVERSIBLE)
  → SPL Token-2022 mint with rwa_transfer_hook attached
  → SecurityConfig.module set (IMMUTABLE — Certora E.7)
  → Module-specific oracle PDA(s) initialized:
      M1: CommonBAuthAccount
      M2: AppraisalOracle (with first appraisal)
      M3: ReserveOracle (with first SPE-PRMS attestation) + WaterfallAccount
  ↓
Stage 8: CEDEX Listing (module-aware Pool, USDC quote, LP burned)
  ↓
Stage 9: Live Trading
  → Holding period enforced (Control 24, all modules: Rule 144 / Reg S)
  → Module-conditional gates enforced:
      M1: CommonBAuthAccount.disposition == Active (else Error 6043)
      M2: AppraisalOracle.next_reappraisal_at warning (Error 6044, warn-only by default)
      M3: ReserveOracle.quarters_since_attestation ≤ 2 (else Error 6045 — halt)
  → 24/7 secondary trading on cedex.market
```

---

## 2. Prerequisites (Per Module)

### Corporate Prerequisites — All Modules

| Requirement | Detail | Who Prepares |
|---|---|---|
| Active corporate entity in good standing | State of incorporation good-standing certificate | Issuer |
| Authorized board / governance | Approved to authorize the backing instrument | Issuer |
| Certificate of Incorporation (current) | Filed with Secretary of State | Issuer counsel |
| Transfer agent relationship with Empire Stock Transfer | Coordinated by RWA Tokens onboarding team | Groovy Company coordinates |
| No disqualifying events (Rule 506(d) bad actor check) | For officers, directors, 20%+ beneficial owners | Legal Counsel reviews |

### Module-Specific Corporate Prerequisites

#### Module 1 (ST22 Equity)

| Requirement | Detail |
|---|---|
| SEC reporting status (if applicable) | Current 10-K / 10-Q (not required for all OTC tiers) |
| OTC Markets tier | OTCQB / OTCID / Expert Market (informational; no minimum tier required) |
| CIK number | EDGAR feed enables Layer 9 IDOS scoring |
| Authorized share count | Sufficient to cover Common B authorization without exceeding articles of incorporation |

#### Module 2 (Real Estate)

| Requirement | Detail |
|---|---|
| Property-holding corporation structure | **Required: Nevada Corporation** (not LLC). If property currently held by LLC, conversion to Nevada Corp is required before Stage 5. Conversion typically takes 2–4 weeks. |
| Property title (clean) | Title insurance, no clouded title, no undisclosed liens |
| Property type | Commercial real estate (multi-family, industrial, office, retail) — no owner-occupied residential |
| Initial appraisal commission | Independent licensed appraiser (state-certified) engaged for V1 NAV attestation prior to mint |
| REIT election (optional) | If pursuing REIT pass-through tax treatment, additional structuring required |

#### Module 3 (CORECM)

| Requirement | Detail |
|---|---|
| Operator entity in good standing | State of incorporation (commonly TX, OK, ND, NM, or CO depending on basin) |
| Underlying mineral / working interest | Clean chain of title; recorded with relevant county / state authorities |
| JOA structure (if multi-party) | Joint Operating Agreement with counterparty consents to tokenization (where required by JOA terms) |
| SPE-PRMS reserve attestation engagement | Petroleum / mineral engineer (SPE-certified) engaged for V1 reserve attestation prior to mint. Reserve report typically takes 3–6 weeks. |
| Production reporting infrastructure | Operator capable of producing periodic Ed25519-signed production reports (at minimum quarterly) for ingestion into RWA Tokens platform |
| Royalty assignment registration (if structure uses royalty assignments) | Recordable assignment instrument under applicable state law |

### Counsel Documents — All Modules

| Document | Purpose | Filed With |
|---|---|---|
| Board Resolution | Authorizes backing instrument creation and Empire deposit | Corporate records |
| Certificate of Designation (module-specific variant) | Specifies token-holder rights | Secretary of State of issuer's jurisdiction of incorporation |
| Tripartite Agreement | Issuer + Groovy Company, Inc. + Empire Stock Transfer | All three parties |
| Reg D / Reg S offering documents | Subscription, investor questionnaire, risk disclosures | SEC (Form D within 15 days of first sale) |

### Technical Prerequisites (RWA Tokens Provides)

| Component | Status at Onboarding |
|---|---|
| Solana Mainnet-Beta programs (5 `rwa_*`) | Deployed and audited (Quantstamp + Halborn + OtterSec; Certora 8 invariants verified) |
| Transfer Hook program | 42 baseline + 3 module-conditional controls operational |
| Empire custody oracle | Ed25519 attestation active across all three modules |
| Module-specific oracle infrastructure | Operational |
| CEDEX trading venue | Live, multi-module |
| Global Unified CEDEX Liquidity Pool (USDC) | Funded, LP burned, permanently locked |
| Investor onboarding portal | Per-module wallet eligibility flows |

---

## 3. Stage 1 — Application

### Process

Issuer submits application via the RWA Tokens Issuer Portal.

**Portal:** rwatokens.net/issuers

### Application Information Required (All Modules)

| Field | Example | Purpose |
|---|---|---|
| Module selection | `ST22 \| RealEstate \| CORECM` | Determines downstream onboarding flow |
| Company legal name | (issuer-specific) | Issuer identification |
| State of incorporation | (issuer-specific; M2 must be Nevada or pre-conversion path) | Determines Certificate of Designation filing jurisdiction |
| Primary contact | CEO / CFO / General Counsel | Onboarding coordination |
| Issuer website / project page | (issuer-specific) | Due diligence |

### Module-Specific Application Fields

#### Module 1 (ST22)

| Field | Example | Purpose |
|---|---|---|
| CIK number (if SEC reporting) | 0001234567 | EDGAR data integration for Layer 9 IDOS |
| OTC tier (if applicable) | OTCQB / OTCID / Expert Market | Market context |
| Authorized shares (Common A) | 100,000,000 | Capital structure review |
| Proposed Common B authorization | 10,000,000 | Tokenization scope |

#### Module 2 (Real Estate)

| Field | Example | Purpose |
|---|---|---|
| Property type | Multi-family / industrial / office / retail | Eligibility verification |
| Property location | (city, state) | Jurisdictional review |
| Approximate NAV (USD) | 25,000,000 | Tokenization scope |
| Current entity structure | Nevada Corp / Delaware LLC / etc. | Determines whether LLC→Corp conversion is required |
| Property occupancy / tenancy | (if applicable) | Cash flow modeling |
| Engaged appraiser (if any) | (firm name + state license #) | Appraiser portal pre-registration |
| Reappraisal cadence preference | Quarterly / SemiAnnual / Annual | SecurityConfig parameter |

#### Module 3 (CORECM)

| Field | Example | Purpose |
|---|---|---|
| Asset type | Oil & gas working interest / royalty / mineral rights | Eligibility verification |
| Basin / play | Permian / Bakken / Marcellus / Eagle Ford / etc. | Jurisdictional and reserve-engineer specialization |
| Approximate reserve volume | 2,500,000 BOE Proved | Tokenization scope |
| Reserve category | Proved / Probable / Possible (per SPE-PRMS) | Determines disclosure tier |
| Current operator entity | (entity name) | KYB review |
| Engaged reserve engineer | (firm name + SPE certification) | Engineer portal pre-registration |
| JOA counterparties (if applicable) | (list of WI partners) | Consent verification |
| Proposed waterfall structure | Free-form description | Encoding into `WaterfallAccount` |

### Platform Response

Application acknowledged within 2 business days. Issuer Services Lead assigned as primary contact. Module-specific due diligence track initiated.

---

## 4. Stage 2 — Due Diligence

### Universal Diligence (All Modules)

| Diligence Area | Source |
|---|---|
| Corporate standing | Secretary of State records |
| Officers and directors (Rule 506(d) bad actor check) | EDGAR / public records |
| Litigation / enforcement | PACER, SEC EDGAR, public records |
| Beneficial ownership / control persons | Transfer agent records |

### Module-Specific Diligence

#### Module 1 (ST22)

| Diligence Area | Source |
|---|---|
| SEC filings (if reporting) | SEC EDGAR (Layer 9 IDOS scoring) |
| OTC Markets status | OTC Markets Group (15c2-11 compliance, Caveat Emptor flags) |
| Shareholder structure | Transfer agent records |
| Going-concern opinion (if any) | Most recent audited financials |

#### Module 2 (Real Estate)

| Diligence Area | Source |
|---|---|
| Property title | Title commitment / title insurance policy |
| Existing liens / mortgages | County recorder; payoff estimates if encumbered |
| Zoning / land use | Local jurisdiction records |
| Environmental | Phase I ESA (and Phase II if indicated) |
| Tenant base / occupancy | Rent roll, lease abstracts |
| Historical operating performance | T-12 operating statements, audited financials if available |
| Initial appraisal | State-licensed appraiser report (USPAP-compliant) |

#### Module 3 (CORECM)

| Diligence Area | Source |
|---|---|
| Chain of title (mineral / working interest) | County records, abstracts of title |
| Lease status | Operating leases, expirations, royalty rates |
| JOA review | Joint Operating Agreement, counterparty consents |
| Reserve attestation | SPE-PRMS reserve engineer report (Proved / Probable / Possible categories with separate volumes) |
| Production history | Last 12+ months of production records (BOE per period) |
| Operator track record | State regulatory filings, drilling history, environmental compliance |
| Environmental compliance | State + EPA filings, spill history, remediation status |

### IDOS Score (Layer 9)

The Predictive AI Module generates a module-aware IDOS score for each applicant:

- **M1 IDOS:** EDGAR filing data, OTC tier status, market maker presence, trading volume, shareholder concentration
- **M2 IDOS:** Property NAV trends, occupancy, regional market signals, capital expenditure patterns
- **M3 IDOS:** Reserve attestation freshness signal, production trends, commodity price exposure, operator reliability

The score informs onboarding priority — it does not determine eligibility.

### Due Diligence Timeline

| Module | Typical | Complex |
|---|---|---|
| M1 | 5–10 business days | 15–30 business days (pending enforcement, going-concern, disputed shareholder records) |
| M2 | 10–15 business days | 20–35 business days (clouded title, environmental indications, complex tenant base) |
| M3 | 15–25 business days | 30–45 business days (multi-counterparty JOA, contested chain of title, complex reserve report) |

### Outcome

| Result | Next Step |
|---|---|
| Approved | Proceed to Stage 3 — Legal Documentation |
| Conditionally approved | Specific issues identified for remediation; re-review upon resolution |
| Declined | Written explanation; may re-apply after conditions addressed |

---

## 5. Stage 3 — Legal Documentation

### 5.1 Board Resolution

The issuer's authorized governing body (Board of Directors of M1 issuer / M2 property-corp / M3 operator) passes a resolution authorizing:

- Creation of the backing instrument (M1: Common B; M2: property-corp Common B; M3: royalty assignments or operator Common B)
- Deposit of the backing instrument with Empire Stock Transfer under irrevocable custody
- Tokenization via the RWA Tokens platform under the appropriate module
- Appointment of Empire Stock Transfer as qualified custodian
- Authorization of Reg D (US accredited) and Reg S (non-US) offering

The board resolution is a corporate action of the issuer — not a Groovy Company document. The platform provides module-specific templates; issuer counsel customizes for the issuer's specific corporate governance requirements.

### 5.2 Certificate of Designation (Module-Specific Variant)

Filed with the Secretary of State of the **issuer's jurisdiction of incorporation** (not Wyoming — Wyoming is Groovy Company, Inc.'s governing law for the operating entity, not the issuer's).

#### Module 1 (ST22) — Equity Token Designation

| Term | Issuer Decision | Example |
|---|---|---|
| Voting rights | Per share or aggregate | 1 vote per Common B share |
| Dividend rights | Pari passu with Common A, or specified | Equal to Common A dividends |
| Liquidation preference | Pro rata or specified | Pro rata with all common shares |
| Conversion rights | Convertible to Common A, or not | 1:1 conversion at holder election |
| Protective conversion triggers | Standard or customized | Bankruptcy, SEC enforcement, loss of Empire (Controls 35–38) |
| Anti-dilution | Standard or broad-based | Standard |
| Common B authorization renewal cycle | 1 year typical | Tied to `CommonBAuthAccount.validity_window_secs` |

#### Module 2 (Real Estate) — Property Token Designation

| Term | Issuer Decision | Example |
|---|---|---|
| Voting rights (property-corp Common B) | Limited or full | Limited — major decisions require shareholder vote |
| Net rental income distribution | Frequency + threshold | Quarterly distribution of net operating income above operating reserves |
| Property sale proceeds distribution | Mechanics | Pro rata on closing, after debt repayment and reserves |
| Capital improvement reserves | % of revenue retained | 5% of gross revenue retained |
| Reappraisal cadence | Quarterly / SemiAnnual / Annual | Sets `AppraisalOracle.cadence` |
| Stale-appraisal halt configuration | Warn-only (default) or operator-configurable halt | Determines whether Error 6044 is non-blocking |
| Protective conversion triggers | Property-specific + standard | Foreclosure, mortgage default, eminent domain (in addition to Controls 35–38) |

#### Module 3 (CORECM) — Revenue Interest Token Designation

| Term | Issuer Decision | Example |
|---|---|---|
| Voting rights | Generally limited (pure revenue interest) | None or major-decisions-only |
| Production revenue distribution | JOA waterfall encoded in `WaterfallAccount` | Up to 8 layers (operating costs → severance taxes → royalties → working interest → token holders) totaling 10000 bps |
| Reserve attestation cadence | SPE-PRMS quarterly typical | Sets `ReserveOracle` freshness expectations |
| Production reporting cadence | Monthly / quarterly | Sets operator reporting obligations |
| Reserve category disclosure | Proved / Probable / Possible | Disclosed in offering documents |
| Operator removal mechanics | If operator fails to deliver production reports | Triggered after defined missed-report threshold |
| Protective conversion triggers | Loss of operator + standard | Operator bankruptcy, regulatory revocation (in addition to Controls 35–38) |

The platform does not dictate these terms. Each issuer designates governance terms appropriate to their corporate structure and asset class. The Certificate of Designation is a public document — filed with the state, verifiable by any party.

### 5.3 Tripartite Agreement

Three-party agreement between issuer, Groovy Company, Inc., and Empire Stock Transfer establishing:

- Custody terms (irrevocable, perpetual, module-specific backing artifact)
- Oracle attestation authorization (Empire signs custody Ed25519 per block; module-specific oracle delegates as applicable)
- Fee structure (5% on all RWA Tokens secondary market transactions)
- Compliance obligations (ongoing reporting per module, cooperation with regulatory inquiries)
- Termination provisions (protective conversion triggers per Certificate of Designation)
- Module-specific addenda:
  - **M2 addendum:** Appraiser registration and rotation, reappraisal scheduling, NAV-update authorization
  - **M3 addendum:** Reserve engineer registration, production report ingestion authorization, JOA waterfall encoding, operator key registration

---

## 6. Stage 4 — Empire Custody Agreement

### Empire Stock Transfer Engagement (All Modules)

Empire Stock Transfer serves a dual role across all three modules:

1. **Qualified Custodian** — SEC §17A-registered transfer agent holding the backing instrument (M1: Common B shares; M2: property-corp Common B; M3: royalty assignments or operator Common B) in irrevocable custody.

2. **Sole Investor Onboarding Authority** — KYC, KYB, AML (Chainalysis KYT + TRM Labs), OFAC/SDN screening, and wallet verification for all RWA Tokens investors. **Per-module wallet eligibility:** wallets verified for one module are not automatically eligible for another module. Investors complete module-specific eligibility verification at first transaction in each module.

### Custody Agreement Terms

| Term | Specification |
|---|---|
| Custody type | Irrevocable — backing instrument cannot be withdrawn by issuer |
| Custody duration | Perpetual — no expiration |
| Recordkeeping | Empire Master Securityholder File — the authoritative shareholder / unitholder record |
| DLT integration | Category 1 Model B — DLT used in official records per January 28, 2026 Joint Staff Statement on Tokenized Securities |
| Module-agnostic oracle authorization | Issuer authorizes Empire to sign Ed25519 custody attestations every Solana block (~400ms) |
| Module-specific oracle authorization | M1: CommonBAuth issuance authorization (Empire-relay); M2: appraiser registration + appraisal anchoring authorization; M3: reserve engineer + operator registration + production report ingestion authorization |
| CUSIP / unit identifier assignment | Empire coordinates appropriate identifier (CUSIP for M1/M2 share-based instruments; unique unit identifier for M3 royalty assignments) |
| Regulatory compliance | Empire maintains Rules 17Ad-2 through 17Ad-13 compliance |
| Protective conversion | Empire executes conversion upon trigger events per Certificate of Designation |

### Empire Credentials

| Credential | Detail |
|---|---|
| SEC registration | Section 17A of the Securities Exchange Act of 1934 |
| Operating since | 2006 |
| Companies served | 530+ publicly traded companies |
| Geographic scope | Operations across 5 continents |
| Services relationship | Empire Stock Transfer has a long-standing formal services relationship with Groovy Company, Inc. The relationship is contractually arm's-length, governed by the Tripartite Agreement and disclosed in all issuer-facing offering documents. |

---

## 7. Stage 5 — Backing Instrument Deposit

### Deposit Process — All Modules

```
1. Identifier assigned to backing instrument (Empire coordinates)
2. Issuer executes irrevocable transfer to Empire custody
3. Empire records deposit in Master Securityholder File
4. Platform configures custody oracle for the new mint:
   - Empire Ed25519 public key registered on-chain
   - CustodyOracle PDA created: [b"custody-oracle", mint]
   - Oracle relay service begins attestation per block
5. 1:1 verification confirmed before any tokens are minted
```

### Module-Specific Deposit Mechanics

#### Module 1 (ST22)

```
Direct share deposit:
  Issuer Common Class B → Empire custody account
  CUSIP: assigned per share class
  Authorized share count: per board resolution (renewable cycle)
  CommonBAuthAccount: registered at mint (Stage 7)
```

#### Module 2 (Real Estate)

If the property is currently held in an LLC, conversion to a Nevada Corporation is required before share deposit. This is a discrete legal step performed by issuer counsel:

```
[If applicable] Nevada LLC → Nevada Corporation conversion:
  Articles of Conversion filed with Nevada Secretary of State
  Property title held by Nevada Corp post-conversion
  Property-corp Articles of Incorporation
  Common B share class authorized in property-corp's Certificate of Designation
  Typical timeline: 2–4 weeks

Post-conversion (or if already a Nevada Corp):
  Property-corp Common Class B → Empire custody account
  CUSIP: assigned per property-corp share class
  Authorized share count: matched to property NAV (Common B share count = NAV / per-share-NAV at issuance)
```

#### Module 3 (CORECM)

The deposit mechanism depends on whether the structure uses **royalty assignments** (more common for non-operating revenue interests) or **operator Common B** (more common for operating working interests):

```
Path A — Royalty Assignment Structure:
  Recordable royalty assignment instrument executed under applicable state law
  Royalty units registered with Empire as transfer agent
  Unit identifier assigned (not a CUSIP — unique custom identifier)
  Underlying mineral / working interest documented in the assignment

Path B — Operator Common B Structure:
  Operator Common Class B → Empire custody account
  Per share class CUSIP assignment
  Common B claims pro-rata share of revenue distributions per JOA waterfall

Both paths:
  WaterfallAccount: configured at mint (Stage 7) with JOA-encoded distribution layers
  Reserve report (SPE-PRMS) registered with Empire and anchored on-chain
  Operator key registered for production report signing
```

### On-Chain Oracle Activation

Once the backing instrument is deposited, the custody oracle begins attesting the balance on every Solana block:

```
Empire API → Ed25519 signature → CustodyOracle account updated
  custody_balance:        <amount of deposited backing instrument>
  token_supply:           0 (no tokens minted yet)
  ratio:                  N/A (supply = 0)
  ed25519_verified:       true
  discrepancy_detected:   false
  module:                 ST22 | RealEstate | CORECM
```

The `custody_balance` field is module-agnostic — the `module` discriminator on `SecurityConfig` indicates which underlying artifact the balance represents. The oracle operates continuously from this point — even before tokens are minted. This ensures the 1:1 backing verification is active before the first investor receives tokens.

---

## 8. Stage 6 — Reg D / Reg S Filing

### Offering Framework — Uniform Across All Three Modules

All RWA Tokens offerings are conducted exclusively under:

- **Reg D** — US accredited investors (17 CFR §§230.501–506)
- **Reg S** — Non-US investors, offshore transaction safe harbor (17 CFR §§230.901–905)

### Form D Filing

| Requirement | Detail |
|---|---|
| Filing deadline | Within 15 calendar days of first sale |
| Filed with | SEC (electronically via EDGAR) |
| Content | Issuer identity, offering amount, exemption claimed, sales commissions |
| Amendment | Annual amendments as required, or upon material changes |
| Prepared by | Issuer counsel (platform provides template guidance) |

### Investor Eligibility — Per-Module Verification

| Investor Type | Verification | Holding Period | Enforced By |
|---|---|---|---|
| US accredited investor (Reg D) | Empire KYC + accreditation verification + module-specific eligibility | 6 months (Rule 144) | Transfer Hook Control 24 |
| Non-US investor (Reg S) | Empire KYC + non-US person verification + module-specific eligibility | 12 months (Reg S distribution compliance) | Transfer Hook Control 24 |
| Non-accredited investor | **Not eligible** | — | Transfer Hook rejects (Error 6003) |

Per-module eligibility is enforced by the `module_eligibility[]` field on the investor's verification record. An investor verified for M1 ST22 is not automatically eligible to purchase M2 Real Estate or M3 CORECM tokens; module-specific risk disclosures and (where applicable) sophistication thresholds apply.

### Settlement

All RWA Tokens purchases settled via GENIUS Act-compliant stablecoins:

- **USDC** (Circle) — primary
- **PYUSD** (PayPal / Paxos) — secondary

Settlement is atomic with token delivery — stablecoin transfer and module-specific token delivery execute in a single Solana transaction with Transfer Hook enforcement.

**Issuer receives:** 95% of subscription proceeds (5% platform fee deducted). Wire transfer to issuer's designated bank account.

---

## 9. Stage 7 — Token Minting (Module-Aware)

### Mint Creation — IRREVERSIBLE

The mint is created on Solana using SPL Token-2022 with the Transfer Hook extension. Once created:

1. The Transfer Hook is permanently attached — it cannot be removed, disabled, or changed
2. The `Module` discriminator on `SecurityConfig` is permanently set — it cannot be changed (Certora invariant E.7)

### Technical Process — All Modules

```
Step 1: Create SPL Token-2022 mint with Transfer Hook extension
  → Hook program: rwa_transfer_hook
  → Token program: TokenzQdBNbLqP5VEhdkAS6EPFLC1PHnBqCXEpPxuEb
  → PERMANENT — cannot be removed after creation

Step 2: Initialize SecurityConfig PDA
  → Seeds: [b"security-config", mint]
  → Schema version: 10
  → Module: ST22 | RealEstate | CORECM (IMMUTABLE — Certora E.7)
  → Parameters:
     max_wallet_percent:        499  (4.99%)
     circuit_breaker_threshold: 3000 (30%)
     circuit_breaker_cooldown:  86400 (24h)
     price_impact_max_bps:      200  (2%)
     twap_window_secs:          1800 (M1 only; ignored for M2/M3)
     holding_period_enabled:    true

Step 3: Initialize ExtraAccountMetaList
  → Module-aware account resolution for Token-2022 hook
  → Enables Transfer Hook to read all required accounts on every transfer

Step 4: Initialize CustodyOracle PDA (module-agnostic)
  → Seeds: [b"custody-oracle", mint]
  → Linked to Empire Ed25519 public key
  → Oracle relay continues attestation
```

### Step 5: Initialize Module-Specific Oracle PDA(s)

This is the step that branches by module. The platform's `initialize-mint.ts` script accepts a `--module` flag and dispatches the appropriate initialization:

#### Module 1 (ST22) — CommonBAuthAccount

```
Seeds: [b"common-b-auth", mint]
Fields seeded at init:
  authorized_shares:       <board-approved authorization count>
  outstanding_tokens:      0 (none minted yet)
  board_resolution_ref:    <hash of board resolution document>
  authorization_date:      <Unix timestamp of board resolution>
  validity_window_secs:    31_536_000 (1 year default)
  disposition:             Active

Module-conditional check enforced thereafter:
  If disposition ≠ Active → Error 6043 (CommonBAuthInactive)
  Effect: halts new issuance; secondary trading unaffected
  Renewal mechanism: update_common_b_auth (board-resolution renewal)
```

#### Module 2 (Real Estate) — AppraisalOracle

```
Seeds: [b"appraisal-oracle", mint]
Fields seeded at init (with first appraisal):
  attested_nav:            <USDC raw, from initial appraisal>
  previous_nav:            null (first cycle)
  attestation_date:        <Unix timestamp>
  appraiser_pubkey:        <Ed25519 of registered appraiser>
  appraiser_name:          <plain-text identifier>
  document_hash:           <SHA-256 of appraisal report>
  signature:               <Ed25519 signature of attestation>
  cadence:                 Quarterly | SemiAnnual | Annual
  next_reappraisal_at:     <Unix timestamp = attestation_date + cadence_secs>
  signature_valid:         true

Module-conditional check enforced thereafter:
  If next_reappraisal_at < current_time AND halt_on_stale = true
    → Error 6044 (AppraisalStaleWarning)
  Default: warn-only (Error 6044 logged, transfer succeeds)
  Renewal mechanism: update_property_appraisal (appraiser-signed)
```

#### Module 3 (CORECM) — ReserveOracle + WaterfallAccount

```
ReserveOracle:
  Seeds: [b"reserve-oracle", mint]
  Fields seeded at init (with first SPE-PRMS attestation):
    last_reference_price:        <USDC raw, computed from reserves × commodity price benchmark>
    attestation_date:            <Unix timestamp>
    engineer_pubkey:             <Ed25519 of registered SPE-PRMS engineer>
    engineer_name:               <plain-text identifier>
    document_hash:               <SHA-256 of reserve report>
    signature:                   <Ed25519 signature>
    reserve_category:            Proved | Probable | Possible
    reserve_volume_boe:          <Barrels of Oil Equivalent>
    quarters_since_attestation:  0
    signature_valid:             true

  Module-conditional check enforced thereafter:
    If quarters_since_attestation > 2 → Error 6045 (ReserveAttestationStale)
    Effect: HALT all transfers (no override; protocol-enforced)
    Renewal mechanism: update_reserve_attestation (engineer-signed; quarterly cadence required)

WaterfallAccount:
  Seeds: [b"waterfall", mint]
  Fields seeded at init from waterfall-spec.json:
    operator_pubkey:             <Ed25519 of registered operator>
    config: WaterfallConfig {
      layers: [
        { recipient_type: OperatingCosts,    bps: <e.g. 1500> },
        { recipient_type: SeveranceTaxes,    bps: <e.g. 800>  },
        { recipient_type: Royalties,         bps: <e.g. 1200> },
        { recipient_type: WorkingInterest,   bps: <e.g. 4000> },
        { recipient_type: TokenHolders,      bps: <e.g. 2500> },
      ]  // Up to 8 layers; must sum to exactly 10000 bps (else Error 7013)
    }
```

### Step 6: Mint Tokens — 1:1 with Backing Instrument

```
→ Managed via Ledger Enterprise (HSM-backed key management)
→ Mint amount must equal the deposited backing instrument count exactly
→ CustodyOracle verifies: token_supply == custody_balance
```

### Step 7: Verify All Controls Operational

```
→ Test transfer on devnet (or controlled mainnet test)
→ Confirm: 42 baseline controls execute, error codes respond correctly
→ Confirm: Module-conditional check responds correctly (M1 6043, M2 6044, M3 6045)
→ Confirm: Holding period enforcement active (Control 24)
```

### Token Characteristics

| Attribute | Value |
|---|---|
| Token standard | SPL Token-2022 (Solana) |
| Transfer Hook | `rwa_transfer_hook` — 42 baseline + module-conditional, permanently attached |
| Decimals | 9 (standard) |
| Supply | Exactly equal to deposited backing instrument |
| Mint authority | Controlled — new issuance requires Empire backing-instrument deposit first AND (M1 only) `CommonBAuthAccount.disposition == Active` |
| Freeze authority | Empire permanent delegate (emergency freeze capability) |
| Module discriminator | Stamped on `SecurityConfig.module` — IMMUTABLE |
| Metadata | On-chain: issuer name, symbol, asset identifier (CUSIP / unit ID), backing instrument reference |

### What the Issuer Sees

The issuer does not interact with Solana, Rust, or smart contracts directly. The technical process is executed by the platform's engineering team. The issuer receives:

- Mint address (Solana public key)
- CEDEX trading pair URL: `cedex.market/trade/<SYMBOL>`
- SecurityConfig confirmation (module set, parameters verified)
- CustodyOracle health dashboard (real-time 1:1 attestation status)
- **Module-specific dashboards:**
  - **M1:** CommonBAuthAccount status (disposition + days to renewal)
  - **M2:** AppraisalOracle status (current NAV + days to next reappraisal)
  - **M3:** ReserveOracle status (reserve volume + quarters_since_attestation) + WaterfallAccount preview + ProductionReport ingestion log

---

## 10. Stage 8 — CEDEX Listing

### Pool Creation — Module-Aware

The platform creates a CEDEX trading pool for the new mint. Pool creation is protocol-controlled — only the platform can initialize pools. This prevents the unauthorized LP creation attack observed in pre-rebrand beta deployments.

```
Pool initialization:
  → PDA: [b"pool", mint]
  → Module: inherited from SecurityConfig.module (ST22 | RealEstate | CORECM)
  → Initial USDC reserve: seeded from Global Unified CEDEX Liquidity Pool
  → Initial token reserve: tokens allocated for secondary market
  → LP tokens: BURNED at initialization — withdrawal impossible
  → CPMM formula: x × y = k (constant product)
  → Quote currency: USDC (per ADR-009 / GENIUS Act)
  → Fee: 5% per trade (500 bps)
```

For Module 3 mints, the `WaterfallAccount` initialized in Stage 7 enables the AMM's `distribute_module3` instruction. Production report ingestions (operator-signed) trigger pro-rata USDC distribution to token holders according to the JOA waterfall layers.

### Fee Distribution (Per Trade — All Modules)

| Recipient | Rate | Purpose |
|---|---|---|
| **Issuer treasury** | 2.00% | Revenue to issuer — withdrawable in USDC |
| GROO staking pool | 1.50% | Distributed to GROO stakers |
| Protocol operations | 1.06% | Infrastructure, oracles, development |
| Global Pool | 0.44% | **Permanently locked** — pool deepening |
| **Total** | **5.00%** | |

The issuer earns 2% of every secondary trade on CEDEX. This is automatic, on-chain, and requires no action from the issuer. Revenue accrues to the issuer's designated treasury wallet in USDC.

### Listing Checklist

```
[ ] Mint created with rwa_transfer_hook
[ ] SecurityConfig initialized (module discriminator set, parameters verified)
[ ] CustodyOracle active and fresh (within 1 slot)
[ ] ExtraAccountMetaList initialized
[ ] Module-specific oracle PDA(s) initialized:
      M1: CommonBAuthAccount (disposition: Active)
      M2: AppraisalOracle (first appraisal anchored, signature valid)
      M3: ReserveOracle (first attestation anchored) + WaterfallAccount (config valid, sums to 10000 bps)
[ ] CEDEX trading pool created (USDC quote, LP burned, module discriminator inherited)
[ ] Token metadata published (symbol, name, asset identifier)
[ ] Issuer treasury wallet configured for 2% fee revenue (USDC)
[ ] Empire investor onboarding portal active for this issuer's offering
[ ] Module-specific oracle relay services running:
      M1: custody-relay
      M2: custody-relay + appraisal-relay
      M3: custody-relay + reserve-relay + production-report-bridge
[ ] Test trade executed and verified (all baseline + module-conditional controls passed)
[ ] Issuer approval for go-live
```

---

## 11. Stage 9 — Live Trading

### What Happens at Launch (All Modules)

```
1. CEDEX listing goes live at cedex.market/trade/<SYMBOL>
2. Empire investor onboarding portal open for this issuer's offering with module-specific eligibility flow
3. Investors complete Empire KYC/KYB/AML/OFAC verification + module-specific eligibility
4. Verified investors purchase tokens via stablecoin (USDC/PYUSD)
5. Token delivery triggers HoldingPeriodAccount creation:
   - PDA: [b"holding-period", mint, investor_wallet]
   - jurisdiction: US (Rule 144, 6 months) or NonUS (Reg S, 12 months)
   - purchase_timestamp: current Unix timestamp
   - is_locked: true
6. Holding period begins — Control 24 enforces on every transfer attempt (uniform across modules)
7. After holding period elapses:
   - is_locked transitions to false
   - Investor can sell on CEDEX secondary market
   - All baseline + module-conditional controls still execute on every trade
```

### Module-Specific Ongoing Operations

#### Module 1 (ST22)

| Event | Frequency | Mechanism |
|---|---|---|
| Common B authorization renewal | Annual (per board resolution validity_window_secs) | Board passes renewal resolution; Empire-relay anchors via `update_common_b_auth` |
| Disposition flip warning | When `validity_window_secs - (now - authorization_date) < 30 days` | Dashboard alert; PendingRenewal status |
| Disposition flip to Expired | At validity_window_secs end | Halts new issuance (Error 6043); secondary trading unaffected |

#### Module 2 (Real Estate)

| Event | Frequency | Mechanism |
|---|---|---|
| Reappraisal cycle | Per CertOfDesignation (Quarterly / SemiAnnual / Annual) | Independent appraiser anchors new NAV via `update_property_appraisal` (Ed25519-signed) |
| Stale-appraisal warning | When `next_reappraisal_at < now` | Error 6044 emitted (warn-only by default) |
| Operator-configurable halt | At operator option | Set `halt_on_stale = true` in SecurityConfig — Error 6044 then halts transfers |
| Special distribution events | Rental net income / property sale | Off-chain distribution executed by issuer to token holders via Empire-mediated USDC distribution (separate from secondary trading fee distribution) |

#### Module 3 (CORECM)

| Event | Frequency | Mechanism |
|---|---|---|
| Reserve attestation | Quarterly (SPE-PRMS) | Reserve engineer anchors new attestation via `update_reserve_attestation` (Ed25519-signed) |
| Stale attestation halt | When `quarters_since_attestation > 2` | Error 6045 — halts ALL transfers (no override) |
| Production report ingestion | Per production period (typical: monthly or quarterly) | Operator submits Ed25519-signed report to production-report-bridge → CPI to `rwa_amm::distribute_module3` → USDC distribution per JOA waterfall to token holders |
| Distribution idempotency | Per `report_id` | Duplicate report submissions return Error 7014 (no double distribution) |
| Waterfall config update | Generally never (fixed at mint init) | Updates require multi-sig governance proposal |

### 24/7 Trading

CEDEX operates 24 hours a day, 7 days a week, 365 days a year. No market hours. No geographic restrictions. Any Empire-verified investor with appropriate module eligibility can trade.

### What the Issuer Sees Post-Launch

| Dashboard Feature | Description |
|---|---|
| Real-time price | Current CPMM price from CEDEX pool (in USDC) |
| Trading volume | 24h, 7d, 30d volume in USDC |
| Holder count | Number of unique wallets holding the issuer's token |
| Custody status | Real-time 1:1 attestation from Empire oracle |
| Fee revenue | Cumulative 2% issuer share of trading fees (USDC) |
| Holding period status | Count of locked vs. unlocked positions |
| Circuit breaker status | Active or normal |
| **M1 only:** CommonBAuth status | Disposition + days to renewal |
| **M2 only:** Appraisal cycle | Current NAV, last reappraisal, days to next reappraisal |
| **M3 only:** Reserve + Production | Reserve volume, quarters_since_attestation, production report ingestion log, JOA distributions executed |

---

## 12. Post-Launch Operations

### Ongoing Issuer Obligations — All Modules

| Obligation | Frequency | Consequence of Non-Compliance |
|---|---|---|
| Cooperate with regulatory inquiries | As needed | Tripartite agreement obligation |
| Maintain corporate good standing | Continuous | Certificate of Designation validity depends on good standing |
| Update material information | As events occur | Investors rely on accurate disclosure |
| Notify Groovy Company, Inc. of material changes | Immediately | Board changes, enforcement actions, M&A, bankruptcy |

### Module-Specific Ongoing Obligations

#### Module 1 (ST22)

| Obligation | Frequency | Consequence |
|---|---|---|
| SEC reporting (10-K, 10-Q if applicable) | Annual / quarterly | Control 37 may trigger — issuer eligibility lapse halts transfers |
| Common B authorization renewal | Annual (per validity window) | Disposition flips to Expired (Error 6043) — halts new issuance |

#### Module 2 (Real Estate)

| Obligation | Frequency | Consequence |
|---|---|---|
| Property operating reports | Quarterly | Provided to platform for IDOS scoring; investor-facing |
| Reappraisal | Per cadence (Quarterly / SemiAnnual / Annual) | Stale appraisal triggers Error 6044 (warn or halt per config) |
| Property tax / insurance | As due | Lien risk against the property triggers protective conversion |
| Net rental income distributions | Per Certificate of Designation | Off-chain distribution via Empire-mediated USDC payment |

#### Module 3 (CORECM)

| Obligation | Frequency | Consequence |
|---|---|---|
| SPE-PRMS reserve attestation | Quarterly | Stale attestation (>2 quarters) triggers Error 6045 — HALTS ALL TRANSFERS |
| Production reports | Per production period | Required to trigger waterfall distributions to token holders |
| Severance tax / royalty filings | As due | Operator-level compliance |
| Environmental compliance | Continuous | Operator-level compliance; lapses may trigger protective conversion |
| Reserve engineer continuity | Ongoing | If engineer becomes unavailable, alternate engineer must be registered before next cadence |
| Operator continuity | Ongoing | If operator entity becomes unavailable, alternate operator must be registered or protective conversion triggers |

### Protective Conversion Triggers (All Modules)

If any of these events occur, the Transfer Hook controls include automatic protective conversion provisions (Controls 35–38):

| Trigger | Control | Action |
|---|---|---|
| Bankruptcy filing | PC-35 | Backing instrument automatically converts per Certificate of Designation |
| SEC enforcement action | PC-36 | Automatic conversion |
| Criminal indictment (officer/director) | PC-36 | Automatic conversion |
| Loss of Empire Stock Transfer services | PC-37 | Automatic conversion |
| Material breach of tripartite agreement | PC-38 | Conversion at platform + Empire discretion |
| **M2-specific:** Property foreclosure / mortgage default / eminent domain | PC-39 (M2) | Property-specific conversion per Cert of Designation |
| **M3-specific:** Operator bankruptcy / regulatory revocation / engineer unavailability | PC-40 (M3) | Operator-specific conversion per Cert of Designation |

### Oracle Monitoring

The issuer can monitor oracle health at any time via `api.cedex.market`:

```
GET /v1/oracle/{mint}/custody         (all modules)
GET /v1/oracle/{mint}/common-b-auth   (M1)
GET /v1/oracle/{mint}/appraisal       (M2)
GET /v1/oracle/{mint}/reserve         (M3)
GET /v1/oracle/{mint}/production-reports?since=<unix_ts>  (M3)
GET /v1/portfolio/distributions       (M3 — distribution history)
```

A `discrepancy_detected: true` response on `/custody` means all trading is halted on the issuer's token until 2-of-3 oracle consensus resolves the discrepancy.

---

## 13. Costs and Timeline

### Costs (Module-Specific)

| Cost | M1 (ST22) | M2 (Real Estate) | M3 (CORECM) | Paid By | When |
|---|---|---|---|---|---|
| Minting fee | $1,000–$25,000 (tiered by market cap) | $5,000–$50,000 (tiered by NAV) | $5,000–$75,000 (tiered by reserve volume / category) | Issuer | One-time at Stage 7 |
| Legal documentation | Issuer counsel fees | Issuer counsel + property counsel | Issuer counsel + O&G counsel | Issuer | Stages 3–6 |
| Nevada LLC → Corp conversion | N/A | $2,000–$10,000 (where required) | Operator entity counsel | Issuer | Pre-Stage 5 (if applicable) |
| Initial appraisal | N/A | $3,000–$30,000 (USPAP-compliant; varies by property type / size) | N/A | Issuer | Pre-Stage 7 |
| SPE-PRMS reserve attestation | N/A | N/A | $15,000–$75,000 (varies by basin / complexity) | Issuer | Pre-Stage 7 |
| Empire custody agreement | Included in tripartite | Included in tripartite | Included in tripartite | Covered by platform fee | Stage 4 |
| CEDEX listing | $0 | $0 | $0 | No listing fee | Stage 8 |
| Ongoing platform fee | 5% of trading volume | 5% of trading volume | 5% of trading volume | Traders (not issuer) | Continuous |
| Ongoing custody | Included in platform operations | Included in platform operations | Included in platform operations | Covered by platform fee | Continuous |
| Ongoing reappraisal (M2) | N/A | $1,500–$15,000 per cycle | N/A | Issuer | Per cadence |
| Ongoing reserve attestation (M3) | N/A | N/A | $5,000–$25,000 per quarter | Issuer | Quarterly |
| Market maker | $0 — not required | $0 — not required | $0 — not required | N/A | N/A |

### Timeline (Module-Specific)

| Stage | M1 (ST22) | M2 (Real Estate) | M3 (CORECM) |
|---|---|---|---|
| 1. Application | 1–2 days | 1–2 days | 1–2 days |
| 2. Due Diligence | 5–10 days | 10–15 days (title + environmental) | 15–25 days (chain of title + reserves) |
| 3. Legal Documentation | 10–20 days | 15–25 days (property terms in CoD) | 20–35 days (JOA encoding + waterfall) |
| 4. Empire Custody Agreement | 5–10 days | 5–10 days | 5–10 days |
| Pre-Stage 5: Nevada LLC → Corp conversion | — | 10–20 days (if applicable) | — |
| Pre-Stage 7: Initial appraisal | — | 15–30 days | — |
| Pre-Stage 7: SPE-PRMS reserve attestation | — | — | 20–45 days |
| 5. Backing Instrument Deposit | 3–5 days | 3–5 days | 3–10 days (royalty assignment recording) |
| 6. Reg D Filing | 1–2 days | 1–2 days | 1–2 days |
| 7. Token Minting | 1–2 days | 1–2 days | 1–2 days |
| 8. CEDEX Listing | 1–2 days | 1–2 days | 1–2 days |
| 9. Live Trading | Immediate | Immediate | Immediate |
| **Typical end-to-end** | **8–12 weeks** | **14–20 weeks** | **18–26 weeks** |

**Primary timeline drivers:**
- **M1:** Legal documentation (Stage 3) — counsel responsiveness, corporate governance complexity
- **M2:** Nevada LLC → Corp conversion (if required) + initial appraisal cycle
- **M3:** SPE-PRMS reserve attestation + JOA waterfall encoding + counterparty consents

### Comparison to Traditional Infrastructure

| Cost Category | Traditional Path | RWA Tokens |
|---|---|---|
| Market maker retainer | $5,000–$20,000/month | $0 |
| Exchange listing | $50,000–$250,000 | $0 |
| Annual compliance | $25,000–$75,000 | Included in 5% platform fee |
| Tokenization fee | N/A | One-time, module-tiered |
| Time to market | 6–12 months | M1: 8–12 weeks · M2: 14–20 weeks · M3: 18–26 weeks |

---

## 14. Technical Requirements for Issuer Counsel

### What Counsel Needs to Know — All Modules

Issuer counsel does not need blockchain expertise. The technical infrastructure is the platform's responsibility. Counsel's role is corporate governance and securities law compliance.

| Counsel Responsibility | Technical Context |
|---|---|
| Draft Certificate of Designation (module-specific variant) | Filed with issuer's state of incorporation. Platform provides module-specific templates. |
| Board resolution | Authorizes backing instrument creation and Empire custody. Platform provides templates. |
| Reg D / Reg S compliance | Standard private placement exemption. Form D filing within 15 days. Empire handles investor verification. |
| Bad actor check | Rule 506(d) disqualification verification for officers, directors, and 20%+ beneficial owners. |
| Tripartite agreement review | Three-party custody and service agreement. Counsel reviews terms on behalf of issuer. |

### Module-Specific Counsel Expertise Required

#### Module 1 (ST22)

Standard corporate / securities law expertise. Most public-company-experienced securities counsel can handle ST22 onboarding.

- Corporate authority (state corporate code)
- Securities law (Reg D / Reg S / 506(d))
- OTC Markets compliance (if applicable)

#### Module 2 (Real Estate)

Requires real estate + corporate / securities expertise. Often a two-counsel arrangement (real estate counsel + securities counsel).

- Property law (state-specific)
- Title insurance review
- LLC-to-corporation conversion (if required)
- REIT considerations (if applicable)
- Property dividend mechanics in Certificate of Designation
- Lender consent (if encumbered)

#### Module 3 (CORECM)

Requires oil & gas / mineral rights + securities expertise. Specialized counsel typical.

- Mineral / royalty law (state-specific; commonly TX, OK, ND, NM, CO law)
- JOA review and counterparty consent procurement
- Royalty assignment drafting and recording
- Operator agreements
- Severance tax and royalty regimes
- Environmental compliance (state + federal)
- Production accounting and waterfall encoding into Certificate of Designation

### What Counsel Does NOT Need to Know

- Solana blockchain architecture
- SPL Token-2022 Transfer Hook implementation
- Smart contract code (Rust, Anchor)
- CPMM AMM mathematics
- Oracle attestation mechanics
- CEDEX trading venue technology
- Module discriminator / Certora invariant internals

### Key Legal Concepts for Counsel

| Concept | Explanation |
|---|---|
| Category 1 Model B | SEC classification per January 28, 2026 Joint Staff Statement on Tokenized Securities. Issuer-sponsored tokenization with DLT in official records. Direct beneficial ownership. No counterparty risk. |
| Release No. 33-11412 | March 17, 2026 SEC release establishing Digital Securities taxonomy. All three module tokens are Category 5 Digital Securities. |
| Transfer Hook | Solana runtime mechanism enforcing 42 baseline + module-conditional compliance controls on every token transfer. Cannot be bypassed, disabled, or overridden. Provides structural compliance guarantee — not a policy or contractual commitment. |
| Module Discriminator (Certora E.7) | The `module` field on `SecurityConfig` is set at mint init and is mathematically immutable thereafter. Counsel can rely on this guarantee in disclosures. |
| Irrevocable custody | Empire Stock Transfer holds the backing instrument permanently. The instrument cannot be withdrawn by the issuer. Custody is the basis for 1:1 token backing. |
| Control 24 | On-chain enforcement of Rule 144 (6 months, US) and Reg S (12 months, non-US) holding periods across all three modules. Investors cannot sell before the period elapses regardless of any agreement or instruction. |
| **M1-specific: Common B Authorization** (Error 6043) | Common B authorization has a validity window (typically 1 year). When expired, new issuance halts; secondary trading is unaffected. Renewal requires board resolution. |
| **M2-specific: Reappraisal Cadence** (Error 6044) | Stale appraisals trigger a warning that is warn-only by default. Operator may configure halt-on-stale. Counsel should disclose the configuration choice in the Certificate of Designation and offering documents. |
| **M3-specific: Reserve Freshness Gate** (Error 6045) | Reserve attestations must be refreshed within 2 quarters. Stale attestations halt ALL transfers — no override exists. Counsel must disclose this halt mechanism prominently in M3 offering documents. |
| UCC Article 8 | Each transfer on CEDEX constitutes an effective instruction to update Empire's Master Securityholder File under UCC §8-102(a)(8). Wyoming Digital Asset Statute (W.S. 34-29-101 et seq.) provides additional statutory support. |

---

## 15. Frequently Asked Questions

### Corporate

**Q: Does tokenization change our corporate structure?**

A: For Module 1, no — tokenization creates a new share class (Common B) alongside existing shares. Your existing Common A shareholders, board structure, and corporate governance are unchanged. For Module 2, if the property is held in an LLC, conversion to a Nevada Corporation is required, which is a discrete legal step performed by your counsel before share deposit. For Module 3, the operator entity structure is unchanged; what changes is the registration of royalty assignments or the issuance of operator Common B for tokenization.

**Q: Can we control how many tokens are created?**

A: Token supply is always exactly 1:1 with the deposited backing instrument. If you deposit 10,000,000 shares (M1 or M2) or register 1,000,000 royalty units (M3), exactly that many tokens are created. You control the supply by controlling the deposit.

**Q: What happens if we want to stop?**

A: The backing instrument is in irrevocable custody. You cannot withdraw it. However, protective conversion triggers (Controls 35–38, plus M2-specific 39 and M3-specific 40) can convert the backing instrument back to underlying shares / interests under defined conditions (bankruptcy, enforcement action, loss of Empire, etc.). This is a feature protecting investors, not a limitation — it ensures token-holder rights survive issuer distress.

### Financial

**Q: What does the issuer earn from secondary trading?**

A: 2% of every CEDEX trade (out of the 5% total fee) flows automatically to the issuer's treasury wallet in USDC. On $1M daily volume, the issuer earns $20,000/day in passive fee revenue. This applies uniformly across all three modules.

**Q: M2 — How are rental income distributions handled?**

A: Net rental income distributions are made off-chain by the issuer to token holders via Empire-mediated USDC distribution per the Certificate of Designation. This is separate from the 2% secondary-market fee revenue (which is automatic and on-chain).

**Q: M3 — How does the JOA waterfall work on-chain?**

A: When the operator submits an Ed25519-signed production report to the production-report-bridge, the bridge CPIs into `rwa_amm::distribute_module3`. The instruction reads the `WaterfallAccount` config (encoded JOA layers summing to 10000 bps) and distributes USDC pro-rata to each layer's recipients. Token holders receive their layer's allocation pro-rata to their token holdings. Distributions are idempotent per `report_id` (Error 7014 prevents double-distribution).

**Q: Who pays the 5% fee?**

A: Traders pay the fee — it is deducted from each CEDEX trade. Issuers do not pay the 5% fee. Issuers pay only the one-time minting fee and (M2/M3) ongoing reappraisal / reserve attestation costs.

**Q: Do we need a market maker?**

A: No. The Global Unified CEDEX Liquidity Pool serves all issuers across all three modules simultaneously. Protocol-owned. LP burned. No market maker required, no market maker fees, no risk of market maker withdrawal.

### Regulatory

**Q: Is this an STO?**

A: Tokens across all three modules are Digital Securities under SEC Release No. 33-11412 (Category 5). Offerings are conducted under Reg D (US accredited) and Reg S (non-US) exemptions. All investors must be accredited (US) or non-US persons verified by Empire Stock Transfer with appropriate per-module eligibility.

**Q: Who handles investor verification?**

A: Empire Stock Transfer is the sole investor onboarding authority across all three modules. Empire handles KYC (individuals), KYB (entities), AML (Chainalysis KYT + TRM Labs), OFAC/SDN screening, and wallet verification. Per-module wallet eligibility is verified at first transaction in each module — wallets verified for one module are not automatically eligible for another.

**Q: M1 — What if our SEC reporting lapses?**

A: Transfer Hook Control 37 monitors issuer eligibility via the EDGAR oracle. If SEC registration lapses or an enforcement action is detected, transfers may be halted for the affected mint until the condition is resolved. M2 and M3 operate independently of SEC reporting status (their reference oracle is appraisal / reserve attestation, not EDGAR).

**Q: M2 — What happens if our appraiser becomes unavailable?**

A: An alternate appraiser must be registered via 3-of-5 multi-sig governance proposal before the next reappraisal cycle. Until alternate registration, the AppraisalOracle remains current with the last appraisal; if the next reappraisal date passes, Error 6044 triggers (warn-only by default; halt if so configured).

**Q: M3 — What happens if our reserve engineer becomes unavailable?**

A: Critical. An alternate SPE-PRMS engineer must be registered via 3-of-5 multi-sig governance before the `quarters_since_attestation` counter exceeds 2. If the counter reaches 3 before alternate registration, Error 6045 triggers and ALL transfers halt — no override exists. Onboarding includes explicit planning for engineer continuity.

### Technical

**Q: Do we need blockchain developers?**

A: No. The platform handles all blockchain infrastructure. The issuer's technical involvement is zero — you provide corporate authorization and the backing instrument; the platform provides the technology.

**Q: Can someone copy our token on another platform?**

A: Not on CEDEX. Token creation across all three modules requires Empire Stock Transfer KYC/KYB verification AND a custody deposit AND module-specific oracle initialization. Copycat deployment is structurally impossible because token creation requires on-chain issuer verification. On external platforms, anyone can create a token with any name — this is why CEDEX is the only official venue.

**Q: What is the holding period?**

A: US accredited investors (Reg D): 6 months under Rule 144. Non-US investors (Reg S): 12 months. Enforced on-chain by Transfer Hook Control 24 — uniform across all three modules. No early unlock. No exceptions. The timer starts at token delivery and is recorded in the investor's HoldingPeriodAccount PDA.

**Q: What is the difference between baseline controls and module-conditional checks?**

A: The 42 baseline Transfer Hook controls run on every transfer across all three modules (custody verification, sanctions screening, position limits, holding period, etc.). On top of those, three module-conditional checks run only for the relevant module: Error 6043 (M1 Common B authorization), Error 6044 (M2 appraisal staleness), Error 6045 (M3 reserve attestation freshness). The module-conditional check is selected by the `module` discriminator on `SecurityConfig`.

---

## Related Documentation

- [[Smart Contract Reference V10](https://claude.ai/chat/Smart-Contract-Reference)](Smart-Contract-Reference) — Technical details of token minting and Transfer Hook initialization
- [[SDK Reference V10](https://claude.ai/chat/SDK-Reference)](SDK-Reference) — Module-aware client interface for issuer-side integrations
- [[CEDEX API Reference V10](https://claude.ai/chat/CEDEX-API-Reference)](CEDEX-API-Reference) — Trading API for institutional integrations
- [[Security Model V10](https://claude.ai/chat/Security-Model)](Security-Model) — Threat model and investor protection architecture
- [[Architecture Decision Records V10](https://claude.ai/chat/Architecture-Decisions)](Architecture-Decisions) — Including ADR-011 (Three-Module Architecture)
- [[Deployment Guide V10](https://claude.ai/chat/Deployment-Guide)](Deployment-Guide) — Module-aware mint initialization (issuer-side reference)
- [[Whitepaper V10 Section 1](https://claude.ai/chat/Whitepaper-V10)](Whitepaper-V10) — Platform overview and three-module token lifecycle
- [[Whitepaper V10 Section 10](https://claude.ai/chat/Whitepaper-V10)](Whitepaper-V10) — Regulatory compliance architecture
- [[Whitepaper V10 Sections 13–15](https://claude.ai/chat/Whitepaper-V10)](Whitepaper-V10) — Module 1 / 2 / 3 deep dives

---

*RWA Tokens Issuer Onboarding Technical Guide · V10.0 · May 2026 · Groovy Company, Inc.*

*Contact: Issuer Services · issuers@rwatokens.net*