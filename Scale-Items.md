<html><head></head><body><h1>RWA Tokens Scale Items</h1>
<p><strong>Component-Level Scale Roadmap · Phase Targets · Bottleneck Analysis · Triggers · Cost Trajectory</strong></p>
<p>Granular scale specifications for every component of the RWA Tokens platform, organized by category and indexed against four growth phases (Genesis → Bootstrap → Growth → Maturity). Where Infrastructure Overview §15 provides the timeline-by-quarter view, this document provides the <strong>component-by-component view</strong> — what each piece of the platform must support at each phase, what triggers promotion between phases, and what the cost trajectory looks like.</p>
<blockquote>
<p><strong>Why this matters as a separate document.</strong> Scale planning at component granularity is what distinguishes infrastructure that survives platform growth from infrastructure that fails at predictable inflection points. A "we'll scale when needed" posture produces emergency migrations under incident conditions. Documenting each component's phase targets in advance — RPC capacity, oracle throughput, module overlay processing, audit cadence, governance signer count — produces a deliberate growth path where capacity expansion is planned, budgeted, and tested before being needed [1].</p>
</blockquote>
<hr>
<h2>Table of Contents</h2>
<ol>
<li>Scale Philosophy</li>
<li>Phase Definitions</li>
<li>Scale Categories Overview</li>
<li>Compute &amp; Infrastructure</li>
<li>Blockchain &amp; RPC</li>
<li>Geographic Distribution</li>
<li>Issuer Pipeline</li>
<li>Trading Volume</li>
<li>Investor Pool</li>
<li>Audit &amp; Compliance</li>
<li>Governance</li>
<li>AI / IDOS Module</li>
<li>Module-Specific Scale (M1 / M2 / M3)</li>
<li>Monitoring &amp; Observability</li>
<li>Team Scale</li>
<li>Cost Trajectory</li>
<li>Scale Triggers</li>
<li>Risk Register Per Phase</li>
<li>Annual Capacity Review Process</li>
<li>References</li>
</ol>
<hr>
<h2>1. Scale Philosophy</h2>
<p>Five principles drive scale planning:</p>
<p><strong>1. Phase-based, not continuous.</strong> Scale targets are bound to four named phases (Genesis, Bootstrap, Growth, Maturity) tied to platform milestones. Continuous-scaling models work for stateless web applications; they do not work for regulated financial infrastructure where audit cadence, governance proposals, and regulatory filings operate on quarterly or annual cycles. Phase-based planning aligns scale work with these existing cycles.</p>
<p><strong>2. Capacity ahead of demand.</strong> Each phase target is sized for peak demand of the <em>current</em> phase, not the next phase — but every component has a documented promotion path to the next phase that can be triggered before the current phase saturates. The institutional failure mode is hitting a capacity ceiling under live trading load; the architectural mitigation is provisioning the <em>next</em> phase's expansion before the <em>current</em> phase's ceiling is approached.</p>
<p><strong>3. Independent component scaling.</strong> Different components scale on different curves. M2 FIRPTA queue volume scales with new real-estate issuer onboarding (slow, weekly cadence). CEDEX trading throughput scales with platform adoption (fast, daily cadence). Cross-module-equivalence test execution scales with PR volume (linear with engineering headcount). Each component has its own scale curve; the platform does not have a single "scale factor."</p>
<p><strong>4. Cost-aware, not cost-blind.</strong> Every scale target carries a cost implication. RPC at $2K/month at Genesis becomes $80K+/month at Maturity if naively scaled — but smart provisioning (caching, request batching, dedicated RPC at scale-break point) can keep growth sub-linear. Documented cost trajectory (§16) prevents surprise budget excursions.</p>
<p><strong>5. Auditable.</strong> Scale decisions are documented, dated, and reviewed annually (§19). A regulator asking "why did Groovy Company provision 200K database TPS when peak demand at the time was 30K TPS?" can read the documented scale-planning rationale rather than inferring intent.</p>
<hr>
<h2>2. Phase Definitions</h2>

Phase | Period | Defining Milestone | Operational Mode
-- | -- | -- | --
Genesis | Q3 2026 | Mainnet launch [2] | Single primary region (US East), single backend instance, foundational issuer cohort
Bootstrap | Q4 2026 – Q1 2027 | First 10 ST22 issuers live, Kubernetes migration | Active-active US East + US West, horizontal scaling enabled, dedicated database cluster
Growth | 2027 – 2028 | $500M+ cumulative trading volume; SOC 2 Type II completed | Multi-region (US + EU), expanded issuer set across all three modules, expanded multi-sig set
Maturity | 2028+ | Institutional adoption, ATS registration finalization, MiCA / FCA / MAS / FSA expansion | Global multi-region, full regulatory matrix, self-sustaining ecosystem


<hr>
<h2>19. Annual Capacity Review Process</h2>
<p>Once per year (Q1, after annual financial close), the platform conducts a Capacity Review:</p>
<pre><code>ANNUAL CAPACITY REVIEW (Q1 each year)
    │
    ├─ STAGE 1: Data collection (1 week)
    │    ├─ Pull last-4-quarter usage from Datadog
    │    ├─ Pull cost from each vendor
    │    ├─ Pull issuer/investor/volume metrics from internal DB
    │    └─ Pull incident count and severity distribution
    │
    ├─ STAGE 2: Analysis (1 week)
    │    ├─ For each component in §4–§14:
    │    │    ├─ Compare YoY actual vs. phase target
    │    │    ├─ Identify components above/below trajectory
    │    │    └─ Flag components approaching phase ceiling
    │    └─ Compute next-year capacity envelope
    │
    ├─ STAGE 3: Planning (2 weeks)
    │    ├─ Engineering capacity allocation per component
    │    ├─ Vendor contract renegotiation (if scale tier change)
    │    ├─ Audit firm engagement letters
    │    └─ Insurance coverage review
    │
    ├─ STAGE 4: Approval (1 week)
    │    ├─ Chairman &amp; CTO review
    │    ├─ Sole-director resolution if budget exceeds threshold
    │    └─ Legal Counsel sign-off on regulatory impact
    │
    └─ STAGE 5: Documentation
         ├─ Update this wiki page with new targets
         ├─ Update Infrastructure Overview §15 roadmap
         └─ File annual capacity report in document register
</code></pre>
<blockquote>
<p><strong>Why annual rather than quarterly.</strong> Capacity decisions involve vendor contract negotiations (typically annual cycles), audit firm engagement letters (annual), insurance renewals (annual), and major infrastructure migrations (typically 6+ months from planning to execution). Quarterly review would generate noise without actionability. The annual cadence is calibrated to vendor cycles. Off-cycle adjustments are handled by trigger events (§17), not by scheduled reviews.</p>
</blockquote>
<hr>
<h2>20. References</h2>
<ul>
<li>[1] Brendan Burns. <em>Designing Distributed Systems: Patterns and Paradigms for Scalable, Reliable Services.</em> O'Reilly, 2018 — phase-based capacity planning principles for distributed infrastructure.</li>
<li>[2] Whitepaper V8 Section 13 — Roadmap. Q3 2026 mainnet launch target; infrastructure scaling table (§13.8.2).</li>
<li>[3] Regulation (EU) 2023/1114 of the European Parliament and of the Council on Markets in Crypto-Assets (MiCA), entered into force June 30, 2023 with full application December 30, 2024.</li>
<li>[4] Regulation (EU) 2016/679 (GDPR), Article 44 — General principle for transfers; data residency obligations.</li>
<li>[5] RWA Tokens Testing Guide — load testing target of 600 TPS sustained.</li>
<li>[6] National Association of Counties (NACo). <em>County Government Database.</em> 3,069 county-equivalents in the United States as of 2024; ~70% maintain digital recorder offices.</li>
<li>[7] Securities Exchange Act of 1934, §17A, 15 U.S.C. §78q-1; Rule 17Ad-7 — 7-year retention of transfer-agent records.</li>
<li>[8] AICPA. <em>Cyber Insurance Coverage Guidance for Financial Services Firms.</em> 2024 — institutional benchmarks for cyber + D&amp;O + E&amp;O coverage.</li>
<li>[9] V11 consolidated no-action letter to SEC Division of Trading and Markets — Position I (CEDEX as non-exchange AMM trading venue), Position II (Empire Stock Transfer as qualified custodian), Position III (liquidity provider status).</li>
<li>[10] Quantstamp, Halborn, OtterSec — independent smart contract security audit firms engaged for <code>rwa_transfer_hook</code>, <code>rwa_amm</code>, and <code>rwa_oracle_aggregator</code> audit attestations.</li>
<li>[11] U.S. Geological Survey. <em>2022 Final List of Critical Minerals.</em> 87 Fed. Reg. 10381 (Feb. 24, 2022).</li>
<li>[12] 31 CFR Part 800 — CFIUS regulations, §800.302 (covered transactions).</li>
<li>[13] Whitepaper V8 §13.4 — Infrastructure Preparation timeline; load test capacity targets.</li>
</ul>
<hr>
<h2>Related Documentation</h2>
<ul>
<li><a href="https://claude.ai/chat/Infrastructure-Overview">Infrastructure Overview</a> — Component-level architecture and Q3 2026 / Q4 2026–Q1 2027 / 2027+ roadmap</li>
<li><a href="https://claude.ai/chat/Network-Configuration">Network Configuration</a> — Module overlay endpoints, RPC config, multi-sig addresses</li>
<li><a href="https://claude.ai/chat/Priority-Governance">Priority Governance</a> — Multi-sig signer model, governance proposal types</li>
<li><a href="https://claude.ai/chat/Incident-Response-Playbook">Incident Response Playbook</a> — P0–P3 severity (matched in this document's risk register)</li>
<li><a href="https://claude.ai/chat/AI-IDOS-Module">AI IDOS Module</a> — Layer 9 component scale characteristics</li>
<li><a href="https://claude.ai/chat/Compliance-Integration-Guide">Compliance Integration Guide</a> — Module-specific compliance requirements that drive overlay scale</li>
<li><a href="https://claude.ai/chat/Tokenomics-Deep-Dive">Tokenomics Deep Dive</a> — GROO bonding curve and graduation triggers (referenced in §17)</li>
</ul>
<hr>
<p><em>RWA Tokens Scale Items · Groovy Company, Inc. · CIK 1499275 · Wyoming · Confidential</em></p></body></html># RWA Tokens Scale Items

**Component-Level Scale Roadmap · Phase Targets · Bottleneck Analysis · Triggers · Cost Trajectory**

Granular scale specifications for every component of the RWA Tokens platform, organized by category and indexed against four growth phases (Genesis → Bootstrap → Growth → Maturity). Where Infrastructure Overview §15 provides the timeline-by-quarter view, this document provides the **component-by-component view** — what each piece of the platform must support at each phase, what triggers promotion between phases, and what the cost trajectory looks like.

> **Why this matters as a separate document.** Scale planning at component granularity is what distinguishes infrastructure that survives platform growth from infrastructure that fails at predictable inflection points. A "we'll scale when needed" posture produces emergency migrations under incident conditions. Documenting each component's phase targets in advance — RPC capacity, oracle throughput, module overlay processing, audit cadence, governance signer count — produces a deliberate growth path where capacity expansion is planned, budgeted, and tested before being needed [1].

---

## Table of Contents

1. Scale Philosophy
2. Phase Definitions
3. Scale Categories Overview
4. Compute & Infrastructure
5. Blockchain & RPC
6. Geographic Distribution
7. Issuer Pipeline
8. Trading Volume
9. Investor Pool
10. Audit & Compliance
11. Governance
12. AI / IDOS Module
13. Module-Specific Scale (M1 / M2 / M3)
14. Monitoring & Observability
15. Team Scale
16. Cost Trajectory
17. Scale Triggers
18. Risk Register Per Phase
19. Annual Capacity Review Process
20. References

---

## 1. Scale Philosophy

Five principles drive scale planning:

**1. Phase-based, not continuous.** Scale targets are bound to four named phases (Genesis, Bootstrap, Growth, Maturity) tied to platform milestones. Continuous-scaling models work for stateless web applications; they do not work for regulated financial infrastructure where audit cadence, governance proposals, and regulatory filings operate on quarterly or annual cycles. Phase-based planning aligns scale work with these existing cycles.

**2. Capacity ahead of demand.** Each phase target is sized for peak demand of the *current* phase, not the next phase — but every component has a documented promotion path to the next phase that can be triggered before the current phase saturates. The institutional failure mode is hitting a capacity ceiling under live trading load; the architectural mitigation is provisioning the *next* phase's expansion before the *current* phase's ceiling is approached.

**3. Independent component scaling.** Different components scale on different curves. M2 FIRPTA queue volume scales with new real-estate issuer onboarding (slow, weekly cadence). CEDEX trading throughput scales with platform adoption (fast, daily cadence). Cross-module-equivalence test execution scales with PR volume (linear with engineering headcount). Each component has its own scale curve; the platform does not have a single "scale factor."

**4. Cost-aware, not cost-blind.** Every scale target carries a cost implication. RPC at $2K/month at Genesis becomes $80K+/month at Maturity if naively scaled — but smart provisioning (caching, request batching, dedicated RPC at scale-break point) can keep growth sub-linear. Documented cost trajectory (§16) prevents surprise budget excursions.

**5. Auditable.** Scale decisions are documented, dated, and reviewed annually (§19). A regulator asking "why did Groovy Company provision 200K database TPS when peak demand at the time was 30K TPS?" can read the documented scale-planning rationale rather than inferring intent.

---

## 2. Phase Definitions

| Phase | Period | Defining Milestone | Operational Mode |
|---|---|---|---|
| **Genesis** | Q3 2026 | Mainnet launch [2] | Single primary region (US East), single backend instance, foundational issuer cohort |
| **Bootstrap** | Q4 2026 – Q1 2027 | First 10 ST22 issuers live, Kubernetes migration | Active-active US East + US West, horizontal scaling enabled, dedicated database cluster |
| **Growth** | 2027 – 2028 | $500M+ cumulative trading volume; SOC 2 Type II completed | Multi-region (US + EU), expanded issuer set across all three modules, expanded multi-sig set |
| **Maturity** | 2028+ | Institutional adoption, ATS registration finalization, MiCA / FCA / MAS / FSA expansion | Global multi-region, full regulatory matrix, self-sustaining ecosystem |

> **Why these specific phase boundaries.** Phase boundaries are tied to events that materially change the platform's operational profile, not to arbitrary calendar dates. Genesis ends when single-region single-instance becomes a bottleneck (i.e., when issuer onboarding velocity makes manual ops untenable). Bootstrap ends when geographic latency from a single time zone becomes a competitive disadvantage. Growth ends when domestic-only is a regulatory limitation. Each transition is event-driven, with rough date windows for planning purposes.

---

## 3. Scale Categories Overview

| Category | Primary Driver | Phase Curve |
|---|---|---|
| Compute & Infrastructure | Trading volume + issuer onboarding | Stepwise (per phase) |
| Blockchain & RPC | Trading volume + oracle reads | Linear with volume |
| Geographic Distribution | Investor latency + regulatory residency | Stepwise (per phase) |
| Issuer Pipeline | Module-specific onboarding velocity | Linear with sales velocity |
| Trading Volume | Platform adoption | Exponential early, linear at maturity |
| Investor Pool | Marketing efficacy + ST22 launch cadence | Linear with launches |
| Audit & Compliance | Code volume + regulatory cadence | Stepwise (annual) |
| Governance | Operational maturity + decentralization timeline | Stepwise (per phase) |
| AI / IDOS Module | Issuer universe + module count | Linear with universe size |
| Module-Specific Scale | Per-module issuer adoption | Independent per module |
| Monitoring & Observability | Service count + log volume | Linear with service count |
| Team | Component count + audit relationships | Sub-linear (capability lock-in via process) |

---

## 4. Compute & Infrastructure

| Component | Genesis | Bootstrap | Growth | Maturity |
|---|---|---|---|---|
| **Backend API instances** | 1 | 3–5 (auto-scaling) | 10–20 | 50+ |
| **Frontend instances** | 1 | 2–3 (CDN-fronted) | 5–10 (multi-region) | 20+ (global) |
| **Oracle relay instances** | Colocated with backend | Dedicated (3–5 relays) | Per-region (5×N regions) | Per-region per-relay (full mesh) |
| **Module overlay services (per module)** | Colocated with backend | Dedicated (1 per service) | 2–3 per service (HA) | Auto-scaling per region |
| **Database TPS capacity** | 10K | 50K | 200K | 1M+ |
| **Object storage** | 100 GB | 1 TB | 10 TB | 100 TB+ |
| **Compute orchestration** | Direct (Docker on Droplet) | Kubernetes (single cluster) | Kubernetes (multi-region) | Kubernetes federation |

> **Why backend goes from 1 instance to 50+ across the lifecycle.** A single backend at Genesis is sufficient for foundational trading load (~10 ST22 issuers, hundreds of investors). Bootstrap demands horizontal redundancy for uptime SLA (custody relay 99.95% requires multi-instance behind a load balancer). Growth demands multi-region for sub-100ms latency to global investors. Maturity demands edge-presence comparable to traditional financial infrastructure. The 50× scale-out is gradual; each phase justifies the next.

> **Why database TPS targets are 10K → 1M+.** These are *capacity* targets, not load targets — provisioning 10× peak demand at each phase means a single hot-trading day cannot saturate. Solana's on-chain ledger is the authoritative record; the platform's database is for query acceleration, audit trail, and module overlay state. At maturity, 1M+ TPS supports per-issuer real-time analytics on every CEDEX trade across the full target universe.

---

## 5. Blockchain & RPC

| Component | Genesis | Bootstrap | Growth | Maturity |
|---|---|---|---|---|
| **Helius RPC capacity** | 500 req/sec | 2,000 req/sec | 10,000 req/sec | 50,000+ req/sec |
| **Helius sendTx capacity** | 100 tx/sec | 400 tx/sec | 2,000 tx/sec | 10,000+ tx/sec |
| **Triton failover capacity** | Same as Helius | Same as Helius | Independent capacity | Independent capacity |
| **WebSocket subscriptions** | 1,000 concurrent | 10,000 | 100,000 | 1M+ |
| **Jito MEV bundle submission rate** | As needed | As needed | Always-on | Always-on (multi-region) |
| **Self-hosted RPC evaluation** | No | No | Re-evaluate | Possible (per §11 Infra Overview) |
| **RPC monthly cost (estimated)** | $2K | $8K | $30K | $80K+ |

> **Why self-hosted RPC stays "no" through Growth phase.** Per Infrastructure Overview §11, self-hosted RPC requires $2K+/month per node + dedicated SRE headcount. Even at Growth phase RPC volume ($30K/month for managed), self-hosting two redundant clusters runs $4K+/month plus an SRE — strictly worse economics. Self-hosted evaluation triggers when (a) managed RPC fees exceed ~$50K/month sustained, (b) latency to managed providers becomes a competitive disadvantage, or (c) regulatory requirements force on-premise validators. None of these apply through Growth phase.

> **Why WebSocket subscriptions scale to 1M+ at Maturity.** Each connected investor wallet maintains a WebSocket subscription to its mints (real-time price + holding-period updates). At Maturity with 100,000+ active investors holding ~10 ST22 mints each, peak concurrent subscriptions approach 1M. Scaling beyond requires the Bootstrap-phase Kubernetes deployment with WebSocket session affinity and dedicated WebSocket pods.

---

## 6. Geographic Distribution

| Component | Genesis | Bootstrap | Growth | Maturity |
|---|---|---|---|---|
| **Production regions** | 1 (US East) | 2 (US East + US West) | 4 (US East + US West + EU + APAC) | 8+ (global) |
| **Oracle relay regions** | 1 | 2 | 4 | Per-region full mesh |
| **CDN edge presence** | Cloudflare auto-distributed | Same | Same + edge compute | Edge compute + on-premise edge in select regions |
| **Cross-region failover** | Manual | Automated | Active-active | Active-active multi-cloud |
| **Latency targets (P95)** | <500ms (US) | <300ms (US/CA) | <200ms (US/EU/CA/APAC) | <100ms (global) |
| **Regulatory residency** | US only | US + Canada | US + EU + UK + Singapore | Full international matrix |

> **Why latency targets matter for a regulated platform.** Investor experience on a non-real-time-trading platform (regulated securities, not crypto-style HFT) is bounded by network latency, not engine throughput. Sub-200ms order placement keeps the platform competitive with traditional brokerage UX. Sub-100ms at Maturity matches institutional-grade market data feeds. Latency floor is set by Solana finality (~400ms) — the platform optimizes everything *above* that floor.

> **Why regulatory residency follows geography.** EU expansion at Growth phase requires MiCA compliance [3]; data residency requirements under GDPR Article 44 [4] mean European investor data must be processed in EU regions. Singapore (MAS) and Japan (FSA) have similar residency expectations. The geographic expansion roadmap is driven by regulatory addressability, not raw platform demand.

---

## 7. Issuer Pipeline

| Component | Genesis | Bootstrap | Growth | Maturity |
|---|---|---|---|---|
| **Active ST22 mints** | 5–10 | 50 | 500 | 5,000+ |
| **New mints per month** | 1–2 | 5–10 | 30–50 | 100+ |
| **Module distribution** | M1-only | M1 + M2 pilot | M1 + M2 + M3 | All three at scale |
| **Empire onboarding capacity** | 10 issuers/quarter | 30 issuers/quarter | 100 issuers/quarter | 300+ issuers/quarter |
| **Module overlay processing (per service)** | 5 issuers/week | 20/week | 100/week | 500+/week |
| **Issuer onboarding lead time** | 8–12 weeks | 6–8 weeks | 4–6 weeks | 2–4 weeks |

> **Why issuer onboarding lead time *decreases* with scale.** Counter-intuitive but architectural: at Genesis, every issuer onboarding involves bespoke legal review, manual KYB at Empire, and individual hand-holding through the Certificate of Designation filing. As the platform scales, this work compresses into reusable templates (Empire's automated KYB pipeline, IDOS-driven pre-qualification, NRS 92A.105 conversion templates for M2). Maturity-phase 2-week lead time is achievable only because the prior phases have built the templates that make it routine.

---

## 8. Trading Volume

| Metric | Genesis | Bootstrap | Growth | Maturity |
|---|---|---|---|---|
| **Daily CEDEX volume** | $1M–$5M | $20M–$50M | $200M–$500M | $1B+ |
| **CEDEX TPS (sustained)** | 100 | 600 (load-tested target [5]) | 5,000 | 50,000+ |
| **CEDEX TPS (peak)** | 500 | 2,000 | 20,000 | 200,000+ |
| **Order types** | Market only | Market + limit (v1.5) | + stop, conditional | + dark pool eval |
| **Settlement throughput (USDC/PYUSD)** | Limited by Solana finality (~400ms) | Same | Same + batched settlement | Same + L2 evaluation |
| **Annualized volume** | $500M | $10B | $100B | $500B+ |

> **Why 600 TPS sustained at Bootstrap.** Per Whitepaper §13.4 [2], the load-testing target is 600 TPS sustained — not because peak load demands it (peak is ~2,000 TPS), but because sustained 600 TPS represents the thermal envelope at which *every* component (RPC, oracle relays, database, monitoring stack) holds within latency SLAs continuously rather than peak-bursting and recovering. Continuous capacity is the institutional metric; peak capacity is the marketing metric.

---

## 9. Investor Pool

| Component | Genesis | Bootstrap | Growth | Maturity |
|---|---|---|---|---|
| **Active accredited wallets (Empire-verified)** | 500–1,000 | 5,000–10,000 | 50,000+ | 500,000+ |
| **KYC/KYB processing throughput (Empire)** | 50/week | 200/week | 1,000/week | 5,000+/week |
| **Wallet-to-mint associations** | 1,000 | 50,000 | 500,000 | 5M+ |
| **Investor notification delivery rate (peak)** | 1,000/hour | 10,000/hour | 100,000/hour | 1M+/hour |
| **Geographic distribution (US/non-US)** | 95% / 5% | 80% / 20% | 60% / 40% | 50% / 50% |

> **Why notification delivery scales aggressively.** New ST22 mint announcements produce a notification surge — every investor with relevant wallet behavioral profile (per AI Module §15) receives a targeted notification within the first 72 hours of mint launch. Peak notification rate is bounded by transactional email infrastructure (Postmark/SendGrid tier) rather than platform internals. 1M/hour at Maturity matches institutional broadcast capability.

---

## 10. Audit & Compliance

| Component | Genesis | Bootstrap | Growth | Maturity |
|---|---|---|---|---|
| **Smart contract audit firms engaged** | 3 (Quantstamp, Halborn, OtterSec) | 3 (annual recurring) | 4 (+1 emerging) | 5+ (rotating) |
| **Certora invariant suite** | 6 (E.1–E.6) | 6 (continuous re-verification) | 8–10 (expanded) | 12+ (full property coverage) |
| **Penetration testing cadence** | Pre-launch | Quarterly | Continuous (red team) | Continuous + annual external |
| **Bug bounty pool** | $100K | $250K | $1M | $10M+ |
| **SOC 2 status** | Type II audit window opens | Type II issued | Type II + ISO 27001 | Type II + ISO 27001 + ISMS recurring |
| **SEC EDGAR filings cadence** | Initial Form D + 8-K as needed | 10-K + quarterly 10-Q | Same | Same + ATS registration filings |
| **CFIUS pre-screen scope** | Not active (M3 not live) | Active | Continuous | Real-time integration |
| **Internal compliance reviews** | Pre-launch | Monthly | Bi-weekly | Continuous |

> **Why bug bounty grows from $100K to $10M+.** The economic principle is asymmetric incentive: a vulnerability that could be exploited for $X damage should be discoverable for ~$X bounty. At Genesis, total platform value-at-risk is ~$10M (foundational liquidity + 5-10 issuer caps); a $100K bug bounty is ~1% of VaR — high enough to attract serious security researchers, low enough to be operationally fundable. At Maturity with $500B+ annualized volume and proportional VaR, $10M bounty maintains the ratio. **The bounty is not generosity — it is structural defense economics.**

> **Why audit firm count grows but slowly.** Three concurrent firms (Quantstamp, Halborn, OtterSec) at Genesis is the maximum useful concurrency — beyond this, audit findings start overlapping and the marginal value of an additional firm declines. The Growth-phase fourth firm reflects the entry of an emerging audit firm with novel methodology (e.g., a firm specializing in MEV attack patterns on Solana). Maturity rotation reflects long-term audit hygiene — the same firm reviewing the same code across years develops blind spots.

---

## 11. Governance

| Component | Genesis | Bootstrap | Growth | Maturity |
|---|---|---|---|---|
| **Multi-sig signers (Upgrade Authority)** | 5-of-9 | 5-of-9 | 7-of-13 (expanded) | 9-of-15 (institutional) |
| **Geographic distribution** | ≥5 jurisdictions | ≥5 jurisdictions | ≥7 jurisdictions | ≥9 jurisdictions |
| **Multi-sig signers (Parameter Authority)** | 3-of-5 | 3-of-5 | 4-of-7 | 5-of-9 |
| **Timelock duration (parameter)** | 48h | 48h | 48h | 48h (unchanged — not scaled) |
| **Timelock duration (upgrade)** | 48h | 48h | 72h (extended) | 72h |
| **Governance proposal volume (per quarter)** | 1–2 | 5–10 | 20–30 | 50+ |
| **GROO governance activation** | Not active | Not active | Active (2028+) | Full delegation |

> **Why multi-sig signer count expands rather than shrinks at Maturity.** Decentralization in regulated infrastructure has different priorities than decentralization in permissionless protocols. At Genesis, 5-of-9 with ≥5 jurisdictions is sufficient for geographic adversary resistance. At Maturity, 9-of-15 with ≥9 jurisdictions provides resistance against coordinated state-level pressure (e.g., a single nation-state sanctions action affecting multiple signers cannot reach quorum). The expansion is driven by adversary-model evolution, not by organizational growth alone.

> **Why timelock duration *grows* for upgrades but stays constant for parameters.** Parameter adjustments are bounded (within hardcoded ranges per Priority Governance §4) — observation window for malicious parameter change is sufficient at 48h regardless of platform size. Program upgrades have unbounded code-change scope; longer observation windows at higher value-at-risk give independent auditors more time to verify the proposed binary against the audit attestation.

---

## 12. AI / IDOS Module

| Component | Genesis | Bootstrap | Growth | Maturity |
|---|---|---|---|---|
| **Issuer universe coverage (M1)** | 15K OTC | 15K OTC | 25K (+ NASDAQ/AMEX/TSX) | 50K+ (global) |
| **Issuer universe coverage (M2)** | Limited (US CRE pilot) | 50K SPEs | 500K+ properties | 5M+ properties |
| **Issuer universe coverage (M3)** | Limited (USGS list) | Full USGS list (87 Fed. Reg. 10381) | + non-US allies | + global critical minerals |
| **EDGAR pipeline parallelism** | 1 worker | 4 workers | 16 workers | 64+ workers |
| **IDOS recompute cadence** | 24h full universe | 6h full universe | 1h full universe | Real-time per-event |
| **Wallet behavioral profiling refresh** | 6h | 6h + event-driven | 1h + event-driven | Real-time |
| **Model retraining cadence** | Quarterly | Monthly | Bi-weekly | Continuous (with A/B promotion) |
| **GROO burns per AI operation** | Per AI-IDOS-Module §18 | Same | Same | Same — burns scale with usage |

> **Why IDOS recompute cadence accelerates.** At Genesis with 15K-issuer universe, full recompute is a few hours of compute — overnight (24h cycle) is fine. At Bootstrap with overlay services and module-specific scoring, recompute pressure increases. At Maturity with 5M+ properties (M2) plus full critical-minerals coverage (M3) plus global equities (M1), real-time per-event recompute is the only way to keep IDOS fresh — driven by event streams from EDGAR, OTC Markets, USGS, MSHA, county recorders, etc.

---

## 13. Module-Specific Scale

### 13.1 Module 1 (Equities)

| Component | Genesis | Bootstrap | Growth | Maturity |
|---|---|---|---|---|
| OTC Markets API polling rate | 15-min | 5-min | 1-min | Real-time stream |
| EDGAR RSS subscription bandwidth | 1 stream | 1 stream | 1 stream + EFTS | Multi-stream + EFTS |
| Active M1 issuer mints | 5–10 | 50 | 500 | 5,000+ |
| Module 1 IDOS scoring throughput | 15K issuers / 24h | 15K / 6h | 25K / 1h | 50K+ real-time |

### 13.2 Module 2 (Real Estate)

| Component | Genesis | Bootstrap | Growth | Maturity |
|---|---|---|---|---|
| Active M2 SPE issuer mints | 0 (pilot) | 5–10 | 100 | 1,000+ |
| FIRPTA queue throughput | N/A | 10/week | 100/week | 1,000+/week |
| NRS 92A.105 conversion validations | N/A | 5/week | 50/week | 500+/week |
| Title insurance bridge polling | N/A | 24h | 6h | 1h + event |
| County recorder API integrations | N/A | 5 counties | 50 counties | 500+ counties |

### 13.3 Module 3 (CORECM)

| Component | Genesis | Bootstrap | Growth | Maturity |
|---|---|---|---|---|
| Active M3 issuer mints | 0 (CFIUS pre-flight build-out) | 5–10 | 50 | 500+ |
| CFIUS UBO graph depth supported | 1-hop | 2-hop | 3-hop | 3-hop + iterative |
| USGS classifier coverage | 50 critical minerals | Full 50 + extensions | Global allies' lists | Global comprehensive |
| MSHA POV monitor cadence | 24h | 6h | 1h | Real-time |
| EAR/ITAR ECCN classifications | Manual review | Semi-automated | Automated + review | Real-time + audit |

> **Why M3 starts at 0 active mints at Genesis.** Module 3 (CORECM) has the highest pre-flight regulatory load — CFIUS, USGS classification, EAR/ITAR, MSHA Pattern of Violations, and DPA Title III all need to be operational before a single M3 ST22 can launch. Genesis-phase resources are concentrated on M1 (the established market) plus M2 pilot (the immediate addressable market). Bootstrap launches M3 once CFIUS pre-screen is fully tested. **Sequencing reduces concurrent regulatory complexity at launch — a single failure mode in any one module would not threaten the entire platform.**

> **Why M2 county recorder integrations scale 10× from Bootstrap to Growth.** Real estate is jurisdictionally fragmented — US has ~3,000+ county recorders [6], each with a different API (or no API at all, requiring screen-scraping). Genesis-phase 5-county pilot is enough to validate the title insurance bridge architecture. Growth-phase 50 counties cover ~60% of US commercial real estate by transaction value. Maturity-phase 500+ counties cover ~95%. Each integration is engineering work measured in days — the scale curve is engineering velocity, not technical capability.

---

## 14. Monitoring & Observability

| Component | Genesis | Bootstrap | Growth | Maturity |
|---|---|---|---|---|
| **Datadog log ingestion** | 10 GB/day | 100 GB/day | 1 TB/day | 10 TB+/day |
| **Custom metric cardinality** | 1K series | 10K series | 100K series | 1M+ series |
| **PagerDuty escalation policies** | 4 (P0–P3) | 8 (per-service) | 20+ (per-service per-region) | 50+ (full granularity) |
| **Dashboard count** | 5 | 25 | 100+ | 500+ |
| **Synthetic check coverage** | Public endpoints | + internal critical paths | + per-module overlay | Full coverage |
| **Log retention (hot)** | 30 days | 60 days | 90 days | 180 days |
| **Log retention (cold)** | 1 year | 2 years | 5 years | 7+ years (per BSA / §17A) |

> **Why log retention scales to 7 years.** Securities Exchange Act §17A and Rule 17Ad-7 [7] require 7-year retention of transfer-related records. Operational logs that touch transaction processing fall under this requirement. Genesis-phase 1-year hot+cold retention is below this floor — the gap is closed through Bootstrap's 2-year, Growth's 5-year, and Maturity's 7-year+ as data volume justifies cold-storage scaling. The platform must reach §17A retention before it can claim institutional-grade compliance.

---

## 15. Team Scale

| Role | Genesis | Bootstrap | Growth | Maturity |
|---|---|---|---|---|
| **Engineering** | Frank + Jhony (CTO-level) | + 3–5 engineers | + 10–15 engineers | + 30–50 engineers |
| **Operations** | Operations team (small) | + 2 SRE | + 5 SRE multi-region | + 10–20 SRE global |
| **Compliance** | Legal Counsel | + Compliance Officer | + Multiple regional Compliance Officers | + Full compliance team |
| **Security** | (combined with Eng) | + Dedicated security engineer | + Security team (3–5) | + CISO + team |
| **Audit relationships** | 3 firms | 3 + Certora | 4 firms | 5+ rotating |
| **Headcount total (estimate)** | 5–8 | 15–25 | 50–80 | 150+ |

> **Why team scale lags platform scale (sub-linear).** This is the inverse of the conventional startup growth curve — most platforms hire ahead of capability. RWA Tokens deliberately hires *after* capability is locked in via documented process. Each Genesis-phase capability (Transfer Hook deployment, Empire integration, oracle relay operations) is documented in runbooks (Incident Response Playbook, Deployment Guide, Oracle Integration Guide) before being delegated to additional headcount. The result: a 30-engineer team at Growth phase performs the same volume of compliance-critical work as a 100-engineer team at a less disciplined platform. **Process before headcount, not headcount before process.**

---

## 16. Cost Trajectory

Estimated infrastructure + compliance + audit costs per phase (USD, monthly):

| Cost Category | Genesis | Bootstrap | Growth | Maturity |
|---|---|---|---|---|
| **DigitalOcean (compute + storage)** | $2K | $15K | $100K | $500K+ |
| **Helius/Triton RPC** | $2K | $8K | $30K | $80K+ |
| **Cloudflare (CDN + WAF)** | $500 | $2K | $10K | $50K+ |
| **Datadog + PagerDuty** | $1K | $5K | $30K | $150K+ |
| **Empire Stock Transfer (ST22 program)** | (per-issuer fee) | (per-issuer fee) | (per-issuer fee) | (per-issuer fee) |
| **Audit firms (annualized monthly)** | $25K | $40K | $80K | $150K+ |
| **Certora subscription** | $3K | $5K | $10K | $20K+ |
| **Bug bounty pool reserve** | (one-time $100K) | (+$150K to $250K) | (+$750K to $1M) | (+$9M+ to $10M) |
| **Insurance (cyber + D&O + E&O)** | $5K | $15K | $50K | $200K+ |
| **TOTAL monthly burn (excl. salaries)** | ~$40K | ~$90K | ~$310K | ~$1.15M+ |

> **Why insurance scales aggressively.** Cyber insurance + D&O (directors and officers) + E&O (errors and omissions) is priced as a function of value-at-risk and history. A pre-launch platform with no claims history pays Genesis-phase $5K/month. A maturity-phase platform with $500B+ annualized volume and a multi-year claims-free history pays $200K+/month — a small fraction of VaR but a hard requirement for institutional counterparties. Coverage targets at Maturity: $50M cyber + $50M D&O + $25M E&O minimum [8].

> **Why audit costs scale less aggressively than other components.** Audit work is inherently human-intensive and the audit firms themselves do not scale linearly with platform value. The same 3-firm engagement that audits Genesis-phase 5 programs audits Bootstrap-phase 6 programs (after CEDEX v1.5 ships) and Growth-phase 8 programs (after cross-chain Phase 1 [2]). Audit cost scales with code volume and finding remediation cycles, not with platform value.

---

## 17. Scale Triggers

Promotion between phases is event-driven. Each phase has explicit triggers that, when satisfied, justify investment in the next phase.

### Genesis → Bootstrap

| Trigger | Threshold | Action |
|---|---|---|
| Sustained CEDEX TPS | >300 sustained for 7 days | Begin Kubernetes migration |
| Backend instance CPU | >70% sustained | Provision second region |
| New mint pipeline | >2 issuers/month for 2 quarters | Hire dedicated SRE |
| Empire onboarding queue | >10 issuers backlog | Expand Empire integration capacity |

### Bootstrap → Growth

| Trigger | Threshold | Action |
|---|---|---|
| Cumulative CEDEX volume | $500M+ | Begin EU expansion (MiCA) |
| Active issuers | >20 | Expand audit firm cadence |
| Wallet count | >5,000 | Provision third region |
| Module 2 pilot success | 5+ M2 issuers live | Open M2 production tier |
| Module 3 readiness | CFIUS pre-screen production-ready | Open M3 production tier |

### Growth → Maturity

| Trigger | Threshold | Action |
|---|---|---|
| Annualized volume | $50B+ | Begin ATS registration evaluation |
| Geographic distribution | 4+ regions live, 40%+ non-US wallets | Begin APAC expansion |
| Audit history | 3+ years clean Type II | Begin ISO 27001 + insurance scaling |
| Governance proposal volume | >20/quarter | Expand multi-sig set |
| GROO bonding curve graduation | (Per Tokenomics §X — not yet documented) | Activate GROO governance pathway |

---

## 18. Risk Register Per Phase

Each phase has dominant risks that scale planning must address:

### Genesis Risks

| Risk | Mitigation |
|---|---|
| Single-region failure | Manual failover documented, RTO 8–24h |
| Custody relay outage | 99.95% SLA + colocation + hot-standby failover relay |
| First-mover regulatory inquiry | V11 no-action letter pending [9]; documented response plan |
| Audit finding pre-launch | Three concurrent audit firms with remediation gate [10] |

### Bootstrap Risks

| Risk | Mitigation |
|---|---|
| Kubernetes migration regression | A/B traffic shift, full rollback capability |
| Multi-region split-brain | Active-active with Solana-as-source-of-truth |
| Module overlay service contention (M2 FIRPTA queue) | Dedicated service; horizontal scaling at trigger |
| Bug bounty exhaustion | Pool replenishment cadence quarterly |

### Growth Risks

| Risk | Mitigation |
|---|---|
| EU regulatory mismatch | MiCA compliance built-in; legal counsel per region |
| Cross-region latency divergence | Per-region oracle relays; latency budgets in monitoring |
| Module-specific concentration risk (e.g., M3 single-issuer tail event) | CFIUS selective Control 42 protocol |
| Auditor capture | 4-firm engagement with rotating scope |

### Maturity Risks

| Risk | Mitigation |
|---|---|
| Coordinated state-level pressure on signers | 9-of-15 multi-sig with ≥9 jurisdictions |
| Insurance market exit | Pre-negotiated multi-carrier syndicate |
| Regulatory framework shift (post-Project Crypto era) | Active SEC/CFTC engagement; legal counsel watch |
| Talent concentration risk | Documented capability per process; sub-linear hiring discipline |

---

## 19. Annual Capacity Review Process

Once per year (Q1, after annual financial close), the platform conducts a Capacity Review:

```
ANNUAL CAPACITY REVIEW (Q1 each year)
    │
    ├─ STAGE 1: Data collection (1 week)
    │    ├─ Pull last-4-quarter usage from Datadog
    │    ├─ Pull cost from each vendor
    │    ├─ Pull issuer/investor/volume metrics from internal DB
    │    └─ Pull incident count and severity distribution
    │
    ├─ STAGE 2: Analysis (1 week)
    │    ├─ For each component in §4–§14:
    │    │    ├─ Compare YoY actual vs. phase target
    │    │    ├─ Identify components above/below trajectory
    │    │    └─ Flag components approaching phase ceiling
    │    └─ Compute next-year capacity envelope
    │
    ├─ STAGE 3: Planning (2 weeks)
    │    ├─ Engineering capacity allocation per component
    │    ├─ Vendor contract renegotiation (if scale tier change)
    │    ├─ Audit firm engagement letters
    │    └─ Insurance coverage review
    │
    ├─ STAGE 4: Approval (1 week)
    │    ├─ Chairman & CTO review
    │    ├─ Sole-director resolution if budget exceeds threshold
    │    └─ Legal Counsel sign-off on regulatory impact
    │
    └─ STAGE 5: Documentation
         ├─ Update this wiki page with new targets
         ├─ Update [Infrastructure Overview](https://claude.ai/chat/Infrastructure-Overview) §15 roadmap
         └─ File annual capacity report in document register
```

> **Why annual rather than quarterly.** Capacity decisions involve vendor contract negotiations (typically annual cycles), audit firm engagement letters (annual), insurance renewals (annual), and major infrastructure migrations (typically 6+ months from planning to execution). Quarterly review would generate noise without actionability. The annual cadence is calibrated to vendor cycles. Off-cycle adjustments are handled by trigger events (§17), not by scheduled reviews.

---

## 20. References

- [1] Brendan Burns. *Designing Distributed Systems: Patterns and Paradigms for Scalable, Reliable Services.* O'Reilly, 2018 — phase-based capacity planning principles for distributed infrastructure.
- [2] Whitepaper V8 Section 13 — Roadmap. Q3 2026 mainnet launch target; infrastructure scaling table (§13.8.2).
- [3] Regulation (EU) 2023/1114 of the European Parliament and of the Council on Markets in Crypto-Assets (MiCA), entered into force June 30, 2023 with full application December 30, 2024.
- [4] Regulation (EU) 2016/679 (GDPR), Article 44 — General principle for transfers; data residency obligations.
- [5] RWA Tokens Testing Guide — load testing target of 600 TPS sustained.
- [6] National Association of Counties (NACo). *County Government Database.* 3,069 county-equivalents in the United States as of 2024; ~70% maintain digital recorder offices.
- [7] Securities Exchange Act of 1934, §17A, 15 U.S.C. §78q-1; Rule 17Ad-7 — 7-year retention of transfer-agent records.
- [8] AICPA. *Cyber Insurance Coverage Guidance for Financial Services Firms.* 2024 — institutional benchmarks for cyber + D&O + E&O coverage.
- [9] V11 consolidated no-action letter to SEC Division of Trading and Markets — Position I (CEDEX as non-exchange AMM trading venue), Position II (Empire Stock Transfer as qualified custodian), Position III (liquidity provider status).
- [10] Quantstamp, Halborn, OtterSec — independent smart contract security audit firms engaged for `rwa_transfer_hook`, `rwa_amm`, and `rwa_oracle_aggregator` audit attestations.
- [11] U.S. Geological Survey. *2022 Final List of Critical Minerals.* 87 Fed. Reg. 10381 (Feb. 24, 2022).
- [12] 31 CFR Part 800 — CFIUS regulations, §800.302 (covered transactions).
- [13] Whitepaper V8 §13.4 — Infrastructure Preparation timeline; load test capacity targets.

---

## Related Documentation

- [Infrastructure Overview](Infrastructure-Overview) — Component-level architecture and Q3 2026 / Q4 2026–Q1 2027 / 2027+ roadmap
- [[Network Configuration](https://claude.ai/chat/Network-Configuration)](Network-Configuration) — Module overlay endpoints, RPC config, multi-sig addresses
- [[Priority Governance](https://claude.ai/chat/Priority-Governance)](Priority-Governance) — Multi-sig signer model, governance proposal types
- [[Incident Response Playbook](https://claude.ai/chat/Incident-Response-Playbook)](Incident-Response-Playbook) — P0–P3 severity (matched in this document's risk register)
- [[AI IDOS Module](https://claude.ai/chat/AI-IDOS-Module)](AI-IDOS-Module) — Layer 9 component scale characteristics
- [[Compliance Integration Guide](https://claude.ai/chat/Compliance-Integration-Guide)](Compliance-Integration-Guide) — Module-specific compliance requirements that drive overlay scale
- [[Tokenomics Deep Dive](https://claude.ai/chat/Tokenomics-Deep-Dive)](Tokenomics-Deep-Dive) — GROO bonding curve and graduation triggers (referenced in §17)

---

*RWA Tokens Scale Items · Groovy Company, Inc. · CIK 1499275 · Wyoming · Confidential*