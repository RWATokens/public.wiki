<html><head></head><body><h1>RWA Tokens Incident Response Playbook</h1>
<p><strong>Severity Classification · Escalation Paths · Runbooks · Communication · Post-Incident Review</strong></p>
<p>Operational reference for the on-call team, DevOps engineers, compliance officers, and executive leadership during production incidents. Every person on the escalation chain must have read this document end-to-end before their first on-call rotation.</p>
<blockquote>
<p><strong>Classification:</strong> INTERNAL — Authorized personnel only. Distribution requires Legal Counsel approval.</p>
</blockquote>
<hr>
<h2>Table of Contents</h2>
<ol>
<li>Incident Command Structure</li>
<li>Severity Classification</li>
<li>Detection and Alerting</li>
<li>General Response Procedure</li>
<li>Runbook A — Custody Discrepancy (P0)</li>
<li>Runbook B — Smart Contract Exploit (P0)</li>
<li>Runbook C — Oracle Failure (P1/P2)</li>
<li>Runbook D — RPC Infrastructure Degradation (P1/P2)</li>
<li>Runbook E — Circuit Breaker Activation (P2)</li>
<li>Runbook F — Regulatory Freeze, Control 42 (P0)</li>
<li>Runbook G — Key Compromise (P0)</li>
<li><strong>Module-Specific Runbooks</strong>
<ul>
<li>12.1 Module 1 — Equities-specific scenarios</li>
<li>12.2 Module 2 — Real Estate-specific scenarios</li>
<li>12.3 Module 3 — CORECM-specific scenarios</li>
</ul>
</li>
<li>Communication Protocol</li>
<li>Post-Incident Review</li>
<li>Escalation Contact Sheet</li>
<li>Tabletop Exercise Schedule</li>
<li>References</li>
</ol>
<hr>
<h2>1. Incident Command Structure</h2>
<h3>1.1 Roles</h3>

Role | Primary | Secondary | Responsibility
-- | -- | -- | --
Incident Commander (IC) | Frank Yglesias — Chairman & CTO, Groovy Company, Inc. | BSA/AML Officer (interim) | Full authority during declared incident. Decides severity, coordinates response, authorizes containment.
Technical Lead | Jhony Navarro — Engineering (CTO-level) | On-call senior engineer | Root cause investigation, remediation execution, technical diagnostics, multi-sig coordination
Compliance Lead | Legal Counsel | BSA/AML Officer | Regulatory notification decisions, SAR filing assessment, Control 42 authorization
Empire Liaison | Patrick Mokros — COO, Groovy Company, Inc.; Founder, Empire Stock Transfer | BSA/AML Officer | Empire coordination — custody, MSF, ST22 onboarding impacts
Communications Lead | BSA/AML Officer (interim) | IC | External communications — status page, investor and issuer notifications
DevOps Lead | DevOps on-call | Technical Lead | Infrastructure remediation, RPC failover, relay restart, monitoring


<hr>
<h2>17. References</h2>
<ul>
<li>[1] SEC v. Telegram Group Inc., 448 F. Supp. 3d 352 (S.D.N.Y. 2020); In re Kraken (re: staking, 2023). Pattern of platform-operator pressure points addressed by 42-control immutability and the targeted (non-platform-wide) Control 42 design.</li>
<li>[2] 31 CFR §1010.320 (Suspicious Activity Reports); 31 CFR §1010.311 (Currency Transaction Reports).</li>
<li>[3] 17 CFR §240.13a-11 — Form 8-K reporting requirements; Items 8.01 (Other Events) and 1.01 (Entry into Material Definitive Agreement). 4 business day filing deadline.</li>
<li>[4] Certora Prover documentation. Six invariants verified against <code>otcm_transfer_hook</code> program: E.1 (custody integrity), E.2 (sanctions enforcement), E.3 (pool non-extractability), E.4 (control immutability), E.5 (fee correctness), E.6 (circuit breaker correctness).</li>
<li>[5] SEC Cybersecurity Risk Management, Strategy, Governance, and Incident Disclosure rule, 17 CFR §229.106 and Form 8-K Item 1.05. 4 business day filing for material cybersecurity incidents.</li>
<li>[6] Beta 2 (MSPC, November 2025) post-mortem. RPC capacity exhaustion → bot bypass of cooldown control. Architectural fix: dedicated Helius cluster (500+ req/sec) + Triton failover. See Whitepaper V8 §11.3 and Security Model §11.3.</li>
<li>[7] 31 CFR Part 800 — Regulations Pertaining to Certain Investments in the United States by Foreign Persons (CFIUS). §800.244 foreign person definition; §800.219 covered investment.</li>
<li>[8] U.S. Securities and Exchange Commission. <em>Joint Staff Statement on Tokenized Securities.</em> January 28, 2026.</li>
<li>[9] U.S. Securities and Exchange Commission and U.S. Commodity Futures Trading Commission. <em>Joint Release Nos. 33-11412 and 34-105020 — Project Crypto.</em> March 17, 2026.</li>
<li>[10] 26 U.S.C. §897 (Foreign Investment in Real Property Tax Act); 26 U.S.C. §1445 (withholding); 26 CFR §1.1445.</li>
<li>[11] Section 232, Trade Expansion Act of 1962, 19 U.S.C. §1862.</li>
<li>[12] Federal Mine Safety and Health Act of 1977, 30 U.S.C. §801 <em>et seq.</em> MSHA Pattern of Violations criteria at 30 CFR Part 104.</li>
<li>[13] Export Administration Regulations, 15 CFR Parts 730–774; Bureau of Industry and Security enforcement.</li>
<li>[14] SPL Token-2022 Transfer Hook Extension specification. https://spl.solana.com/token-2022/extensions</li>
<li>[15] Solana Ed25519 program. https://docs.solana.com/developing/runtime-facilities/programs#ed25519-program (used for custody attestation verification at ~120 CU per check).</li>
</ul>
<hr>
<h2>Related Documentation</h2>
<ul>
<li><a href="https://claude.ai/chat/Security-Model">Security Model</a> — Threat model, key management, bug bounty</li>
<li><a href="https://claude.ai/chat/Oracle-Integration-Guide">Oracle Integration Guide</a> — Oracle fail-safe design and chaos testing</li>
<li><a href="https://claude.ai/chat/Network-Configuration">Network Configuration</a> — RPC endpoints, multi-sig addresses, monitoring</li>
<li><a href="https://claude.ai/chat/Compliance-Integration-Guide">Compliance Integration Guide</a> — SAR filing obligations, regulatory notifications, three-module compliance overlays</li>
<li><a href="https://claude.ai/chat/Empire-Stock-Transfer-Integration">Empire Stock Transfer Integration</a> — Custody and onboarding deep dive</li>
<li><a href="https://claude.ai/chat/Smart-Contract-Reference">Smart Contract Reference</a> — 42 control implementations and error codes (6001–6042)</li>
</ul>
<hr>
<p><em>RWA Tokens Incident Response Playbook · Groovy Company, Inc. · CIK 1499275 · Wyoming · Confidential — Internal Use Only</em></p></body></html># RWA Tokens Incident Response Playbook

**Severity Classification · Escalation Paths · Runbooks · Communication · Post-Incident Review**

Operational reference for the on-call team, DevOps engineers, compliance officers, and executive leadership during production incidents. Every person on the escalation chain must have read this document end-to-end before their first on-call rotation.

> **Classification:** INTERNAL — Authorized personnel only. Distribution requires Legal Counsel approval.

---

## Table of Contents

1. Incident Command Structure
2. Severity Classification
3. Detection and Alerting
4. General Response Procedure
5. Runbook A — Custody Discrepancy (P0)
6. Runbook B — Smart Contract Exploit (P0)
7. Runbook C — Oracle Failure (P1/P2)
8. Runbook D — RPC Infrastructure Degradation (P1/P2)
9. Runbook E — Circuit Breaker Activation (P2)
10. Runbook F — Regulatory Freeze, Control 42 (P0)
11. Runbook G — Key Compromise (P0)
12. **Module-Specific Runbooks**
    - 12.1 Module 1 — Equities-specific scenarios
    - 12.2 Module 2 — Real Estate-specific scenarios
    - 12.3 Module 3 — CORECM-specific scenarios
13. Communication Protocol
14. Post-Incident Review
15. Escalation Contact Sheet
16. Tabletop Exercise Schedule
17. References

---

## 1. Incident Command Structure

### 1.1 Roles

| Role | Primary | Secondary | Responsibility |
|---|---|---|---|
| **Incident Commander (IC)** | Frank Yglesias — Chairman & CTO, Groovy Company, Inc. | BSA/AML Officer (interim) | Full authority during declared incident. Decides severity, coordinates response, authorizes containment. |
| **Technical Lead** | Jhony Navarro — Engineering (CTO-level) | On-call senior engineer | Root cause investigation, remediation execution, technical diagnostics, multi-sig coordination |
| **Compliance Lead** | Legal Counsel | BSA/AML Officer | Regulatory notification decisions, SAR filing assessment, Control 42 authorization |
| **Empire Liaison** | Patrick Mokros — COO, Groovy Company, Inc.; Founder, Empire Stock Transfer | BSA/AML Officer | Empire coordination — custody, MSF, ST22 onboarding impacts |
| **Communications Lead** | BSA/AML Officer (interim) | IC | External communications — status page, investor and issuer notifications |
| **DevOps Lead** | DevOps on-call | Technical Lead | Infrastructure remediation, RPC failover, relay restart, monitoring |

> **Conflict-of-interest disclosure.** Patrick Mokros is COO of Groovy Company, Inc. and Founder of Empire Stock Transfer. The dual relationship is governed by Board Resolution No. 2026-BR-003 (March 31, 2026) and disclosed in every incident-related communication that involves Empire. Custody-discrepancy incidents that allege Empire fault require Legal Counsel sign-off on every Empire-facing communication.

### 1.2 War Room Activation

Upon any P0 or P1 incident declaration:

```
1. PagerDuty fires alert to IC + Technical Lead + Compliance Lead
2. IC acknowledges within 5 minutes (P0) or 15 minutes (P1)
3. IC opens dedicated incident channel (Slack: #incident-YYYY-MM-DD-<short-id>)
4. All responders join within 15 minutes
5. IC assigns roles by name and opens the relevant runbook
6. Status updates posted to incident channel every 15 minutes (P0) or 30 minutes (P1)
7. If IC is unreachable within 15 minutes → Secondary IC assumes command
   and notifies the Board within 1 hour
```

### 1.3 Decision Authority Matrix

| Action | Required Authority | Additional Approval | Timelock |
|---|---|---|---|
| Declare P0 / P1 | IC, or on-call engineer (provisional) | IC confirms within 15 min | None |
| Activate **Control 42 — Regulatory Freeze** | Legal Counsel + 3-of-5 multi-sig | None — immediate | **None** |
| Emergency program upgrade | IC (CTO) + 5-of-9 multi-sig | Certora re-verification post-hoc; independent audit attestation | 24h (cancellable by 2-of-5) |
| Notify SEC / FinCEN / OFAC / CFIUS | Legal Counsel | IC concurrence | Per filing rules |
| Public disclosure (status page or social) | IC + Communications Lead | Legal Counsel review | None |
| Rollback to previous program version | IC (CTO) + 5-of-9 multi-sig | Post-hoc audit attestation | 24h |
| Cancel pending governance proposal | 2-of-5 multi-sig | None | None — during timelock window only |

> **Why Control 42 has no timelock.** Every other governance action is subject to a 24h or 48h on-chain timelock so that the community and counter-signers can inspect and cancel a malicious or mistaken proposal. Control 42 is the single exception — a regulatory freeze must execute the moment Legal Counsel and 3-of-5 signers agree, because the trigger is typically a court order, an OFAC emergency designation, or an active exploit. The protection against misuse is not a timelock; it is the multi-sig threshold and the on-chain audit record (RK-39, RK-40), and the fact that the freeze is targeted (specific mints, not platform-wide except in catastrophic scenarios) [1].

---

## 2. Severity Classification

| Severity | Definition | Response SLA | Escalation | Examples |
|---|---|---|---|---|
| **P0 — Active Exploit** | Funds at risk, control bypass confirmed, custody discrepancy, key compromise, regulatory order requiring halt | **15 minutes** | IC + all leads + multi-sig holders | Custody discrepancy detected (6001); Transfer Hook bypass; unauthorized fund extraction; multi-sig key compromise at or above threshold; SEC/court emergency freeze order; CFIUS order on a Module 3 issuer |
| **P1 — Service Degradation** | Trading halted or severely degraded, oracle stale beyond threshold, CEDEX API down | **1 hour** | IC + Technical Lead + DevOps | Custody oracle stale >5 slots; OFAC oracle >48h; CEDEX 5xx >10%; both RPC providers degraded; Empire API extended outage |
| **P2 — Partial Failure** | Non-critical oracle degraded, single service impacted, monitoring alert | **4 hours** | On-call engineer | AML provider timeout (cached serving); TWAP stale >5 min; EDGAR batch failed; single relay crash; one of two RPC providers down (failover active) |
| **P3 — Monitoring Alert** | Threshold warning, unusual pattern, non-exploitable anomaly | **24 hours** | On-call engineer | Volume spike detection; latency increase; disk space warning; cert expiry approaching |

### 2.1 Severity Escalation Rules

| Condition | Action |
|---|---|
| P2 unresolved after 4 hours | Auto-escalate to P1 |
| P1 unresolved after 4 hours | Auto-escalate to P0 |
| Any P0 involving funds | IC + Legal Counsel + Empire Liaison + all multi-sig holders paged simultaneously |
| IC unreachable within 15 minutes | Secondary IC assumes command; Board notified within 1 hour |
| Suspected SAR criteria met (≥$5,000) | Empire informed within 1 hour; Legal Counsel determines SAR filing |
| Suspected regulatory violation | Legal Counsel paged within 30 minutes |

---

## 3. Detection and Alerting

### 3.1 Automated Detection

| Monitor | Tool | Check Interval | P0 Trigger | P1 Trigger | P2 Trigger |
|---|---|---|---|---|---|
| Custody oracle freshness | Datadog | 10 s | `discrepancy_detected == true` | Slot age > 5 | Slot age > 3 |
| OFAC oracle staleness | Datadog | 1 min | — | Age > 48 h | Age > 24 h |
| AML provider availability | Datadog | 1 min | — | Both providers down >30 min | One provider down |
| CEDEX API error rate | Datadog | 30 s | — | 5xx > 10% for 5 min | 5xx > 5% |
| RPC latency | Datadog | 10 s | — | Primary + fallback both degraded | Primary down (failover active) |
| Transfer Hook error spike | Datadog | 1 min | Unexpected 6001 (custody) | Error rate > 5% | Error rate > 1% |
| Global Pool balance | Custom | Every block | Balance decreased | — | — |
| Multi-sig transaction | Datadog | Real-time | Unauthorized upgrade attempt | — | — |
| Solana network | Helius | 30 s | — | Network halt > 5 min | TPS < 500 |
| Empire API health | Datadog | 30 s | — | 5xx for 5 min | Latency >2s |
| CFIUS-flagged wallet activity *(Module 3 mints)* | Custom | Per transfer | New ≥5% accumulation by flagged wallet cluster | Ownership trace incomplete | — |
| FIRPTA withholding queue *(Module 2)* | Datadog | 1 hour | — | Queue >48h delayed | Queue >24h delayed |

### 3.2 Alert Routing

| Severity | PagerDuty Policy | Notification |
|---|---|---|
| P0 | `rwa-tokens-critical` | Phone call + SMS + Slack + email — IC + all leads + multi-sig holders |
| P1 | `rwa-tokens-high` | SMS + Slack + email — IC + Technical Lead |
| P2 | `rwa-tokens-medium` | Slack + email — on-call engineer |
| P3 | `rwa-tokens-low` | Slack only — on-call engineer (next business day) |

### 3.3 Manual Reporting Channels

Anyone can declare an incident by:

- PagerDuty manual trigger
- Slack: `/incident P0 <description>`
- Email: `incidents@rwatokens.net`
- Security disclosure: `security@rwatokens.net` (PGP key at rwatokens.net/.well-known/pgp.asc)
- Phone: IC direct line (P0 only)

---

## 4. General Response Procedure

Every incident follows this seven-step framework. Specific runbooks (Sections 5–12) provide detailed procedures for common types.

```
1. DETECT      — automated alert OR manual report
2. TRIAGE      — IC confirms severity within SLA; opens runbook
3. CONTAIN     — stop the bleeding (Control 42, RPC failover, key revocation)
4. INVESTIGATE — on-chain forensics, log review, oracle audit
5. REMEDIATE   — patch, upgrade, key rotation, configuration fix
6. RECOVER     — verify integrity (2-of-3 oracle consensus); resume operations
7. POST-MORTEM — blameless review within 72h; action items in 5 business days
```

---

## 5. Runbook A — Custody Discrepancy (P0)

**Trigger:** `CustodyOracle.discrepancy_detected == true`. Empire-attested `common_b_balance` does not match on-chain `token_supply` for an ST22 mint. This is the most severe possible incident — it indicates either an unauthorized minting event or a corruption of the §17A custody record. Applies to all three modules.

### 5.1 Immediate Actions (0–15 minutes)

```
1. CONFIRM ALERT
   $ curl -s https://api.cedex.market/v1/oracle/<MINT>/custody | jq
   → Verify discrepancy is real (not a Datadog flap)

2. TRANSFERS ALREADY HALTED — Control 1 (CV-01) rejects with Error 6001
   → No manual action required for containment
   → Verification: attempt a test transfer; expect Error 6001

3. NOTIFY EMPIRE (15-minute SLA)
   → Phone: Empire compliance hotline (Patrick Mokros + Empire on-call)
   → Email: empire-compliance@empirestocktransfer.com
   → Content: "Custody discrepancy on mint <ADDRESS>. Oracle: balance=<X>,
     supply=<Y>, delta=<Z>, slot=<S>, timestamp=<T>."

4. NOTIFY IC if not already paged
   → PagerDuty: trigger P0
   → Slack: #incident-YYYY-MM-DD

5. PRESERVE EVIDENCE
   → Snapshot CustodyOracle account state
   → Record current slot, timestamp, blockhash
   → Screenshot Datadog custody dashboard
   → Capture last 100 mint_to/burn instructions for affected mint
```

### 5.2 Investigation (15–60 minutes)

Possible root causes:

| Root cause | Indicator | Owner |
|---|---|---|
| Empire custody change not yet reflected in oracle (relay lag) | Empire confirms count matches oracle target; relay logs show slow update | Technical Lead |
| Unauthorized minting | On-chain `mint_to` instruction not authorized by Groovy Company, Inc. | Compliance Lead — escalate to Legal Counsel |
| Token burn without custody withdrawal *(should never happen)* | Burn instruction observed; no corresponding Empire withdrawal | Compliance Lead |
| Oracle relay malfunction (Ed25519 signature) | Relay logs show signature error; Empire data is correct | Technical Lead |
| Empire API returning stale or incorrect data | Empire status check fails or returns mismatched count | Empire Liaison |
| Compromised Empire attestation key | Multiple inconsistent attestations; Empire confirms key compromise | IC — escalate to Runbook G |

```bash
# Investigation commands
solana transaction-history <MINT_ADDRESS> --limit 100 \
  | grep -E "(mint_to|burn)"

curl -s https://api.empirestocktransfer.com/v1/custody/<CUSIP> \
  | jq '.common_b_balance, .last_attestation_slot'

pm2 logs custody-relay --lines 500 \
  | grep -E "(error|warn|signature)"
```

### 5.3 Resolution

```
6. RESOLVE BY ROOT CAUSE
   IF oracle lag → restart custody-relay; verify attestation freshens
   IF Empire data error → Empire corrects; relay pushes update
   IF unauthorized mint → escalate to Legal Counsel; SEC notification assessment;
                          Empire reconciliation; potential Form 8-K (Item 8.01)
   IF key compromise → execute Runbook G (Empire attestation key compromise)

7. VERIFY 2-OF-3 ORACLE CONSENSUS
   → Primary (Empire Ed25519): balance == supply
   → Secondary (RWA Tokens verification node): confirms match
   → Tertiary (quarterly audit record): consistent

8. RESUME TRADING
   → CustodyOracle.discrepancy_detected → false
   → Test transfer succeeds (returns TransferValidated event)
   → Datadog confirms normal transfer rate
   → Notify stakeholders: "Resolved" (Section 13)
```

### 5.4 Post-Resolution Obligations

- SAR criteria assessment by Legal Counsel within 24 hours (BSA, 31 CFR §1010.320) [2]
- If unauthorized mint or material misstatement: Form 8-K Item 8.01 within 4 business days [3]
- Empire MSF reconciliation report within 5 business days
- Public post-mortem within 30 days unless Legal Counsel withholds for cause

---

## 6. Runbook B — Smart Contract Exploit (P0)

**Trigger:** Unauthorized state change, fund extraction, control bypass, or unexpected error pattern indicating a vulnerability in the Transfer Hook, AMM, oracle aggregator, or governance program.

### 6.1 Immediate Actions (0–15 minutes)

```
1. ACTIVATE CONTROL 42 — REGULATORY FREEZE (REG-42)
   → Authority: Legal Counsel + 3-of-5 multi-sig
   → Freezes ALL transfers on affected mint(s)
   $ npx ts-node scripts/emergency/regulatory-freeze.ts \
       --mint <AFFECTED_MINT> --freeze true \
       --keypair usb://ledger

2. IF EXPLOIT IS CROSS-MINT (affecting multiple issuers)
   → Freeze ALL mints simultaneously (nuclear option)
   → Use ONLY when exploit is confirmed systemic
   → Requires explicit IC + Legal Counsel sign-off, recorded on Slack

3. PRESERVE ON-CHAIN EVIDENCE
   → Record all transactions from suspected attacker wallet(s)
   → Snapshot all affected account states
   → Record Solana slot and blockhash at detection
   → Save Datadog alert payload + correlation IDs

4. NOTIFY: IC + Legal Counsel + Empire Liaison + ALL multi-sig holders
   → Signal channel for multi-sig coordination (encrypted)
   → PagerDuty mass-page for upgrade signers
```

### 6.2 Investigation

```
5. IDENTIFY ATTACK VECTOR
   → Which control was bypassed? (CV-01–RK-40 catalog in Compliance Guide)
   → Which instruction was exploited?
   → Is it: program logic flaw, oracle manipulation, account confusion,
     CPI re-entrancy, arithmetic overflow, or governance bypass?

6. IDENTIFY AFFECTED WALLETS AND MINTS
   → Transaction trace from attacker wallet(s)
   → Total funds at risk or extracted
   → Affected investor count (for disclosure)

7. DETERMINE REMEDIATION CLASS
   → Program vulnerability → emergency upgrade required
   → Oracle vulnerability → key rotation + relay fix
   → Configuration vulnerability → parameter adjustment via 3-of-5
```

### 6.3 Remediation

```
8. IF PROGRAM UPGRADE NEEDED:
   a) Build patched version on isolated branch
   b) Run Certora — all 6 invariants must pass [4]
   c) Independent audit attestation (Trail of Bits / OtterSec / Halborn)
   d) Create emergency governance proposal
   e) Collect 5-of-9 multi-sig signatures
   f) 24h timelock — cancellable by 2-of-5 during window
   g) Deploy upgrade
   h) Verify on-chain: new program hash matches expected; SecurityConfig version increments

9. LIFT CONTROL 42 FREEZE
   → Authority: Legal Counsel + 3-of-5 multi-sig
   → Pre-conditions: patch deployed; 2-of-3 oracle consensus healthy;
     test transfer succeeds; monitoring shows normal operation
   $ npx ts-node scripts/emergency/regulatory-freeze.ts \
       --mint <AFFECTED_MINT> --freeze false \
       --keypair usb://ledger

10. ENHANCED MONITORING — 48 HOURS
    → Datadog thresholds tightened (5x sensitivity)
    → Manual review of first 100 post-resume transactions
    → Compliance Lead reviews every error code emitted
```

### 6.4 Post-Resolution Obligations

- Form 8-K Item 1.05 (cybersecurity incident, if material) within 4 business days [5]
- Bug bounty payment if exploit reported via responsible disclosure (Security Model bug bounty schedule)
- Whitepaper Section 16 update with new mitigation
- ADR (Architecture Decision Record) entry documenting the architectural change

---

## 7. Runbook C — Oracle Failure (P1/P2)

### 7.1 Custody Oracle Stale (P1)

**Trigger:** Custody oracle slot age > 5. Transfers automatically halted (Error 6002). Affects all three modules equally.

```
1. CHECK RELAY SERVICE
   $ pm2 status custody-relay
   IF stopped → pm2 restart custody-relay
   IF running but stale → pm2 logs custody-relay --lines 200

2. CHECK EMPIRE API
   $ curl -s https://api.empirestocktransfer.com/v1/custody/health
   IF 5xx → Empire API down; contact Empire Liaison
   IF 200 with stale data → Empire backend; contact Empire Liaison

3. CHECK RPC CONNECTIVITY
   $ solana cluster-version --url <RPC_ENDPOINT>
   IF timeout → RPC down; check Helius status (status.helius.dev)
   Failover → switch to Triton (automated; verify it triggered)

4. RESTART RELAY WITH FRESH RPC
   $ pm2 restart custody-relay --update-env
   → Monitor: oracle slot age should drop to 0–1 within 5 slots

5. IF UNRESOLVED AFTER 30 MINUTES
   → Escalate to P0
   → Prepare extended-halt communication (Section 13)
```

### 7.2 OFAC Oracle Stale

P1 if >48h, P2 if >24h. >48h triggers Error 6005 on every transfer (all modules).

```
1. CHECK OFAC INDEXER
   $ pm2 status ofac-indexer
   $ pm2 logs ofac-indexer --lines 200

2. CHECK TREASURY API
   $ curl -s https://www.treasury.gov/ofac/downloads/sdn.xml | head -c 200
   IF down → Treasury unavailable; cached list valid <48h
   IF 200 → indexer-side issue

3. RESTART INDEXER
   $ pm2 restart ofac-indexer
   $ curl https://api.cedex.market/v1/oracle/ofac/status

4. IF >48h STALE: ALL TRANSFERS HALTED (Error 6005)
   → Escalate to P1
   → Communications: "OFAC oracle maintenance — trading paused"
```

### 7.3 AML Provider Failure (P2 unless dual outage)

Chainalysis KYT + TRM Labs are dual-provider. A single failure is degraded; a dual failure is P1.

```
1. IDENTIFY DOWN PROVIDER(S)
   $ pm2 logs aml-bridge --lines 200 | grep -E "(timeout|error|503)"

2. SINGLE PROVIDER DOWN (P2)
   → Surviving provider's score is used
   → No transfer impact for wallets with cached scores <6h

3. BOTH PROVIDERS DOWN (P1)
   → Cached scores used for wallets <6h old
   → New wallets CANNOT trade (no score → Error 6006)
   → Escalate to P1 if >30 minutes

4. CHECK API KEYS (rotate if expired)
   → Chainalysis: AWS Secrets Manager
   → TRM Labs: AWS Secrets Manager
   $ pm2 restart aml-bridge
```

### 7.4 TWAP Oracle Stale (P2)

Pyth Network feed via TWAP consumer.

```
1. CHECK PYTH FEED
   → Pyth status page: status.pyth.network
   → If Pyth-wide → Solana-wide issue

2. CHECK TWAP CONSUMER
   $ pm2 status twap-consumer
   $ pm2 logs twap-consumer --lines 200

3. IMPACT
   → After 5 minutes stale: CB-21 (price impact circuit breaker) disabled
   → Trades execute WITHOUT price-impact protection
   → All other 41 controls remain active
   → P2 alert — short-term degradation acceptable

4. RESTART
   $ pm2 restart twap-consumer
```

### 7.5 EDGAR Oracle Stale (P2 — Module 1 / Module 3 only)

EDGAR feeds the Layer 9 IDOS module and the Module 1/3 issuer reporting flag (HP-25 jurisdiction). Module 2 SPEs are typically non-reporting and unaffected.

```
1. CHECK EDGAR PIPELINE
   $ pm2 status edgar-pipeline
   $ pm2 logs edgar-pipeline --lines 200

2. CHECK SEC EDGAR
   $ curl -s https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany | head
   IF 5xx → SEC down (rare); use last batch
   IF 200 → pipeline-side issue

3. RESTART
   $ pm2 restart edgar-pipeline
   → Last batch is valid <24h for HP-25 jurisdiction flag purposes
```

---

## 8. Runbook D — RPC Infrastructure Degradation (P1/P2)

**Trigger:** Primary RPC (Helius) latency >500ms, error rate >5%, or total failure.

```
1. AUTOMATIC FAILOVER
   → SDK and relay services switch to Triton fallback automatically
   → P2 alert fires on failover
   $ curl -s https://api.cedex.market/v1/health | jq '.rpc_latency_ms,.rpc_provider'

2. CHECK HELIUS STATUS
   → status.helius.dev
   IF incident → wait for resolution
   IF clean → contact Helius dedicated support channel

3. IF BOTH PRIMARY + FALLBACK DEGRADED (P1)
   → All oracle relays will fail → custody oracle stales → transfers halt
   → Effectively a Solana connectivity issue from platform's perspective
   → Communications: "Infrastructure maintenance — trading paused"

4. RECOVERY
   → Monitor Helius status
   → On restoration: verify all relay services reconnect
   → Verify oracle freshness, CEDEX order book sync
   → Resume normal operations
```

> **Why dedicated cluster + failover.** The Beta 2 (MSPC, Nov 2025) incident proved that a shared RPC tier (200 req/sec, 50 sendTx/sec) is insufficient for ST22 launch volume — bots saturated capacity, legitimate users saw failures, and the cooldown control was effectively bypassed for transactions that exceeded the rate limit. The architectural fix (dedicated Helius 500+ req/sec + Triton failover + transaction queuing) is the load-bearing infrastructure upgrade that makes 600 TPS sustained achievable [6].

---

## 9. Runbook E — Circuit Breaker Activation (P2)

**Trigger:** Automated circuit breaker fires — trading halted or restricted for a specific mint.

### 9.1 Price Halt — CB-20 (>10% move in 5 minutes)

```
1. VERIFY LEGITIMATE TRIGGER
   → CEDEX trading history: was there genuine volume causing the move?
   → Coordinated activity: multiple wallets, timing patterns?
   → News: 8-K filing, press release, market event justifies?

2. NO ACTION REQUIRED — AUTOMATIC RECOVERY
   → 15-minute cooldown
   → Circuit breaker resets when TWAP normalizes
   → Monitor: next post-cooldown trade should succeed

3. IF REPEATED (>3 in 24h)
   → Investigate for manipulation (Exchange Act §9, §10)
   → PL-18 cross-wallet clustering review
   → Compliance Lead reviews for SAR criteria
```

### 9.2 Price Impact Block — CB-21 (single trade >2% TWAP impact)

```
1. AUTOMATIC: trade rejected with Error 6021
   → No manual action; user can split into smaller trades

2. MONITOR for repeated rejections
   → May indicate institutional rebalance hitting limits
   → Communications team prepares "Large trade routing" guidance
```

### 9.3 Velocity Halt — PL-17 (50 tx/hour wallet limit) / Volume Halt

```
1. IDENTIFY WALLET
   $ # Datadog query
   transfer_hook_errors{code="6022"} | extract wallet_address

2. AUTOMATIC: wallet halted for 24h (PL-17) or per-mint limits (custom)
   → No manual action
   → Other wallets unaffected

3. INVESTIGATION
   → Legitimate institutional rebalance? (KYB-verified institution flag)
   → Coordinated activity across wallets? (PL-18 clustering)
   → Compliance Lead reviews within 24h; SAR if criteria met
```

---

## 10. Runbook F — Regulatory Freeze, Control 42 (P0)

**Trigger:** Legal Counsel directs immediate halt of transfers on a specific mint or platform-wide. The most severe containment action; used only when legally required.

### 10.1 Triggers Requiring Control 42

| Trigger | Authority | Speed | Citation |
|---|---|---|---|
| SEC enforcement action against issuer | Legal Counsel | Immediate | SEC v. issuer in question |
| Court order / subpoena requiring halt | Legal Counsel | Immediate | Per court order |
| FinCEN SAR investigation requiring halt | Legal Counsel | Immediate | 31 CFR §1010.320 [2] |
| OFAC emergency SDN designation | Automated (SC-30/33) + Legal Counsel confirmation | Automatic | OFAC SDN List program |
| Active exploit (during investigation) | IC + Legal Counsel | Immediate | Internal — exploit response |
| Issuer / SPE bankruptcy filing | Automated (PC-35) | Automatic — protective conversion | Certificate of Designation |
| **CFIUS mitigation order** *(Module 3 only)* | Legal Counsel + IC | Immediate | 31 CFR Part 800 [7] |
| **EAR violation** *(Module 3 only)* | Legal Counsel | Immediate | 15 CFR Part 730 |

### 10.2 Activation Procedure

```
1. LEGAL COUNSEL AUTHORIZATION (written or verbal — written within 1h)
   → Reason documented in incident channel
   → Legal authority cited (court order #, OFAC designation, etc.)

2. MULTI-SIG EXECUTION (3-of-5)
   → Coordinate signers via Signal (encrypted)
   → Execute:
   $ npx ts-node scripts/emergency/regulatory-freeze.ts \
       --mint <MINT_ADDRESS> \
       --freeze true \
       --keypair usb://ledger
   → NO TIMELOCK — executes immediately

3. VERIFY FREEZE ACTIVE
   → Test transfer attempt → expect Error 6042
   → SecurityConfig.is_paused == true
   → On-chain event: ControlFortyTwoActivated emitted

4. NOTIFY STAKEHOLDERS
   → Empire Stock Transfer (immediate)
   → Affected issuer (within 1h) — written notice
   → Affected investors (via Empire portal notification)
   → Status page (status.cedex.market): "Trading halted for [SYMBOL] — regulatory review"
   → SEC Form 8-K Item 8.01 if material
```

### 10.3 Deactivation Procedure

Control 42 freeze is lifted ONLY when ALL of the following are satisfied:

```
1. Legal Counsel authorizes lift IN WRITING
2. Root cause resolved and documented
3. 3-of-5 multi-sig executes unfreeze:
   $ npx ts-node scripts/emergency/regulatory-freeze.ts \
       --mint <MINT_ADDRESS> --freeze false --keypair usb://ledger
4. Test transfer succeeds (TransferValidated event emitted)
5. Monitoring confirms 4 hours of normal operations
6. Stakeholder notification: "Trading resumed for [SYMBOL]"
```

---

## 11. Runbook G — Key Compromise (P0)

**Trigger:** Suspected or confirmed compromise of any signing key (multi-sig signer, oracle relay, Empire attestation).

### 11.1 Multi-Sig Signer Key Compromise

```
1. ASSESS SEVERITY
   → How many keys compromised?
   → Is attacker below threshold (5-of-9 needs 5; 3-of-5 needs 3)?
   → Has any unauthorized transaction been submitted or proposed?

2. IF BELOW THRESHOLD (1–4 of 9, or 1–2 of 5)
   → Attacker cannot execute. Immediate risk LOW.
   → Rotate compromised key(s) via governance proposal
   → Monitor for unauthorized multi-sig proposals

3. IF AT OR ABOVE THRESHOLD — CRITICAL P0
   → Check: any pending program upgrades in 24h timelock?
   → IF YES: CANCEL pending upgrade immediately (2-of-5 can cancel)
   → Activate Control 42 across all mints (precautionary)
   → Emergency governance: rotate ALL 9 upgrade keys + ALL 5 parameter keys
   → Physical security review of all key holders

4. KEY ROTATION PROCEDURE
   a) Generate new keys on FRESH Ledger Enterprise devices
      (HSM-backed, not software wallets)
   b) Governance proposal: register new keys, deauthorize old
   c) 48h timelock (standard procedure even in emergency)
   d) Execute rotation (5-of-9 for upgrade, 3-of-5 for parameter)
   e) Verify: old keys rejected, new keys accepted on-chain
   f) Update Network Configuration documentation
```

### 11.2 Oracle Relay Key Compromise

```
1. IMPACT
   → Attacker could submit false oracle data
   → MITIGATIONS:
     - Ed25519 payloads include slot — stale data rejected (CV-04)
     - 2-of-3 consensus catches manipulated data if only 1 relay compromised
     - Custody oracle compromise alone cannot bypass 1:1 ratio check (CV-02)

2. ROTATE IMMEDIATELY
   → Generate new key in AWS KMS (region-replicated)
   → Update oracle program: register new relay authority via 3-of-5
   → Restart relay service with new key
   → Old key deauthorized in same transaction

3. AUDIT: review last 24h of oracle updates
   → Look for inconsistencies between attestations
   → Cross-reference with Empire's records (custody oracle)
   → Cross-reference with Treasury OFAC source-of-truth
```

### 11.3 Empire Attestation Key Compromise

The most critical key in the entire architecture. It controls 1:1 backing verification.

```
1. IMPACT
   → Attacker could submit false custody attestations
   → If undetected, could mask unauthorized minting
   → DETECTION: 2-of-3 oracle consensus (Empire + RWA Tokens verification node + quarterly audit) catches single-key manipulation

2. IMMEDIATE: HALT ALL TRANSFERS (Custody oracle becomes untrusted)
   → IC decision: activate Control 42 across ALL mints
   → This is the systemic-risk scenario where platform-wide freeze is justified

3. COORDINATE WITH EMPIRE
   → Empire revokes compromised key
   → Empire generates new Ed25519 keypair on internal HSM
   → Empire communicates new public key via secure channel (PGP-signed email + voice confirmation)

4. ON-CHAIN UPDATE
   → Governance proposal: update empire_pubkey on all CustodyOracle accounts
   → 48h timelock (or emergency override with Board approval)
   → 5-of-9 multi-sig executes

5. RESUME
   → New attestations verified on-chain
   → Control 42 freeze lifted after 2-of-3 consensus confirms integrity
   → 4-hour enhanced monitoring
   → Form 8-K Item 8.01 if material
```

> **Why this is the highest-stakes key.** Section 17A of the Exchange Act delegates the official shareholder register to Empire, and the Joint Staff Statement of Jan 28, 2026 [8] requires the official register to integrate the DLT record. The Empire attestation key is the cryptographic bridge between those two requirements. If it is compromised and undetected, the platform fails the Category 1 Model B test for "1:1 backing verifiable on-chain" (Req. 3). The 2-of-3 consensus is not optional — it exists specifically to make this scenario detectable [9].

---

## 12. Module-Specific Runbooks

The 42 controls and the seven core runbooks above are identical across all three modules. This section adds runbooks that apply only to specific modules because the underlying asset class introduces incident types that don't exist in the other modules.

### 12.1 Module 1 — Equities-Specific Runbooks

#### 12.1.1 Underlying Common Stock Halt or Delisting

**Trigger:** The issuer's underlying common stock (the share class senior to the tokenized Common Class B) is halted by SEC, OTC Markets, or its primary exchange (NASDAQ / NYSE / TSX), or moves to Caveat Emptor / Pink Limited / Pink No Information / Expert Market.

```
1. CONFIRM SOURCE
   → SEC trading suspension order (Exchange Act §12(k))
   → OTC Markets tier change (https://www.otcmarkets.com)
   → NASDAQ/NYSE delisting notice
   → TSX SEDAR+ filing

2. ASSESS ST22 IMPACT
   → ST22 Common B is a SEPARATE class from Common A; halt of Common A
     does NOT automatically halt Common B
   → BUT: protective conversion (PC-36) may trigger if SEC enforcement is involved
   → Material news → likely 8-K Item 3.01 / 8.01 by issuer

3. ENGAGEMENT
   → Notify issuer counsel within 1 hour
   → Empire Liaison verifies MSF integrity
   → Legal Counsel determines whether Control 42 freeze is required
     (it usually is NOT — the ST22 token is independent of Common A)

4. COMMUNICATIONS
   → Status page: factual notice of underlying halt; clarify ST22 status
   → Issuer notification within 4 hours
   → Investor notification via Empire portal
   → Do NOT speculate about cause of underlying halt
```

#### 12.1.2 OTC Tier Change Affecting IDOS Score

**Trigger:** An issuer's OTC tier moves between OTCQX / OTCQB / OTCID / Pink Limited / Pink No Information / Expert Market, materially changing their IDOS score and ST22 trading characteristics.

```
1. AUTOMATED: EDGAR pipeline + OTC Markets feed update IDOS within 60s
2. ST22 trading continues unless an exemption is affected
   (e.g., loss of 15c2-11 broker-dealer publication eligibility for the issuer's
   common stock does NOT directly affect ST22, which trades on CEDEX, not via
   broker-dealer quotations)
3. Compliance Lead reviews: any change to issuer's reporting status
   that affects HP-25 jurisdiction flag (reporting vs. non-reporting issuer
   determines Reg S 6-month vs. 12-month period)
4. If HP-25 changes: existing HoldingPeriodAccounts retain their original
   period (HP-26 immutability); only NEW purchases reflect the new period
```

#### 12.1.3 Issuer Bankruptcy (Chapter 7 / 11)

**Trigger:** Issuer files Chapter 7 or Chapter 11 bankruptcy. Automatic protective conversion (PC-35).

```
1. AUTOMATIC: PC-35 fires when bankruptcy filing detected (EDGAR pipeline)
2. ALL Common Class B shares convert to common stock per Certificate of Designation
3. ST22 tokens BURNED on-chain; investors receive common stock claim
4. Empire updates MSF; investors hold equity through bankruptcy proceedings
5. Form 8-K coordination with issuer counsel
6. NO Control 42 needed — protective conversion is the architectural answer
```

### 12.2 Module 2 — Real Estate-Specific Runbooks

#### 12.2.1 Title Defect Discovered Post-Tokenization

**Trigger:** Title insurance claim, lis pendens, or recorded encumbrance discovered after the SPE has tokenized.

```
1. ASSESS
   → Insured by title policy? (claim against title insurer)
   → Encumbrance senior or junior to SPE's title?
   → Material to property value?

2. PROTECTIVE CONVERSION (PC-38) — DISCRETIONARY
   → If material breach of tripartite reps & warranties:
     IC + Empire Liaison may invoke PC-38
   → Common Class B converts to common stock of SPE
   → ST22 burned; investors hold direct SPE equity
   → SPE equity proceeds with claim against title insurer

3. NO CONVERSION
   → If insurable defect being cured by title insurer
   → ST22 trading continues
   → Disclosure via Empire portal
```

#### 12.2.2 Lender Consent Breach (Change of Control)

**Trigger:** Tokenization or subsequent transfers trigger a lender's "change of control" or "transfer of equity" provision in the SPE's mortgage / credit facility, and the lender declares default.

```
1. IMMEDIATE (within 30 minutes)
   → Legal Counsel reviews loan documents
   → Confirm whether ST22 issuance or specific transfer event triggered

2. CURE PERIOD
   → Most loan documents grant 30–90 day cure
   → Negotiate consent or refinance during cure

3. IF DEFAULT NOT CURED
   → Likely PC-38 trigger (material breach of tripartite)
   → Foreclosure risk → SPE equity loses value
   → Protective conversion preserves investor common stock claim
   → Property may be sold under foreclosure; SPE distributes residual
```

#### 12.2.3 FIRPTA Withholding Failure

**Trigger:** Foreign investor distribution paid without FIRPTA withholding (26 U.S.C. §897, §1445) [10].

```
1. STOP ANY ADDITIONAL DISTRIBUTIONS
   → Empire Liaison freezes the foreign investor's distribution flow
   → No on-chain action — distributions are off-chain (USDC/PYUSD payouts)

2. CURE WITHHOLDING
   → SPE remits the under-withheld amount + interest to IRS
   → File amended Form 8288 / 8288-A
   → 24-hour SLA — interest accrues daily

3. DISCLOSURE
   → No 8-K typically required (not material at SPE scale)
   → Document in retention per BSA §1010.410
   → Update SPE compliance officer training
```

### 12.3 Module 3 — CORECM-Specific Runbooks

#### 12.3.1 CFIUS Mitigation Order Post-Issuance

**Trigger:** CFIUS imposes a mitigation order on a CORECM issuer post-tokenization, restricting foreign ownership or specific investor categories [7].

```
1. CONTROL 42 ACTIVATION (Selective)
   → Legal Counsel + 3-of-5 multi-sig
   → Freeze applies only to flagged wallet clusters, not platform-wide
   $ npx ts-node scripts/emergency/regulatory-freeze.ts \
       --mint <MINT> --wallet-list <CFIUS_FLAGGED.json> \
       --freeze true --keypair usb://ledger

2. DIVESTITURE COORDINATION
   → Mitigation orders typically require divestiture by foreign person
   → Empire Liaison structures divestiture mechanism
   → Selective Control 42 lifted only for the divestiture-target wallet
     to a CFIUS-cleared buyer

3. ONGOING MONITORING
   → PL-18 cluster detection + PL-19 cumulative tracking
   → 5% beneficial-ownership threshold (Module 3 platform overlay)
     surfaces re-aggregation attempts
```

#### 12.3.2 OFAC Critical Mineral Designation

**Trigger:** Treasury OFAC adds a CORECM issuer's foreign supplier, customer, or counterparty to the SDN list (e.g., a Section 232 [11] / IEEPA designation against a strategic mineral exporter from a hostile jurisdiction).

```
1. AUTOMATED: Controls SC-30–SC-34 update within 1 hour of SDN refresh
   → Direct sanctioned wallets blocked at next transfer
   → 2-hop graph clustering surfaces indirect exposure

2. ISSUER-SIDE DUE DILIGENCE
   → Empire Liaison contacts issuer
   → Issuer assesses supply chain exposure to designated party
   → Counsel review for Form 8-K Item 8.01 materiality

3. NO TOKEN HALT TYPICALLY REQUIRED
   → ST22 token is equity in a US issuer, not the sanctioned commodity
   → SDN exposure is at the issuer's commercial level, not the token level
   → Disclosure handled via standard Exchange Act reporting
```

#### 12.3.3 MSHA Pattern of Violations / Imminent Danger Order

**Trigger:** MSHA issues a Pattern of Violations (POV) notice or Imminent Danger Order against the operating mine of a CORECM issuer [12].

```
1. ASSESSMENT
   → POV: chronic safety; serious operational impairment
   → Imminent Danger Order: operations halt at specific mine site

2. ST22 TRADING
   → Generally CONTINUES — token is equity, not the mine itself
   → BUT: material news → 8-K Item 8.01 within 4 business days
   → IDOS score updated; investor disclosure via Empire portal

3. PROTECTIVE CONVERSION ASSESSMENT (PC-38)
   → If ongoing operations are non-viable for ≥90 days → likely material breach
   → IC + Legal Counsel + Empire Liaison evaluate
   → Discretionary; not automatic
```

#### 12.3.4 EAR Violation by Issuer

**Trigger:** Bureau of Industry and Security (BIS) finding that the CORECM issuer exported a controlled material without authorization (15 CFR Parts 730–774) [13].

```
1. IMMEDIATE: Legal Counsel briefing
2. CONTROL 42 — typically NOT required for the ST22 itself
   → EAR violations are commercial, not against the security
3. DISCLOSURE
   → 8-K Item 8.01 if material
   → Empire portal notification
4. MONITORING
   → BIS may impose Denial Order; if so, Form 8-K Item 1.01 (material agreement)
   → Repeat violations may trigger PC-38 assessment
```

---

## 13. Communication Protocol

### 13.1 Internal Communication Channels

| Channel | Use | During Incident |
|---|---|---|
| **Slack `#incident-YYYY-MM-DD`** | Dedicated incident channel | All responders join. Status updates every 15 min (P0) or 30 min (P1). |
| **PagerDuty** | Alerting and acknowledgment | On-call acknowledges within SLA. |
| **Signal (encrypted)** | Multi-sig coordination | Signer coordination for emergency actions only. |
| **Phone (IC direct line)** | P0 only — fallback | When Slack/PagerDuty insufficient. |
| **Datadog Incident Module** | Timeline and metrics correlation | Auto-attached to incident channel |

### 13.2 External Communication

| Audience | Channel | Timing | Owner |
|---|---|---|---|
| Multi-sig holders | Signal | Immediate on P0/P1 | IC |
| Empire Stock Transfer | Compliance hotline + email | 15-min SLA on P0 | Empire Liaison |
| Affected issuer | Direct email + phone | Within 1h on P0 | Communications Lead |
| Affected investors | Empire portal notification | Within 1h on P0 (after containment) | Empire Liaison |
| Public / community | Status page (status.cedex.market) | After containment, never during active investigation | Communications Lead + Legal Counsel |
| **SEC** | EDGAR (8-K) | Per filing deadlines | Legal Counsel |
| **FinCEN** | BSA E-Filing System | Per SAR/CTR rules [2] | Legal Counsel + Empire |
| **OFAC** | Hotline 1-800-540-6322 | Per program requirements | Legal Counsel |
| **CFIUS** *(Module 3)* | Treasury OIS contact | Per mitigation order terms | Legal Counsel |

### 13.3 Communication Templates

#### 13.3.1 Initial External Notice (Status Page)

```
[STATUS PAGE — INVESTIGATING]
[HH:MM UTC] We are investigating a [issue category] affecting [scope].
Trading on [SYMBOL] is [paused/normal]. We will post the next update by [HH:MM UTC].
```

#### 13.3.2 Update (P0 every 15 min, P1 every 30 min)

```
[STATUS PAGE — IDENTIFIED] / [MITIGATING]
[HH:MM UTC] Root cause identified: [brief, factual].
Containment action taken: [specific action].
Trading on [SYMBOL] remains [paused/normal].
Next update by [HH:MM UTC].
```

#### 13.3.3 Resolution

```
[STATUS PAGE — RESOLVED]
[HH:MM UTC] All systems operational.
Root cause: [brief]. Duration: [X hours Y minutes].
Full post-incident report will be published within 72 hours.
```

### 13.4 Communication Rules — Strict

- **Never speculate** about root cause in external communications during active investigation
- **Never share** technical details of an exploit before the patch is deployed
- **Never promise** specific resolution times — use "investigating" / "ETA pending"
- **Always** coordinate external messaging through Communications Lead
- **Always** route SEC / FinCEN / OFAC / CFIUS notifications through Legal Counsel
- **Always** retain timestamped copies of all external notices in the incident retention bucket
- **Never name** Empire Stock Transfer fault publicly without Empire's written sign-off, given the conflict-of-interest disclosure (§1.1)

---

## 14. Post-Incident Review

### 14.1 Timeline

| Milestone | Deadline |
|---|---|
| Post-incident review meeting | 72 hours after resolution |
| Draft post-mortem document | 5 business days |
| Action items assigned | 5 business days |
| Action items tracked in project tracker (Plane / Asana) | 5 business days |
| Public disclosure (if warranted) | 30 calendar days |
| Form 8-K filing (if material) | 4 business days [3][5] |

### 14.2 Post-Mortem Template

```markdown
# Post-Incident Report — RWA-IR-YYYY-NNN

## Summary
- **Severity:** P0 / P1 / P2
- **Module(s) affected:** 1 / 2 / 3 / Platform-wide
- **Duration:** [start UTC] to [resolution UTC] ([X hours Y minutes])
- **Impact:** [mints affected, trades halted, users impacted, $ at risk]
- **Root cause:** [1–2 sentence summary]

## Timeline
| Time (UTC) | Event |
|---|---|
| HH:MM | Alert fired — [description] |
| HH:MM | IC acknowledged |
| HH:MM | Root cause identified |
| HH:MM | Containment action taken |
| HH:MM | Fix deployed |
| HH:MM | Monitoring confirmed healthy |
| HH:MM | Incident declared resolved |

## Root Cause Analysis
[Detailed technical explanation]

## What Went Well
- [example: "CV-01 fail-safe halted transfers within 1 slot of detection"]
- [example: "Empire notified within 8 minutes — under 15-min SLA"]

## What Went Wrong
- [example: "On-call took 18 min to acknowledge (SLA: 15 min)"]
- [example: "No runbook existed for this specific scenario"]

## Action Items
| # | Action | Owner | Priority | Deadline |
|---|---|---|---|---|
| 1 | [specific remediation] | [name] | P0 | [date] |
| 2 | [monitoring improvement] | [name] | P1 | [date] |
| 3 | [runbook update] | [name] | P2 | [date] |

## Regulatory Implications
- SAR filing required? [Yes/No — Legal Counsel determination]
- SEC Form 8-K required? [Yes/No / Item 1.05 / Item 8.01 — Legal Counsel determination]
- Empire notification completed? [Yes/No — timestamp]
- CFIUS notification (Module 3)? [Yes/No / N/A]
- FIRPTA reconciliation (Module 2)? [Yes/No / N/A]

## Lessons Learned
[Key takeaways for the team]

## Architecture Decision Record
[If architectural change resulted, link to new ADR]
```

### 14.3 Blameless Culture

Post-incident reviews focus on systems and processes, not individuals. The goal is to understand what happened, why it happened, and how to prevent recurrence. If human error contributed, the question is *"why did the system allow this error to propagate?"* — not *"who made the mistake?"* This norm is non-negotiable; it is what makes engineers report incidents promptly instead of trying to fix them silently.

---

## 15. Escalation Contact Sheet

| Role | Primary | Secondary | Contact Method |
|---|---|---|---|
| **Incident Commander** | Frank Yglesias — Chairman & CTO | BSA/AML Officer (interim) | PagerDuty → Phone → Signal |
| **Technical Lead** | Jhony Navarro — Engineering | Senior on-call engineer | PagerDuty → Slack |
| **Compliance Lead** | Legal Counsel | BSA/AML Officer | Phone → Email |
| **Empire Liaison** | Patrick Mokros — COO | BSA/AML Officer | Phone → Email |
| **Communications Lead** | BSA/AML Officer | IC | Slack → Email |
| **DevOps** | DevOps on-call | Technical Lead | PagerDuty → Slack |
| **Helius Support** | Helius dedicated support channel | Helius escalation email | Slack → Email |
| **Triton Support** | Triton support email | — | Email |
| **Empire Compliance Hotline** | Empire on-call | empire-compliance@empirestocktransfer.com | Phone → Email |

### 15.1 PagerDuty Services

| Service | Escalation Policy | On-Call Rotation |
|---|---|---|
| `rwa-tokens-custody-oracle` | `rwa-tokens-critical` (P0) | 24/7 weekly rotation |
| `rwa-tokens-cedex-api` | `rwa-tokens-high` (P1) | 24/7 weekly rotation |
| `rwa-tokens-oracle-services` | `rwa-tokens-medium` (P2) | Business hours + on-call |
| `rwa-tokens-infrastructure` | `rwa-tokens-medium` (P2) | Business hours + on-call |
| `rwa-tokens-multisig` | `rwa-tokens-critical` (P0) | All multi-sig signers paged simultaneously |

### 15.2 Regulatory Hotlines

| Authority | Function | Contact |
|---|---|---|
| **SEC Division of Trading and Markets** | Pre-filing engagement | tradingandmarkets@sec.gov · 202-551-5777 |
| **FinCEN** | BSA / SAR / CTR | bsaefilinghelp@fincen.gov |
| **OFAC Hotline** | SDN screening, sanctions | 1-800-540-6322 |
| **CFTC** | Commodities oversight | secretary@cftc.gov |
| **CFIUS Staff Chair** *(Module 3)* | Covered transactions | CFIUS.FOIA@treasury.gov |
| **MSHA District Office** *(Module 3 mine sites)* | Imminent danger / POV | Per mine district |
| **BIS** *(Module 3 export controls)* | EAR violations / Denial Orders | dpo.eclo@bis.doc.gov |

---

## 16. Tabletop Exercise Schedule

Quarterly exercises ensure the team can execute runbooks under pressure. Each exercise is logged in the incident retention bucket; runbook updates resulting from each exercise must be merged within 5 business days.

| Quarter | Scenario | Participants | Objective |
|---|---|---|---|
| **Q3 2026** | Custody discrepancy (Runbook A) | Full team | Validate detection → containment → Empire coordination → resolution |
| **Q4 2026** | Smart contract exploit (Runbook B) | IC + engineers + Legal | Validate Control 42 → emergency upgrade → Certora re-verify |
| **Q1 2027** | Multi-sig key compromise (Runbook G.1) | IC + multi-sig holders | Validate key rotation → pending upgrade cancellation → enhanced monitoring |
| **Q2 2027** | Full oracle cascade failure (Runbook C, all five) | Full team | Validate fail-safe cascade → comms protocol → recovery sequence |
| **Q3 2027** | **Module 3 — CFIUS mitigation order** (Runbook 12.3.1) | IC + Legal + Empire Liaison | Validate selective Control 42 + divestiture coordination |
| **Q4 2027** | **Module 2 — Title defect post-tokenization** (Runbook 12.2.1) | IC + Legal + Empire Liaison | Validate PC-38 discretionary conversion + insurance coordination |
| **Q1 2028** | **Module 1 — Issuer bankruptcy** (Runbook 12.1.3) | IC + Legal + Empire Liaison | Validate PC-35 automatic conversion + Form 8-K coordination |

### 16.1 Exercise Format

```
1. Scenario briefing (10 min) — facilitator presents incident scenario
2. Response execution (45 min) — team follows runbook in real-time
3. Debrief (30 min) — what worked, what didn't, action items
4. Runbook updates (within 5 business days of exercise)
```

### 16.2 Exercise Success Criteria

| Criterion | Measurement |
|---|---|
| IC acknowledged within SLA | PagerDuty timestamp |
| Correct runbook opened | Slack channel evidence |
| Containment action within 15 min (P0) | Slack/Signal timestamps |
| All required notifications sent | Communications Lead checklist |
| Post-mortem drafted within 5 business days | Document timestamp |
| Action items tracked with owners and deadlines | Project tracker entries |

---

## 17. References

- [1] SEC v. Telegram Group Inc., 448 F. Supp. 3d 352 (S.D.N.Y. 2020); In re Kraken (re: staking, 2023). Pattern of platform-operator pressure points addressed by 42-control immutability and the targeted (non-platform-wide) Control 42 design.
- [2] 31 CFR §1010.320 (Suspicious Activity Reports); 31 CFR §1010.311 (Currency Transaction Reports).
- [3] 17 CFR §240.13a-11 — Form 8-K reporting requirements; Items 8.01 (Other Events) and 1.01 (Entry into Material Definitive Agreement). 4 business day filing deadline.
- [4] Certora Prover documentation. Six invariants verified against `otcm_transfer_hook` program: E.1 (custody integrity), E.2 (sanctions enforcement), E.3 (pool non-extractability), E.4 (control immutability), E.5 (fee correctness), E.6 (circuit breaker correctness).
- [5] SEC Cybersecurity Risk Management, Strategy, Governance, and Incident Disclosure rule, 17 CFR §229.106 and Form 8-K Item 1.05. 4 business day filing for material cybersecurity incidents.
- [6] Beta 2 (MSPC, November 2025) post-mortem. RPC capacity exhaustion → bot bypass of cooldown control. Architectural fix: dedicated Helius cluster (500+ req/sec) + Triton failover. See Whitepaper V8 §11.3 and [Security Model](https://claude.ai/chat/Security-Model) §11.3.
- [7] 31 CFR Part 800 — Regulations Pertaining to Certain Investments in the United States by Foreign Persons (CFIUS). §800.244 foreign person definition; §800.219 covered investment.
- [8] U.S. Securities and Exchange Commission. *Joint Staff Statement on Tokenized Securities.* January 28, 2026.
- [9] U.S. Securities and Exchange Commission and U.S. Commodity Futures Trading Commission. *Joint Release Nos. 33-11412 and 34-105020 — Project Crypto.* March 17, 2026.
- [10] 26 U.S.C. §897 (Foreign Investment in Real Property Tax Act); 26 U.S.C. §1445 (withholding); 26 CFR §1.1445.
- [11] Section 232, Trade Expansion Act of 1962, 19 U.S.C. §1862.
- [12] Federal Mine Safety and Health Act of 1977, 30 U.S.C. §801 *et seq.* MSHA Pattern of Violations criteria at 30 CFR Part 104.
- [13] Export Administration Regulations, 15 CFR Parts 730–774; Bureau of Industry and Security enforcement.
- [14] SPL Token-2022 Transfer Hook Extension specification. https://spl.solana.com/token-2022/extensions
- [15] Solana Ed25519 program. https://docs.solana.com/developing/runtime-facilities/programs#ed25519-program (used for custody attestation verification at ~120 CU per check).

---

## Related Documentation

- [Security Model](Security-Model) — Threat model, key management, bug bounty
- [[Oracle Integration Guide](https://claude.ai/chat/Oracle-Integration-Guide)](Oracle-Integration-Guide) — Oracle fail-safe design and chaos testing
- [[Network Configuration](https://claude.ai/chat/Network-Configuration)](Network-Configuration) — RPC endpoints, multi-sig addresses, monitoring
- [[Compliance Integration Guide](https://claude.ai/chat/Compliance-Integration-Guide)](Compliance-Integration-Guide) — SAR filing obligations, regulatory notifications, three-module compliance overlays
- [[Empire Stock Transfer Integration](https://claude.ai/chat/Empire-Stock-Transfer-Integration)](Empire-Stock-Transfer-Integration) — Custody and onboarding deep dive
- [[Smart Contract Reference](https://claude.ai/chat/Smart-Contract-Reference)](Smart-Contract-Reference) — 42 control implementations and error codes (6001–6042)

---

*RWA Tokens Incident Response Playbook · Groovy Company, Inc. · CIK 1499275 · Wyoming · Confidential — Internal Use Only*