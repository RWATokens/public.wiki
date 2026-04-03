# OTCM Protocol AI and IDOS Module

**EDGAR NLP Pipeline · Issuer Scoring · Wallet Profiling · Investor Targeting · Staking Gates**

Layer 9 of the nine-layer architecture — the commercial intelligence engine that converts OTCM Protocol's technical infrastructure into an active issuer acquisition pipeline and investor targeting system. This page expands on Whitepaper V8 Section 9 with scoring formulas, pipeline architecture, NLP target phrases, and staking tier access requirements.

> **Scope:** The AI Module operates exclusively at the pre-onboarding discovery and targeting layer. It does not alter or bypass any Transfer Hook security controls. All data sources are publicly available (SEC EDGAR, OTC Markets Group, on-chain Solana data). No proprietary, non-public, or personally identifiable data is accessed without explicit consent.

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
14. Investor-Side Wallet Profiling
15. Launch Readiness Score
16. Staking Tier Access Gates
17. Per-Operation Token Burns
18. Data Moat and Competitive Defensibility
19. Performance Specifications
20. Regulatory and Privacy Considerations

---

## 1. Module Overview

The Predictive Marketing AI Module is OTCM Protocol's commercial intelligence overlay. It solves two problems simultaneously:

**Issuer acquisition:** Which of the approximately 15,000 OTC-listed companies is most ready for tokenization right now? The module generates a continuously refreshed Issuer Distress and Opportunity Score (IDOS) for every company in the target universe, enabling algorithmic prioritization of outreach — processing hundreds of issuers in parallel without proportional headcount growth.

**Investor targeting:** Which verified accredited wallets on Solana are most likely to participate in the next ST22 offering? The module profiles on-chain wallet behavior and targets outreach to wallets with demonstrated accredited-investor characteristics.

### What the AI Module Is

| Property | Detail |
|---|---|
| **Purpose** | Issuer acquisition pipeline + investor targeting for ST22 offerings |
| **Data sources** | SEC EDGAR (public), OTC Markets Group (public), Solana on-chain data (public) |
| **Output** | IDOS score per issuer, ranked priority queue, investor wallet profiles |
| **Layer** | Layer 9 — commercial intelligence overlay |
| **Enforcement** | None — the module does not participate in Transfer Hook controls |
| **Access** | Gated behind GROO staking tiers |
| **Burns** | Per-operation GROO burns create deflationary pressure |

### What the AI Module Is NOT

- Not part of compliance enforcement — Transfer Hook Controls 1–42 operate independently
- Not a trading algorithm — does not execute or recommend trades
- Not a financial advisor — produces scoring data, not investment advice
- Not accessing non-public data — all sources are publicly available by design

---

## 2. Position in the Nine-Layer Stack

```
  L9  │ PREDICTIVE AI MODULE  ◄── THIS DOCUMENT
      │  EDGAR NLP · IDOS · Wallet Profiling · XGBoost
      │
      │  CONSUMES:
      │    ├─ Layer 6 oracle data (EDGAR pipeline, OTC Markets feeds)
      │    └─ On-chain Solana data (wallet behavior, transaction patterns)
      │
      │  PRODUCES:
      │    ├─ IDOS scored issuer priority queue → Issuer Onboarding (Layer 5)
      │    └─ Investor wallet profiles → Offering notifications
      │
  L8  │ Wallet Infrastructure
  L7  │ Protocol Governance
  L6  │ Oracle Network ◄── EDGAR pipeline shared with Layer 9
  L5  │ CEDEX Exchange
  L4  │ Custom AMM Engine
  L3  │ Global Unified Liquidity Pool
  L2  │ Security Enforcement (42 Transfer Hook controls)
  L1  │ Solana Foundation
```

The EDGAR data pipeline serves dual consumers: Layer 2 (Transfer Hook Control 12 — issuer eligibility verification) uses filing data for compliance enforcement. Layer 9 (AI Module) uses the same filing data for distress scoring and issuer prioritization. The pipeline is shared; the consumers are independent.

---

## 3. SEC EDGAR Integration Architecture

SEC EDGAR is the authoritative public record for all U.S. registered and reporting companies. For the AI Module, EDGAR functions as a real-time issuer distress signal monitor.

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
| **Form D** | Issuer Reg D registration verification — confirms offer properly filed within 15 days | Capital raise timing + urgency scoring — early Form D indicates active raise |
| **10-K / 10-Q** | Current information status — confirms issuer is not delinquent | Liquidity Distress Index NLP scan — financial statement distress analysis |
| **Form 8-K** | Regulatory action detection — enforcement, bankruptcy, officer changes | Real-time distress trigger alerts — material events flagged for IDOS update |
| **DEF 14A** | Active SEC reporting verification — proxy confirms ongoing compliance | Shareholder count extraction — feeds IDOS scoring and issuer prioritization |
| **Rule 15c2-11 status** | Trading eligibility — non-compliant issuers halted at Control 12 | Tier degradation scoring — tracks degradation path for outreach prioritization |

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
  ├─ Normalize to OTCM issuer record format
  │
  ├──► Layer 2 (Control 12): Issuer eligibility updates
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
| Both feeds down | Layer 2 continues with last confirmed data | P2 alert. IDOS queue frozen until restored. |

---

## 5. Natural Language Processing — Liquidity Distress Index

Annual reports (10-K) and quarterly reports (10-Q) contain Management Discussion and Analysis (MD&A) sections where management discloses material conditions. The AI Module applies NLP-based sentiment and keyword extraction, constructing a Liquidity Distress Index (LDI) for each issuer — normalized to a 0–100 scale, updated on each new filing.

### Target Phrase Weights

| Weight | Target Phrases |
|---|---|
| **HIGH (2.0x)** | "no established trading market exists" · "shareholders may have difficulty selling" |
| **HIGH (2.0x)** | "limited or no market maker activity" · "no assurance that a liquid market will develop" |
| **MEDIUM (1.5x)** | "thin trading volume" · "limited trading market" · "no broker-dealer has agreed to make a market" |
| **INDICATOR (1.0x)** | "OTC Markets" · "Pink Sheets" · "15c2-11" · "delisted" · "trading was suspended" |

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
  ├─ Tokenize text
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
| **5.02** | Departure / appointment of officers | 0.65 | Medium — board restructuring. Monitor follow-on filings. |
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

| Shareholder Count | Impact Tier | IDOS Weight |
|---|---|---|
| 25,000+ | Critical impact | 1.0 (maximum weight) |
| 10,000–25,000 | High impact | 0.85 |
| 5,000–10,000 | Significant impact | 0.65 |
| 1,000–5,000 | Moderate impact | 0.40 |
| <1,000 | Lower impact | 0.20 |

Shareholder count is log-normalized in the composite IDOS calculation — preventing extreme outliers from dominating the score while preserving the ranking signal.

---

## 8. Form D Filing Intelligence

Every company raising capital under Regulation D files Form D with EDGAR within 15 days of the first sale. The module monitors Form D filings to identify companies actively capital-raising but lacking public market liquidity.

### Urgency Scoring

| Form D Signal | Urgency | Rationale |
|---|---|---|
| Form D filed 12–24 months ago, no subsequent filings, no active trading | **Highest** | Company exhausted private raise capacity. No public liquidity alternative. |
| Form D filed <12 months ago, no trading market | **High** | Active raise, no secondary market — receptive to CEDEX as liquidity path |
| Form D filed with active trading market | **Low** | Company has existing liquidity — lower tokenization urgency |
| No Form D on file | **Neutral** | Not currently raising — score based on other signals |

---

## 9. OTC Markets Group Integration

OTC Markets Group operates the marketplace infrastructure for OTC securities and maintains the most comprehensive public dataset on target issuers. Their tiered structure encodes issuer health in ways that map directly to OTCM's prospecting strategy.

### Tier Degradation Tracking

Downward tier movement is the most actionable signal. A company falling from OTCQB to Pink Sheets, or from Pink Current to Limited/No Information, represents shareholders moving from limited liquidity to zero liquidity.

| Tier Transition | Signal Strength | Outreach Timing |
|---|---|---|
| OTCQB → Pink Current | Medium — early distress | Standard nurture sequence |
| Pink Current → Pink Limited | High — liquidity degrading | Accelerated outreach |
| Pink Limited → Pink No Information | Very high — approaching dark | Urgent outreach |
| Pink → Grey Market / Dark | Critical — zero liquidity | Immediate outreach (30-day window) |
| Expert Market designation | Critical — retail access revoked | Same |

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

The module constructs a Recovery Probability Score (RPS) for each issuer using price trajectory, volume trend, and trading activity metrics. Low RPS indicates minimal likelihood of organic market revival — these companies score highest for tokenization urgency because their boards have fewer viable alternatives.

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

---

## 11. Composite IDOS Score Architecture

The Issuer Distress and Opportunity Score synthesizes all EDGAR and OTC Markets signals into a single normalized composite score for each company in the ~15,000-company target universe. Refreshed continuously as new data arrives.

### Signal Weights and Refresh Cadence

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

IDOS_final = IDOS_raw × OutreachPathwayMultiplier
```

---

## 12. Outreach Pathway Multipliers

The composite IDOS score is adjusted by a multiplier reflecting the quality of the existing relationship between OTCM Protocol and the issuer's transfer agent.

| Classification | Multiplier | Criteria |
|---|---|---|
| **Direct Referral** | 2.0x | Empire Stock Transfer client confirmed + 10,000+ shareholders of record |
| **Warm Lead** | 1.5x | Empire Stock Transfer client confirmed, any shareholder count |
| **Cold Prospect** | 1.0x | No existing Empire or OTCM relationship on file |

### Why Empire Clients Score Higher

Empire Stock Transfer serves 530+ publicly traded companies. Companies already in Empire's client base have an existing custody relationship — the most complex part of ST22 onboarding is already in place. Conversion from Empire client to ST22 issuer requires significantly less legal and operational work, producing higher conversion rates and shorter onboarding timelines.

---

## 13. Dynamic Priority Queue

The IDOS engine maintains a continuously ordered priority queue across all target universe companies. Outreach automation consumes from the head of this queue.

```
PRIORITY QUEUE (continuously ranked)
  │
  ├─ Position 1:   IDOS = 92.4  │ Bankruptcy 8-K + 15,000 shareholders + Empire client
  ├─ Position 2:   IDOS = 87.1  │ Dark company + high LDI + Form D expired
  ├─ Position 3:   IDOS = 84.6  │ Tier degradation + low RPS + Empire warm lead
  │  ...
  ├─ Position 50:  IDOS = 61.2  │ Standard distress + moderate shareholder count
  │  ...
  └─ Position 15,000: IDOS = 3.1 │ Healthy company, active market, low urgency
```

### Queue Properties

| Property | Specification |
|---|---|
| Depth | 15,000+ issuers (full target universe) |
| Storage | Memory-resident with persistent backing store |
| Re-ranking | Continuous — any new data point triggers re-sort |
| Top targets | Rolling view of top 50–100 for active outreach |
| Outreach dispatch | Automated — highest IDOS consumed from queue head |
| Trigger delay | <2 minutes from IDOS threshold breach to outreach sequence launch |

---

## 14. Investor-Side Wallet Profiling

The module profiles on-chain wallet behavior to identify and target verified accredited wallets on Solana for ST22 offering notifications.

### Behavioral Signals

| Signal | Source | Indicates |
|---|---|---|
| **Historical transaction volume** | Solana on-chain | Investment capacity |
| **DeFi protocol participation** | Solana on-chain | Financial sophistication |
| **Token portfolio diversity** | Solana on-chain | Investment breadth |
| **Stablecoin holdings** (USDC/PYUSD) | Solana on-chain | Available capital for ST22 purchase |
| **Empire verification status** | Empire MSF | Already KYC-verified — conversion-ready |
| **GROO staking status** | OTCM staking contract | Platform-engaged — high conversion |
| **Previous ST22 participation** | CEDEX trading history | Repeat investor — highest conversion |

### Wallet Scoring

The module generates a Wallet Engagement Score (WES) for Solana wallets matching accredited-investor behavioral profiles:

```
WES = f(tx_volume, defi_activity, stablecoin_balance,
        empire_verified, groo_staked, st22_history)

WES > 0.80:  High-priority targeting — personalized notification
WES 0.50–0.80: Standard targeting — offering announcement
WES < 0.50:  Monitor only — no active outreach
```

### Compliance Constraint

All investor targeting operates within Reg D general solicitation parameters — targeting only verified or verifiable accredited investors. The module enforces this programmatically, filtering wallet profiles through accreditation criteria before any outreach sequence triggers. Wallets that cannot be verified as accredited are excluded from all targeting — no exceptions.

---

## 15. Launch Readiness Score

For issuers in the active onboarding pipeline, the module generates a Launch Readiness Score (LRS) assessing optimal offering timing based on market conditions, investor demand signals, and platform capacity.

### LRS Inputs

| Input | Source | Weight |
|---|---|---|
| Investor demand signals | Wallet profiling — interested wallets for this issuer category | 0.30 |
| Solana network conditions | Gas fees, congestion, block reliability | 0.20 |
| CEDEX liquidity depth | Current Global Pool TVL and depth per trading pair | 0.20 |
| Similar issuer performance | Recent ST22 offering conversion rates for comparable issuers | 0.15 |
| Macro sentiment | Stablecoin inflow/outflow on Solana | 0.15 |

### LRS Thresholds

| LRS | Recommendation | Action |
|---|---|---|
| >0.80 | Strong launch window | Expedited investor notification sequence (first 72 hours) |
| 0.60–0.80 | Favorable conditions | Standard launch timing |
| 0.40–0.60 | Acceptable | Launch proceeds with standard expectations |
| <0.40 | Suboptimal | Recommend delay — investor demand or market conditions weak |

LRS updates every 4 hours, with real-time updates triggered by significant Solana congestion events or large stablecoin movements.

---

## 16. Staking Tier Access Gates

AI Module features are gated behind active GROO staking. This creates a direct link between platform engagement (staking) and commercial intelligence access.

| Staking Tier | Minimum Stake | AI Module Access |
|---|---|---|
| **Bronze** | 1,000 GROO | IDOS dashboard read-only — top 500 issuers by score |
| **Silver** | 10,000 GROO | Full IDOS access + weekly AI-generated prospect report |
| **Gold** | 50,000 GROO | Full EDGAR NLP Engine + OTC Markets tier alerts + investor pool analytics |
| **Platinum** | 100,000 GROO | Complete suite: real-time feeds, IDOS priority queue, LTOE, wallet profiling, outreach automation |

### Why Staking Gates Exist

Staking gates serve three purposes: they generate staking demand for GROO (driving the 1.5% fee distribution), they ensure module users have economic alignment with the platform (staked GROO = skin in the game), and they create tiered value that rewards larger participants with more sophisticated tooling.

---

## 17. Per-Operation Token Burns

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

### Deflationary Impact

As AI Module usage grows (more issuers analyzed, more investors targeted, more offerings launched), circulating GROO supply decreases permanently. Combined with the 2% staking reinvestment lock (which removes GROO from circulation into the Global Pool), the effective circulating supply trends downward while staking demand trends upward.

```
MORE ISSUERS → MORE AI OPERATIONS → MORE BURNS → LOWER SUPPLY
     ↑                                                  │
     └──── LOWER SUPPLY → HIGHER STAKING VALUE → ──────┘
                          MORE STAKING DEMAND
```

---

## 18. Data Moat and Competitive Defensibility

Every campaign executed, every issuer conversion or non-conversion, every investor wallet interaction, and every ST22 offering outcome feeds back into the module's training data. The module improves continuously with platform scale.

### Flywheel

```
ISSUER CONVERSION → ST22 TRADING VOLUME → FEE REVENUE
       ↑                                        │
       │                                        ▼
BETTER AI ACCURACY ←── TRAINING DATA ←── DEEPER POOL
       │                                        │
       ▼                                        ▼
LOWER ACQUISITION     MORE ATTRACTIVE PLATFORM
COSTS                 FOR NEXT ISSUER + INVESTOR
```

After 500 ST22 launches, OTCM Protocol will have accumulated a dataset on Digital Securities investor behavior, issuer conversion patterns, and offering timing correlations that no competitor can replicate without operating at equivalent scale. This dataset constitutes a structural moat: the AI's accuracy improves as the platform grows, which improves commercial outcomes, which accelerates growth — compounding with each issuer onboarded.

---

## 19. Performance Specifications

| Metric | Specification |
|---|---|
| **IDOS refresh — 8-K trigger** | <60 seconds from EDGAR RSS publication to score update |
| **IDOS full universe refresh** | Every 24 hours + continuous partial refresh on real-time events |
| **EDGAR full-text search throughput** | 1,000 CIKs per batch cycle |
| **OTC Markets tier change detection** | Near real-time (15-minute polling) |
| **Investor wallet profile refresh** | Every 6 hours + event-driven on large on-chain movements |
| **Launch Readiness Score** | Every 4 hours + real-time on Solana congestion events |
| **Priority queue depth** | 15,000+ issuers, memory-resident with persistent backing |
| **Empire cross-reference match** | <5 seconds on new issuer ingestion |
| **Outreach sequence trigger delay** | <2 minutes from IDOS threshold breach |

---

## 20. Regulatory and Privacy Considerations

### Data Sources — All Public

| Source | Public? | Licensing |
|---|---|---|
| SEC EDGAR | Yes — operated for universal public access | No license required |
| OTC Markets Group | Yes — market infrastructure data | Public tier data free; enhanced feeds via subscription |
| Solana blockchain | Yes — all on-chain data is public | No license required |
| LinkedIn / public web | Yes — publicly available professional profiles | Standard web access |

### Privacy Compliance

| Requirement | Implementation |
|---|---|
| **Issuer data** | All from EDGAR (public) — no non-public information |
| **Investor wallet data** | On-chain Solana data (inherently public) |
| **Off-chain identity enrichment** | Limited to publicly available professional sources |
| **Investor outreach** | CAN-SPAM Act compliant, GDPR Article 6(1)(f) legitimate interest |
| **Offering notifications** | Rule 506(c) general solicitation parameters enforced programmatically |
| **PII handling** | Module does not store SSN, payment cards, or health information |
| **Data retention** | Subject to OTCM Protocol Privacy Policy and annual compliance audit |

### Rule 506(c) Compliance Gate

The AI Module enforces Reg D Rule 506(c) compliance programmatically. All investor targeting filters through accreditation verification criteria before outreach. Wallets that cannot be verified as belonging to accredited investors are excluded from all targeting sequences. This is a code-enforced gate, not a policy.

---

## Related Documentation

- Whitepaper V8 Section 9 — AI Module complete technical specification
- Oracle Integration Guide — EDGAR pipeline architecture (shared with Layer 2)
- Tokenomics Deep Dive — Staking tiers, burn mechanics, fee distribution
- Issuer Onboarding Guide — 9-stage process that AI Module feeds into
- Empire Stock Transfer Integration — Empire client cross-reference for outreach multipliers

---

*OTCM Protocol AI and IDOS Module · V8.0 · March 2026*
