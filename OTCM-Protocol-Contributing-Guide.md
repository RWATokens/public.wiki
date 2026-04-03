# Contributing to OTCM Protocol

**Code Standards · PR Process · Security-Critical Rules · Documentation Requirements**

Thank you for your interest in contributing to OTCM Protocol. This document defines the standards, processes, and requirements for contributing to a securities-grade infrastructure codebase. The 42 immutable Transfer Hook controls protect real investors holding real equity — every contribution must meet the security bar that responsibility demands.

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
10. Issue Reporting
11. Review Criteria
12. License

---

## 1. Code of Conduct

OTCM Protocol follows the [Contributor Covenant v2.1](https://www.contributor-covenant.org/version/2/1/code_of_conduct/). All interactions — issues, PRs, discussions, code review — must be professional, constructive, and respectful. Violations are addressed by maintainers and may result in contribution privileges being revoked.

### Key Principles

- Technical disagreements are resolved with evidence, not authority
- Code review feedback is about the code, not the person
- Every contributor's time is valuable — respond to review comments within 48 hours or indicate you need more time
- Security vulnerabilities are reported privately (see Section 9), never in public issues

---

## 2. Getting Started

### 2.1 Contribution Types

| Type | Examples | Review Required | Security Review? |
|---|---|---|---|
| **Bug fix** | Error handling, edge case, UI issue | 1 maintainer | If touches L2 controls |
| **Feature** | New endpoint, SDK method, monitoring | 1 maintainer + CTO | If touches L2/L4/L6 |
| **Transfer Hook change** | Any change to 42 controls | CTO + 2 maintainers + Certora | **Always** |
| **AMM / Pool change** | CPMM logic, fee routing | CTO + 1 maintainer + Certora | **Always** |
| **Documentation** | Wiki, README, code comments | 1 maintainer | No |
| **Test** | New tests, coverage improvement | 1 maintainer | No |
| **Infrastructure** | CI/CD, monitoring, deployment | 1 maintainer + DevOps | No |

### 2.2 Before You Start

1. **Check existing issues** — your idea may already be tracked
2. **Open a discussion** — for non-trivial features, open a GitHub Discussion before writing code
3. **Claim the issue** — comment on the issue to indicate you're working on it
4. **Read the architecture** — understand which layer your change affects (see [Architecture Decisions](Architecture-Decisions))

### 2.3 First-Time Contributors

Good first issues are labeled `good-first-issue`. These are typically:
- Documentation improvements
- Test coverage additions
- Error message clarity
- SDK convenience methods
- Monitoring dashboard additions

These issues never touch Transfer Hook control logic or CPMM arithmetic.

---

## 3. Development Environment

### 3.1 Setup

```bash
# Clone
git clone https://github.com/otcm-protocol/otcm-protocol.git
cd otcm-protocol

# Install dependencies
yarn install

# Build all programs
anchor build

# Start local validator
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
| Node.js | 20 LTS | `nvm install 20` |
| Yarn | 4+ | `corepack enable && yarn set version stable` |

### 3.3 IDE Configuration

**VS Code (recommended):**
```json
// .vscode/settings.json
{
  "rust-analyzer.check.command": "clippy",
  "rust-analyzer.check.extraArgs": ["--", "-D", "warnings"],
  "editor.formatOnSave": true,
  "[rust]": { "editor.defaultFormatter": "rust-lang.rust-analyzer" },
  "[typescript]": { "editor.defaultFormatter": "esbenp.prettier-vscode" }
}
```

**Recommended extensions:** rust-analyzer, Solana (by Solana Labs), Prettier, ESLint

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
| `main` | Requires 2 approvals + CI pass + CTO sign-off | Maintainers only |
| `develop` | Requires 1 approval + CI pass | Maintainers |
| `release/*` | Requires 2 approvals + full test suite + Certora | CTO |

---

## 5. Commit Standards

### 5.1 Commit Message Format

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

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

| Scope | Programs/Areas |
|---|---|
| `hook` | `otcm_transfer_hook` — 42 controls |
| `amm` | `otcm_amm` — CPMM engine |
| `pool` | `otcm_liquidity_pool` — Global Pool |
| `gov` | `otcm_governance` |
| `oracle` | `otcm_oracle_aggregator` |
| `sdk` | `@otcm-protocol/sdk` |
| `api` | CEDEX REST/WebSocket API |
| `ci` | GitHub Actions, CI/CD |
| `docs` | Documentation, wiki |
| `infra` | Kubernetes, monitoring, RPC |

### 5.4 Rules

- Subject line: imperative mood, ≤72 characters, no period
- Body: explain *what* and *why*, not *how* (the code explains how)
- Reference issue: `Closes #142` or `Refs #205`
- Security commits: include `SECURITY:` prefix in body if applicable

```
fix(hook): correct holding period boundary check

The boundary check used `>` instead of `>=` for the holding
period comparison, allowing transfers exactly at the threshold
to incorrectly fail.

Rule 144 (6 months) and Reg S (12 months) should pass when
elapsed time equals holding_period_secs, not only when it
exceeds it.

SECURITY: This affects Control 24 behavior at exact boundaries.

Closes #142
```

---

## 6. Pull Request Process

### 6.1 PR Template

Every PR must use the repository's PR template:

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
- [ ] Layer 9 (AI Module)
- [ ] SDK / API
- [ ] Infrastructure / CI
- [ ] Documentation only

## Security Impact
<!-- Does this change affect any Transfer Hook control, oracle verification,
     CPMM arithmetic, fee routing, or key management? -->
- [ ] No security impact
- [ ] Security impact — requires security review (describe below)

## Testing
<!-- What tests were added or modified? -->
- [ ] Unit tests added/updated
- [ ] Integration tests added/updated
- [ ] Fuzz testing verified (if applicable)
- [ ] Formal verification re-run (if applicable)

## Checklist
- [ ] `cargo fmt --all` — clean
- [ ] `cargo clippy --workspace` — zero warnings
- [ ] `cargo test --workspace` — all pass
- [ ] `anchor test` — all pass (if applicable)
- [ ] Documentation updated (if applicable)
- [ ] Changelog entry added (if user-facing change)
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
    │  ◄─── Approval (1+) ────────┤                          │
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

### 6.4 What Reviewers Look For

| Area | Criteria |
|---|---|
| **Correctness** | Does the code do what the PR description says? Edge cases handled? |
| **Security** | Any new attack surface? Any weakened controls? Any key management changes? |
| **Tests** | Are new code paths tested? Coverage maintained? Boundary conditions? |
| **Performance** | CU impact? Latency impact? Memory impact? |
| **Style** | Matches project conventions? `cargo fmt` + `cargo clippy` clean? |
| **Documentation** | Public functions documented? README/wiki updated if needed? |
| **Terminology** | Correct V8 terminology? No obsolete terms? (See Terminology section below) |

---

## 7. Code Style

### 7.1 Rust

```bash
# Format check (must pass CI)
cargo fmt --all -- --check

# Lint check (must pass CI — zero warnings)
cargo clippy --workspace -- -D warnings
```

**Key conventions:**

```rust
// ✓ Use checked arithmetic — never raw operators on financial values
let result = amount.checked_mul(fee_bps as u64)
    .ok_or(TransferHookError::ArithmeticOverflow)?;

// ✗ Never do this
let result = amount * fee_bps as u64;

// ✓ Use descriptive error variants
return Err(TransferHookError::WalletLimitExceeded.into());

// ✗ Never use generic errors
return Err(ProgramError::Custom(1));

// ✓ Document public functions
/// Verifies the custody oracle attestation is valid and fresh.
///
/// # Errors
/// - `CustodyDiscrepancy` (6001): token supply exceeds custodied Common B shares
/// - `CustodyOracleUnavailable` (6002): attestation stale (>1 slot)
pub fn verify_custody_oracle(oracle: &CustodyOracle, clock: &Clock) -> Result<()> {
    // ...
}

// ✓ Use constants, not magic numbers
pub const MAX_WALLET_PERCENT_BPS: u16 = 499;  // 4.99%
pub const RULE_144_HOLDING_SECS: i64 = 15_778_800;

// ✗ Never hardcode values
if wallet_percent > 499 { ... }
```

**Naming conventions:**

| Item | Convention | Example |
|---|---|---|
| Structs | PascalCase | `SecurityConfig`, `HoldingPeriodAccount` |
| Functions | snake_case | `verify_custody_oracle`, `check_wallet_limit` |
| Constants | SCREAMING_SNAKE | `MAX_WALLET_PERCENT_BPS`, `RULE_144_HOLDING_SECS` |
| Modules | snake_case | `security_config`, `holding_period` |
| Error variants | PascalCase | `WalletLimitExceeded`, `TokensLocked` |
| PDA seeds | byte literals | `b"security-config"`, `b"holding-period"` |

### 7.2 TypeScript

```bash
# Format (must pass CI)
yarn prettier --check "**/*.ts"

# Lint (must pass CI — zero errors)
yarn eslint "**/*.ts"
```

**Key conventions:**

```typescript
// ✓ Explicit types on public API boundaries
export async function getSecurityConfig(mint: PublicKey): Promise<SecurityConfig> {
  // ...
}

// ✓ Use BigInt for token amounts (not number)
const amount: bigint = 50_000_000_000n;

// ✗ Never use number for token amounts (precision loss at >2^53)
const amount: number = 50000000000;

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
 * Verifies an ST22 mint has the OTCM Transfer Hook permanently attached.
 *
 * @param mint - ST22 mint address
 * @returns Transfer Hook verification status including all 42 control states
 * @throws {OtcmError} If the mint does not exist or is not Token-2022
 *
 * @example
 * ```typescript
 * const status = await client.hooks.verify(mintAddress);
 * console.log(status.controlsActive); // 42
 * ```
 */
export async function verify(mint: PublicKey): Promise<TransferHookStatus> {
  // ...
}
```

### 7.3 Tests

```rust
// ✓ Test names describe the scenario, not the method
#[test]
fn test_wallet_limit_rejects_at_5_percent() { ... }

// ✗ Not descriptive
#[test]
fn test_wallet_limit() { ... }

// ✓ Test the boundary, not just pass/fail
#[test]
fn test_holding_period_passes_at_exact_threshold() { ... }
#[test]
fn test_holding_period_fails_one_second_before_threshold() { ... }

// ✓ Assert specific error codes
assert_eq!(result.unwrap_err(), TransferHookError::TokensLocked.into());

// ✗ Don't just assert failure
assert!(result.is_err());
```

---

## 8. Documentation Requirements

### 8.1 Code Documentation

Every public function, struct, and module must be documented:

```rust
/// Security configuration for a single ST22 mint.
///
/// One `SecurityConfig` account exists per mint, created at mint initialization.
/// Stores all parameters governing the 42 Transfer Hook controls for the token's
/// entire existence.
///
/// PDA: `[b"security-config", mint.key().as_ref()]`
///
/// # Size
/// Base: ~376 bytes + 4 + (32 × blacklist_len)
/// Maximum: 10,240 bytes (Solana account limit)
#[account]
pub struct SecurityConfig {
    /// Associated ST22 token mint address
    pub mint: Pubkey,
    /// Admin authority — 5-of-9 multi-sig
    pub authority: Pubkey,
    /// Schema version (current: 8)
    pub version: u8,
    // ...
}
```

### 8.2 When to Update Wiki

| Change Type | Wiki Update Required? | Which Page? |
|---|---|---|
| New SDK method | Yes | SDK Reference |
| New error code | Yes | Smart Contract Reference, CEDEX API Reference |
| New instruction | Yes | Smart Contract Reference |
| Parameter change | Yes | Smart Contract Reference, Changelog |
| New oracle integration | Yes | Oracle Integration Guide |
| Deployment procedure change | Yes | Deployment Guide |
| New test pattern | Optional | Testing Guide |
| Internal refactor | No | — |

### 8.3 Terminology

OTCM Protocol has legally load-bearing terminology. Using the wrong term in documentation or code comments can create regulatory confusion. The following terms are authoritative:

**Always use:**

| Term | Context |
|---|---|
| Common Class B | Backing instrument for third-party ST22 tokens |
| ST22 Digital Securities | Token classification for issuer equity tokens |
| GROO Utility Token | GROO — explicitly NOT a security |
| Empire Stock Transfer | Qualified custodian and sole investor onboarding authority |
| CEDEX | Compliant Exchange for Digital Securities |
| cedex.market | Trading venue URL |
| Legal Counsel | Legal advisory role |
| OTCID | OTC Markets Basic Market tier |
| Transfer Hook | SPL Token-2022 compliance mechanism |

**Never use (obsolete/prohibited):**

| Prohibited Term | Correct Term | Why |
|---|---|---|
| Series M / Preferred Series M | Common Class B | SEC Crypto Task Force March 2026 directive |
| Security Meme Token / SMT | ST22 Digital Securities | Terminology replaced in V8 |
| Howey Shield | *(removed entirely)* | Framework obsolete |
| OTCM.VIP | cedex.market | URL obsolete |
| Pink Current | OTCID | OTC Markets renamed |
| GROO STO / OTCM STO | GROO Utility Token | GROO is NOT an STO |
| frank@otcmeme.com | frank@otcm.io | Contact updated |
| Jeff Turner / JDT Legal / CLO | Legal Counsel | Attribution retired |
| "illiquid OTC microcap" | Professional framing | No distress narratives |
| "trapped shareholders" | Capability-led framing | Lead with infrastructure, not broken markets |

---

## 9. Security-Critical Contributions

### 9.1 What Is Security-Critical?

Any change that touches:
- Transfer Hook control logic (any of the 42 controls)
- CPMM arithmetic (`calculate_output_amount` and related functions)
- Fee routing or distribution
- Oracle verification (Ed25519, staleness, consensus)
- Key management (multi-sig, upgrade authority)
- PDA derivation seeds
- Error code definitions or behavior
- Account schema changes

### 9.2 Security-Critical PR Requirements

| Requirement | Standard PR | Security-Critical PR |
|---|---|---|
| Reviewers | 1 maintainer | CTO + 2 maintainers |
| Unit tests | Required | Required — 100% coverage of changed paths |
| Integration tests | Required | Required — E2E lifecycle must pass |
| Fuzz testing | Not required | Required — 100,000 runs on affected target |
| Formal verification | Not required | **Required — all 6 Certora invariants must re-pass** |
| Security review | Not required | **Required — documented threat assessment** |
| Changelog | If user-facing | Always |
| Audit impact | N/A | Must document: "Does this change invalidate any existing audit finding?" |

### 9.3 Security-Critical PR Template Addition

Security-critical PRs must include this additional section:

```markdown
## Security Assessment

### Threat Analysis
<!-- What attack vectors does this change introduce, modify, or mitigate? -->

### Control Impact
<!-- Which of the 42 Transfer Hook controls are affected? List by ID. -->

### Invariant Impact
<!-- Which Certora invariants (E.1–E.6) are affected? -->

### Audit Impact
<!-- Does this change invalidate any finding from Quantstamp, Halborn, or OtterSec? -->

### Formal Verification
- [ ] All 6 Certora invariants re-verified on the new code
- [ ] Certora output attached to PR
```

### 9.4 Vulnerability Reporting

**DO NOT** report security vulnerabilities in public GitHub issues.

| Channel | Contact |
|---|---|
| Email | security@otcm.io |
| Encrypted | PGP key at otcm.io/security/pgp |
| Response SLA | Acknowledgment: 24 hours. Triage: 72 hours. |
| Bug bounty | Up to $100,000 for critical vulnerabilities |

See [Security Model — Responsible Disclosure](Security-Model) for full details.

---

## 10. Issue Reporting

### 10.1 Bug Reports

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

**Environment**
- OS: [e.g., Ubuntu 24.04]
- Rust: [e.g., 1.75.0]
- Solana CLI: [e.g., 1.18.x]
- Anchor: [e.g., 0.30.x]
- Cluster: [localnet / devnet / mainnet]

**Logs / Error output**
```

### 10.2 Feature Requests

Use the `Feature Request` issue template. Include:
- Problem statement (what's missing or painful)
- Proposed solution
- Which layer(s) affected
- Security implications (if any)

### 10.3 Labels

| Label | Meaning |
|---|---|
| `good-first-issue` | Suitable for new contributors |
| `bug` | Confirmed bug |
| `feature` | New functionality |
| `security` | Security-sensitive (restricted visibility) |
| `P0-critical` | Production impact — immediate response |
| `P1-high` | Significant but not production-blocking |
| `layer-2` | Affects Transfer Hook |
| `layer-4` | Affects AMM |
| `layer-6` | Affects Oracle Network |
| `sdk` | SDK change |
| `docs` | Documentation |
| `needs-certora` | Requires formal re-verification |

---

## 11. Review Criteria

### 11.1 Approval Matrix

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
| Release | CTO + 2 maintainers | Full suite + fuzz + Certora + load + chaos |

### 11.2 Merge Rules

- **Squash merge** for all PRs to `develop` (clean commit history)
- **Merge commit** for `release/*` → `main` (preserve release structure)
- **Delete branch** after merge (automatic)
- **No force push** on `develop` or `main`

### 11.3 Stale PRs

PRs with no activity for 14 days receive a `stale` label and a comment. After 7 more days, they are closed. Re-open by commenting.

---

## 12. License

OTCM Protocol is released under the **Business Source License 1.1 (BSL 1.1)**.

- Source code is viewable and auditable by anyone
- Production use requires a commercial license from OTCM Protocol, Inc.
- After the Change Date (specified in LICENSE), the code converts to Apache 2.0
- Contributions are licensed under the same terms

By submitting a pull request, you agree that your contribution is licensed under the BSL 1.1 and that you have the right to license the contribution.

---

## Quick Reference

```
SETUP:        git clone → yarn install → anchor build → anchor test
BRANCH:       fix/142-description  or  feat/205-description
COMMIT:       fix(hook): correct wallet limit boundary at exactly 4.99%
PR:           Fill template → CI passes → 1+ approval → squash merge
STYLE:        cargo fmt + cargo clippy (zero warnings) + prettier + eslint
SECURITY:     Touches L2/L4/L6? → CTO + 2 reviewers + Certora
TERMINOLOGY:  Common Class B (not Series M). GROO Utility Token (not STO).
REPORT VULN:  security@otcm.io (NEVER in public issues)
```

---

## Related Documentation

- [Deployment Guide](Deployment-Guide) — Build, deploy, verify procedures
- [Testing Guide](Testing-Guide) — Test methodology and coverage requirements
- [Smart Contract Reference](Smart-Contract-Reference) — Program specifications
- [Security Model](Security-Model) — Threat model and vulnerability reporting
- [Architecture Decisions](Architecture-Decisions) — ADR-001 through ADR-010

---

*OTCM Protocol Contributing Guide · V8.0 · March 2026*
