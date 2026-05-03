<html><head></head><body><h1>RWA Tokens — Comprehensive Technical Whitepaper V10.0</h1>
<p><strong>Tokenized Real-World Asset Infrastructure on Solana</strong></p>
<p>Groovy Company, Inc. | Version 10.0 | May 2026</p>
<hr>
<blockquote>
<p><strong>Document Classification:</strong> Technical Reference — GitHub Wiki</p>
<p><strong>Scope:</strong> Complete technical specification of the RWA Tokens nine-layer infrastructure stack, SPL Token-2022 Transfer Hook compliance architecture, the three asset-class modules (ST22 Digital Securities, Real Estate Tokens, CORECM Tokens), and all supporting subsystems.</p>
<p><strong>Audience:</strong> Engineers, protocol architects, security auditors, institutional evaluators, and regulatory technologists.</p>
</blockquote>
<hr>
<h2>Change Register — V8.0 → V10.0</h2>

Change | Rationale
-- | --
Platform identity: OTCM Protocol → RWA Tokens | Operating dba "OTCM Protocol" cancelled effective May 1, 2026. Corporate identity is Groovy Company, Inc. only.
Three-module architecture | Platform now serves three asset classes — global equities (Module 1: ST22), commercial real estate (Module 2), mineral and hydrocarbon project interests (Module 3) — under a single Category 1 Model B compliance backbone. V8.0 documented Module 1 only.
Equities scope expansion | Module 1 (ST22) now scoped to global equities (NASDAQ, NYSE, AMEX, TSX, LSE, Tokyo, Hong Kong, OTC microcap). V8.0 was OTC microcap-only. Venue expansion is sequenced 2026–2028 and gated on transfer agent onboarding.
Three-token architecture in Section 12 | Section now distinguishes GROO Utility Token, OTCM Security Token (Groovy Company Common Class B), and ST22 Digital Securities. V8.0 conflated the OTCM Security Token into the two-token framing.
Regulatory classification corrected | "Category 5 Digital Securities" terminology removed throughout. SEC Release No. 33-11412 establishes Category 1 / Category 2; Joint Staff Statement establishes Model A / Model B. Consistent Category 1 Model B language used.
Exemption terminology corrected | "Rule 506(c)" qualifier removed; consistent Reg D used per regulatory writing convention.
Section 1 reframed | Distress narrative ($50B trapped / 5M shareholders / grey market) removed in favor of institutional opportunity framing.
Roadmap section collapsed | Only Q3 2026 CEDEX trading GA is forward-looking. Modules 2 and 3 are present-state — production-ready and open for issuer/operator onboarding today.
Section 17 (Beta Forensics) reframed | Beta validation now explicitly identified as pre-rebrand under predecessor brand OTCM Protocol. Forensic data preserved; framing updated.
Version skip (V9.0 not published) | Version 10.0 published in alignment with the consolidated documentation suite (No-Action Letter V10.3, this whitepaper, supporting collateral). No V9.0 was published.


<hr>
&lt;p align="center"&gt;
  &lt;strong&gt;RWA Tokens — Comprehensive Technical Whitepaper V10.0&lt;/strong&gt;&lt;br/&gt;
  Groovy Company, Inc.&lt;br/&gt;
  OTC: GROO · CIK: 1499275 · Wyoming Corporation · Atlanta, Georgia&lt;br/&gt;
  Version 10.0 · May 2026
&lt;/p&gt;
<hr>
<p><em>This document is the authoritative technical reference for RWA Tokens architecture, compliance controls, and subsystem specifications. For the executive summary, see the Lightpaper V10.0. For the Transfer Hook specification submitted to the SEC, see RWA-TH-SPEC-001.</em></p>
<hr></body></html># RWA Tokens — Comprehensive Technical Whitepaper V10.0

**Tokenized Real-World Asset Infrastructure on Solana**

Groovy Company, Inc. | Version 10.0 | May 2026

---

> **Document Classification:** Technical Reference — GitHub Wiki
>
> **Scope:** Complete technical specification of the RWA Tokens nine-layer infrastructure stack, SPL Token-2022 Transfer Hook compliance architecture, the three asset-class modules (ST22 Digital Securities, Real Estate Tokens, CORECM Tokens), and all supporting subsystems.
>
> **Audience:** Engineers, protocol architects, security auditors, institutional evaluators, and regulatory technologists.

---

## Change Register — V8.0 → V10.0

| Change | Rationale |
|---|---|
| Platform identity: OTCM Protocol → RWA Tokens | Operating dba "OTCM Protocol" cancelled effective May 1, 2026. Corporate identity is Groovy Company, Inc. only. |
| Three-module architecture | Platform now serves three asset classes — global equities (Module 1: ST22), commercial real estate (Module 2), mineral and hydrocarbon project interests (Module 3) — under a single Category 1 Model B compliance backbone. V8.0 documented Module 1 only. |
| Equities scope expansion | Module 1 (ST22) now scoped to global equities (NASDAQ, NYSE, AMEX, TSX, LSE, Tokyo, Hong Kong, OTC microcap). V8.0 was OTC microcap-only. Venue expansion is sequenced 2026–2028 and gated on transfer agent onboarding. |
| Three-token architecture in Section 12 | Section now distinguishes GROO Utility Token, OTCM Security Token (Groovy Company Common Class B), and ST22 Digital Securities. V8.0 conflated the OTCM Security Token into the two-token framing. |
| Regulatory classification corrected | "Category 5 Digital Securities" terminology removed throughout. SEC Release No. 33-11412 establishes Category 1 / Category 2; Joint Staff Statement establishes Model A / Model B. Consistent **Category 1 Model B** language used. |
| Exemption terminology corrected | "Rule 506(c)" qualifier removed; consistent **Reg D** used per regulatory writing convention. |
| Section 1 reframed | Distress narrative ($50B trapped / 5M shareholders / grey market) removed in favor of institutional opportunity framing. |
| Roadmap section collapsed | Only Q3 2026 CEDEX trading GA is forward-looking. Modules 2 and 3 are present-state — production-ready and open for issuer/operator onboarding today. |
| Section 17 (Beta Forensics) reframed | Beta validation now explicitly identified as pre-rebrand under predecessor brand OTCM Protocol. Forensic data preserved; framing updated. |
| Version skip (V9.0 not published) | Version 10.0 published in alignment with the consolidated documentation suite (No-Action Letter V10.3, this whitepaper, supporting collateral). No V9.0 was published. |

---

## Table of Contents

1. Section 1: Protocol Overview
2. Section 2: Technical Architecture
3. Section 3: Transfer Hooks — 42 Security Controls
4. Section 4: Global Unified CEDEX Liquidity Pool
5. Section 5: Custom AMM Engine & CEDEX
6. Section 6: Oracle Network
7. Section 7: Protocol Governance
8. Section 8: Wallet Infrastructure
9. Section 9: Predictive AI Module
10. Section 10: Regulatory Compliance Architecture
11. Section 11: ERC-3643 vs. ST22 — T-REX vs. CEDEX
12. Section 12: Tokenomics
13. Section 13: Module 1: ST22 — Equity Issuer Operations
14. Section 14: Module 2: Real Estate — Property Appraisal
15. Section 15: Module 3: CORECM — Reserve Attestation
16. Section 16: Roadmap
17. Section 17: Pre-Rebrand Empirical Validation
18. Section 18: Conclusion
19. Section 19: References
20. Glossary

---

# Section 1: Protocol Overview

## 1.1 Platform Mission

RWA Tokens is institutional-grade infrastructure for tokenizing real-world assets on Solana Mainnet-Beta. The platform serves three asset classes — global equities, commercial real estate, and mineral and hydrocarbon project interests — under a single SEC Category 1 Model B compliance backbone, a single SEC §17A-registered custody arrangement, and a single trading venue (CEDEX, at cedex.market).

On March 17, 2026, the SEC published Release No. 33-11412 establishing a taxonomy for crypto assets under federal securities law. That release, together with the January 28, 2026 Joint Staff Statement on Tokenized Securities and the April 13, 2026 Staff Statement on Covered User Interface Providers, defines the regulatory environment in which RWA Tokens operates. The platform was designed, from its first line of code, to operate within this framework — Category 1 (issuer-sponsored), Model B (DLT integrated into the official Master Securityholder File via the SEC §17A-registered transfer agent).

## 1.2 Three Modules, One Compliance Backbone

| Module | Asset Class | Status |
|---|---|---|
| **Module 1: ST22 Digital Securities** | Global equities — Common Class B equity tokens for OTC microcap, NASDAQ, NYSE, AMEX, TSX, LSE, Tokyo, Hong Kong, and other exchange-listed issuers | Production · CEDEX trading GA Q3 2026 |
| **Module 2: Real Estate Tokens** | Income-producing commercial real estate via Nevada LLC → Nevada corporation pathway | Production · Issuer onboarding open |
| **Module 3: CORECM Tokens** | Royalty and project-equity instruments for mineral, oil, and gas operators | Production · Operator onboarding open |

All three modules share the same nine-layer architecture, the same Empire Stock Transfer custody framework, the same 42 Transfer Hook compliance controls enforced at the Solana runtime, and the same Global Unified CEDEX Liquidity Pool. Module-specific differences are isolated to the underlying instrument, the custody artifact, and the oracle feed driving price discovery.

**Equities scope note.** Module 1 production deployment onboards OTC microcap issuers under the Empire Stock Transfer custody arrangement at general availability in Q3 2026. Expansion to NASDAQ, NYSE, AMEX, TSX, LSE, and other listing venues is sequenced through 2026–2028 and is gated on transfer agent onboarding for each issuer's existing transfer agent of record. The protocol architecture is venue-agnostic; production rollout is sequenced by the regulatory and operational onboarding cadence per venue.

## 1.3 The ST22 Digital Securities Platform (Module 1)

Module 1 is the equities-tokenization product — the first production deployment and the foundation on which Modules 2 and 3 extend. Each ST22 token represents direct beneficial ownership in Common Class B shares held in perpetual custody by [[Empire Stock Transfer](https://www.empirestock.com/)](https://www.empirestock.com), an SEC-registered transfer agent operating under Section 17A of the Securities Exchange Act of 1934.

Common B shares carry issuer-designated shareholder rights — including voting, dividends, and liquidation participation — as determined by the issuer in their Certificate of Designation (filed with the Secretary of State of the issuer's jurisdiction of incorporation).

### 1.3.1 Token Lifecycle

```
Issuer board resolution (Common B authorization)
  → Empire Stock Transfer custody deposit
  → ST22 mint creation with Transfer Hook extension (IRREVERSIBLE)
  → Reg D (US accredited) / Reg S (non-US) offering via Empire onboarding
  → GENIUS Act-compliant stablecoin settlement (USDC/PYUSD)
  → Holding period enforcement on-chain:
      Rule 144: 6 months (US / Reg D)
      Reg S:   12 months (non-US)
  → Secondary trading on CEDEX (cedex.market)
      42 Transfer Hook controls on every trade
      CPMM pricing against Global Unified CEDEX Liquidity Pool
```

### 1.3.2 Permanent Liquidity Through Protocol-Owned Infrastructure

The Global Unified CEDEX Liquidity Pool is the infrastructure innovation that makes secondary markets viable at scale across all three modules. A single protocol-owned capital reserve serves all issuers simultaneously — Module 1 ST22 tokens, Module 2 Real Estate Tokens, and Module 3 CORECM Tokens all draw against the same pool. LP tokens are burned at initialization — withdrawal is mathematically impossible. The pool deepens continuously through the 0.44% trading-volume lock, investor secondary sale proceeds, and staking reinvestment. Every new issuer inherits immediate secondary market depth.

## 1.4 Key Differentiators

| Differentiator | RWA Tokens V10 | Industry Standard |
|---|---|---|
| **Regulatory classification** | Category 1 Model B per Release No. 33-11412 + Joint Staff Statement | Varies; many platforms pre-date the taxonomy |
| **Compliance enforcement** | 42 immutable Transfer Hook controls — Solana runtime-enforced | Application-layer compliance (bypassable) |
| **Custody** | Empire Stock Transfer — SEC §17A-registered, qualified custodian, sole onboarding authority | Self-custody or unregistered custodians |
| **Asset backing** | 1:1 backing in regulated custody, Ed25519-attested every ~400ms | Varies; many lack real asset backing |
| **Asset class coverage** | Three modules: equities, real estate, mineral/hydrocarbon | Single asset class per platform |
| **Liquidity model** | Global Unified Pool — protocol-owned, LP burned, permanent | Per-issuer pools dependent on market makers |
| **Secondary venue** | CEDEX — only venue preserving all 42 controls | External DEXs that disable compliance |
| **Holding period** | On-chain enforcement (Control 24) — no early unlock | Policy-based (bypassable) |
| **Settlement** | GENIUS Act-compliant stablecoin (USDC/PYUSD) | Fiat wire or crypto-native |

---

# Section 2: Technical Architecture

## 2.1 Layered Architecture Overview

### 2.1.1 The Nine-Layer Technology Stack

RWA Tokens is a comprehensive nine-layer infrastructure stack. Each layer serves a distinct and irreplaceable function. Securities compliance enforcement occurs at Layer 2, the lowest programmable layer, ensuring no higher-layer component can bypass, override, or selectively apply the 42 Transfer Hook security controls. No layer is repurposed from general DeFi infrastructure — each was purpose-built for tokenized real-world assets.

| Layer | Name | Description |
|---|---|---|
| **9** | **Predictive AI Module** | EDGAR NLP pipeline, IDOS scoring, investor targeting, Launch Timing Optimization Engine (LTOE) |
| **8** | **Wallet Infrastructure** | Native iOS/Android with KYC/AML at activation. Ledger/Trezor hardware wallet. All operations route through L2 |
| **7** | **Protocol Governance** | On-chain proposal/voting with 48-hour timelock. 42 Transfer Hook controls are immutable — governance cannot weaken protections |
| **6** | **Oracle Network** | Empire custody Ed25519 (~400ms), OFAC/SDN hourly, Chainalysis/TRM AML, Pyth TWAP, EDGAR intelligence, property appraisal (Module 2), reserve attestation (Module 3). L6 feeds L2 directly |
| **5** | **CEDEX** | Compliant Exchange for Digital Securities: centralized order matching + decentralized Solana settlement. Only venue preserving all 42 controls |
| **4** | **Custom AMM Engine** | CPMM (x × y = k) with u128 overflow-safe arithmetic. Module 3 extends with JOA-aware distribution waterfalls |
| **3** | **Global Unified CEDEX Liquidity Pool** | Single protocol-owned pool shared by all issuers across all three modules. LP tokens burned. Deepens via 0.44% trading lock + secondary proceeds |
| **2** | **Security Enforcement** | SPL Token-2022 Transfer Hooks — 42 sequential controls on every transfer. Any failure = atomic reversion |
| **1** | **Solana Foundation** | PoH + Tower BFT consensus. 65,000+ TPS. ~400ms blocks matching Empire oracle refresh. ~$0.00025/tx |

### 2.1.2 Design Philosophy

The nine-layer architecture enforces strict separation of concerns. A change to Layer 4 (AMM) cannot affect Layer 2 (Security Enforcement) — compliance controls are structurally isolated from trading mechanics.

This design reflects lessons from both traditional securities infrastructure (where compliance exists at the institutional level but can be routed around by unregulated venues) and DeFi infrastructure (designed for permissionless token movement rather than securities regulation).

### 2.1.3 Cross-Layer Communication

```
Downward (Request Flow):
  L9/L8/L5 → L2 (Transfer Hook verification) → L1 (Solana settlement)
  No higher-layer action reaches L1 without passing through L2.

Upward (Response Flow):
  L1 → L2 (compliance ack) → L6 (oracle confirm) → L5/L8 (user interface)
  Audit trail written at each layer transition.

Oracle Feeds (L6 → L2):
  Empire custody, OFAC/SDN, AML scores, TWAP prices, property appraisals,
  reserve attestations → directly to L2. Only external data channel
  influencing compliance. Does NOT pass through the application layer.

Governance Writes (L7 → L2/L3/L4):
  Via 48-hour timelock. Cannot write to immutable Transfer Hook logic.
  Only adjustable parameters within hard-coded bounds.

Horizontal:
  Internal APIs within each layer. No cross-layer horizontal communication.
```

## 2.2 Layer 1: Solana Blockchain Foundation

### 2.2.1 Selection Rationale

Single decisive criterion: **SPL Token-2022 Transfer Hook support.** No other production blockchain provides native, atomic compliance enforcement at the token transfer primitive. Performance advantages reinforce the selection but are secondary.

| Requirement | Ethereum | Solana |
|---|---|---|
| Transfer Hook enforcement | Not native — proxy patterns at $1–$50+ gas | Native Token-2022 — atomic, ~$0.00025/tx |
| Throughput | 15–30 TPS practical | 65,000+ TPS theoretical; 400–600 for compliance-verified ST22 |
| Block time | ~12 seconds | ~400ms (matches Empire oracle refresh) |
| Smart contract execution | Sequential EVM | Sealevel parallel — concurrent Transfer Hook verification |
| Settlement finality | ~6 minutes (32 confirmations) | ~13 seconds (32 confirmations) |
| Transaction cost | $1–$50+ | $0.0001–$0.0025 |

### 2.2.2 Core Protocol Innovations

Solana achieves performance through eight innovations. Each has specific relevance to the platform's compliance-intensive architecture:

**Proof of History (PoH)** — SHA-256 hash chain timestamping transactions before consensus. Provides the deterministic ~400ms block time architecturally aligned with Empire's custody oracle attestation interval.

**Tower BFT** — PoH-optimized Byzantine Fault Tolerant consensus. Validators agree faster via shared verifiable time reference, reducing settlement latency for compliance-verified trades across all three modules.

**Turbine** — BitTorrent-style block propagation in structured tree pattern. Enables fast propagation as Transfer Hook transaction volume scales without bandwidth bottlenecks.

**Gulf Stream** — Mempool-less transaction forwarding to expected leader validator. Eliminates mempool bottleneck and reduces the frontrunning surface (complemented by Jito Block Engine MEV protection at Layer 5).

**Sealevel** — Parallel smart contract execution on non-overlapping accounts. The platform's most important Solana capability: multiple Transfer Hook verifications execute simultaneously across different accounts — critical for processing thousands of concurrent compliance-verified trades.

**Pipelining** — Transaction Processing Unit (TPU) validates, processes, and commits through parallel hardware stages. Eliminates sequential bottlenecks in Transfer Hook processing.

**Cloudbreak** — Horizontally scaled accounts DB with simultaneous SSD read/write. Supports high-throughput oracle state reads required by Transfer Hook controls on every transaction.

**Archivers** — Distributed ledger storage offloading validator burden. Ensures the immutable on-chain compliance audit trail written on every Transfer Hook decision is permanently accessible for regulatory examination.

### 2.2.3 SPL Token-2022: The Compliance-Critical Standard

SPL Token-2022 is Solana's next-generation token program. Its Transfer Hook extension makes the RWA Tokens compliance architecture possible. Without Transfer Hook support, compliance would move to the application layer — exactly the Category 2 architecture the January 28, 2026 Joint Staff Statement identifies as risk exposure.

| Feature | RWA Tokens Usage |
|---|---|
| **Transfer Hooks** | 42 controls invoked atomically on every transfer via CPI |
| **Metadata Extension** | On-chain: issuer identity, instrument-type identifier, regulatory classification, Module designation (M1/M2/M3) |
| **Permanent Delegate** | Empire Stock Transfer — custody oracle verification + emergency freeze |
| **Transfer Fee Extension** | 5% protocol fee at token program level — cannot be bypassed by any venue |
| **Confidential Transfers** | Available for future institutional privacy — not activated |

---

## G: Deployment Architecture

### G.1 On-Chain Programs (Solana Mainnet-Beta)

| Program | Language | Upgrade Authority | Audit Status |
|---|---|---|---|
| `rwa_transfer_hook` | Rust / Anchor | 5-of-9 multi-sig + 24h timelock | Certora + Quantstamp + Halborn |
| `rwa_amm` | Rust / Anchor | 5-of-9 multi-sig + 24h timelock | Certora + OtterSec |
| `rwa_liquidity_pool` | Rust / Anchor | **Immutable** (no upgrade authority) | Certora |
| `rwa_governance` | Rust / Anchor | 3-of-5 multi-sig | Halborn |
| `rwa_oracle_aggregator` | Rust / Anchor | 5-of-9 multi-sig + 24h timelock | Quantstamp |

### G.2 Off-Chain Infrastructure

```
┌─────────────────────────────────────────────────────────┐
│                    CEDEX Backend                         │
├─────────────────────────────────────────────────────────┤
│  Order Matching Engine    │  Node.js / TypeScript        │
│  Compliance Pre-flight    │  6 hook queries + oracles    │
│  Settlement Layer         │  Solana RPC (Helius cluster) │
│  WebSocket Feed           │  Real-time order book/trades │
├─────────────────────────────────────────────────────────┤
│                  Oracle Services                         │
├─────────────────────────────────────────────────────────┤
│  Empire Custody Relay     │  Ed25519 attestation per slot│
│  OFAC/SDN Indexer         │  Hourly Treasury API refresh │
│  Chainalysis KYT Bridge   │  Per-transfer risk scoring   │
│  TRM Labs Bridge          │  Cross-validation scoring    │
│  Pyth Price Consumer      │  Sub-second TWAP calculation │
│  EDGAR Pipeline           │  RSS + EFTS batch indexing   │
│  Property Appraisal (M2)  │  Independent appraisal feed  │
│  Reserve Attestation (M3) │  SPE-PRMS reserve engineer   │
├─────────────────────────────────────────────────────────┤
│                Infrastructure                            │
├─────────────────────────────────────────────────────────┤
│  Kubernetes (EKS)         │  Container orchestration     │
│  Flux GitOps              │  Declarative deployment      │
│  Helius RPC Cluster       │  Dedicated Solana RPC nodes  │
│  Jito Block Engine        │  MEV-protected tx submission │
│  MongoDB Atlas            │  State + analytics           │
│  Datadog                  │  Monitoring + alerting       │
│  PagerDuty                │  P0/P1 incident escalation   │
└─────────────────────────────────────────────────────────┘
```

### G.3 RPC Configuration

| Parameter | Value |
|---|---|
| Primary RPC | Helius dedicated cluster |
| Fallback RPC | Triton (backup) |
| WebSocket | Helius enhanced WebSocket |
| Commitment level | `confirmed` for reads, `finalized` for settlement |
| Preflight checks | Enabled — simulate before submit |
| Priority fee strategy | Dynamic — Jito tip based on network congestion |
| Max retries | 3 with exponential backoff (1s, 2s, 4s) |

### G.4 Testing Methodology

| Test Type | Tool | Coverage Target |
|---|---|---|
| Unit tests | `cargo test` | 100% of control logic |
| Integration tests | `anchor test` (localnet) | All 42 controls end-to-end |
| Fuzz testing | `cargo fuzz` | Transfer Hook + CPMM arithmetic |
| Formal verification | Certora Prover | 6 invariants (see Section 3) |
| Security audit | Quantstamp + Halborn + OtterSec | All on-chain programs |
| Load testing | Custom Solana load generator | 600 TPS sustained with full hook verification |
| Chaos testing | Oracle failure injection | Fail-safe behavior under degraded conditions |

---

# Section 3: Transfer Hooks — 42 Security Controls

## 3.1 Architecture

The Transfer Hook is invoked by the Token-2022 program on every token transfer via Cross-Program Invocation (CPI). It acts as a programmable gateway validating transactions against all 42 controls before allowing execution. This invocation is mandatory and cannot be bypassed — if the hook rejects the transfer, the entire transaction fails atomically.

The Transfer Hook is identical across all three modules. Module-specific behavior is isolated to oracle inputs (e.g., property appraisal for Module 2, reserve attestation for Module 3) and to Layer 4 distribution logic (CPMM with reappraisal cycles for Module 2; CPMM with JOA-aware waterfalls for Module 3). The 42 controls themselves operate identically on ST22 tokens, Real Estate Tokens, and CORECM Tokens.

### 3.1.1 Transaction Flow Sequence

```
1. User initiates transfer (wallet, DEX, or programmatic call)
2. Token-2022 program receives transfer instruction
3. Token-2022 invokes Transfer Hook via CPI
4. Transfer Hook validates against all 42 controls sequentially
5. ANY control fails → Error 6xxx → atomic rollback (zero state changes)
6. ALL controls pass → transfer executes → audit trail emitted on-chain
```

### 3.1.2 Key Metrics

| Metric | Value |
|---|---|
| Total security controls | 42 |
| Transfer coverage | 100% (every transfer validated) |
| Target validation latency | <10 milliseconds |
| Compute unit budget | <5,000 CU per hook invocation |
| Full swap CU (with AMM) | ~800,000 CU |
| Bypass possibility | Zero (Solana runtime-enforced) |

## 3.2 The 42 Controls — Eight Categories

### Category 1: Custody Verification (Controls 1–6)

Verify circulating token supply never exceeds Empire-custodied backing on every transaction. Empire signs each attestation with Ed25519 — public key registered on-chain. The custody artifact varies by module: Common B shares (Module 1), Common B equity in property-holding Nevada corporation (Module 2), royalty assignment or project-equity Common B (Module 3). The verification mechanism is identical.

| Control | ID | Function | Error |
|---|---|---|---|
| Custody Balance | CV-01 | Verify Empire balance every ~400ms | 6001 |
| 1:1 Ratio | CV-02 | token_supply ≤ custodied_backing — per transaction | 6001 |
| Empire Status | CV-03 | Confirm Empire operational status | 6001 |
| Signature Verification | CV-04 | Validate Ed25519 signature on attestation | 6001 |
| Mint Authority Lock | CV-05 | Confirm mint authority is disabled or controlled | 6001 |
| Backup Oracle | CV-06 | Cross-reference via secondary verification node | 6001 |

**Discrepancy response:** Any discrepancy ≥ 1 token → Error 6001 → ALL transfers halt globally on affected mint → circuit breaker activates → P0 dual notification to platform ops + Empire compliance (15-min SLA) → resumes only after 2-of-3 oracle consensus.

### Category 2: Investor Verification (Controls 7–14)

All investor eligibility verified through Empire Stock Transfer as sole onboarding authority.

| Control | ID | Function | Error |
|---|---|---|---|
| Sender KYC | IV-07 | KYC status check — sender | 6002 |
| Receiver KYC | IV-08 | KYC status check — receiver | 6002 |
| Entity KYB | IV-09 | Know Your Business for entity investors | 6002 |
| Accreditation | IV-10 | Receiver accredited investor status | 6003 |
| OFAC Sender | IV-11 | SDN exact wallet match — sender | 6007 |
| OFAC Receiver | IV-12 | SDN fuzzy entity match — receiver | 6007 |
| OFAC Oracle | IV-13 | SDN list freshness gate (<24h) | 6007 |
| AML Risk | IV-14 | Chainalysis KYT + TRM Labs score (0-30 approve / 31-70 review / 71-100 reject) | 6003 |

### Category 3: Position Limits (Controls 15–19)

| Control | ID | Function | Error |
|---|---|---|---|
| Wallet Concentration | PL-15 | Max 4.99% of token supply per wallet | 6004 |
| Velocity Gate | PL-16 | Rate limit on accumulation speed | 6004 |
| Overflow Safety | PL-17 | u128 checked arithmetic on all calculations | 6004 |
| Cross-Wallet Detection | PL-18 | Behavioral clustering for split-wallet strategies | 6004 |
| Reserve Limit | PL-19 | Maximum single-transfer size as % of pool reserve | 6004 |

### Category 4: Circuit Breakers (Controls 20–23)

Modeled on NYSE Rule 80B and NASDAQ halt procedures. No administrative override.

| Control | ID | Function | Error |
|---|---|---|---|
| Price Halt | CB-20 | >10% price move in 5 minutes → 15-minute trading halt | 6005 |
| Price Impact | CB-21 | >2% single-trade price impact vs TWAP → block | 6006 |
| Oracle Failure | CB-22 | Custody or OFAC oracle stale beyond threshold → halt | 6005 |
| Volume Spike | CB-23 | Abnormal volume pattern detection → enhanced monitoring | 6005 |

```rust
pub const MAX_PRICE_IMPACT_BPS: u16 = 200; // 2% maximum per transaction

pub fn check_price_impact(
    proposed_trade: &SwapParams, twap: u64, current_price: u64,
) -> Result<()> {
    let deviation_bps = ((current_price as i64 - twap as i64).abs() as u64)
        .checked_mul(10_000).ok_or(CedexError::Overflow)? / twap;
    require!(deviation_bps <= MAX_PRICE_IMPACT_BPS as u64,
        CedexError::PriceImpactExceeded); // Error 6006
    Ok(())
}
```

| Trade Size (% of pool) | Price Impact | Circuit Breaker |
|---|---|---|
| 1% | ~0.99% | Allowed |
| 2% | ~1.96% | Allowed |
| 3% | ~2.91% | **Blocked — 6006** |
| 5% | ~4.76% | **Blocked — 6006** |

For Module 2 (Real Estate Tokens), the reference price for circuit-breaker calculation is anchored to the most recent independent appraisal NAV rather than continuous TWAP. Reappraisal cycles reset the reference NAV; the ±10%/5-min halt mechanism continues to operate against the new reference.

### Category 5: Holding Period Enforcement (Controls 24–29)

On-chain enforcement — no early unlock path exists.

| Control | ID | Function | Error |
|---|---|---|---|
| **Rule 144 Lock** | HP-24 | **6-month hold (US accredited / Reg D)** — reads HoldingPeriodAccount with mint timestamp | **6024** |
| Reg S Lock | HP-25 | 12-month distribution compliance (non-US / Reg S) — jurisdiction flag set by Empire at onboarding | 6024 |
| Lock Verification | HP-26 | Cross-reference holding period against on-chain block timestamp | 6024 |
| Jurisdiction Gate | HP-27 | Verify investor jurisdiction matches holding period rule applied | 6024 |
| Transfer Restriction | HP-28 | Block wallet-to-wallet transfers during lock (CEDEX-only post-lock) | 6024 |
| Lock Immutability | HP-29 | Holding period parameters cannot be shortened by governance | 6024 |

### Category 6: Sanctions Compliance (Controls 30–34)

Three-layer OFAC screening with dual-provider AML intelligence:

| Control | ID | Function | Error |
|---|---|---|---|
| Exact Wallet | SC-30 | SDN exact address match — sender + receiver | 6007 |
| Fuzzy Entity | SC-31 | Entity name/alias fuzzy matching (Chainalysis KYT) | 6007 |
| 2-Hop Cluster | SC-32 | Transaction graph analysis — 2 degrees of separation from SDN | 6007 |
| TRM Cross-Check | SC-33 | TRM Labs independent risk assessment (200+ behavioral features) | 6007 |
| FATF Jurisdiction | SC-34 | Enhanced due diligence for FATF high-risk jurisdictions | 6007 |

### Category 7: Protective Conversion (Controls 35–38)

| Control | ID | Function | Error |
|---|---|---|---|
| Custody Adverse | PC-35 | Auto-trigger on custody oracle discrepancy sustained >5 minutes | 6008 |
| Regulatory Action | PC-36 | Auto-trigger on SEC enforcement action detected via EDGAR | 6008 |
| Issuer Eligibility | PC-37 | Auto-trigger if issuer SEC registration lapses (Control 12 dependency) | 6008 |
| Emergency Convert | PC-38 | Manual trigger by 3-of-5 multi-sig with Legal Counsel authorization | 6008 |

### Category 8: Governance & Audit (Controls 39–42)

| Control | ID | Function | Error |
|---|---|---|---|
| Audit Trail Write | GA-39 | Immutable on-chain compliance record on every transfer | — |
| Audit Integrity | GA-40 | Verify previous audit trail hash chain integrity | — |
| Parameter Bounds | GA-41 | Verify all adjustable parameters within hard-coded governance bounds | 6041 |
| **Regulatory Freeze** | **GA-42** | **Halt all transfers on specified mint — requires Legal Counsel authorization + 3-of-5 multi-sig. Immediate (no timelock).** | **6042** |

## 3.3 Transfer Hook Implementation

```rust
use anchor_lang::prelude::*;

#[program]
pub mod rwa_transfer_hook {
    use super::*;

    pub fn transfer_hook(ctx: Context<TransferHook>, amount: u64) -> Result<()> {
        let config = &ctx.accounts.config;

        // ── SEQUENTIAL: Custody + Identity ──────────────────────────────
        // Controls 1-6: Empire Stock Transfer custody verification
        verify_custody_backing(&ctx.accounts.custody_oracle, amount)?;
        verify_1to1_ratio(&ctx.accounts.mint_supply, &ctx.accounts.custody_oracle)?;
        verify_empire_status(&ctx.accounts.empire_status_oracle)?;
        verify_custody_signature(&ctx.accounts.custody_oracle)?;  // Ed25519
        verify_mint_authority_locked(&ctx.accounts.mint)?;
        verify_backup_custody_oracle(&ctx.accounts.backup_oracle)?;

        // Controls 7-14: Investor eligibility
        check_kyc_status(&ctx.accounts.sender, config)?;
        check_kyc_status(&ctx.accounts.receiver, config)?;
        check_kyb_entity(&ctx.accounts.receiver, config)?;
        check_accreditation(&ctx.accounts.receiver, config)?;
        check_ofac_sender(&ctx.accounts.sender, config)?;
        check_ofac_receiver(&ctx.accounts.receiver, config)?;
        check_ofac_oracle_freshness(&ctx.accounts.ofac_oracle)?;
        check_aml_risk(ctx.accounts.aml_oracle.sender_score)?;

        // ── PARALLEL: Market Integrity ──────────────────────────────────
        // Controls 15-19: Position limits
        check_wallet_limit(amount, config)?;
        check_velocity_gate(amount, &ctx.accounts.sender, config)?;
        enforce_arithmetic_safety(amount)?;

        // Controls 20-23: Circuit breakers
        check_price_halt(config)?;
        check_price_impact(amount, config)?;
        check_oracle_health(&ctx.accounts.custody_oracle, &ctx.accounts.ofac_oracle)?;
        check_volume_pattern(amount, config)?;

        // Controls 24-29: Holding period
        enforce_holding_period(&ctx.accounts.holding_period_account)?;

        // Controls 30-34: Sanctions
        check_sanctions_exact(&ctx.accounts.sender, &ctx.accounts.receiver)?;
        check_sanctions_fuzzy(&ctx.accounts.sender, &ctx.accounts.receiver)?;
        check_sanctions_2hop(&ctx.accounts.sender, &ctx.accounts.receiver)?;
        check_trm_crosscheck(&ctx.accounts.trm_oracle)?;
        check_fatf_jurisdiction(&ctx.accounts.receiver)?;

        // ── PROTECTIVE + GOVERNANCE ─────────────────────────────────────
        // Controls 35-38: Protective conversion
        check_protective_conversion_triggers(&ctx)?;

        // Controls 39-42: Audit + governance
        write_compliance_audit_trail(&ctx)?;
        verify_audit_integrity(&ctx)?;
        check_parameter_bounds(config)?;
        check_regulatory_freeze(&ctx.accounts.freeze_authority)?;

        // ── EMIT: Immutable record ──────────────────────────────────────
        emit!(TransferValidated {
            mint:      ctx.accounts.mint.key(),
            from:      ctx.accounts.source.key(),
            to:        ctx.accounts.destination.key(),
            amount,
            timestamp: Clock::get()?.unix_timestamp,
            all_controls_passed: true,
        });

        Ok(())
    }
}
```

## 3.4 Immutability Guarantee

The Transfer Hook cannot be removed or disabled after mint creation — this is an SPL Token-2022 standard property. The hook program address is permanently stored in the mint account.

- **Upgrade authority:** 5-of-9 multi-sig, geographically distributed key holders
- **Timelock:** 24 hours (cancellable via governance)
- **Upgrade constraint:** Cannot remove or weaken the 42 controls — requires 66.67% governance supermajority + account schema compatibility attestation
- **Control immutability:** Governance authority extends only to adjustable operating parameters within hard-coded bounds, never to the existence or logic of controls

---

## A: On-Chain Account Schemas & PDA Derivations

### A.1 SecurityConfig PDA

One SecurityConfig account per mint (across all three modules). Created at mint initialization. Stores all security parameters governing transfers for the token's entire existence.

**PDA Derivation:**
```rust
seeds = [b"security-config", mint.key().as_ref()]
bump = security_config.bump
```

**Account Schema:**
```rust
#[account]
pub struct SecurityConfig {
    // ── Identity ─────────────────────────────────────────
    pub mint:                        Pubkey,    // 32 bytes — Associated token mint
    pub authority:                   Pubkey,    // 32 bytes — 5-of-9 multi-sig admin
    pub version:                     u8,        //  1 byte  — Schema version (10)
    pub module:                      Module,    //  1 byte  — M1 ST22 | M2 RealEstate | M3 CORECM

    // ── Position Limits ──────────────────────────────────
    pub max_wallet_percent:          u16,       //  2 bytes — 499 = 4.99% (bps)
    pub max_single_transfer_percent: u16,       //  2 bytes — Max % of reserve per swap

    // ── Circuit Breaker ──────────────────────────────────
    pub circuit_breaker_threshold:   u16,       //  2 bytes — 3000 = 30% daily volume (bps)
    pub circuit_breaker_cooldown:    i64,       //  8 bytes — Cooldown seconds (86400)
    pub circuit_breaker_triggered:   bool,      //  1 byte  — Current CB state
    pub circuit_breaker_triggered_at: i64,      //  8 bytes — Trigger timestamp
    pub price_impact_max_bps:        u16,       //  2 bytes — 200 = 2% max impact

    // ── Price Reference ──────────────────────────────────
    pub reference_price:             u64,       //  8 bytes — TWAP baseline (lamports)
    pub twap_window_secs:            u32,       //  4 bytes — TWAP window (1800 = 30 min)
    pub twap_min_observations:       u32,       //  4 bytes — Minimum obs (60)

    // ── Holding Period ───────────────────────────────────
    pub holding_period_config:       HoldingPeriodConfig, // 17 bytes

    // ── Volume Tracking ──────────────────────────────────
    pub volume_tracker:              VolumeTracker,        // 217 bytes

    // ── Access Control ───────────────────────────────────
    pub blacklisted_wallets:         Vec<Pubkey>,  // 4 + (32 × n) bytes
    pub is_paused:                   bool,         //  1 byte  — Emergency pause
    pub pause_authority:             Pubkey,        // 32 bytes — Control 42 authority

    // ── PDA ──────────────────────────────────────────────
    pub bump:                        u8,           //  1 byte
}

#[derive(AnchorSerialize, AnchorDeserialize, Clone, Copy, PartialEq)]
pub enum Module {
    ST22       = 0,  // Module 1 — Global equities
    RealEstate = 1,  // Module 2 — Commercial real estate
    CORECM     = 2,  // Module 3 — Mineral / hydrocarbon
}
```

**HoldingPeriodConfig:**
```rust
#[derive(AnchorSerialize, AnchorDeserialize, Clone)]
pub struct HoldingPeriodConfig {
    pub enabled:             bool,   //  1 byte
    pub rule_144_secs:       i64,    //  8 bytes — 15_778_800 (6 months)
    pub reg_s_secs:          i64,    //  8 bytes — 31_536_000 (12 months)
}

pub const RULE_144_HOLDING_SECS: i64 = 15_778_800; // 182.5 days
pub const REG_S_COMPLIANCE_SECS: i64 = 31_536_000; // 365 days
```

**VolumeTracker:**
```rust
#[derive(AnchorSerialize, AnchorDeserialize, Clone, Default)]
pub struct VolumeTracker {
    pub volume_window:         [u64; 24],   // 192 bytes — Hourly buckets
    pub current_hour_index:    u8,          //   1 byte
    pub last_update_slot:      u64,         //   8 bytes
    pub average_daily_volume:  u64,         //   8 bytes — Rolling 24h avg
    pub spike_multiplier:      u64,         //   8 bytes — 100 = 100x threshold
}
```

### A.2 HoldingPeriodAccount PDA

One per investor-mint pair. Created when tokens are delivered to an investor wallet. Enforces Rule 144 / Reg S holding periods on-chain.

**PDA Derivation:**
```rust
seeds = [
    b"holding-period",
    mint.key().as_ref(),
    beneficiary.key().as_ref(),
]
bump = holding_period_account.bump
```

**Account Schema:**
```rust
#[account]
pub struct HoldingPeriodAccount {
    pub version:             u8,            //  1 byte  — Schema version (10)
    pub beneficiary:         Pubkey,        // 32 bytes — Investor wallet
    pub mint:                Pubkey,        // 32 bytes — Token mint address
    pub purchase_timestamp:  i64,           //  8 bytes — Unix timestamp at delivery
    pub jurisdiction:        Jurisdiction,  //  1 byte  — US or NonUS
    pub holding_period_secs: i64,           //  8 bytes — Derived from jurisdiction
    pub is_locked:           bool,          //  1 byte  — True until period elapses
    pub bump:                u8,            //  1 byte
}

#[derive(AnchorSerialize, AnchorDeserialize, Clone, PartialEq)]
pub enum Jurisdiction {
    US    = 0,  // Rule 144 — 15_778_800 seconds (6 months)
    NonUS = 1,  // Reg S   — 31_536_000 seconds (12 months)
}
```

**Control 24 enforcement logic:**
```rust
pub fn enforce_holding_period(
    holding_account: &HoldingPeriodAccount,
    clock: &Clock,
) -> Result<()> {
    if !holding_account.is_locked {
        return Ok(()); // Already unlocked
    }

    let elapsed = clock.unix_timestamp
        .checked_sub(holding_account.purchase_timestamp)
        .ok_or(TransferHookError::ArithmeticOverflow)?;

    require!(
        elapsed >= holding_account.holding_period_secs,
        TransferHookError::TokensLocked // Error 6024
    );

    Ok(())
}
```

### A.3 CustodyOracle Account

Stores Empire Stock Transfer Ed25519-signed attestation. Updated every Solana block (~400ms). The custody artifact varies by module; the verification structure is identical.

**PDA Derivation:**
```rust
seeds = [b"custody-oracle", mint.key().as_ref()]
bump = custody_oracle.bump
```

**Account Schema:**
```rust
#[account]
pub struct CustodyOracle {
    pub version:              u8,       //  1 byte
    pub mint:                 Pubkey,   // 32 bytes — Associated token mint
    pub custody_balance:      u64,      //  8 bytes — Empire-custodied backing count
    pub token_supply:         u64,      //  8 bytes — On-chain circulating supply
    pub attestation_slot:     u64,      //  8 bytes — Solana slot of last attestation
    pub attestation_timestamp: i64,     //  8 bytes — Unix timestamp
    pub empire_pubkey:        Pubkey,   // 32 bytes — Empire's Ed25519 public key
    pub signature:            [u8; 64], // 64 bytes — Ed25519 signature
    pub is_valid:             bool,     //  1 byte  — Signature verified
    pub discrepancy_detected: bool,     //  1 byte  — custody_balance != token_supply
    pub bump:                 u8,       //  1 byte
}
```

### A.4 OFACOracle, AMLOracle Accounts

OFAC and AML oracle account schemas are unchanged from V8.0. See repository source for full specifications.

---

## B: Error Code Registry

Complete error code registry for the Transfer Hook program (V10):

```rust
#[error_code]
pub enum TransferHookError {
    // ── Custody & Asset Backing (6001–6002) ─────────────────────
    #[msg("Custody: token supply exceeds Empire-custodied backing")]
    CustodyDiscrepancy          = 6001,
    #[msg("Custody: oracle attestation unavailable or stale (>1 slot)")]
    CustodyOracleUnavailable    = 6002,

    // ── Sanctions & AML (6003–6006) ─────────────────────────────
    #[msg("OFAC: sender wallet matches SDN list")]
    SenderSanctioned            = 6003,
    #[msg("OFAC: receiver wallet matches SDN list")]
    ReceiverSanctioned          = 6004,
    #[msg("OFAC: oracle data stale beyond staleness_threshold")]
    OfacOracleStale             = 6005,
    #[msg("AML: risk score exceeds 70/100 rejection threshold")]
    AMLHighRisk                 = 6006,

    // ── CEI & Structural Integrity (6007–6019) ─────────────────
    #[msg("Invalid signer — transaction not authorized")]
    InvalidSigner               = 6007,
    #[msg("Wrong account owner — expected Token-2022 program")]
    WrongAccountOwner           = 6008,
    #[msg("Mint mismatch — accounts reference different mints")]
    MintMismatch                = 6009,
    #[msg("Corrupt account — unexpected data length")]
    CorruptAccountSize          = 6010,
    #[msg("Account type confusion — PDA type mismatch")]
    AccountTypeConfusion        = 6011,
    #[msg("Account frozen by regulatory authority")]
    AccountFrozen               = 6012,
    #[msg("Delegation exceeded — amount > approved delegation")]
    DelegationExceeded          = 6013,
    #[msg("Zero transfer — amount must be > 0")]
    ZeroTransfer                = 6014,
    #[msg("Self transfer — sender == receiver")]
    SelfTransfer                = 6015,
    #[msg("Arithmetic overflow in checked calculation")]
    ArithmeticOverflow          = 6016,
    #[msg("Atomic revert — partial state change detected")]
    AtomicRevert                = 6017,
    #[msg("Hook execution order violation")]
    HookOrderViolation          = 6018,
    #[msg("Stale attestation — oracle data beyond valid window")]
    StaleAttestation            = 6019,

    // ── Market Integrity (6020–6025) ────────────────────────────
    #[msg("Wallet limit: destination exceeds 4.99% of supply")]
    WalletLimitExceeded         = 6020,
    #[msg("Price impact: exceeds max_price_impact_bps vs TWAP/NAV")]
    PriceImpactExceeded         = 6021,
    #[msg("Velocity: accumulation rate exceeds threshold")]
    VelocityExceeded            = 6022,
    #[msg("Cross-wallet: clustered wallets exceed aggregate limit")]
    CrossWalletDetected         = 6023,

    // ── Holding Period (6024) ───────────────────────────────────
    #[msg("Tokens locked — Rule 144 (6mo) / Reg S (12mo) not elapsed")]
    TokensLocked                = 6024,

    // ── Emergency & Governance (6036–6042) ──────────────────────
    #[msg("Global circuit breaker — all trading halted")]
    GlobalCircuitBreaker        = 6036,
    #[msg("Volume halt: wallet exceeds 30% daily sell limit")]
    DailySellLimitExceeded      = 6037,
    #[msg("Custody discrepancy halt — awaiting oracle consensus")]
    CustodyDiscrepancyHalt      = 6038,
    #[msg("OFAC emergency block — Treasury push notification")]
    OFACEmergencyBlock          = 6039,
    #[msg("Oracle consensus failure — 2-of-3 agreement not reached")]
    OracleConsensusFail         = 6040,
    #[msg("Controlled migration — transfers paused for upgrade")]
    ControlledMigration         = 6041,
    #[msg("Regulatory freeze — Legal Counsel + 3-of-5 multi-sig")]
    RegulatoryOverride          = 6042,
}
```

---

# Section 4: Global Unified CEDEX Liquidity Pool

## 4.1 Architecture

The Global Unified CEDEX Liquidity Pool is a single protocol-owned capital reserve serving all issuers across all three modules simultaneously. It eliminates the structural barrier that has made secondary markets unviable for asset classes that cannot economically support per-issuer dedicated liquidity.

### 4.1.1 Funding Sources

| Source | Mechanism | Lock Status |
|---|---|---|
| **OTCM Security Token proceeds** | $20M Reg D / Reg S raise routed via Solana Treasury | Permanently locked (LP burned) |
| **OTCM Staking Pool** | Portion of staking capital routes to pool | Permanently locked |
| **0.44% trading-volume lock** | 0.44% of every CEDEX transaction across all three modules | Permanently locked — immutable Transfer Hook |
| **Investor secondary sale proceeds** | Post-holding-period sales flow through CPMM | Added to pool reserves automatically |
| **2% Staking Reinvestment** | Staking reward reinvestment allocation | Permanently locked |

### 4.1.2 Permanence Guarantee

LP tokens are burned at pool initialization. The withdrawal function does not exist in the contract — it was never written. This is a mathematical impossibility, not a policy decision or governance parameter.

### 4.1.3 Fee Structure

| Fee Recipient | Rate (BPS) | Purpose | Lock |
|---|---|---|---|
| Issuer treasury | 2.00% (200) | Revenue to tokenizing entity | Withdrawable by issuer |
| GROO staking pool | 1.50% (150) | Distributed to stakers (8–60% APY) | Distributed per epoch |
| Protocol operations | 1.06% (106) | Infrastructure, oracles, development | Withdrawable by Groovy Company |
| **Global Pool** | **0.44% (44)** | **Permanent depth accumulation** | **PERMANENTLY LOCKED** |
| **Total** | **5.00% (500)** | | |

---

# Section 5: Custom AMM Engine & CEDEX

## Part A — Layer 4: Custom AMM Engine

### 5.1 Why a Custom AMM Is Required

Every major Solana DEX was built before SPL Token-2022 Transfer Hooks existed. Their swap programs call the original SPL Token Program directly, bypassing the Transfer Hook entirely — disabling all 42 controls on every trade.

| DEX | Token-2022 Support | Transfer Hook Support | Compatible |
|---|---|---|---|
| Raydium | Partial (basic) | Disabled at swap | **No** |
| Orca | Limited (whitelist) | Not implemented | **No** |
| Jupiter | Aggregates DEXs | Inherits limitations | **No** |
| Meteora | Basic | Bypassed | **No** |
| **CEDEX** | Full native | **All 42 controls** | **Yes** |

### 5.2 CPMM Mathematical Foundation

```
x × y = k

x = USDC reserve in Global Pool
y = Token reserve for given mint
k = constant product invariant (maintained or increased by fees)
fee = 5% (500 bps) applied BEFORE invariant calculation
```

**Worked example — Buy ST22 with 10 USDC (pool: 100 USDC / 1M tokens):**

```
k = 100 × 1,000,000 = 100,000,000

Input: 10 USDC → 5% fee → 9.5 USDC effective
new_x = 100 + 9.5 = 109.5
new_y = 100,000,000 / 109.5 = 913,242
tokens_out = 1,000,000 - 913,242 = 86,758
k_after = 109.5 × 913,242 ≥ 100,000,000 ✓ invariant preserved
```

### 5.3 u128 Overflow-Safe Arithmetic

Max u64 = 2⁶⁴ − 1 ≈ 18.4 × 10¹⁸. Multiplying two max u64 values requires 128 bits. All intermediates use u128 with checked arithmetic:

```rust
pub fn calculate_output_amount(
    input_amount: u64, input_reserve: u64,
    output_reserve: u64, fee_bps: u16,
) -> Result<SwapResult> {
    let fee_multiplier = (10_000 - fee_bps as u64) as u128;
    let input_with_fee = (input_amount as u128)
        .checked_mul(fee_multiplier).ok_or(SwapError::Overflow)?;

    let numerator = input_with_fee
        .checked_mul(output_reserve as u128).ok_or(SwapError::Overflow)?;
    let denominator = (input_reserve as u128)
        .checked_mul(10_000).ok_or(SwapError::Overflow)?
        .checked_add(input_with_fee).ok_or(SwapError::Overflow)?;

    let output_amount = numerator
        .checked_div(denominator).ok_or(SwapError::ZeroDivision)? as u64;

    Ok(SwapResult { output_amount, fee_collected: /* ... */ })
}
```

### 5.4 Module-Specific Pricing Variants

| Module | Price Reference | Notes |
|---|---|---|
| **Module 1: ST22** | TWAP (Pyth Network, 30-min window, 60 min observations) | Continuous on-chain pricing |
| **Module 2: Real Estate Tokens** | NAV anchored to most recent independent appraisal | Reappraisal cycles reset reference NAV; CPMM provides continuous two-sided pricing around NAV |
| **Module 3: CORECM Tokens** | CPMM with operator-encoded distribution waterfalls (working interest splits, royalty waterfalls, lifting-cost mechanics) | Quarterly attestations refresh the on-chain reserve record |

### 5.5 Maximum Safe Operating Parameters

| Parameter | Max Safe Value | Notes |
|---|---|---|
| Single reserve | 10¹⁵ tokens (u64) | Beyond: consider reserve splitting |
| Single swap | 20% of reserve | Circuit breaker enforces (Control 21) |
| k value | ~10³⁰ | Within u128 range (3.4 × 10³⁸) |
| Cumulative k growth | Unbounded | k only grows — permanent pool deepening |

## Part B — Layer 5: CEDEX Exchange

### 5.6 Dual-Layer Execution Model

**[[cedex.market](https://cedex.market/)](https://cedex.market)** combines Web2 order matching performance with Web3 settlement finality.

| Layer | Component | Latency |
|---|---|---|
| Compliance Verification | Pre-flight: 6 hook queries + oracle reads | 2,000–3,000ms |
| Trading Execution | On-chain CPMM swap with 42-control enforcement | 400–600ms |

**Atomicity guarantee:** If compliance passes but execution fails, entire transaction reverts. No partial state. No fee without a trade.

### 5.7 MEV Protection

CEDEX uses [[Jito Block Engine](https://jito.wtf/)](https://jito.wtf) for private transaction submission — transactions not visible in public mempool. Combined with Transfer Hook price impact controls (2% max) and TWAP/NAV deviation checks, MEV extraction is economically unfeasible.

### 5.8 Performance Specifications

| Metric | Value | Notes |
|---|---|---|
| Throughput | 400–600 TPS | Limited by oracle latency, not Solana |
| Pre-flight compliance | 2,000–3,000ms | Six hooks + oracle queries |
| Execution latency | 400–600ms | CPMM swap post-verification |
| Block finality | ~13 seconds | 32 Solana confirmations |
| Compute units | ~800,000 CU | Per complete swap with all 42 hooks |
| Network fee | ~$0.01–$0.05 | Base + dynamic priority fee |
| Order book sync | 400ms | One Solana block (Helius RPC) |

---

# Section 6: Oracle Network

## 6.1 Architecture

Layer 6 is the real-time data backbone feeding every Transfer Hook compliance decision. It feeds Layer 2 directly — oracle data drives compliance determinations without passing through the application stack. An oracle failure is a compliance failure, which is why every feed is designed with Byzantine fault tolerance.

### 6.1.1 Oracle Categories

| Oracle | Hook Dependency | Source | Frequency | SLA | Fail-Safe |
|---|---|---|---|---|---|
| **Custody** | Control 1 | Empire API (Ed25519) | Every block (~400ms) | <200ms | **REJECT ALL TRANSFERS** |
| **OFAC/SDN** | Controls 8–10 | U.S. Treasury OFAC | Hourly + emergency push | <50ms | Cached <24h; halt >48h |
| **AML** | Control 11 | Chainalysis KYT + TRM Labs | Per-transfer (cached 6h) | <400ms | Cached <6h |
| **TWAP/Price** | Control 25 | Pyth Network | Sub-second | <100ms | Last confirmed; disable breaker >5 min |
| **EDGAR** | Control 12 + L9 | SEC EDGAR RSS + EFTS | Real-time + daily batch | <60s | Last batch; IDOS flagged stale |
| **Property Appraisal (M2)** | Control 1 (M2 variant) | Independent appraiser | On reappraisal cycle | <24h | Last confirmed appraisal until refresh |
| **Reserve Attestation (M3)** | Control 1 (M3 variant) | SPE-PRMS reserve engineer | Quarterly + production reports | <24h | Last attestation; halt on stale >2 quarters |

### 6.1.2 Asymmetric Fail-Safe Design

The Custody Verification Oracle is the **only** hard fail-safe (reject all transfers). All others degrade gracefully on cached data within staleness windows. A stale AML score creates manageable risk. A custody discrepancy threatens the 1:1 backing guarantee.

## 6.2 Custody Verification Oracle

Empire Stock Transfer is the authoritative source. Ed25519-signed balance attestation on every Solana block. The custody artifact varies by module:

- **Module 1 (ST22):** Common Class B shares of the equities issuer
- **Module 2 (Real Estate Tokens):** Common Class B shares of the property-holding Nevada corporation
- **Module 3 (CORECM Tokens):** Royalty interest assignment or project-equity Common B shares

The verification mechanism is identical across modules. Empire's Ed25519 attestation is the authoritative gate.

```
Empire → Ed25519 attestation → every ~400ms
  ├─ supply == custodied_backing → Control 1 passes
  └─ ANY discrepancy → Error 6001 → ALL transfers halt
       → Circuit breaker on affected mint
       → P0 dual notification: platform + Empire (15-min SLA)
       → Resumes only after 2-of-3 oracle consensus
```

**Pre-rebrand validation record:** Zero custody discrepancy events across 3 beta issuers, $7M+ processed liquidity (under predecessor brand OTCM Protocol; dba cancelled May 1, 2026).

## 6.3 Compliance Oracles

### 6.3.1 OFAC/SDN Oracle

Three-layer screening architecture:

1. **Exact wallet match** — direct comparison against SDN addresses
2. **Fuzzy entity match** — name/alias matching via Chainalysis KYT entity resolution
3. **2-hop clustering** — transaction graph analysis identifying wallets within 2 degrees of SDN-listed entities

Updated hourly from U.S. Treasury with emergency push capability for new SDN additions.

### 6.3.2 AML Risk Scoring

Dual-provider architecture: Chainalysis KYT + TRM Labs (200+ behavioral features).

| Score Range | Disposition | Action |
|---|---|---|
| 0–30 | Approve | Transfer proceeds |
| 31–70 | Enhanced review | Transfer held for manual review |
| 71–100 | Reject | Transfer rejected — Error 6003 |

## 6.4 TWAP / Price Oracle

Pyth Network on-chain feed for circuit breaker Control 25. For Module 2, the reference price is anchored to the most recent independent appraisal NAV; reappraisal cycles update the on-chain NAV reference. For Module 3, on-chain reserve attestation hashes serve as the integrity reference for the underlying instrument; price discovery occurs against the CPMM with operator-encoded distribution mechanics.

## 6.5 SEC EDGAR Intelligence Oracle

Dual consumer: Layer 2 (Control 12 — issuer eligibility) and Layer 9 (Predictive AI Module — IDOS scoring).

- **Control 12:** Confirms issuer SEC registration current, no enforcement actions, Rule 15c2-11 compliance maintained where applicable. If registration lapses → halt transfers for that issuer's tokens immediately.
- **Layer 9:** Same filing data processed by NLP pipeline for IDOS scoring across the equities universe.

## 6.6 Property Appraisal Oracle (Module 2)

Independent appraiser-attested property valuations on a fixed reappraisal cycle. The on-chain NAV reference is updated atomically with the new attestation. Circuit breakers continue to operate against the new reference. The appraisal artifact is hashed and signed; the signed hash is anchored on-chain as the Module 2 backing record.

## 6.7 Reserve Attestation Oracle (Module 3)

Independent SPE-PRMS-compliant reserve engineer-attested reserve volumes. The reserve attestation is hashed and signed; the signed hash is anchored on-chain as the Module 3 backing record. Quarterly attestations refresh the on-chain reserve record. Production reports trigger on-chain stablecoin distributions to token holders via Layer 4 JOA-aware distribution waterfalls.

---

# Section 7: Protocol Governance

## 7.1 Architecture

On-chain proposal and voting system governing adjustable protocol parameters. The 42 Transfer Hook security controls are immutable — governance cannot weaken investor protections. Governance activation target: 2028.

## 7.2 Authority Levels

| Authority | Threshold | Scope | Timelock |
|---|---|---|---|
| Parameter adjustment | 3-of-5 multi-sig | Fees, AMM config, circuit breaker thresholds (within hard-coded bounds) | 48 hours |
| Program upgrade | 5-of-9 multi-sig | Transfer Hook program, CEDEX, oracle programs | 24h + 66.67% supermajority + schema attestation |
| Regulatory freeze | 3-of-5 + Legal Counsel | Control 42 — halt transfers on specified mint | Immediate (no timelock) |

## 7.3 Governance Boundaries

**What governance CAN do:**
- Adjust fee parameters within defined ranges
- Modify AMM configuration (slippage tolerance, pool weights)
- Update circuit breaker thresholds within hard-coded bounds (e.g., price impact 1–5%)
- Approve Transfer Hook program upgrades (subject to supermajority + schema attestation)
- Invoke Control 42 regulatory freeze with Legal Counsel authorization

**What governance CANNOT do (structural impossibilities):**
- Remove, disable, or weaken any of the 42 Transfer Hook controls
- Withdraw capital from the Global Unified CEDEX Liquidity Pool
- Override or shorten holding period enforcement in Control 24
- Bypass the custody verification oracle
- Modify immutable parameters (TWAP minimum observations, outlier rejection threshold)
- Deploy tokens without Transfer Hook attachment

---

# Section 8: Wallet Infrastructure

## 8.1 Architecture

| Feature | Specification |
|---|---|
| Platforms | Native iOS, Native Android (React Native shared core) |
| Hardware wallet | Ledger + Trezor support for institutional custody |
| KYC/AML gate | Empire Stock Transfer verification required before wallet activation |
| On-chain routing | All operations route through L2 Transfer Hook — wallet compliance is UX, not a substitute for on-chain enforcement |
| Key management | Ledger Enterprise (HSM-backed) for institutional; standard Ed25519 keypairs for retail |

**Critical design principle:** Wallet-layer compliance is an additional user experience layer. Even if a user bypasses the wallet application entirely and submits a raw Solana transaction via CLI, the Transfer Hook still executes all 42 controls. The on-chain enforcement is the authoritative compliance gate — the wallet enforcement is a UX convenience that prevents users from encountering on-chain rejections.

---

# Section 9: Predictive AI Module

## 9.1 Architecture

Layer 9 is the commercial intelligence engine. Proprietary AI monitors SEC EDGAR filings and OTC Markets Group data across the equities universe, generating daily-refreshed IDOS (Issuer Distress and Opportunity Score) ratings. Module 2 and Module 3 extensions for real estate and CORECM-specific intelligence are scoped against the same EDGAR + market-data pipeline with module-specific feature engineering.

## 9.2 IDOS — Issuer Distress and Opportunity Score

### 9.2.1 Data Sources

| Source | Signal Type | Ingestion |
|---|---|---|
| SEC EDGAR | 8-K filings, 10-K/10-Q delinquency, Form D raises, going concern opinions, late filer notices | Real-time RSS + EFTS full-text search (1,000 CIKs/batch) |
| OTC Markets Group | Tier changes, OTCID compliance status, market maker withdrawal, volume collapse | 15-minute polling |
| Solana on-chain | Wallet behavioral profiling — idle USDC >$25K, tokenized equity holdings, LP history, avg hold time | Every 6 hours + event-driven |

### 9.2.2 ML Architecture

| Component | Technology | Performance Gate |
|---|---|---|
| IDOS Scoring | XGBoost gradient boosting | AUC-ROC ≥ 0.75 for production promotion |
| EDGAR NLP | Custom entity extraction + filing classification | <60s from RSS publication to score update |
| Investor Profiling | On-chain wallet behavioral analysis | 6h refresh + event-driven on large movements |
| Launch Timing (LTOE) | Solana congestion + market sentiment model | 4h refresh + real-time on congestion events |
| Model Governance | Automated drift detection, emergency rollback | A/B shadow mode ≥ 2 weeks before promotion |

### 9.2.3 Compliance

All data sources publicly available (EDGAR, OTC Markets, Solana on-chain). No PII, PCI, SSN, or health information stored. All outreach compliant with Reg D, CAN-SPAM Act, GDPR Article 6(1)(f) legitimate interest basis.

---

# Section 10: Regulatory Compliance Architecture

## 10.1 SEC Category 1 Model B

RWA Tokens satisfies all requirements of the Category 1 (Issuer-Sponsored) tokenization framework established by the January 28, 2026 Joint Staff Statement and codified by SEC Release No. 33-11412 (March 17, 2026). The April 13, 2026 Staff Statement on Covered User Interface Providers further clarifies non-broker-dealer status for compliant interface providers.

| Category 1 Requirement | RWA Tokens Implementation | Status |
|---|---|---|
| Direct issuer authorization | Board resolution required for token-backing instrument creation | Binding |
| Transfer agent custody | Empire Stock Transfer (SEC §17A registered) | Binding |
| Digital Securities classification | Tokens issued under Category 1 Model B per Release No. 33-11412 | Binding |
| Direct ownership | Token holders have direct beneficial ownership of underlying instrument | Binding |
| Counterparty risk eliminated | No third-party intermediary between holder and underlying | Binding |
| Regulatory recordkeeping | Rules 17Ad-2 through 17Ad-13 compliance | Binding |

## 10.2 Offering Exemptions

Tokens are issued exclusively under:
- **Reg D** — US accredited investors (17 CFR §§230.501–506)
- **Reg S** — Non-US investors, offshore transaction safe harbor (17 CFR §§230.901–905)

Empire Stock Transfer serves as sole investor onboarding authority: KYC (individuals), KYB (entities), AML (Chainalysis KYT + TRM Labs, three-tier disposition), OFAC/SDN screening, and wallet verification.

## 10.3 Holding Period Enforcement

| Rule | Period | Jurisdiction | Enforcement |
|---|---|---|---|
| Rule 144 (17 CFR §230.144) | 6 months | US accredited (Reg D) | On-chain — Control 24, Error 6024 |
| Reg S distribution compliance | 12 months | Non-US (Reg S) | On-chain — Control 24 (Reg S flag variant) |

Both periods enforced at the Solana runtime level via Transfer Hook Control 24. The HoldingPeriodAccount records mint timestamp and jurisdiction flag (set by Empire at onboarding). No early unlock mechanism exists.

## 10.4 BSA/AML Compliance

Three-layer program consistent with Bank Secrecy Act (31 U.S.C. §5311 et seq.) and FinCEN regulations (31 CFR Part 1010):

1. **Investor onboarding screening** — Empire Stock Transfer KYC/KYB/AML at investor registration
2. **Continuous transaction monitoring** — Transfer Hook AML controls (Controls 11, 30–34) on every transfer
3. **Platform-level analytics** — Chainalysis KYT + TRM Labs integrations for pattern analysis

SAR filing requirements: 31 CFR §1020.320 — transactions ≥$5,000 meeting BSA criteria. CIP requirements: 31 CFR §1020.220. Beneficial ownership: 31 CFR §1010.230.

## 10.5 UCC Article 8 Transfer Notification

Each token transfer on CEDEX constitutes an effective instruction to Empire Stock Transfer to update the Master Securityholder File under UCC §8-102(a)(8). This legal architecture — supported by Wyoming Digital Asset Statute (W.S. 34-29-101 et seq.) — recognizes token transfers as legally effective transfer notifications.

---

# Section 11: ERC-3643 vs. ST22 — T-REX vs. CEDEX

## 11.1 Executive Comparison

| Attribute | ERC-3643 (T-REX / Ethereum) | RWA Tokens (CEDEX / Solana) |
|---|---|---|
| Market adoption | $32B+ tokenized assets · 8+ years | Three-asset platform · Category 1 Model B native |
| Token standard | ERC-20 + compliance overlay contracts | SPL Token-2022 native Transfer Hooks |
| Compliance enforcement | ONCHAINID + external claim registries | 42 controls inside Transfer Hook — atomic |
| **Bypass risk** | **Possible via direct EVM call bypassing overlay** | **Impossible — hooks are runtime-enforced** |
| Transaction speed | 12–15s (L1) · seconds on L2 | ~400ms finality |
| Transaction cost | $1–$50+ (L1) · ~$0.01 (L2) | ~$0.00025 |
| Liquidity model | External DEX or ATS · issuer-deployed pools | Global Unified Pool — permanent, protocol-owned, all three modules |
| Asset class scope | Equities only | Equities + Real Estate + Mineral/Hydrocarbon |
| Regulatory posture | EU MiCA compatible · SEC varying | SEC Category 1 Model B · Release No. 33-11412 |
| Upgrade path | Upgradeable proxy contracts | Immutable Transfer Hook controls |

## 11.2 ERC-3643 Architecture

ERC-3643 extends ERC-20 through five interconnected smart contracts rather than modifying the token standard:

1. **T-REX Token** — ERC-20-compatible with hooks for compliance checks
2. **ONCHAINID (ERC-734/735)** — Decentralized identity per investor
3. **Identity Registry** — Maps wallet addresses to ONCHAINID identities
4. **Compliance Contract** — Rules engine for transfer restrictions
5. **Claim Issuers** — Trusted third parties attesting to investor attributes

**Critical vulnerability:** Because compliance is implemented as a contract overlay on ERC-20 rather than at the runtime level, a direct EVM call to the underlying ERC-20 `transfer()` function can bypass the compliance layer entirely. This bypass path does not exist in SPL Token-2022 because the Transfer Hook is invoked by the Token-2022 program itself — not by a contract layered on top.

## 11.3 RWA Tokens Architecture Advantage

SPL Token-2022 Transfer Hooks are enforced at the Solana runtime level. When a mint is created with a Transfer Hook extension, the Token-2022 program automatically invokes the hook on every transfer instruction. This is mandatory — if the hook rejects, the transaction fails atomically. The hook cannot be removed after mint creation.

**Architectural consequence:** Compliance cannot be circumvented by alternative frontends, third-party wallets, raw CLI transactions, or any other entry point. Every path to a token transfer passes through all 42 controls — by design of the Solana runtime, not by application logic.

---

# Section 12: Tokenomics

## 12.1 Three-Token Architecture

RWA Tokens operates **three distinct token classes** with different legal structures, economic roles, and regulatory frameworks. These are not interchangeable. Conflating them is the single largest communication risk in the tokenized real-world assets category.

| Attribute | GROO Utility Token | OTCM Security Token | ST22 / RE / CORECM Tokens |
|---|---|---|---|
| **Issued by** | Groovy Company, Inc. | Groovy Company, Inc. | Third-party issuers (per token) |
| **Classification** | Utility Token — NOT a security | Reg D security — Common Class B equity in Groovy Company | Category 1 Model B Digital Securities |
| **Underlying** | **NONE — explicitly no asset backing** | Common Class B shares of Groovy Company, Inc. | 1:1 backing in Empire Stock Transfer custody (varies by module) |
| **Regulatory framework** | Category 1 (Digital Commodity) or Category 3 (Digital Tool) under Release 33-11412 — counsel determination pending | Reg D (US) / Reg S (non-US) | Reg D (US) / Reg S (non-US) · Category 1 Model B |
| **Regulatory authority** | CFTC (if Category 1) / Neither (if Category 3) | SEC | SEC |
| **Custodian** | User wallets (self-custody) | Empire Stock Transfer | Empire Stock Transfer |
| **Distribution** | Bonding curve (start 0.000001 SOL); no pre-sale; no founder allocation; no treasury reserve | $20M Reg D / Reg S raise | Per-issuer; 100% to Empire-verified accredited investors |
| **Economic role** | Protocol governance, fee discounts, staking rewards, AI Module access | Liquidity pool funding via Solana Treasury; equity in the platform operator | Tokenized real-world assets — equities, real estate, mineral/hydrocarbon |
| **Secondary venue** | CEDEX + future CEX listings | Not actively traded as a separate venue product | CEDEX exclusively |
| **5% fee applies?** | No | No | Yes — primary + secondary |
| **Transfer Hook controls** | Applicable (platform-level) | Applicable (platform-level) | Full 42 controls |

### 12.1.1 GROO Utility Token

The GROO Utility Token is the native ecosystem token. It is **NOT** a security, is **NOT** backed by any asset, and is **NOT** a Digital Security. Distribution occurs via deterministic linear bonding curve (start 0.000001 SOL) — no pre-sale, no founder allocation, no treasury reserve. Governance and staking activate post-bonding-curve graduation.

**GROO Utility Token functions:**
1. **Protocol Governance** — GROO holders participate in governance proposals affecting adjustable protocol parameters (within hard-coded bounds). Governance cannot modify the 42 immutable Transfer Hook controls.
2. **CEDEX Fee Discounts** — Staking GROO above tier thresholds reduces the 5% CEDEX trading fee on secondary market transactions (see Section 12.5).
3. **Staking Rewards** — GROO staking generates yield from protocol operations via the 2.6-day epoch cycle.
4. **AI Module Access** — Tiered access to Layer 9 Predictive AI Module features (IDOS scoring, investor targeting, LTOE) gated behind GROO staking thresholds.

### 12.1.2 OTCM Security Token

The OTCM Security Token is Groovy Company, Inc. Common Class B equity. The $20M Reg D / Reg S raise is the capital-formation mechanism whose proceeds — routed via the Solana Treasury — seed and maintain the Global Unified CEDEX Liquidity Pool. This is equity in the platform operator itself, distinct from the tokenization product issued to third parties.

### 12.1.3 ST22, Real Estate, and CORECM Tokens (Per-Issuer Products)

The third-party tokenization products. Each token is issued by an unrelated third-party issuer through the platform and represents 1:1 beneficial ownership of an underlying instrument held by Empire Stock Transfer:

- **ST22 Digital Securities (Module 1):** Common Class B shares of OTC microcap and exchange-listed equity issuers
- **Real Estate Tokens (Module 2):** Common Class B shares of property-holding Nevada corporations
- **CORECM Tokens (Module 3):** Royalty interest assignments or project-equity Common Class B shares of mineral, oil, and gas operators

100% of each issuance is distributed to Empire-verified accredited investors — no founder allocations, no team vesting, no treasury reserve. The entire float is held by Empire-verified investors subject to Rule 144 or Reg S holding period restrictions enforced by Transfer Hook Control 24.

**Critical distinction:** The three token classes are governed by different statutes, distributed by different mechanisms, and held by different counterparties. Communications must keep them distinct at all times.

## 12.2 The 5% Fee Architecture

Unified 5% fee on ALL tokenization-product transactions across all three modules — primary offering and secondary CEDEX trading:

**Primary offering example:**

| Line Item | Amount |
|---|---|
| Investor subscription | $100,000 |
| Platform fee (5%) | $5,000 |
| → Global Pool (0.44%) | $440 (permanently locked) |
| → Platform (4.56%) | $4,560 |
| Issuer net proceeds | $95,000 |
| Investor receives | Tokens at $100,000 face value |

**Secondary (CEDEX) example:**

| Line Item | Amount |
|---|---|
| Trade value | $10,000 |
| Platform fee (5%) | $500 |
| → Global Pool (0.44%) | $44 (permanently locked) |
| → Platform (4.56%) | $456 |
| Issuer secondary share | $0 |

## 12.3 Fee Distribution

| Recipient | Rate | BPS | Purpose |
|---|---|---|---|
| Issuer treasury | 2.00% | 200 | Revenue to tokenizing entity |
| GROO staking pool | 1.50% | 150 | Distributed to GROO stakers (8–60% APY) |
| Protocol operations | 1.06% | 106 | Infrastructure, oracles, development |
| Global Pool | 0.44% | 44 | Permanent liquidity (LOCKED) |
| **Total** | **5.00%** | **500** | |

## 12.4 Staking Architecture

2.6-day epoch cycle (~140 compounding events annually).

| Tier | GROO Staked | Fee Discount | Effective CEDEX Fee |
|---|---|---|---|
| Bronze | 1,000 | 10% | 4.5% |
| Silver | 10,000 | 25% | 3.75% |
| Gold | 50,000 | 35% | 3.25% |
| Platinum | 100,000 | 50% | 2.5% |

Fee discounts apply to CEDEX secondary trading only. Primary offering fee is fixed at 5% with no discount. The 0.44% Global Pool allocation is calculated on the full pre-discount amount.

---

# Section 13: Module 1: ST22 — Equity Issuer Operations

## 13.1 Overview

Module 1 is the equities-tokenization product. ST22 Digital Securities are SPL Token-2022 mints representing direct beneficial ownership in Common Class B shares of equity issuers. Each ST22 token is backed 1:1 by Common B shares held in custody by Empire Stock Transfer; each transfer is gated by all 42 Transfer Hook controls; secondary trading occurs on CEDEX against the Global Unified CEDEX Liquidity Pool.

ST22 is the first production module and the foundation on which Modules 2 and 3 extend. The module scopes to global equities — OTC microcap, NASDAQ, NYSE, AMEX, TSX, LSE, Tokyo, Hong Kong, and other exchange-listed issuers. The protocol architecture is venue-agnostic; production rollout is sequenced through 2026–2028 by transfer agent onboarding cadence per venue (see Section 16 Roadmap).

## 13.2 Module-Specific Architecture

| Component | Module 1 Specification |
|---|---|
| **Underlying instrument** | Common Class B equity authorized by issuer board resolution, governed by the issuer's Certificate of Designation filed with the Secretary of State of the issuer's jurisdiction of incorporation |
| **Custody** | Empire Stock Transfer holds Common Class B shares of the equity issuer (SEC §17A-registered transfer agent framework) |
| **Pricing model** | CPMM with TWAP reference (Pyth Network, 30-min window, 60 minimum observations) — continuous on-chain pricing |
| **Initial token pricing** | Issuer-set offering price under Reg D / Reg S — no fractionalization premium (the underlying instrument is the share itself) |
| **Circuit breakers** | ±10% in 5 minutes triggers 15-minute halt; >2% single-trade price impact vs TWAP blocks the trade |
| **Distributions** | Issuer corporate actions (dividends, splits, reverse splits, special distributions) flow through Empire to token holders pro-rata; on-chain distribution events anchored as corporate-action records |
| **Issuer transfer agent of record** | Each issuer's existing transfer agent (e.g., Pacific Stock Transfer, VStock Transfer) integrated for share-level recordkeeping; Empire serves as the §17A custodian for the tokenization custody artifact |
| **Listing venue** | Mint metadata carries the issuer's primary listing venue (`OTC` / `NASDAQ` / `NYSE` / `AMEX` / `TSX` / `LSE` / `TYO` / `HKEX` / `Other`) for issuer-side recordkeeping; protocol behavior is venue-agnostic |
| **Layer reuse** | All nine layers — L2 Transfer Hooks (with Common B custody oracle), L3 Global Unified Pool, L4 CPMM with TWAP, L5 CEDEX, L6 oracle network with EDGAR feed (Control 12), L7 governance, L8 wallet, L9 AI module IDOS scoring |

## 13.3 Tokenization Pathway

```
Equity issuer board resolution (Common Class B authorization)
  → Filing of Certificate of Designation with Secretary of State
  → Empire Stock Transfer custody deposit (Common B shares)
  → Mint creation with Transfer Hook extension (IRREVERSIBLE)
  → Reg D (US accredited) / Reg S (non-US) offering via Empire onboarding
  → GENIUS Act-compliant stablecoin settlement (USDC/PYUSD)
  → Holding period enforcement on-chain:
      Rule 144: 6 months (US / Reg D)
      Reg S:   12 months (non-US)
  → Secondary trading on CEDEX (cedex.market)
      42 Transfer Hook controls on every trade
      CPMM pricing against Global Unified CEDEX Liquidity Pool
      TWAP reference from Pyth Network
  → Issuer corporate actions (dividends, splits) anchored on-chain
```

## 13.4 Common Class B Authorization

ST22 issuance is gated by the issuer's board-approved Common Class B authorization. The on-chain `CommonBAuthAccount` (PDA seeded by the mint) records the authorization reference (board resolution), authorization date, authorized share count, and outstanding token supply. Layer 6 oversight continuously verifies that on-chain issuance does not exceed the board-approved authorization.

| Disposition | Trigger | Effect |
|---|---|---|
| `Active` | Authorization current and within validity window | Issuance permitted; secondary trading proceeds normally |
| `PendingRenewal` | Authorization within renewal window or pending board action | Issuance gated; secondary trading proceeds with elevated Layer 6 oversight |
| `Expired` | Authorization lapsed without renewal | Issuance halted; secondary trading proceeds with heightened Control 36 (Protective Conversion) monitoring |

Authorization headroom — the difference between authorized shares and outstanding tokens — is exposed to issuers and SDK clients and serves as the primary gate on incremental issuance.

## 13.5 Corporate Action Mechanics

Equity issuers periodically execute corporate actions affecting outstanding shares. ST22 token holders receive these corporate actions pro-rata to their on-chain holdings, with Empire Stock Transfer serving as the recordkeeper for the underlying share-level action and the protocol anchoring the on-chain manifestation.

| Action Type | On-Chain Mechanic |
|---|---|
| **Cash dividend** | Distributed in USDC or PYUSD pro-rata to holders. Distribution event anchored on-chain with effective slot, per-token amount, recipient count, and aggregate distribution amount. |
| **Forward stock split** | Token supply expands by the split ratio; existing holdings rebase proportionally. `CommonBAuthAccount` updates to reflect new authorized share count. |
| **Reverse stock split** | Token supply contracts by the split ratio; existing holdings rebase proportionally. `CommonBAuthAccount` updates to reflect new authorized share count. |
| **Special distribution** | One-time cash distribution treated identically to a cash dividend at the on-chain layer. |
| **Authorization update** | Board approval of additional Common B shares (or replacement of an expiring authorization) updates the `CommonBAuthAccount` after Empire records the share-level update. |

Each corporate-action event emits a structured on-chain record consumable by SDK clients (`client.equity.getCorporateActions`, `client.equity.watchIssuerEvents`) and front-end interfaces.

## 13.6 SEC EDGAR Integration

The Layer 6 EDGAR oracle (described in Section 6.5) is the principal Module 1-specific compliance feed. It continuously monitors each ST22 issuer's SEC filings for events affecting transferability and tokenization eligibility:

- **8-K filings** — material events (mergers, restatements, regulatory actions)
- **10-K / 10-Q delinquency** — going concern opinions, late-filer notices
- **Form D** — capital-formation activity
- **SEC enforcement actions** — Control 36 (Protective Conversion) auto-trigger if SEC enforcement action detected against the issuer
- **Rule 15c2-11 compliance** — required for OTC-listed issuers; lapse halts transfers via Control 12 (Issuer Eligibility)

If an issuer's SEC registration lapses, Control 12 halts transfers for that issuer's tokens until registration is restored. Layer 9 (Predictive AI Module) consumes the same EDGAR pipeline for IDOS scoring across the equities universe.

---

# Section 14: Module 2: Real Estate — Property Appraisal

## 14.1 Overview

Module 2 tokenizes fractional ownership of income-producing commercial real estate on the same nine-layer architecture as Module 1. Property is held in a Nevada corporation (typically converted from a Nevada LLC); Common Class B shares of that corporation are held in custody by Empire Stock Transfer; tokens minted 1:1 against the Common B equity are subject to all 42 Transfer Hook controls.

## 14.2 Module-Specific Architecture

| Component | Module 2 Specification |
|---|---|
| **Underlying instrument** | Common Class B equity in a Nevada corporation holding the property; Nevada LLC → Nevada corporation conversion required for fractionalization |
| **Custody** | Empire Stock Transfer holds Common Class B shares of the property-holding corporation (same custody framework as Module 1) |
| **Pricing model** | CPMM with periodic NAV reappraisal cycles (independent appraisal triggers on-chain NAV update) |
| **Initial token pricing** | +22% premium to NAV (fractionalization premium); CPMM provides continuous two-sided liquidity around NAV |
| **Circuit breakers** | ±10% in 5 minutes triggers 15-minute halt (same Layer 2 mechanism as Module 1); reappraisal cycle resets reference NAV |
| **Distributions** | Net rental income distributed on-chain in USDC or PYUSD on a fixed cadence |
| **Layer reuse** | All nine layers — L2 Transfer Hooks (with property-instrument-specific custody oracle), L3 Global Unified Pool, L4 CPMM, L5 CEDEX, L6 oracle network with appraisal feed addition, L7 governance, L8 wallet, L9 AI module RE-extension |

## 14.3 Tokenization Pathway

```
Income-producing property (Nevada LLC)
  → Conversion to Nevada corporation (required for fractionalization)
  → Common Class B authorization via board resolution
  → Empire Stock Transfer custody deposit (property-corp Common B)
  → Mint creation with Transfer Hook extension (IRREVERSIBLE)
  → Reg D / Reg S offering at +22% NAV (fractionalization premium)
  → Holding period enforcement (Rule 144 / Reg S, Control 24)
  → Secondary trading on CEDEX
      42 Transfer Hook controls on every trade
      CPMM pricing around independent-appraisal NAV
      Reappraisal cycles update reference NAV
  → Net rental income distributed to token holders in USDC/PYUSD
```

## 14.4 Reappraisal Cycle and Circuit Breaker Interaction

Independent appraisals on a fixed cadence trigger on-chain NAV updates. The Layer 6 property appraisal oracle hashes and signs the appraisal artifact; the signed hash is anchored on-chain as the new reference NAV. The Layer 2 circuit breakers (Controls 20–23) continue to operate against the new reference. Manipulation of the reappraisal artifact is prevented by Empire's Ed25519 signature on the Layer 6 attestation.

---

# Section 15: Module 3: CORECM — Reserve Attestation

## 15.1 Overview

Module 3 tokenizes royalty and project-equity instruments for mineral, oil, and gas operators on the same nine-layer architecture. The platform supports two structures depending on jurisdiction and Joint Operating Agreement (JOA) constraints: (a) royalty interest stripped from the mineral estate, or (b) project-equity Common Class B in the operating entity.

## 15.2 Module-Specific Architecture

| Component | Module 3 Specification |
|---|---|
| **Underlying instrument** | Two structures supported: (a) royalty interest stripped from the mineral estate, or (b) project-equity Common Class B in the operating entity — selected per jurisdiction and JOA constraints |
| **Custody** | Empire Stock Transfer holds the underlying instrument (royalty assignment or Common B equity) under the same §17A-registered framework |
| **Reserve attestation** | Independent reserve engineer issues SPE-PRMS-compliant report; reserve volumes hashed and signed, anchored on-chain as the token's backing record |
| **Pricing model** | CPMM with operator-encoded distribution waterfalls (working interest splits, royalty waterfalls, lifting-cost mechanics) |
| **Distributions** | Production reports trigger on-chain stablecoin distributions to token holders; quarterly attestations refresh the on-chain reserve record |
| **JOA-aware distribution logic** | On-chain waterfall logic encodes JOA terms — working interests, payouts, lifting costs — eliminating the manual reconciliation that breaks royalty distribution at scale |
| **Layer reuse** | All nine layers — L2 with reserve-attestation custody oracle, L3 Global Unified Pool, L4 CPMM with waterfall extension, L5 CEDEX, L6 oracle network with reserve-attestation and production-report feeds, L7 governance, L8 wallet, L9 AI module CORECM-extension |

## 15.3 Tokenization Pathway

```
Operator authorizes royalty interest or project-equity Common B
  → Independent reserve engineer SPE-PRMS attestation
  → Empire Stock Transfer custody deposit (royalty assignment or Common B)
  → Mint creation with Transfer Hook extension + JOA-aware waterfall config
  → Reg D / Reg S offering
  → Holding period enforcement (Rule 144 / Reg S, Control 24)
  → Secondary trading on CEDEX
      42 Transfer Hook controls on every trade
      CPMM with operator-encoded distribution mechanics
  → Production reports → on-chain stablecoin distributions
  → Quarterly reserve attestation refreshes on-chain backing record
```

## 15.4 SPE-PRMS Reserve Attestation

Reserve volumes are attested by an independent reserve engineer compliant with the Society of Petroleum Engineers Petroleum Resources Management System (SPE-PRMS). The attestation is hashed and signed; the signed hash is anchored on-chain as the Module 3 backing record. Quarterly attestations refresh the record. Stale attestations (>2 quarters) trigger transfer halts via Layer 6 fail-safe behavior.

## 15.5 JOA-Aware Distribution Logic

Joint Operating Agreement terms — working interest splits, royalty waterfalls, lifting-cost mechanics, payouts — are encoded into Layer 4 CPMM distribution logic at mint creation. Production reports trigger on-chain stablecoin distributions in accordance with the encoded waterfall. This eliminates the manual reconciliation step that historically breaks royalty distribution at scale, particularly for multi-operator and multi-tract working-interest structures.

---

# Section 16: Roadmap

## 16.1 Current State and Forward Timeline

| Phase | Timeline | Key Milestones |
|---|---|---|
| **Current state** | May 2026 | All three modules production-ready · Real Estate Tokens issuer onboarding open · CORECM Tokens operator onboarding open · Empire Stock Transfer custody framework operational across all three asset classes · pre-rebrand on-chain validation complete |
| **CEDEX Trading GA** | Q3 2026 | Mainnet · CEDEX live for ST22 trading · OTC microcap issuers at production scale · $20M OTCM Security Token (Reg D / Reg S) raise · Empire Stock Transfer integrated investor onboarding |
| **Equities Expansion** | Q2 2027 | NASDAQ pilot listings · OTCM Protocol Inc. (Florida) FINRA funding portal evaluation · Reg CF capital formation alongside Reg D / Reg S |
| **Growth** | 2027–2028 | Multi-venue equities (NYSE / AMEX / TSX / LSE / Tokyo / HK) · 1,000+ issuers across all three modules · UK / EU / UAE jurisdictions · Wormhole NTT cross-chain · Governance activation |
| **Scale** | 2028+ | Global RWA infrastructure across all three modules · EVM compatibility · institutional adoption at scale |

## 16.2 Cross-Chain Interoperability Roadmap

| Phase | Technology | Scope |
|---|---|---|
| Phase 2 (2027) | Wormhole Native Token Transfer (NTT) | Multi-chain token existence maintaining canonical supply on Solana |
| Phase 4 (2028+) | EVM Compatibility Layer | ERC-3643 evaluation as potential interop layer for Ethereum/Polygon/Arbitrum/Base |

**Architectural constraint:** Cross-chain representation tokens must maintain Transfer Hook compliance equivalence. Any chain that cannot enforce the 42 controls natively will use a lock-and-mint pattern where the canonical token remains on Solana with full Transfer Hook enforcement.

## 16.3 Solana Network Stability

The platform's infrastructure benefits from Solana's validator client diversity strategy:

- **Agave** (Anza) — Primary validator client
- **Firedancer** (Jump Crypto) — Independent client providing fault tolerance and improved network resilience
- **Jito-Solana** — MEV-aware client used for CEDEX private transaction submission

---

# Section 17: Pre-Rebrand Empirical Validation

## 17.1 Overview

Platform architecture was validated through beta deployment on Solana Mainnet across three issuers under the predecessor brand OTCM Protocol (dba cancelled May 1, 2026): GROO (Groovy Company, Inc.), GRLF (Green Leaf Innovations, Inc.), and MSPC (MetroSpace Company). Beta deployment confirmed both the viability of the tokenization architecture and — critically — the empirical evidence for why every layer of the nine-layer stack exists.

The findings documented below are derived from on-chain forensic analysis of live production incidents during the beta period. They are not theoretical threat models. They are observed, measured, and attributable attack vectors that directly informed the V8.0 → V10.0 architecture.

| Beta Metric | Result |
|---|---|
| Beta issuers completed | 3 (GROO, GRLF, MSPC) |
| Liquidity processed | $7M+ |
| Transfer Hook controls validated | 42 of 42 (on platform infrastructure) |
| Transfer Hook controls bypassed on external DEX | 42 of 42 (on Raydium/Orca/Jupiter) |
| Bot activity share (post-launch) | ~85% of all trading activity |
| Copycat tokens created by adversaries | 6 (GRLF) + 13 (MSPC) = 19 total |
| Sniper bots identified (GROO launch) | ~1,000+ coordinated wallets |
| Peak-to-trough price collapse (GROO) | -95.8% in <2 hours |
| Peak-to-trough price collapse (GRLF) | -93.69% |
| Value extracted by bots (GROO) | ~$5,750,000 |

## 17.2 Core Finding: External DEXs Bypass Transfer Hooks

The single most important finding across all three beta deployments:

**When tokens traded on external DEXs (Raydium, Orca, Jupiter), all 42 Transfer Hook controls were completely bypassed.** This is not a configuration issue — it is a fundamental architectural incompatibility. External DEX swap programs call the original SPL Token Program, which does not support Transfer Hook extensions. The hooks exist in the token but the DEX never invokes them.

```
ON PLATFORM INFRASTRUCTURE (Bonding Curve Phase):
  Transfer initiated → Token-2022 invokes Transfer Hook via CPI
    → All 42 controls execute → Validated → Settlement
  Result: Controls enforced. Presale protection worked. 97% of buyers held.

ON EXTERNAL DEX (Raydium — Post-Graduation):
  Swap initiated → Raydium AMM calls original SPL Token Program
    → Transfer Hook NEVER INVOKED → No controls execute
  Result: All protections disabled. Bots extracted ~$5.75M (GROO alone).
```

### 16.2.1 Control Bypass Matrix — Empirical

| Security Control | On Platform Infra | On Raydium | Root Cause |
|---|---|---|---|
| 4.99% wallet limit | Enforced | **Bypassed** — bots used 200+ wallets | DEX doesn't call Transfer Hook |
| Circuit breaker (30%) | Triggered correctly | **Never triggered** | Raydium ignores hook logic |
| 20-min cooldown | Enforced | **Bypassed** | AMM doesn't invoke token program |
| Holding period (Control 24) | Enforced | **Bypassed** | No HoldingPeriodAccount check |
| OFAC/SDN screening | Enforced | **Bypassed** | No oracle read on external swap |
| Permanently locked liquidity | Worked correctly | Worked correctly | Contract-level — not DEX-dependent |
| Vesting schedule | Worked correctly | Worked correctly | On-chain — not DEX-dependent |

**Architectural conclusion:** Only controls enforced at the contract level (liquidity lock, vesting) survived external DEX deployment. All controls requiring Transfer Hook invocation were rendered inoperative. This finding is the empirical foundation for CEDEX (Layer 5) and the Custom AMM (Layer 4).

## 17.3 GROO Launch — Sniper Attack Forensics

**Date:** October 31, 2025 · **Peak Market Cap:** $6,000,000 · **Post-Attack Market Cap:** $250,000 (-95.8% in <2 hours) · **Estimated Bots:** ~1,000+ coordinated wallets · **Value Extracted:** ~$5,750,000

### 16.3.1 Attack Timeline

```
T+0:00:00  LP created on Raydium CPMM
T+0:00:01  First sniper transactions detected (mempool monitoring)
T+0:00:05  ~200 sniper buys executed (front-running community)
T+0:01:00  Organic buying begins — community enters market
T+0:15:00  Continued growth — $3M market cap
T+0:30:00  Peak: $6M market cap (ATH)
T+0:31:00  Coordinated sell-off begins — snipers dump
T+0:45:00  Cascading liquidations — panic selling triggered
T+1:00:00  Circuit breaker NEVER triggered (Raydium ignores Transfer Hook)
T+2:00:00  Stabilizes at $250,000 (-95.8%)
```

### 16.3.2 Attack Vector Breakdown

| Attack Type | Est. Bots | Mechanism | Impact |
|---|---|---|---|
| Mempool monitoring | ~300 | Detected LP creation tx before confirmation | First-mover advantage |
| Front-running | ~400 | Submitted higher priority fees to execute first | Bought before community |
| Sandwich attacks | ~200 | Surrounded organic buys to extract MEV | Price manipulation |
| Jito bundle attacks | ~100 | Atomic execution bundles guaranteeing order | Guaranteed extraction |

### 16.3.3 Why Designed Controls Failed on Raydium

| Designed Control | Intended Behavior | What Happened | Root Cause |
|---|---|---|---|
| 4.99% wallet limit | Block accumulation >4.99% | Bots used 200+ wallets | Raydium doesn't invoke Transfer Hook |
| Circuit breaker (30%) | Halt trading on 30% dump | Never triggered | Raydium doesn't read SecurityConfig |
| 20-min cooldown | Prevent rapid dumps | Completely bypassed | AMM doesn't check cooldown state |
| Anti-whale protection | Limit large positions | Whales accumulated freely | No enforcement layer on external DEX |

## 17.4 GRLF Launch — Bot Dominance & Copycat Analysis

**Date:** December 1–3, 2025 · **Price Collapse:** -93.69% · **Bot transactions:** 34+ identified (85% of all post-launch activity) · **Human transactions:** 6 (15% of activity) · **Copycat tokens deployed:** 6 fraudulent tokens on external platforms

### 16.4.1 Bot Activity Forensics

| Bot Type | Wallets | Strategy | Tokens Extracted |
|---|---|---|---|
| Sniper bots | 12 | Front-run LP creation | 15,000,000+ |
| Arbitrage bots | 8 | MEV extraction, sandwich attacks | 5,000,000+ |
| Dump bots | 10 | Coordinated selling cascade | 8,000,000+ |
| Test/probe bots | 4 | Micro-transactions, probing | 500,000 |
| **Total** | **34** | | **28,500,000+** |

### 16.4.2 Unauthorized LP Creation

A critical finding: the liquidity pool was created by a third-party bot, not by the platform. The bot detected GRLF token creation, created an unauthorized Raydium CPMM pool 54 minutes after mint, and immediately began arbitrage operations.

**Architectural implication:** On Layer 5 (CEDEX), LP creation is protocol-controlled. Only the platform can create liquidity pools for tokens issued through the platform. Unauthorized pool creation is structurally impossible because CEDEX's smart contracts restrict pool initialization to authorized program addresses.

### 16.4.3 Copycat Token Proliferation

Six fraudulent GRLF-named tokens were deployed on Pump.fun, Raydium, and Moonshot within hours of the legitimate launch.

**Architectural implication:** On CEDEX, only Empire Stock Transfer-verified issuers with completed KYC/KYB can create tokens. Each token is backed 1:1 by an underlying instrument in SEC-registered custody. Copycat deployment is structurally impossible because token creation requires on-chain issuer verification + Empire custody deposit.

## 17.5 Findings → Architecture Mapping

Every major V10 architectural decision traces directly to a beta finding:

| Beta Finding | V10 Architectural Response | Layer |
|---|---|---|
| External DEXs bypass all 42 Transfer Hook controls | Built custom AMM + CEDEX — only venue preserving hooks | L4, L5 |
| Unauthorized LP creation by third-party bots | Protocol-controlled pool creation — only the platform can initialize | L3 |
| 85% bot activity share on launches | Jito Block Engine private tx submission + commit-reveal + circuit breakers | L5 |
| 1,000+ sniper bots front-running via mempool | Gulf Stream mempool-less forwarding + Jito private bundles | L1, L5 |
| Coordinated dump cascades (-95.8%) | Circuit breaker: >10% in 5 min → 15-min halt. >2% single-trade impact → block. | L2 (Controls 20–23) |
| Multi-wallet accumulation bypassing 4.99% limit | Transfer Hook enforces 4.99% per-transaction on every transfer — no wallet can exceed regardless of path | L2 (Controls 15–19) |
| 19 copycat tokens across external platforms | Empire Stock Transfer KYC/KYB verification required for token creation. On-chain issuer verification. | L2 (Controls 7–14) |
| RPC bottleneck (50 sendTx/sec) | Dedicated Helius cluster (500+ req/sec) + Triton failover + tx queuing | L1, Infrastructure |
| Sandwich attacks extracting MEV | 2% max price impact per transfer (Control 25) + TWAP deviation check | L2, L6 |
| Liquidity drained to $0.65 on unauthorized pool | LP tokens burned at initialization — no withdrawal function exists | L3 |
| Community confusion — "which token is real?" | CEDEX as single verified venue. Tokens require Empire custody deposit. One official token per issuer. | L5, L8 |

## 17.6 Validation Summary

The beta program provided empirical proof of two facts:

1. **The Transfer Hook architecture works as designed** — when tokens operate on platform infrastructure, all 42 controls execute correctly, presale protection is effective, and permanent liquidity locks hold.

2. **External DEX infrastructure is fundamentally incompatible** — the moment tokens move to Raydium/Orca/Jupiter, every protection disappears. This is not fixable through configuration or partnership. The DEX swap programs call the wrong token program. The only solution is platform-controlled trading infrastructure (CEDEX).

The V10 architecture is not theoretical. It is the engineering response to $5.75M+ in documented, on-chain, empirically verified attack losses across three beta deployments. Every layer, every control, every design decision maps to a specific attack vector that was observed, measured, and mitigated.

---

# Section 18: Conclusion

RWA Tokens represents institutional-grade infrastructure for tokenizing real-world assets across three asset classes — global equities, commercial real estate, and mineral and hydrocarbon project interests — built on Solana Mainnet-Beta with securities compliance enforced at the token transfer primitive.

The 42 Transfer Hook controls, enforced atomically inside the Solana runtime on every transfer, eliminate the compliance gap that has prevented blockchain technology from serving regulated securities markets. When compliance is mathematically enforced and economically efficient, the infrastructure scales to serve every asset class where on-chain settlement adds structural value.

The nine-layer architecture — from Solana's 400ms settlement through to the Predictive AI Module's IDOS scoring — provides a complete infrastructure stack purpose-built for tokenized real-world assets. No component is repurposed from general DeFi infrastructure. No layer trusts any other layer for compliance enforcement. The system is designed for a regulatory environment where Digital Securities are a recognized asset class and compliance-by-design is the expected standard.

Three modules. One protocol. One compliance backbone. One trading venue. Permanent liquidity. Production-ready today.

---

# Section 19: References

## Securities Regulation

- [1] SEC Release No. 33-11412 (March 17, 2026) — Regulation Crypto Assets: Digital Securities taxonomy
- [2] SEC Joint Staff Statement on Tokenized Securities (January 28, 2026) — Category 1/Category 2 framework
- [2a] SEC Staff Statement on Covered User Interface Providers (April 13, 2026) — Non-broker-dealer interface provider compliance
- [3] Securities Act of 1933, as amended. 15 U.S.C. §77a et seq.
- [4] Securities Exchange Act of 1934. 15 U.S.C. §78a et seq.
- [5] 17 CFR §§230.501–506 — Regulation D, Private Placement Exemptions
- [6] 17 CFR §§230.901–905 — Regulation S, Offshore Transaction Safe Harbor
- [7] 17 CFR §230.251 — Regulation A+ Tier 2 Exemption
- [8] 17 CFR §230.144 — Rule 144, Persons Not Engaged in a Distribution
- [9] 17 CFR §240.10b-5 — Employment of Manipulative and Deceptive Devices
- [9a] 17 CFR §240.15c2-11 — Publication of Quotations for OTC Securities (Rule 15c2-11)
- [10] 17 CFR §§240.17Ad-2 through 17Ad-13 — Transfer Agent Operational Requirements

## AML / Sanctions

- [11] Bank Secrecy Act. 31 U.S.C. §5311 et seq.
- [12] 31 CFR §1010.320 — SAR Filing Requirements
- [13] 31 CFR §1010.311 — CTR Requirements
- [14] 31 CFR §1020.220 — Customer Identification Program
- [15] 31 CFR §1010.230 — Beneficial Ownership Requirements
- [16] 31 CFR §§500–598 — OFAC Sanctions Program Regulations
- [17] FATF Virtual Asset Guidance (2021) — International AML/CFT Standards

## State Law and UCC

- [18] Wyoming Business Corporation Act. W.S. 17-16-101 et seq.
- [19] Wyoming Digital Asset Statute. W.S. 34-29-101 et seq.
- [20] Uniform Commercial Code Article 8 — Investment Securities. §8-102(a)(8)

## Blockchain Technical

- [21] Solana Foundation. SPL Token-2022 Program Documentation. spl.solana.com/token-2022
- [22] Solana Foundation. Transfer Hook Extension Specification. spl.solana.com/token-2022/extensions#transfer-hook
- [23] Solana Foundation. Solana Architecture Overview — PoH, Tower BFT, Sealevel. docs.solana.com
- [24] Coral. Anchor Framework Documentation. anchor-lang.com
- [25] Solana Foundation. Solana RPC API Reference. docs.solana.com/api
- [26] Jump Crypto. Firedancer Validator Client. firedancer.io
- [27] Wormhole Foundation. Native Token Transfer (NTT) Specification. docs.wormhole.com
- [28] Tokeny Solutions. ERC-3643 T-REX Token Standard. docs.erc3643.org

## Reserves & Real Estate

- [28a] Society of Petroleum Engineers. Petroleum Resources Management System (SPE-PRMS)
- [28b] Nevada Revised Statutes Chapter 78 — Private Corporations (LLC → C-corp conversion mechanics)

## DEX Protocol Technical

- [29] Uniswap Labs. Uniswap V3 Core Whitepaper (2021) — Concentrated liquidity AMM
- [30] Buterin, V. et al. Constant Product Market Maker Theory — x × y = k foundation
- [31] Raydium. Protocol Documentation. docs.raydium.io
- [32] Jupiter. Aggregator Documentation. docs.jup.ag
- [33] Orca. Whirlpools Documentation. docs.orca.so

## Analytics, Compliance, and Infrastructure

- [34] Chainalysis, Inc. Know Your Transaction (KYT) API. chainalysis.com
- [35] TRM Labs. Risk Assessment and Forensics API. trmlabs.com
- [36] Pyth Network. Price Feed Documentation. docs.pyth.network
- [37] Jito Labs. Block Engine and Bundle Submission. jito.wtf
- [38] Helius. RPC Node Documentation. docs.helius.dev

## Security Audit and Verification

- [39] Certora, Inc. Certora Prover — Formal Verification. docs.certora.com
- [40] Quantstamp. Smart Contract Audit Methodology
- [41] Halborn. Security Assessment Framework
- [42] OtterSec. Solana Program Audit Methodology

## Data Sources

- [43] OTC Markets Group. Market Data and Issuer Intelligence API. otcmarkets.com/developer
- [44] SEC. EDGAR Full-Text Search API (EFTS). efts.sec.gov
- [45] SEC. EDGAR XBRL Structured Financials API. data.sec.gov/api/xbrl

## Internal

- [46] RWA Tokens SPL Token-2022 Transfer Hook Technical Specification (RWA-TH-SPEC-001). V10.0, May 2026
- [47] RWA Tokens SEC Roadmap for Tokenized Securities. V10.0, May 2026
- [48] RWA Tokens Predictive AI Module Strategy. V10.0, May 2026

---

# Glossary

| Term | Definition |
|---|---|
| **OTCQX** | OTC Markets Group Best Market — highest disclosure tier requiring audited financials, SEC or bank regulator reporting, and corporate governance standards. Full retail and institutional access. |
| **OTCQB** | OTC Markets Group Venture Market — SEC reporting current, minimum $0.01 bid price, annual certification required. Full retail and institutional access. |
| **OTCID** | OTC Markets Group Basic Market — meets current information disclosure requirements. Replaced the former "Pink Current" designation. Full retail and institutional access. |
| **Pink Yield** | OTC tier for yield-bearing securities including debt instruments, preferred securities, and other yield-generating OTC instruments. |
| **Pink Limited / No Information** | OTC tiers for securities with minimal or no current public disclosure. Retail access with warnings. |
| **Caveat Emptor** | OTC Markets Group "Buyer Beware" designation — flagged for public interest concern (fraud risk, corporate actions, stock promotion). Warning flag on all trades. |
| **Expert Market** | OTC tier for securities non-compliant with Rule 15c2-11 — broker-dealers cannot publish retail quotations. Institutional investors only; retail trading blocked. |
| **Rule 15c2-11** | SEC rule (17 CFR §240.15c2-11) requiring broker-dealers to obtain and review current issuer information before publishing OTC quotations. |
| **Form 211** | FINRA filing submitted by a sponsoring broker-dealer (market maker) to initiate or resume quotations for an OTC security under Rule 15c2-11. |
| **GROO Utility Token** | Native ecosystem utility token. NOT a security, NOT backed by any asset, NOT a Digital Security. Functions: protocol governance, CEDEX fee discounts, staking rewards, AI Module access. Classification: Category 1 (Digital Commodity) or Category 3 (Digital Tool) under Release No. 33-11412 — counsel determination pending. Regulated by CFTC (if Cat 1) or exempt (if Cat 3). |
| **OTCM Security Token** | Groovy Company, Inc. Common Class B equity. $20M Reg D / Reg S raise routed via Solana Treasury seeds the Global Unified CEDEX Liquidity Pool. This is equity in the platform operator, distinct from the per-issuer tokenization products. |
| **ST22** | Security Token 2022 — RWA Tokens Module 1 Digital Securities token standard built on SPL Token-2022 with 42 Transfer Hook compliance controls. Equity tokenization product for global equity issuers. |
| **Real Estate Tokens** | RWA Tokens Module 2. Fractional ownership of income-producing commercial real estate via Nevada LLC → Nevada corporation pathway, with periodic NAV reappraisal cycles. |
| **CORECM Tokens** | RWA Tokens Module 3. Tokenized royalty and project-equity instruments for mineral, oil, and gas operators. JOA-aware distribution waterfalls; SPE-PRMS reserve attestation. |
| **Transfer Hook** | SPL Token-2022 extension enabling custom program execution on every token transfer via CPI. Cannot be removed after mint creation. |
| **CPI** | Cross-Program Invocation — Solana mechanism allowing one program to call another. Transfer Hooks are invoked via CPI by the Token-2022 program. |
| **CEDEX** | Compliant Exchange for Digital Securities — RWA Tokens dual-layer trading venue (cedex.market). Only venue preserving all 42 Transfer Hook controls. |
| **Common Class B** | Share class designated by issuers for tokenization. Carries issuer-designated shareholder rights per Certificate of Designation. (Replaced the obsolete Series M designation in earlier protocol drafts.) |
| **CPMM** | Constant Product Market Maker — AMM formula x × y = k implemented in Layer 4 with u128 overflow-safe arithmetic. |
| **Category 1 Model B** | SEC classification for issuer-sponsored tokenization where DLT is used in official shareholder records. Established by January 28, 2026 Joint Staff Statement and codified in Release No. 33-11412. |
| **Empire Stock Transfer** | SEC §17A-registered transfer agent serving as qualified custodian and sole investor onboarding authority for all RWA Tokens issuances. |
| **IDOS** | Issuer Distress and Opportunity Score — Layer 9 AI-generated metric rating tokenization readiness. XGBoost model, AUC-ROC ≥ 0.75. |
| **JOA** | Joint Operating Agreement — multi-party operating contract typical in oil and gas projects. Module 3 distribution waterfalls encode JOA terms on-chain. |
| **SPE-PRMS** | Society of Petroleum Engineers Petroleum Resources Management System — international standard for reserve volume estimation and reporting. Module 3 reserve attestations are SPE-PRMS-compliant. |
| **Global Unified CEDEX Liquidity Pool** | Single protocol-owned capital reserve shared by all issuers across all three modules. LP tokens burned at initialization. Funded by OTCM Security Token proceeds + GROO Staking Pool + 0.44% trading lock + secondary proceeds + 2% staking reinvestment. |
| **Ed25519** | Digital signature algorithm used by Empire Stock Transfer for custody oracle attestations. Public key registered on-chain. |
| **TWAP** | Time-Weighted Average Price — rolling price average (30-min default, 60 observation minimum) used by circuit breaker Control 25. Pyth Network sourced. |
| **Reg D** | SEC Regulation D — private placement exemption for US accredited investors. |
| **Reg S** | SEC Regulation S — offshore transaction safe harbor for non-US investors. |
| **Rule 144** | SEC rule governing resale of restricted securities. 6-month holding period enforced on-chain by Control 24. |
| **Control 24** | Transfer Hook holding period enforcement — reads HoldingPeriodAccount with mint timestamp and jurisdiction flag. Rule 144 (6 months US) / Reg S (12 months non-US). |
| **Control 42** | Regulatory compliance freeze — halts all transfers on specified mint. Requires Legal Counsel authorization + 3-of-5 multi-sig. Immediate (no timelock). |
| **SPL Token-2022** | Solana's next-generation token program with Transfer Hook, Metadata, Permanent Delegate, Confidential Transfer, and Transfer Fee extensions. |
| **Sealevel** | Solana's parallel smart contract execution engine — enables concurrent Transfer Hook verifications across non-overlapping accounts. |
| **PoH** | Proof of History — SHA-256 hash chain providing Solana's cryptographic clock. Enables deterministic ~400ms block times. |
| **Tower BFT** | PoH-optimized Byzantine Fault Tolerant consensus algorithm used by Solana. |
| **Anchor** | Smart contract development framework for Solana (Rust). Used for all RWA Tokens on-chain programs. |
| **Ledger Enterprise** | HSM-backed institutional key management platform used for token operations and multi-sig governance. |
| **GENIUS Act** | Guiding and Establishing National Innovation for U.S. Stablecoins Act — legislative framework for stablecoin settlement (USDC/PYUSD). |
| **BSA** | Bank Secrecy Act (31 U.S.C. §5311 et seq.) — federal AML compliance framework. |
| **OFAC** | Office of Foreign Assets Control — administers SDN sanctions list screened on every transfer (Controls 30–34). |
| **SDN** | Specially Designated Nationals — OFAC-maintained list of sanctioned entities. Three-layer screening: exact wallet, fuzzy entity, 2-hop clustering. |
| **Chainalysis KYT** | Know Your Transaction — blockchain analytics platform integrated for AML risk scoring. Dual-provider with TRM Labs. |
| **TRM Labs** | ML-based cryptocurrency risk assessment (200+ behavioral features). Dual-provider with Chainalysis KYT. |
| **Pyth Network** | On-chain price oracle network providing sub-second price feeds for TWAP circuit breaker. |
| **Jito Block Engine** | MEV protection infrastructure for Solana. Private transaction submission eliminating mempool-visible frontrunning. |
| **Helius** | Enterprise Solana RPC provider. Primary RPC cluster for CEDEX order matching and Transfer Hook execution. |
| **Certora Prover** | Formal verification tool providing mathematical proof of six platform invariants. |
| **Certificate of Designation** | Corporate governance document filed by each issuer specifying Common Class B shareholder rights. Filed with Secretary of State of issuer's jurisdiction. |
| **Master Securityholder File** | Empire Stock Transfer's authoritative record of all shareholders. Updated via UCC Article 8 transfer notification on every token transfer. |
| **LTOE** | Launch Timing Optimization Engine — Layer 9 AI component optimizing offering launches based on Solana congestion and market conditions. |

---

<p align="center">
  <strong>RWA Tokens — Comprehensive Technical Whitepaper V10.0</strong><br/>
  Groovy Company, Inc.<br/>
  OTC: GROO · CIK: 1499275 · Wyoming Corporation · Atlanta, Georgia<br/>
  Version 10.0 · May 2026
</p>

---

*This document is the authoritative technical reference for RWA Tokens architecture, compliance controls, and subsystem specifications. For the executive summary, see the Lightpaper V10.0. For the Transfer Hook specification submitted to the SEC, see RWA-TH-SPEC-001.*

---