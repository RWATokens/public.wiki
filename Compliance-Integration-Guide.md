<html><head></head><body><h1>RWA Tokens Compliance Integration Guide</h1>
<p><strong>Regulatory Mapping · BSA/AML Program · On-Chain Verification · Module-Specific Tokenization Compliance</strong></p>
<p>Technical compliance reference for compliance officers, institutional risk teams, legal counsel evaluating the platform, and auditors verifying regulatory alignment. This document maps every regulatory obligation to the specific on-chain control or off-chain procedure that satisfies it — with verification commands an auditor can execute independently — and details the compliance differences between the three asset modules: Equities, Real Estate, and CORECM (Carbon Ore, Rare Earth &amp; Critical Minerals).</p>
<blockquote>
<p><strong>Naming convention.</strong> This guide uses "RWA Tokens" for the platform (rwatokens.net) and "CEDEX" for the trading venue (cedex.market). CEDEX is a non-exchange Automated Market Maker (AMM) trading venue — it is not a national securities exchange, an Alternative Trading System (ATS), or a broker-dealer. This distinction is the foundation of the No-Action Letter Position I and is reflected in every compliance claim in this guide [1][2].</p>
</blockquote>
<hr>
<h2>Table of Contents</h2>
<ol>
<li>Regulatory Framework</li>
<li>Category 1 Model B Requirements</li>
<li>The 42 Transfer Hook Controls — Regulatory Mapping</li>
<li>Empire Stock Transfer Compliance Architecture</li>
<li><strong>Module 1 — Equity Tokenization Compliance</strong> (OTC Microcap, NASDAQ, AMEX, TSX, Global Exchanges)</li>
<li><strong>Module 2 — Real Estate Tokenization Compliance</strong> (Per-Asset SPV Architecture)</li>
<li><strong>Module 3 — CORECM Tokenization Compliance</strong> (Strategic Minerals Supply Chain)</li>
<li>Cross-Module Comparison Matrix</li>
<li>BSA / AML Program</li>
<li>OFAC Sanctions Program</li>
<li>Holding Period Enforcement</li>
<li>Investor Eligibility</li>
<li>Record Keeping and Audit Trail</li>
<li>Protective Conversion</li>
<li>On-Chain Compliance Verification</li>
<li>Institutional Due Diligence Checklist</li>
<li>Regulatory Contact Matrix</li>
<li>References</li>
</ol>
<hr>
<h2>1. Regulatory Framework</h2>
<h3>1.1 Governing Authorities</h3>

Authority | Jurisdiction | Platform Relevance
-- | -- | --
SEC | Federal securities law | Release No. 33-11412 [1]; Category 1 Model B; Reg D, Reg S, Reg CF; Form D; beneficial ownership
FinCEN | Bank Secrecy Act / AML | BSA program, SAR/CTR filing, CIP, beneficial ownership (CDD Rule, CTA)
OFAC | Sanctions enforcement | SDN list screening; comprehensively sanctioned jurisdictions; secondary sanctions
CFTC | Commodities, derivatives | CFTC Letters 25-39 and 26-05 alignment for ST22 architecture; tokenized commodity oversight
State securities regulators | Blue Sky laws | State notice filings per Reg D Rule 503
Wyoming Secretary of State | Groovy Company, Inc. domicile | Wyoming Business Corporation Act (W.S. 17-16-101 et seq.); Digital Asset Statute (W.S. 34-29-101 et seq.)
Issuer states of incorporation | Corporate governance | Certificate of Designation filing; Common Class B share class authorization
MSHA (CORECM only) | Mine Safety and Health | Federal Mine Safety and Health Act of 1977 reporting and compliance
CFIUS (CORECM only, foreign investors) | National security review | 31 CFR Part 800; Defense Production Act Title VII §721
State Real Estate Commissions (Module 2 only) | Real property | Title transfer, real property law, broker licensure


<hr>
<h2>18. References</h2>
<ul>
<li>[1] U.S. Securities and Exchange Commission and U.S. Commodity Futures Trading Commission. <em>Joint Release Nos. 33-11412 and 34-105020 — Project Crypto.</em> March 17, 2026.</li>
<li>[2] U.S. Securities and Exchange Commission. <em>Joint Staff Statement on Tokenized Securities.</em> January 28, 2026.</li>
<li>[3] ERC-3643 Association. <em>T-REX Standard.</em> https://www.erc3643.org/ (compared natively against the 42 Transfer Hook control set; ERC-3643 satisfies 3 of 7 Category 1 Model B requirements at the runtime layer; ST22 satisfies 7 of 7).</li>
<li>[4] SEC v. Telegram Group Inc., 448 F. Supp. 3d 352 (S.D.N.Y. 2020); In re BlockFi Lending LLC; In re Kraken (re: staking) — pattern of platform-operator pressure points addressed by 42-control immutability.</li>
<li>[5] Nevada Revised Statutes Chapter 92A — Mergers, Conversions, Exchanges, and Domestications. NRS §§ 92A.105, 92A.120, 92A.130 (Plan of Conversion mechanics).</li>
<li>[6] U.S. Geological Survey. <em>2022 Final List of Critical Minerals.</em> 87 Fed. Reg. 10381 (Feb. 24, 2022).</li>
<li>[7] U.S. Department of the Treasury, Office of Investment Security. <em>CFIUS Regulations Pertaining to Certain Investments in the United States by Foreign Persons.</em> 31 CFR Part 800.</li>
<li>[8] Securities Act of 1933, 15 U.S.C. §77a <em>et seq.</em></li>
<li>[9] Securities Exchange Act of 1934, 15 U.S.C. §78a <em>et seq.</em></li>
<li>[10] Bank Secrecy Act, 31 U.S.C. §5311 <em>et seq.</em>; FinCEN regulations at 31 CFR Part 1010.</li>
<li>[11] Wyoming Business Corporation Act, W.S. 17-16-101 <em>et seq.</em>; Wyoming Digital Asset Statute, W.S. 34-29-101 <em>et seq.</em></li>
<li>[12] Defense Production Act of 1950, 50 U.S.C. §4501 <em>et seq.</em>; Title III investment authority at §4533.</li>
<li>[13] Energy Act of 2020, Pub. L. 116-260, Division Z, Title VII Subtitle E (Critical Minerals).</li>
<li>[14] Executive Order 14017, <em>America's Supply Chains.</em> 86 Fed. Reg. 11849 (Feb. 24, 2021).</li>
<li>[15] Inflation Reduction Act of 2022, Pub. L. 117-169, §13401 (Clean Vehicle Credit; critical minerals sourcing).</li>
</ul>
<hr>
<h2>Related Documentation</h2>
<ul>
<li><a href="https://claude.ai/chat/Smart-Contract-Reference">Smart Contract Reference</a> — Transfer Hook control implementations</li>
<li><a href="https://claude.ai/chat/Security-Model">Security Model</a> — Threat model and formal verification</li>
<li><a href="https://claude.ai/chat/Oracle-Integration-Guide">Oracle Integration Guide</a> — Oracle architecture and fail-safes</li>
<li><a href="https://claude.ai/chat/Issuer-Onboarding-Guide">Issuer Onboarding Guide</a> — 9-stage issuer process</li>
<li><a href="https://claude.ai/chat/Empire-Stock-Transfer-Integration">Empire Stock Transfer Integration</a> — Custody and onboarding deep dive</li>
<li><a href="https://claude.ai/chat/Whitepaper-V8">Whitepaper V8 Section 10</a> — Regulatory compliance architecture</li>
</ul>
<hr>
<p><em>RWA Tokens Compliance Integration Guide · Groovy Company, Inc. · CIK 1499275 · Wyoming · Confidential</em></p></body></html># RWA Tokens Compliance Integration Guide

**Regulatory Mapping · BSA/AML Program · On-Chain Verification · Module-Specific Tokenization Compliance**

Technical compliance reference for compliance officers, institutional risk teams, legal counsel evaluating the platform, and auditors verifying regulatory alignment. This document maps every regulatory obligation to the specific on-chain control or off-chain procedure that satisfies it — with verification commands an auditor can execute independently — and details the compliance differences between the three asset modules: Equities, Real Estate, and CORECM (Carbon Ore, Rare Earth & Critical Minerals).

> **Naming convention.** This guide uses "RWA Tokens" for the platform (rwatokens.net) and "CEDEX" for the trading venue (cedex.market). CEDEX is a non-exchange Automated Market Maker (AMM) trading venue — it is not a national securities exchange, an Alternative Trading System (ATS), or a broker-dealer. This distinction is the foundation of the No-Action Letter Position I and is reflected in every compliance claim in this guide [1][2].

---

## Table of Contents

1. Regulatory Framework
2. Category 1 Model B Requirements
3. The 42 Transfer Hook Controls — Regulatory Mapping
4. Empire Stock Transfer Compliance Architecture
5. **Module 1 — Equity Tokenization Compliance** (OTC Microcap, NASDAQ, AMEX, TSX, Global Exchanges)
6. **Module 2 — Real Estate Tokenization Compliance** (Per-Asset SPV Architecture)
7. **Module 3 — CORECM Tokenization Compliance** (Strategic Minerals Supply Chain)
8. Cross-Module Comparison Matrix
9. BSA / AML Program
10. OFAC Sanctions Program
11. Holding Period Enforcement
12. Investor Eligibility
13. Record Keeping and Audit Trail
14. Protective Conversion
15. On-Chain Compliance Verification
16. Institutional Due Diligence Checklist
17. Regulatory Contact Matrix
18. References

---

## 1. Regulatory Framework

### 1.1 Governing Authorities

| Authority | Jurisdiction | Platform Relevance |
|---|---|---|
| **SEC** | Federal securities law | Release No. 33-11412 [1]; Category 1 Model B; Reg D, Reg S, Reg CF; Form D; beneficial ownership |
| **FinCEN** | Bank Secrecy Act / AML | BSA program, SAR/CTR filing, CIP, beneficial ownership (CDD Rule, CTA) |
| **OFAC** | Sanctions enforcement | SDN list screening; comprehensively sanctioned jurisdictions; secondary sanctions |
| **CFTC** | Commodities, derivatives | CFTC Letters 25-39 and 26-05 alignment for ST22 architecture; tokenized commodity oversight |
| **State securities regulators** | Blue Sky laws | State notice filings per Reg D Rule 503 |
| **Wyoming Secretary of State** | Groovy Company, Inc. domicile | Wyoming Business Corporation Act (W.S. 17-16-101 *et seq.*); Digital Asset Statute (W.S. 34-29-101 *et seq.*) |
| **Issuer states of incorporation** | Corporate governance | Certificate of Designation filing; Common Class B share class authorization |
| **MSHA** *(CORECM only)* | Mine Safety and Health | Federal Mine Safety and Health Act of 1977 reporting and compliance |
| **CFIUS** *(CORECM only, foreign investors)* | National security review | 31 CFR Part 800; Defense Production Act Title VII §721 |
| **State Real Estate Commissions** *(Module 2 only)* | Real property | Title transfer, real property law, broker licensure |

### 1.2 Primary Regulatory Citations (All Modules)

| Citation | Date | Relevance |
|---|---|---|
| **SEC Release No. 33-11412** | March 17, 2026 | Joint SEC–CFTC Project Crypto release. Establishes the binding five-category Digital Securities taxonomy. ST22 = Category 5 (Digital Securities). GROO Utility Token = Category 1 (Digital Commodity) or Category 3 (Digital Tool). [1] |
| **Joint Staff Statement on Tokenized Securities** | January 28, 2026 | Defines Category 1 (issuer-sponsored) vs. Category 2 (third-party sponsored). RWA Tokens operates exclusively under Category 1 Model B. [2] |
| **SEC Crypto Task Force directive** | March 30, 2026 | Common Class B shares specified as the sole backing instrument for third-party ST22 tokens. |
| **Securities Act of 1933** | 15 U.S.C. §77a *et seq.* | Registration and exemptions: Reg D (§230.501–506), Reg S (§230.901–905), Reg CF (§227). |
| **Securities Exchange Act of 1934 §17A** | 15 U.S.C. §78q-1 | Transfer agent registration; Empire Stock Transfer compliance basis. |
| **Bank Secrecy Act** | 31 U.S.C. §5311 *et seq.* | AML program, CIP, CTR/SAR filing, recordkeeping. |
| **31 CFR Part 1010** | Ongoing | FinCEN regulations implementing BSA. |
| **Corporate Transparency Act (CTA)** | 31 U.S.C. §5336 | Beneficial ownership reporting (FinCEN BOI). |
| **GENIUS Act** | 2025 | USDC/PYUSD stablecoin settlement framework. All ST22 settlement is in compliant stablecoins. |
| **Wyoming W.S. 34-29-101** *et seq.* | Ongoing | State-law recognition of digital asset transfers as legally effective property transfers. |
| **UCC Article 8** *(§8-102)* | As adopted | Effective entitlement order framework — supports Solana transfer = legal notice. |
| **Rule 144** | 17 CFR §230.144 | Resale restriction (6-month US holding period) enforced by Transfer Hook Control 24. |
| **Form D** | 17 CFR §239.500 | Filed within 15 days of first sale for each Reg D issuance. |

### 1.3 Module-Specific Citations (Summary)

| Module | Additional Citations |
|---|---|
| **Module 1 — Equities** | OTC Markets Group Rule 144 / OTCID tier rules; Exchange Act §15c2-11 (broker-dealer publication of quotations); FINRA Rule 6432; CFTC Letter 26-05 |
| **Module 2 — Real Estate** | NRS Chapter 92A (Nevada conversion of LLC to corporation); FIRPTA (Foreign Investment in Real Property Tax Act, 26 U.S.C. §897); state real estate transfer statutes; HUD/RESPA where applicable |
| **Module 3 — CORECM** | USGS 2022 Final List of Critical Minerals (50 minerals); DOE Critical Materials Strategy; Section 232 Trade Expansion Act of 1962 (19 U.S.C. §1862); Defense Production Act Title III (50 U.S.C. §4533); EO 14017 (America's Supply Chains, Feb. 24, 2021); Energy Act of 2020 (Title VII Subtitle E); IRA §13401 critical minerals provisions; CFIUS (31 CFR Part 800); EAR (15 CFR Part 730); ITAR where applicable (22 CFR Parts 120–130) |

---

## 2. Category 1 Model B Requirements

Per the January 28, 2026 Joint Staff Statement [2], **Category 1 Model B** is the only tokenization model in which the platform operator does *not* introduce counterparty risk. The five Model B requirements and how RWA Tokens satisfies each:

| Req. | Requirement | Implementation |
|---|---|---|
| **1** | Direct issuer authorization (no third-party wrapper) | Issuer (or, for Module 2, the issuer-controlled SPV) authorizes Common Class B via Board Resolution + Certificate of Designation filed with state of incorporation. |
| **2** | Official shareholder register includes DLT record | Empire Stock Transfer Master Securityholder File (MSF) integrates Solana wallet addresses as the authoritative register. Token transfer = legal notification under Wyoming W.S. 34-29-101 and UCC §8-102. |
| **3** | 1:1 backing verifiable on-chain | Empire Stock Transfer Ed25519 custody oracle attests common_b_balance vs. token_supply every Solana slot (~400ms). Discrepancy halts all transfers via Control 23. |
| **4** | Qualified custodian | Empire Stock Transfer — SEC §17A-registered transfer agent since 2006, 530+ public companies served. |
| **5** | Investor verification by regulated entity (not platform operator) | Empire is the **sole** investor onboarding authority. All KYC, KYB, AML, OFAC/SDN, and KYW (Know Your Wallet) verification is performed by Empire — not by Groovy Company, Inc. or any RWA Tokens application. |

**Why this matters:** ERC-3643 implementations score 3/7 natively against these requirements (the standard delegates four of them to off-chain enforcement that DEXs disable). ST22 on SPL Token-2022 with Transfer Hooks scores 7/7 — every requirement is enforced inside the Solana runtime by validators, not by application-layer logic [3].

---

## 3. The 42 Transfer Hook Controls — Regulatory Mapping

All 42 controls are immutable. They cannot be altered, suspended, or bypassed by Groovy Company, Inc., Empire Stock Transfer, governance vote, or any combination. This is a regulatory design choice: it eliminates the "platform operator was pressured/compromised/incentivized" failure mode that has appeared in every tokenization enforcement action to date [4].

### 3.1 Custody Verification (CV-01–CV-06)

| Control | Function | Regulatory Basis | Error |
|---|---|---|---|
| **CV-01** | Verify Empire custody account balance every ~400ms | Category 1 Model B Req. 3 | 6001 |
| **CV-02** | 1:1 ratio — token supply ≤ custodied Common B per transfer | Category 1 Model B Req. 3 | 6002 |
| **CV-03** | Empire §17A registration confirmation | Exchange Act §17A | 6001 |
| **CV-04** | Ed25519 oracle signature verification per slot | Cryptographic integrity | 6038 |
| **CV-05** | Clear ownership chain (custody → MSF → wallet) | Category 1 Model B Req. 5 | 6001 |
| **CV-06** | Wallet registered in Empire MSF under UCC Article 8 | Category 1 Model B Req. 2 | 6002 |

### 3.2 Investor Verification (IV-07–IV-14)

| Control | Function | Regulatory Basis | Error |
|---|---|---|---|
| **IV-07** | Block unverified wallets — Empire KYC required | BSA CIP (31 CFR §1020.220) | 6003 |
| **IV-08** | Block non-accredited under Reg D / non-Reg S under Reg S | Securities Act §4(a)(2); Reg D Rule 501 | 6003 |
| **IV-09** | AML risk scoring — Chainalysis KYT + TRM Labs | BSA (31 U.S.C. §5318); 31 CFR §1010.210 | 6006 |
| **IV-10** | Verified identity linked to wallet | BSA CIP; FinCEN CDD Rule | 6003 |
| **IV-11** | Block prohibited jurisdictions (comprehensively sanctioned) | OFAC (31 CFR Parts 510, 515, 542, 560, 589) | 6003 |
| **IV-12** | Block minors from all trading | State securities laws; platform policy | 6003 |
| **IV-13** | Track investor classification (accredited, institutional, non-US) | Reg D Rule 501; Reg S | 6003 |
| **IV-14** | Re-verification when KYC/accreditation expires | BSA ongoing CDD; FinCEN CDD Rule | 6003 |

### 3.3 Position Limits (PL-15–PL-19)

| Control | Function | Regulatory Basis | Error |
|---|---|---|---|
| **PL-15** | Wallet whitelist — Empire MSF registration required | Exchange Act §17A | 6004 |
| **PL-16** | Wallet concentration ≤4.99% of supply | Exchange Act §9, §10 (manipulation) | 6020 |
| **PL-17** | Velocity limit — 50 tx/hour max per wallet | Wash trading prevention | 6022 |
| **PL-18** | Cross-wallet clustering detection | Coordinated activity detection | 6023 |
| **PL-19** | Cumulative position tracking | Beneficial ownership monitoring | 6020 |

### 3.4 Circuit Breakers (CB-20–CB-23)

| Control | Function | Regulatory Basis | Error |
|---|---|---|---|
| **CB-20** | Halt on >10% price move in 5 min — 15-min cooldown | NYSE Rule 80B equivalent | 6005 |
| **CB-21** | Block single trade with >2% TWAP impact | SEC market manipulation prevention | 6021 |
| **CB-22** | Velocity limit enforcement | Flash crash prevention | 6022 |
| **CB-23** | Halt all trading if custody oracle fails | Fail-safe — data integrity | 6002/6038 |

### 3.5 Holding Period Enforcement (HP-24–HP-29)

| Control | Function | Regulatory Basis | Error |
|---|---|---|---|
| **HP-24** | Rule 144 (6 months, US) / Reg S (12 months, non-US) | Rule 144 (17 CFR §230.144); Reg S (§230.903) | 6024 |
| **HP-25** | Jurisdiction flag verification | Reg S Category 1 (non-reporting issuers) | 6024 |
| **HP-26** | Purchase timestamp immutability | Securities Act (no backdating) | — |
| **HP-27** | Timer cannot be shortened by governance | Statutory minimum enforcement | — |
| **HP-28** | Per-investor-mint tracking (one HoldingPeriodAccount per pair) | Individual investor compliance | — |
| **HP-29** | Reg S US person check during 12-month compliance | Reg S §230.903(b) — flowback prevention | 6024 |

### 3.6 Sanctions Compliance (SC-30–SC-34)

| Control | Function | Regulatory Basis | Error |
|---|---|---|---|
| **SC-30** | Exact wallet match against SDN list | OFAC SDN screening (50 Fed. Reg. 5342) | 6003/6004 |
| **SC-31** | Fuzzy entity name matching | OFAC name-matching guidance | 6003/6004 |
| **SC-32** | 2-hop transaction graph clustering | OFAC secondary sanctions, proxy detection | 6003/6004 |
| **SC-33** | Continuous re-screening (every transfer) | OFAC ongoing screening | 6005 |
| **SC-34** | Blacklist enforcement — confirmed matches permanent | OFAC blocking | 6003 |

### 3.7 Protective Conversion (PC-35–PC-38)

| Control | Trigger | Action | Regulatory Basis |
|---|---|---|---|
| **PC-35** | Issuer (or SPV) bankruptcy filing | Auto-convert Common B to common stock | Certificate of Designation |
| **PC-36** | SEC enforcement action / criminal indictment | Auto-conversion | Investor protection |
| **PC-37** | Loss of Empire Stock Transfer services | Auto-conversion | §17A continuity |
| **PC-38** | Material breach of tripartite agreement | Conversion at platform + Empire discretion | Contract enforcement |

### 3.8 Record Keeping & Governance (RK-39–REG-42)

| Control | Function | Regulatory Basis | Error |
|---|---|---|---|
| **RK-39** | Immutable on-chain compliance audit trail per transfer | BSA recordkeeping (31 CFR §1010.410); Securities Act | — |
| **RK-40** | Hash chain verification of audit record integrity | Data integrity | — |
| **GOV-41** | Controlled migration — 4-of-7 multisig + 48h timelock | Governance protocol | 6041 |
| **REG-42** | Regulatory compliance freeze — 3-of-5 multi-sig, no timelock | Legal Counsel + court order | 6042 |

**Regulatory-to-control mapping at a glance:**

| Regulatory Requirement | Satisfied By | Controls |
|---|---|---|
| Accredited verification (Reg D) | Empire whitelist verification per transfer | IV-07–IV-14 |
| Rule 144 6-month holding (US) | On-chain enforcement | HP-24 |
| Reg S 12-month compliance (non-US) | On-chain enforcement | HP-24, HP-29 |
| OFAC SDN screening | Real-time screening per transfer | SC-30–SC-34 |
| BSA AML monitoring | Risk scoring per transfer | IV-09, IV-10 |
| Wallet whitelist (Empire-verified) | Wallet authorization gate | PL-15 |
| Concentration limits | Maximum holding enforcement | PL-16–PL-19 |
| Circuit breakers (manipulation) | Velocity/volume controls | CB-20–CB-23 |
| 1:1 custody attestation (Model B) | Oracle every ~400ms | CV-01–CV-06 |
| Regulatory freeze | Legal Counsel + 3-of-5 multi-sig | REG-42 |

---

## 4. Empire Stock Transfer Compliance Architecture

### 4.1 Empire's Dual Role (ST22 Issuances Only)

| Role | Scope | Regulatory Basis |
|---|---|---|
| **Qualified Custodian** | Holds all Common Class B shares in irrevocable, perpetual custody. Maintains MSF. Ed25519 attestation every ~400ms. | Exchange Act §17A; SEC custody requirements |
| **Sole ST22 Issuer-Onboarding Authority** | KYC, KYB, AML (Chainalysis KYT + TRM Labs), OFAC/SDN, accreditation, KYW | BSA CIP (31 CFR §1020.220); FinCEN CDD/Beneficial Ownership Rules |

> **Scope clarification.** Empire Stock Transfer is the transfer agent and onboarding authority **only for the ST22 program**. Empire is **not** the common-stock transfer agent for Groovy Company, Inc. (GROO) or for Pineapple Express Cannabis Company (PNXP). GROO's common-stock TA is **Pacific Stock Transfer** (Las Vegas, NV); PNXP's common-stock TA is **VStock Transfer** (Westwood, NJ). Any reference to "the transfer agent" in this guide means Empire **only** when discussing ST22 mechanics.

### 4.2 Empire Verification Types

| Verification | Individual (KYC) | Entity (KYB) |
|---|---|---|
| **Identity** | Government photo ID, name, DOB, SSN/ITIN | Formation docs, registration number, EIN |
| **Address** | Residential proof | Principal business address |
| **Accreditation** | $200K+ income / $300K joint, $1M+ net worth (excl. residence), Series 7/65/82 | $5M+ assets, or all equity owners accredited |
| **Beneficial Ownership** | N/A | UBO at ≥25% (FinCEN CDD + CTA BOI) |
| **OFAC** | SDN check (3-layer) | SDN check + entity officer/director check |
| **AML** | Chainalysis KYT + TRM Labs wallet risk score | Same + entity risk assessment |
| **Wallet (KYW)** | Solana address linked via Ed25519 challenge | Same — per authorized signer |

### 4.3 Conflict of Interest Disclosure

Patrick Mokros (COO of Groovy Company, Inc.) is the founder of Empire Stock Transfer. This relationship is governed by **Board Resolution No. 2026-BR-003** (Special Meeting, March 31, 2026) and the related-party disclosure framework in the RWA Tokens Related Party Policy. The conflict is disclosed in all issuer-facing tripartite agreements and in every Form D filing.

---

## 5. Module 1 — Equity Tokenization Compliance

### 5.1 Asset Class Scope

Module 1 tokenizes equity from companies trading on:

| Exchange Tier | Examples | Tokenization Eligibility |
|---|---|---|
| **OTC Markets Expert Market** | Companies without 15c2-11 broker-dealer publication | Eligible — high IDOS priority |
| **OTC Markets Pink (Limited / No Information)** | OTCID tier (formerly "Pink Current") | Eligible — standard onboarding |
| **OTCQB / OTCQX** | SEC-reporting tiers | Eligible — accelerated due diligence (EDGAR data feed) |
| **NASDAQ (all tiers)** | Capital Market, Global Market, Global Select | Eligible — full SEC reporting |
| **NYSE / NYSE American** | Listed companies | Eligible — full SEC reporting |
| **AMEX** *(legacy reference)* | Now NYSE American | See above |
| **TSX / TSX Venture** | Toronto Stock Exchange | Eligible under Reg S; FINTRAC alignment for AML |
| **Foreign exchanges** | LSE, ASX, JSE, etc. | Eligible under Reg S; jurisdiction-specific KYC overlay required |

> **Why list-listed companies tokenize.** A NASDAQ-listed company is already SEC-reporting and exchange-traded — but its float is often dominated by retail brokerage routing, not a permanent on-chain market. Tokenizing a Common Class B tranche on the platform creates 24/7 global access without disturbing the underlying common-stock float, while preserving full §17A custody and Reg D/Reg S exemption posture. This is why Module 1 is not exclusive to OTC microcap.

### 5.2 Issuer Corporate Prerequisites

| Step | Requirement | Citation |
|---|---|---|
| 1 | Active corporate entity in good standing | State corporation law |
| 2 | Board Resolution authorizing Common Class B issuance | Issuer's bylaws |
| 3 | Certificate of Designation filed with **issuer's state of incorporation** (NOT Wyoming) | State corporation law |
| 4 | Shareholder approval if required by articles | State corporation law |
| 5 | Bad actor check per Reg D Rule 506(d) | 17 CFR §230.506(d) |
| 6 | Tripartite Agreement: Issuer + Groovy Company, Inc. + Empire Stock Transfer | Contract law |
| 7 | Reg D / Reg S / Reg CF offering documents | Securities Act |
| 8 | Form D filed within 15 days of first sale | 17 CFR §239.500 |
| 9 | State Blue Sky notice filings | Reg D Rule 503 |

### 5.3 Compliance Flow — Module 1

```
Issuer Board Resolution
  → Certificate of Designation (issuer's state)
  → Tripartite Agreement signed
  → Common Class B shares deposited at Empire (irrevocable custody)
  → CUSIP assigned (Empire coordinates)
  → Custody Oracle Ed25519 key registered
  → ST22 Mint creation (SPL Token-2022)
  → Transfer Hook attached IRREVERSIBLY (cannot be detached — SPL Token-2022 standard property)
  → SecurityConfig initialized with all 42 controls active
  → Reg D + Reg S + Reg CF offering opens
  → Investor onboarding (Empire — KYC/KYB/AML/OFAC/KYW)
  → Stablecoin settlement (USDC/PYUSD per GENIUS Act)
  → Token delivery → HoldingPeriodAccount initialized (HP-24)
  → CEDEX pool creation (LP tokens burned at inception — withdrawal impossible)
  → 24/7 secondary trading on cedex.market
```

### 5.4 Module 1 Holding Period Specifics

| Investor Class | Holding Period | Control | Reference |
|---|---|---|---|
| Reg D US accredited (non-affiliate) | 6 months from purchase | HP-24 | Rule 144(d)(1)(i) |
| Reg D US accredited (affiliate ≥10%) | 6 months + Rule 144(e) volume limits | HP-24 + IV-13 | Rule 144(e) |
| Reg S non-US (non-reporting issuer) | 12 months distribution compliance period | HP-24 (Reg S flag) + HP-29 | Reg S §230.903(b)(3) |
| Reg S non-US (reporting issuer) | 6 months | HP-24 (Reg S flag) | Reg S §230.903(b)(2) |
| Reg CF retail | 12 months from purchase | HP-24 | Rule 502(d) of Reg CF |

### 5.5 Module 1 — What Issuers Do Not Need

Issuers do not need: blockchain expertise, smart contract development capability, market-maker engagement, liquidity provider negotiations, or exchange-listing fees. The platform supplies all technical infrastructure; the issuer supplies corporate authorization and the underlying Common Class B securities.

---

## 6. Module 2 — Real Estate Tokenization Compliance

### 6.1 Why Real Estate Cannot Be Tokenized Directly

The 1:1 backing requirement of Category 1 Model B Req. 3 requires that the token represent a *security* held in custody at Empire under §17A. A deed to real property is not a security and cannot be held in §17A custody. Therefore, Module 2 always tokenizes the **equity of a special purpose entity (SPE) that owns the real property** — never the real property itself. This is consistent with Reg D §3(a)(10) interpretive guidance and standard DST/REIT structuring.

### 6.2 Mandatory SPE Structure: Nevada Corporation, Not LLC

| Issue | LLC Treatment | Corporation Treatment | Module 2 Requirement |
|---|---|---|---|
| Equity instrument | Membership interests (units) | Shares of stock | **Shares of stock** |
| Federal tax | Default partnership (K-1 pass-through) | Default C-corp | C-corp (or REIT election) |
| Securities Act treatment | Generally a security (Williamson v. Tucker) | Always a security | Either qualifies, but the 1:1 token-to-share ratio requires named "shares" |
| §17A custody | Memberships are not standard certificated equity | Stock certificates are standard custodied securities | Stock certificates required |
| State-law conversion | Not pre-converted | Already a corporation | LLC must convert |

**Why Nevada specifically.** Nevada has the most permissive entity-conversion statute for tokenization purposes: **NRS Chapter 92A** (§§ 92A.105 *et seq.*) permits a single-step plan of conversion from LLC to corporation that preserves the entity's EIN, liability shield, and asset title — no asset transfer is required, which avoids triggering real property transfer tax in most jurisdictions and avoids title insurance lapses [5]. Delaware permits the same conversion but typically has higher franchise tax exposure for SPEs that hold appreciated real property.

### 6.3 Module 2 Pre-Tokenization Workflow

```
Step 1 — Entity Formation or Conversion
  IF SPE is already a Nevada corporation → proceed to Step 2
  IF SPE is a Nevada LLC → execute Plan of Conversion under NRS 92A.105
    ├─ Adopt Articles of Conversion
    ├─ File Articles of Incorporation with NV SOS
    ├─ File Articles of Conversion with NV SOS
    ├─ Update title insurance binder (no transfer; same entity)
    ├─ Update lender consents (no transfer; same entity)
    └─ Confirm EIN persistence (IRS Form 8832 not required)
  IF SPE is a non-Nevada entity → domesticate to Nevada first, then convert

Step 2 — Property Title Verification
  ├─ Title commitment (no exceptions affecting transfer)
  ├─ Survey (current)
  ├─ Property tax current
  └─ Appraisal (independent — required, no exceptions)

Step 3 — Common Class B Authorization
  ├─ Board Resolution
  ├─ Certificate of Designation filed with NV SOS
  ├─ Number of Common B shares = appraised property equity / per-share value
  └─ Tripartite Agreement signed

Step 4 — Empire Custody Deposit
  ├─ Common B share certificates deposited
  ├─ MSF entry created
  └─ Ed25519 oracle key registered

Step 5 — ST22 Mint + Transfer Hook (same as Module 1)

Step 6 — Reg D / Reg S Offering (FIRPTA verification for non-US investors)

Step 7 — CEDEX Listing
```

### 6.4 Module 2 — Additional Compliance Layers

| Layer | Citation | Implementation |
|---|---|---|
| **FIRPTA** (Foreign investors) | 26 U.S.C. §897; 26 CFR §1.1445 | Empire collects W-8BEN/W-8BEN-E from non-US investors. Withholding handled at distribution, not at token transfer. |
| **State real property transfer tax** | Per state | NRS 92A conversion does NOT trigger transfer tax (no change in title). New equity issuance to investors does not transfer real property. |
| **Title insurance** | ALTA forms | Title binder must remain in force through tokenization. Conversion does not lapse coverage if executed under NRS 92A. |
| **Mortgage/lender consents** | Loan documents | Most institutional loans require lender consent for change of control; Common B issuance may or may not trigger. Counsel review per loan. |
| **REIT election** *(optional)* | 26 U.S.C. §856 | If 5/50 rule satisfiable, REIT election permits dividend deductibility. Controls 13–14 enforce 5/50 by tracking ≥10% beneficial owners. |
| **Securities-property dual nature** | SEC v. Lauer, 52 F.3d 667 | Cannot tokenize an asset (real property is not a security); must tokenize equity in entity holding the asset. |

### 6.5 Module 2 — On-Chain Impact

The 42 controls are unchanged. The mint and Transfer Hook are identical to Module 1. The compliance differentiator is **off-chain** — at the SPE formation, conversion, custody-deposit, and FIRPTA-withholding layers. A real estate ST22 token transfers exactly like a Module 1 equity ST22 token; investors do not interact with title or deeds — they hold shares of a Nevada corporation whose only business is owning the property.

---

## 7. Module 3 — CORECM Tokenization Compliance

### 7.1 Asset Scope

CORECM = **C**arbon **O**re, **R**are **E**arth, and **C**ritical **M**inerals. The asset class is the equity of US-domiciled (or US-friendly jurisdiction) entities engaged in mining, processing, recycling, distribution, or strategic stockpiling of materials on the **USGS 2022 Final List of Critical Minerals** (50 minerals) [6] or the **DOE Critical Materials Strategy** medium- and long-term lists. Examples: lithium, cobalt, nickel, graphite, manganese, neodymium, praseodymium, dysprosium, terbium, gallium, germanium, indium, tellurium, scandium, yttrium, antimony, beryllium, bismuth, cesium, fluorspar, hafnium, niobium, platinum-group metals, rhenium, rubidium, samarium, tantalum, tin, titanium, tungsten, vanadium, zirconium, and others.

### 7.2 National Security Compliance Overlay

This is the principal compliance differentiator from Modules 1 and 2. CORECM issuers operate in a sector with explicit national security designation under multiple authorities:

| Authority | Citation | Module 3 Implication |
|---|---|---|
| **USGS Critical Minerals List** | 87 Fed. Reg. 10381 (Feb. 24, 2022) | Establishes the 50-mineral universe. Determines IRA §13401 eligibility, DPA Title III investment, and Section 232 review scope. |
| **DOE Critical Materials Strategy** | Energy Act of 2020, Title VII Subtitle E | Medium- and long-term lists; informs DOE loan authority and grant eligibility. |
| **Section 232, Trade Expansion Act of 1962** | 19 U.S.C. §1862 | Permits POTUS to impose tariffs/quotas on imports threatening national security. Active proceedings affect CORECM pricing. |
| **Defense Production Act Title III** | 50 U.S.C. §4533 | Federal investment authority for domestic critical minerals capacity. DPA Title III awards may flow to ST22 issuers. |
| **EO 14017 — America's Supply Chains** | Feb. 24, 2021 | Federal supply-chain assessment driving demand for domestic CORECM. |
| **Inflation Reduction Act §13401** | 26 U.S.C. §30D(e) | Clean vehicle credit requires applicable percentage of critical minerals from US/FTA partner sources. ST22 issuers in the supply chain benefit. |
| **CFIUS** | 31 CFR Part 800 | Foreign person acquisition of ≥10% of a CORECM ST22 issuer = covered transaction. Mandatory filing in some cases. |
| **Export Administration Regulations (EAR)** | 15 CFR Part 730 *et seq.* | Some CORECM materials/processes are dual-use export-controlled. |
| **ITAR** *(if applicable)* | 22 CFR Parts 120–130 | Defense article materials require DDTC registration. Excluded from ST22 program absent specific authorization. |
| **Federal Mine Safety and Health Act** | 30 U.S.C. §801 *et seq.* | MSHA reporting, citation history reviewed in due diligence. |
| **NEPA / Clean Water Act / Clean Air Act** | 42 U.S.C. §4321; 33 U.S.C. §1251; 42 U.S.C. §7401 | Permitting status reviewed in due diligence. |

### 7.3 CFIUS Pre-Onboarding Screen — Required for CORECM

Standard Empire OFAC/SDN screening (Controls 30–34) is necessary but not sufficient for Module 3. Each CORECM issuance adds a pre-mint CFIUS screen:

```
For each CORECM ST22 issuance:

  Step A — Issuer-side CFIUS profile assembly
    ├─ Identify all foreign persons with ≥5% beneficial ownership
    ├─ Identify all foreign-government investors (any %)
    ├─ Identify board seats held by foreign nationals
    └─ Confirm no covered "TID US Business" status without filing

  Step B — Investor-side CFIUS pre-screen (every Reg S subscription)
    ├─ Country-of-control determination (not just citizenship)
    ├─ Apply 31 CFR §800.244 "foreign person" test
    ├─ Apply §800.219 "covered investment" test
    └─ If covered → CFIUS mandatory declaration before token delivery

  Step C — Ongoing monitoring
    ├─ Control PL-19 cumulative position tracking flags any aggregation ≥5%
    ├─ KYC re-verification (Control IV-14) refreshes CFIUS screen annually
    └─ Wallet clustering (Control PL-18) detects coordinated foreign acquisition
```

> **Why this is layered above the standard 42 controls.** CFIUS jurisdiction is triggered by control or covered investment, not by sanctions list membership. A non-SDN, fully-KYC'd Cayman fund may still trigger CFIUS if backed by a foreign government wealth fund that crosses the §800.244 threshold. The standard OFAC pipeline does not catch this. Module 3 adds a beneficial-ownership-tracing layer that does [7].

### 7.4 Beneficial Ownership Disclosure — Heightened for Module 3

| Requirement | Threshold | Citation |
|---|---|---|
| FinCEN CDD Rule | UBO ≥25% | 31 CFR §1010.230 |
| FinCEN BOI under CTA | UBO ≥25% or substantial control | 31 U.S.C. §5336 |
| **CORECM-specific (platform overlay)** | UBO ≥5% — disclosure required | Internal policy; CFIUS proxy |
| **CORECM foreign-government investor** | Any % | CFIUS §800.244 |

### 7.5 Module 3 — On-Chain Impact

The 42 controls are unchanged. The mint, Transfer Hook, and on-chain enforcement are identical to Modules 1 and 2. Module 3 adds:

- A **pre-mint CFIUS clearance gate** at issuer onboarding (off-chain).
- A **per-subscription CFIUS pre-screen** in the Empire onboarding portal for any Reg S investor whose disclosed beneficial-ownership chain includes any non-US person ≥5% (off-chain; results recorded in MSF).
- **Continuous monitoring** through PL-18 (cross-wallet clustering) and PL-19 (cumulative position tracking), which surface concerted-action concerns to the BSA/AML Officer.
- **Export control screening** (EAR/ITAR) for any issuer whose underlying business handles dual-use materials.

A Module 3 ST22 token transfers exactly like a Module 1 token at runtime; the differentiation is in due-diligence depth and pre-onboarding clearance, not in on-chain logic.

---

## 8. Cross-Module Comparison Matrix

| Dimension | Module 1 — Equities | Module 2 — Real Estate | Module 3 — CORECM |
|---|---|---|---|
| **Underlying asset** | Issuer's existing equity | Real property held by SPE | Issuer's existing equity (mining/processing/recycling/distribution operator) |
| **Token-backing instrument** | Common Class B | Common Class B of Nevada corporation SPE | Common Class B |
| **Issuer entity type** | Existing corporation | **Must be Nevada corporation** (LLC must convert under NRS 92A.105) | Existing corporation, US or US-FTA-aligned domicile |
| **Custody (§17A)** | Empire Stock Transfer | Empire Stock Transfer | Empire Stock Transfer |
| **42 controls** | All 42 | All 42 | All 42 |
| **Holding periods** | Rule 144 / Reg S | Rule 144 / Reg S | Rule 144 / Reg S |
| **Standard exemptions** | Reg D, Reg S, Reg CF | Reg D, Reg S, Reg CF | Reg D, Reg S, Reg CF |
| **Additional pre-mint diligence** | 9-stage standard | + Title commitment, survey, appraisal, lender consents, NRS 92A conversion | + USGS list confirmation, MSHA history, NEPA permits, CFIUS profile, EAR/ITAR screen |
| **FIRPTA withholding** | N/A | **Required** for foreign investors | N/A |
| **CFIUS pre-screen** | N/A (general) | N/A (typically) | **Required** per subscription |
| **Beneficial ownership threshold** | 25% (FinCEN) | 25% (FinCEN); 5/50 if REIT | **5%** (platform overlay above FinCEN) |
| **Tax structure** | C-corp standard | C-corp or REIT election | C-corp standard |
| **State filing for Cert. of Designation** | Issuer's state of incorporation | **Nevada SOS** | Issuer's state of incorporation |
| **Dispositive on-chain difference** | None | None | None |
| **Dispositive off-chain difference** | None | SPE conversion + property diligence | National security overlay |

---

## 9. BSA / AML Program

### 9.1 Five Pillars (31 CFR §1010.210)

| Pillar | Implementation |
|---|---|
| **Internal controls** | 42 Transfer Hook controls + Chainalysis KYT + TRM Labs |
| **BSA/AML Officer** | Designated officer with Board access; coordinates with Empire on all KYC/KYB/KYW |
| **Training** | Annual employee training; quarterly for compliance staff |
| **Independent testing** | Annual external audit by CAMS/CFE-certified auditors |
| **CDD / Beneficial Ownership** | Empire performs all verification |

### 9.2 Filing Obligations

| Filing | Threshold | Filer | Citation |
|---|---|---|---|
| **CTR** | Cash transactions ≥$10,000 | Empire (fiat on-ramp partner) | 31 CFR §1010.311 |
| **SAR** | Suspicious activity ≥$5,000 | Empire | 31 CFR §1010.320 |
| **Form 8300** | Cash payment ≥$10,000 | Issuer (where applicable) | 26 U.S.C. §6050I |
| **FBAR** *(investor-side)* | Foreign accounts >$10,000 | Investor | 31 CFR §1010.350 |
| **FinCEN BOI** | UBO ≥25% | Issuer / SPE | 31 U.S.C. §5336 |

### 9.3 SAR Confidentiality

SAR filings are confidential. Contents are not disclosed to the subject of the report. The platform provides transaction data and AML analytics to support Empire's filing obligations but does not see SAR contents.

### 9.4 Examination Support

In the event of an SEC, FinCEN, OFAC, or CFIUS examination, the platform and Empire cooperate fully. On-chain records are independently verifiable and cannot be altered. Off-chain records are retained per Section 13.

---

## 10. OFAC Sanctions Program

| Program | Citation | Enforcement |
|---|---|---|
| Iran (ITSR) | 31 CFR Part 560 | Block at onboarding; Controls 30–34 block on every transfer |
| North Korea (NKSR) | 31 CFR Part 510 | Same |
| Syria (SSR) | 31 CFR Part 542 | Same |
| Cuba (CACR) | 31 CFR Part 515 | Same |
| Crimea / specified Ukraine regions | 31 CFR Part 589 | Same |
| Russia-related | EO 14024, EO 14071, etc. | Same |
| **SDN List (all programs)** | 50 Fed. Reg. 5342 | 3-layer: exact wallet + fuzzy entity name + 2-hop graph clustering |

**Continuous re-screening.** OFAC screening is not one-time. Controls 30–34 re-screen every wallet on every ST22 transfer against the current SDN list. An investor who cleared OFAC at onboarding but is later added to the SDN list is blocked automatically on the next transfer attempt — Error 6008 (SanctionsMatch), transaction reverts.

---

## 11. Holding Period Enforcement

```rust
// Per-investor-mint HoldingPeriodAccount (HP-28)
struct HoldingPeriodAccount {
    investor:           Pubkey,
    mint:               Pubkey,
    purchase_timestamp: i64,    // immutable (HP-26)
    holding_period_secs: i64,   // cannot be shortened (HP-27)
    jurisdiction:       u8,     // 0=US, 1=non-US (HP-25)
    is_reg_s:           bool,
    is_locked:          bool,
}
```

| Investor Class | Period | Citation |
|---|---|---|
| Reg D US accredited (non-affiliate, non-reporting issuer) | 12 months | Rule 144(d)(1)(ii) |
| Reg D US accredited (non-affiliate, reporting issuer) | 6 months | Rule 144(d)(1)(i) |
| Reg D US accredited (affiliate) | 6 months + Rule 144(e) volume | Rule 144(e) |
| Reg S non-US (Category 1) | 12 months distribution compliance | Reg S §230.903(b)(3) |
| Reg S non-US (Category 2) | 6 months | Reg S §230.903(b)(2) |
| Reg CF retail | 12 months | Reg CF Rule 502(d) |

Verification:

```bash
anchor account otcm_transfer_hook HoldingPeriodAccount <PDA> \
  --provider.cluster mainnet | jq '{
    jurisdiction: .jurisdiction,
    purchase: .purchaseTimestamp,
    holding_secs: .holdingPeriodSecs,
    locked: .isLocked
  }'
```

---

## 12. Investor Eligibility

| Path | Threshold | Documentation |
|---|---|---|
| US Income | $200K individual / $300K joint, 2 most recent years | W-2, 1099, K-1, tax returns |
| US Net worth | $1M+ excl. primary residence | Broker/bank statements, property appraisals |
| Professional certification | Series 7, 65, or 82 | FINRA BrokerCheck |
| Entity | $5M+ assets or all owners accredited | Audited financials, formation docs |
| Knowledgeable employee | Of private fund issuer | Employer certification |
| Third-party letter | Valid 90 days | CPA, attorney, BD, or RIA letter |
| **Reg S non-US** | Not a US person per §230.902(k) | Empire verification + offshore transaction confirmation |

---

## 13. Record Keeping and Audit Trail

### 13.1 Dual Record Architecture

| Layer | Content | Retention | Citation |
|---|---|---|---|
| **On-chain (immutable)** | Every transfer with 42 control results, amounts, timestamps, wallets, error codes | **Permanent** (Solana ledger) | BSA §1010.410; Securities Act |
| **Empire Stock Transfer** | KYC/KYB, accreditation docs, MSF entries, SAR/CTR | 5–7 years | 31 CFR §1010.410 |
| **Platform compliance database** | Oracle attestation history, circuit breaker events, AML scores, OFAC results | 7 years | BSA + Securities Act |

### 13.2 On-Chain Audit Record

```rust
TransferValidated {
    mint:                Pubkey,
    from:                Pubkey,
    to:                  Pubkey,
    amount:              u64,
    timestamp:           i64,
    all_controls_passed: true,
}
```

Every successful transfer emits this event. Every rejected transfer returns a specific error code identifying the failed control. Both outcomes are independently verifiable by any party with a Solana RPC connection.

### 13.3 Retention Summary

| Record | Retention | Citation |
|---|---|---|
| KYC | 5 yrs after account closure | BSA |
| KYB | 5 yrs after relationship ends | BSA, FinCEN CDD |
| Transactions | 7 yrs | Securities Act, IRS |
| Accreditation | 5 yrs | Reg D |
| OFAC screening | 5 yrs | OFAC |
| SAR | 5 yrs from filing | BSA |
| CTR | 5 yrs | BSA |
| Audit reports | 5 yrs | BSA |
| Training | 5 yrs | BSA |
| **On-chain transfer records** | **Permanent** | Solana ledger |

---

## 14. Protective Conversion

| Trigger | Control | Action |
|---|---|---|
| Issuer (or SPE) bankruptcy | PC-35 | Auto-convert Common B to common stock per Certificate of Designation |
| SEC enforcement / criminal indictment | PC-36 | Auto-conversion |
| Loss of Empire services | PC-37 | Auto-conversion |
| Material breach of tripartite | PC-38 | Conversion at platform + Empire discretion |

**Purpose.** Investors retain genuine equity ownership (common stock) even if the tokenization infrastructure fails. This is the safety valve that distinguishes Category 1 Model B from Category 2 — the investor is never left holding a token with no underlying claim.

---

## 15. On-Chain Compliance Verification

### 15.1 Verify Transfer Hook Permanently Attached

```bash
solana account <MINT_ADDRESS> --output json | \
  jq '.data.parsed.info.extensions[] | select(.extension == "transferHook")'
# Expected: { "programId": "<PLATFORM_HOOK_PROGRAM>" }
# Cannot be removed — SPL Token-2022 standard property
```

### 15.2 Verify 1:1 Custody Backing

```bash
curl -s https://api.cedex.market/v1/oracle/<MINT>/custody | jq '{
  common_b_balance: .common_b_balance,
  token_supply: .token_supply,
  ratio: .ratio,
  ed25519_verified: .ed25519_verified,
  discrepancy_detected: .discrepancy_detected
}'
# ratio MUST be 1.0
# discrepancy MUST be false
# ed25519_verified MUST be true
```

### 15.3 Verify Control Execution on a Specific Transfer

```bash
solana confirm -v <TX_SIGNATURE>
# Inspect Inner Instructions for transfer_hook program invocation
# A successful transfer = all 42 controls passed
# A failed transfer = error code (6001–6042) identifying which control rejected
```

---

## 16. Institutional Due Diligence Checklist

### 16.1 Platform-Level

| Item | Verification Method |
|---|---|
| SEC Category 1 Model B classification | Release No. 33-11412 [1] + No-Action Letter response |
| §17A custody | Empire registration confirmation (SEC EDGAR) |
| 42 controls deployed | On-chain inspection (Section 15.1) |
| 1:1 backing | Oracle endpoint (Section 15.2) |
| Wyoming incorporation | WY SOS registration |
| BSA/AML program | Annual external audit report |
| OFAC program | OFAC compliance certificate |
| Independent code audit | Solana code audit (Trail of Bits / OtterSec / Halborn — when complete) |

### 16.2 Module 1 Issuer-Level

| Item | Source |
|---|---|
| Corporate good standing | State SOS |
| SEC reporting status | EDGAR |
| Bad actor check | Reg D Rule 506(d) checklist |
| Certificate of Designation | State filing receipt |
| Tripartite Agreement | Counterparty confirmation |
| Form D | EDGAR (within 15 days of first sale) |
| Blue Sky filings | State securities regulator confirmations |

### 16.3 Module 2 SPE-Level

| Item | Source |
|---|---|
| Nevada corporation status | NV SOS |
| If converted: NRS 92A filings | NV SOS |
| Title commitment | Title insurer |
| Survey | Licensed surveyor |
| Independent appraisal | MAI-designated appraiser |
| Lender consents | Loan documents review |
| FIRPTA withholding agreement | IRS Form W-8BEN/W-8BEN-E (per investor) |

### 16.4 Module 3 CORECM Issuer-Level

| Item | Source |
|---|---|
| USGS critical mineral confirmation | 87 Fed. Reg. 10381 [6] |
| MSHA citation history | MSHA database |
| NEPA permitting status | Federal/state EIS records |
| CFIUS profile | Issuer disclosure + counsel opinion |
| EAR/ITAR classification | Counsel opinion + DDTC/BIS records |
| DPA Title III award status (if any) | DOD/DOE records |
| IRA §13401 supply-chain attestation | Issuer's SEC filings |

---

## 17. Regulatory Contact Matrix

| Authority | Function | Contact |
|---|---|---|
| **SEC Division of Trading and Markets** | No-Action Letter, market structure questions | tradingandmarkets@sec.gov; 202-551-5777 (pre-filing engagement line) |
| **SEC Crypto Task Force** | Tokenization policy | Crypto.Taskforce@sec.gov |
| **FinCEN** | BSA / SAR / CTR | bsaefilinghelp@fincen.gov |
| **OFAC Hotline** | SDN screening, sanctions interpretation | 1-800-540-6322 |
| **CFTC** | Commodities oversight, Letters 25-39 / 26-05 | secretary@cftc.gov |
| **Wyoming Secretary of State** | Corporate filings | sosbusiness@wyo.gov |
| **Nevada Secretary of State** | Corporate filings (Module 2 SPEs) | sosmail@sos.nv.gov |
| **CFIUS Staff Chair** | Module 3 covered transaction questions | CFIUS.FOIA@treasury.gov |

---

## 18. References

- [1] U.S. Securities and Exchange Commission and U.S. Commodity Futures Trading Commission. *Joint Release Nos. 33-11412 and 34-105020 — Project Crypto.* March 17, 2026.
- [2] U.S. Securities and Exchange Commission. *Joint Staff Statement on Tokenized Securities.* January 28, 2026.
- [3] ERC-3643 Association. *T-REX Standard.* https://www.erc3643.org/ (compared natively against the 42 Transfer Hook control set; ERC-3643 satisfies 3 of 7 Category 1 Model B requirements at the runtime layer; ST22 satisfies 7 of 7).
- [4] SEC v. Telegram Group Inc., 448 F. Supp. 3d 352 (S.D.N.Y. 2020); In re BlockFi Lending LLC; In re Kraken (re: staking) — pattern of platform-operator pressure points addressed by 42-control immutability.
- [5] Nevada Revised Statutes Chapter 92A — Mergers, Conversions, Exchanges, and Domestications. NRS §§ 92A.105, 92A.120, 92A.130 (Plan of Conversion mechanics).
- [6] U.S. Geological Survey. *2022 Final List of Critical Minerals.* 87 Fed. Reg. 10381 (Feb. 24, 2022).
- [7] U.S. Department of the Treasury, Office of Investment Security. *CFIUS Regulations Pertaining to Certain Investments in the United States by Foreign Persons.* 31 CFR Part 800.
- [8] Securities Act of 1933, 15 U.S.C. §77a *et seq.*
- [9] Securities Exchange Act of 1934, 15 U.S.C. §78a *et seq.*
- [10] Bank Secrecy Act, 31 U.S.C. §5311 *et seq.*; FinCEN regulations at 31 CFR Part 1010.
- [11] Wyoming Business Corporation Act, W.S. 17-16-101 *et seq.*; Wyoming Digital Asset Statute, W.S. 34-29-101 *et seq.*
- [12] Defense Production Act of 1950, 50 U.S.C. §4501 *et seq.*; Title III investment authority at §4533.
- [13] Energy Act of 2020, Pub. L. 116-260, Division Z, Title VII Subtitle E (Critical Minerals).
- [14] Executive Order 14017, *America's Supply Chains.* 86 Fed. Reg. 11849 (Feb. 24, 2021).
- [15] Inflation Reduction Act of 2022, Pub. L. 117-169, §13401 (Clean Vehicle Credit; critical minerals sourcing).

---

## Related Documentation

- [[Smart Contract Reference](https://claude.ai/chat/Smart-Contract-Reference)](Smart-Contract-Reference) — Transfer Hook control implementations
- [[Security Model](https://claude.ai/chat/Security-Model)](Security-Model) — Threat model and formal verification
- [[Oracle Integration Guide](https://claude.ai/chat/Oracle-Integration-Guide)](Oracle-Integration-Guide) — Oracle architecture and fail-safes
- [[Issuer Onboarding Guide](https://claude.ai/chat/Issuer-Onboarding-Guide)](Issuer-Onboarding-Guide) — 9-stage issuer process
- [[Empire Stock Transfer Integration](https://claude.ai/chat/Empire-Stock-Transfer-Integration)](Empire-Stock-Transfer-Integration) — Custody and onboarding deep dive
- [[Whitepaper V8 Section 10](https://claude.ai/chat/Whitepaper-V8)](Whitepaper-V8) — Regulatory compliance architecture

---

*RWA Tokens Compliance Integration Guide · Groovy Company, Inc. · CIK 1499275 · Wyoming · Confidential*