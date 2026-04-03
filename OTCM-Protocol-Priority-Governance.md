# OTCM Protocol Governance Deep Dive

**Authority Structure · Immutable vs Adjustable · Multi-Sig Execution · Proposal Lifecycle · Control 42**

Complete governance architecture for OTCM Protocol — who can change what, how changes are authorized, what is permanently immutable, and how governance integrates with the 42 Transfer Hook security controls. Written for institutional evaluators, auditors, regulators, and the executive team.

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
12. Pool Governance
13. Governance Boundaries Diagram
14. Emergency Response Governance
15. Transparency and Reporting
16. Governance FAQ
17. On-Chain Verification

---

## 1. Governance Philosophy

OTCM Protocol's governance reflects a single principle: parameters that protect investors must be structurally impossible to change, while parameters that affect platform economics must be adjustable within defined bounds by accountable human decision-makers operating under identified security controls.

This produces a two-tier architecture:

```
┌──────────────────────────────────────────────────────────────────┐
│                    IMMUTABLE TIER                                  │
│                                                                    │
│  42 Transfer Hook controls · 1:1 backing · LP burn · OFAC/AML    │
│  Rule 144/Reg S holding periods · 4.99% wallet limit · 2% reinv  │
│                                                                    │
│  CANNOT BE CHANGED BY ANY PARTY — including OTCM Protocol itself  │
│  Mathematical property of deployed smart contracts                 │
└──────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────┐
│                   ADJUSTABLE TIER                                  │
│                                                                    │
│  TWAP window · price impact threshold · fee distribution ratios   │
│  circuit breaker cooldown · AML review threshold · TWAP sigma     │
│                                                                    │
│  Adjustable WITHIN DEFINED BOUNDS by named officers, board        │
│  resolution, multi-sig execution, 48h timelock, audit attestation │
└──────────────────────────────────────────────────────────────────┘
```

### The Institutional Question

For an institutional investor or regulator reviewing OTCM Protocol, the question is not "who controls governance?" — it is "what is the worst case if governance fails or is compromised?"

An immutable security control has no worst case: it cannot be compromised because it cannot be changed. Every governance mechanism — however well designed — introduces a pathway through which protections could theoretically be weakened. Removing that pathway entirely is the strongest institutional assurance available.

---

## 2. Why Not Token-Based DAO Governance

OTCM Protocol deliberately rejects anonymous token-based DAO governance for security-critical decisions. Here's why:

| Property | Token-Based DAO | OTCM Corporate Governance |
|---|---|---|
| **Accountability** | Anonymous token holders — no legal identity | Named officers, board of directors, SEC-reporting entity (CIK: 1499275) |
| **Legal standing** | Ambiguous — DAOs face SEC scrutiny | Clear — Wyoming Corporation with identified officers |
| **Securities risk** | Governance token may itself be a security | No governance token exposure — GROO is utility only |
| **Attack surface** | Flash loan governance attacks, whale accumulation | Multi-sig with geographically distributed key holders |
| **Audit trail** | On-chain votes (pseudonymous) | Board resolutions + on-chain multi-sig + SEC filings |
| **Speed** | Days–weeks for voting period | 48h timelock (standard) or immediate (emergency) |
| **Investor protection** | Majority can vote to weaken protections | 42 controls are immutable — governance cannot weaken them |

GROO staking provides platform utility (fee discounts, AI Module access, staking rewards) — not governance voting power over security-critical parameters. Protocol governance is corporate governance: transparent, accountable, and subject to securities law.

---

## 3. Immutable Parameters — What Cannot Be Changed

These parameters are embedded in OTCM Protocol's immutable on-chain program. No corporate resolution, no multi-sig execution, no legal process, and no technical action can modify them without deploying an entirely new smart contract program — which would require investors to migrate to a new token, breaking the existing custody and ownership chain.

| Parameter | Status | Why Immutable |
|---|---|---|
| **42 Transfer Hook security controls** | Immutable — on-chain program | Core investor protection — no pathway to weaken |
| **1:1 token-to-share backing (Control 1)** | Immutable | Any relaxation would allow unbacked token creation |
| **LP token burn (Global Pool)** | Immutable — pool contract | No withdrawal function exists in bytecode |
| **Pool program upgrade authority** | None — program is immutable | Liquidity pool cannot be upgraded, only migrated under emergency protocol |
| **OFAC/SDN screening per transfer (Controls 8–10)** | Immutable | Federal sanctions compliance — cannot be disabled |
| **AML risk scoring per transfer (Control 11)** | Immutable | BSA compliance — cannot be disabled |
| **Accreditation verification per transfer (Controls 12–14)** | Immutable | Reg D / Reg S compliance — cannot be disabled |
| **Rule 144 / Reg S holding periods (Control 24)** | Immutable | Statutory minimum — cannot be shortened |
| **5% total transaction fee rate** | Immutable — Token-2022 Transfer Fee Extension | Configured at mint creation — cannot be changed post-mint |
| **2% staking reinvestment to Global Pool** | Immutable — hardcoded in Transfer Hook | `LP_REINVESTMENT_BPS: u16 = 200` — not configurable |
| **4.99% wallet concentration limit (Control 20)** | Immutable | Anti-manipulation ceiling — cannot be raised |
| **Transfer Hook address on each mint** | Immutable — SPL Token-2022 standard | Set at mint creation — permanently stored in mint account |

### What "Immutable" Means Technically

These parameters exist in the deployed on-chain program binary. The Liquidity Pool program has no upgrade authority — `solana program show <POOL_ID>` returns `Authority: none`. The Transfer Hook program has a 5-of-9 upgrade authority, but any upgrade must preserve all 42 controls (enforced by audit attestation requirement) and cannot modify hardcoded constants like `LP_REINVESTMENT_BPS`.

---

## 4. Adjustable Parameters — What Can Be Changed

These parameters may be adjusted within defined bounds. All adjustments require multi-sig execution and a 48-hour on-chain timelock. No parameter can be adjusted outside its range in a single governance action — preventing incremental boundary erosion.

| Parameter | Current Default | Adjustment Range | Multi-Sig | Timelock |
|---|---|---|---|---|
| **TWAP calculation window** | 30 minutes | 15–60 minutes | 3-of-5 | 48 hours |
| **Maximum price impact per trade** | 2% | 1–5% | 3-of-5 | 48 hours |
| **Fee distribution ratios** | 200/150/106/44 bps | Max 10% shift per action | 3-of-5 | 48 hours |
| **Circuit breaker cooldown** | 24 hours | 12–72 hours | 3-of-5 | 48 hours |
| **AML enhanced review threshold** | Score 31 | 25–45 | 3-of-5 | 48 hours |
| **TWAP outlier rejection sigma** | 3σ | 2–5σ | 3-of-5 | 48 hours |

### Bounds Are Hard Limits

Each adjustable parameter has a hard-coded minimum and maximum. A governance proposal to set the TWAP window to 5 minutes (below the 15-minute minimum) will be rejected by the smart contract — not by policy, but by code. If market conditions require a parameter to move beyond its range, a full program upgrade is required (see Section 10).

### Maximum Rate of Change

No single governance action can shift a parameter by more than the defined step size. For fee distribution ratios, the maximum shift is 10% per proposal. Moving from the current 200/150/106/44 split to a hypothetical 250/150/56/44 split (a 25% shift in the issuer allocation) would require three separate governance actions across three timelock periods — a minimum of 6+ days.

---

## 5. Corporate Governance Layer

All material protocol decisions originate at the corporate governance level of Groovy Company, Inc. dba OTCM Protocol. This is not a decentralized protocol with anonymous governance — it is a public company (CIK: 1499275) with named officers and board-level accountability.

### Authority Hierarchy

```
BOARD OF DIRECTORS
  │
  ├─ Approves: material changes to platform economics,
  │            security posture, issuer onboarding standards,
  │            smart contract upgrades
  │
  ├─ CTO (Frank Yglesias)
  │    └─ Technical authority over smart contract upgrades
  │       and security architecture decisions
  │
  ├─ Legal Counsel
  │    └─ Legal authority over regulatory compliance,
  │       Control 42 authorization, SEC engagement
  │
  ├─ COO (Patrick Mokros)
  │    └─ Operational authority over parameter adjustments
  │       within pre-approved bounds
  │
  └─ CEO (Berj Abajian)
       └─ Strategic authority, investor relations,
          secondary Incident Commander
```

### Decision Flow

```
1. NEED IDENTIFIED (engineering, operations, or compliance)

2. CORPORATE DECISION
   ├─ Parameter adjustment → COO/CTO authority (within bounds)
   ├─ Fee structure change → Board resolution required
   ├─ Program upgrade → Board resolution + CTO approval
   ├─ Emergency action → IC (CTO) authority
   └─ Regulatory freeze → Legal Counsel authority

3. ON-CHAIN EXECUTION
   ├─ Multi-sig signers assembled
   ├─ Transaction submitted
   ├─ Timelock begins (48h standard, 0 for emergency)
   └─ Activation after timelock

4. DISCLOSURE
   ├─ On-chain record (automatic, immutable)
   ├─ SEC EDGAR filing (if material)
   ├─ Issuer notification (within 48h)
   └─ Investor notification (via Empire channels)
```

---

## 6. Multi-Sig Architecture

Every on-chain governance action requires multi-signature authorization. No single individual — regardless of title or authority — can unilaterally modify any platform parameter.

### Multi-Sig Wallets

| Wallet | Threshold | Signers | Purpose |
|---|---|---|---|
| **Upgrade Authority** | 5-of-9 | Geographically distributed across 5+ jurisdictions | Transfer Hook, AMM, Oracle program upgrades |
| **Parameter Authority** | 3-of-5 | Authorized officers + designated key holders | Fee ratios, thresholds, cooldowns |
| **Emergency Authority** | 3-of-5 + Legal Counsel | Same as Parameter + Legal Counsel authorization | Control 42 regulatory freeze |

### Signer Rules

| Rule | Enforcement |
|---|---|
| No signer holds more than one position in any quorum | Policy + verification at key registration |
| Key holders are geographically distributed | Minimum 3 jurisdictions for 5-of-9 |
| Keys stored on Ledger Enterprise HSMs | Hardware security modules — not software wallets |
| Key rotation follows the same threshold as authorized actions | Rotating a 5-of-9 key requires 5-of-9 approval |
| New signers require board resolution | Corporate governance gate |

### Why 5-of-9 for Upgrades

Program upgrades modify executable code. The elevated threshold (5-of-9 vs 3-of-5 for parameters) reflects the elevated risk: a malicious upgrade could theoretically weaken compliance controls. The 5-of-9 requirement means an attacker would need to compromise 5 geographically distributed HSM-backed keys simultaneously — while also passing an independent security audit attestation requirement.

---

## 7. Timelock Mechanism

Every non-emergency governance action is subject to an on-chain timelock — a mandatory waiting period between authorization and execution. During the timelock, the pending action is visible on-chain and can be inspected by anyone.

### Timelock Configuration

| Action Type | Timelock | Cancellation | Rationale |
|---|---|---|---|
| Parameter adjustment | 48 hours | 2-of-5 during window | Allow observation, review, and intervention |
| Program upgrade | 48 hours | 2-of-5 during window | Same + independent security review time |
| Emergency circuit breaker | None — immediate | N/A | Time-critical — active exploit or regulatory order |
| Control 42 freeze | None — immediate | Same process to unfreeze (Legal Counsel + 3-of-5) | Legal compliance — cannot delay court orders |
| Emergency pool migration | 48 hours | 2-of-5 during window | Catastrophic vulnerability only — still requires observation |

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

During the timelock window, 2-of-5 multi-sig holders can cancel a pending action. This serves as a safeguard — if the community, an auditor, or Legal Counsel identifies an issue with a pending governance action, it can be stopped before activation. The 2-of-5 cancellation threshold is deliberately lower than the execution threshold (3-of-5 or 5-of-9) to make it easier to stop a bad action than to execute one.

---

## 8. Proposal Types and Lifecycle

### Three Proposal Types

| Type | Threshold | Timelock | Additional Requirements | Use Case |
|---|---|---|---|---|
| **ParameterAdjustment** | 3-of-5 | 48 hours | Written record of approving authority | TWAP window, price impact, fee ratios, cooldowns |
| **ProgramUpgrade** | 5-of-9 | 48 hours | Security audit attestation + board resolution + schema compatibility proof | Transfer Hook patch, AMM update, Oracle update |
| **EmergencyAction** | 3-of-5 + Legal Counsel (for Control 42) or IC authority (for circuit breaker) | None — immediate | P0 incident declaration or legal process documentation | Regulatory freeze, active exploit containment |

### Proposal Lifecycle — ParameterAdjustment

```
1. INITIATION
   └─ COO or CTO identifies need for parameter change
      └─ Example: "Increase TWAP window from 30 to 45 minutes"

2. AUTHORIZATION
   └─ Written approval from authorizing officer
   └─ Verified within adjustment bounds (15–60 min range: 45 min ✓)

3. ON-CHAIN SUBMISSION
   └─ 3-of-5 multi-sig signers coordinate
   └─ Transaction submitted to otcm_governance program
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
      └─ No new vulnerabilities introduced

3. BOARD RESOLUTION
   └─ Board of Directors approves upgrade submission

4. CTO REVIEW
   └─ CTO confirms technical correctness and security posture

5. ON-CHAIN SUBMISSION
   └─ 5-of-9 multi-sig executes upgrade proposal
   └─ Proposal includes: new program binary hash, audit attestation

6. TIMELOCK (48 hours)
   └─ New program binary visible for independent verification
   └─ Cancellation possible (2-of-5)

7. ACTIVATION
   └─ BPF loader deploys new program version
   └─ Old version replaced atomically
   └─ UpgradeExecuted event emitted

8. POST-UPGRADE VERIFICATION
   └─ All 42 controls verified operational
   └─ Certora re-verification (post-hoc)
   └─ 48-hour enhanced monitoring
```

---

## 9. Parameter Adjustment Flow

### Worked Example — Adjusting TWAP Window

**Scenario:** Market analysis shows that a 45-minute TWAP window would provide more stable circuit breaker reference pricing.

```
STEP 1: COO (Patrick Mokros) reviews data and approves change
        Current: 30 minutes (1,800 seconds)
        Proposed: 45 minutes (2,700 seconds)
        Range check: 15–60 minutes → 45 minutes is WITHIN bounds ✓

STEP 2: 3-of-5 multi-sig signers coordinate
        Signer 1 (US East): signs via Ledger Enterprise
        Signer 2 (US West): signs via Ledger Enterprise
        Signer 3 (EU): signs via Ledger Enterprise
        Threshold met: 3 of 5

STEP 3: Transaction submitted to otcm_governance
        Instruction: adjust_parameter
        Parameter: twap_window_secs
        New value: 2700
        Proposal ID: GOV-2026-047

STEP 4: 48-hour timelock begins
        On-chain: GovernanceProposed { id: GOV-2026-047, param: "twap_window_secs", value: 2700 }
        Anyone can inspect: solana account <GOVERNANCE_PDA> --output json

STEP 5: 48 hours elapse — no cancellation
        SecurityConfig.twap_window_secs updated to 2700
        On-chain: GovernanceExecuted { id: GOV-2026-047 }

STEP 6: Notification
        Issuers notified of TWAP window change
        Next SEC filing includes parameter update disclosure
```

### Rejection Example — Out-of-Bounds

```
ATTEMPT: Set TWAP window to 5 minutes (300 seconds)
Range check: 15–60 minutes → 5 minutes is BELOW minimum ✗

Smart contract rejects:
  Error: GovernanceError::ParameterOutOfBounds
  Message: "twap_window_secs 300 below minimum 900"

Transaction reverts. No state change. No timelock initiated.
```

---

## 10. Smart Contract Upgrade Protocol

Program upgrades are the most sensitive governance action — they modify the executable code that enforces compliance on every ST22 transfer.

### Upgrade Requirements (ALL must be satisfied)

| Requirement | Purpose | Verified By |
|---|---|---|
| **Security audit attestation** | Confirm no new vulnerabilities | Quantstamp, Halborn, or OtterSec |
| **42-control preservation attestation** | Confirm no control weakened or removed | Audit firm |
| **Account schema compatibility** | New version handles all existing account schemas via `migrate()` | Audit firm |
| **Board resolution** | Corporate governance approval | Board of Directors |
| **CTO approval** | Technical authority sign-off | CTO (Frank Yglesias) |
| **5-of-9 multi-sig** | On-chain execution authorization | 5 of 9 geographically distributed signers |
| **48-hour timelock** | Public observation window | On-chain timelock contract |

### Upgrade Governance Flow

| Step | Action | Performer | Timeframe |
|---|---|---|---|
| 1 | Upgrade proposal drafted with full diff and rationale | Engineering team | Prior to submission |
| 2 | Independent security audit | Quantstamp / Halborn / OtterSec | 7–14 days |
| 3 | Audit attestation received | Auditing firm | On completion |
| 4 | Board resolution approving upgrade | Board of Directors | Before submission |
| 5 | CTO technical approval | CTO | Before submission |
| 6 | 5-of-9 multi-sig executes proposal on-chain | Authorized signers | After approvals |
| 7 | 48-hour timelock begins | On-chain timelock | Automatic |
| 8 | Upgrade activates | On-chain timelock | After 48 hours |
| 9 | Post-upgrade verification (42 controls, Certora) | Engineering + audit | Within 24 hours |

### What An Upgrade Cannot Do

Even with a valid 5-of-9 multi-sig execution, a program upgrade cannot:

| Prohibited Action | Enforcement |
|---|---|
| Remove any of the 42 Transfer Hook controls | Audit attestation requirement — auditor must confirm control preservation |
| Reduce holding period below statutory minimum | Hardcoded constant — Rule 144 (6mo) / Reg S (12mo) |
| Raise wallet concentration above 4.99% | Hardcoded ceiling in Control 20 |
| Add a withdrawal function to the Pool program | Pool program has no upgrade authority — immutable |
| Disable OFAC screening | Hardcoded in Controls 8–10 |
| Create admin override for token transfers | Transfer Hook architecture has no `forceTransfer()` equivalent |

---

## 11. Control 42 — Regulatory Compliance Freeze

Control 42 is the only mechanism by which specific wallets or token mints can be frozen outside the standard 42-control validation path. It is a targeted legal compliance tool — not a general administrative override.

### Activation

| Step | Action | Authority |
|---|---|---|
| 1 | Receive formal legal process (court order, SEC enforcement, law enforcement request) | Incoming to Legal Counsel |
| 2 | Legal Counsel reviews and authorizes — confirms process is valid and scope is appropriate | Legal Counsel |
| 3 | 3-of-5 multi-sig executes targeted freeze | Authorized signers (immediate — no timelock) |
| 4 | Immutable on-chain record created | Automatic |
| 5 | Affected parties notified per legal process requirements | Compliance team |
| 6 | Ongoing reporting to requesting authority | Legal Counsel + Compliance |

### Scope and Limits

| Property | Detail |
|---|---|
| **Targeted only** | Can freeze a specific wallet or specific mint — cannot disable the 42 controls globally |
| **Legal process required** | Court order, SEC enforcement, or written law enforcement request — reviewed by Legal Counsel |
| **Audit trail** | Every activation creates immutable on-chain record (timestamp, authority, affected addresses) |
| **Reversible** | Lifted through same Legal Counsel + 3-of-5 process upon legal resolution |
| **Not an admin override** | Cannot waive Rule 144, accreditation, OFAC screening, or any investor protection |
| **No timelock** | Immediate — court orders and regulatory actions cannot wait 48 hours |

### What Control 42 Cannot Do

| Prohibited Action | Why |
|---|---|
| Move tokens without holder consent | No `forceTransfer()` function exists |
| Waive holding period | Control 24 is immutable — Control 42 freezes transfers, it does not unlock them |
| Bypass OFAC screening | Controls 8–10 execute independently |
| Unfreeze without Legal Counsel | Legal authorization required for both freeze and unfreeze |
| Freeze the Global Pool itself | Pool is a program, not a wallet — Control 42 targets wallets and mints |

---

## 12. Pool Governance

The Global Unified CEDEX Liquidity Pool has its own governance boundary — most pool properties are immutable, with only specific operational parameters adjustable.

### Governable (Adjustable)

| Parameter | Adjustment Mechanism | Bounds |
|---|---|---|
| Fee distribution ratios | 3-of-5 + 48h timelock | Max 10% shift per action |
| New ST22 token routing | Governance approval | New mints must pass verification |
| Circuit breaker thresholds | 3-of-5 + 48h timelock | Within defined safety bounds |

### Non-Governable (Immutable)

| Parameter | Status | Why |
|---|---|---|
| **Permanent lock** | LP tokens burned — no withdrawal path | Cannot be overridden without full contract migration under emergency protocol |
| **2% staking reinvestment** | Hardcoded (`LP_REINVESTMENT_BPS = 200`) | Not modifiable by any governance action |
| **Capital withdrawal** | No withdrawal function in bytecode | Governance cannot create one without program migration |
| **GROO graduation migration** | Automatic transfer of bonding curve SOL | Cannot be disabled |
| **Pool program upgrade** | No upgrade authority | `Authority: none` — program is permanently immutable |

### Emergency Pool Migration

In the catastrophic event of a vulnerability in the pool contract requiring migration to a new contract, the emergency override protocol applies:

| Requirement | Detail |
|---|---|
| Threshold | 5-of-9 multi-sig |
| Timelock | 48 hours (even in emergency) |
| Audit | Independent security audit of destination contract |
| Legal | Legal Counsel approval |
| Destination restriction | Can only migrate to a contract that preserves permanent lock |
| Disclosure | Full public disclosure before timelock expires |

This has never been activated. The pool contract was formally verified by Certora Prover (invariant E.3) prior to deployment.

---

## 13. Governance Boundaries Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                    GOVERNANCE SCOPE MAP                               │
│                                                                       │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │              OUTSIDE GOVERNANCE (IMMUTABLE)                   │    │
│  │                                                               │    │
│  │  42 Transfer Hook controls · 1:1 backing · LP burn           │    │
│  │  OFAC/AML per transfer · holding periods · 4.99% limit       │    │
│  │  2% staking reinvestment · 5% total fee · pool immutability  │    │
│  │                                                               │    │
│  │  NO AUTHORITY CAN CHANGE THESE — including OTCM Protocol     │    │
│  └─────────────────────────────────────────────────────────────┘    │
│                                                                       │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │              INSIDE GOVERNANCE (ADJUSTABLE)                   │    │
│  │                                                               │    │
│  │  ┌─────────────────────────────────────────────────────┐     │    │
│  │  │  5-of-9 + 48h + AUDIT + BOARD                       │     │    │
│  │  │  Program upgrades (preserving all 42 controls)       │     │    │
│  │  │  Emergency pool migration                            │     │    │
│  │  └─────────────────────────────────────────────────────┘     │    │
│  │                                                               │    │
│  │  ┌─────────────────────────────────────────────────────┐     │    │
│  │  │  3-of-5 + 48h                                        │     │    │
│  │  │  TWAP window · price impact · fee ratios · cooldowns │     │    │
│  │  │  AML threshold · TWAP sigma                          │     │    │
│  │  └─────────────────────────────────────────────────────┘     │    │
│  │                                                               │    │
│  │  ┌─────────────────────────────────────────────────────┐     │    │
│  │  │  3-of-5 + LEGAL COUNSEL (IMMEDIATE)                  │     │    │
│  │  │  Control 42 — regulatory freeze                      │     │    │
│  │  │  Emergency circuit breaker                           │     │    │
│  │  └─────────────────────────────────────────────────────┘     │    │
│  │                                                               │    │
│  └─────────────────────────────────────────────────────────────┘    │
│                                                                       │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 14. Emergency Response Governance

During a declared incident (P0 or P1), governance authority shifts to the Incident Commander (CTO as primary, CEO as secondary). See the Incident Response Playbook for full details.

### Emergency Decision Authority

| Action | Authority | Approval | Timelock |
|---|---|---|---|
| Activate Control 42 (regulatory freeze) | Legal Counsel + 3-of-5 multi-sig | Legal process documentation | None — immediate |
| Activate emergency circuit breaker | IC (CTO) + 3-of-5 multi-sig | P0 incident declaration | None — immediate |
| Emergency program upgrade | IC (CTO) + 5-of-9 multi-sig | Post-hoc Certora re-verification | 48 hours (even in emergency) |
| Emergency key rotation | IC (CTO) + same threshold as key being rotated | Post-hoc audit | Per action type |

### Emergency Escalation Levels

| Level | Action | Authorized By | Reversible |
|---|---|---|---|
| **Level 1 — Pause** | Pause new transactions only. Existing positions preserved. | CTO | Yes |
| **Level 2 — Freeze** | Freeze all operations. All positions frozen. | CEO + CTO | Yes |
| **Level 3 — Rollback** | Revert to last verified good state. Positions restored from snapshot. | Full Board | No — requires board resolution |

---

## 15. Transparency and Reporting

### On-Chain Transparency

Every governance action is permanently recorded on the Solana blockchain:

| Record | Content | Visibility |
|---|---|---|
| **Parameter change** | Timestamp, parameter name, old value, new value, multi-sig signatures | Public — Solana ledger |
| **Program upgrade** | Timestamp, old program hash, new program hash, audit attestation hash | Public — Solana ledger |
| **Control 42 freeze** | Timestamp, affected addresses, legal authority cited | Public — Solana ledger |
| **Emergency action** | Timestamp, action type, authorizing signatures | Public — Solana ledger |

### Off-Chain Disclosure

| Audience | Channel | Timing |
|---|---|---|
| **SEC** | EDGAR filing (8-K for material changes) | Per SEC reporting requirements |
| **Issuers** | Direct notification | Within 48 hours of any parameter change affecting their token |
| **Investors** | Empire Stock Transfer communication channel | Within 48 hours of changes affecting transfer restrictions, fees, or holding periods |
| **Public** | Status page (status.cedex.market) | Real-time for operational changes |

### Legal Counsel Gate

Legal Counsel reviews all governance actions with potential securities law implications before execution — not as a rubber stamp, but as an active legal compliance gate. This applies to:

- Any fee structure modification
- Any parameter change affecting investor transfer restrictions
- All program upgrades
- All Control 42 activations
- Any governance action that would be disclosed in SEC filings

---

## 16. Governance FAQ

**Q: Can OTCM Protocol change the 5% fee?**

The total 5% fee rate is immutable — it is set at mint creation via the Token-2022 Transfer Fee Extension and cannot be changed after the mint exists. The distribution ratios within the 5% (currently 200/150/106/44 bps) can be adjusted via governance, subject to 3-of-5 multi-sig, 48-hour timelock, and a maximum 10% shift per proposal.

**Q: Can OTCM Protocol move my tokens?**

No. There is no `forceTransfer()` function in the ST22 architecture. Control 42 can freeze transfers on a mint (halt all trading), but it cannot move tokens from one wallet to another. Only the wallet holder can initiate a transfer.

**Q: Can OTCM Protocol shorten the holding period?**

No. The Rule 144 (6-month) and Reg S (12-month) holding periods are hardcoded constants in the Transfer Hook program. They are immutable — governance cannot reduce them below statutory minimums.

**Q: What happens if all 9 multi-sig keys are compromised?**

An attacker with 5-of-9 keys could submit a program upgrade — but the 48-hour timelock makes the upgrade publicly visible, and 2-of-5 can cancel it during the window. The attacker would also need a valid security audit attestation from Quantstamp, Halborn, or OtterSec — which requires social engineering an audit firm. Even a successful malicious upgrade cannot modify hardcoded immutable constants or add functions to the immutable pool program.

**Q: Who are the multi-sig key holders?**

Key holders are not publicly named (operational security). They are geographically distributed across 5+ jurisdictions, use Ledger Enterprise HSMs, and no individual holds more than one signing position in any quorum. The board of directors has a complete registry.

**Q: Can an upgrade remove the Transfer Hook?**

No. The Transfer Hook address is stored in the mint account by SPL Token-2022 — it is a property of the token standard, not the OTCM program. Even if OTCM's Transfer Hook program were somehow replaced with a no-op program (which the audit attestation prevents), the Token-2022 program would still invoke the hook address on every transfer.

---

## 17. On-Chain Verification

### Verify Program Upgrade Authorities

```bash
# Transfer Hook — should be 5-of-9 multi-sig
solana program show <HOOK_PROGRAM_ID> | grep "Authority"

# AMM — should be 5-of-9 multi-sig
solana program show <AMM_PROGRAM_ID> | grep "Authority"

# Liquidity Pool — MUST be "none" (immutable)
solana program show <POOL_PROGRAM_ID> | grep "Authority"
# Expected: "Authority: none"

# Governance — should be 3-of-5 multi-sig
solana program show <GOV_PROGRAM_ID> | grep "Authority"

# Oracle — should be 5-of-9 multi-sig
solana program show <ORACLE_PROGRAM_ID> | grep "Authority"
```

### Verify Pending Governance Actions

```bash
# Check for pending timelocked proposals
anchor account otcm_governance GovernanceProposal \
  --provider.cluster mainnet | jq '{
    proposal_id: .proposalId,
    action: .actionType,
    param: .parameterName,
    new_value: .proposedValue,
    submitted_at: .submittedAt,
    activates_at: .activatesAt,
    status: .status
  }'
```

### Verify Governance Event History

```bash
# Query all GovernanceExecuted events
curl -s https://api.cedex.market/v1/governance/history | jq '.events[] | {
  id: .proposal_id,
  action: .action_type,
  param: .parameter,
  old_value: .old_value,
  new_value: .new_value,
  timestamp: .executed_at,
  signers: .signer_count
}'
```

---

## Related Documentation

- Architecture Decisions — ADR-003 (Global Pool permanence), ADR-004 (LP burned)
- Security Model — Multi-sig key management, threat model
- Incident Response Playbook — Emergency governance procedures
- Smart Contract Reference — otcm_governance program instructions
- Network Configuration — Multi-sig addresses, program authorities
- Compliance Integration Guide — Control 42 regulatory context

---

*OTCM Protocol Governance Deep Dive · V8.0 · March 2026*
