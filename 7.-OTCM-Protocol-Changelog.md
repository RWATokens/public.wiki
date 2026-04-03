# OTCM Protocol Changelog

**Version History · Breaking Changes · Migration Notes**

All notable changes to OTCM Protocol's on-chain programs, SDK, and infrastructure are documented below. Format follows Keep a Changelog conventions. Versions are semantic: MAJOR.MINOR.PATCH.

---

## Version Summary

| Version | Date | Codename | Significance |
|---|---|---|---|
| **8.0.0** | March 2026 | — | Common Class B backing. SEC Release 33-11412 alignment. 15-section whitepaper. Production-ready. |
| **7.0.0** | September 2025 | — | HoldingPeriodAccount replaces VestingConfig. Rule 144 / Reg S on-chain enforcement. Category 1 Model B. |
| **6.0.0** | June 2025 | — | Nine-layer architecture formalized. 42 Transfer Hook controls defined. Global Unified Pool designed. |
| **5.0.0** | March 2025 | — | Five-layer architecture. Bonding curve engine. Initial Transfer Hook prototype. |
| **Beta** | Oct–Dec 2025 | Alesia | GROO, GRLF, MSPC mainnet beta. Empirical validation of all security assumptions. |

---

## V8.0.0 — March 2026

**Common Class B · SEC Release 33-11412 · Production Architecture**

The V8 release is the production-ready specification. The single architectural change — Common Class B shares replacing Preferred Series M as the backing instrument — was directed by the SEC Crypto Task Force on March 30, 2026. All other changes are documentation, infrastructure, and regulatory alignment.

### Breaking Changes

| Change | Impact | Migration |
|---|---|---|
| **Backing instrument: Common Class B replaces Series M** | Custody oracle field renamed: `series_m_balance` → `common_b_balance`. Error 6001 message updated. Controls 1–7, 38, 40 verify against Common B. | Update all oracle integrations to read `common_b_balance`. Update error handling strings. 45-item change register published. |
| **CEDEX URL: cedex.market** | Old URLs (cedex.otcm.io, otcm.vip) are obsolete | Update all API base URLs, documentation links, and frontend references to cedex.market |
| **GROO classified as Utility Token** | GROO is NOT a security, NOT an STO, NOT backed by shares. Two-token architecture formalized. | Remove any reference to "GROO STO", "OTCM STO", "OTCM Security Token", or "Series S Preferred" from all GROO contexts. |

### New Features

- **SEC Release No. 33-11412 alignment** — ST22 tokens classified as Category 5 Digital Securities. Platform operates under Category 1 Model B per January 28, 2026 Joint Staff Statement.
- **Two-token architecture formalized** — (1) GROO Utility Token (ecosystem utility, no backing) and (2) ST22 Digital Securities (Common B, issuer equity). Distinct regulatory frameworks, economic roles, and compliance requirements.
- **Certificate of Designation** — Each issuer files Certificate of Designation specifying Common B shareholder rights with the Secretary of State of their jurisdiction of incorporation. Not Wyoming — the issuer's own state.
- **GENIUS Act stablecoin settlement** — All ST22 purchases via USDC/PYUSD. Not fiat wire, not SOL. ADR-009 documents rationale.
- **15-section whitepaper complete** — Sections 1–15 plus Glossary. All former appendices incorporated into parent sections.
- **Beta validation findings incorporated** — Appendix H (now Section 3) documents GROO/GRLF/MSPC forensics with finding-to-architecture mapping table.
- **Alesia Doctrine** — Strategic framework from beta incidents formally documented. Circumvallation (liquidity containment) + Contravallation (bot defense) directly informs nine-layer architecture.
- **Complete GitHub documentation suite** — Whitepaper V8, SDK Reference, Smart Contract Reference, Security Model, CEDEX API Reference, Deployment Guide, Architecture Decision Records, Changelog, Home, Sidebar.

### Deprecated (V8)

| Deprecated Item | Replacement | Notes |
|---|---|---|
| `series_m_balance` (oracle field) | `common_b_balance` | Custody oracle payload updated |
| "Series M" / "Preferred Series M" | "Common Class B" | All issuer-facing documents |
| cedex.otcm.io | cedex.market | URL change |
| otcm.vip | cedex.market | URL obsolete |
| frank@otcmeme.com | frank@otcm.io | Contact updated |
| "Howey Shield" | Removed entirely | Framework obsolete |
| "Security Meme Token" / "SMT" | "ST22 Digital Securities" (issuers) / "GROO Utility Token" (GROO) | Terminology replaced |
| Whitepaper V6 / V7 references | Whitepaper V8 | All prior versions superseded |
| Jeff Turner / JDT Legal / CLO | "Legal Counsel" | Attribution retired |
| "illiquid OTC microcap" / "trapped shareholders" | Professional institutional framing | No distress narratives |
| "Pink Current" (OTC tier) | "OTCID" | OTC Markets Group renamed tier |
| Five-Year revenue projections | Removed | Technical whitepaper, not marketing |

### Infrastructure Changes

- Dedicated Helius RPC cluster (500+ req/sec) replaces shared tier
- Triton backup RPC configured for failover
- Jito Block Engine integration for MEV protection (ADR-010)
- Datadog monitoring + PagerDuty escalation configured
- Oracle relay services production-ready (custody, OFAC, AML, TWAP, EDGAR)

### Regulatory Changes

- SEC Release No. 33-11412 (March 17, 2026) — Category 5 Digital Securities taxonomy
- January 28, 2026 Joint Staff Statement — Category 1 / Category 2 framework
- SEC Crypto Task Force March 30, 2026 directive — Common Class B backing
- GENIUS Act alignment for stablecoin settlement
- CFTC Letters 25-39 and 26-05 identified as relevant

### Account Schema Changes

```
SecurityConfig:
  V7 → V8: No schema change. Version field updated to 8.

CustodyOracle:
  V7: series_m_balance (u64)
  V8: common_b_balance (u64)  ← RENAMED

HoldingPeriodAccount:
  V7 → V8: No schema change. Version field updated to 8.

All other accounts: unchanged from V7.
```

---

## V7.0.0 — September 2025

**Rule 144 / Reg S On-Chain Enforcement · Category 1 Model B Alignment**

The V7 release replaced the issuer vesting model with investor holding period enforcement — the most significant compliance architecture change in the protocol's history. Control 24 was completely rewritten. The HoldingPeriodAccount replaced VestingConfig. The platform shifted from issuer-focused tokenomics to investor-focused regulatory compliance.

### Breaking Changes

| Change | Impact | Migration |
|---|---|---|
| **VestingConfig replaced by HoldingPeriodAccount** | Account schema completely changed. New PDA seeds. New fields (jurisdiction, purchase_timestamp, holding_period_secs). | Deploy new HoldingPeriodAccount PDA per investor-mint pair. VestingConfig accounts deprecated — existing tokens must migrate. |
| **Control 24 rewritten** | Error 6024 meaning changed: was VestingLocked (issuer vesting not elapsed), now TokensLocked (Rule 144 / Reg S not elapsed) | Update error handling. New error includes jurisdiction and unlock timestamp in details. |
| **Category 3 controls renamed** | Was "Vesting Enforcement" (8 controls). Now "Investor Eligibility & Holding Period Enforcement" (8 controls). | Update documentation and monitoring dashboards. |
| **Five-layer → nine-layer architecture** | Layers 6–9 added (Oracle Network, Governance, Wallet, AI Module). Layer numbering changed. | Update all architecture references. |
| **Offering exemptions: Reg D / Reg S** | All ST22 offerings exclusively under Reg D (US accredited) and Reg S (non-US) | No 506(c) qualifier. Empire Stock Transfer is sole investor onboarding authority. |

### New Features

- **HoldingPeriodAccount** — Per-investor-mint PDA recording purchase timestamp, jurisdiction (US/NonUS), and holding period duration. Created at token delivery. One per investor-mint pair.
- **Rule 144 enforcement** — 6-month holding period (15,778,800 seconds) for US accredited investors (Reg D). On-chain. No early unlock path.
- **Reg S enforcement** — 12-month distribution compliance period (31,536,000 seconds) for non-US investors. On-chain. No early unlock path.
- **Jurisdiction flag** — Set by Empire Stock Transfer at investor onboarding. Immutable per HoldingPeriodAccount. Determines which holding period applies.
- **Category 1 Model B alignment** — Architecture designed to satisfy January 28, 2026 Joint Staff Statement requirements. Issuer-sponsored. DLT in official shareholder records. Direct beneficial ownership.
- **Nine-layer architecture** — Layers 6–9 added: Oracle Network, Protocol Governance, Wallet Infrastructure, Predictive AI Module. Complete infrastructure stack formalized.
- **Empire Stock Transfer as sole onboarding authority** — KYC, KYB, AML, OFAC/SDN, wallet verification all handled by Empire. OTCM Portal routes to Empire's dashboard. OTCM does not perform investor onboarding.
- **42 controls expanded to eight categories** — Custody Verification, Investor Verification, Position Limits, Circuit Breakers, Holding Period, Sanctions, Protective Conversion, Governance & Audit.

### Deprecated (V7)

| Deprecated Item | Replacement | Notes |
|---|---|---|
| `VestingConfig` (account) | `HoldingPeriodAccount` | Complete schema replacement |
| `VestingLocked` (Error 6024) | `TokensLocked` (Error 6024) | Error code retained, meaning changed |
| `vesting.rs` (state file) | `holding_period.rs` | File renamed |
| 5-tranche issuer vesting schedule | Investor holding period (Rule 144 / Reg S) | Architectural shift: issuer vesting → investor compliance |
| Five-layer architecture | Nine-layer architecture | Layers 6–9 added |
| Per-issuer bonding curve / FLP | Global Unified CEDEX Liquidity Pool | Liquidity model changed |

### Account Schema Changes

```
NEW: HoldingPeriodAccount (84 bytes)
  PDA: [b"holding-period", mint, beneficiary]
  Fields: version, beneficiary, mint, purchase_timestamp,
          jurisdiction (US/NonUS), holding_period_secs, is_locked, bump

REMOVED: VestingConfig (nested in SecurityConfig)
  Was: total_allocation, released_amount, start_timestamp,
       cliff_duration, vesting_duration, release_schedule

SecurityConfig:
  V6: holding_period_config did not exist. Had vesting_config.
  V7: holding_period_config (HoldingPeriodConfig) replaces vesting_config.
       New fields: enabled (bool), rule_144_secs (i64), reg_s_secs (i64).
```

---

## V6.0.0 — June 2025

**Nine-Layer Architecture · 42 Controls Defined · Global Pool Designed**

The V6 release formalized the complete architecture. The 42 Transfer Hook controls were defined, categorized, and assigned error codes. The Global Unified CEDEX Liquidity Pool concept was introduced. The Custom AMM (CPMM) was specified. The Predictive AI Module (IDOS) was designed.

### New Features

- **42 Transfer Hook controls** — Complete control specification across six categories (V6 numbering): Balance Validation, Identity Verification, Vesting Enforcement, Market Integrity, Emergency, Audit.
- **Error code registry (6001–6042)** — Every control assigned a unique error code. CEI integrity checks (6007–6019). Market integrity (6020–6025). Emergency (6036–6042).
- **Global Unified CEDEX Liquidity Pool** — Single shared pool serving all issuers. LP burned at initialization. Protocol-owned. Self-reinforcing via 0.44% fee allocation.
- **Custom CPMM AMM** — Constant Product Market Maker (x × y = k) with u128 overflow-safe arithmetic. Purpose-built because external DEXs bypass Transfer Hooks.
- **CEDEX exchange** — Compliant Exchange for Digital Securities. Dual-layer: centralized order matching + decentralized Solana settlement.
- **Oracle Network** — Five oracle categories: custody (Empire Ed25519), OFAC/SDN, AML (Chainalysis + TRM Labs), TWAP (Pyth Network), EDGAR.
- **Predictive AI Module (IDOS)** — Issuer Distress and Opportunity Score. XGBoost model. EDGAR NLP pipeline. Wallet behavioral profiling. LTOE.
- **Protocol Governance** — On-chain proposal/voting. Multi-sig thresholds. 48-hour timelock. Immutable Transfer Hook controls outside governance scope.
- **5% fee structure** — Total fee with distribution: 2% issuer, 1.5% staking, 1.06% protocol, 0.44% Global Pool (locked).
- **Circuit breaker architecture** — Price halt (>10% in 5 min), price impact (>2% TWAP deviation), volume halt (>30% daily sell), oracle failure.
- **SecurityConfig PDA** — Per-mint security configuration account. All 42 control parameters stored on-chain.
- **Ed25519 custody attestation** — Empire signs custody balance per Solana block. Verified by Solana native precompile.
- **Formal verification specification** — Six Certora Prover invariants defined for pre-mainnet verification.

### Account Schemas Introduced

```
SecurityConfig (~376 bytes)
  PDA: [b"security-config", mint]

VestingConfig (nested in SecurityConfig)
  Fields: total_allocation, released_amount, start_timestamp,
          cliff_duration, vesting_duration, release_schedule

VolumeTracker (217 bytes, nested in SecurityConfig)
  Fields: volume_window[24], current_hour_index, last_update_slot,
          average_daily_volume, spike_multiplier

CustodyOracle (164 bytes)
  PDA: [b"custody-oracle", mint]

OFACOracle
  PDA: [b"ofac-oracle"]

AMLOracle
  PDA: [b"aml-oracle", wallet]
```

---

## V5.0.0 — March 2025

**Five-Layer Architecture · Bonding Curve · Initial Transfer Hook**

The V5 release was the initial architecture. Five layers. Bonding curve price discovery. Prototype Transfer Hook with basic controls. Token launching via OTCM.Fun platform.

### Features

- Five-layer architecture: Blockchain Foundation, Core Protocol, Protocol Logic, Application Services, User Interface
- Bonding curve engine — polynomial price formula P(s) = k₁s² + k₂s + k₃
- Initial Transfer Hook prototype — basic wallet limits and circuit breakers
- Pool Factory Contract — deploys perpetual liquidity pools
- Liquidity Vault — minimum 30% permanently locked
- Fee Distributor — 1.1% bonding curve phase, 0.4% post-graduation
- Oracle Integration — Empire Stock Transfer custody + Pyth price feeds
- OTCM.Fun anti-sniper Transfer Hook system
- React web application + React Native mobile

### Notes

V5 assumed token graduation to external DEXs (Raydium). This assumption was invalidated by beta testing (see ADR-002). V5 architecture is fully superseded by V6+ nine-layer design.

---

## Beta Releases — October–December 2025

**GROO · GRLF · MSPC · Mainnet Validation**

Three beta deployments on Solana Mainnet provided empirical validation of all security assumptions — and proved that external DEX trading is architecturally incompatible with Transfer Hook enforcement.

### Beta 1: GROO — October 31, 2025

| Metric | Result |
|---|---|
| Peak market cap | $6,000,000 |
| Post-attack market cap | $250,000 (-95.8%) |
| Sniper bots | ~1,000+ coordinated wallets |
| Value extracted | ~$5,750,000 |
| Controls bypassed on Raydium | 42 of 42 |

**Outcome:** Proved external DEXs bypass all Transfer Hook controls. Directly led to ADR-002 (Custom AMM) and the Alesia Doctrine.

### Beta 2: MSPC — November 2025

| Metric | Result |
|---|---|
| Copycat tokens | 13 across external platforms |
| RPC bottleneck | 50 sendTx/sec exceeded |
| Security bypass | Cooldown controls bypassed beyond RPC limit |

**Outcome:** Proved RPC capacity must scale for launch volumes. Led to Helius dedicated cluster upgrade (500+ req/sec) and Triton failover.

### Beta 3: GRLF — December 1–3, 2025

| Metric | Result |
|---|---|
| Price collapse | -93.69% |
| Bot share | 85% of all activity (34 of 40 transactions) |
| Human share | 15% (6 transactions) |
| Copycat tokens | 6 across Pump.fun, Raydium, Moonshot |
| Unauthorized LP | Created by third-party bot 54 min after mint |

**Outcome:** Proved unauthorized LP creation and copycat deployment are primary attack vectors. Led to protocol-controlled pool creation and Empire-verified issuer-only token creation on CEDEX.

### Combined Beta Findings → V8 Architecture

| Finding | V8 Response | ADR |
|---|---|---|
| External DEXs bypass all 42 controls | Custom AMM + CEDEX only | ADR-002 |
| 85% bot activity | Jito MEV protection | ADR-010 |
| 19 copycat tokens | Empire-verified issuers only | — |
| Unauthorized LP creation | Protocol-controlled pools | — |
| RPC bottleneck | Helius dedicated + Triton failover | — |
| $5.75M extracted (GROO) | Circuit breakers + wallet limits + holding periods | — |

---

## Migration Guides

### V7 → V8 Migration

**Scope:** Limited. V8 changes are confined to backing instrument reference.

1. **Oracle integration:** Change field name from `series_m_balance` to `common_b_balance` in all custody oracle reads.

2. **Error handling:** Update Error 6001 display string from "custodied shares" to "Common B shares." Error code (6001) unchanged.

3. **Documentation:** Replace all "Series M" / "Preferred Series M" references with "Common Class B." 45-item change register available.

4. **URLs:** Update cedex.otcm.io → cedex.market in all configurations.

5. **Schema version:** SecurityConfig, HoldingPeriodAccount, CustodyOracle version fields update to 8. No structural schema change.

### V6 → V7 Migration

**Scope:** Significant. Account schema replacement.

1. **Account migration:** VestingConfig accounts must be replaced with HoldingPeriodAccount PDAs. New PDA seeds: `[b"holding-period", mint, beneficiary]`.

2. **Control 24 rewrite:** All error handling for Error 6024 must be updated. New meaning: TokensLocked (holding period). New error details include `jurisdiction`, `holding_period_secs`, `unlock_timestamp`.

3. **Architecture layers:** Five-layer references must be updated to nine-layer architecture. Layer numbers changed.

4. **Offering framework:** Update to Reg D / Reg S exclusive. Remove any references to other offering exemptions.

5. **Empire onboarding:** Empire Stock Transfer is now sole investor onboarding authority. Remove any direct OTCM investor onboarding references.

---

## Upcoming (Q3 2026)

### Mainnet Launch

- All five on-chain programs deployed to Solana Mainnet-Beta
- CEDEX live at cedex.market
- First 10 ST22 Digital Securities listings
- Empire Stock Transfer investor onboarding live
- Solana Treasury funded
- Oracle relay services in production
- Monitoring and alerting fully operational

### Post-Launch Roadmap

| Phase | Timeline | Targets |
|---|---|---|
| Growth | Q4 2026–Q1 2027 | 100+ issuer listings, UK/EU/UAE expansion, GROO CEX listings |
| Expansion | 2027–2028 | 1,000+ issuers, Wormhole NTT cross-chain, Reg A+ retail, governance activation |
| Scale | 2028+ | Global Perpetual Market Infrastructure, EVM compatibility, foreign exchange tokenization |

---

## Related Documentation

- [Architecture Decisions](Architecture-Decisions) — ADR-001 through ADR-010 documenting why each decision was made
- [Smart Contract Reference](Smart-Contract-Reference) — Current program specifications
- [Deployment Guide](Deployment-Guide) — Build, deploy, and verify procedures
- [Whitepaper V8](Whitepaper-V8) — Authoritative technical specification

---

*OTCM Protocol Changelog · V8.0 · March 2026*
