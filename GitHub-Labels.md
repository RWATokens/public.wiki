<html><head></head><body><h1>RWA Tokens GitHub Labels</h1>
<p><strong>Label Taxonomy · Triage Workflow · Automation Rules · Audit Trail Integration</strong></p>
<p>Canonical label specification for the <code>github.com/groovy-company/rwa-tokens</code> repository (mirrored to self-hosted GitLab CE per Infrastructure Overview §5). Labels are the primary machine-readable signal on every issue and pull request — they drive triage, gate CI, route reviewers, and produce the audit trail that institutional and regulatory inquiries depend on. <strong>A securities-grade codebase needs a securities-grade label taxonomy.</strong></p>
<blockquote>
<p><strong>Why this matters as a separate document.</strong> Repository labels in most projects are an ad-hoc afterthought — three colors, fuzzy semantics, applied inconsistently. For RWA Tokens, every PR that touches the 42-control runtime potentially affects investor protections under SEC Cat 1 Model B [1]; every PR that affects cross-module equivalence potentially affects the V11 Position I argument [2]. The label on a PR is not metadata — it is the first signal a reviewer, auditor, or multi-sig signer sees that determines what verification path the change must follow. This document is the source of truth.</p>
</blockquote>
<hr>
<h2>Table of Contents</h2>
<ol>
<li>Label Philosophy</li>
<li>Color Palette</li>
<li>Type Labels</li>
<li>Priority Labels</li>
<li>Status Labels</li>
<li>Scope Labels</li>
<li>Layer Labels</li>
<li>Module Labels</li>
<li>Module Overlay Labels</li>
<li>Security Labels</li>
<li>Compliance Labels</li>
<li>Audit Labels</li>
<li>Governance Labels</li>
<li>Size Labels</li>
<li>Special Workflow Labels</li>
<li>Multi-Label Patterns</li>
<li>Triage Workflow</li>
<li>Label Automation</li>
<li>Worked Examples</li>
<li>Bulk Label Creation</li>
<li>Maintenance &amp; Migration</li>
<li>References</li>
</ol>
<hr>
<h2>1. Label Philosophy</h2>
<p>Five principles drive the label taxonomy:</p>
<p><strong>1. Namespaced.</strong> Every label uses a <code>prefix:value</code> format (e.g., <code>priority:critical</code>, <code>module:m2-real-estate</code>). Namespacing groups related labels visually in the GitHub UI [3], prevents collision between similarly-named labels, and lets automation filter by prefix.</p>
<p><strong>2. Semantically colored.</strong> Color is functional, not aesthetic. A reviewer scanning a PR list should be able to identify priority, security impact, and module scope without reading label text. Color families are stable across categories.</p>
<p><strong>3. Mandatory, not optional.</strong> Every issue and PR must carry at least: one <code>type:</code>, one <code>priority:</code>, one <code>status:</code>. Security-critical PRs additionally require <code>security:</code>, <code>audit:</code>, and <code>governance:</code> labels per the matrix in §13. The triage bot enforces minimums.</p>
<p><strong>4. Aligned with existing systems.</strong> Priority labels match Incident Response Playbook severity (P0–P3). Scope labels match Conventional Commits scopes from CONTRIBUTING.md §5.3. Layer labels match the PR template's Layer Impact checklist. Module labels match the platform's three-module overlay. <strong>No label exists in isolation — every label maps to an established system.</strong></p>
<p><strong>5. Auditable.</strong> Label history on every issue/PR is preserved by GitHub's audit log [3]. A regulator inspecting how a security-critical change was reviewed can read the label sequence (<code>status:needs-triage</code> → <code>status:in-progress</code> → <code>audit:certora</code> → <code>audit:passed</code> → <code>status:ready-to-merge</code>) as a permanent record of the verification path.</p>
<hr>
<h2>2. Color Palette</h2>
<p>GitHub label colors are 6-digit hex codes [3]. The palette below uses semantic color families:</p>

Category | Color Family | Example Hex | Rationale
-- | -- | -- | --
Type | Cool blues | #1f77b4 | Neutral, classification
Priority | Red→green gradient | #b60205 (P0) → #0e8a16 (P3) | Urgency at a glance
Status | Greys + workflow accents | #cccccc / #fbca04 (active) / #0e8a16 (ready) | Workflow state
Scope | Purples | #6f42c1 | Component identification
Layer | Teals | #20c997 | Layer in the nine-layer stack
Module M1 (Equities) | Brand gold | #d4af37 | Matches platform brand gold
Module M2 (Real Estate) | Forest green | #0e6e36 | Property/land semantics
Module M3 (CORECM) | Earth brown | #8b4513 | Minerals/extraction semantics
Module Overlay | Lighter tint of parent | Per-module | Visual hierarchy with parent module
Security | Crimson | #d73a4a | GitHub-standard severity red
Compliance | Deep navy | #0e1829 | Matches platform brand navy
Audit | Amber | #fb8500 | External scrutiny signal
Governance | Deep purple | #3d2b56 | Corporate authority
Size | Grey gradient | #cccccc (xs) → #424242 (xl) | Effort intensity
Special | Per label | Various | Edge cases


<hr>
<h2>20. Bulk Label Creation</h2>
<p>The full label set can be created via the GitHub API. Example using <code>gh</code> CLI [16]:</p>
<pre><code class="language-bash"># .github/labels.json (excerpt)
gh label create "type:bug"                    --color "d73a4a" --description "Defect in existing functionality" --force
gh label create "type:feature"                --color "1f77b4" --description "New capability or enhancement" --force
gh label create "priority:critical"           --color "b60205" --description "P0 — Active exploit or production halt" --force
gh label create "priority:high"               --color "d93f0b" --description "P1 — Service degradation" --force
gh label create "module:m1-equities"          --color "d4af37" --description "Module 1 — OTC equities, NASDAQ, AMEX, TSX" --force
gh label create "module:m2-real-estate"       --color "0e6e36" --description "Module 2 — Real estate via Nevada SPE" --force
gh label create "module:m3-corecm"            --color "8b4513" --description "Module 3 — Critical minerals (CORECM)" --force
gh label create "security:critical"           --color "b60205" --description "Affects 42-control or oracle verification" --force
gh label create "compliance:42-controls"      --color "0e1829" --description "Touches CV-01..REG-42 control set" --force
gh label create "audit:certora-required"      --color "fb8500" --description "Requires Certora invariant re-verification" --force
gh label create "governance:program-upgrade"  --color "5b3a90" --description "5-of-9 multi-sig + 48h timelock + audit" --force
# (full set: ~80 labels)
</code></pre>
<p>A complete <code>.github/labels.json</code> file with all ~80 labels and their hex codes is maintained in the repository at <code>.github/labels.json</code> and applied via the <code>EndBug/label-sync</code> GitHub Action on every push to <code>main</code>. <strong>This makes labels themselves a source-controlled artifact</strong> — adding a new label requires a PR (which itself follows the labeling rules).</p>
<hr>
<h2>21. Maintenance &amp; Migration</h2>
<h3>Adding a New Label</h3>
<ol>
<li>Open a PR adding the label to <code>.github/labels.json</code> with name, color, description.</li>
<li>PR must include a section in this wiki page explaining the label's purpose and use cases.</li>
<li>PR is labeled <code>type:chore</code>, <code>scope:ci</code>, <code>compliance:legal-counsel-review</code> if the new label has compliance implications.</li>
<li>After merge, <code>EndBug/label-sync</code> propagates the label to the repository.</li>
</ol>
<h3>Renaming a Label</h3>
<p>GitHub preserves issue/PR history when labels are renamed [3]. Rename via the same PR-driven flow. Update all wiki references.</p>
<h3>Deprecating a Label</h3>
<ol>
<li>Mark the label with <code>(deprecated)</code> in description.</li>
<li>Search for open issues/PRs carrying the label and re-label appropriately.</li>
<li>After 30 days of zero usage, remove the label via PR.</li>
</ol>
<h3>Migration from V8 (Pre-Rebrand) Label Set</h3>
<p>The pre-May 2026 label set used <code>otcm:*</code> and product-name prefixes. Migration was performed via a one-time bulk-rename PR. Historical issues/PRs retain the old labels in their event log per GitHub policy [3], but the active label set uses only the names documented here.</p>
<hr>
<h2>22. References</h2>
<ul>
<li>[1] U.S. Securities and Exchange Commission and U.S. Commodity Futures Trading Commission. <em>Joint Release Nos. 33-11412 and 34-105020 — Project Crypto.</em> March 17, 2026.</li>
<li>[2] V11 consolidated no-action letter to SEC Division of Trading and Markets — Position I (CEDEX as non-exchange AMM trading venue), Position II (Empire Stock Transfer as qualified custodian), Position III (liquidity provider status under Exchange Act §3(a)(5) and §15(a)).</li>
<li>[3] GitHub Documentation. <em>Managing labels.</em> https://docs.github.com/en/issues/using-labels-and-milestones-to-track-work — colors are 6-digit hex codes; label history is preserved in issue/PR audit log.</li>
<li>[4] 31 CFR Part 800 — Regulations Pertaining to Certain Investments in the United States by Foreign Persons (CFIUS), §800.302 (covered transactions) and §800.501 (mitigation agreements). 5% threshold reference: 31 CFR §800.244.</li>
<li>[5] U.S. Geological Survey. <em>2022 Final List of Critical Minerals.</em> 87 Fed. Reg. 10381 (Feb. 24, 2022).</li>
<li>[6] Federal Mine Safety and Health Act of 1977, 30 U.S.C. §801 <em>et seq.</em>; MSHA Pattern of Violations criteria, 30 CFR Part 104.</li>
<li>[7] Certora Prover for Solana documentation. https://docs.certora.com/en/latest/docs/solana/index.html — invariants E.1 (no unauthorized minting), E.2 (custody ratio), E.3 (pool non-extractability), E.4 (hook completeness), E.5 (fee accuracy ≤1 lamport), E.6 (circuit breaker correctness).</li>
<li>[8] Securities Act Regulation D, 17 CFR §230.500 <em>et seq.</em></li>
<li>[9] Regulation S, 17 CFR §230.901 <em>et seq.</em> — §903(b)(2) and §903(b)(3) holding-period bifurcation.</li>
<li>[10] Securities Act Rule 144, 17 CFR §230.144 — resale safe harbor.</li>
<li>[11] 26 U.S.C. §897 (FIRPTA — Foreign Investment in Real Property Tax Act); 26 U.S.C. §1445 (withholding); 26 CFR §1.1445.</li>
<li>[12] Bank Secrecy Act, 31 U.S.C. §5311 <em>et seq.</em>; 31 CFR §1010; OFAC SDN list, 31 CFR Parts 501-598.</li>
<li>[13] Distributed-trust audit principle: institutional defense against single-firm capture by engaging multiple independent audit firms with overlapping but non-identical scopes. Standard practice in regulated financial infrastructure.</li>
<li>[14] Cross-module equivalence test, RWA Tokens repository at <code>tests/e2e/cross-module-equivalence.ts</code>. CI-gated assertion that identical 42-control set executes on every transfer regardless of module.</li>
<li>[15] Bacchelli, A., &amp; Bird, C. (2013). <em>Expectations, Outcomes, and Challenges of Modern Code Review.</em> ICSE '13. Empirical findings on review effectiveness vs. PR size; consistent across follow-on studies.</li>
<li>[16] GitHub CLI (<code>gh</code>) documentation. https://cli.github.com/manual/gh_label</li>
</ul>
<hr>
<h2>Related Documentation</h2>
<ul>
<li><a href="https://claude.ai/chat/CONTRIBUTING">Contributing Guide</a> — Conventional Commits scopes, PR template, security-critical PR requirements</li>
<li><a href="https://claude.ai/chat/Priority-Governance">Priority Governance</a> — Multi-sig thresholds, timelock, proposal types</li>
<li><a href="https://claude.ai/chat/Incident-Response-Playbook">Incident Response Playbook</a> — P0–P3 severity definitions matched in priority labels</li>
<li><a href="https://claude.ai/chat/Network-Configuration">Network Configuration</a> — Module overlay endpoints matched in overlay labels</li>
<li><a href="https://claude.ai/chat/Infrastructure-Overview">Infrastructure Overview</a> — CI/CD pipeline that produces and enforces label automation</li>
<li><a href="https://claude.ai/chat/Compliance-Integration-Guide">Compliance Integration Guide</a> — Regulatory frameworks referenced by compliance labels</li>
<li><a href="https://claude.ai/chat/Glossary">Glossary</a> — Canonical terminology referenced by terminology linter</li>
</ul>
<hr>
<p><em>RWA Tokens GitHub Labels · Groovy Company, Inc. · CIK 1499275 · Wyoming · Confidential</em></p></body></html># RWA Tokens GitHub Labels

**Label Taxonomy · Triage Workflow · Automation Rules · Audit Trail Integration**

Canonical label specification for the `github.com/groovy-company/rwa-tokens` repository (mirrored to self-hosted GitLab CE per Infrastructure Overview §5). Labels are the primary machine-readable signal on every issue and pull request — they drive triage, gate CI, route reviewers, and produce the audit trail that institutional and regulatory inquiries depend on. **A securities-grade codebase needs a securities-grade label taxonomy.**

> **Why this matters as a separate document.** Repository labels in most projects are an ad-hoc afterthought — three colors, fuzzy semantics, applied inconsistently. For RWA Tokens, every PR that touches the 42-control runtime potentially affects investor protections under SEC Cat 1 Model B [1]; every PR that affects cross-module equivalence potentially affects the V11 Position I argument [2]. The label on a PR is not metadata — it is the first signal a reviewer, auditor, or multi-sig signer sees that determines what verification path the change must follow. This document is the source of truth.

---

## Table of Contents

1. Label Philosophy
2. Color Palette
3. Type Labels
4. Priority Labels
5. Status Labels
6. Scope Labels
7. Layer Labels
8. Module Labels
9. Module Overlay Labels
10. Security Labels
11. Compliance Labels
12. Audit Labels
13. Governance Labels
14. Size Labels
15. Special Workflow Labels
16. Multi-Label Patterns
17. Triage Workflow
18. Label Automation
19. Worked Examples
20. Bulk Label Creation
21. Maintenance & Migration
22. References

---

## 1. Label Philosophy

Five principles drive the label taxonomy:

**1. Namespaced.** Every label uses a `prefix:value` format (e.g., `priority:critical`, `module:m2-real-estate`). Namespacing groups related labels visually in the GitHub UI [3], prevents collision between similarly-named labels, and lets automation filter by prefix.

**2. Semantically colored.** Color is functional, not aesthetic. A reviewer scanning a PR list should be able to identify priority, security impact, and module scope without reading label text. Color families are stable across categories.

**3. Mandatory, not optional.** Every issue and PR must carry at least: one `type:`, one `priority:`, one `status:`. Security-critical PRs additionally require `security:`, `audit:`, and `governance:` labels per the matrix in §13. The triage bot enforces minimums.

**4. Aligned with existing systems.** Priority labels match Incident Response Playbook severity (P0–P3). Scope labels match Conventional Commits scopes from CONTRIBUTING.md §5.3. Layer labels match the PR template's Layer Impact checklist. Module labels match the platform's three-module overlay. **No label exists in isolation — every label maps to an established system.**

**5. Auditable.** Label history on every issue/PR is preserved by GitHub's audit log [3]. A regulator inspecting how a security-critical change was reviewed can read the label sequence (`status:needs-triage` → `status:in-progress` → `audit:certora` → `audit:passed` → `status:ready-to-merge`) as a permanent record of the verification path.

---

## 2. Color Palette

GitHub label colors are 6-digit hex codes [3]. The palette below uses semantic color families:

| Category | Color Family | Example Hex | Rationale |
|---|---|---|---|
| **Type** | Cool blues | `#1f77b4` | Neutral, classification |
| **Priority** | Red→green gradient | `#b60205` (P0) → `#0e8a16` (P3) | Urgency at a glance |
| **Status** | Greys + workflow accents | `#cccccc` / `#fbca04` (active) / `#0e8a16` (ready) | Workflow state |
| **Scope** | Purples | `#6f42c1` | Component identification |
| **Layer** | Teals | `#20c997` | Layer in the nine-layer stack |
| **Module M1 (Equities)** | Brand gold | `#d4af37` | Matches platform brand gold |
| **Module M2 (Real Estate)** | Forest green | `#0e6e36` | Property/land semantics |
| **Module M3 (CORECM)** | Earth brown | `#8b4513` | Minerals/extraction semantics |
| **Module Overlay** | Lighter tint of parent | Per-module | Visual hierarchy with parent module |
| **Security** | Crimson | `#d73a4a` | GitHub-standard severity red |
| **Compliance** | Deep navy | `#0e1829` | Matches platform brand navy |
| **Audit** | Amber | `#fb8500` | External scrutiny signal |
| **Governance** | Deep purple | `#3d2b56` | Corporate authority |
| **Size** | Grey gradient | `#cccccc` (xs) → `#424242` (xl) | Effort intensity |
| **Special** | Per label | Various | Edge cases |

> **Why this palette over GitHub's defaults.** GitHub's default labels (`bug`, `enhancement`, `good first issue`) use a small color set chosen for distinguishability, not for institutional auditability. The RWA Tokens palette is built so that the eight most-important categories (type, priority, security, compliance, audit, governance, module, layer) are immediately distinguishable at a glance, and so that within any category, related labels share a color family. A reviewer scanning fifty PRs can identify "the four security-critical PRs" by red color alone, without reading text.

---

## 3. Type Labels

Type labels classify the nature of an issue or PR. Match Conventional Commits types from CONTRIBUTING.md §5.2.

| Label | Color | Description |
|---|---|---|
| `type:bug` | `#d73a4a` | Defect in existing functionality. Maps to commit type `fix`. |
| `type:feature` | `#1f77b4` | New capability or user-visible enhancement. Maps to `feat`. |
| `type:enhancement` | `#1f77b4` | Improvement to existing capability without adding new surface area. |
| `type:documentation` | `#0075ca` | Wiki, README, code-comment, or whitepaper changes. Maps to `docs`. |
| `type:test` | `#5319e7` | Test addition, fix, or coverage improvement. Maps to `test`. |
| `type:refactor` | `#5d2eb1` | Code restructure with no behavior change. Maps to `refactor`. |
| `type:performance` | `#bfd4f2` | Performance improvement (CU reduction, latency, throughput). Maps to `perf`. |
| `type:chore` | `#c5def5` | Tooling, CI, dependencies. Maps to `chore`. |
| `type:security` | `#d73a4a` | Security-related change. Maps to `security`. **Always pair with `security:` labels.** |

> **Why type labels match Conventional Commits.** A PR with commit `fix(hook): correct holding period boundary` should carry `type:bug` and `scope:hook`. The label matches the commit, the commit matches the changelog, the changelog matches the SEC EDGAR-filed change register on material upgrades. One unbroken chain from contributor keystroke to regulatory record.

---

## 4. Priority Labels

Priority labels mirror Incident Response Playbook severity (P0–P3). The same severity terminology used in alerts, runbooks, and post-incident reviews appears on issues and PRs.

| Label | Color | Description | Response SLA |
|---|---|---|---|
| `priority:critical` (P0) | `#b60205` | Active exploit, custody discrepancy, regulatory freeze required, or production trading halted | Immediate (24/7) |
| `priority:high` (P1) | `#d93f0b` | Service degradation affecting compliance enforcement; module overlay outage blocking issuer onboarding | 1 hour business-hours / 4 hours off-hours |
| `priority:medium` (P2) | `#fbca04` | Non-blocking issue affecting platform features; IDOS scoring degradation | 4 hours business-hours / next business day |
| `priority:low` (P3) | `#0e8a16` | Cosmetic, documentation, low-impact enhancements | Next sprint |

> **Why priority labels match IR Playbook severity, not GitHub defaults.** GitHub does not ship a default priority label set; most projects invent one. By using P0–P3 — the same vocabulary that appears in Incident Response Playbook §3, Network Configuration alerts (§9), and PagerDuty escalation policies — the platform achieves single-vocabulary triage. An on-call engineer looking at PagerDuty sees "P0 — custody oracle stale"; a contributor looking at the same incident's tracking issue sees `priority:critical (P0)`. No translation.

---

## 5. Status Labels

Status labels track workflow state. **Exactly one status label per issue/PR at any time.**

| Label | Color | Description |
|---|---|---|
| `status:needs-triage` | `#cccccc` | New issue/PR — has not yet been triaged by a maintainer |
| `status:blocked` | `#b60205` | Cannot proceed — waiting on external dependency, decision, or upstream issue |
| `status:in-progress` | `#fbca04` | Active work — assignee is engaged |
| `status:needs-review` | `#0075ca` | PR ready for code review |
| `status:needs-changes` | `#fb8500` | Reviewer has requested changes — back to author |
| `status:ready-to-merge` | `#0e8a16` | All gates green, approvals collected, awaiting merge |
| `status:on-hold` | `#888888` | Paused intentionally — author or maintainer decision |
| `status:wontfix` | `#424242` | Triaged and decided not to address. Issue closed. |
| `status:duplicate` | `#cfd3d7` | Duplicate of another issue. Closed with reference. |

---

## 6. Scope Labels

Scope labels identify which component of the codebase is affected. Match the Conventional Commits scopes defined in CONTRIBUTING.md §5.3.

| Label | Color | Maps To | Description |
|---|---|---|---|
| `scope:hook` | `#6f42c1` | `rwa_transfer_hook` | 42 controls — most security-sensitive scope |
| `scope:amm` | `#6f42c1` | `rwa_amm` | CPMM engine, pricing, slippage |
| `scope:pool` | `#6f42c1` | `rwa_liquidity_pool` | Global Pool — immutable program |
| `scope:gov` | `#6f42c1` | `rwa_governance` | Governance proposals, timelock, multi-sig |
| `scope:oracle` | `#6f42c1` | `rwa_oracle_aggregator` | Custody, OFAC, AML, TWAP, EDGAR oracles |
| `scope:sdk` | `#9461d6` | `@rwa-tokens/sdk` | TypeScript SDK |
| `scope:api` | `#9461d6` | CEDEX API | REST + WebSocket public surface |
| `scope:ci` | `#c0a5e8` | CI/CD pipeline | GitLab CI, build/test/deploy scripts |
| `scope:docs` | `#c0a5e8` | Documentation | Wiki, README, code comments |
| `scope:infra` | `#c0a5e8` | Infrastructure | DigitalOcean, Cloudflare, monitoring, RPC |

> **Why scope labels are a hard subset of Conventional Commits scopes.** A PR's scope label MUST match the scope used in its commit messages. CI enforces this — a PR labeled `scope:hook` whose commits all use `feat(amm):` fails the consistency check. This prevents drift between commit history and label history, which matters when an auditor reconstructs the change set affecting `rwa_transfer_hook` over a quarter — they can `git log --grep='(hook):'` OR query labels, and get the same answer.

---

## 7. Layer Labels

Layer labels indicate which of the nine architecture layers the change affects. Match the PR template's Layer Impact checklist.

| Label | Color | Layer |
|---|---|---|
| `layer:l1-solana` | `#20c997` | Layer 1 — Solana Foundation |
| `layer:l2-hook` | `#16a085` | Layer 2 — Transfer Hook (42 controls) — **highest scrutiny** |
| `layer:l3-pool` | `#1abc9c` | Layer 3 — Global Liquidity Pool |
| `layer:l4-amm` | `#48c9b0` | Layer 4 — Custom AMM |
| `layer:l5-cedex` | `#76d7c4` | Layer 5 — CEDEX (non-exchange AMM trading venue) |
| `layer:l6-oracle` | `#a3e4d7` | Layer 6 — Oracle Network |
| `layer:l7-governance` | `#d1f2eb` | Layer 7 — Governance |
| `layer:l8-wallet` | `#e8f8f5` | Layer 8 — Wallet Infrastructure |
| `layer:l9-ai` | `#a3e4d7` | Layer 9 — AI / IDOS Module |

A single PR may carry multiple layer labels when changes span layers (e.g., an oracle change that affects how Layer 2 reads data carries both `layer:l2-hook` and `layer:l6-oracle`).

---

## 8. Module Labels

Module labels indicate which of the three asset modules a change affects.

| Label | Color | Module | When To Apply |
|---|---|---|---|
| `module:m1-equities` | `#d4af37` | Module 1 — OTC equities, NASDAQ, AMEX, TSX, global exchanges | Change touches M1-specific overlay services or scoring |
| `module:m2-real-estate` | `#0e6e36` | Module 2 — Real estate via Nevada SPE corporations | Change touches M2-specific overlay services (FIRPTA, NRS conversion, title bridge) |
| `module:m3-corecm` | `#8b4513` | Module 3 — CORECM (Carbon Ore, Rare Earth, Critical Minerals) | Change touches M3-specific overlay services (CFIUS, USGS, MSHA, EAR/ITAR) |
| `module:cross-module` | `#5b3a90` | Affects the on-chain runtime shared across all three modules | Change to `rwa_transfer_hook`, `rwa_amm`, or any cross-module-equivalence-bearing component |

> **Why `module:cross-module` is a separate label.** Cross-module equivalence is the foundation of V11 Position I [2]. A PR that touches the on-chain Transfer Hook program affects all three modules simultaneously — labeling it `module:m1-equities` alone would be misleading. The `module:cross-module` label triggers the CI cross-module-equivalence test (Infrastructure Overview §6) and routes review to the security-critical reviewer set.

---

## 9. Module Overlay Labels

Module overlay labels identify changes to specific off-chain overlay services. Match endpoints from Network Configuration §8.

### Module 1 Overlays

| Label | Color | Endpoint | Service |
|---|---|---|---|
| `overlay:m1-otc-tier` | `#e8c97a` | `m1-otc-tier:3010` | OTC Markets tier classifier |
| `overlay:m1-idos` | `#e8c97a` | `m1-idos:3011` | IDOS scoring pipeline (Layer 9) |
| `overlay:m1-reporting` | `#e8c97a` | `m1-reporting:3012` | Reporting-issuer flag for HP-25 |

### Module 2 Overlays

| Label | Color | Endpoint | Service |
|---|---|---|---|
| `overlay:m2-firpta-queue` | `#5da876` | `m2-firpta-queue:3013` | FIRPTA withholding pre-flight queue |
| `overlay:m2-nrs-conversion` | `#5da876` | `m2-nrs-conversion:3014` | Nevada NRS 92A.105 LLC-to-corp validator |
| `overlay:m2-title-bridge` | `#5da876` | `m2-title-bridge:3015` | Title insurance lis-pendens monitor → PC-38 |

### Module 3 Overlays

| Label | Color | Endpoint | Service |
|---|---|---|---|
| `overlay:m3-cfius-prescreen` | `#b87a4a` | `m3-cfius-prescreen:3016` | CFIUS UBO graph at 5% threshold [4] |
| `overlay:m3-usgs-classify` | `#b87a4a` | `m3-usgs-classify:3017` | USGS critical minerals classifier per 87 Fed. Reg. 10381 [5] |
| `overlay:m3-msha-monitor` | `#b87a4a` | `m3-msha-monitor:3018` | MSHA Pattern of Violations monitor [6] |
| `overlay:m3-ear-prescreen` | `#b87a4a` | `m3-ear-prescreen:3019` | EAR/ITAR ECCN classification |

---

## 10. Security Labels

Security labels signal that a change requires elevated review. Apply alongside `type:security` when applicable.

| Label | Color | Description | Reviewer Required |
|---|---|---|---|
| `security:critical` | `#b60205` | Affects 42-control logic, oracle verification, fee routing, key management, or PDA derivation | Chairman & CTO + 2 maintainers + Certora re-verification |
| `security:vulnerability` | `#d73a4a` | Confirmed vulnerability — disclosed via `security@rwatokens.net`. Issue is private until disclosed. | Chairman & CTO + Legal Counsel |
| `security:requires-review` | `#e36209` | Touches security-sensitive surface but not in `security:critical` set | Chairman & CTO + 1 maintainer |
| `security:disclosed` | `#fb8500` | Previously private vulnerability now publicly disclosed and patched | N/A (post-disclosure) |
| `security:bug-bounty` | `#fbca04` | Vulnerability eligible for the bug bounty program (up to $100K critical) | Chairman & CTO + Legal Counsel |

> **Why security labels are mandatory and unforgeable.** A PR labeled `type:security` must also carry `security:critical` or `security:requires-review`. The triage bot enforces this — a `type:security` PR without a security: subordinate label is automatically blocked from merge. This matters because `security:critical` triggers a separate CI workflow that runs the full Certora invariant suite (E.1–E.6) [7] — without the label, the workflow does not run, and a security-critical change could ship without formal verification.

---

## 11. Compliance Labels

Compliance labels signal regulatory implications. Apply when a change affects how the platform meets a specific compliance requirement.

| Label | Color | Description |
|---|---|---|
| `compliance:42-controls` | `#0e1829` | Touches one or more of the CV-01..REG-42 control set |
| `compliance:reg-d` | `#142a4d` | Affects Reg D / 17 CFR §230.500 *et seq.* compliance flow [8] |
| `compliance:reg-s` | `#142a4d` | Affects Reg S / 17 CFR §230.901 *et seq.* §903(b)(2) vs §903(b)(3) bifurcation [9] |
| `compliance:rule-144` | `#142a4d` | Affects Rule 144 / 17 CFR §230.144 holding period [10] |
| `compliance:firpta` | `#0e6e36` | Affects FIRPTA withholding logic (M2-specific) [11] |
| `compliance:cfius` | `#8b4513` | Affects CFIUS UBO graph or selective Control 42 logic (M3-specific) [4] |
| `compliance:bsa-aml` | `#142a4d` | Affects BSA/AML screening, OFAC, or SDN list ingestion [12] |
| `compliance:legal-counsel-review` | `#5d2eb1` | Requires Legal Counsel approval before merge — triggers manual gate |
| `compliance:terminology-violation` | `#d73a4a` | Detected by terminology linter — banned string present (OTCM, otcm.io, "Pink Current", "Series M", etc.) |

> **Why `compliance:terminology-violation` is a specific label.** The CI terminology linter (Infrastructure Overview §6) catches banned strings automatically and labels the PR. This produces a permanent record showing exactly which PR introduced an obsolete term and which review caught it. This matters during regulatory inquiry: an SEC examiner asking "how did Groovy Company ensure obsolete terminology was removed during the May 2026 rebrand?" can be answered with a query of every PR carrying this label and the resolution chain. Without the label, the audit trail is implicit; with the label, it is explicit and queryable.

---

## 12. Audit Labels

Audit labels track external review status. Apply during the audit gate of program upgrades (Priority Governance §10).

| Label | Color | Description |
|---|---|---|
| `audit:certora-required` | `#fb8500` | Requires Certora Prover re-verification of E.1–E.6 [7] |
| `audit:certora-passed` | `#0e8a16` | Certora invariants verified — attestation in PR |
| `audit:quantstamp-required` | `#fb8500` | Requires Quantstamp audit attestation |
| `audit:quantstamp-passed` | `#0e8a16` | Quantstamp attestation received |
| `audit:halborn-required` | `#fb8500` | Requires Halborn audit attestation |
| `audit:halborn-passed` | `#0e8a16` | Halborn attestation received |
| `audit:ottersec-required` | `#fb8500` | Requires OtterSec audit attestation |
| `audit:ottersec-passed` | `#0e8a16` | OtterSec attestation received |
| `audit:internal-passed` | `#0e8a16` | Internal Chairman & CTO security review complete |

> **Why audit labels are explicit per firm.** Multi-firm audit attestation is a defense against auditor capture — the platform engages Quantstamp + Halborn + OtterSec specifically because no single firm's findings are normative [13]. Per-firm labels let the multi-sig signers of program upgrades verify exactly which firms have signed off before signing the upgrade transaction. A PR carrying `audit:quantstamp-passed` and `audit:halborn-passed` but missing `audit:ottersec-passed` is incomplete; a single `audit:passed` label would obscure that fact.

---

## 13. Governance Labels

Governance labels indicate which governance authority pathway a change requires. Match Priority Governance §8 proposal types.

| Label | Color | Authority | Timelock | Requires |
|---|---|---|---|---|
| `governance:parameter-adjustment` | `#3d2b56` | 3-of-5 multi-sig | 48 hours | Within hardcoded range bounds |
| `governance:program-upgrade` | `#5b3a90` | 5-of-9 multi-sig | 48 hours | Audit attestation + sole-director resolution + Chairman & CTO approval |
| `governance:emergency-action` | `#9c2bc4` | 3-of-5 + Legal Counsel | None — immediate | Legal process documentation (court order, SEC enforcement) |
| `governance:cross-module-equivalence` | `#b76eff` | Hard CI gate | N/A | CI test must pass — no governance override |

> **Why `governance:cross-module-equivalence` is its own label.** A PR labeled `module:cross-module` triggers a CI test (Infrastructure Overview §6) that asserts identical 42-control execution across M1/M2/M3 fixtures [14]. If the test fails, the label `governance:cross-module-equivalence` is added automatically to flag the regression. The label is informational, not a manual gate — there is no governance pathway that can override the CI test. Documenting it as a label makes the absence of a governance escape hatch visible.

### Required Label Combinations for Multi-Sig Signers

When a multi-sig signer reviews a pending governance proposal, they verify the following label combinations:

| Action | Required Labels (all must be present) |
|---|---|
| Parameter adjustment | `governance:parameter-adjustment`, `compliance:legal-counsel-review`, `audit:internal-passed` |
| Program upgrade | `governance:program-upgrade`, `audit:certora-passed`, `audit:quantstamp-passed` (or other audit firm), `compliance:legal-counsel-review`, `module:cross-module` (if applicable) |
| Emergency action | `governance:emergency-action`, `compliance:legal-counsel-review`, `priority:critical` |

Missing any required label is sufficient cause for a signer to refuse to sign — labels are the fastest verification path before reading the full PR.

---

## 14. Size Labels

Size labels indicate review effort. Applied automatically by CI based on diff stats.

| Label | Color | Lines Changed | Review Time |
|---|---|---|---|
| `size:xs` | `#cccccc` | <10 lines | <15 minutes |
| `size:s` | `#999999` | 10–99 lines | 15–60 minutes |
| `size:m` | `#666666` | 100–499 lines | 1–3 hours |
| `size:l` | `#424242` | 500–1,999 lines | 3+ hours — consider splitting |
| `size:xl` | `#1a1a1a` | ≥2,000 lines | **Block — must be split before review** |

> **Why `size:xl` is a hard block.** PRs over 2,000 lines diff have empirically lower review quality across every published study of code review effectiveness [15]. For a security-critical platform, blocking oversized PRs at the label level is structurally cheaper than discovering review oversights post-merge. The block is enforced by the triage bot — `size:xl` PRs are auto-converted to draft and the author is asked to split. Counts exclude generated files (lockfiles, build artifacts, test fixtures over 500 lines).

---

## 15. Special Workflow Labels

| Label | Color | Description |
|---|---|---|
| `good-first-issue` | `#7057ff` | Suitable for first-time contributors. Never touches Transfer Hook controls or CPMM arithmetic. |
| `help-wanted` | `#008672` | Maintainers welcome external contribution |
| `breaking-change` | `#d73a4a` | Introduces a backwards-incompatible change to public API or SDK |
| `dependency-bump` | `#0366d6` | Dependency version update — typically auto-generated by Dependabot |
| `branding` | `#d4af37` | Rebrand-related change (post-May 2026 RWA Tokens rebrand) |
| `release:next` | `#0e8a16` | Targeted for the next release |
| `release:future` | `#cccccc` | Deferred to a later release |
| `discussion` | `#d876e3` | Issue is a discussion, not actionable. Convert to GitHub Discussions if appropriate. |

---

## 16. Multi-Label Patterns

Most issues and PRs carry 4–8 labels across multiple categories. The minimum required labels by issue/PR type:

| Item Type | Minimum Required |
|---|---|
| New issue | `type:*`, `priority:*`, `status:needs-triage` |
| Bug report | `type:bug`, `priority:*`, `status:*`, `scope:*`, `layer:*` |
| Feature request | `type:feature`, `priority:*`, `status:*` |
| Standard PR | `type:*`, `scope:*`, `layer:*`, `size:*`, `status:*` |
| Security-critical PR | All standard labels + `type:security`, `security:critical`, `audit:*-required`, `governance:*`, `compliance:legal-counsel-review` |
| Module-affecting PR | All standard labels + `module:*`, `overlay:*` (if applicable) |
| Documentation PR | `type:documentation`, `scope:docs`, `size:*`, `status:*` |

---

## 17. Triage Workflow

```
NEW ISSUE OR PR OPENED
    │
    ├─ Auto-labeling: triage bot adds initial labels
    │    ├─ status:needs-triage
    │    ├─ size:* (computed from diff for PRs)
    │    └─ scope:* (inferred from changed paths)
    │
    ▼
TRIAGE (within 24 hours business-day SLA)
    │
    ├─ Maintainer reviews and adds:
    │    ├─ type:* (if not obvious from PR template)
    │    ├─ priority:* (per IR Playbook severity)
    │    ├─ layer:* (from PR Layer Impact checklist)
    │    └─ module:* / overlay:* (from PR Module Impact section)
    │
    ▼
SECURITY ASSESSMENT (if security-sensitive)
    │
    ├─ Maintainer adds:
    │    ├─ type:security
    │    ├─ security:critical or security:requires-review
    │    ├─ audit:*-required (per affected scope)
    │    └─ governance:* (per change type)
    │
    ▼
WORK BEGINS
    │
    └─ Author transitions: status:needs-triage → status:in-progress
       │
       ▼
    READY FOR REVIEW
       │
       └─ Author transitions: status:in-progress → status:needs-review
          │
          ▼
       REVIEW + AUDIT GATES
          │
          ├─ Each audit firm completes review:
          │    └─ audit:*-required → audit:*-passed
          │
          ├─ Certora invariants re-verified:
          │    └─ audit:certora-required → audit:certora-passed
          │
          ├─ Legal Counsel reviews if needed:
          │    └─ compliance:legal-counsel-review remains until signed off
          │
          ▼
       MERGE
          │
          └─ Status: status:needs-review → status:ready-to-merge → MERGED
```

---

## 18. Label Automation

### Automation Sources

| Source | Action | Triggered By |
|---|---|---|
| **Triage bot** | Adds `status:needs-triage`, `size:*`, `scope:*` (from path) | Issue/PR opened |
| **Terminology linter (CI)** | Adds `compliance:terminology-violation` if banned string present | CI lint job |
| **Cross-module equivalence test (CI)** | Adds `governance:cross-module-equivalence` if test fails | CI cross-module job |
| **Diff size analyzer (CI)** | Updates `size:*` on every push | Push to PR branch |
| **Path-based labeler** | Adds `scope:hook` for `programs/transfer-hook/**`, etc. | Path match in PR diff |
| **Stale bot** | Adds `status:on-hold` after 60d inactivity, closes after 90d | Cron daily |
| **Audit attestation bot** | Updates `audit:*-required` → `audit:*-passed` when attestation file is committed | Path match `attestations/**.txt` |
| **Branding linter** | Adds `branding` label on changes touching CSS, brand strings, or contact info | Path match |
| **Dependabot** | Adds `type:chore`, `dependency-bump` to its own PRs | PR opened by Dependabot |

### Path-Based Auto-Labeling Configuration

```yaml
# .github/labeler.yml — example excerpt
scope:hook:
  - programs/transfer-hook/**

scope:amm:
  - programs/amm/**

scope:pool:
  - programs/liquidity-pool/**

scope:gov:
  - programs/governance/**

scope:oracle:
  - programs/oracle-aggregator/**

scope:sdk:
  - sdk/**

scope:api:
  - services/cedex-api/**

scope:ci:
  - .gitlab-ci.yml
  - .github/workflows/**

scope:docs:
  - "**/*.md"
  - wiki/**

scope:infra:
  - infrastructure/**
  - terraform/**

overlay:m2-firpta-queue:
  - services/m2-firpta-queue/**

overlay:m3-cfius-prescreen:
  - services/m3-cfius-prescreen/**

# (etc for each overlay service)
```

---

## 19. Worked Examples

### Example A — Simple Bug Fix

PR: "Fix: holding period boundary off-by-one at 6-month mark"

| Label | Reason |
|---|---|
| `type:bug` | Defect fix |
| `priority:high` | Affects compliance enforcement at boundary |
| `status:needs-review` | Author submitted for review |
| `scope:hook` | Touches `rwa_transfer_hook` |
| `layer:l2-hook` | Layer 2 |
| `module:cross-module` | Affects on-chain runtime — applies to all modules |
| `size:s` | 47 lines changed |
| `type:security` | Touches 42-control logic |
| `security:critical` | Affects HP-24 holding period control |
| `compliance:42-controls` | Touches CV-01..REG-42 set |
| `compliance:rule-144` | Affects Rule 144 holding period |
| `audit:certora-required` | Must re-verify E.1–E.6 |
| `governance:program-upgrade` | Code change requires upgrade |

### Example B — Documentation Update

Issue: "Update Glossary entry for OTCID — link to OTC Markets renaming notice"

| Label | Reason |
|---|---|
| `type:documentation` | Doc-only change |
| `priority:low` | Cosmetic improvement |
| `status:needs-triage` | New issue |
| `scope:docs` | Wiki Glossary |
| `layer:l9-ai` | (optional — Glossary covers Layer 9 IDOS terminology) |
| `size:xs` | <10 lines |

### Example C — Module 3 Overlay Change

PR: "Update CFIUS UBO graph traversal to handle nested LLC chains"

| Label | Reason |
|---|---|
| `type:enhancement` | Improves existing capability |
| `priority:medium` | Improves correctness, not a bug |
| `status:needs-review` | Submitted for review |
| `scope:infra` | Off-chain overlay service |
| `module:m3-corecm` | M3-specific |
| `overlay:m3-cfius-prescreen` | Specific overlay service |
| `compliance:cfius` | Affects CFIUS compliance logic |
| `size:m` | 240 lines changed |
| `compliance:legal-counsel-review` | CFIUS scope changes need Legal Counsel review |

### Example D — Terminology Violation Caught by CI

PR: "Update FAQ section on liquidity"

| Label | Reason |
|---|---|
| `type:documentation` | Doc update |
| `scope:docs` | Wiki |
| `size:xs` | 8 lines |
| `compliance:terminology-violation` | **Auto-added** — PR contains "OTCM Protocol" string |
| `status:needs-changes` | **Auto-added** — fail merge until violation resolved |

---

## 20. Bulk Label Creation

The full label set can be created via the GitHub API. Example using `gh` CLI [16]:

```bash
# .github/labels.json (excerpt)
gh label create "type:bug"                    --color "d73a4a" --description "Defect in existing functionality" --force
gh label create "type:feature"                --color "1f77b4" --description "New capability or enhancement" --force
gh label create "priority:critical"           --color "b60205" --description "P0 — Active exploit or production halt" --force
gh label create "priority:high"               --color "d93f0b" --description "P1 — Service degradation" --force
gh label create "module:m1-equities"          --color "d4af37" --description "Module 1 — OTC equities, NASDAQ, AMEX, TSX" --force
gh label create "module:m2-real-estate"       --color "0e6e36" --description "Module 2 — Real estate via Nevada SPE" --force
gh label create "module:m3-corecm"            --color "8b4513" --description "Module 3 — Critical minerals (CORECM)" --force
gh label create "security:critical"           --color "b60205" --description "Affects 42-control or oracle verification" --force
gh label create "compliance:42-controls"      --color "0e1829" --description "Touches CV-01..REG-42 control set" --force
gh label create "audit:certora-required"      --color "fb8500" --description "Requires Certora invariant re-verification" --force
gh label create "governance:program-upgrade"  --color "5b3a90" --description "5-of-9 multi-sig + 48h timelock + audit" --force
# (full set: ~80 labels)
```

A complete `.github/labels.json` file with all ~80 labels and their hex codes is maintained in the repository at `.github/labels.json` and applied via the `EndBug/label-sync` GitHub Action on every push to `main`. **This makes labels themselves a source-controlled artifact** — adding a new label requires a PR (which itself follows the labeling rules).

---

## 21. Maintenance & Migration

### Adding a New Label

1. Open a PR adding the label to `.github/labels.json` with name, color, description.
2. PR must include a section in this wiki page explaining the label's purpose and use cases.
3. PR is labeled `type:chore`, `scope:ci`, `compliance:legal-counsel-review` if the new label has compliance implications.
4. After merge, `EndBug/label-sync` propagates the label to the repository.

### Renaming a Label

GitHub preserves issue/PR history when labels are renamed [3]. Rename via the same PR-driven flow. Update all wiki references.

### Deprecating a Label

1. Mark the label with `(deprecated)` in description.
2. Search for open issues/PRs carrying the label and re-label appropriately.
3. After 30 days of zero usage, remove the label via PR.

### Migration from V8 (Pre-Rebrand) Label Set

The pre-May 2026 label set used `otcm:*` and product-name prefixes. Migration was performed via a one-time bulk-rename PR. Historical issues/PRs retain the old labels in their event log per GitHub policy [3], but the active label set uses only the names documented here.

---

## 22. References

- [1] U.S. Securities and Exchange Commission and U.S. Commodity Futures Trading Commission. *Joint Release Nos. 33-11412 and 34-105020 — Project Crypto.* March 17, 2026.
- [2] V11 consolidated no-action letter to SEC Division of Trading and Markets — Position I (CEDEX as non-exchange AMM trading venue), Position II (Empire Stock Transfer as qualified custodian), Position III (liquidity provider status under Exchange Act §3(a)(5) and §15(a)).
- [3] GitHub Documentation. *Managing labels.* https://docs.github.com/en/issues/using-labels-and-milestones-to-track-work — colors are 6-digit hex codes; label history is preserved in issue/PR audit log.
- [4] 31 CFR Part 800 — Regulations Pertaining to Certain Investments in the United States by Foreign Persons (CFIUS), §800.302 (covered transactions) and §800.501 (mitigation agreements). 5% threshold reference: 31 CFR §800.244.
- [5] U.S. Geological Survey. *2022 Final List of Critical Minerals.* 87 Fed. Reg. 10381 (Feb. 24, 2022).
- [6] Federal Mine Safety and Health Act of 1977, 30 U.S.C. §801 *et seq.*; MSHA Pattern of Violations criteria, 30 CFR Part 104.
- [7] Certora Prover for Solana documentation. https://docs.certora.com/en/latest/docs/solana/index.html — invariants E.1 (no unauthorized minting), E.2 (custody ratio), E.3 (pool non-extractability), E.4 (hook completeness), E.5 (fee accuracy ≤1 lamport), E.6 (circuit breaker correctness).
- [8] Securities Act Regulation D, 17 CFR §230.500 *et seq.*
- [9] Regulation S, 17 CFR §230.901 *et seq.* — §903(b)(2) and §903(b)(3) holding-period bifurcation.
- [10] Securities Act Rule 144, 17 CFR §230.144 — resale safe harbor.
- [11] 26 U.S.C. §897 (FIRPTA — Foreign Investment in Real Property Tax Act); 26 U.S.C. §1445 (withholding); 26 CFR §1.1445.
- [12] Bank Secrecy Act, 31 U.S.C. §5311 *et seq.*; 31 CFR §1010; OFAC SDN list, 31 CFR Parts 501-598.
- [13] Distributed-trust audit principle: institutional defense against single-firm capture by engaging multiple independent audit firms with overlapping but non-identical scopes. Standard practice in regulated financial infrastructure.
- [14] Cross-module equivalence test, RWA Tokens repository at `tests/e2e/cross-module-equivalence.ts`. CI-gated assertion that identical 42-control set executes on every transfer regardless of module.
- [15] Bacchelli, A., & Bird, C. (2013). *Expectations, Outcomes, and Challenges of Modern Code Review.* ICSE '13. Empirical findings on review effectiveness vs. PR size; consistent across follow-on studies.
- [16] GitHub CLI (`gh`) documentation. https://cli.github.com/manual/gh_label

---

## Related Documentation

- [[Contributing Guide](https://claude.ai/chat/CONTRIBUTING)](CONTRIBUTING) — Conventional Commits scopes, PR template, security-critical PR requirements
- [[Priority Governance](https://claude.ai/chat/Priority-Governance)](Priority-Governance) — Multi-sig thresholds, timelock, proposal types
- [[Incident Response Playbook](https://claude.ai/chat/Incident-Response-Playbook)](Incident-Response-Playbook) — P0–P3 severity definitions matched in priority labels
- [[Network Configuration](https://claude.ai/chat/Network-Configuration)](Network-Configuration) — Module overlay endpoints matched in overlay labels
- [[Infrastructure Overview](https://claude.ai/chat/Infrastructure-Overview)](Infrastructure-Overview) — CI/CD pipeline that produces and enforces label automation
- [[Compliance Integration Guide](https://claude.ai/chat/Compliance-Integration-Guide)](Compliance-Integration-Guide) — Regulatory frameworks referenced by compliance labels
- [[Glossary](https://claude.ai/chat/Glossary)](Glossary) — Canonical terminology referenced by terminology linter

---

*RWA Tokens GitHub Labels · Groovy Company, Inc. · CIK 1499275 · Wyoming · Confidential*