<html><head></head><body><h1>RWA Tokens AI and IDOS Module</h1>
<p><strong>Layer 9 · EDGAR NLP Pipeline · IDOS Composite Scoring · Wallet Profiling · Investor Targeting · Staking Gates · Module-Specific Extensions</strong></p>
<p>Layer 9 of the nine-layer architecture — the commercial intelligence engine that converts RWA Tokens' technical infrastructure into an active issuer acquisition pipeline and investor targeting system. This page documents the EDGAR NLP pipeline, the Issuer Distress and Opportunity Score (IDOS), wallet behavioral profiling, and the three-module extensions (Module 2 Real Estate Distress Index, Module 3 Critical Minerals Distress and Opportunity Index).</p>
<blockquote>
<p><strong>Scope.</strong> The AI Module operates exclusively at the <strong>pre-onboarding discovery and targeting layer</strong>. It does not alter or bypass any Transfer Hook security control — none of the 42 controls (CV-01..REG-42) consume IDOS output, and none of the AI signals can override compliance enforcement. All data sources are publicly available (SEC EDGAR, OTC Markets Group, USGS, MSHA, FinCEN BOI, on-chain Solana data). No proprietary, non-public, or personally identifiable data is accessed without explicit consent [1].</p>
</blockquote>
<hr>
<h2>Table of Contents</h2>
<ol>
<li>Module Overview</li>
<li>Position in the Nine-Layer Stack</li>
<li>SEC EDGAR Integration Architecture</li>
<li>EDGAR Data Pipeline</li>
<li>Natural Language Processing — Liquidity Distress Index</li>
<li>8-K Trigger Alert System</li>
<li>Proxy Statement Shareholder Intelligence</li>
<li>Form D Filing Intelligence</li>
<li>OTC Markets Group Integration</li>
<li>Recovery Probability Score</li>
<li>Composite IDOS Score Architecture</li>
<li>Outreach Pathway Multipliers</li>
<li>Dynamic Priority Queue</li>
<li><strong>Module-Specific IDOS Extensions (M2 RDI / M3 CMDOI)</strong></li>
<li>Investor-Side Wallet Profiling</li>
<li>Launch Readiness Score (LRS / LTOE)</li>
<li>Staking Tier Access Gates</li>
<li>Per-Operation Token Burns</li>
<li>Data Moat and Competitive Defensibility</li>
<li>Performance Specifications</li>
<li>Regulatory and Privacy Considerations</li>
<li>References</li>
</ol>
<hr>
<h2>1. Module Overview</h2>
<p>The Predictive AI Module is RWA Tokens' commercial intelligence overlay. It solves two problems simultaneously:</p>
<p><strong>Issuer acquisition:</strong> Which issuers across three asset modules are most ready for tokenization right now? The module generates a continuously refreshed Issuer Distress and Opportunity Score (IDOS) for every issuer in the target universe — approximately 15,000 OTC equities (M1), the addressable pool of US commercial real estate SPEs (M2), and the universe of US-domiciled critical minerals supply-chain issuers (M3) — enabling algorithmic prioritization of outreach.</p>
<p><strong>Investor targeting:</strong> Which verified accredited wallets on Solana are most likely to participate in the next ST22 offering? The module profiles on-chain wallet behavior and targets outreach to wallets with demonstrated accredited-investor characteristics.</p>
<h3>What the AI Module Is</h3>

Property | Detail
-- | --
Purpose | Issuer acquisition + investor targeting across three modules
Data sources | SEC EDGAR, OTC Markets Group, USGS, MSHA, FinCEN BOI, on-chain Solana — all public
Output | IDOS score per issuer, ranked priority queue, investor wallet profiles
Layer | Layer 9 — commercial intelligence overlay
Enforcement | None — the module does not participate in Transfer Hook controls
Access | Gated behind GROO staking tiers (§17)
Burns | Per-operation GROO burns create deflationary pressure (§18)


<h3>Model Audit and Explainability</h3>
<p>All IDOS components are auditable end-to-end. Each composite score traces to specific signal contributions which trace to specific public-data citations (filing dates, page references, news article URLs, on-chain transaction hashes). <strong>There is no opaque "black box" in the IDOS pipeline</strong> — XGBoost feature importance and SHAP values are exposed for every score component. This is essential for: (a) regulatory inquiry response, (b) human review of high-priority decisions, (c) debugging model drift, and (d) demonstrating that the AI Module does not influence compliance enforcement decisions [18].</p>
<hr>
<h2>22. References</h2>
<ul>
<li>[1] OECD AI Principles, 2019 (revised 2024). Public-data-only AI architectures avoid the privacy and bias risks of proprietary or PII-based training data.</li>
<li>[2] V11 consolidated no-action letter to SEC Division of Trading and Markets, Position I (CEDEX as non-exchange AMM trading venue).</li>
<li>[3] U.S. Securities and Exchange Commission. EDGAR system. https://www.sec.gov/edgar/searchedgar/companysearch — public filings database since 1993.</li>
<li>[4] Regulation D, 17 CFR §230.500 <em>et seq.</em> — Form D filing requirement within 15 days of first sale.</li>
<li>[5] OTC Markets Group, Inc. <em>Marketplace Tiers and OTCID Composite Disclosure.</em> https://www.otcmarkets.com — OTCID renaming from "Pink Current" effective 2025.</li>
<li>[6] Board Resolution No. 2026-BR-003 (Special Meeting, March 31, 2026) — Patrick Mokros conflict-of-interest disclosure (RWA Tokens COO + Empire Stock Transfer founder).</li>
<li>[7] Nevada Revised Statutes Chapter 92A — Mergers, Conversions, Exchanges, and Domestications. §92A.105 (LLC-to-corporation conversion procedures).</li>
<li>[8] 26 U.S.C. §897 (FIRPTA — Foreign Investment in Real Property Tax Act); 26 U.S.C. §1445 (withholding); 26 CFR §1.1445.</li>
<li>[9] U.S. Geological Survey. <em>2022 Final List of Critical Minerals.</em> 87 Fed. Reg. 10381 (Feb. 24, 2022).</li>
<li>[10] 31 CFR Part 800 — Regulations Pertaining to Certain Investments in the United States by Foreign Persons (CFIUS), §800.302 (covered transactions) and §800.501 (mitigation agreements).</li>
<li>[11] Defense Production Act of 1950, Title III (50 U.S.C. §4531 <em>et seq.</em>) — domestic production prioritization for national defense; DOD/DOE Title III award program.</li>
<li>[12] Inflation Reduction Act of 2022 §13401, codified at 26 U.S.C. §45X — Advanced Manufacturing Production Credit for critical minerals.</li>
<li>[13] Federal Mine Safety and Health Act of 1977, 30 U.S.C. §801 <em>et seq.</em> MSHA Pattern of Violations criteria, 30 CFR Part 104; public reporting requirements at 30 CFR §50.</li>
<li>[14] Executive Order 14017 — <em>America's Supply Chains.</em> February 24, 2021.</li>
<li>[15] Securities Act Rule 144, 17 CFR §230.144 — resale safe harbor; 6-month holding period for reporting issuers.</li>
<li>[16] U.S. Securities and Exchange Commission and U.S. Commodity Futures Trading Commission. <em>Joint Release Nos. 33-11412 and 34-105020 — Project Crypto.</em> March 17, 2026 — five-category federal token taxonomy; GROO Utility Token classified as Category 1 (Digital Commodity) or Category 3 (Digital Tool).</li>
<li>[17] 31 U.S.C. §5336 — Beneficial Ownership Information reporting (Corporate Transparency Act); FinCEN implementing regulations 31 CFR §1010.380.</li>
<li>[18] Lundberg, S. M., &amp; Lee, S. (2017). <em>A Unified Approach to Interpreting Model Predictions.</em> SHAP — feature-importance methodology used for IDOS component attribution.</li>
</ul>
<hr>
<h2>Related Documentation</h2>
<ul>
<li><a href="https://claude.ai/chat/Compliance-Integration-Guide">Compliance Integration Guide</a> — Three-module compliance overlays</li>
<li><a href="https://claude.ai/chat/Tokenomics-Deep-Dive">Tokenomics Deep Dive</a> — GROO bonding curve, staking economics, fee distribution</li>
<li><a href="https://claude.ai/chat/Issuer-Onboarding-Guide">Issuer Onboarding Guide</a> — Where AI Module priority queue feeds the onboarding pipeline</li>
<li><a href="https://claude.ai/chat/Network-Configuration">Network Configuration</a> — Module overlay service endpoints (m1-otc-tier, m2-firpta-queue, m3-cfius-prescreen, etc.)</li>
<li><a href="https://claude.ai/chat/Glossary">Glossary</a> — IDOS, LDI, RPS, RDI, CMDOI, LTOE, LRS terminology</li>
<li><a href="https://claude.ai/chat/Priority-Governance">Priority Governance</a> — Model governance gates and Legal Counsel approval requirements</li>
</ul>
<hr>
<p><em>RWA Tokens AI and IDOS Module · Groovy Company, Inc. · CIK 1499275 · Wyoming · Confidential</em></p></body></html># RWA Tokens AI and IDOS Module

**Layer 9 · EDGAR NLP Pipeline · IDOS Composite Scoring · Wallet Profiling · Investor Targeting · Staking Gates · Module-Specific Extensions**

Layer 9 of the nine-layer architecture — the commercial intelligence engine that converts RWA Tokens' technical infrastructure into an active issuer acquisition pipeline and investor targeting system. This page documents the EDGAR NLP pipeline, the Issuer Distress and Opportunity Score (IDOS), wallet behavioral profiling, and the three-module extensions (Module 2 Real Estate Distress Index, Module 3 Critical Minerals Distress and Opportunity Index).

> **Scope.** The AI Module operates exclusively at the **pre-onboarding discovery and targeting layer**. It does not alter or bypass any Transfer Hook security control — none of the 42 controls (CV-01..REG-42) consume IDOS output, and none of the AI signals can override compliance enforcement. All data sources are publicly available (SEC EDGAR, OTC Markets Group, USGS, MSHA, FinCEN BOI, on-chain Solana data). No proprietary, non-public, or personally identifiable data is accessed without explicit consent [1].

---

## Table of Contents

1. Module Overview
2. Position in the Nine-Layer Stack
3. SEC EDGAR Integration Architecture
4. EDGAR Data Pipeline
5. Natural Language Processing — Liquidity Distress Index
6. 8-K Trigger Alert System
7. Proxy Statement Shareholder Intelligence
8. Form D Filing Intelligence
9. OTC Markets Group Integration
10. Recovery Probability Score
11. Composite IDOS Score Architecture
12. Outreach Pathway Multipliers
13. Dynamic Priority Queue
14. **Module-Specific IDOS Extensions (M2 RDI / M3 CMDOI)**
15. Investor-Side Wallet Profiling
16. Launch Readiness Score (LRS / LTOE)
17. Staking Tier Access Gates
18. Per-Operation Token Burns
19. Data Moat and Competitive Defensibility
20. Performance Specifications
21. Regulatory and Privacy Considerations
22. References

---

## 1. Module Overview

The Predictive AI Module is RWA Tokens' commercial intelligence overlay. It solves two problems simultaneously:

**Issuer acquisition:** Which issuers across three asset modules are most ready for tokenization right now? The module generates a continuously refreshed Issuer Distress and Opportunity Score (IDOS) for every issuer in the target universe — approximately 15,000 OTC equities (M1), the addressable pool of US commercial real estate SPEs (M2), and the universe of US-domiciled critical minerals supply-chain issuers (M3) — enabling algorithmic prioritization of outreach.

**Investor targeting:** Which verified accredited wallets on Solana are most likely to participate in the next ST22 offering? The module profiles on-chain wallet behavior and targets outreach to wallets with demonstrated accredited-investor characteristics.

### What the AI Module Is

| Property | Detail |
|---|---|
| **Purpose** | Issuer acquisition + investor targeting across three modules |
| **Data sources** | SEC EDGAR, OTC Markets Group, USGS, MSHA, FinCEN BOI, on-chain Solana — all public |
| **Output** | IDOS score per issuer, ranked priority queue, investor wallet profiles |
| **Layer** | Layer 9 — commercial intelligence overlay |
| **Enforcement** | None — the module does not participate in Transfer Hook controls |
| **Access** | Gated behind GROO staking tiers (§17) |
| **Burns** | Per-operation GROO burns create deflationary pressure (§18) |

### What the AI Module Is NOT

- Not part of compliance enforcement — the 42 Transfer Hook controls operate independently
- Not a trading algorithm — does not execute or recommend trades
- Not a financial advisor — produces scoring data, not investment advice
- Not accessing non-public data — all sources are publicly available by design [1]

> **Why scope discipline matters.** An AI module that influenced compliance decisions would itself become a compliance dependency. Under the V11 no-action letter Position I [2], the platform's compliance enforcement is the 42-control runtime executing identically on every transfer. Routing any compliance decision through an ML model would (a) introduce non-determinism, (b) require model governance to be subject to securities-law oversight, and (c) make every model retraining a potentially material event under SEC reporting obligations. Keeping the AI Module strictly pre-onboarding solves all three problems at architectural cost zero.

---

## 2. Position in the Nine-Layer Stack

```
  L9  │ PREDICTIVE AI MODULE  ◄── THIS DOCUMENT
      │  EDGAR NLP · IDOS · Wallet Profiling · XGBoost
      │  + M2 RDI overlay + M3 CMDOI overlay
      │
      │  CONSUMES:
      │    ├─ Layer 6 oracle data (EDGAR pipeline, OTC Markets, USGS, MSHA feeds)
      │    └─ On-chain Solana data (wallet behavior, transaction patterns)
      │
      │  PRODUCES:
      │    ├─ IDOS scored issuer priority queue → Issuer Onboarding (Layer 5)
      │    └─ Investor wallet profiles → Offering notifications
      │
  L8  │ Wallet Infrastructure
  L7  │ Protocol Governance
  L6  │ Oracle Network ◄── EDGAR pipeline shared with Layer 9
  L5  │ CEDEX (non-exchange AMM trading venue) [2]
  L4  │ Custom AMM Engine
  L3  │ Global Unified Liquidity Pool
  L2  │ Security Enforcement (42 Transfer Hook controls — CV-01..REG-42)
  L1  │ Solana Foundation
```

The EDGAR data pipeline serves dual consumers: Layer 2 (HP-25 — issuer reporting status flag for Reg S bifurcation) uses filing data for compliance enforcement. Layer 9 uses the same filing data for distress scoring and issuer prioritization. **The pipeline is shared; the consumers are independent.**

---

## 3. SEC EDGAR Integration Architecture

SEC EDGAR is the authoritative public record for all U.S. registered and reporting companies. For the AI Module, EDGAR functions as a real-time issuer distress signal monitor [3].

### EDGAR Endpoints

| Endpoint | Purpose | Update Mode |
|---|---|---|
| `efts.sec.gov` — Full-Text Search API | Distress language NLP scan across MD&A filings | Real-time on each new filing |
| `data.sec.gov/submissions/` — Filing History | Form D, 8-K, 10-K indexing per CIK | Event-driven on new submission |
| `data.sec.gov/api/xbrl/` — Structured Financials | Financial health and liquidity ratio scoring | Quarterly on 10-K/10-Q |
| EDGAR RSS Feed | New filing notification pipeline | Real-time continuous monitoring |

### Filing Type Usage

| Filing Type | Layer 2 Consumer (Compliance) | Layer 9 Consumer (AI Module) |
|---|---|---|
| **Form D** | Reg D registration verification — confirms offering filed within 15 days | Capital raise timing + urgency scoring |
| **10-K / 10-Q** | HP-25 reporting-issuer status flag | Liquidity Distress Index NLP scan |
| **Form 8-K** | Regulatory action detection (enforcement, bankruptcy) | Real-time distress trigger alerts |
| **DEF 14A** | Active SEC reporting verification | Shareholder count extraction |
| **Form 15** | Reporting-issuer deregistration → triggers HP-25 toggle | Bifurcates Reg S holding period (6mo→12mo) |
| **Rule 15c2-11 status** | Trading eligibility | Tier degradation scoring |

---

## 4. EDGAR Data Pipeline

### Architecture

```
SEC EDGAR
  │
  ├─ REAL-TIME: RSS Feed monitoring
  │    └─ New filings detected within seconds of publication
  │    └─ 8-K trigger alerts fire within 60 seconds
  │
  ├─ DAILY BATCH: Full-Text Search (EFTS) API
  │    └─ Processes complete filing corpus daily
  │    └─ Catches any filings missed by RSS
  │
  ▼
DEDUPLICATION AND NORMALIZATION
  │
  ├─ Deduplicate across RSS + EFTS sources
  ├─ Normalize to RWA Tokens issuer record format
  │
  ├──► Layer 2 (HP-25): Reporting-issuer status updates
  │    └─ Compliance-critical — minutes from filing to status update
  │
  └──► Layer 9 (AI Module): IDOS score updates
       ├─ NLP distress scan on 10-K/10-Q MD&A sections
       ├─ 8-K trigger classification
       ├─ Form D urgency scoring
       └─ Shareholder count extraction from DEF 14A
```

### Fault Tolerance

| Scenario | Layer 2 Impact | Layer 9 Impact |
|---|---|---|
| RSS feed down | EFTS batch catches filings daily | IDOS updates delayed ≤24h |
| EFTS batch fails | RSS continues real-time | IDOS scores flagged stale, remain operational |
| Both feeds down | Layer 2 continues with last confirmed data | P2 alert. IDOS queue frozen until restored |

> **Why dual-feed architecture.** A single RSS feed has a typical 99.5% uptime — over a year, that's ~44 hours of missed filings. In that window, an issuer could file an 8-K bankruptcy notice (Item 1.03) and the platform would have no automated trigger. The daily EFTS batch is the safety net: even if RSS misses every filing for a day, the batch at the next 03:00 UTC run rebuilds IDOS state from the EDGAR canonical index. Cost of dual feeds is one batch job per day; cost of missing an 8-K bankruptcy is a delayed outreach window worth tens of thousands of dollars in conversion value.

---

## 5. Natural Language Processing — Liquidity Distress Index

Annual reports (10-K) and quarterly reports (10-Q) contain Management Discussion and Analysis (MD&A) sections where management discloses material conditions. The AI Module applies NLP-based sentiment and keyword extraction, constructing a Liquidity Distress Index (LDI) for each issuer — normalized to a 0–100 scale, updated on each new filing.

### Target Phrase Weights

| Weight | Target Phrases |
|---|---|
| **HIGH (2.0×)** | "no established trading market exists" · "shareholders may have difficulty selling" |
| **HIGH (2.0×)** | "limited or no market maker activity" · "no assurance that a liquid market will develop" |
| **MEDIUM (1.5×)** | "thin trading volume" · "limited trading market" · "no broker-dealer has agreed to make a market" |
| **INDICATOR (1.0×)** | "OTC Markets" · "Pink Sheets" · "15c2-11" · "delisted" · "trading was suspended" |

### LDI Scoring

```
LDI = Σ(phrase_count × weight) / total_md&a_words × normalization_factor

Normalized to 0–100 scale:
  LDI > 80:  Severe liquidity distress — highest tokenization readiness
  LDI 60–80: Significant distress — high priority
  LDI 40–60: Moderate distress — standard outreach
  LDI 20–40: Mild distress — nurture sequence
  LDI < 20:  Minimal distress — monitor
```

### NLP Pipeline

```
EDGAR 10-K / 10-Q FILING
  │
  ├─ Extract MD&A section (Item 7 for 10-K, Item 2 for 10-Q)
  ├─ Tokenize text (custom entity-aware tokenizer)
  ├─ Pattern match against weighted phrase library
  ├─ Calculate weighted phrase density
  ├─ Normalize to 0–100 LDI scale
  ├─ Compare to previous LDI for this CIK
  │
  ├─ If LDI increased significantly (>15 points):
  │    └─ Flag for IDOS priority re-rank
  │
  └─ Store: CIK, filing_date, LDI_score, phrase_matches, delta
```

> **Why phrase-density rather than transformer sentiment.** Transformer-based sentiment models (BERT, FinBERT) generalize well but are opaque on edge cases — a model giving an issuer LDI=72 cannot easily explain why. The phrase-density approach is fully auditable: every contribution to the LDI score traces to a specific phrase match in a specific filing at a specific page. This matters for regulatory inquiry and for human review of high-priority outreach decisions. Transformer models are layered on top as a secondary scoring signal but never override the phrase-density baseline.

---

## 6. 8-K Trigger Alert System

Form 8-K current reports disclose material events in near-real-time. The module monitors the EDGAR RSS feed and scores each 8-K against a trigger classification matrix. High-scoring 8-Ks route the issuer to an expedited outreach sequence — companies disclosing material distress typically represent high-conversion windows lasting 30–90 days.

### Trigger Classification Matrix

| 8-K Item | Condition | Score | Response |
|---|---|---|---|
| **1.03** | Bankruptcy or receivership filing | 0.95 | URGENT — shareholder protection window. Immediate outreach. |
| **4.02** | Non-reliance on prior financial statements | 0.90 | High priority — financial restatement distress |
| **4.01** | Changes in certifying accountant | 0.85 | High priority — audit/leadership uncertainty |
| **2.04** | Triggering events for debt acceleration | 0.80 | High — debt covenant / liquidity stress |
| **5.02** | Departure / appointment of officers | 0.65 | Medium — board restructuring; monitor follow-on filings |
| **2.01** | Completion of acquisition/disposition | 0.50 | Medium — corporate restructuring signal |
| **5.03** | Amendments to articles of incorporation | 0.40 | Low-medium — governance change |

### Alert Flow

```
EDGAR RSS publishes 8-K filing
  │  (< 60 seconds from publication to detection)
  │
  ├─ Extract 8-K item codes from filing
  ├─ Score against trigger matrix
  │
  ├─ Score ≥ 0.80: EXPEDITED outreach sequence
  │    └─ IDOS score immediately recalculated
  │    └─ Issuer jumps to top of priority queue
  │    └─ Automated outreach triggers within 2 minutes
  │
  ├─ Score 0.50–0.79: ACCELERATED monitoring
  │    └─ IDOS score updated at next refresh
  │    └─ Issuer flagged for enhanced monitoring (30 days)
  │
  └─ Score < 0.50: STANDARD processing
       └─ Filed in issuer record for trend analysis
```

---

## 7. Proxy Statement Shareholder Intelligence

Annual proxy statements (DEF 14A) and 10-K reports contain holder-of-record counts, extractable through the EDGAR XBRL API. The module indexes shareholder count data for all target universe companies — a direct proxy for the number of investors affected by illiquidity.

### Extraction

```
EDGAR XBRL API → data.sec.gov/api/xbrl/companyfacts/<CIK>.json

Target XBRL tags:
  dei:EntityCommonStockSharesOutstanding
  dei:EntityPublicFloat
  us-gaap:CommonStockSharesOutstanding

DEF 14A text extraction:
  Pattern: "approximately {N} holders of record"
  Pattern: "{N} shareholders of record as of"
  Pattern: "record holders: {N}"
```

### Impact Scoring

| Shareholder Count | Impact Tier | IDOS Weight Contribution |
|---|---|---|
| 25,000+ | Critical impact | 1.0 (maximum weight) |
| 10,000–25,000 | High impact | 0.85 |
| 5,000–10,000 | Significant impact | 0.65 |
| 1,000–5,000 | Moderate impact | 0.40 |
| <1,000 | Lower impact | 0.20 |

Shareholder count is **log-normalized** in the composite IDOS calculation — preventing extreme outliers from dominating the score while preserving the ranking signal.

---

## 8. Form D Filing Intelligence

Every company raising capital under Regulation D files Form D with EDGAR within 15 days of the first sale [4]. The module monitors Form D filings to identify companies actively capital-raising but lacking public market liquidity.

### Urgency Scoring

| Form D Signal | Urgency | Rationale |
|---|---|---|
| Form D filed 12–24 months ago, no subsequent filings, no active trading | **Highest** | Company exhausted private raise capacity. No public liquidity alternative. |
| Form D filed <12 months ago, no trading market | **High** | Active raise, no secondary market — receptive to CEDEX as liquidity path |
| Form D filed with active trading market | **Low** | Existing liquidity — lower tokenization urgency |
| No Form D on file | **Neutral** | Score based on other signals |

---

## 9. OTC Markets Group Integration

OTC Markets Group operates the marketplace infrastructure for OTC securities and maintains the most comprehensive public dataset on Module 1 issuers. Their tiered structure encodes issuer health in ways that map directly to RWA Tokens' prospecting strategy.

### Tier Degradation Tracking

Downward tier movement is the most actionable signal. A company falling from OTCQB to OTCID, or from OTCID to Pink Limited, represents shareholders moving from limited liquidity to less liquidity.

| Tier Transition | Signal Strength | Outreach Timing |
|---|---|---|
| OTCQB → OTCID | Medium — early distress | Standard nurture sequence |
| OTCID → Pink Limited | High — liquidity degrading | Accelerated outreach |
| Pink Limited → Pink No Information | Very high — approaching dark | Urgent outreach |
| Pink → Grey Market / Dark | Critical — zero liquidity | Immediate outreach (30-day window) |
| Expert Market designation | Critical — retail access revoked | Same |

> **Why OTCID and not "Pink Current".** OTC Markets Group renamed the "Pink Current" tier to "OTCID" effective 2025 [5]. Throughout this document and the platform's compliance overlay, the current OTC Markets nomenclature is used. Internal scoring tables maintain backward compatibility with pre-2025 historical filings but the current-state classifier always reports OTCID.

### OTC Markets Data Sources

| Data Source | AI Module Application | Update Frequency |
|---|---|---|
| Tier status | Degradation tracking and scoring | Daily (15-minute polling) |
| Trading volume | Recovery Probability Score | Daily |
| Price history | Recovery Probability Score | Daily |
| Company news feed | Board activity detection via NLP | Near real-time |
| Company profile | Industry classification, officer identification | Weekly |

---

## 10. Recovery Probability Score

The module constructs a Recovery Probability Score (RPS) for each Module 1 issuer using price trajectory, volume trend, and trading activity metrics. **Low RPS indicates minimal likelihood of organic market revival** — these companies score highest for tokenization urgency because their boards have fewer viable alternatives.

### Formula

```
RPS = w₁ × PriceDecay + w₂ × VolumeDecay + w₃ × DaysInactive

Where:
  PriceDecay   = (current_price / peak_52w_price - 1.0), bounded [0, 1]
  VolumeDecay  = 1 - (avg_30d_volume / avg_prior_year_volume), bounded [0, 1]
  DaysInactive = min(days_since_last_trade / 730, 1.0)

Weights (empirically calibrated):
  w₁ = 0.35  (price trajectory)
  w₂ = 0.30  (volume trajectory)
  w₃ = 0.35  (trading recency)
```

### Interpretation

| RPS Range | Classification | Tokenization Urgency | Outreach Strategy |
|---|---|---|---|
| >0.80 | Critical distress | Highest | Direct outreach to board — solution-focused messaging |
| 0.60–0.80 | Significant distress | High | Expedited pipeline — competitive window |
| 0.40–0.60 | Moderate distress | Standard | Standard sequence — education + demo |
| <0.40 | Early stage | Lower | Nurture sequence — market monitoring |

> **Why bounded [0, 1] instead of unbounded.** PriceDecay can mathematically exceed 1.0 if `current_price` exceeds `peak_52w_price` (e.g., during a recent bull cycle peak that has since decayed). Allowing unbounded values would let a single signal dominate the composite IDOS — an issuer with a 4× price decay would saturate the score regardless of other factors. Bounding at [0, 1] preserves the ranking signal while preventing single-feature dominance, which is the same principle used in standard XGBoost feature regularization.

---

## 11. Composite IDOS Score Architecture

The Issuer Distress and Opportunity Score synthesizes EDGAR and OTC Markets signals into a single normalized composite score for each company in the target universe. Refreshed continuously as new data arrives.

### Signal Weights and Refresh Cadence (Module 1 baseline)

| Signal Component | Source | Weight | Refresh |
|---|---|---|---|
| **Liquidity Distress Index (LDI)** | EDGAR 10-K/10-Q NLP | 0.22 | Per new filing |
| **Tier Degradation Score** | OTC Markets | 0.18 | Daily |
| **Recovery Probability Score (RPS)** | OTC Markets | 0.18 | Daily |
| **Time Since Last Trade** | OTC Markets | 0.12 | Daily |
| **Shareholder Count** (log-normalized) | EDGAR DEF 14A | 0.12 | Annual / on new filing |
| **8-K Trigger Score** | EDGAR RSS | 0.10 | Real-time |
| **Form D Urgency Score** | EDGAR Form D | 0.08 | Per new filing |
| **TOTAL** | | **1.00** | |

### Composite Calculation

```
IDOS_raw = (LDI × 0.22) + (TierDeg × 0.18) + (RPS × 0.18)
         + (TimeSinceTrade × 0.12) + (ShareholderCount × 0.12)
         + (TriggerScore × 0.10) + (FormDUrgency × 0.08)

IDOS_final = IDOS_raw × OutreachPathwayMultiplier × ModuleSpecificMultiplier
```

### ML Architecture

| Component | Technology | Performance Gate |
|---|---|---|
| IDOS Scoring | XGBoost gradient boosting | AUC-ROC ≥ 0.75 for production promotion |
| EDGAR NLP | Custom entity extraction + filing classification | <60s from RSS publication to score update |
| Investor Profiling | On-chain wallet behavioral analysis | 6h refresh + event-driven on large movements |
| Launch Timing (LTOE) | Solana congestion + market sentiment model | 4h refresh + real-time on congestion events |
| Model Governance | Automated drift detection, emergency rollback | A/B shadow mode ≥ 2 weeks before promotion |

### Model Governance Gates

| Gate | Requirement | Approver |
|---|---|---|
| New model promotion | Validation AUC-ROC ≥ 0.75 on held-out test set | Chairman & CTO |
| Feature addition | Privacy review + SHAP impact analysis | Legal Counsel |
| Training data expansion | Data provenance documentation | Legal Counsel |
| Production deployment | A/B shadow mode run ≥ 2 weeks | Engineering Lead (Jhony Navarro) |
| Emergency rollback | Automatic on drift threshold exceedance | Automated |

> **Why AUC-ROC ≥ 0.75 specifically.** AUC-ROC is the area under the receiver-operating-characteristic curve — it measures discrimination power independent of class imbalance. A coin flip has AUC=0.5; a perfect classifier has AUC=1.0. The 0.75 threshold corresponds to roughly 75% probability that the model ranks a randomly chosen converting issuer above a randomly chosen non-converting issuer — the threshold below which feature engineering is more cost-effective than model promotion. Promotion below 0.75 produces noise that outreach automation amplifies into wasted spend; this is the same threshold used in advertising propensity-modeling industry standards.

---

## 12. Outreach Pathway Multipliers

The composite IDOS score is adjusted by a multiplier reflecting the quality of the existing relationship between RWA Tokens and the issuer's transfer agent.

| Outreach Classification | Multiplier | Criteria |
|---|---|---|
| **Direct Referral** | 2.0× | Empire Stock Transfer client confirmed + 10,000+ shareholders of record |
| **Warm Lead** | 1.5× | Empire Stock Transfer client confirmed · any shareholder count |
| **Cold Prospect** | 1.0× | No existing Empire or platform relationship on file |

> **Empire conflict disclosure.** Patrick Mokros (RWA Tokens COO) is the founder of Empire Stock Transfer. The Outreach Pathway Multiplier favoring Empire-clientele is a commercial-pipeline acceleration mechanism, not a compliance gate — Empire's role as ST22 program qualified custodian is identical regardless of whether an issuer is sourced through the AI Module's Empire-clientele pipeline or through direct outreach. Conflict disclosed via Board Resolution No. 2026-BR-003 [6].

---

## 13. Dynamic Priority Queue

The IDOS engine maintains a continuously ordered priority queue across all target universe companies. Outreach automation consumes from the head of this queue, dispatching the highest-IDOS issuers into active sequences while maintaining a rolling view of the top 50–100 priority targets at any given time.

### Queue Refresh Triggers

| Trigger | Effect |
|---|---|
| New 8-K with score ≥0.80 | Issuer immediately re-ranked, possibly promoted to queue head |
| LDI delta >15 points after new 10-K/10-Q | Issuer flagged for re-rank |
| OTC Markets tier transition | Score recalculated, queue re-sorted |
| Form D filed | Score recalculated |
| Daily refresh at 03:00 UTC | Full recalculation across universe |

### Queue Output

The queue is exposed to authorized AI Module users (per staking tier — see §17) as:
- Real-time API: top 50–100 issuers with full signal breakdown
- Weekly digest: top 500 issuers with delta from prior week
- Custom filters: by SIC code, market cap range, IDOS range, module

---

## 14. Module-Specific IDOS Extensions

The platform's three-module overlay introduces module-specific scoring extensions. The composite IDOS is computed as `IDOS_raw × OutreachPathwayMultiplier × ModuleSpecificMultiplier`, where the module-specific multiplier captures asset-class-specific readiness signals.

### 14.1 Module 1 (Equities) — Baseline IDOS

The composite IDOS as documented in §11 is the Module 1 baseline. ModuleSpecificMultiplier = 1.0 for Module 1.

### 14.2 Module 2 (Real Estate) — Real Estate Distress Index (RDI)

For Module 2 candidates (US-domiciled SPE corporations holding commercial real estate, multifamily, or SFR), the AI Module computes a **Real Estate Distress Index** that supplements the standard IDOS.

| Signal Component | Source | Weight | Description |
|---|---|---|---|
| **NRS 92A.105 conversion readiness** | Nevada Secretary of State filings | 0.25 | LLC-to-corporation conversion required if SPE was originally an LLC [7] |
| **FIRPTA exposure** | Property title records, ownership chain | 0.20 | Non-US owners trigger 15% withholding on distributions [8] |
| **Title clarity score** | County recorder + title insurance | 0.20 | Lis pendens, clouded title, easement disputes |
| **Lender consent feasibility** | Mortgage records + loan covenants | 0.15 | CMBS pooled loans typically require lender consent for tokenization |
| **Cash flow stability** | Rent rolls + occupancy data | 0.10 | Underlying property cash flow stability |
| **Market liquidity proxy** | Comparable sales, days-on-market | 0.10 | Local CRE market conditions |

```
RDI = Σ(component × weight)  →  normalized to 0–100 scale

ModuleSpecificMultiplier (M2) = 0.5 + (RDI / 100)  →  bounded [0.5, 1.5]
```

> **Why NRS 92A.105 readiness is the highest-weighted M2 signal.** Roughly 70% of US commercial real estate is held in LLC structures, but ST22 tokenization requires a **corporation** as the issuer (because Common Class B shares are a corporate concept that doesn't translate to LLC membership interests). NRS 92A.105 conversion is the cleanest path — Nevada's statute specifically supports LLC-to-corporation conversion with continuity of asset ownership [7]. An SPE that has already filed Articles of Conversion is roughly 30 days from tokenization-ready; an SPE that has not is 60–90 days. This time delta is the single biggest predictor of M2 conversion velocity, hence the 0.25 weight.

### 14.3 Module 3 (CORECM) — Critical Minerals Distress and Opportunity Index (CMDOI)

For Module 3 candidates (US-domiciled mining, processing, or refining issuers in the strategic minerals supply chain), the AI Module computes a **Critical Minerals Distress and Opportunity Index** that supplements the standard IDOS.

| Signal Component | Source | Weight | Description |
|---|---|---|---|
| **USGS critical minerals classification** | 87 Fed. Reg. 10381 [9] + SIC/NAICS mapping | 0.25 | Mineral category determines IRA §13401 eligibility, EAR/ITAR scope |
| **CFIUS UBO graph depth** | FinCEN BOI + SEC §13(d) filings | 0.20 | Foreign-government-backing graph at 5% threshold under 31 CFR Part 800 [10] |
| **DPA Title III award status** | DOD/DOE award notifications | 0.15 | Direct domestic-supply-chain investment signal [11] |
| **IRA §13401 / 26 U.S.C. §45X eligibility** | IRS guidance + production data | 0.15 | Advanced Manufacturing Production Credit — boosts issuer cash flow [12] |
| **MSHA compliance score** | MSHA Pattern of Violations data [13] | 0.10 | Mine safety record affects investor disclosure obligations |
| **EAR/ITAR ECCN classification** | BIS guidance + technology assessment | 0.10 | Export control scope affects distribution geography |
| **Mineral rights clarity** | BLM lease records + state mining bureau | 0.05 | Federal land lease vs. private mineral rights |

```
CMDOI = Σ(component × weight)  →  normalized to 0–100 scale

ModuleSpecificMultiplier (M3) = 0.5 + (CMDOI / 100) × 1.5  →  bounded [0.5, 2.0]
```

> **Why M3 multiplier ceiling is 2.0× while M2 is 1.5×.** Module 3 represents a greenfield segment — there is no comparable competitor tokenizing US critical-minerals equity at the platform's regulatory depth. The higher ceiling reflects the strategic importance of the segment under EO 14017 [14] and the lower competitive intensity. A high-CMDOI Module 3 issuer (e.g., a USGS-listed rare-earth processor with clean CFIUS profile and active DPA Title III award) should appear at the top of the priority queue regardless of LDI or RPS, because the strategic-supply-chain opportunity dominates the conventional-distress signal.

### 14.4 Module-Specific Privacy Considerations

| Module | Additional Public Data Source | PII Risk |
|---|---|---|
| **M1** | OTC Markets Group, EDGAR | None (public companies, public filings) |
| **M2** | County recorder, Nevada SOS, FinCEN BOI | UBO information requires KYB compliance — restricted to onboarded prospects only |
| **M3** | FinCEN BOI for CFIUS UBO graph, MSHA database | Same — UBO info restricted; MSHA data is fully public per 30 CFR §50 [13] |

---

## 15. Investor-Side Wallet Profiling

The AI Module addresses the discovery problem for ST22 tokens — ensuring that accredited investors who would buy a given ST22 token know it exists.

### Wallet Behavioral Profiling

| On-Chain Signal | Investor Profile Implication |
|---|---|
| Tokenized equity holdings | Demonstrated preference for regulated tokenized assets |
| Idle USDC/PYUSD >$25,000 | Available capital for deployment |
| Historical participation in Reg D offerings | Experience with compliant Digital Securities |
| Governance token holdings (responsible protocols) | Protocol-engaged sophisticated investor |
| Average hold time >90 days | Long-horizon — lower churn, better Rule 144 fit [15] |
| LP provision in compliant pools | Active yield-seeker compatible with CEDEX economics |

### Sentiment Signal Monitoring

The module monitors public sentiment signals across X, Reddit, Discord, Telegram, and LinkedIn to identify when investor appetite is rising for specific asset classes or sectors. When social signal clustering suggests growing interest in a particular industry (mining stocks, biotech, real estate, critical minerals), the AI prioritizes ST22 tokens from issuers in those SIC/NAICS codes and escalates outreach exposure.

### Cross-Token Holder Activation

Once an investor holds a given ST22 token, the AI predicts their likelihood of purchasing other ST22s based on behavioral patterns — average hold time, sell thresholds, portfolio diversity preferences. **This creates a flywheel: early adopters of one token become the seed community for the next.**

### Accredited Investor Targeting

All outreach is filtered through accredited-investor criteria, targeting by:
- Professional indicators (LinkedIn title, fund affiliation, regulatory filings)
- Portfolio signals (on-chain holdings suggesting qualifying net worth)
- Behavioral patterns consistent with institutional decision-making

This ensures outreach reaches qualifying audiences while maximizing conversion efficiency. **All actual ST22 token delivery is gated by Empire Stock Transfer's KYC/KYB/accreditation verification** — the AI Module's targeting is for outreach, not for compliance bypass [6].

---

## 16. Launch Readiness Score (LRS / LTOE)

Post-launch analysis of GROO and beta ST22 deployments revealed that bot activity, RPC bottlenecks, and suboptimal launch timing created unnecessary volatility during the critical bonding curve phase. The Launch Timing Optimization Engine (LTOE) computes a Launch Readiness Score (LRS) that recommends optimal launch windows.

### LRS Inputs

| Signal | Source | Weight |
|---|---|---|
| Solana network conditions (RPC congestion, slot fill rate) | Helius + Triton + on-chain | 0.25 |
| Macroeconomic sentiment (risk-on/risk-off index) | Public market data feeds | 0.20 |
| Investor pool depth (Empire-verified accredited wallets ready) | Empire onboarding pipeline | 0.20 |
| Community engagement readiness (notification open rates, pre-registration) | Off-chain engagement metrics | 0.20 |
| Calendar context (avoid holidays, end-of-quarter, Fed announcements) | Public calendar data | 0.15 |

```
LRS bounded [0, 1.0]

LRS > 0.80:  EXPEDITED launch — trigger investor notifications immediately
LRS 0.55–0.80: STANDARD launch — proceed as planned
LRS < 0.55:  DEFER — recommend rescheduling within 7–14 days
```

> **Why launch timing matters more than usually appreciated.** The bonding-curve phase of GROO (the only fully-public RWA Tokens token launch to date) saw 85% bot activity in the first 24 hours, with six copycat tokens launching to capitalize on attention. Empirical analysis showed that launches during high Solana congestion produced 40% lower investor participation in the critical first 72 hours. LTOE-recommended launch windows produced 2.3× higher participation in beta tests. Cost of LRS recomputation is ~$50/month in Solana RPC fees; cost of a poorly-timed launch is hundreds of thousands of dollars in lost investor participation.

---

## 17. Staking Tier Access Gates

AI Module features are gated behind active GROO staking. This creates a direct link between platform engagement (staking) and commercial intelligence access.

| Staking Tier | Minimum Stake | AI Module Access |
|---|---|---|
| **Bronze** | 1,000 GROO | IDOS dashboard read-only — top 500 issuers by score |
| **Silver** | 10,000 GROO | Full IDOS access + weekly AI-generated prospect report |
| **Gold** | 50,000 GROO | Full EDGAR NLP Engine + OTC Markets tier alerts + investor pool analytics |
| **Platinum** | 100,000 GROO | Complete suite: real-time feeds, IDOS priority queue, LTOE, wallet profiling, outreach automation, M2 RDI, M3 CMDOI |

### Why Staking Gates Exist

Staking gates serve three purposes:

1. **Generate staking demand for GROO** (driving the 1.5% fee distribution to stakers)
2. **Ensure module users have economic alignment** with the platform (staked GROO = skin in the game)
3. **Create tiered value** that rewards larger participants with more sophisticated tooling

> **Why this is utility, not yield.** GROO staking earns 1.5% of CEDEX trading fees — a separate economic mechanism. Staking to access AI Module features is **utility consumption**, not yield generation tied to AI-driven conversions. Holders benefit through better platform capabilities, not passive income from AI activity. This distinction keeps the integration cleanly within the Category 1 Digital Commodity / Category 3 Digital Tool classification under Release No. 33-11412 [16] — if AI access fees were structured as a yield share, the Howey analysis would shift unfavorably.

---

## 18. Per-Operation Token Burns

Individual AI Module operations carry GROO token burn costs. Burns execute at the smart contract level, are irreversible, and are permanently recorded on-chain.

### Burn Schedule

| AI Module Operation | GROO Burned |
|---|---|
| EDGAR batch query execution (per 500 records) | 1,000 GROO |
| OTC Markets feed refresh subscription (monthly) | 50 GROO |
| Investor wallet behavioral report (per ST22 offering) | 250 GROO |
| Launch Readiness Score analysis (per deployment) | 500 GROO |
| Full IDOS universe refresh cycle | 1,000 GROO |
| Automated outreach sequence launch (per issuer) | 750 GROO |
| **M2 RDI scoring (per Module 2 candidate)** | 500 GROO |
| **M3 CMDOI scoring (per Module 3 candidate)** | 750 GROO |

### Deflationary Impact

As AI Module usage grows (more issuers analyzed across modules, more investors targeted, more offerings launched), circulating GROO supply decreases permanently. Combined with the 2% staking reinvestment lock (which removes GROO from circulation into the Global Pool), the effective circulating supply trends downward while staking demand trends upward.

```
MORE ISSUERS → MORE AI OPERATIONS → MORE BURNS → LOWER SUPPLY
     ↑                                                  │
     └──── LOWER SUPPLY → HIGHER STAKING VALUE → ──────┘
                          MORE STAKING DEMAND
```

### Burn Implementation

```rust
// Burns execute at the smart contract level — irreversible
pub fn burn_for_ai_operation(
    ctx: Context<AiBurn>,
    amount: u64,
    operation_type: AiOperationType,
) -> Result<()> {
    token::burn(
        CpiContext::new(
            ctx.accounts.token_program.to_account_info(),
            Burn {
                mint:      ctx.accounts.groo_mint.to_account_info(),
                from:      ctx.accounts.user_groo_account.to_account_info(),
                authority: ctx.accounts.user.to_account_info(),
            },
        ),
        amount,
    )?;

    emit!(AiBurnEvent {
        user:             ctx.accounts.user.key(),
        amount,
        operation:        operation_type,
        remaining_supply: ctx.accounts.groo_mint.supply - amount,
    });

    Ok(())
}
```

---

## 19. Data Moat and Competitive Defensibility

Every campaign executed, every issuer conversion or non-conversion, every investor wallet interaction, and every ST22 offering outcome feeds back into the module's training data. **The module improves continuously with platform scale.**

After 500 ST22 launches across the three modules, RWA Tokens will have accumulated a dataset on Digital Securities investor behavior, issuer conversion patterns, and offering timing correlations that no competitor can replicate without operating at equivalent scale and regulatory depth.

This dataset constitutes a structural moat: the AI's accuracy and efficiency improve as the platform grows, which improves commercial outcomes, which accelerates platform growth — compounding the data advantage with each issuer onboarded. **Competitors entering the issuer tokenization market without equivalent historical data will face systematically lower conversion rates and higher acquisition costs for an indefinite period.**

### Self-Reinforcing Competitive Advantage

```
ISSUER CONVERSION
    │
    ▼
ST22 TRADING VOLUME
    │
    ▼
TRANSACTION FEE REVENUE (5.00%)
    │
    ├──► Global Pool (0.44%) → DEEPER LIQUIDITY
    ├──► GROO Staking (1.50%) → HIGHER STAKING APY
    ├──► Issuer Treasury (2.00%) → ISSUER NETWORK EFFECT
    └──► Protocol Operations (1.06%) → AI MODULE INVESTMENT
                                             │
                                             ▼
                                       BETTER IDOS SCORING
                                             │
                                             ▼
                                       FASTER ISSUER CONVERSION
                                             │
                                             └─► (loop)
```

---

## 20. Performance Specifications

| Metric | Target | Measurement |
|---|---|---|
| EDGAR RSS → IDOS update latency | <60 seconds | P95 from filing publication to score change |
| 8-K trigger alert dispatch | <120 seconds | P95 from filing publication to outreach trigger |
| Daily IDOS universe refresh | <4 hours | Wall-clock for full ~15,000-issuer recompute |
| OTC Markets polling cadence | 15 minutes | Hard interval for tier change detection |
| Wallet profiling refresh | 6 hours | Standard cadence; event-driven on >$50k movements |
| LTOE recompute | 4 hours | Standard cadence; real-time on Solana congestion events |
| Model AUC-ROC | ≥0.75 | Production-promotion gate |
| Model A/B shadow duration | ≥2 weeks | Pre-promotion validation |
| Drift detection | Continuous | Automatic rollback on threshold exceedance |

---

## 21. Regulatory and Privacy Considerations

### Data Sources — All Public

| Source | Public Status | Citation |
|---|---|---|
| SEC EDGAR | Federal public database by design | [3] |
| OTC Markets Group | Tier data and company profiles published as market infrastructure | [5] |
| USGS Critical Minerals | 87 Fed. Reg. 10381 — federally published | [9] |
| MSHA POV database | 30 CFR §50 — public mine safety records | [13] |
| FinCEN BOI | Public per 31 U.S.C. §5336 (CTA) [17] | [17] |
| Solana on-chain | Permissionless public ledger | — |
| Public sentiment (X, Reddit, Discord, Telegram, LinkedIn) | Publicly accessible content | — |

### PII / PCI / PHI

**No PII, PCI, SSN, financial-account, or health information is stored.** The module's investor profiling uses on-chain wallet addresses and aggregated behavioral metrics — not personally identifiable data. UBO information for M2 and M3 candidates is restricted to onboarded prospects who have completed Empire KYB.

### Outreach Compliance

| Framework | Compliance Approach |
|---|---|
| **Reg D** | All accredited-investor outreach satisfies the verification standards of the relevant exemption under 17 CFR §230.500 *et seq.* — Empire performs the actual accreditation verification before any token delivery [4] |
| **CAN-SPAM Act** | Truthful subject lines, opt-out mechanisms, accurate sender identification per 15 U.S.C. §7704 |
| **GDPR Article 6(1)(f)** | Legitimate-interest basis for B2B outreach to public-company officers and directors named in EDGAR filings |
| **CCPA** | California-resident opt-out; no sale of personal information |
| **TCPA** | No automated calling or SMS without prior consent |

### Model Audit and Explainability

All IDOS components are auditable end-to-end. Each composite score traces to specific signal contributions which trace to specific public-data citations (filing dates, page references, news article URLs, on-chain transaction hashes). **There is no opaque "black box" in the IDOS pipeline** — XGBoost feature importance and SHAP values are exposed for every score component. This is essential for: (a) regulatory inquiry response, (b) human review of high-priority decisions, (c) debugging model drift, and (d) demonstrating that the AI Module does not influence compliance enforcement decisions [18].

---

## 22. References

- [1] OECD AI Principles, 2019 (revised 2024). Public-data-only AI architectures avoid the privacy and bias risks of proprietary or PII-based training data.
- [2] V11 consolidated no-action letter to SEC Division of Trading and Markets, Position I (CEDEX as non-exchange AMM trading venue).
- [3] U.S. Securities and Exchange Commission. EDGAR system. https://www.sec.gov/edgar/searchedgar/companysearch — public filings database since 1993.
- [4] Regulation D, 17 CFR §230.500 *et seq.* — Form D filing requirement within 15 days of first sale.
- [5] OTC Markets Group, Inc. *Marketplace Tiers and OTCID Composite Disclosure.* https://www.otcmarkets.com — OTCID renaming from "Pink Current" effective 2025.
- [6] Board Resolution No. 2026-BR-003 (Special Meeting, March 31, 2026) — Patrick Mokros conflict-of-interest disclosure (RWA Tokens COO + Empire Stock Transfer founder).
- [7] Nevada Revised Statutes Chapter 92A — Mergers, Conversions, Exchanges, and Domestications. §92A.105 (LLC-to-corporation conversion procedures).
- [8] 26 U.S.C. §897 (FIRPTA — Foreign Investment in Real Property Tax Act); 26 U.S.C. §1445 (withholding); 26 CFR §1.1445.
- [9] U.S. Geological Survey. *2022 Final List of Critical Minerals.* 87 Fed. Reg. 10381 (Feb. 24, 2022).
- [10] 31 CFR Part 800 — Regulations Pertaining to Certain Investments in the United States by Foreign Persons (CFIUS), §800.302 (covered transactions) and §800.501 (mitigation agreements).
- [11] Defense Production Act of 1950, Title III (50 U.S.C. §4531 *et seq.*) — domestic production prioritization for national defense; DOD/DOE Title III award program.
- [12] Inflation Reduction Act of 2022 §13401, codified at 26 U.S.C. §45X — Advanced Manufacturing Production Credit for critical minerals.
- [13] Federal Mine Safety and Health Act of 1977, 30 U.S.C. §801 *et seq.* MSHA Pattern of Violations criteria, 30 CFR Part 104; public reporting requirements at 30 CFR §50.
- [14] Executive Order 14017 — *America's Supply Chains.* February 24, 2021.
- [15] Securities Act Rule 144, 17 CFR §230.144 — resale safe harbor; 6-month holding period for reporting issuers.
- [16] U.S. Securities and Exchange Commission and U.S. Commodity Futures Trading Commission. *Joint Release Nos. 33-11412 and 34-105020 — Project Crypto.* March 17, 2026 — five-category federal token taxonomy; GROO Utility Token classified as Category 1 (Digital Commodity) or Category 3 (Digital Tool).
- [17] 31 U.S.C. §5336 — Beneficial Ownership Information reporting (Corporate Transparency Act); FinCEN implementing regulations 31 CFR §1010.380.
- [18] Lundberg, S. M., & Lee, S. (2017). *A Unified Approach to Interpreting Model Predictions.* SHAP — feature-importance methodology used for IDOS component attribution.

---

## Related Documentation

- [[Compliance Integration Guide](https://claude.ai/chat/Compliance-Integration-Guide)](Compliance-Integration-Guide) — Three-module compliance overlays
- [[Tokenomics Deep Dive](https://claude.ai/chat/Tokenomics-Deep-Dive)](Tokenomics-Deep-Dive) — GROO bonding curve, staking economics, fee distribution
- [[Issuer Onboarding Guide](https://claude.ai/chat/Issuer-Onboarding-Guide)](Issuer-Onboarding-Guide) — Where AI Module priority queue feeds the onboarding pipeline
- [[Network Configuration](https://claude.ai/chat/Network-Configuration)](Network-Configuration) — Module overlay service endpoints (m1-otc-tier, m2-firpta-queue, m3-cfius-prescreen, etc.)
- [[Glossary](https://claude.ai/chat/Glossary)](Glossary) — IDOS, LDI, RPS, RDI, CMDOI, LTOE, LRS terminology
- [[Priority Governance](https://claude.ai/chat/Priority-Governance)](Priority-Governance) — Model governance gates and Legal Counsel approval requirements

---

*RWA Tokens AI and IDOS Module · Groovy Company, Inc. · CIK 1499275 · Wyoming · Confidential*