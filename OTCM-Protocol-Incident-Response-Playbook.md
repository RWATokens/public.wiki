# OTCM Protocol Incident Response Playbook

**Severity Classification · Escalation Paths · Runbooks · Communication · Post-Incident Review**

Operational reference for the on-call team, DevOps engineers, compliance officers, and executive leadership during production incidents. Every person on the escalation chain must have read this document before their first on-call rotation.

---

## Table of Contents

1. Incident Command Structure
2. Severity Classification
3. Detection and Alerting
4. General Response Procedure
5. Runbook: Custody Discrepancy (P0)
6. Runbook: Smart Contract Exploit (P0)
7. Runbook: Oracle Failure (P1/P2)
8. Runbook: RPC Infrastructure Degradation (P1/P2)
9. Runbook: Circuit Breaker Activation (P2)
10. Runbook: Regulatory Freeze — Control 42 (P0)
11. Runbook: Key Compromise (P0)
12. Communication Protocol
13. Post-Incident Review
14. Escalation Contact Sheet
15. Tabletop Exercise Schedule

---

## 1. Incident Command Structure

### 1.1 Roles

| Role | Person | Responsibility |
|---|---|---|
| **Incident Commander (IC)** | CTO (Frank Yglesias) — primary. CEO (Berj Abajian) — secondary. | Full authority during declared incident. Decides severity, coordinates response, authorizes containment actions. |
| **Technical Lead** | On-call senior engineer | Root cause investigation, remediation execution, technical diagnostics |
| **Communications Lead** | VP Issuer Services (John Morgan) | External communications — status page, investor notifications, issuer notifications |
| **Compliance Lead** | Legal Counsel | Regulatory notification decisions, SAR filing assessment, Control 42 authorization |
| **Empire Liaison** | COO (Patrick Mokros) | Empire Stock Transfer coordination — custody issues, onboarding impacts |

### 1.2 War Room Activation

Upon any P0 or P1 incident declaration:

```
1. PagerDuty fires alert to IC + Technical Lead + Compliance Lead
2. IC acknowledges within 5 minutes (P0) or 15 minutes (P1)
3. IC opens dedicated incident channel (Slack: #incident-YYYY-MM-DD)
4. All responders join within 15 minutes
5. IC assigns roles and opens the relevant runbook
6. Status updates posted to incident channel every 15 minutes (P0) or 30 minutes (P1)
```

### 1.3 Decision Authority

| Action | Authority | Additional Approval |
|---|---|---|
| Declare P0 / P1 | IC (CTO) or on-call engineer (provisional) | IC confirms within 15 min |
| Activate Control 42 (regulatory freeze) | Legal Counsel + 3-of-5 multi-sig | None — immediate |
| Emergency program upgrade | IC (CTO) + 5-of-9 multi-sig | Certora re-verification required post-hoc |
| Notify SEC / FinCEN | Legal Counsel | IC concurrence |
| Public disclosure | IC + Communications Lead | Legal Counsel review |
| Rollback to previous program version | IC (CTO) + 5-of-9 multi-sig | Post-hoc audit attestation |

---

## 2. Severity Classification

| Severity | Definition | Response SLA | Escalation | Examples |
|---|---|---|---|---|
| **P0 — Active Exploit** | Funds at risk, control bypass confirmed, custody discrepancy, key compromise | **15 minutes** | IC + all leads + multi-sig holders | Custody discrepancy detected (6001), Transfer Hook bypass, unauthorized fund extraction, key compromise |
| **P1 — Service Degradation** | Trading halted or severely degraded, oracle stale beyond threshold, CEDEX API down | **1 hour** | IC + Technical Lead + DevOps | Custody oracle stale >5 slots, OFAC oracle >48h, CEDEX 5xx error rate >10%, RPC failover triggered |
| **P2 — Partial Failure** | Non-critical oracle degraded, single service impacted, monitoring alert | **4 hours** | On-call engineer | AML provider timeout (cached serving), TWAP stale >5 min, EDGAR batch failed, single relay crash |
| **P3 — Monitoring Alert** | Threshold warning, unusual pattern, non-exploitable anomaly | **24 hours** | On-call engineer | Volume spike detection, latency increase, disk space warning, cert expiry approaching |

### Severity Escalation

| Condition | Escalation |
|---|---|
| P2 unresolved after 4 hours | Escalate to P1 |
| P1 unresolved after 4 hours | Escalate to P0 |
| Any P0 involving funds | IC + Legal Counsel + Empire + all multi-sig holders |
| IC unreachable within 15 minutes | Secondary IC (CEO) assumes command |

---

## 3. Detection and Alerting

### 3.1 Automated Detection

| Monitor | Tool | Check Interval | P0 Trigger | P1 Trigger | P2 Trigger |
|---|---|---|---|---|---|
| Custody oracle freshness | Datadog | 10 seconds | `discrepancy_detected == true` | Slot age > 5 | Slot age > 3 |
| OFAC oracle staleness | Datadog | 1 minute | — | Age > 48 hours | Age > 24 hours |
| AML provider availability | Datadog | 1 minute | — | Both providers down >30 min | One provider down |
| CEDEX API error rate | Datadog | 30 seconds | — | 5xx rate > 10% for 5 min | 5xx rate > 5% |
| RPC latency | Datadog | 10 seconds | — | Primary + fallback down | Primary down (failover active) |
| Transfer Hook error spike | Datadog | 1 minute | Unexpected 6001 (custody) | Error rate > 5% | Error rate > 1% |
| Global Pool balance | Custom | Every block | Balance decreased | — | — |
| Multi-sig transaction | Datadog | Real-time | Unauthorized upgrade attempt | — | — |
| Solana network | Helius | 30 seconds | — | Network halt > 5 min | TPS < 500 |

### 3.2 Alert Routing

| Severity | PagerDuty Policy | Notification |
|---|---|---|
| P0 | `otcm-critical` — phone call + SMS + Slack + email | IC + all leads + multi-sig holders |
| P1 | `otcm-high` — SMS + Slack + email | IC + Technical Lead |
| P2 | `otcm-medium` — Slack + email | On-call engineer |
| P3 | `otcm-low` — Slack only | On-call engineer (next business day) |

### 3.3 Manual Reporting

Anyone can declare an incident by:
- PagerDuty manual trigger
- Slack: `/incident P0 Custody discrepancy on mint ABC123`
- Email: incidents@otcm.io
- Phone: IC direct line (emergency only)

---

## 4. General Response Procedure

Every incident follows this seven-step framework. Specific runbooks (Sections 5–11) provide detailed procedures for common incident types.

```
STEP 1 — DETECT
  Automated alert fires OR manual report received
  On-call engineer acknowledges within SLA

STEP 2 — TRIAGE (first 15 minutes)
  ├─ Confirm the incident is real (not false positive)
  ├─ Classify severity (P0/P1/P2/P3)
  ├─ Identify affected systems, mints, wallets
  ├─ Estimate blast radius (how many users/issuers affected)
  └─ Open incident channel, page IC if P0/P1

STEP 3 — CONTAIN (immediate)
  ├─ Stop the bleeding — prevent further damage
  ├─ Control 42 (regulatory freeze) if funds at risk
  ├─ Disable affected services if necessary
  ├─ Preserve evidence (logs, on-chain state snapshots)
  └─ Notify Empire Stock Transfer if custody-related

STEP 4 — INVESTIGATE
  ├─ Full on-chain forensics — transaction trace
  ├─ Oracle state audit — attestation history
  ├─ Log analysis — relay services, RPC, CEDEX
  ├─ Smart contract review — identify vulnerability
  └─ Timeline reconstruction (who, what, when, how)

STEP 5 — REMEDIATE
  ├─ If program vulnerability → emergency upgrade (5-of-9 + Certora)
  ├─ If oracle issue → rotate keys, verify backup consensus
  ├─ If key compromise → emergency key rotation
  ├─ If infrastructure → restore, failover, scale
  └─ If external (Solana, Helius) → wait + communicate

STEP 6 — RECOVER
  ├─ Verify fix is in place (on-chain confirmation)
  ├─ 2-of-3 oracle consensus confirms integrity (if custody)
  ├─ Lift Control 42 freeze (if activated)
  ├─ Resume CEDEX trading
  ├─ Verify monitoring shows healthy state
  └─ Notify stakeholders: "Resolved"

STEP 7 — POST-MORTEM (within 72 hours)
  ├─ Root cause analysis
  ├─ Timeline reconstruction
  ├─ Control effectiveness review
  ├─ Remediation verification
  ├─ Process improvement recommendations
  └─ Public disclosure (if warranted)
```

---

## 5. Runbook: Custody Discrepancy (P0)

**Trigger:** CustodyOracle detects `common_b_balance ≠ token_supply` for any mint. Error 6001 on all transfers for the affected mint.

**Severity:** P0 — automatic. No triage needed.

### Immediate Actions (0–15 minutes)

```
1. CONFIRM: Verify discrepancy is real
   $ curl -s https://api.cedex.market/v1/oracle/<MINT>/custody | jq
   → Check: common_b_balance vs token_supply
   → Check: discrepancy_detected == true

2. TRANSFERS ALREADY HALTED (automatic — Control 1 rejects with 6001)
   → No manual action needed for containment
   → Verify: attempt a test transfer and confirm Error 6001

3. NOTIFY EMPIRE (15-minute SLA)
   → Phone: Empire compliance hotline
   → Email: empire-compliance@empirestocktransfer.com
   → Content: "Custody discrepancy detected. Mint: <ADDRESS>.
     Oracle shows balance <X>, supply <Y>. Delta: <Z>."

4. NOTIFY IC (if not already paged)
   → PagerDuty: trigger P0
   → Slack: #incident-YYYY-MM-DD

5. PRESERVE EVIDENCE
   → Snapshot CustodyOracle account state
   → Record current slot, timestamp
   → Screenshot Datadog custody dashboard
```

### Investigation (15–60 minutes)

```
6. DETERMINE ROOT CAUSE
   Possible causes:
   a) Empire custody change not reflected in oracle (relay lag)
   b) Unauthorized minting (check mint authority transactions)
   c) Token burn without custody withdrawal (should never happen)
   d) Oracle relay malfunction (Ed25519 signature issue)
   e) Empire API returning incorrect data

7. COORDINATE WITH EMPIRE
   → Empire confirms actual Common B share count
   → Cross-reference with Master Securityholder File
   → Identify whether discrepancy is in oracle data or actual custody

8. ON-CHAIN FORENSICS
   $ solana transaction-history <MINT_ADDRESS> --limit 50
   → Look for unexpected mint_to or burn instructions
   → Look for program upgrade transactions on Transfer Hook
```

### Resolution

```
9. RESOLVE DISCREPANCY
   If oracle lag: restart custody relay, verify attestation updates
   If Empire data error: Empire corrects records, relay pushes update
   If actual minting discrepancy: escalate to Legal Counsel + SEC notification assessment

10. VERIFY 2-OF-3 ORACLE CONSENSUS
    → Primary (Empire Ed25519): balance matches supply
    → Secondary (OTCM verification node): confirms match
    → Tertiary (quarterly audit record): consistent

11. RESUME TRADING
    → CustodyOracle.discrepancy_detected → false
    → Test transfer succeeds
    → Monitoring confirms normal operation
    → Notify stakeholders: "Resolved"
```

### Post-Resolution

```
12. POST-MORTEM (within 72 hours)
    → Root cause documented
    → Timeline published to incident channel
    → If SAR criteria met (≥$5,000 suspicious): Legal Counsel assesses filing
    → If material: SEC notification within 24 hours per compliance policy
```

---

## 6. Runbook: Smart Contract Exploit (P0)

**Trigger:** Unauthorized state change, fund extraction, control bypass, or unexpected error pattern indicating a vulnerability.

**Severity:** P0 — immediate.

### Immediate Actions (0–15 minutes)

```
1. ACTIVATE CONTROL 42 — REGULATORY FREEZE
   → Requires: Legal Counsel authorization + 3-of-5 multi-sig
   → Freezes ALL transfers on affected mint(s)
   → Script: npx ts-node scripts/emergency/regulatory-freeze.ts \
       --mint <AFFECTED_MINT> --freeze true

2. IF EXPLOIT IS CROSS-MINT (affecting multiple issuers):
   → Freeze ALL mints simultaneously
   → This is the nuclear option — use only when exploit is systemic

3. PRESERVE ON-CHAIN EVIDENCE
   → Record all transactions from suspected attacker wallet(s)
   → Snapshot all affected account states
   → Record Solana slot and block hash at detection

4. NOTIFY: IC + Legal Counsel + Empire + all multi-sig holders
```

### Investigation

```
5. IDENTIFY ATTACK VECTOR
   → Which control was bypassed?
   → Which instruction was exploited?
   → Was it a program logic flaw, oracle manipulation, or account confusion?

6. IDENTIFY AFFECTED WALLETS AND MINTS
   → Transaction trace from attacker wallet(s)
   → Determine total funds at risk or extracted

7. DETERMINE IF UPGRADE IS NEEDED
   → If program vulnerability: emergency upgrade required
   → If oracle vulnerability: rotate keys + fix relay
   → If operational (not code): fix configuration
```

### Remediation

```
8. IF PROGRAM UPGRADE NEEDED:
   a) Build patched version
   b) Run Certora — all 6 invariants must pass
   c) Create emergency governance proposal
   d) Collect 5-of-9 multi-sig signatures
   e) Deploy upgrade
   f) Verify on-chain: patched program active

9. LIFT CONTROL 42 FREEZE
   → Only after: patch deployed + verified + monitoring healthy
   → Requires: Legal Counsel + 3-of-5 multi-sig
   → Script: npx ts-node scripts/emergency/regulatory-freeze.ts \
       --mint <AFFECTED_MINT> --freeze false

10. MONITOR CLOSELY FOR 48 HOURS
    → Enhanced alerting thresholds
    → Manual review of first 100 post-resume transactions
```

---

## 7. Runbook: Oracle Failure (P1/P2)

### Custody Oracle Stale (P1)

**Trigger:** Custody oracle slot age > 5. Transfers automatically halted (Error 6002).

```
1. CHECK RELAY SERVICE
   $ pm2 status custody-relay
   → If stopped: pm2 restart custody-relay
   → If running but stale: check logs
   $ pm2 logs custody-relay --lines 200

2. CHECK EMPIRE API
   $ curl -s https://api.empirestocktransfer.com/v1/custody/health
   → If 5xx: Empire API is down — contact Empire
   → If 200 but stale data: Empire backend issue — contact Empire

3. CHECK RPC CONNECTIVITY
   $ solana cluster-version --url <RPC_ENDPOINT>
   → If timeout: RPC down — check Helius status page
   → Failover: switch to Triton

4. RESTART RELAY WITH FRESH CONNECTION
   $ pm2 restart custody-relay --update-env
   → Monitor: oracle slot age should drop to 0–1

5. IF UNRESOLVED AFTER 30 MINUTES
   → Escalate to P0
   → Prepare for extended trading halt communication
```

### OFAC Oracle Stale (P1 if >48h, P2 if >24h)

```
1. CHECK OFAC INDEXER
   $ pm2 status ofac-indexer
   $ pm2 logs ofac-indexer --lines 200

2. CHECK TREASURY API
   $ curl -s https://api.treasury.gov/ofac/sdn | head -c 200
   → If down: Treasury API unavailable
   → Cached list still valid if <48h

3. RESTART INDEXER
   $ pm2 restart ofac-indexer
   → Verify: curl https://api.cedex.market/v1/oracle/ofac/status

4. IF STALE >48H: ALL TRANSFERS HALT (Error 6005)
   → Escalate to P1
   → Communications: "OFAC oracle maintenance"
```

### AML Provider Failure (P2)

```
1. CHECK WHICH PROVIDER(S) DOWN
   $ pm2 logs aml-bridge --lines 200 | grep "timeout\|error"

2. IF ONE PROVIDER DOWN
   → System uses surviving provider score only
   → P2 — monitor for resolution

3. IF BOTH PROVIDERS DOWN
   → Cached scores used for wallets with scores <6h old
   → New wallets CANNOT trade (no score available → Error 6006)
   → Escalate to P1 if >30 minutes

4. CHECK API KEYS
   → Chainalysis: AWS Secrets Manager → rotate if expired
   → TRM Labs: AWS Secrets Manager → rotate if expired
   $ pm2 restart aml-bridge
```

### TWAP Oracle Stale (P2)

```
1. CHECK PYTH FEED
   → Pyth status page: status.pyth.network
   → If Pyth is down: Solana-wide issue

2. CHECK TWAP CONSUMER
   $ pm2 status twap-consumer
   $ pm2 logs twap-consumer --lines 200

3. IMPACT: Circuit breaker disabled after 5 minutes
   → Trades execute WITHOUT price impact protection
   → All other 41 controls still active
   → P2 alert — acceptable short-term degradation

4. RESTART
   $ pm2 restart twap-consumer
```

---

## 8. Runbook: RPC Infrastructure Degradation (P1/P2)

**Trigger:** Primary RPC (Helius) latency >500ms, error rate >5%, or total failure.

```
1. AUTOMATIC FAILOVER
   → SDK and relay services automatically switch to Triton fallback
   → P2 alert fires on failover trigger
   → Verify failover is active:
   $ curl -s https://api.cedex.market/v1/health | jq '.rpc_latency_ms'

2. CHECK HELIUS STATUS
   → status.helius.dev
   → If incident: wait for resolution
   → If no incident: contact Helius support

3. IF BOTH PRIMARY AND FALLBACK DOWN (P1)
   → All oracle relays will fail → custody oracle stales → transfers halt
   → This is effectively a Solana connectivity issue from OTCM's perspective
   → Communication: "Infrastructure maintenance — trading paused"

4. RECOVERY
   → Monitor Helius status
   → When restored: verify all relay services reconnect
   → Verify: oracle freshness, CEDEX order book sync
   → Resume normal operations
```

---

## 9. Runbook: Circuit Breaker Activation (P2)

**Trigger:** Automated circuit breaker triggered — trading halted or restricted for specific mint.

### Price Halt (>10% move in 5 minutes)

```
1. VERIFY LEGITIMATE TRIGGER
   → Check CEDEX trading history: was there genuine volume causing the move?
   → Check for coordinated activity (multiple wallets, timing patterns)
   → Check if news event justifies the price movement

2. NO ACTION REQUIRED — AUTOMATIC RECOVERY
   → 15-minute cooldown
   → Circuit breaker resets automatically when TWAP normalizes
   → Monitor: next trade after cooldown should succeed

3. IF REPEATED TRIGGERS (>3 in 24h)
   → Investigate for manipulation
   → Check cross-wallet clustering detection
   → Compliance team reviews for SAR criteria
```

### Volume Halt (>30% daily sell by single wallet)

```
1. IDENTIFY WALLET
   → Datadog: transfer_hook_errors where code = 6037
   → Extract wallet address from error details

2. AUTOMATIC: Wallet halted for 24 hours
   → No manual action needed
   → Other wallets unaffected

3. INVESTIGATION
   → Is this a legitimate institutional rebalance?
   → Is this coordinated activity across wallets?
   → Compliance team reviews within 24 hours
```

---

## 10. Runbook: Regulatory Freeze — Control 42 (P0)

**Trigger:** Legal Counsel directs immediate halt of all transfers on a specific mint or platform-wide. This is the most severe containment action and is used only when legally required.

### Activation

```
1. LEGAL COUNSEL AUTHORIZATION
   → Written or verbal authorization from Legal Counsel
   → Reason documented in incident channel

2. MULTI-SIG EXECUTION (3-of-5)
   → Coordinate 3 of 5 authorized signers
   → Execute regulatory freeze:
   $ npx ts-node scripts/emergency/regulatory-freeze.ts \
       --mint <MINT_ADDRESS> \
       --freeze true \
       --keypair usb://ledger
   → NO TIMELOCK — executes immediately

3. VERIFY FREEZE ACTIVE
   → Attempt test transfer → should return Error 6042
   → SecurityConfig.is_paused == true

4. NOTIFY STAKEHOLDERS
   → Empire Stock Transfer (immediate)
   → Affected issuer (within 1 hour)
   → Affected investors (via CEDEX portal notification)
   → Status page: "Trading halted for [SYMBOL] — regulatory review"
```

### Triggers for Control 42

| Trigger | Authority | Speed |
|---|---|---|
| SEC enforcement action against issuer | Legal Counsel | Immediate |
| Court order / subpoena requiring halt | Legal Counsel | Immediate |
| FinCEN SAR investigation requiring halt | Legal Counsel | Immediate |
| OFAC emergency SDN designation | Automated (Control 39) + Legal Counsel confirmation | Automatic |
| Active exploit (while investigation proceeds) | IC (CTO) + Legal Counsel | Immediate |
| Issuer bankruptcy filing | Automated (Control 35) | Automatic — protective conversion |

### Deactivation

Control 42 freeze is lifted ONLY when:

```
1. Legal Counsel authorizes lift (written)
2. Root cause resolved
3. 3-of-5 multi-sig execute unfreeze:
   $ npx ts-node scripts/emergency/regulatory-freeze.ts \
       --mint <MINT_ADDRESS> \
       --freeze false \
       --keypair usb://ledger
4. Test transfer succeeds
5. Monitoring confirms normal operations
6. Stakeholder notification: "Trading resumed"
```

---

## 11. Runbook: Key Compromise (P0)

**Trigger:** Suspected or confirmed compromise of any signing key (multi-sig signer, oracle relay, Empire attestation).

### Multi-Sig Signer Key Compromise

```
1. ASSESS SEVERITY
   → How many keys compromised?
   → Is attacker below threshold (5-of-9 needs 5)?
   → Has any unauthorized transaction been submitted?

2. IF BELOW THRESHOLD (1–4 keys)
   → Attacker cannot execute. Immediate risk is LOW.
   → Rotate compromised key(s) via governance proposal
   → Monitor for unauthorized multi-sig proposals

3. IF AT OR ABOVE THRESHOLD (5+ keys) — CRITICAL P0
   → Check: any pending program upgrades in timelock?
   → If yes: CANCEL pending upgrade immediately (2-of-5 can cancel)
   → Activate Control 42 on all mints (precautionary)
   → Emergency governance: rotate ALL 9 keys
   → Physical security review of all key holders

4. KEY ROTATION PROCEDURE
   a) Generate new keys on fresh Ledger Enterprise devices
   b) Governance proposal: register new keys, deauthorize old
   c) 48-hour timelock (standard procedure even in emergency)
   d) Execute rotation
   e) Verify: old key rejected, new key accepted
```

### Oracle Relay Key Compromise

```
1. IMPACT: Attacker could submit false oracle data
   → Ed25519 payloads include slot — stale data rejected
   → 2-of-3 consensus catches manipulated data (if only 1 compromised)

2. ROTATE IMMEDIATELY
   → Generate new key in AWS KMS
   → Update oracle program: register new relay authority
   → Restart relay service with new key
   → Old key deauthorized

3. AUDIT: Review last 24h of oracle updates for anomalies
```

### Empire Attestation Key Compromise

```
1. IMPACT: Attacker could submit false custody attestations
   → This is the MOST CRITICAL key — controls 1:1 backing verification

2. IMMEDIATE: Halt all transfers (custody oracle becomes untrusted)
   → IC decision: activate Control 42 across ALL mints

3. COORDINATE WITH EMPIRE
   → Empire revokes compromised key
   → Empire generates new Ed25519 keypair on HSM
   → Empire communicates new public key to OTCM

4. ON-CHAIN UPDATE
   → Governance proposal: update empire_pubkey on all CustodyOracle accounts
   → 48-hour timelock (or emergency override with board approval)
   → 5-of-9 multi-sig executes

5. RESUME
   → New attestations verified on-chain
   → Control 42 freeze lifted after 2-of-3 consensus confirms integrity
```

---

## 12. Communication Protocol

### 12.1 Internal Communication

| Channel | Use | During Incident |
|---|---|---|
| **Slack: #incident-YYYY-MM-DD** | Dedicated incident channel | All responders join. Status updates every 15 min (P0) or 30 min (P1). |
| **PagerDuty** | Alerting and acknowledgment | On-call engineer acknowledges within SLA. |
| **Signal (encrypted)** | Multi-sig coordination | Signer coordination for emergency actions. |
| **Phone** | IC direct line | P0 only — when Slack/PagerDuty insufficient. |

### 12.2 External Communication

| Audience | Channel | Timing | Content |
|---|---|---|---|
| **Status page** (status.cedex.market) | Automated + manual | Within 15 min of P0/P1 | System status, affected services, ETA |
| **Institutional investors** | CEDEX portal notification | Within 1 hour of P0 | Incident summary, impact, ETA |
| **Affected issuers** | Direct email + phone | Within 1 hour of P0 | Issuer-specific impact, action required (if any) |
| **Empire Stock Transfer** | Compliance hotline | Within 15 min of custody-related P0 | Custody status, discrepancy details |
| **Public / community** | Social media + blog | After containment — NOT during active response | Post-incident summary |
| **SEC / FinCEN** | Formal notification | Per Legal Counsel determination | If material event or SAR threshold met |

### 12.3 Status Page Template

```
[INVESTIGATING] — [TIMESTAMP UTC]
Title: [Brief description]
Impact: [Trading halted / degraded / specific mints affected]
Affected: [List of affected ST22 tokens or "all"]
Status: Investigating root cause. Updates every [15/30] minutes.

[UPDATE] — [TIMESTAMP UTC]
Root cause identified. Remediation in progress. ETA: [time].

[RESOLVED] — [TIMESTAMP UTC]
Incident resolved. All systems operational.
Root cause: [brief]. Duration: [X hours Y minutes].
Full post-incident report will be published within 72 hours.
```

### 12.4 Communication Rules

- **Never speculate** about root cause in external communications
- **Never share** technical details of exploits before patch is deployed
- **Never promise** specific resolution times — use "investigating" and "ETA"
- **Always** coordinate external messaging through Communications Lead
- **Always** have Legal Counsel review any SEC/FinCEN notification before sending

---

## 13. Post-Incident Review

### 13.1 Timeline

| Milestone | Deadline |
|---|---|
| Post-incident review meeting | 72 hours after resolution |
| Draft post-mortem document | 5 business days |
| Action items assigned | 5 business days |
| Action items tracked in Asana | 5 business days |
| Public disclosure (if warranted) | 30 calendar days |

### 13.2 Post-Mortem Template

```markdown
# Post-Incident Report — [INCIDENT-ID]

## Summary
- **Severity:** P0 / P1 / P2
- **Duration:** [start] to [resolution] ([X hours Y minutes])
- **Impact:** [mints affected, trades halted, users impacted]
- **Root cause:** [1-2 sentence summary]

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
- [e.g., "Automated fail-safe halted transfers within 1 slot"]
- [e.g., "Empire notified within 10 minutes"]

## What Went Wrong
- [e.g., "On-call engineer took 20 min to acknowledge (SLA: 15 min)"]
- [e.g., "Runbook for this scenario did not exist"]

## Action Items
| # | Action | Owner | Priority | Deadline |
|---|---|---|---|---|
| 1 | [specific remediation] | [name] | P0 | [date] |
| 2 | [monitoring improvement] | [name] | P1 | [date] |
| 3 | [runbook update] | [name] | P2 | [date] |

## Regulatory Implications
- SAR filing required? [Yes/No — Legal Counsel determination]
- SEC notification required? [Yes/No — Legal Counsel determination]
- Empire notification completed? [Yes/No — with timestamp]

## Lessons Learned
[Key takeaways for the team]
```

### 13.3 Blameless Culture

Post-incident reviews focus on systems and processes — not individuals. The goal is to understand what happened, why it happened, and how to prevent recurrence. If human error contributed, the question is "why did the system allow this error to propagate?" — not "who made the mistake?"

---

## 14. Escalation Contact Sheet

| Role | Primary | Secondary | Contact Method |
|---|---|---|---|
| **Incident Commander** | CTO (Frank Yglesias) | CEO (Berj Abajian) | PagerDuty → Phone → Signal |
| **Technical Lead** | On-call engineer | Senior engineer (backup) | PagerDuty → Slack |
| **Compliance Lead** | Legal Counsel | CTO (interim) | Phone → Email |
| **Empire Liaison** | COO (Patrick Mokros) | VP Issuer Services | Phone → Email |
| **Communications** | VP Issuer Services (John Morgan) | CTO | Slack → Email |
| **DevOps** | DevOps lead | On-call engineer | PagerDuty → Slack |
| **Helius Support** | Helius dedicated support channel | Helius escalation email | Slack → Email |

### PagerDuty Services

| Service | Escalation Policy | On-Call Rotation |
|---|---|---|
| `otcm-custody-oracle` | `otcm-critical` (P0) | 24/7 weekly rotation |
| `otcm-cedex-api` | `otcm-high` (P1) | 24/7 weekly rotation |
| `otcm-oracle-services` | `otcm-medium` (P2) | Business hours + on-call |
| `otcm-infrastructure` | `otcm-medium` (P2) | Business hours + on-call |

---

## 15. Tabletop Exercise Schedule

Quarterly tabletop exercises ensure the team can execute runbooks under pressure.

| Quarter | Scenario | Participants | Objective |
|---|---|---|---|
| **Q3 2026** | Custody discrepancy (Runbook 5) | Full team | Validate detection → containment → Empire coordination → resolution |
| **Q4 2026** | Smart contract exploit (Runbook 6) | IC + engineers + Legal | Validate Control 42 activation → emergency upgrade → Certora re-verify |
| **Q1 2027** | Multi-sig key compromise (Runbook 11) | IC + multi-sig holders | Validate key rotation → pending upgrade cancellation → monitoring |
| **Q2 2027** | Full oracle cascade failure | Full team | Validate fail-safe cascade → communication protocol → recovery sequence |

### Exercise Format

```
1. Scenario briefing (10 min) — facilitator presents incident scenario
2. Response execution (45 min) — team follows runbook in real-time
3. Debrief (30 min) — what worked, what didn't, action items
4. Runbook updates (within 5 business days)
```

---

## Related Documentation

- [Security Model](Security-Model) — Threat model, key management, bug bounty
- [Oracle Integration Guide](Oracle-Integration-Guide) — Oracle fail-safe design and chaos testing
- [Network Configuration](Network-Configuration) — RPC endpoints, multi-sig addresses, monitoring
- [Compliance Integration Guide](Compliance-Integration-Guide) — SAR filing obligations, regulatory notifications

---

*OTCM Protocol Incident Response Playbook · V8.0 · March 2026*
*Classification: INTERNAL — Authorized personnel only*
