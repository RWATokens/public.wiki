<html><head></head><body><h1>Contributing to RWA Tokens</h1>
<p><strong>Code Standards · PR Process · Security-Critical Rules · Documentation Requirements</strong></p>
<p>Thank you for your interest in contributing to RWA Tokens. This document defines the standards, processes, and requirements for contributing to a securities-grade infrastructure codebase. The 42 immutable Transfer Hook controls protect real investors holding real equity in real issuers across three asset modules (Equities, Real Estate, CORECM). Every contribution must meet the security bar that responsibility demands.</p>
<blockquote>
<p><strong>Why the bar is high.</strong> A bug in <code>rwa_transfer_hook</code> is not a bug — it is a regulatory non-conformance under SEC Category 1 Model B Req. 5 ("verifiable on-chain"). A weakened control means a compliance violation, which means a Form 8-K Item 1.05 disclosure obligation [1] and potential SEC enforcement. The PR review process below exists because the cost of a mistake is not "fix in next release"; it is litigation. Read this guide before you write code.</p>
</blockquote>
<hr>
<h2>Table of Contents</h2>
<ol>
<li>Code of Conduct</li>
<li>Getting Started</li>
<li>Development Environment</li>
<li>Branch Strategy</li>
<li>Commit Standards</li>
<li>Pull Request Process</li>
<li>Code Style</li>
<li>Documentation Requirements</li>
<li>Security-Critical Contributions</li>
<li><strong>Module-Aware Contribution Rules</strong></li>
<li>Issue Reporting</li>
<li>Review Criteria</li>
<li>License</li>
<li>Terminology Authority</li>
<li>References</li>
</ol>
<hr>
<h2>1. Code of Conduct</h2>
<p>RWA Tokens follows the <a href="https://www.contributor-covenant.org/version/2/1/code_of_conduct/">Contributor Covenant v2.1</a> [2]. All interactions — issues, PRs, discussions, code review — must be professional, constructive, and respectful. Violations are addressed by maintainers and may result in contribution privileges being revoked.</p>
<h3>Key Principles</h3>
<ul>
<li>Technical disagreements are resolved with evidence, not authority. Cite the spec, the audit finding, the regulatory citation, the fuzz seed — not the title of the person making the argument.</li>
<li>Code review feedback is about the code, not the person.</li>
<li>Every contributor's time is valuable — respond to review comments within 48 hours or indicate you need more time.</li>
<li>Security vulnerabilities are reported privately (see Section 9), never in public issues.</li>
</ul>
<hr>
<h2>2. Getting Started</h2>
<h3>2.1 Contribution Types</h3>

Type | Examples | Reviewers | Security Review?
-- | -- | -- | --
Bug fix | Error handling, edge case, UI issue | 1 maintainer | Yes if touches Transfer Hook / AMM / oracle / keys
Feature | New endpoint, SDK method, monitoring | 1 maintainer + CTO | Yes if touches Transfer Hook / AMM / oracle / keys
Transfer Hook change | Any change to 42 controls | CTO + 2 maintainers + Certora | Always
AMM / Pool change | CPMM logic, fee routing | CTO + 1 maintainer + Certora | Always
Oracle change | Custody, OFAC, AML, TWAP, EDGAR | CTO + 1 maintainer + chaos test re-run | Always
Module-specific scenario | M2 FIRPTA, M3 CFIUS pre-screen | CTO + Compliance Lead | Always
Documentation | Wiki, README, code comments | 1 maintainer | No
Test | New tests, coverage improvement | 1 maintainer | No
Infrastructure | CI/CD, monitoring, deployment | 1 maintainer + DevOps | No


<h3>10.3 Cross-module equivalence rule</h3>
<p><strong>Hard rule.</strong> Any change to <code>programs/transfer-hook/</code> must preserve cross-module runtime equivalence. The module-equivalence integration test (Testing Guide §9.4) asserts that all three modules execute identical 42-control sets on every transfer. A PR that breaks this test is rejected without further review.</p>
<blockquote>
<p><strong>Why this rule exists.</strong> The architectural promise to regulators and issuers is that "the runtime is the same; only the off-chain overlay differs." If a Transfer Hook change introduces module-conditional control logic at the on-chain level, that promise is broken. Module-specific behavior belongs in the off-chain overlay services, not in the Transfer Hook program. This is non-negotiable.</p>
</blockquote>
<hr>
<h2>11. Issue Reporting</h2>
<h3>11.1 Bug Reports</h3>
<p>Use the <code>Bug Report</code> issue template:</p>
<pre><code class="language-markdown">**Describe the bug**
Clear, concise description.

**To Reproduce**
1. Step one
2. Step two
3. Error observed

**Expected behavior**
What should have happened.

**Module**
- [ ] Module 1 (Equities)
- [ ] Module 2 (Real Estate)
- [ ] Module 3 (CORECM)
- [ ] Module-agnostic

**Environment**
- OS:           [e.g., Ubuntu 24.04]
- Rust:         [e.g., 1.75.0]
- Solana CLI:   [e.g., 1.18.x]
- Anchor:       [e.g., 0.30.x]
- Cluster:      [localnet / devnet / mainnet]
- SDK version:  [e.g., 8.0.0]

**Logs / Error output**
</code></pre>
<pre><code>
### 11.2 Feature Requests

Use the `Feature Request` issue template. Include:

- Problem statement (what's missing or painful)
- Proposed solution
- Which layer(s) and module(s) affected
- Security implications (if any)
- Compliance implications (if any) — reference Compliance Integration Guide section

### 11.3 Labels

| Label | Meaning |
|---|---|
| `good-first-issue` | Suitable for new contributors |
| `bug` | Confirmed bug |
| `feature` | New functionality |
| `security` | Security-sensitive (restricted visibility) |
| `compliance` | Compliance-sensitive (Legal Counsel review) |
| `P0-critical` | Production impact — immediate response |
| `P1-high` | Significant but not production-blocking |
| `layer-2` | Affects Transfer Hook |
| `layer-4` | Affects AMM |
| `layer-6` | Affects Oracle Network |
| `module-1` | Equities-specific |
| `module-2` | Real Estate-specific |
| `module-3` | CORECM-specific |
| `sdk` | SDK change |
| `docs` | Documentation |
| `needs-certora` | Requires formal re-verification |
| `needs-audit-review` | May invalidate prior audit finding |

---

## 12. Review Criteria

### 12.1 Approval Matrix

| Change Scope | Required Approvers | CI Gates |
|---|---|---|
| Documentation only | 1 maintainer | Lint |
| Tests only | 1 maintainer | Unit + integration |
| SDK / API | 1 maintainer | Unit + integration + lint |
| Infrastructure | 1 maintainer + DevOps | Unit + lint |
| Feature (non-security) | 1 maintainer + CTO | Full test suite |
| Bug fix (security) | CTO + 2 maintainers | Full suite + fuzz |
| Transfer Hook change | CTO + 2 maintainers | Full suite + fuzz + Certora |
| AMM / Pool change | CTO + 2 maintainers | Full suite + fuzz + Certora |
| Module 2 / Module 3 specific | CTO + Compliance Lead | Full suite + module scenario tests |
| Release | CTO + 2 maintainers | Full suite + fuzz + Certora + load + chaos + reproducible build |

### 12.2 Merge Rules

- **Squash merge** for all PRs to `develop` (clean commit history; one logical change per commit on `develop`)
- **Merge commit** for `release/*` → `main` (preserve release structure)
- **Delete branch** after merge (automatic via repo settings)
- **No force push** on `develop` or `main`
- **No direct push** to `main` ever; only via approved PR from `release/*` or `hotfix/*`

### 12.3 Stale PRs

PRs with no activity for 14 days receive a `stale` label and a comment. After 7 more days, they are closed. Re-open by commenting and addressing the outstanding feedback.

---

## 13. License

RWA Tokens is released under the **Business Source License 1.1 (BSL 1.1)** [10].

- Source code is viewable and auditable by anyone
- Production use requires a commercial license from Groovy Company, Inc.
- After the Change Date specified in `LICENSE`, the code converts to **Apache License 2.0** [11]
- Contributions are licensed under the same terms

By submitting a pull request, you agree that your contribution is licensed under the BSL 1.1 (with future Apache 2.0 conversion) and that you have the right to license the contribution under those terms.

---

## 14. Terminology Authority

Using the wrong term in documentation, code comments, or commit messages can create regulatory confusion. CI runs a terminology linter against the prohibited list below; PRs containing prohibited terms are rejected automatically.

### 14.1 Always use

| Term | Context |
|---|---|
| RWA Tokens | Platform name |
| Groovy Company, Inc. | Operating entity (Wyoming corporation, CIK 1499275) |
| Common Class B | Backing instrument for third-party ST22 tokens |
| ST22 Digital Securities | Token classification for issuer equity tokens |
| GROO Utility Token | GROO — explicitly NOT a security |
| Empire Stock Transfer | Qualified custodian and sole ST22 issuer-onboarding authority |
| Pacific Stock Transfer | GROO common stock transfer agent |
| VStock Transfer | PNXP common stock transfer agent |
| CEDEX | Compliant Exchange for Digital Securities |
| cedex.market | Trading venue URL |
| rwatokens.net | Platform URL |
| Legal Counsel | Legal advisory role |
| Reg D / Reg S / Reg CF | Offering exemptions (no qualifiers like "506(c)") |
| OTCID | OTC Markets Basic Market tier |
| Transfer Hook | SPL Token-2022 compliance mechanism |
| Module 1 / 2 / 3 | Equities / Real Estate / CORECM |

### 14.2 Never use

| Prohibited | Correct | Why |
|---|---|---|
| OTCM Protocol | RWA Tokens | Platform rebranded May 1, 2026 |
| OTCM (standalone) | RWA Tokens (or contextual replacement) | Abbreviation retired from external docs |
| otcm.io / cedex.otcm.io / otcm.vip | rwatokens.net / cedex.market | URLs obsolete |
| Series M / Preferred Series M | Common Class B | SEC Crypto Task Force directive March 2026 |
| Security Meme Token / SMT | ST22 Digital Securities | Terminology replaced in V8 |
| Howey Shield | *(removed entirely)* | Framework obsolete |
| GROO STO / OTCM STO / OTCM Security Token | GROO Utility Token | GROO is NOT an STO |
| Pink Current | OTCID | OTC Markets Group renamed tier |
| Berj Abajian / John Morgan / Jeff Turner / JDT Legal | *(removed; use "Legal Counsel" if needed)* | Personnel no longer with team |
| Rule 506(c) | Reg D | Drop the qualifier |
| New Jersey / Georgia governing law | Wyoming | Groovy Company, Inc. is a Wyoming corporation |
| "illiquid OTC microcap" | Professional, capability-led framing | No distress narratives |
| "trapped shareholders" | Professional, capability-led framing | No broken-market narratives |
| OTCM Protocol Inc. (as platform entity) | Groovy Company, Inc. | Florida corp is a separate entity under evaluation, not a substitute |

---

## 15. References

- [1] SEC Cybersecurity Risk Management, Strategy, Governance, and Incident Disclosure rule, 17 CFR §229.106 and Form 8-K Item 1.05.
- [2] Contributor Covenant 2.1. https://www.contributor-covenant.org/version/2/1/code_of_conduct/
- [3] Reproducible Builds project. *Verifying that software is built from a given source.* https://reproducible-builds.org/
- [4] Conventional Commits 1.0.0. https://www.conventionalcommits.org/en/v1.0.0/
- [5] Rust API Guidelines. *C-OVERFLOW: Arithmetic should use checked, wrapping, or saturating methods.* https://rust-lang.github.io/api-guidelines/dependability.html
- [6] ECMAScript Language Specification. *Number.MAX_SAFE_INTEGER == 2^53 − 1.* TC39, ECMA-262 §21.1.2.6.
- [7] Keep a Changelog 1.1.0. https://keepachangelog.com/en/1.1.0/
- [8] RFC 9580 — *OpenPGP.* IETF, July 2024.
- [9] FIRST. *Coordinated Vulnerability Disclosure.* https://www.first.org/global/sigs/vulnerability-coordination/multiparty/cvd/
- [10] Business Source License 1.1. https://mariadb.com/bsl11/
- [11] Apache License 2.0. https://www.apache.org/licenses/LICENSE-2.0
- [12] U.S. Securities and Exchange Commission and U.S. Commodity Futures Trading Commission. *Joint Release Nos. 33-11412 and 34-105020 — Project Crypto.* March 17, 2026.
- [13] U.S. Securities and Exchange Commission. *Joint Staff Statement on Tokenized Securities.* January 28, 2026.
- [14] Anchor framework. *Verifiable builds.* https://www.anchor-lang.com/docs/verifiable-builds
- [15] SPL Token-2022 Transfer Hook Extension specification. https://spl.solana.com/token-2022/extensions

---

## Quick Reference

</code></pre>
<p>SETUP:        git clone → yarn install → anchor build → anchor test
BRANCH:       fix/142-description  or  feat/205-description
COMMIT:       fix(hook): correct wallet limit boundary at exactly 4.99%
PR:           Fill template → CI passes → required approvals → squash merge
STYLE:        cargo fmt + cargo clippy (zero warnings) + cargo audit + prettier + eslint
SECURITY:     Touches L2 / L4 / L6 / keys? → CTO + 2 reviewers + Certora + threat assessment
MODULE:       Touches M2 / M3 specific? → CTO + Compliance Lead + module scenario test
TERMINOLOGY:  Common Class B (not Series M). GROO Utility Token (not STO). RWA Tokens (not OTCM Protocol).
REPORT VULN:  security@rwatokens.net (NEVER in public issues)</p>
<pre><code>
---

## Related Documentation

- [Deployment Guide](Deployment-Guide) — Build, deploy, verify procedures
- [Testing Guide](Testing-Guide) — Test methodology, coverage requirements, build reproducibility
- [Smart Contract Reference](Smart-Contract-Reference) — Program specifications and 42-control catalog
- [Security Model](Security-Model) — Threat model, key management, bug bounty
- [Compliance Integration Guide](Compliance-Integration-Guide) — Regulatory mapping for the 42 controls and three modules
- [Incident Response Playbook](Incident-Response-Playbook) — Module-aware runbooks for production incidents
- [Architecture Decisions](Architecture-Decisions) — ADR-001 through ADR-010

---

*RWA Tokens Contributing Guide · Groovy Company, Inc. · CIK 1499275 · Wyoming · Confidential*
</code></pre>
</body></html># Contributing to RWA Tokens

**Code Standards · PR Process · Security-Critical Rules · Documentation Requirements**

Thank you for your interest in contributing to RWA Tokens. This document defines the standards, processes, and requirements for contributing to a securities-grade infrastructure codebase. The 42 immutable Transfer Hook controls protect real investors holding real equity in real issuers across three asset modules (Equities, Real Estate, CORECM). Every contribution must meet the security bar that responsibility demands.

> **Why the bar is high.** A bug in `rwa_transfer_hook` is not a bug — it is a regulatory non-conformance under SEC Category 1 Model B Req. 5 ("verifiable on-chain"). A weakened control means a compliance violation, which means a Form 8-K Item 1.05 disclosure obligation [1] and potential SEC enforcement. The PR review process below exists because the cost of a mistake is not "fix in next release"; it is litigation. Read this guide before you write code.

---

## Table of Contents

1. Code of Conduct
2. Getting Started
3. Development Environment
4. Branch Strategy
5. Commit Standards
6. Pull Request Process
7. Code Style
8. Documentation Requirements
9. Security-Critical Contributions
10. **Module-Aware Contribution Rules**
11. Issue Reporting
12. Review Criteria
13. License
14. Terminology Authority
15. References

---

## 1. Code of Conduct

RWA Tokens follows the [[Contributor Covenant v2.1](https://www.contributor-covenant.org/version/2/1/code_of_conduct/)](https://www.contributor-covenant.org/version/2/1/code_of_conduct/) [2]. All interactions — issues, PRs, discussions, code review — must be professional, constructive, and respectful. Violations are addressed by maintainers and may result in contribution privileges being revoked.

### Key Principles

- Technical disagreements are resolved with evidence, not authority. Cite the spec, the audit finding, the regulatory citation, the fuzz seed — not the title of the person making the argument.
- Code review feedback is about the code, not the person.
- Every contributor's time is valuable — respond to review comments within 48 hours or indicate you need more time.
- Security vulnerabilities are reported privately (see Section 9), never in public issues.

---

## 2. Getting Started

### 2.1 Contribution Types

| Type | Examples | Reviewers | Security Review? |
|---|---|---|---|
| **Bug fix** | Error handling, edge case, UI issue | 1 maintainer | Yes if touches Transfer Hook / AMM / oracle / keys |
| **Feature** | New endpoint, SDK method, monitoring | 1 maintainer + CTO | Yes if touches Transfer Hook / AMM / oracle / keys |
| **Transfer Hook change** | Any change to 42 controls | CTO + 2 maintainers + Certora | **Always** |
| **AMM / Pool change** | CPMM logic, fee routing | CTO + 1 maintainer + Certora | **Always** |
| **Oracle change** | Custody, OFAC, AML, TWAP, EDGAR | CTO + 1 maintainer + chaos test re-run | **Always** |
| **Module-specific scenario** | M2 FIRPTA, M3 CFIUS pre-screen | CTO + Compliance Lead | **Always** |
| **Documentation** | Wiki, README, code comments | 1 maintainer | No |
| **Test** | New tests, coverage improvement | 1 maintainer | No |
| **Infrastructure** | CI/CD, monitoring, deployment | 1 maintainer + DevOps | No |

### 2.2 Before You Start

1. **Check existing issues** — your idea may already be tracked. Search before you open.
2. **Open a discussion** — for non-trivial features, open a GitHub Discussion before writing code. This avoids wasted work when your design conflicts with a planned change.
3. **Claim the issue** — comment on the issue to indicate you're working on it. Maintainers will assign it to you.
4. **Read the architecture** — understand which layer your change affects. See [[Architecture Decisions](https://claude.ai/chat/Architecture-Decisions)](Architecture-Decisions) (ADR-001 through ADR-010) and [[Compliance Integration Guide](https://claude.ai/chat/Compliance-Integration-Guide)](Compliance-Integration-Guide).

### 2.3 First-Time Contributors

Good first issues are labeled `good-first-issue`. These are typically:

- Documentation improvements
- Test coverage additions (more boundary tests for existing controls)
- Error message clarity
- SDK convenience methods
- Monitoring dashboard additions

> **Hard rule.** First-time contributor PRs never touch Transfer Hook control logic, CPMM arithmetic, or oracle verification. If a `good-first-issue` ticket appears to require those changes, it was mislabeled — flag it for the maintainers.

---

## 3. Development Environment

### 3.1 Setup

```bash
# Clone
git clone https://github.com/groovy-company/rwa-tokens.git
cd rwa-tokens

# Install dependencies
yarn install --frozen-lockfile

# Build all programs
anchor build

# Start local validator with Token-2022 loaded
solana-test-validator \
  --bpf-program TokenzQdBNbLqP5VEhdkAS6EPFLC1PHnBqCXEpPxuEb \
    target/deploy/spl_token_2022.so \
  --reset --quiet

# Run tests
anchor test --skip-local-validator
```

### 3.2 Required Tools

| Tool | Version | Install |
|---|---|---|
| Rust | 1.75+ | `rustup update stable` |
| Solana CLI | 1.18+ | `sh -c "$(curl -sSfL https://release.anza.xyz/stable/install)"` |
| Anchor | 0.30+ | `cargo install --git https://github.com/coral-xyz/anchor anchor-cli` |
| Node.js | 20 LTS | `nvm install 20 && nvm use 20` |
| Yarn | 4+ | `corepack enable && yarn set version stable` |
| jq | latest | `brew install jq` / `apt install jq` |
| cargo-fmt, cargo-clippy | with toolchain | `rustup component add rustfmt clippy` |
| cargo-audit | latest | `cargo install cargo-audit` |
| cargo-tarpaulin | latest | `cargo install cargo-tarpaulin` |

### 3.3 IDE Configuration

VS Code is recommended; the repo ships a workspace settings file:

```json
// .vscode/settings.json
{
  "rust-analyzer.check.command": "clippy",
  "rust-analyzer.check.extraArgs": ["--", "-D", "warnings"],
  "editor.formatOnSave": true,
  "[rust]":       { "editor.defaultFormatter": "rust-lang.rust-analyzer" },
  "[typescript]": { "editor.defaultFormatter": "esbenp.prettier-vscode" }
}
```

**Recommended extensions:** `rust-analyzer`, Solana (by Solana Labs), Prettier, ESLint.

> **Why `formatOnSave` is non-negotiable.** CI rejects unformatted code. Local pre-commit formatting eliminates the round-trip of "format push, CI red, fix push, CI green" that wastes everyone's time and clutters the commit history.

---

## 4. Branch Strategy

### 4.1 Branch Naming

```
<type>/<issue-number>-<short-description>

Examples:
  fix/142-custody-oracle-stale-check
  feat/205-sdk-batch-holding-query
  docs/310-oracle-integration-guide
  test/401-circuit-breaker-boundary
  chore/500-ci-fuzz-target
  security/612-stale-attestation-edge-case
  release/v8.1.0
  hotfix/700-control-42-cancel-pending
```

### 4.2 Branch Types

| Prefix | Use | Merges To |
|---|---|---|
| `fix/` | Bug fixes | `develop` |
| `feat/` | New features | `develop` |
| `docs/` | Documentation only | `develop` |
| `test/` | Test additions/improvements | `develop` |
| `chore/` | CI/CD, tooling, dependencies | `develop` |
| `security/` | Security-critical fixes | `develop` (expedited review) |
| `release/` | Release preparation | `main` (maintainers only) |
| `hotfix/` | Production emergency fix | `main` (CTO approval required) |

### 4.3 Protected Branches

| Branch | Protection | Who Can Merge |
|---|---|---|
| `main` | 2 approvals + CI pass + CTO sign-off + signed tag | Maintainers only |
| `develop` | 1 approval + CI pass | Maintainers |
| `release/*` | 2 approvals + full test suite + Certora + reproducible build | CTO (Frank Yglesias) |

> **Why `main` requires a signed tag.** Reproducible builds (Testing Guide §12) start from a specific commit. If `main` can be force-pushed or re-tagged, the SHA-256 audit chain breaks. The signed tag is the immutable anchor that auditors verify against [3].

---

## 5. Commit Standards

### 5.1 Format — Conventional Commits

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

Reference: [[Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/)](https://www.conventionalcommits.org/en/v1.0.0/) [4]. CI enforces the spec via `commitlint`.

### 5.2 Types

| Type | Description | Example |
|---|---|---|
| `fix` | Bug fix | `fix(hook): correct wallet limit boundary at exactly 4.99%` |
| `feat` | New feature | `feat(sdk): add batch holding period query` |
| `docs` | Documentation | `docs(wiki): add oracle integration guide` |
| `test` | Test addition/fix | `test(amm): add u128 overflow fuzz target` |
| `refactor` | Code restructure (no behavior change) | `refactor(hook): extract control validation into module` |
| `perf` | Performance improvement | `perf(amm): reduce CU by caching oracle read` |
| `chore` | Tooling, CI, dependencies | `chore(ci): add cargo-tarpaulin coverage gate` |
| `security` | Security-related change | `security(hook): fix stale attestation edge case` |

### 5.3 Scopes

| Scope | Maps to crate / area |
|---|---|
| `hook` | `rwa_transfer_hook` — 42 controls |
| `amm` | `rwa_amm` — CPMM engine |
| `pool` | `rwa_liquidity_pool` — Global Pool (immutable) |
| `gov` | `rwa_governance` |
| `oracle` | `rwa_oracle_aggregator` |
| `sdk` | `@rwa-tokens/sdk` TypeScript package |
| `api` | CEDEX REST/WebSocket API |
| `ci` | GitHub Actions, CI/CD |
| `docs` | Documentation, wiki |
| `infra` | Self-hosted GitLab CE / Penpot / Plane / IPFS, CI/CD, monitoring, RPC |

### 5.4 Rules

- Subject line: imperative mood, ≤72 characters, no trailing period
- Body: explain *what* and *why*, not *how* (the code shows how)
- Reference issue: `Closes #142` or `Refs #205`
- Security commits: include `SECURITY:` prefix in body if applicable
- Breaking changes: use `!` after type/scope (e.g. `feat(sdk)!: change BigInt return type`) and a `BREAKING CHANGE:` footer

### 5.5 Worked Example

```
fix(hook): correct holding period boundary check

The boundary check used `>` instead of `>=` for the holding
period comparison, allowing transfers exactly at the threshold
to incorrectly fail.

Rule 144 (6 months) and Reg S (12 months) should pass when
elapsed time equals holding_period_secs, not only when it
exceeds it. The implementation now matches the spec at HP-24
and the unit test test_us_exact_six_month_boundary.

SECURITY: This affects Control 24 (HP-24) behavior at exact
boundaries. No exploit path; off-by-one in the safer direction
(rejecting a valid transfer rather than allowing an invalid one).

Closes #142
```

---

## 6. Pull Request Process

### 6.1 PR Template

Every PR must use the repository's PR template. CI rejects PRs that don't have the required sections filled.

```markdown
## Description
<!-- What does this PR do? Why is it needed? -->

## Type
<!-- fix / feat / docs / test / refactor / perf / chore / security -->

## Layer Impact
<!-- Which layers of the nine-layer stack does this touch? -->
- [ ] Layer 1 (Solana Foundation)
- [ ] Layer 2 (Transfer Hook — 42 controls)
- [ ] Layer 3 (Liquidity Pool)
- [ ] Layer 4 (AMM)
- [ ] Layer 5 (CEDEX)
- [ ] Layer 6 (Oracle Network)
- [ ] Layer 7 (Governance)
- [ ] Layer 8 (Wallet)
- [ ] Layer 9 (AI / IDOS)
- [ ] SDK / API
- [ ] Infrastructure / CI
- [ ] Documentation only

## Module Impact
- [ ] Module 1 — Equities
- [ ] Module 2 — Real Estate (SPE flow / FIRPTA queue)
- [ ] Module 3 — CORECM (CFIUS pre-screen / 5% UBO)
- [ ] All modules
- [ ] Module-agnostic (runtime mechanics only)

## Security Impact
<!-- Does this change affect any Transfer Hook control, oracle verification,
     CPMM arithmetic, fee routing, or key management? -->
- [ ] No security impact
- [ ] Security impact — requires security review (see §9 template)

## Testing
- [ ] Unit tests added/updated
- [ ] Integration tests added/updated
- [ ] Fuzz testing verified (if applicable)
- [ ] Formal verification re-run (if applicable)
- [ ] Module-specific scenario added (if applicable)

## Checklist
- [ ] `cargo fmt --all` — clean
- [ ] `cargo clippy --workspace -- -D warnings` — zero warnings
- [ ] `cargo audit` — zero advisories
- [ ] `cargo test --workspace` — all pass
- [ ] `anchor test` — all pass (if applicable)
- [ ] Documentation updated (if applicable)
- [ ] Changelog entry added (if user-facing change)
- [ ] Terminology audit — no obsolete terms (see §14)
```

### 6.2 Review Process

```
CONTRIBUTOR                    REVIEWERS                    MERGE
    │                              │                          │
    ├─ Open PR ──────────────────► │                          │
    │                              │                          │
    │  ◄─── Review comments ───────┤                          │
    │                              │                          │
    ├─ Address feedback ──────────►│                          │
    │                              │                          │
    │  ◄─── Approval(s) ──────────┤                          │
    │                              │                          │
    │         CI PASSES ───────────┼─────────────────────────►│
    │                              │                          │
    │                              │              Maintainer merges
```

### 6.3 Review SLAs

| PR Type | First Review | Merge (after approval) |
|---|---|---|
| Documentation | 24 hours | Same day |
| Tests | 24 hours | Same day |
| Bug fix | 48 hours | 24 hours |
| Feature | 72 hours | 48 hours |
| Security-critical | 24 hours (expedited) | CTO approval required |
| Hotfix | Immediate (paged) | CTO + 1 maintainer |

### 6.4 What Reviewers Look For

| Area | Criteria |
|---|---|
| **Correctness** | Does the code do what the PR description says? Edge cases handled? Boundary conditions tested? |
| **Security** | Any new attack surface? Any weakened controls? Any key management changes? |
| **Tests** | Are new code paths tested? Coverage maintained at thresholds? Boundary conditions present? |
| **Performance** | Compute Unit (CU) impact? Latency impact? Memory impact? Regressions ≤5% from baseline. |
| **Style** | Matches conventions in §7? `cargo fmt` + `cargo clippy` clean? |
| **Documentation** | Public functions documented with `///`? README/wiki updated if needed? |
| **Terminology** | Correct V8 terminology only (see §14)? No obsolete terms? |
| **Module fit** | If module-specific, does it correctly use module overlay (M2 FIRPTA, M3 CFIUS) without polluting module-agnostic core? |

---

## 7. Code Style

### 7.1 Rust

```bash
# Format check (must pass CI)
cargo fmt --all -- --check

# Lint check (must pass CI — zero warnings)
cargo clippy --workspace --all-targets -- -D warnings

# Security advisories (must pass CI — zero advisories)
cargo audit --deny warnings
```

#### Mandatory conventions

```rust
// ✓ Use checked arithmetic — NEVER raw operators on financial values
let result = amount
    .checked_mul(fee_bps as u64)
    .ok_or(TransferHookError::ArithmeticOverflow)?;

// ✗ NEVER do this — panics on overflow, audit-blocking
let result = amount * fee_bps as u64;

// ✓ Use descriptive error variants from the catalog
return Err(TransferHookError::WalletConcentrationExceeded.into());

// ✗ NEVER use generic errors — opaque to indexers and incident response
return Err(ProgramError::Custom(1));

// ✓ Document public functions with /// — error codes especially
/// Verifies the custody oracle attestation is valid and fresh.
///
/// # Errors
/// - `CustodyDiscrepancy` (6001): token supply exceeds custodied Common B shares
/// - `CustodyOracleUnavailable` (6002): attestation stale (>1 slot)
pub fn verify_custody_oracle(oracle: &CustodyOracle, clock: &Clock) -> Result<()> {
    // ...
}

// ✓ Use named constants, not magic numbers
pub const MAX_WALLET_PERCENT_BPS: u16 = 499;            // 4.99%
pub const RULE_144_HOLDING_SECS: i64  = 15_552_000;     // 6 months
pub const REG_S_HOLDING_SECS:    i64  = 31_536_000;     // 12 months

// ✗ NEVER hardcode values
if wallet_percent > 499 { /* ... */ }
```

> **Why checked arithmetic.** Solana programs panic on overflow, which converts a recoverable error into an aborted transaction with no useful error code. An attacker controlling pool reserves can craft inputs that overflow naive arithmetic — the k-only-grows invariant fuzz test (Testing Guide §5.3) catches this in CI. Every audited Solana program uses checked arithmetic on every financial operation [5].

#### Naming conventions

| Item | Convention | Example |
|---|---|---|
| Structs | PascalCase | `SecurityConfig`, `HoldingPeriodAccount` |
| Functions | snake_case | `verify_custody_oracle`, `check_wallet_limit` |
| Constants | SCREAMING_SNAKE | `MAX_WALLET_PERCENT_BPS`, `RULE_144_HOLDING_SECS` |
| Modules | snake_case | `security_config`, `holding_period` |
| Error variants | PascalCase | `WalletConcentrationExceeded`, `TokensLocked` |
| PDA seeds | byte literals | `b"security-config"`, `b"holding-period"` |
| Program crates | snake_case + `rwa_` | `rwa_transfer_hook`, `rwa_amm` |

### 7.2 TypeScript

```bash
# Format check (must pass CI)
yarn prettier --check "**/*.ts"

# Lint check (must pass CI — zero errors)
yarn eslint "**/*.ts"
```

#### Mandatory conventions

```typescript
// ✓ Explicit types on public API boundaries
export async function getSecurityConfig(mint: PublicKey): Promise<SecurityConfig> {
  // ...
}

// ✓ Use BigInt for token amounts — never number
const amount: bigint = 50_000_000_000n;

// ✗ NEVER use number for token amounts (precision loss above 2^53)
const amount: number = 50_000_000_000;

// ✓ Handle errors with typed catches
try {
  await client.cedex.placeOrder(params);
} catch (error) {
  if (error instanceof TransferHookError) {
    console.log(error.code, error.controlId);
  }
}

// ✓ Document exported functions with JSDoc
/**
 * Verifies an ST22 mint has the RWA Tokens Transfer Hook permanently attached.
 *
 * @param connection - Solana RPC connection
 * @param mint - Mint address to verify
 * @returns true if the hook program ID matches the canonical address
 * @throws Never — returns false on any inconsistency
 */
export async function isST22Mint(
  connection: Connection,
  mint: PublicKey,
): Promise<boolean> {
  // ...
}
```

> **Why BigInt for token amounts.** JavaScript `number` is IEEE 754 double-precision; precision is lost above 2^53 ≈ 9.0 × 10^15. ST22 mints commonly have 9 decimals and total supplies of 10^9, putting the lamport-equivalent figure at 10^18 — well into the corruption zone. A single-cent rounding error in production becomes a 1:1 backing violation, which becomes Error 6001, which becomes a Form 8-K. Use `bigint` [6].

### 7.3 Documentation Comments

- Every public function in `programs/*/src/`: doc comment with `# Errors` section listing every error code returned
- Every public TypeScript export: JSDoc with `@param`, `@returns`, and `@throws`
- Every program instruction: link to the relevant ADR and the Compliance Integration Guide control ID

---

## 8. Documentation Requirements

### 8.1 Code-level documentation

Every contribution that introduces or modifies a public API must update the inline documentation. CI runs `cargo doc --workspace --no-deps -D warnings` — undocumented public items are a build failure.

### 8.2 Wiki documentation

| Change Type | Wiki update required? |
|---|---|
| New Transfer Hook control | Yes — Smart Contract Reference + Compliance Integration Guide |
| New oracle | Yes — Oracle Integration Guide |
| New SDK method | Yes — SDK Reference |
| New API endpoint | Yes — CEDEX API Reference + CEDEX API Changelog |
| New error code | Yes — Smart Contract Reference (error catalog) |
| New module-specific scenario | Yes — Compliance Integration Guide + Testing Guide §9 |
| New ADR-worthy decision | Yes — Architecture Decision Records |

### 8.3 Changelog

User-facing changes require an entry in `CHANGELOG.md` under the appropriate `## [Unreleased]` section. Format follows [[Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/)](https://keepachangelog.com/en/1.1.0/) [7]:

```markdown
## [Unreleased]

### Added
- feat(sdk): batch `getHoldingPeriod` query for paginated investor lists (#205)

### Changed
- fix(hook): boundary check on HP-24 now uses `>=` to match Rule 144 spec (#142)

### Security
- security(hook): close stale-attestation edge case in CV-04 (#612, CVE-2026-XXXX)
```

---

## 9. Security-Critical Contributions

### 9.1 What is "security-critical"?

Any change that touches:

- Transfer Hook control logic (any of the 42 controls catalogued CV-01 through REG-42)
- CPMM arithmetic (`calculate_output_amount` and related functions)
- Fee routing or distribution
- Oracle verification (Ed25519, staleness, 2-of-3 consensus)
- Key management (multi-sig, upgrade authority, timelock)
- PDA derivation seeds
- Error code definitions or behavior
- Account schema changes

### 9.2 Security-Critical PR Requirements

| Requirement | Standard PR | Security-Critical PR |
|---|---|---|
| Reviewers | 1 maintainer | **Frank Yglesias (CTO) + 2 maintainers** |
| Unit tests | Required | Required — 100% coverage of changed paths |
| Integration tests | Required | Required — E2E lifecycle must pass |
| Fuzz testing | Not required | Required — 100,000 runs on affected target, no crashes |
| Formal verification | Not required | **Required — all 6 Certora invariants must re-pass** |
| Threat assessment | Not required | **Required — see template below** |
| Audit firm notification | Not required | **Required if invalidates an existing finding** |
| Changelog | If user-facing | Always |

### 9.3 Threat Assessment Template

Security-critical PRs must include this section in the description:

```markdown
## Security Assessment

### Threat Analysis
<!-- What attack vectors does this change introduce, modify, or mitigate?
     Reference STRIDE categories or specific CVE patterns where applicable. -->

### Control Impact
<!-- Which of the 42 Transfer Hook controls are affected? List by ID
     (CV-01, IV-08, PL-16, CB-20, HP-24, SC-30, PC-35, GOV-41, REG-42, etc.) -->

### Invariant Impact
<!-- Which Certora invariants (E.1–E.6) are affected? -->

### Audit Impact
<!-- Does this change invalidate or contradict any finding from prior audits
     (Trail of Bits / OtterSec / Halborn)? Identify the finding by report
     section + finding ID. -->

### Formal Verification Output
- [ ] All 6 Certora invariants re-verified on the new code
- [ ] Certora output (or hash thereof) attached to PR
- [ ] No timeout or unsoundness warnings
```

### 9.4 Vulnerability Reporting

> **DO NOT** report security vulnerabilities in public GitHub issues. A public disclosure before patch deployment can be weaponized within hours.

| Channel | Contact |
|---|---|
| Email | `security@rwatokens.net` |
| Encrypted | PGP key at `https://rwatokens.net/.well-known/pgp.asc` (RFC 9580 [8]) |
| Response SLA | Acknowledgment: 24 hours · Triage: 72 hours · Patch ETA: per severity |
| Bug bounty | Up to $100,000 for critical vulnerabilities (Security Model §13) |

See [[Security Model — Responsible Disclosure](https://claude.ai/chat/Security-Model)](Security-Model) for full process. Coordinated disclosure follows the FIRST CVD framework [9].

---

## 10. Module-Aware Contribution Rules

The 42 controls and the runtime mechanics are identical across Module 1 (Equities), Module 2 (Real Estate), and Module 3 (CORECM). What differs is the off-chain compliance overlay. Contributions that touch module-specific paths require additional review beyond the standard CTO sign-off.

### 10.1 When module-aware rules apply

| Module | Triggers |
|---|---|
| **Module 2 — Real Estate** | Changes to FIRPTA withholding queue (off-chain), tripartite SPE template, NRS Chapter 92A.105 conversion flow, lender-consent breach handling, title-defect PC-38 path |
| **Module 3 — CORECM** | Changes to CFIUS pre-screen logic, 5% UBO threshold (vs. 25% FinCEN baseline), USGS Critical Minerals classification map, MSHA POV / Imminent Danger handling, EAR/ITAR pre-screen, OFAC Section 232 integration |
| **Module 1 — Equities** | Changes to OTC tier feed (OTCID, Caveat Emptor), HP-25 reporting-issuer flag for Reg S 6/12-month bifurcation, IDOS scoring inputs |

### 10.2 Additional review requirements

| Module | Additional reviewer | Additional verification |
|---|---|---|
| Module 2 | Compliance Lead (Legal Counsel) | FIRPTA scenario test in `tests/e2e/module-2/`; Nevada NRS 92A.105 conversion regression test |
| Module 3 | Compliance Lead + IC (CTO) | CFIUS scenario test in `tests/e2e/module-3/`; selective Control 42 path verification |
| Module 1 | Compliance Lead | OTC tier transition regression; HP-25 reporting/non-reporting bifurcation test |

### 10.3 Cross-module equivalence rule

**Hard rule.** Any change to `programs/transfer-hook/` must preserve cross-module runtime equivalence. The module-equivalence integration test (Testing Guide §9.4) asserts that all three modules execute identical 42-control sets on every transfer. A PR that breaks this test is rejected without further review.

> **Why this rule exists.** The architectural promise to regulators and issuers is that "the runtime is the same; only the off-chain overlay differs." If a Transfer Hook change introduces module-conditional control logic at the on-chain level, that promise is broken. Module-specific behavior belongs in the off-chain overlay services, not in the Transfer Hook program. This is non-negotiable.

---

## 11. Issue Reporting

### 11.1 Bug Reports

Use the `Bug Report` issue template:

```markdown
**Describe the bug**
Clear, concise description.

**To Reproduce**
1. Step one
2. Step two
3. Error observed

**Expected behavior**
What should have happened.

**Module**
- [ ] Module 1 (Equities)
- [ ] Module 2 (Real Estate)
- [ ] Module 3 (CORECM)
- [ ] Module-agnostic

**Environment**
- OS:           [e.g., Ubuntu 24.04]
- Rust:         [e.g., 1.75.0]
- Solana CLI:   [e.g., 1.18.x]
- Anchor:       [e.g., 0.30.x]
- Cluster:      [localnet / devnet / mainnet]
- SDK version:  [e.g., 8.0.0]

**Logs / Error output**
```
```

### 11.2 Feature Requests

Use the `Feature Request` issue template. Include:

- Problem statement (what's missing or painful)
- Proposed solution
- Which layer(s) and module(s) affected
- Security implications (if any)
- Compliance implications (if any) — reference Compliance Integration Guide section

### 11.3 Labels

| Label | Meaning |
|---|---|
| `good-first-issue` | Suitable for new contributors |
| `bug` | Confirmed bug |
| `feature` | New functionality |
| `security` | Security-sensitive (restricted visibility) |
| `compliance` | Compliance-sensitive (Legal Counsel review) |
| `P0-critical` | Production impact — immediate response |
| `P1-high` | Significant but not production-blocking |
| `layer-2` | Affects Transfer Hook |
| `layer-4` | Affects AMM |
| `layer-6` | Affects Oracle Network |
| `module-1` | Equities-specific |
| `module-2` | Real Estate-specific |
| `module-3` | CORECM-specific |
| `sdk` | SDK change |
| `docs` | Documentation |
| `needs-certora` | Requires formal re-verification |
| `needs-audit-review` | May invalidate prior audit finding |

---

## 12. Review Criteria

### 12.1 Approval Matrix

| Change Scope | Required Approvers | CI Gates |
|---|---|---|
| Documentation only | 1 maintainer | Lint |
| Tests only | 1 maintainer | Unit + integration |
| SDK / API | 1 maintainer | Unit + integration + lint |
| Infrastructure | 1 maintainer + DevOps | Unit + lint |
| Feature (non-security) | 1 maintainer + CTO | Full test suite |
| Bug fix (security) | CTO + 2 maintainers | Full suite + fuzz |
| Transfer Hook change | CTO + 2 maintainers | Full suite + fuzz + Certora |
| AMM / Pool change | CTO + 2 maintainers | Full suite + fuzz + Certora |
| Module 2 / Module 3 specific | CTO + Compliance Lead | Full suite + module scenario tests |
| Release | CTO + 2 maintainers | Full suite + fuzz + Certora + load + chaos + reproducible build |

### 12.2 Merge Rules

- **Squash merge** for all PRs to `develop` (clean commit history; one logical change per commit on `develop`)
- **Merge commit** for `release/*` → `main` (preserve release structure)
- **Delete branch** after merge (automatic via repo settings)
- **No force push** on `develop` or `main`
- **No direct push** to `main` ever; only via approved PR from `release/*` or `hotfix/*`

### 12.3 Stale PRs

PRs with no activity for 14 days receive a `stale` label and a comment. After 7 more days, they are closed. Re-open by commenting and addressing the outstanding feedback.

---

## 13. License

RWA Tokens is released under the **Business Source License 1.1 (BSL 1.1)** [10].

- Source code is viewable and auditable by anyone
- Production use requires a commercial license from Groovy Company, Inc.
- After the Change Date specified in `LICENSE`, the code converts to **Apache License 2.0** [11]
- Contributions are licensed under the same terms

By submitting a pull request, you agree that your contribution is licensed under the BSL 1.1 (with future Apache 2.0 conversion) and that you have the right to license the contribution under those terms.

---

## 14. Terminology Authority

Using the wrong term in documentation, code comments, or commit messages can create regulatory confusion. CI runs a terminology linter against the prohibited list below; PRs containing prohibited terms are rejected automatically.

### 14.1 Always use

| Term | Context |
|---|---|
| RWA Tokens | Platform name |
| Groovy Company, Inc. | Operating entity (Wyoming corporation, CIK 1499275) |
| Common Class B | Backing instrument for third-party ST22 tokens |
| ST22 Digital Securities | Token classification for issuer equity tokens |
| GROO Utility Token | GROO — explicitly NOT a security |
| Empire Stock Transfer | Qualified custodian and sole ST22 issuer-onboarding authority |
| Pacific Stock Transfer | GROO common stock transfer agent |
| VStock Transfer | PNXP common stock transfer agent |
| CEDEX | Compliant Exchange for Digital Securities |
| cedex.market | Trading venue URL |
| rwatokens.net | Platform URL |
| Legal Counsel | Legal advisory role |
| Reg D / Reg S / Reg CF | Offering exemptions (no qualifiers like "506(c)") |
| OTCID | OTC Markets Basic Market tier |
| Transfer Hook | SPL Token-2022 compliance mechanism |
| Module 1 / 2 / 3 | Equities / Real Estate / CORECM |

### 14.2 Never use

| Prohibited | Correct | Why |
|---|---|---|
| OTCM Protocol | RWA Tokens | Platform rebranded May 1, 2026 |
| OTCM (standalone) | RWA Tokens (or contextual replacement) | Abbreviation retired from external docs |
| otcm.io / cedex.otcm.io / otcm.vip | rwatokens.net / cedex.market | URLs obsolete |
| Series M / Preferred Series M | Common Class B | SEC Crypto Task Force directive March 2026 |
| Security Meme Token / SMT | ST22 Digital Securities | Terminology replaced in V8 |
| Howey Shield | *(removed entirely)* | Framework obsolete |
| GROO STO / OTCM STO / OTCM Security Token | GROO Utility Token | GROO is NOT an STO |
| Pink Current | OTCID | OTC Markets Group renamed tier |
| Berj Abajian / John Morgan / Jeff Turner / JDT Legal | *(removed; use "Legal Counsel" if needed)* | Personnel no longer with team |
| Rule 506(c) | Reg D | Drop the qualifier |
| New Jersey / Georgia governing law | Wyoming | Groovy Company, Inc. is a Wyoming corporation |
| "illiquid OTC microcap" | Professional, capability-led framing | No distress narratives |
| "trapped shareholders" | Professional, capability-led framing | No broken-market narratives |
| OTCM Protocol Inc. (as platform entity) | Groovy Company, Inc. | Florida corp is a separate entity under evaluation, not a substitute |

---

## 15. References

- [1] SEC Cybersecurity Risk Management, Strategy, Governance, and Incident Disclosure rule, 17 CFR §229.106 and Form 8-K Item 1.05.
- [2] Contributor Covenant 2.1. https://www.contributor-covenant.org/version/2/1/code_of_conduct/
- [3] Reproducible Builds project. *Verifying that software is built from a given source.* https://reproducible-builds.org/
- [4] Conventional Commits 1.0.0. https://www.conventionalcommits.org/en/v1.0.0/
- [5] Rust API Guidelines. *C-OVERFLOW: Arithmetic should use checked, wrapping, or saturating methods.* https://rust-lang.github.io/api-guidelines/dependability.html
- [6] ECMAScript Language Specification. *Number.MAX_SAFE_INTEGER == 2^53 − 1.* TC39, ECMA-262 §21.1.2.6.
- [7] Keep a Changelog 1.1.0. https://keepachangelog.com/en/1.1.0/
- [8] RFC 9580 — *OpenPGP.* IETF, July 2024.
- [9] FIRST. *Coordinated Vulnerability Disclosure.* https://www.first.org/global/sigs/vulnerability-coordination/multiparty/cvd/
- [10] Business Source License 1.1. https://mariadb.com/bsl11/
- [11] Apache License 2.0. https://www.apache.org/licenses/LICENSE-2.0
- [12] U.S. Securities and Exchange Commission and U.S. Commodity Futures Trading Commission. *Joint Release Nos. 33-11412 and 34-105020 — Project Crypto.* March 17, 2026.
- [13] U.S. Securities and Exchange Commission. *Joint Staff Statement on Tokenized Securities.* January 28, 2026.
- [14] Anchor framework. *Verifiable builds.* https://www.anchor-lang.com/docs/verifiable-builds
- [15] SPL Token-2022 Transfer Hook Extension specification. https://spl.solana.com/token-2022/extensions

---

## Quick Reference

```
SETUP:        git clone → yarn install → anchor build → anchor test
BRANCH:       fix/142-description  or  feat/205-description
COMMIT:       fix(hook): correct wallet limit boundary at exactly 4.99%
PR:           Fill template → CI passes → required approvals → squash merge
STYLE:        cargo fmt + cargo clippy (zero warnings) + cargo audit + prettier + eslint
SECURITY:     Touches L2 / L4 / L6 / keys? → CTO + 2 reviewers + Certora + threat assessment
MODULE:       Touches M2 / M3 specific? → CTO + Compliance Lead + module scenario test
TERMINOLOGY:  Common Class B (not Series M). GROO Utility Token (not STO). RWA Tokens (not OTCM Protocol).
REPORT VULN:  security@rwatokens.net (NEVER in public issues)
```

---

## Related Documentation

- [Deployment Guide](Deployment-Guide) — Build, deploy, verify procedures
- [Testing Guide](Testing-Guide) — Test methodology, coverage requirements, build reproducibility
- [Smart Contract Reference](Smart-Contract-Reference) — Program specifications and 42-control catalog
- [Security Model](Security-Model) — Threat model, key management, bug bounty
- [Compliance Integration Guide](Compliance-Integration-Guide) — Regulatory mapping for the 42 controls and three modules
- [Incident Response Playbook](Incident-Response-Playbook) — Module-aware runbooks for production incidents
- [Architecture Decisions](Architecture-Decisions) — ADR-001 through ADR-010

---

*RWA Tokens Contributing Guide · Groovy Company, Inc. · CIK 1499275 · Wyoming · Confidential*