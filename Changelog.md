<html><head></head><body><h1>RWA Tokens Changelog</h1>
<p><strong>Version History · Breaking Changes · Migration Notes</strong></p>
<p>All notable changes to the RWA Tokens platform's on-chain programs, SDK, and infrastructure are documented below. Format follows Keep a Changelog conventions. Versions are semantic: MAJOR.MINOR.PATCH.</p>
<blockquote>
<p><strong>Brand transition note.</strong> Releases V8.0.0 and earlier shipped under the predecessor brand "OTCM Protocol." The "OTCM Protocol" dba was cancelled on May 1, 2026; corporate identity is now Groovy Company, Inc. (Wyoming domicile, Atlanta GA principal office). The V10.0.0 release is the first under the new brand. CEDEX, ST22, and GROO remain valid product / instrument names. Historical entries are preserved with their original branding for accuracy.</p>
</blockquote>
<hr>
<h2>Version Summary</h2>

Version | Date | Codename | Significance
-- | -- | -- | --
10.0.0 | May 2026 | — | RWA Tokens rebrand · Three-module architecture · Schema v10 · Programs renamed rwa_* · USDC settlement · 8 Certora invariants
8.0.0 (pre-rebrand) | March 2026 | — | Final release under OTCM Protocol brand. Common Class B backing. SEC Release 33-11412 alignment. 15-section whitepaper.
7.0.0 (pre-rebrand) | September 2025 | — | HoldingPeriodAccount replaces VestingConfig. Rule 144 / Reg S on-chain enforcement. Category 1 Model B.
6.0.0 (pre-rebrand) | June 2025 | — | Nine-layer architecture formalized. 42 Transfer Hook controls defined. Global Unified Pool designed.
5.0.0 (pre-rebrand) | March 2025 | — | Five-layer architecture. Bonding curve engine. Initial Transfer Hook prototype.
Beta (pre-rebrand) | Oct–Dec 2025 | Alesia | GROO, GRLF, MSPC mainnet beta under OTCM Protocol brand. Empirical validation of all security assumptions.


<hr>
<h2>Related Documentation</h2>
<ul>
<li><a href="https://claude.ai/chat/Architecture-Decisions">Architecture Decision Records V10</a> — ADR-001 through ADR-011, including ADR-011 (Three-Module Architecture)</li>
<li><a href="https://claude.ai/chat/Smart-Contract-Reference">Smart Contract Reference V10</a> — Current program specifications</li>
<li><a href="https://claude.ai/chat/Security-Model">Security Model V10</a> — Threat model, key management, incident response, 8 Certora invariants</li>
<li><a href="https://claude.ai/chat/SDK-Reference">SDK Reference V10</a> — Module-aware TypeScript SDK</li>
<li><a href="https://claude.ai/chat/CEDEX-API-Reference">CEDEX API Reference V10</a> — Trading venue API specification</li>
<li><a href="https://claude.ai/chat/CEDEX-API-Changelog">CEDEX API Changelog V10</a> — REST + WebSocket API version history</li>
<li><a href="https://claude.ai/chat/Deployment-Guide">Deployment Guide V10</a> — Build, deploy, and verify procedures with module-aware initialization</li>
<li><a href="https://claude.ai/chat/Whitepaper-V10">Whitepaper V10</a> — Authoritative technical specification (19 sections + Glossary)</li>
</ul>
<hr>
<p><em>RWA Tokens Changelog · V10.0 · May 2026 · Groovy Company, Inc.</em></p></body></html># RWA Tokens Changelog

**Version History · Breaking Changes · Migration Notes**

All notable changes to the RWA Tokens platform's on-chain programs, SDK, and infrastructure are documented below. Format follows Keep a Changelog conventions. Versions are semantic: MAJOR.MINOR.PATCH.

> **Brand transition note.** Releases V8.0.0 and earlier shipped under the predecessor brand "OTCM Protocol." The "OTCM Protocol" dba was cancelled on May 1, 2026; corporate identity is now Groovy Company, Inc. (Wyoming domicile, Atlanta GA principal office). The V10.0.0 release is the first under the new brand. CEDEX, ST22, and GROO remain valid product / instrument names. Historical entries are preserved with their original branding for accuracy.

---

## Version Summary

| Version | Date | Codename | Significance |
|---|---|---|---|
| **10.0.0** | May 2026 | — | **RWA Tokens rebrand · Three-module architecture · Schema v10 · Programs renamed `rwa_*` · USDC settlement · 8 Certora invariants** |
| **8.0.0** (pre-rebrand) | March 2026 | — | Final release under OTCM Protocol brand. Common Class B backing. SEC Release 33-11412 alignment. 15-section whitepaper. |
| **7.0.0** (pre-rebrand) | September 2025 | — | HoldingPeriodAccount replaces VestingConfig. Rule 144 / Reg S on-chain enforcement. Category 1 Model B. |
| **6.0.0** (pre-rebrand) | June 2025 | — | Nine-layer architecture formalized. 42 Transfer Hook controls defined. Global Unified Pool designed. |
| **5.0.0** (pre-rebrand) | March 2025 | — | Five-layer architecture. Bonding curve engine. Initial Transfer Hook prototype. |
| **Beta** (pre-rebrand) | Oct–Dec 2025 | Alesia | GROO, GRLF, MSPC mainnet beta under OTCM Protocol brand. Empirical validation of all security assumptions. |

> **Why V10, not V9?** The version was bumped two integers from V8 to V10 to align the documentation version with the on-chain account schema marker. All `version: u8` fields on `SecurityConfig`, `HoldingPeriodAccount`, `Pool`, `GlobalPool`, `CustodyOracle`, and the new module-specific oracle accounts are stamped `version = 10`. There is no V9 release.

---

## V10.0.0 — May 2026

**RWA Tokens Rebrand · Three-Module Architecture · Schema v10**

The V10 release is the first under the RWA Tokens brand and the first to formalize the three-module architecture. The platform now serves three asset classes — Module 1 (ST22 Digital Securities), Module 2 (Real Estate Tokens), and Module 3 (CORECM Tokens) — on a single five-program backbone with module-aware compliance. The compliance and liquidity primitives from V8 are preserved; the core changes are structural (module discriminator, module-specific oracles, settlement currency) and nominal (rebrand, program renames, schema marker bump).

### Breaking Changes

| Change | Impact | Migration |
|---|---|---|
| **Brand transition: OTCM Protocol → Groovy Company, Inc. / RWA Tokens** | Corporate identity, package names, domain references, and footer attributions all change. The "OTCM Protocol" dba was cancelled May 1, 2026. | Update all internal references. SDK package: `@otcm-protocol/sdk` → `@rwa-tokens/sdk`. Domain: `portal.otcm.io` → `portal.rwatokens.net`; `security@otcm.io` → `security@rwatokens.net`. |
| **Programs renamed `otcm_*` → `rwa_*`** | All five on-chain programs renamed in IDL, code, deployment scripts, environment variables, and Anchor.toml. | Run `anchor idl init` to regenerate IDLs; rebuild SDK with new account namespacing. New program IDs are deployed at mainnet launch. |
| **SecurityConfig `module` field added (immutable post-init)** | Schema gains a `Module` enum (`ST22 | RealEstate | CORECM`). Existing ST22 mints migrate to `module: Module.ST22` via one-time governance proposal. New mints must specify `module` at init. | Update `initialize-mint.ts` invocation to include `--module` flag. Existing ST22 deployments require schema-bump migration (see ADR-011). |
| **Settlement currency: SOL → USDC** | Pool quote currency changes from SOL to USDC (6 decimals). Field renames: `sol_vault` → `quote_vault`, `sol_reserve` → `quote_reserve`, `initial_sol` → `initial_quote_usdc`. | Update pool initialization scripts. SOL balances no longer relevant to AMM math; gas fees still paid in SOL. |
| **Custody oracle field rename: `common_b_balance` → `custody_balance`** | The custody field is now module-agnostic (M1 = Common B equity; M2 = Common B in property-corp; M3 = royalty units / operator Common B). | Update all oracle reads. The `Module` enum on `SecurityConfig` indicates which underlying artifact the `custody_balance` represents. |
| **Schema version `8` → `10` across all account types** | `SecurityConfig`, `HoldingPeriodAccount`, `Pool`, `GlobalPool`, `CustodyOracle`, `FeeConfig` all bump version field. | Anchor account decoders auto-detect; manual decoders need updating. |

### New Features

#### Three-Module Architecture (ADR-011)

- **Module 1 (ST22)** — equity tokenization for OTC microcap issuers. Backing instrument: issuer Common Class B shares. Reference price: Pyth TWAP. Module-specific oracle: `CommonBAuthAccount` tracking board-approved authorization with disposition (`Active` / `PendingRenewal` / `Expired`).
- **Module 2 (RealEstate)** — commercial real estate tokenization. Backing instrument: Common Class B in property-holding Nevada corporation. Reference price: independent appraiser NAV. Module-specific oracle: `AppraisalOracle` with cadence-based reappraisal cycle (Quarterly / SemiAnnual / Annual).
- **Module 3 (CORECM)** — mineral and hydrocarbon revenue interests. Backing instrument: royalty assignment units or operator Common B. Reference price: SPE-PRMS reserve attestation. Module-specific oracles: `ReserveOracle` (engineer-attested reserve volume + freshness counter), `ProductionReport` (operator-signed periodic reports), `WaterfallAccount` (encoded JOA distribution layers).

#### New Error Codes

| Code | Name | Module | Disposition |
|---|---|---|---|
| 6043 | `CommonBAuthInactive` | M1 | Halt issuance; secondary trading unaffected |
| 6044 | `AppraisalStaleWarning` | M2 | Warn-only by default (operator-configurable to halt) |
| 6045 | `ReserveAttestationStale` | M3 | Halt all transfers (no override) |
| 7011 | `ModuleMismatch` | All | Instruction routed to wrong-module pool / mint |
| 7012 | `OracleSignatureInvalid` | All | Module-specific oracle Ed25519 verification failed |
| 7013 | `WaterfallConfigInvalid` | M3 | Distribution config sums incorrectly (must be 10000 bps) |
| 7014 | `DistributionAlreadyExecuted` | M3 | Production report has already triggered distribution (idempotent) |

#### Two New Certora Invariants (Total: 8)

- **E.7 — Module Discriminator Immutability**: `∀ s, s', i: execute(i, s) → s' ⟹ s.security_config.module = s'.security_config.module`. A mint's `Module` cannot be changed after initialization by any instruction.
- **E.8 — Reserve Attestation Freshness Gate (M3)**: `∀ t on M3-mint: transfer(t) ⟹ reserve_oracle.quarters_since_attestation ≤ 2 ∨ rejected(6045)`. M3 transfers require fresh reserve attestation; 2+ quarters stale → atomic reject.

#### New Module-Specific Oracle Infrastructure

Hosted within `rwa_oracle_aggregator` (5 programs total per Whitepaper V10 Section G.1):

| PDA | Seeds | Module | Purpose |
|---|---|---|---|
| `CommonBAuthAccount` | `[b"common-b-auth", mint]` | M1 | Board-approved Common B authorization with validity window |
| `AppraisalOracle` | `[b"appraisal-oracle", mint]` | M2 | NAV attestation with cadence + reappraisal scheduling |
| `ReserveOracle` | `[b"reserve-oracle", mint]` | M3 | SPE-PRMS reserve attestation with quarters_since_attestation freshness counter |
| `ProductionReport` | `[b"production-report", mint, id]` | M3 | Operator-signed production report; triggers JOA waterfall distribution |
| `WaterfallAccount` | `[b"waterfall", mint]` | M3 | Encoded JOA distribution layers (in `rwa_amm`) |

#### New Module-Specific Oracle Instructions

| Instruction | Module | Purpose |
|---|---|---|
| `update_common_b_auth` | M1 | Issuer board-resolution renewal — Empire-relay-signed |
| `update_property_appraisal` | M2 | Independent appraiser anchors new NAV — appraiser-signed |
| `update_reserve_attestation` | M3 | Reserve engineer anchors new SPE-PRMS attestation — engineer-signed |
| `ingest_production_report` | M3 | Operator anchors production report; CPIs to `rwa_amm::distribute_module3` |
| `distribute_module3` | M3 | JOA waterfall execution + pro-rata USDC distribution to token holders |

#### CEDEX API V1.0 (Mainnet Target Q3 2026)

CEDEX serves all three modules on a single matching engine. Module-aware features include:

- Every market, trade, order, and OHLCV record carries a `module` discriminator
- New oracle endpoints: `GET /v1/oracle/{mint}/common-b-auth` (M1), `GET /v1/oracle/{mint}/appraisal` (M2), `GET /v1/oracle/{mint}/reserve` (M3), `GET /v1/oracle/{mint}/production-reports` (M3)
- New authenticated endpoint: `GET /v1/portfolio/distributions` (M3 distribution history)
- Three new WebSocket channels: `appraisal` (M2 NAV updates), `reserve` (M3 attestations), `distribution` (M3 distribution events)
- Module-conditional pre-flight compliance layered on top of the 42 baseline controls
- USDC settlement currency throughout (per ADR-009 / GENIUS Act)
- Per-module wallet eligibility — wallets verified for one module are not automatically eligible for another

#### Documentation Suite (V10)

| Document | Status |
|---|---|
| Whitepaper V10 (19 sections + Glossary) | Shipped |
| Smart Contract Reference V10 | Shipped |
| Security Model V10 | Shipped |
| SDK Reference V10 | Shipped |
| CEDEX API Reference V10 | Shipped |
| CEDEX API Changelog V10 | Shipped |
| Architecture Decision Records V10 (ADR-001 through ADR-011) | Shipped |
| Deployment Guide V10 | Shipped |
| Changelog (this document) V10 | Shipped |

### Deprecated (V10)

| Deprecated Item | Replacement | Notes |
|---|---|---|
| `otcm_transfer_hook` (program name) | `rwa_transfer_hook` | All otcm_* → rwa_* rename |
| `otcm_amm` | `rwa_amm` | |
| `otcm_liquidity_pool` | `rwa_liquidity_pool` | Still immutable per ADR-004 |
| `otcm_governance` | `rwa_governance` | |
| `otcm_oracle_aggregator` | `rwa_oracle_aggregator` | Hosts module-specific oracles |
| `@otcm-protocol/sdk` (npm package) | `@rwa-tokens/sdk` | Major version reset to 1.0.0 under new package |
| `OtcmClient` (TypeScript class) | `RwaTokensClient` | Module-aware client interface |
| `common_b_balance` (oracle field) | `custody_balance` | Module-agnostic naming |
| `sol_vault` / `sol_reserve` (Pool fields) | `quote_vault` / `quote_reserve` | USDC settlement |
| `OTCM Protocol` (brand) | `RWA Tokens` (platform) / `Groovy Company, Inc.` (operator) | dba cancelled May 1, 2026 |
| `portal.otcm.io` | `portal.rwatokens.net` | Issuer / investor portal |
| `security@otcm.io` | `security@rwatokens.net` | Security disclosure inbox |
| `developers@otcm.io` | `developers@rwatokens.net` | Developer relations |
| Whitepaper V8 references | Whitepaper V10 references | Section numbers shifted (Section 17 = Pre-Rebrand Empirical Validation) |
| ST22-only documentation framing | Three-module framing | Module 1 / 2 / 3 |
| Categorical "Category 5 Digital Securities" | Same. Unchanged. | Category framework preserved per Release No. 33-11412 |

### Account Schema Changes

```
SecurityConfig:
  V8: version = 8. No module field.
  V10: version = 10. Module field added (ST22 | RealEstate | CORECM). IMMUTABLE post-init.
       Field rename: reference_price now sourced module-specifically (TWAP / NAV / attested).
       twap_window_secs and twap_min_observations now M1-only (ignored for M2/M3).

CustodyOracle:
  V8: common_b_balance (u64)
  V10: custody_balance (u64)  ← RENAMED for module-agnostic semantics
       module field added (mirror of SecurityConfig.module)

Pool (rwa_amm):
  V8: sol_vault, sol_reserve, k = sol_reserve × token_reserve
  V10: quote_vault, quote_reserve, k = quote_reserve × token_reserve
       module field added

GlobalPool (rwa_liquidity_pool):
  V8: total_deposited (in lamports)
  V10: total_deposited (in USDC raw, 6 decimals)
       deposits_by_module[3] added — per-module fee tracking

NEW: CommonBAuthAccount (M1, 144 bytes)
  PDA: [b"common-b-auth", mint]
  Fields: authorized_shares, outstanding_tokens, board_resolution_ref,
          authorization_date, validity_window_secs, disposition

NEW: AppraisalOracle (M2, 232 bytes)
  PDA: [b"appraisal-oracle", mint]
  Fields: attested_nav, previous_nav, attestation_date, appraiser_pubkey,
          appraiser_name, document_hash, signature, cadence,
          next_reappraisal_at, signature_valid

NEW: ReserveOracle (M3, 264 bytes)
  PDA: [b"reserve-oracle", mint]
  Fields: last_reference_price, attestation_date, engineer_pubkey,
          engineer_name, document_hash, signature, reserve_category,
          reserve_volume_boe, quarters_since_attestation, signature_valid

NEW: ProductionReport (M3)
  PDA: [b"production-report", mint, report_id]
  Fields: period_start, period_end, production_volume_boe, gross_revenue,
          distribution_executed, distribution_amount, operator_pubkey,
          signature, ingested_at

NEW: WaterfallAccount (M3, in rwa_amm)
  PDA: [b"waterfall", mint]
  Fields: config (WaterfallConfig with up to 8 layers + recipient_type per layer)

HoldingPeriodAccount: schema unchanged. version field bumped 8 → 10.
```

### Infrastructure Changes

- Three new oracle relay services in production: `appraisal-relay` (M2), `reserve-relay` (M3), `production-report-bridge` (M3)
- Helius dedicated RPC cluster (500+ req/sec) — unchanged from V8
- Triton fallback RPC — unchanged from V8
- Jito Block Engine MEV protection — unchanged from V8 (per ADR-010)
- Datadog dashboards extended with module-specific oracle health metrics
- PagerDuty escalation policies extended for M2 appraiser key compromise, M3 reserve engineer / operator key compromise scenarios

### Regulatory Changes

- SEC Release No. 33-11412 (March 17, 2026) — preserved from V8
- January 28, 2026 Joint Staff Statement — preserved from V8
- April 13, 2026 SEC Staff Statement on Covered User Interface Providers — analyzed for platform alignment
- GENIUS Act — preserved from V8 (formalized in ADR-009)
- CFTC Letters 25-39 and 26-05 — preserved from V8

### Governance Changes

ADR-011 documents the three-module architecture decision (April 2026). The five-program backbone with `Module` enum on `SecurityConfig` is the canonical architecture. Module-specific oracles are PDAs and instructions inside `rwa_oracle_aggregator` — not separate programs (Whitepaper V10 Section G.1 confirms 5 programs total).

---

## V8.0.0 — March 2026 (Pre-Rebrand)

**Common Class B · SEC Release 33-11412 · Production Architecture**

> **Brand context.** V8.0.0 was the final release under the predecessor OTCM Protocol brand. The "OTCM Protocol" dba was cancelled May 1, 2026; corporate identity rebranded to Groovy Company, Inc. with platform brand RWA Tokens (V10.0.0). Content below preserved for historical accuracy.

The V8 release was the production-ready specification under the predecessor brand. The single architectural change — Common Class B shares replacing Preferred Series M as the backing instrument — was directed by the SEC Crypto Task Force on March 30, 2026. All other changes were documentation, infrastructure, and regulatory alignment.

### Breaking Changes

| Change | Impact | Migration |
|---|---|---|
| **Backing instrument: Common Class B replaces Series M** | Custody oracle field renamed: `series_m_balance` → `common_b_balance`. Error 6001 message updated. Controls 1–7, 38, 40 verify against Common B. | Update all oracle integrations to read `common_b_balance`. Update error handling strings. 45-item change register published. |
| **CEDEX URL: cedex.market** | Old URLs (cedex.otcm.io, otcm.vip) are obsolete | Update all API base URLs, documentation links, and frontend references to cedex.market |
| **GROO classified as Utility Token** | GROO is NOT a security, NOT an STO, NOT backed by shares. Two-token architecture formalized. | Remove any reference to "GROO STO", "OTCM STO", "OTCM Security Token", or "Series S Preferred" from all GROO contexts. |

### New Features

- **SEC Release No. 33-11412 alignment** — ST22 tokens classified as Category 5 Digital Securities. Platform operates under Category 1 Model B per January 28, 2026 Joint Staff Statement.
- **Two-token architecture formalized** — (1) GROO Utility Token (ecosystem utility, no backing) and (2) ST22 Digital Securities (Common B, issuer equity). Distinct regulatory frameworks, economic roles, and compliance requirements.
- **Certificate of Designation** — Each issuer files Certificate of Designation specifying Common B shareholder rights with the Secretary of State of their jurisdiction of incorporation.
- **GENIUS Act stablecoin settlement** — All ST22 purchases via USDC/PYUSD. Not fiat wire, not SOL. ADR-009 documents rationale.
- **15-section whitepaper complete** — Sections 1–15 plus Glossary. (V10 expanded to 19 sections.)
- **Beta validation findings incorporated** — Forensics with finding-to-architecture mapping table.
- **Alesia Doctrine** — Strategic framework from beta incidents formally documented. Circumvallation (liquidity containment) + Contravallation (bot defense) directly informed the nine-layer architecture.
- **Complete GitHub documentation suite** — Whitepaper V8, SDK Reference, Smart Contract Reference, Security Model, CEDEX API Reference, Deployment Guide, Architecture Decision Records, Changelog, Home, Sidebar.

### Deprecated (V8)

| Deprecated Item | Replacement | Notes |
|---|---|---|
| `series_m_balance` (oracle field) | `common_b_balance` | Custody oracle payload updated (further renamed to `custody_balance` in V10) |
| "Series M" / "Preferred Series M" | "Common Class B" | All issuer-facing documents |
| cedex.otcm.io | cedex.market | URL change |
| otcm.vip | cedex.market | URL obsolete |
| "Howey Shield" | Removed entirely | Framework obsolete |
| "Security Meme Token" / "SMT" | "ST22 Digital Securities" / "GROO Utility Token" | Terminology replaced |
| Whitepaper V6 / V7 references | Whitepaper V8 | All prior versions superseded (further superseded by V10) |
| "illiquid OTC microcap" / "trapped shareholders" | Professional institutional framing | No distress narratives |
| "Pink Current" (OTC tier) | "OTCID" | OTC Markets Group renamed tier |
| Five-Year revenue projections | Removed | Technical whitepaper, not marketing |

### Infrastructure Changes

- Dedicated Helius RPC cluster (500+ req/sec) replaced shared tier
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

## V7.0.0 — September 2025 (Pre-Rebrand)

**Rule 144 / Reg S On-Chain Enforcement · Category 1 Model B Alignment**

The V7 release replaced the issuer vesting model with investor holding period enforcement — the most significant compliance architecture change in the platform's history. Control 24 was completely rewritten. The HoldingPeriodAccount replaced VestingConfig. The platform shifted from issuer-focused tokenomics to investor-focused regulatory compliance.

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
- **Empire Stock Transfer as sole onboarding authority** — KYC, KYB, AML, OFAC/SDN, wallet verification all handled by Empire. Issuer/investor portal routes to Empire's dashboard.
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

## V6.0.0 — June 2025 (Pre-Rebrand)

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
- **Formal verification specification** — Six Certora Prover invariants defined for pre-mainnet verification (V10 expanded to 8).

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

## V5.0.0 — March 2025 (Pre-Rebrand)

**Five-Layer Architecture · Bonding Curve · Initial Transfer Hook**

The V5 release was the initial architecture. Five layers. Bonding curve price discovery. Prototype Transfer Hook with basic controls. Token launching via the launchpad platform.

### Features

- Five-layer architecture: Blockchain Foundation, Core Protocol, Protocol Logic, Application Services, User Interface
- Bonding curve engine — polynomial price formula P(s) = k₁s² + k₂s + k₃
- Initial Transfer Hook prototype — basic wallet limits and circuit breakers
- Pool Factory Contract — deploys perpetual liquidity pools
- Liquidity Vault — minimum 30% permanently locked
- Fee Distributor — 1.1% bonding curve phase, 0.4% post-graduation
- Oracle Integration — Empire Stock Transfer custody + Pyth price feeds
- Anti-sniper Transfer Hook system on the launchpad
- React web application + React Native mobile

### Notes

V5 assumed token graduation to external DEXs (Raydium). This assumption was invalidated by beta testing (see ADR-002). V5 architecture is fully superseded by V6+ nine-layer design and further extended by V10's three-module architecture.

---

## Pre-Rebrand Beta Releases — October–December 2025

**GROO · GRLF · MSPC · Mainnet Validation under Predecessor OTCM Protocol Brand**

Three beta deployments on Solana Mainnet provided empirical validation of all security assumptions — and proved that external DEX trading is architecturally incompatible with Transfer Hook enforcement. These deployments were conducted under the predecessor OTCM Protocol brand. The forensic record is preserved in [[Whitepaper V10 Section 17 — Pre-Rebrand Empirical Validation](https://claude.ai/chat/Whitepaper-V10#section-17)](Whitepaper-V10#section-17).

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

### Combined Beta Findings → V10 Architecture

| Finding | V10 Response | ADR |
|---|---|---|
| External DEXs bypass all 42 controls | Custom AMM + CEDEX only (applies to all 3 modules) | ADR-002 |
| 85% bot activity | Jito MEV protection (applies to all 3 modules) | ADR-010 |
| 19 copycat tokens | Empire-verified issuers only (applies to all 3 modules) | — |
| Unauthorized LP creation | Protocol-controlled pools (applies to all 3 modules) | — |
| RPC bottleneck | Helius dedicated + Triton failover | — |
| $5.75M extracted (GROO) | Circuit breakers + wallet limits + holding periods + module-conditional checks | — |

---

## Migration Guides

### V8 → V10 Migration

**Scope:** Significant. Brand transition + three-module architecture + schema bump.

This is the largest migration since V6 → V7. Operators with existing pre-rebrand deployments should plan a coordinated upgrade window.

**1. SDK package replacement**

```bash
yarn remove @otcm-protocol/sdk
yarn add @rwa-tokens/sdk@^1.0.0
```

Update import paths:

```diff
- import { OtcmClient } from '@otcm-protocol/sdk';
+ import { RwaTokensClient, isST22, isRealEstate, isCORECM } from '@rwa-tokens/sdk';
```

**2. Program references**

Update Anchor.toml `[programs.mainnet]` block — all five entries renamed `otcm_*` → `rwa_*`. New mainnet program IDs are deployed at V10 launch (Q3 2026 target). Devnet IDs are available now for integration testing.

**3. SecurityConfig schema bump**

Existing ST22 mints require a one-time governance migration to bump schema version 8 → 10 and set `module: Module.ST22`. This is a `ParameterAdjustment` proposal under existing 3-of-5 multi-sig. Proposal template is published at Deployment-Guide V10 Section 11.

**4. New mint creation**

The `initialize-mint.ts` script now requires `--module ST22 | RealEstate | CORECM`. Module 2 mints additionally require `--initial-nav-usdc` and appraiser pubkey. Module 3 mints require reserve volume, engineer pubkey, operator pubkey, and a `waterfall-spec.json` config file. See Deployment Guide V10 Section 8.3 for module-specific examples.

**5. Custody oracle field rename**

```diff
- const balance = custodyOracle.commonBBalance;
+ const balance = custodyOracle.custodyBalance;
```

The Module discriminator on `SecurityConfig` indicates which underlying artifact the `custody_balance` represents (M1 Common B equity / M2 property-corp Common B / M3 royalty units or operator Common B).

**6. Settlement currency**

Pool fields renamed: `solVault` → `quoteVault`, `solReserve` → `quoteReserve`. Quote currency is USDC (6 decimals). Update any pool-balance display logic accordingly. Network gas still paid in SOL.

**7. New error codes**

Add handlers for the seven new error codes:

```typescript
case 6043: throw new CommonBAuthInactiveError();         // M1
case 6044: console.warn('Appraisal stale — warn-only'); // M2
case 6045: throw new ReserveAttestationStaleError();    // M3
case 7011: throw new ModuleMismatchError();
case 7012: throw new OracleSignatureInvalidError();
case 7013: throw new WaterfallConfigInvalidError();     // M3
case 7014: // idempotent — original distribution stands  // M3
```

**8. Documentation references**

Replace all `Whitepaper-V8` URLs with `Whitepaper-V10`. Section numbers shifted — the pre-rebrand beta forensics moved from V8 Section 3 to V10 Section 17.

**9. Brand and domain references**

| Old | New |
|---|---|
| `OTCM Protocol` | `RWA Tokens` (platform) / `Groovy Company, Inc.` (operator) |
| `portal.otcm.io` | `portal.rwatokens.net` |
| `security@otcm.io` | `security@rwatokens.net` |
| `developers@otcm.io` | `developers@rwatokens.net` |

**10. Module-specific oracle relays (new mints only)**

Operators of new M2 / M3 mints must run additional relay services:

```bash
pm2 start oracle-services/appraisal-relay.js          --name appraisal-relay          --env production  # M2
pm2 start oracle-services/reserve-relay.js            --name reserve-relay            --env production  # M3
pm2 start oracle-services/production-report-bridge.js --name production-report-bridge --env production  # M3
```

### V7 → V8 Migration (Historical)

**Scope:** Limited. V8 changes were confined to backing instrument reference.

1. **Oracle integration:** Change field name from `series_m_balance` to `common_b_balance` in all custody oracle reads. *(Further renamed to `custody_balance` in V10.)*

2. **Error handling:** Update Error 6001 display string from "custodied shares" to "Common B shares." Error code (6001) unchanged.

3. **Documentation:** Replace all "Series M" / "Preferred Series M" references with "Common Class B." 45-item change register available.

4. **URLs:** Update cedex.otcm.io → cedex.market in all configurations. *(cedex.market remains valid in V10.)*

5. **Schema version:** SecurityConfig, HoldingPeriodAccount, CustodyOracle version fields update to 8. No structural schema change. *(Further bumped to 10 in V10.0.0.)*

### V6 → V7 Migration (Historical)

**Scope:** Significant. Account schema replacement.

1. **Account migration:** VestingConfig accounts must be replaced with HoldingPeriodAccount PDAs. New PDA seeds: `[b"holding-period", mint, beneficiary]`.

2. **Control 24 rewrite:** All error handling for Error 6024 must be updated. New meaning: TokensLocked (holding period). New error details include `jurisdiction`, `holding_period_secs`, `unlock_timestamp`.

3. **Architecture layers:** Five-layer references must be updated to nine-layer architecture. Layer numbers changed.

4. **Offering framework:** Update to Reg D / Reg S exclusive. Remove any references to other offering exemptions.

5. **Empire onboarding:** Empire Stock Transfer is now sole investor onboarding authority. Remove any direct platform investor onboarding references.

---

## Upcoming (Q3 2026)

### Mainnet Launch — All Three Modules at Day One

- All five `rwa_*` programs deployed to Solana Mainnet-Beta
- CEDEX live at cedex.market trading all three modules on a unified matching engine
- First 10 ST22 Digital Securities listings (Module 1)
- First Real Estate Token listing (Module 2)
- First CORECM Token listing (Module 3)
- Empire Stock Transfer investor onboarding live for all three modules with per-module eligibility gates
- Solana Treasury funded
- Six oracle relay services in production: custody, OFAC, AML (module-agnostic) + appraisal, reserve, production-report-bridge (module-specific)
- Monitoring and alerting fully operational with module-specific dashboards

### Post-Launch Roadmap

| Phase | Timeline | Targets |
|---|---|---|
| Growth | Q4 2026–Q1 2027 | 100+ M1 issuer listings, 25+ M2 listings, 10+ M3 listings, UK/EU/UAE expansion, GROO CEX listings |
| Expansion | 2027–2028 | 1,000+ issuers across all three modules, Wormhole NTT cross-chain, Reg A+ retail (M1), governance activation |
| Scale | 2028+ | Global Perpetual Market Infrastructure, EVM compatibility, foreign exchange tokenization, additional asset-class modules under the same five-program backbone |

---

## Related Documentation

- [[Architecture Decision Records V10](https://claude.ai/chat/Architecture-Decisions)](Architecture-Decisions) — ADR-001 through ADR-011, including ADR-011 (Three-Module Architecture)
- [[Smart Contract Reference V10](https://claude.ai/chat/Smart-Contract-Reference)](Smart-Contract-Reference) — Current program specifications
- [[Security Model V10](https://claude.ai/chat/Security-Model)](Security-Model) — Threat model, key management, incident response, 8 Certora invariants
- [[SDK Reference V10](https://claude.ai/chat/SDK-Reference)](SDK-Reference) — Module-aware TypeScript SDK
- [[CEDEX API Reference V10](https://claude.ai/chat/CEDEX-API-Reference)](CEDEX-API-Reference) — Trading venue API specification
- [[CEDEX API Changelog V10](https://claude.ai/chat/CEDEX-API-Changelog)](CEDEX-API-Changelog) — REST + WebSocket API version history
- [[Deployment Guide V10](https://claude.ai/chat/Deployment-Guide)](Deployment-Guide) — Build, deploy, and verify procedures with module-aware initialization
- [[Whitepaper V10](https://claude.ai/chat/Whitepaper-V10)](Whitepaper-V10) — Authoritative technical specification (19 sections + Glossary)

---

*RWA Tokens Changelog · V10.0 · May 2026 · Groovy Company, Inc.*