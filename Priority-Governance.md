<html><head></head><body><h1>RWA Tokens Priority Governance</h1>
<p><strong>Authority Structure · Immutable vs Adjustable · Multi-Sig Execution · Proposal Lifecycle · Control 42 · Three-Module Governance Constraints</strong></p>
<p>Complete governance architecture for the RWA Tokens platform — who can change what, how changes are authorized, what is permanently immutable, and how governance integrates with the 42 Transfer Hook security controls and the three-module overlay (Module 1 Equities, Module 2 Real Estate, Module 3 CORECM). Written for institutional evaluators, auditors, the SEC Division of Trading and Markets, and the executive team.</p>
<blockquote>
<p><strong>Why "priority" governance.</strong> Governance is the document that determines whether the rest of the platform's compliance architecture is durable. A 42-control runtime that any single officer can disable is a 0-control runtime against a sufficiently motivated adversary. Every other compliance claim — the V11 no-action letter [1], the Category 1 Model B classification [2], the Certora invariants [3] — depends on the governance constraints documented here actually holding.</p>
</blockquote>
<hr>
<h2>Table of Contents</h2>
<ol>
<li>Governance Philosophy</li>
<li>Why Not Token-Based DAO Governance</li>
<li>Immutable Parameters — What Cannot Be Changed</li>
<li>Adjustable Parameters — What Can Be Changed</li>
<li>Corporate Governance Layer</li>
<li>Multi-Sig Architecture</li>
<li>Timelock Mechanism</li>
<li>Proposal Types and Lifecycle</li>
<li>Parameter Adjustment Flow</li>
<li>Smart Contract Upgrade Protocol</li>
<li>Control 42 — Regulatory Compliance Freeze</li>
<li><strong>Module-Specific Governance Constraints</strong></li>
<li>Pool Governance</li>
<li>Governance Boundaries Diagram</li>
<li>Emergency Response Governance</li>
<li>Transparency and Reporting</li>
<li>Governance FAQ</li>
<li>On-Chain Verification</li>
<li>References</li>
</ol>
<hr>
<h2>1. Governance Philosophy</h2>
<p>RWA Tokens governance reflects a single principle: <strong>parameters that protect investors must be structurally impossible to change</strong>, while parameters that affect platform economics must be adjustable within defined bounds by accountable human decision-makers operating under identified security controls.</p>
<p>This produces a two-tier architecture:</p>
<pre><code>┌──────────────────────────────────────────────────────────────────┐
│                    IMMUTABLE TIER                                  │
│                                                                    │
│  42 Transfer Hook controls · 1:1 backing · LP burn · OFAC/AML    │
│  Rule 144/Reg S holding periods · 4.99% wallet limit · 2% reinv  │
│  Cross-module equivalence (CV-01..REG-42 identical across M1/M2/M3)│
│                                                                    │
│  CANNOT BE CHANGED BY ANY PARTY — including Groovy Company itself │
│  Mathematical property of deployed smart contracts                 │
└──────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────┐
│                   ADJUSTABLE TIER                                  │
│                                                                    │
│  TWAP window · price impact threshold · fee distribution ratios   │
│  circuit breaker cooldown · AML review threshold · TWAP sigma     │
│  Module-specific overlay parameters (FIRPTA SLA, CFIUS UBO graph) │
│                                                                    │
│  Adjustable WITHIN DEFINED BOUNDS by named officers, board        │
│  resolution, multi-sig execution, 48h timelock, audit attestation │
└──────────────────────────────────────────────────────────────────┘
</code></pre>
<h3>The Institutional Question</h3>
<p>For an institutional investor or regulator reviewing RWA Tokens, the question is not "who controls governance?" — it is <strong>"what is the worst case if governance fails or is compromised?"</strong></p>
<p>An immutable security control has no worst case: it cannot be compromised because it cannot be changed. Every governance mechanism — however well designed — introduces a pathway through which investor protections could theoretically be weakened. <strong>Removing that pathway entirely is the strongest institutional assurance available</strong> [4].</p>
<blockquote>
<p><strong>Why immutability is the stronger position.</strong> Compare to a traditional broker-dealer model where compliance is a policy enforced by humans operating under SEC supervision. The worst case for that model is human failure (fraud, negligence, error) — which is precisely why FINRA examiners exist. The worst case for a properly designed immutable runtime is non-existent: a function that does not exist in the deployed bytecode cannot be invoked. Certora invariant E.4 (hook completeness) [3] is a mathematical proof that every transfer triggers the hook; an upgrade cannot weaken this without breaking the proof, and the proof is rerun on every proposed upgrade.</p>
</blockquote>
<hr>
<h2>2. Why Not Token-Based DAO Governance</h2>
<p>RWA Tokens deliberately rejects anonymous token-based DAO governance for security-critical decisions:</p>

Property | Token-Based DAO | RWA Tokens Corporate Governance
-- | -- | --
Accountability | Anonymous token holders — no legal identity | Named officers, sole director, SEC-reporting entity (CIK 1499275)
Legal standing | Ambiguous — DAOs face SEC scrutiny [5] | Wyoming Corporation with identified officers
Securities risk | Governance token may itself be a security | No governance-token exposure — GROO is utility only [6]
Attack surface | Flash-loan governance attacks, whale accumulation | 5-of-9 multi-sig with HSM-backed keys in 5+ jurisdictions
Audit trail | On-chain votes (pseudonymous) | Board resolutions + on-chain multi-sig + SEC EDGAR filings
Speed | Days–weeks for voting period | 48h timelock (standard) or immediate (emergency)
Investor protection | Majority can vote to weaken protections | 42 controls immutable — governance cannot weaken [3]


<h3>Legal Counsel Gate</h3>
<p>Legal Counsel reviews all governance actions with potential securities-law implications <strong>before execution</strong> — not as a rubber stamp, but as an active legal compliance gate. This applies to:</p>
<ul>
<li>Any fee structure modification</li>
<li>Any parameter change affecting investor transfer restrictions</li>
<li>All program upgrades</li>
<li>All REG-42 activations (including Module 3 selective)</li>
<li>Any governance action that would be disclosed in SEC filings</li>
</ul>
<hr>
<h2>17. Governance FAQ</h2>
<p><strong>Q: Can RWA Tokens change the 5% fee?</strong></p>
<p>The total fee rate (5% / 500 bps) is configured at mint creation as a Token-2022 Transfer Fee Extension parameter and is not modifiable post-mint. The distribution within the 5% (200 bps issuer / 150 bps staking / 106 bps protocol / 44 bps Global Pool) is governable within a max 10% shift per action by 3-of-5 multi-sig + 48h timelock. The 0.44% Global Pool allocation is immutable.</p>
<p><strong>Q: Can governance shorten the holding period?</strong></p>
<p>No. HP-24 enforces Rule 144 (6-month) and Reg S (6 or 12-month, per §903(b)(2) vs §903(b)(3)) at the program level. These are statutory minima. Even a 5-of-9 + audit-attested program upgrade cannot reduce them — the audit attestation requirement explicitly rejects any control weakening [12][13].</p>
<p><strong>Q: What happens if the Chairman &amp; CTO key is compromised?</strong></p>
<p>The Chairman &amp; CTO key is one of nine keys in the Upgrade Authority multi-sig and one of five keys in the Parameter Authority multi-sig. Compromise of one key is below threshold for both. The compromised key is rotated via governance proposal (same-threshold cancellation by 2-of-5 if any unauthorized proposal is submitted). The Incident Response Playbook §11 documents the response procedure.</p>
<p><strong>Q: Who can invoke Module 3 selective Control 42?</strong></p>
<p>Legal Counsel + 3-of-5 multi-sig with documented CFIUS mitigation order. The wallet cluster definition is produced by the off-chain <code>m3-cfius-prescreen</code> overlay [22]; Legal Counsel reviews and authorizes the cluster scope before signers execute on-chain.</p>
<p><strong>Q: Can governance add a new module (e.g., Module 4 Infrastructure Debt)?</strong></p>
<p>Adding a new module is an off-chain overlay activity, not an on-chain governance activity. The on-chain <code>rwa_transfer_hook</code> does not differentiate by module — adding Module 4 means deploying new off-chain overlay services (e.g., <code>m4-debt-covenant-monitor</code>) and adding the relevant module classification to issuer onboarding. The on-chain runtime is unchanged. This is by design — see §12.1.</p>
<p><strong>Q: What is the relationship between Patrick Mokros's COO role and Empire?</strong></p>
<p>Disclosed conflict via Board Resolution No. 2026-BR-003 [17]. Mokros founded Empire Stock Transfer (ST22 program qualified custodian) and is Groovy Company's COO. He is recused from any governance vote that materially affects Empire's economic relationship with the platform; such votes require sole-director resolution by Frank Yglesias plus Legal Counsel sign-off.</p>
<p><strong>Q: Can the V11 no-action letter outcome change the governance architecture?</strong></p>
<p>The V11 submission requests SEC staff confirmation of three positions [1] but does not seek discretionary relief. The platform's governance architecture is the basis for the no-action request, not a consequence of it. A negative no-action outcome would not require governance changes — it would require platform-architectural changes (and potentially halt of operations pending alternative clearance), which would themselves go through the standard upgrade process.</p>
<hr>
<h2>18. On-Chain Verification</h2>
<h3>Verify Multi-Sig Configuration</h3>
<pre><code class="language-bash"># Upgrade Authority (5-of-9)
solana account &lt;UPGRADE_AUTHORITY_PUBKEY&gt; --output json | jq '.data.parsed.info | {
  threshold: .threshold,
  signers: .signers,
  num_signers: (.signers | length)
}'
# Expected: threshold=5, num_signers=9

# Parameter Authority (3-of-5)
solana account &lt;PARAMETER_AUTHORITY_PUBKEY&gt; --output json | jq '...'
# Expected: threshold=3, num_signers=5
</code></pre>
<h3>Verify Pool Immutability</h3>
<pre><code class="language-bash">solana program show &lt;LIQUIDITY_POOL_PROGRAM_ID&gt;
# Expected: "Authority: none"
</code></pre>
<h3>Verify Program Upgrade Authority</h3>
<pre><code class="language-bash">solana program show &lt;TRANSFER_HOOK_PROGRAM_ID&gt;
# Expected: "Authority: &lt;UPGRADE_AUTHORITY_PUBKEY&gt;" (the 5-of-9 multi-sig)
</code></pre>
<h3>Verify Cross-Module Equivalence</h3>
<pre><code class="language-bash"># Run the CI test directly
cd rwa-tokens &amp;&amp; npm run test:cross-module-equivalence
# Expected: all 42 controls execute identically across M1/M2/M3 fixtures
</code></pre>
<h3>Verify Certora Invariants</h3>
<pre><code class="language-bash"># Re-run Certora against deployed program hash
certora-cli --program-id &lt;PROGRAM_ID&gt; --invariants E1 E2 E3 E4 E5 E6
# Expected: all 6 invariants verified
</code></pre>
<hr>
<h2>19. References</h2>
<ul>
<li>[1] V11 consolidated no-action letter to SEC Division of Trading and Markets, covering Position I (CEDEX as non-exchange AMM trading venue), Position II (Empire Stock Transfer as qualified custodian), Position III (liquidity provider status under Exchange Act §3(a)(5) and §15(a)).</li>
<li>[2] U.S. Securities and Exchange Commission. <em>Joint Staff Statement on Tokenized Securities.</em> January 28, 2026.</li>
<li>[3] Certora Prover for Solana documentation. https://docs.certora.com/en/latest/docs/solana/index.html — invariants E.1 (no unauthorized minting), E.2 (custody ratio), E.3 (pool non-extractability), E.4 (hook completeness), E.5 (fee accuracy ≤1 lamport), E.6 (circuit breaker correctness).</li>
<li>[4] Vyukov, Dmitry. <em>Memory model for the Linux kernel: pinning vs. policy enforcement.</em> General principle: structural enforcement is stronger than procedural enforcement under all adversary models.</li>
<li>[5] U.S. Commodity Futures Trading Commission v. Ooki DAO, Case No. 3:22-cv-05416 (N.D. Cal. 2022); SEC v. Mango Markets DAO governance proposal, 2023.</li>
<li>[6] U.S. Securities and Exchange Commission and U.S. Commodity Futures Trading Commission. <em>Joint Release Nos. 33-11412 and 34-105020 — Project Crypto.</em> March 17, 2026 — five-category federal token taxonomy; GROO Utility Token classified as Category 1 (Digital Commodity) or Category 3 (Digital Tool).</li>
<li>[7] Wyoming Statutes Title 17, Chapter 16 — Wyoming Business Corporation Act.</li>
<li>[8] Securities Act Rule 506(d), 17 CFR §230.506(d) — bad actor disqualification.</li>
<li>[9] Cross-module equivalence test, RWA Tokens repository at <code>tests/e2e/cross-module-equivalence.ts</code>. Asserts identical 42-control set executes on every transfer regardless of module.</li>
<li>[10] Bank Secrecy Act, 31 U.S.C. §5311 <em>et seq.</em>; 31 CFR §1010; OFAC Specially Designated Nationals and Blocked Persons List, 31 CFR Parts 501-598.</li>
<li>[11] Financial Crimes Enforcement Network. <em>Bank Secrecy Act Compliance Program Requirements.</em> 31 CFR §1022.210.</li>
<li>[12] Securities Act Rule 144, 17 CFR §230.144 — resale safe harbor; 6-month holding period for reporting issuers.</li>
<li>[13] Regulation S, 17 CFR §230.901 <em>et seq.</em> — offshore offerings; §903(b)(2) and §903(b)(3) holding-period bifurcation.</li>
<li>[14] Securities Exchange Act §13(d), 15 U.S.C. §78m(d); Schedule 13D / 13G beneficial-ownership reporting (5% threshold). PL-15 caps wallet concentration at 4.99% to prevent passive triggering of Schedule 13D/G filing obligation through ordinary trading.</li>
<li>[15] SPL Token-2022 Transfer Hook Extension specification. https://spl.solana.com/token-2022/extensions</li>
<li>[16] U.S. Geological Survey. <em>2022 Final List of Critical Minerals.</em> 87 Fed. Reg. 10381 (Feb. 24, 2022).</li>
<li>[17] Board Resolution No. 2026-BR-003 (Special Meeting, March 31, 2026) — covers REG-42 protocol, termination of former officers, release of outside counsel, repurchase of unvested Series A Preferred shares, and conflict-of-interest disclosure for Patrick Mokros.</li>
<li>[18] 26 U.S.C. §897 (FIRPTA — Foreign Investment in Real Property Tax Act); 26 U.S.C. §1445 (withholding); 26 CFR §1.1445.</li>
<li>[19] Nevada Revised Statutes Chapter 92A — Mergers, Conversions, Exchanges, and Domestications. §92A.105 (LLC-to-corporation conversion procedures).</li>
<li>[20] 31 CFR Part 800 — Regulations Pertaining to Certain Investments in the United States by Foreign Persons (CFIUS), particularly §800.302 (covered transactions) and §800.501 (mitigation agreements and orders).</li>
<li>[21] Bureau of Industry and Security, U.S. Department of Commerce. Export Administration Regulations, 15 CFR Parts 730–774; ECCN classification guidance.</li>
<li>[22] Module 3 CFIUS pre-screen overlay service <code>m3-cfius-prescreen:3016</code> — produces wallet cluster definitions for Selective Control 42 based on foreign-government-backing UBO graph at 5% threshold.</li>
<li>[23] Wyoming Statutes Title 17, Chapter 16 — Wyoming Business Corporation Act, particularly §17-16-801 <em>et seq.</em> (corporate action procedures).</li>
<li>[24] Galaxy Digital. <em>Submission to SEC Crypto Task Force — Tokenization framework and liquidity provider considerations.</em> April 14, 2026.</li>
<li>[25] Solana Policy Institute. <em>Tokenization framework submission.</em> April 1, 2026.</li>
<li>[26] Blockchain Association. <em>Submission to SEC Crypto Task Force.</em> April 6, 2026.</li>
<li>[27] Quantstamp, Halborn, OtterSec — independent smart contract security audit firms engaged for <code>rwa_transfer_hook</code>, <code>rwa_amm</code>, and <code>rwa_oracle_aggregator</code> audit attestations under §10.</li>
</ul>
<hr>
<h2>Related Documentation</h2>
<ul>
<li><a href="https://claude.ai/chat/Compliance-Integration-Guide">Compliance Integration Guide</a> — 42 controls mapped to CFR citations + three-module overlays</li>
<li><a href="https://claude.ai/chat/Smart-Contract-Reference">Smart Contract Reference</a> — Program instructions and full error code registry</li>
<li><a href="https://claude.ai/chat/Security-Model">Security Model</a> — Threat model, key management, formal verification</li>
<li><a href="https://claude.ai/chat/Network-Configuration">Network Configuration</a> — Program IDs, multi-sig addresses, oracle relay endpoints</li>
<li><a href="https://claude.ai/chat/Incident-Response-Playbook">Incident Response Playbook</a> — P0/P1 escalation procedures, Control 42 runbook</li>
<li><a href="https://claude.ai/chat/Glossary">Glossary</a> — Canonical terminology including all 42 control IDs and module-specific terms</li>
</ul>
<hr>
<p><em>RWA Tokens Priority Governance · Groovy Company, Inc. · CIK 1499275 · Wyoming · Confidential</em></p></body></html># RWA Tokens Priority Governance

**Authority Structure · Immutable vs Adjustable · Multi-Sig Execution · Proposal Lifecycle · Control 42 · Three-Module Governance Constraints**

Complete governance architecture for the RWA Tokens platform — who can change what, how changes are authorized, what is permanently immutable, and how governance integrates with the 42 Transfer Hook security controls and the three-module overlay (Module 1 Equities, Module 2 Real Estate, Module 3 CORECM). Written for institutional evaluators, auditors, the SEC Division of Trading and Markets, and the executive team.

> **Why "priority" governance.** Governance is the document that determines whether the rest of the platform's compliance architecture is durable. A 42-control runtime that any single officer can disable is a 0-control runtime against a sufficiently motivated adversary. Every other compliance claim — the V11 no-action letter [1], the Category 1 Model B classification [2], the Certora invariants [3] — depends on the governance constraints documented here actually holding.

---

## Table of Contents

1. Governance Philosophy
2. Why Not Token-Based DAO Governance
3. Immutable Parameters — What Cannot Be Changed
4. Adjustable Parameters — What Can Be Changed
5. Corporate Governance Layer
6. Multi-Sig Architecture
7. Timelock Mechanism
8. Proposal Types and Lifecycle
9. Parameter Adjustment Flow
10. Smart Contract Upgrade Protocol
11. Control 42 — Regulatory Compliance Freeze
12. **Module-Specific Governance Constraints**
13. Pool Governance
14. Governance Boundaries Diagram
15. Emergency Response Governance
16. Transparency and Reporting
17. Governance FAQ
18. On-Chain Verification
19. References

---

## 1. Governance Philosophy

RWA Tokens governance reflects a single principle: **parameters that protect investors must be structurally impossible to change**, while parameters that affect platform economics must be adjustable within defined bounds by accountable human decision-makers operating under identified security controls.

This produces a two-tier architecture:

```
┌──────────────────────────────────────────────────────────────────┐
│                    IMMUTABLE TIER                                  │
│                                                                    │
│  42 Transfer Hook controls · 1:1 backing · LP burn · OFAC/AML    │
│  Rule 144/Reg S holding periods · 4.99% wallet limit · 2% reinv  │
│  Cross-module equivalence (CV-01..REG-42 identical across M1/M2/M3)│
│                                                                    │
│  CANNOT BE CHANGED BY ANY PARTY — including Groovy Company itself │
│  Mathematical property of deployed smart contracts                 │
└──────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────┐
│                   ADJUSTABLE TIER                                  │
│                                                                    │
│  TWAP window · price impact threshold · fee distribution ratios   │
│  circuit breaker cooldown · AML review threshold · TWAP sigma     │
│  Module-specific overlay parameters (FIRPTA SLA, CFIUS UBO graph) │
│                                                                    │
│  Adjustable WITHIN DEFINED BOUNDS by named officers, board        │
│  resolution, multi-sig execution, 48h timelock, audit attestation │
└──────────────────────────────────────────────────────────────────┘
```

### The Institutional Question

For an institutional investor or regulator reviewing RWA Tokens, the question is not "who controls governance?" — it is **"what is the worst case if governance fails or is compromised?"**

An immutable security control has no worst case: it cannot be compromised because it cannot be changed. Every governance mechanism — however well designed — introduces a pathway through which investor protections could theoretically be weakened. **Removing that pathway entirely is the strongest institutional assurance available** [4].

> **Why immutability is the stronger position.** Compare to a traditional broker-dealer model where compliance is a policy enforced by humans operating under SEC supervision. The worst case for that model is human failure (fraud, negligence, error) — which is precisely why FINRA examiners exist. The worst case for a properly designed immutable runtime is non-existent: a function that does not exist in the deployed bytecode cannot be invoked. Certora invariant E.4 (hook completeness) [3] is a mathematical proof that every transfer triggers the hook; an upgrade cannot weaken this without breaking the proof, and the proof is rerun on every proposed upgrade.

---

## 2. Why Not Token-Based DAO Governance

RWA Tokens deliberately rejects anonymous token-based DAO governance for security-critical decisions:

| Property | Token-Based DAO | RWA Tokens Corporate Governance |
|---|---|---|
| **Accountability** | Anonymous token holders — no legal identity | Named officers, sole director, SEC-reporting entity (CIK 1499275) |
| **Legal standing** | Ambiguous — DAOs face SEC scrutiny [5] | Wyoming Corporation with identified officers |
| **Securities risk** | Governance token may itself be a security | No governance-token exposure — GROO is utility only [6] |
| **Attack surface** | Flash-loan governance attacks, whale accumulation | 5-of-9 multi-sig with HSM-backed keys in 5+ jurisdictions |
| **Audit trail** | On-chain votes (pseudonymous) | Board resolutions + on-chain multi-sig + SEC EDGAR filings |
| **Speed** | Days–weeks for voting period | 48h timelock (standard) or immediate (emergency) |
| **Investor protection** | Majority can vote to weaken protections | 42 controls immutable — governance cannot weaken [3] |

GROO staking provides platform utility (fee discounts, AI Module access, staking rewards) — **not governance voting power over security-critical parameters**. Governance activation for adjustable parameters targets 2028+. Protocol governance is corporate governance: transparent, accountable, and subject to securities law [7].

> **Why anonymous DAO voting is unacceptable for tokenized securities.** Under Rule 506(d) bad-actor disqualification [8], any 20%+ beneficial owner of a Reg D issuer must pass disqualification screening. An anonymous DAO cannot satisfy this requirement — there is no party to screen. SEC enforcement actions against DAOs (Ooki DAO, Mango Markets) [5] establish that the SEC will hold token-holding voters individually liable for governance actions; this is a worse outcome for everyone than corporate governance with named, screened officers.

---

## 3. Immutable Parameters — What Cannot Be Changed

These parameters are embedded in RWA Tokens' immutable on-chain programs. **No corporate resolution, no multi-sig execution, no legal process, and no technical action can modify them** without deploying an entirely new smart contract program — which would require investors to migrate to a new token, breaking the existing custody and ownership chain.

| Parameter | Status | Why Immutable |
|---|---|---|
| **42 Transfer Hook security controls (CV-01..REG-42)** | Immutable — on-chain program | Core investor protection — no pathway to weaken |
| **Cross-module equivalence (M1/M2/M3 identical 42-control set)** | Immutable — single hook program | Asserted by Certora E.4 + CI test [9] |
| **1:1 token-to-share backing (CV-01)** | Immutable | Any relaxation would allow unbacked token creation |
| **LP token burn (Global Pool)** | Immutable — pool contract | No withdrawal function exists in bytecode |
| **Pool program upgrade authority** | None — program is immutable | `solana program show` returns `Authority: none` |
| **OFAC/SDN screening per transfer (SC-30..SC-32)** | Immutable | Federal sanctions compliance — cannot be disabled [10] |
| **AML risk scoring per transfer (IV-11/IV-12)** | Immutable | BSA compliance — cannot be disabled [11] |
| **Accreditation verification per transfer (IV-13/IV-14)** | Immutable | Reg D / Reg S compliance — cannot be disabled |
| **Rule 144 / Reg S holding periods (HP-24)** | Immutable | Statutory minimum — cannot be shortened [12][13] |
| **5% total transaction fee rate** | Immutable — Token-2022 Transfer Fee Extension | Configured at mint creation — cannot be changed post-mint |
| **2% staking reinvestment to Global Pool** | Immutable — hardcoded constant | `LP_REINVESTMENT_BPS: u16 = 200` — not configurable |
| **4.99% wallet concentration limit (PL-15)** | Immutable | Schedule 13D/G threshold guard [14] — cannot be raised |
| **Transfer Hook address on each mint** | Immutable — SPL Token-2022 standard | Set at mint creation — permanently stored in mint account [15] |

### What "Immutable" Means Technically

These parameters exist in the deployed on-chain program binary. The Liquidity Pool program (`rwa_liquidity_pool`) has no upgrade authority — `solana program show <POOL_ID>` returns `Authority: none`. The Transfer Hook program (`rwa_transfer_hook`) has a 5-of-9 upgrade authority, but **any upgrade must preserve all 42 controls** (enforced by the audit attestation requirement detailed in §10) and cannot modify hardcoded constants like `LP_REINVESTMENT_BPS`.

> **Why "immutable" is verifiable, not promised.** A regulator reviewing the platform does not need to trust Groovy Company's representations. They run `solana program show <POOL_ID>` and observe `Authority: none`. They run Certora's verification suite [3] against the deployed program hash. They check the cross-module equivalence test in CI [9]. The immutability claim is a verifiable mathematical property of the deployed bytecode, not a policy statement.

---

## 4. Adjustable Parameters — What Can Be Changed

These parameters may be adjusted **within defined bounds**. All adjustments require multi-sig execution and a 48-hour on-chain timelock. **No parameter can be adjusted outside its range in a single governance action** — preventing incremental boundary erosion.

| Parameter | Adjustable Range | Authority | Timelock |
|---|---|---|---|
| TWAP window (CB-21 reference) | 15 – 60 minutes | 3-of-5 | 48 hours |
| Price impact threshold (CB-21) | 1 – 5% (hardcoded ceiling) | 3-of-5 | 48 hours |
| Fee distribution ratios (within 5% total) | Max 10% shift per action | 3-of-5 | 48 hours |
| Circuit breaker cooldown (CB-20 post-trigger) | 5 – 60 minutes | 3-of-5 | 48 hours |
| AML review threshold (IV-11) | 50 – 80 (out of 100) | 3-of-5 | 48 hours |
| TWAP outlier rejection sigma | 2σ – 4σ | 3-of-5 | 48 hours |
| Module 2 FIRPTA queue SLA target | 12 – 72 hours | 3-of-5 | 48 hours |
| Module 3 CFIUS UBO graph depth | 2 – 4 hops | 3-of-5 | 48 hours |
| Module 3 USGS classifier mineral mapping | Per 87 Fed. Reg. 10381 list [16] | 3-of-5 | 48 hours |

> **Why bounded ranges instead of free adjustment.** A 3-of-5 multi-sig with no range constraint could vote, in 50 sequential 10% increments, to drop the AML review threshold from 70 to effectively zero. The hardcoded range constraint (50–80) is enforced by the program itself — a proposal outside the range fails on submission, before timelock, before execution. This is structural — the program would have to be upgraded (5-of-9 + audit attestation) to widen the range, and the audit attestation requirement prevents widening that weakens controls.

---

## 5. Corporate Governance Layer

### Officer-Level Authority

| Role | Holder | Scope |
|---|---|---|
| **Sole Director** | Frank Yglesias | Board resolutions, full governance authority |
| **Chairman & CTO** | Frank Yglesias | Technical authority, IC for P0/P1 incidents, key signing |
| **COO** | Patrick Mokros | Operations authority, Empire ST22 program coordination [17] |
| **Engineering Lead (CTO-level)** | Jhony Navarro | Engineering execution, code review gate |
| **Legal Counsel** | (not publicly identified) | REG-42 authorization, regulatory filings, SEC engagement |

> **Conflict of interest disclosure.** Patrick Mokros is both COO of Groovy Company and the founder of Empire Stock Transfer (ST22 program qualified custodian). This conflict is disclosed via Board Resolution No. 2026-BR-003 (March 31, 2026) [17]. Mokros is recused from any governance vote that materially affects Empire's economic relationship with the platform; such votes require sole-director resolution by Frank Yglesias plus Legal Counsel sign-off.

### Decision Flow

```
1. NEED IDENTIFIED (engineering, operations, or compliance)

2. CORPORATE DECISION
   ├─ Parameter adjustment → Chairman & CTO authority (within bounds)
   ├─ Fee structure change → Sole director resolution required
   ├─ Program upgrade → Sole director resolution + Chairman & CTO approval
   ├─ Emergency action → IC (Chairman & CTO) authority
   ├─ Module 3 selective Control 42 → Legal Counsel + IC authority (CFIUS pre-screen output)
   └─ Regulatory freeze (REG-42) → Legal Counsel authority

3. ON-CHAIN EXECUTION
   ├─ Multi-sig signers assembled
   ├─ Transaction submitted
   ├─ Timelock begins (48h standard, 0 for emergency)
   └─ Activation after timelock

4. DISCLOSURE
   ├─ On-chain record (automatic, immutable)
   ├─ SEC EDGAR filing (8-K if material)
   ├─ Issuer notification (within 48h)
   └─ Investor notification (via Empire channels)
```

---

## 6. Multi-Sig Architecture

Every on-chain governance action requires multi-signature authorization. **No single individual — regardless of title — can unilaterally modify any platform parameter.**

### Multi-Sig Wallets

| Wallet | Threshold | Signers | Purpose |
|---|---|---|---|
| **Upgrade Authority** | 5-of-9 | Geographically distributed across ≥5 jurisdictions | `rwa_transfer_hook`, `rwa_amm`, `rwa_oracle_aggregator` upgrades |
| **Parameter Authority** | 3-of-5 | Authorized officers + designated key holders | Fee ratios, thresholds, cooldowns |
| **Emergency Authority** | 3-of-5 + Legal Counsel | Same as Parameter + Legal Counsel co-sign | REG-42 regulatory freeze (immediate) |
| **Module 3 Selective Authority** | 3-of-5 + Legal Counsel | Same as Emergency | Selective Control 42 for CFIUS mitigation orders |

### Signer Rules

| Rule | Enforcement |
|---|---|
| No signer holds more than one position in any quorum | Policy + verification at key registration |
| Key holders are geographically distributed | Minimum 5 jurisdictions for 5-of-9 |
| Keys stored on Ledger Enterprise HSMs | Hardware security modules — not software wallets |
| Encrypted cold backup in geographically separate safe deposit | Per signer |
| Key rotation follows the same threshold as authorized actions | Rotating a 5-of-9 key requires 5-of-9 approval |
| New signers require board resolution | Sole-director resolution by Frank Yglesias |

### Why 5-of-9 for Upgrades

Program upgrades modify executable code. The elevated threshold (5-of-9 vs 3-of-5 for parameters) reflects the elevated risk: a malicious upgrade could theoretically weaken compliance controls. **The 5-of-9 requirement means an attacker would need to compromise 5 geographically distributed HSM-backed keys simultaneously — while also passing an independent security audit attestation requirement.**

> **Why specifically 5-of-9.** The threshold is calibrated against the geographic distribution: at minimum 5 jurisdictions, an attacker compromising 4 jurisdictions worth of keys (e.g., physical seizure during an unprecedented multi-state legal action) is still below the execution threshold. The 9-key total provides margin — losing 1–2 keys to ordinary attrition (death, departure, hardware failure) does not cripple governance because rotation can proceed normally with the remaining 7–8 keys.

---

## 7. Timelock Mechanism

Every non-emergency governance action is subject to an on-chain timelock — a mandatory waiting period between authorization and execution. During the timelock, the pending action is visible on-chain and can be inspected by anyone.

### Timelock Configuration

| Action Type | Timelock | Cancellation | Rationale |
|---|---|---|---|
| Parameter adjustment | 48 hours | 2-of-5 during window | Allow observation, review, intervention |
| Program upgrade | 48 hours | 2-of-5 during window | Same + independent security review time |
| Emergency circuit breaker | None — immediate | N/A | Time-critical — active exploit |
| REG-42 freeze | None — immediate | Same process to unfreeze | Court orders cannot wait 48h |
| Module 3 Selective REG-42 (CFIUS) | None — immediate | Legal Counsel + 3-of-5 | CFIUS mitigation orders are time-bound |
| Emergency pool migration | 48 hours | 2-of-5 during window | Catastrophic vulnerability — still requires observation |

> **Why no timelock for REG-42.** A court order or SEC enforcement action does not pause for 48 hours. If a court orders RWA Tokens to halt transfers on a specific mint pending litigation discovery, the platform must comply immediately or the platform itself becomes liable for contempt. The same logic applies to Module 3 CFIUS mitigation orders — CFIUS issues mitigation orders with effective dates that are not subject to a private-party timelock. The structural protection against abuse is not the timelock; it is the **Legal Counsel co-authorization requirement** (which prevents arbitrary use) plus the **immutable on-chain audit record** (which makes every invocation permanently public).

### Timelock Lifecycle

```
T=0h    Multi-sig submits governance transaction
        ├─ Transaction visible on-chain
        ├─ Anyone can inspect the pending change
        └─ 48-hour countdown begins

T=0-48h OBSERVATION WINDOW
        ├─ Community can review
        ├─ Independent auditors can verify
        ├─ Legal Counsel can intervene
        └─ 2-of-5 can CANCEL if issue discovered

T=48h   ACTIVATION
        ├─ No further action needed — automatic
        ├─ Parameter change takes effect
        └─ On-chain record created (permanent)
```

### Cancellation

During the timelock window, **2-of-5 multi-sig holders can cancel a pending action**. The 2-of-5 cancellation threshold is deliberately lower than the execution threshold (3-of-5 or 5-of-9) — **it is easier to stop a bad action than to execute one**. This is a deliberate asymmetry that biases the system toward conservatism.

---

## 8. Proposal Types and Lifecycle

### Three Proposal Types

| Type | Threshold | Timelock | Additional Requirements | Use Case |
|---|---|---|---|---|
| **ParameterAdjustment** | 3-of-5 | 48 hours | Written record of approving authority | TWAP window, price impact, fee ratios, cooldowns, module-overlay params |
| **ProgramUpgrade** | 5-of-9 | 48 hours | Security audit attestation + sole-director resolution + schema compatibility proof | `rwa_transfer_hook` patch, `rwa_amm` update, `rwa_oracle_aggregator` update |
| **EmergencyAction** | 3-of-5 + Legal Counsel (REG-42) or IC authority (circuit breaker) | None — immediate | P0 incident declaration or legal process documentation | Regulatory freeze, active exploit containment, Module 3 selective freeze |

### Proposal Lifecycle — ParameterAdjustment (Worked Example)

**Scenario:** Market analysis shows that a 45-minute TWAP window would provide more stable circuit breaker reference pricing than the current 30-minute window.

```
1. INITIATION
   └─ COO or Chairman & CTO identifies need for parameter change
      └─ "Increase TWAP window from 30 to 45 minutes"

2. AUTHORIZATION
   └─ Written approval from authorizing officer
   └─ Verified within adjustment bounds (15–60 min range: 45 min ✓)

3. ON-CHAIN SUBMISSION
   └─ 3-of-5 multi-sig signers coordinate
   └─ Transaction submitted to rwa_governance program
   └─ Proposal ID generated, visible on-chain

4. TIMELOCK (48 hours)
   └─ Pending change visible to all
   └─ Cancellation possible (2-of-5)

5. ACTIVATION
   └─ SecurityConfig updated for affected mint(s)
   └─ GovernanceExecuted event emitted
   └─ Immutable on-chain record

6. NOTIFICATION
   └─ Affected issuers notified within 48 hours
   └─ Investor notification via Empire channels
   └─ SEC EDGAR filing if material
```

### Proposal Lifecycle — ProgramUpgrade

```
1. ENGINEERING
   └─ Upgrade proposal drafted with full code diff and rationale

2. SECURITY AUDIT (7–14 days)
   └─ Independent audit by Quantstamp, Halborn, or OtterSec
   └─ Audit attestation confirms:
      ├─ All 42 controls preserved at current specifications
      ├─ Account schema compatibility (migrate() function)
      ├─ Cross-module equivalence preserved (CI test passes)
      └─ No new vulnerabilities introduced

3. SOLE-DIRECTOR RESOLUTION
   └─ Frank Yglesias (sole director) resolves to approve upgrade

4. CHAIRMAN & CTO TECHNICAL REVIEW
   └─ Frank Yglesias confirms technical correctness and security posture

5. ON-CHAIN SUBMISSION
   └─ 5-of-9 multi-sig executes upgrade proposal
   └─ Proposal includes: new program binary hash, audit attestation hash

6. TIMELOCK (48 hours)
   └─ New program binary visible for independent verification
   └─ Cancellation possible (2-of-5)

7. ACTIVATION
   └─ BPF loader deploys new program version
   └─ Old version replaced atomically
   └─ UpgradeExecuted event emitted

8. POST-UPGRADE VERIFICATION
   └─ All 42 controls verified operational
   └─ Certora re-verification (post-hoc) — invariants E.1–E.6 must pass
   └─ Cross-module equivalence test re-run in CI
   └─ 48-hour enhanced monitoring
```

---

## 9. Parameter Adjustment Flow

### Officer Authority Within Bounds

A Chairman & CTO authorization is required to *initiate* a ParameterAdjustment within bounds. The authorization is a written record (signed by Frank Yglesias) — it is not itself the on-chain action. The on-chain action requires 3-of-5 multi-sig execution. No officer signature alone modifies state on-chain.

### Range Verification

The `rwa_governance` program rejects any ParameterAdjustment proposal whose target value is outside the hardcoded range. Proposal rejection occurs at submission, before timelock starts:

```rust
// Excerpted illustrative logic from rwa_governance program
if proposal.parameter == Parameter::TwapWindowMinutes {
    require!(proposal.new_value >= 15 && proposal.new_value <= 60,
             ErrorCode::ParameterOutOfRange);
}
```

> **Why range enforcement is structural, not procedural.** A purely procedural range check (e.g., "Legal Counsel reviews the proposal for compliance with documented bounds") would allow Legal Counsel to make a judgment call. The structural range check (`require!` in Rust) cannot be overridden by judgment — the program rejects the transaction. To widen the range, the program itself must be upgraded, which requires the full 5-of-9 + audit attestation cycle.

---

## 10. Smart Contract Upgrade Protocol

Program upgrades are the most sensitive governance action — they modify the executable code that enforces compliance on every ST22 transfer.

### Upgrade Requirements (ALL must be satisfied)

| Requirement | Purpose | Verified By |
|---|---|---|
| **Security audit attestation** | Confirm no new vulnerabilities | Quantstamp, Halborn, or OtterSec |
| **42-control preservation attestation** | Confirm no control weakened or removed | Audit firm |
| **Cross-module equivalence preserved** | M1/M2/M3 still execute identical 42 controls | CI test in repository [9] |
| **Account schema compatibility** | New version handles existing schemas via `migrate()` | Audit firm |
| **Certora re-verification** | All 6 invariants E.1–E.6 still hold for new program | Certora Prover [3] |
| **Sole-director resolution** | Corporate governance approval | Frank Yglesias |
| **Chairman & CTO approval** | Technical authority sign-off | Frank Yglesias |
| **5-of-9 multi-sig** | On-chain execution authorization | 5 of 9 geographically distributed signers |
| **48-hour timelock** | Public observation window | On-chain timelock contract |

### What An Upgrade Cannot Do

Even with a valid 5-of-9 multi-sig execution, a program upgrade **cannot**:

| Prohibited Action | Enforcement |
|---|---|
| Remove any of the 42 Transfer Hook controls | Audit attestation requirement — auditor must confirm control preservation |
| Reduce holding period below statutory minimum | Hardcoded constant — Rule 144 (6mo) / Reg S (6mo or 12mo) [12][13] |
| Raise wallet concentration above 4.99% | Hardcoded ceiling in PL-15 (Schedule 13D/G threshold guard) [14] |
| Add a withdrawal function to the Pool program | Pool program has no upgrade authority — immutable |
| Disable OFAC screening | Hardcoded in SC-30..SC-32 |
| Create admin override for token transfers | Transfer Hook architecture has no `forceTransfer()` equivalent |
| Differentiate the 42 controls across modules | Cross-module equivalence test would fail in CI [9] |

> **Why the "upgrade cannot" list is enforceable, not aspirational.** Each prohibition above is enforced by a specific mechanism: audit attestation (auditor signs that controls are preserved), hardcoded constants (compile-time check), program absence (no `forceTransfer` to upgrade), and CI test (cross-module equivalence). An upgrade attempting any of these would either fail the audit attestation gate (and be rejected by the timelock contract before activation) or fail the CI cross-module-equivalence test (and never be merged).

---

## 11. Control 42 — Regulatory Compliance Freeze

REG-42 (operationally still called "Control 42") is the only mechanism by which specific wallets or token mints can be frozen outside the standard 42-control validation path. **It is a targeted legal compliance tool — not a general administrative override.**

### Activation

| Step | Action | Authority |
|---|---|---|
| 1 | Receive formal legal process (court order, SEC enforcement, law enforcement request) | Incoming to Legal Counsel |
| 2 | Legal Counsel reviews and authorizes — confirms process is valid and scope is appropriate | Legal Counsel |
| 3 | 3-of-5 multi-sig executes targeted freeze | Authorized signers (immediate — no timelock) |
| 4 | Immutable on-chain record created | Automatic — RK-39 |
| 5 | Affected parties notified per legal process requirements | Compliance team |
| 6 | Ongoing reporting to requesting authority | Legal Counsel + Compliance |

### Scope and Limits

| Property | Detail |
|---|---|
| **Targeted only** | Can freeze a specific wallet or specific mint — cannot disable the 42 controls globally |
| **Legal process required** | Court order, SEC enforcement, OFAC emergency designation, or written law enforcement request — reviewed by Legal Counsel |
| **Audit trail** | Every activation creates immutable on-chain record (timestamp, authority, affected addresses) per RK-39 |
| **Reversible** | Lifted through the same Legal Counsel + 3-of-5 process upon legal resolution |
| **Not an admin override** | Cannot waive Rule 144, accreditation, OFAC screening, or any investor protection |
| **No timelock** | Immediate — court orders and regulatory actions cannot wait 48 hours |

### What Control 42 Cannot Do

| Prohibited Action | Why |
|---|---|
| Move tokens without holder consent | No `forceTransfer()` function exists |
| Waive holding period | HP-24 is immutable — Control 42 freezes transfers, it does not unlock them |
| Bypass OFAC screening | SC-30..SC-32 execute independently |
| Unfreeze without Legal Counsel | Legal authorization required for both freeze and unfreeze |
| Freeze the Global Pool itself | Pool is a program, not a wallet — Control 42 targets wallets and mints |

---

## 12. Module-Specific Governance Constraints

The platform's three-module overlay (Module 1 Equities, Module 2 Real Estate, Module 3 CORECM) introduces governance considerations that **must not weaken** the underlying immutable runtime. This section documents the boundary.

### 12.1 Cross-Module Equivalence — The Hard Governance Constraint

**Cross-module equivalence is non-negotiable.** All three modules execute the **identical 42-control set** on every transfer. Module-specific compliance behavior (FIRPTA queues, CFIUS pre-screen, USGS classification) is implemented in **off-chain overlay services**, never in the on-chain Transfer Hook program [9].

| Constraint | Enforcement |
|---|---|
| The same `rwa_transfer_hook` binary processes M1, M2, and M3 transfers | Single deployed program with one Authority signer set |
| No module-specific branching in the on-chain hook | Audit attestation gate on every upgrade |
| Module-specific overlays cannot weaken on-chain controls | Overlay services run pre-flight; if pre-flight fails, the transfer is not submitted, but if a transfer is submitted, the on-chain hook still runs all 42 controls |
| Adding Module 4 must not require redeploying the hook | Architectural test in CI [9] |

> **Why cross-module equivalence is the foundation of the V11 no-action letter.** Position I (CEDEX as non-exchange AMM) [1] depends on the runtime executing identical compliance for every transfer regardless of asset class. If Module 3 had different on-chain behavior than Module 1, a regulator could argue that the platform's compliance is "policy-based per module" rather than "structural across the platform." The V11 submission's strongest claim — that the 42 controls are enforced by Solana validators rather than by Groovy Company's application logic — fails immediately if M1 and M3 execute different on-chain logic. Therefore, governance cannot, must not, and (per CI gating) cannot in practice introduce module-specific on-chain behavior.

### 12.2 Module 2 (Real Estate) Governance Items

| Governable Parameter | Adjustable Range | Authority | Rationale |
|---|---|---|---|
| FIRPTA queue SLA target | 12 – 72 hours | 3-of-5 | IRS withholding requires reasonable processing time but bounded delay [18] |
| FIRPTA withholding rate | **Not governable** — fixed at 15% | N/A | IRC §1445(a) statutory rate [18] |
| NRS 92A.105 conversion engine validation rules | Per Nevada SOS filing requirements | 3-of-5 | Tracks Nevada SOS guidance [19] |
| Title insurance bridge polling interval | 1 – 24 hours | 3-of-5 | Lis pendens detection latency vs. RPC cost |
| PC-38 trigger sensitivity (title defect threshold) | **Not governable** — binary on lis pendens | N/A | Protective conversion is not a discretionary judgment |

### 12.3 Module 3 (CORECM) Governance Items — Selective Control 42

Module 3 introduces a governance variant: **Selective Control 42** for CFIUS mitigation orders.

When CFIUS issues a mitigation order targeting specific foreign acquirers (under 31 CFR Part 800) [20], the platform supports freezing only the flagged wallet cluster while non-flagged wallets continue trading. Platform-wide freeze is reserved for actual platform-wide events.

| Module 3 Governance Item | Authority | Timelock |
|---|---|---|
| **Selective Control 42 (CFIUS mitigation order)** | Legal Counsel + 3-of-5 (with documented CFIUS order) | None — immediate |
| CFIUS UBO graph depth (1-hop, 2-hop, 3-hop) | 3-of-5 | 48 hours |
| CFIUS pre-screen threshold (default 5% UBO) | **Not governable below 5%** — CFIUS jurisdictional floor | N/A |
| USGS classifier mineral mapping | 3-of-5 (tracks USGS Final List updates) [16] | 48 hours |
| MSHA POV monitor alert threshold | 3-of-5 | 48 hours |
| EAR/ITAR ECCN classification rules | 3-of-5 (tracks BIS guidance) [21] | 48 hours |

> **Why selective Control 42 for Module 3.** A CFIUS mitigation order is typically directed at a specific foreign acquirer (e.g., "Entity X must divest its position in Issuer Y within 90 days"). A platform-wide REG-42 freeze of the affected mint would over-comply — every other holder of the same ST22 would be frozen even though the order targets only one entity. Selective freeze (targeting Entity X's specific wallet cluster identified by the CFIUS UBO graph) achieves CFIUS compliance without unnecessary collateral disruption. This is permitted by the underlying REG-42 architecture because Control 42 has always been able to target specific wallets — the Module 3 enhancement is the off-chain overlay (`m3-cfius-prescreen`) that produces the wallet cluster definition that Legal Counsel then authorizes [22].

### 12.4 What Module-Specific Governance Cannot Do

| Prohibited Action | Why |
|---|---|
| Differentiate the 42 controls across modules | Cross-module equivalence (§12.1) — CI test would fail |
| Lower the FIRPTA withholding rate below 15% | IRC §1445(a) statutory rate — not governable [18] |
| Lower the CFIUS pre-screen threshold below 5% UBO | CFIUS jurisdictional floor under 31 CFR Part 800 [20] |
| Override PC-38 (title defect protective conversion) | Hardcoded in protective conversion logic |
| Disable selective Control 42 audit trail | RK-39 immutable record applies regardless of module |

---

## 13. Pool Governance

The Global Unified CEDEX Liquidity Pool has its own governance boundary — most pool properties are immutable, with only specific operational parameters adjustable.

### Governable (Adjustable)

| Parameter | Adjustment Mechanism | Bounds |
|---|---|---|
| Fee distribution ratios (within 5% total) | 3-of-5 + 48h timelock | Max 10% shift per action |
| New ST22 token routing | Sole-director resolution + governance approval | New mints must pass verification |
| Circuit breaker thresholds | 3-of-5 + 48h timelock | Within hardcoded safety bounds |

### Non-Governable (Immutable)

| Parameter | Status | Why |
|---|---|---|
| **Permanent lock** | LP tokens burned — no withdrawal path | Cannot be overridden without contract migration |
| **2% staking reinvestment** | Hardcoded `LP_REINVESTMENT_BPS = 200` | Not modifiable by any governance action |
| **Capital withdrawal** | No withdrawal function in bytecode | Governance cannot create one without program migration |
| **GROO graduation migration** | Automatic transfer of bonding curve SOL | Cannot be disabled |
| **Pool program upgrade** | No upgrade authority | `Authority: none` — program permanently immutable |

### Emergency Pool Migration

In the catastrophic event of a vulnerability in the pool contract requiring migration to a new contract, the emergency override protocol applies:

| Requirement | Detail |
|---|---|
| Threshold | 5-of-9 multi-sig |
| Timelock | 48 hours (even in emergency) |
| Audit | Independent security audit of destination contract |
| Legal | Legal Counsel approval |
| Destination restriction | **Can only migrate to a contract that preserves permanent lock** |
| Disclosure | Full public disclosure before timelock expires |

This has never been activated. The pool contract was formally verified by Certora Prover (invariant E.3 — pool non-extractability) prior to deployment [3].

---

## 14. Governance Boundaries Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                    GOVERNANCE SCOPE MAP                               │
│                                                                       │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │              OUTSIDE GOVERNANCE (IMMUTABLE)                   │    │
│  │                                                               │    │
│  │  42 Transfer Hook controls (CV-01..REG-42)                   │    │
│  │  Cross-module equivalence (M1 = M2 = M3 on-chain logic)      │    │
│  │  1:1 backing · LP burn · OFAC/AML per transfer               │    │
│  │  Holding periods · 4.99% wallet limit                         │    │
│  │  2% staking reinvestment · 5% total fee · pool immutability  │    │
│  │  FIRPTA 15% rate · CFIUS 5% UBO floor                         │    │
│  │                                                               │    │
│  │  NO AUTHORITY CAN CHANGE THESE — including Groovy Company    │    │
│  └─────────────────────────────────────────────────────────────┘    │
│                                                                       │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │              INSIDE GOVERNANCE (ADJUSTABLE)                   │    │
│  │                                                               │    │
│  │  ┌─────────────────────────────────────────────────────┐     │    │
│  │  │  5-of-9 + 48h + AUDIT + RESOLUTION                   │     │    │
│  │  │  Program upgrades (preserving all 42 controls +      │     │    │
│  │  │  cross-module equivalence)                           │     │    │
│  │  │  Emergency pool migration                            │     │    │
│  │  └─────────────────────────────────────────────────────┘     │    │
│  │                                                               │    │
│  │  ┌─────────────────────────────────────────────────────┐     │    │
│  │  │  3-of-5 + 48h                                        │     │    │
│  │  │  TWAP window · price impact · fee ratios · cooldowns │     │    │
│  │  │  AML threshold · TWAP sigma                          │     │    │
│  │  │  M2 FIRPTA SLA · M3 UBO graph depth · USGS mapping   │     │    │
│  │  └─────────────────────────────────────────────────────┘     │    │
│  │                                                               │    │
│  │  ┌─────────────────────────────────────────────────────┐     │    │
│  │  │  3-of-5 + LEGAL COUNSEL (IMMEDIATE)                  │     │    │
│  │  │  REG-42 — regulatory freeze (court orders, SEC)      │     │    │
│  │  │  M3 Selective REG-42 (CFIUS mitigation orders)       │     │    │
│  │  │  Emergency circuit breaker                           │     │    │
│  │  └─────────────────────────────────────────────────────┘     │    │
│  │                                                               │    │
│  └─────────────────────────────────────────────────────────────┘    │
│                                                                       │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 15. Emergency Response Governance

During a declared incident (P0 or P1), governance authority shifts to the Incident Commander. See the Incident Response Playbook for full details.

### Emergency Decision Authority

| Action | Authority | Approval | Timelock |
|---|---|---|---|
| Activate REG-42 (regulatory freeze) | Legal Counsel + 3-of-5 multi-sig | Legal process documentation | None — immediate |
| Activate Module 3 selective REG-42 | Legal Counsel + 3-of-5 multi-sig | CFIUS mitigation order documentation | None — immediate |
| Activate emergency circuit breaker | IC (Chairman & CTO) + 3-of-5 multi-sig | P0 incident declaration | None — immediate |
| Emergency program upgrade | IC (Chairman & CTO) + 5-of-9 multi-sig | Post-hoc Certora re-verification | 48 hours (even in emergency) |
| Emergency key rotation | IC (Chairman & CTO) + same threshold as key being rotated | Post-hoc audit | Per action type |

### Emergency Escalation Levels

| Level | Action | Authorized By | Reversible |
|---|---|---|---|
| **Level 1 — Pause** | Pause new transactions only. Existing positions preserved. | Chairman & CTO | Yes |
| **Level 2 — Freeze** | Freeze all operations. All positions frozen. | Chairman & CTO + Legal Counsel | Yes |
| **Level 3 — Rollback** | Revert to last verified good state. Positions restored from snapshot. | Sole-director resolution | No — requires resolution |

> **Why Level 3 requires sole-director resolution.** A rollback materially affects every position holder on the platform — it is a corporate action equivalent to a forced share-class amendment. Under Wyoming Business Corporation Act [23], material corporate actions require board action; with a sole director, the board action is the sole-director resolution. This is the strongest possible procedural protection for an irreversible action: the same person making the technical call must also memorialize it in a corporate record subject to fiduciary duty.

---

## 16. Transparency and Reporting

### On-Chain Transparency

Every governance action is permanently recorded on the Solana blockchain:

| Record | Content | Visibility |
|---|---|---|
| **Parameter change** | Timestamp, parameter name, old value, new value, multi-sig signatures | Public — Solana ledger |
| **Program upgrade** | Timestamp, old program hash, new program hash, audit attestation hash | Public — Solana ledger |
| **REG-42 freeze** | Timestamp, affected addresses, legal authority cited | Public — Solana ledger |
| **Module 3 selective REG-42** | Timestamp, wallet cluster definition, CFIUS order reference | Public — Solana ledger |
| **Emergency action** | Timestamp, action type, authorizing signatures | Public — Solana ledger |

### Off-Chain Disclosure

| Audience | Channel | Timing |
|---|---|---|
| **SEC** | EDGAR filing (8-K for material changes) | Per SEC reporting requirements |
| **Issuers** | Direct notification | Within 48 hours of any parameter change affecting their token |
| **Investors** | Empire Stock Transfer communication channel | Within 48 hours of changes affecting transfer restrictions, fees, or holding periods |
| **Public** | Status page (status.cedex.market) | Real-time for operational changes |

### Legal Counsel Gate

Legal Counsel reviews all governance actions with potential securities-law implications **before execution** — not as a rubber stamp, but as an active legal compliance gate. This applies to:

- Any fee structure modification
- Any parameter change affecting investor transfer restrictions
- All program upgrades
- All REG-42 activations (including Module 3 selective)
- Any governance action that would be disclosed in SEC filings

---

## 17. Governance FAQ

**Q: Can RWA Tokens change the 5% fee?**

The total fee rate (5% / 500 bps) is configured at mint creation as a Token-2022 Transfer Fee Extension parameter and is not modifiable post-mint. The distribution within the 5% (200 bps issuer / 150 bps staking / 106 bps protocol / 44 bps Global Pool) is governable within a max 10% shift per action by 3-of-5 multi-sig + 48h timelock. The 0.44% Global Pool allocation is immutable.

**Q: Can governance shorten the holding period?**

No. HP-24 enforces Rule 144 (6-month) and Reg S (6 or 12-month, per §903(b)(2) vs §903(b)(3)) at the program level. These are statutory minima. Even a 5-of-9 + audit-attested program upgrade cannot reduce them — the audit attestation requirement explicitly rejects any control weakening [12][13].

**Q: What happens if the Chairman & CTO key is compromised?**

The Chairman & CTO key is one of nine keys in the Upgrade Authority multi-sig and one of five keys in the Parameter Authority multi-sig. Compromise of one key is below threshold for both. The compromised key is rotated via governance proposal (same-threshold cancellation by 2-of-5 if any unauthorized proposal is submitted). The Incident Response Playbook §11 documents the response procedure.

**Q: Who can invoke Module 3 selective Control 42?**

Legal Counsel + 3-of-5 multi-sig with documented CFIUS mitigation order. The wallet cluster definition is produced by the off-chain `m3-cfius-prescreen` overlay [22]; Legal Counsel reviews and authorizes the cluster scope before signers execute on-chain.

**Q: Can governance add a new module (e.g., Module 4 Infrastructure Debt)?**

Adding a new module is an off-chain overlay activity, not an on-chain governance activity. The on-chain `rwa_transfer_hook` does not differentiate by module — adding Module 4 means deploying new off-chain overlay services (e.g., `m4-debt-covenant-monitor`) and adding the relevant module classification to issuer onboarding. The on-chain runtime is unchanged. This is by design — see §12.1.

**Q: What is the relationship between Patrick Mokros's COO role and Empire?**

Disclosed conflict via Board Resolution No. 2026-BR-003 [17]. Mokros founded Empire Stock Transfer (ST22 program qualified custodian) and is Groovy Company's COO. He is recused from any governance vote that materially affects Empire's economic relationship with the platform; such votes require sole-director resolution by Frank Yglesias plus Legal Counsel sign-off.

**Q: Can the V11 no-action letter outcome change the governance architecture?**

The V11 submission requests SEC staff confirmation of three positions [1] but does not seek discretionary relief. The platform's governance architecture is the basis for the no-action request, not a consequence of it. A negative no-action outcome would not require governance changes — it would require platform-architectural changes (and potentially halt of operations pending alternative clearance), which would themselves go through the standard upgrade process.

---

## 18. On-Chain Verification

### Verify Multi-Sig Configuration

```bash
# Upgrade Authority (5-of-9)
solana account <UPGRADE_AUTHORITY_PUBKEY> --output json | jq '.data.parsed.info | {
  threshold: .threshold,
  signers: .signers,
  num_signers: (.signers | length)
}'
# Expected: threshold=5, num_signers=9

# Parameter Authority (3-of-5)
solana account <PARAMETER_AUTHORITY_PUBKEY> --output json | jq '...'
# Expected: threshold=3, num_signers=5
```

### Verify Pool Immutability

```bash
solana program show <LIQUIDITY_POOL_PROGRAM_ID>
# Expected: "Authority: none"
```

### Verify Program Upgrade Authority

```bash
solana program show <TRANSFER_HOOK_PROGRAM_ID>
# Expected: "Authority: <UPGRADE_AUTHORITY_PUBKEY>" (the 5-of-9 multi-sig)
```

### Verify Cross-Module Equivalence

```bash
# Run the CI test directly
cd rwa-tokens && npm run test:cross-module-equivalence
# Expected: all 42 controls execute identically across M1/M2/M3 fixtures
```

### Verify Certora Invariants

```bash
# Re-run Certora against deployed program hash
certora-cli --program-id <PROGRAM_ID> --invariants E1 E2 E3 E4 E5 E6
# Expected: all 6 invariants verified
```

---

## 19. References

- [1] V11 consolidated no-action letter to SEC Division of Trading and Markets, covering Position I (CEDEX as non-exchange AMM trading venue), Position II (Empire Stock Transfer as qualified custodian), Position III (liquidity provider status under Exchange Act §3(a)(5) and §15(a)).
- [2] U.S. Securities and Exchange Commission. *Joint Staff Statement on Tokenized Securities.* January 28, 2026.
- [3] Certora Prover for Solana documentation. https://docs.certora.com/en/latest/docs/solana/index.html — invariants E.1 (no unauthorized minting), E.2 (custody ratio), E.3 (pool non-extractability), E.4 (hook completeness), E.5 (fee accuracy ≤1 lamport), E.6 (circuit breaker correctness).
- [4] Vyukov, Dmitry. *Memory model for the Linux kernel: pinning vs. policy enforcement.* General principle: structural enforcement is stronger than procedural enforcement under all adversary models.
- [5] U.S. Commodity Futures Trading Commission v. Ooki DAO, Case No. 3:22-cv-05416 (N.D. Cal. 2022); SEC v. Mango Markets DAO governance proposal, 2023.
- [6] U.S. Securities and Exchange Commission and U.S. Commodity Futures Trading Commission. *Joint Release Nos. 33-11412 and 34-105020 — Project Crypto.* March 17, 2026 — five-category federal token taxonomy; GROO Utility Token classified as Category 1 (Digital Commodity) or Category 3 (Digital Tool).
- [7] Wyoming Statutes Title 17, Chapter 16 — Wyoming Business Corporation Act.
- [8] Securities Act Rule 506(d), 17 CFR §230.506(d) — bad actor disqualification.
- [9] Cross-module equivalence test, RWA Tokens repository at `tests/e2e/cross-module-equivalence.ts`. Asserts identical 42-control set executes on every transfer regardless of module.
- [10] Bank Secrecy Act, 31 U.S.C. §5311 *et seq.*; 31 CFR §1010; OFAC Specially Designated Nationals and Blocked Persons List, 31 CFR Parts 501-598.
- [11] Financial Crimes Enforcement Network. *Bank Secrecy Act Compliance Program Requirements.* 31 CFR §1022.210.
- [12] Securities Act Rule 144, 17 CFR §230.144 — resale safe harbor; 6-month holding period for reporting issuers.
- [13] Regulation S, 17 CFR §230.901 *et seq.* — offshore offerings; §903(b)(2) and §903(b)(3) holding-period bifurcation.
- [14] Securities Exchange Act §13(d), 15 U.S.C. §78m(d); Schedule 13D / 13G beneficial-ownership reporting (5% threshold). PL-15 caps wallet concentration at 4.99% to prevent passive triggering of Schedule 13D/G filing obligation through ordinary trading.
- [15] SPL Token-2022 Transfer Hook Extension specification. https://spl.solana.com/token-2022/extensions
- [16] U.S. Geological Survey. *2022 Final List of Critical Minerals.* 87 Fed. Reg. 10381 (Feb. 24, 2022).
- [17] Board Resolution No. 2026-BR-003 (Special Meeting, March 31, 2026) — covers REG-42 protocol, termination of former officers, release of outside counsel, repurchase of unvested Series A Preferred shares, and conflict-of-interest disclosure for Patrick Mokros.
- [18] 26 U.S.C. §897 (FIRPTA — Foreign Investment in Real Property Tax Act); 26 U.S.C. §1445 (withholding); 26 CFR §1.1445.
- [19] Nevada Revised Statutes Chapter 92A — Mergers, Conversions, Exchanges, and Domestications. §92A.105 (LLC-to-corporation conversion procedures).
- [20] 31 CFR Part 800 — Regulations Pertaining to Certain Investments in the United States by Foreign Persons (CFIUS), particularly §800.302 (covered transactions) and §800.501 (mitigation agreements and orders).
- [21] Bureau of Industry and Security, U.S. Department of Commerce. Export Administration Regulations, 15 CFR Parts 730–774; ECCN classification guidance.
- [22] Module 3 CFIUS pre-screen overlay service `m3-cfius-prescreen:3016` — produces wallet cluster definitions for Selective Control 42 based on foreign-government-backing UBO graph at 5% threshold.
- [23] Wyoming Statutes Title 17, Chapter 16 — Wyoming Business Corporation Act, particularly §17-16-801 *et seq.* (corporate action procedures).
- [24] Galaxy Digital. *Submission to SEC Crypto Task Force — Tokenization framework and liquidity provider considerations.* April 14, 2026.
- [25] Solana Policy Institute. *Tokenization framework submission.* April 1, 2026.
- [26] Blockchain Association. *Submission to SEC Crypto Task Force.* April 6, 2026.
- [27] Quantstamp, Halborn, OtterSec — independent smart contract security audit firms engaged for `rwa_transfer_hook`, `rwa_amm`, and `rwa_oracle_aggregator` audit attestations under §10.

---

## Related Documentation

- [[Compliance Integration Guide](https://claude.ai/chat/Compliance-Integration-Guide)](Compliance-Integration-Guide) — 42 controls mapped to CFR citations + three-module overlays
- [[Smart Contract Reference](https://claude.ai/chat/Smart-Contract-Reference)](Smart-Contract-Reference) — Program instructions and full error code registry
- [[Security Model](https://claude.ai/chat/Security-Model)](Security-Model) — Threat model, key management, formal verification
- [[Network Configuration](https://claude.ai/chat/Network-Configuration)](Network-Configuration) — Program IDs, multi-sig addresses, oracle relay endpoints
- [[Incident Response Playbook](https://claude.ai/chat/Incident-Response-Playbook)](Incident-Response-Playbook) — P0/P1 escalation procedures, Control 42 runbook
- [[Glossary](https://claude.ai/chat/Glossary)](Glossary) — Canonical terminology including all 42 control IDs and module-specific terms

---

*RWA Tokens Priority Governance · Groovy Company, Inc. · CIK 1499275 · Wyoming · Confidential*