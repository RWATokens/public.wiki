# Canary Trading

**All 42 controls positive/negative tested on mainnet**

| Field | Value |
|-------|-------|
| Issue type | Task |
| Phase | Genesis |
| Track | Technical |
| Urgency | Blocker |
| Status | Backlog |
| Layer | L2 — Security Enforcement, L5 — CEDEX |
| Gate | G3 |
| Start date | 2026-08-30 |
| End date | 2026-08-30 |

---

## Description

Internal accounts only — execute all 42 Transfer Hook controls with positive test cases (should succeed) and negative test cases (should fail with specific error codes 6001–6042). Verify 5% fee routing, confirm 0.44% Global Pool lock, test circuit breakers. Day 1, 10:30–18:00 UTC. Gate G3 — must pass before public testnet (G4).

---

## Labels

| Label | Hex | Category |
|-------|-----|----------|
| `phase:genesis` | `#0E1829` | Phase |
| `track:technical` | `#0C447C` | Track |
| `urgency:blocker` | `#A32D2D` | Urgency |
| `layer:L2` | `#A32D2D` | Layer |
| `layer:L5` | `#185FA5` | Layer |
| `gate:G3` | `#5F5E5A` | Gate |

---

## Day 1 timeline (August 30, 2026)

| Time (UTC) | Gate | Activity |
|------------|------|----------|
| 09:00 | G1 | Contract deployment — CEDEX, Global Pool, Transfer Hook, Issuer Gateway |
| 10:00 | G2 | Protocol initialize — CEDEX config, LP burn, all 42 controls active |
| **10:30** | **G3** | **Canary trading begins — THIS ITEM** |
| 15:00 | G4 | Public testnet — 500–1,000 whitelisted testers |
| 18:00 | — | Load testing begins |

---

## Test matrix — 42 controls

Every control gets two test cases: one positive (should succeed, `TransferValidated` event emitted) and one negative (should fail with specific error code 6001–6042). Minimum 84 test cases total.

### Control groups

| Group | Controls | Positive test | Negative test |
|-------|----------|---------------|---------------|
| Custody verification | 1–4 | Fresh Empire attestation, matching supply | Stale oracle, supply mismatch |
| Investor compliance | 5–10 | Two Empire-verified, accredited wallets | Unverified wallet, OFAC-flagged, expired accreditation |
| Transfer restrictions | 11–18 | Within 4.99% limit, within daily volume | Exceeds 4.99%, exceeds daily volume, excessive price impact |
| Governance validation | 19–23 | Parameters within governance bounds | Active timelock, parameter outside bounds |
| Holding period | 24 | Tokens past Rule 144 (6-month) | Tokens within holding period → Error 6024 |
| Market integrity | 25–35 | Normal trade, no anomalies | Circuit breaker trigger, wash trading |
| Audit and emergency | 36–42 | No regulatory freeze active | Control 42 regulatory freeze active |

### Fee verification

| Check | Expected result |
|-------|-----------------|
| 5% total fee collected on test trade | Exact — verified on-chain |
| 2.00% routes to issuer treasury | Correct ATA receives funds |
| 1.50% routes to staking pool | Correct ATA receives funds |
| 1.06% routes to protocol operations | Correct ATA receives funds |
| 0.44% routes to Global Pool | Permanently locked — verified on-chain |
| Fee calculated on pre-discount amount | Staking tier does not reduce Global Pool allocation |

### Oracle verification

| Check | Expected result |
|-------|-----------------|
| Empire Ed25519 custody attestation | 1:1 ratio confirmed, signature valid, slot within freshness threshold |
| OFAC/SDN screening | Known-clean wallet passes, test-flagged wallet rejected |
| AML risk tier | Low-risk wallet passes, High-risk test wallet rejected |
| TWAP price feed | Pyth Network feed accurate, within outlier rejection bounds |

### Circuit breaker tests

| Test | Trigger condition | Expected behavior |
|------|-------------------|-------------------|
| Per-token breaker | >200% of 24h average volume on single mint within 1 hour | Trading halts for that mint, Error 6035 |
| Global breaker | >500% platform-wide 24h average within 30 minutes | All trading halts, Error 6036 |
| Recovery | Cooldown period elapses, no further anomalies | Trading resumes automatically |

---

## Pass/fail criteria

### G3 passes when:

- [ ] All 42 positive test cases pass (one per control)
- [ ] All 42 negative test cases fail with correct error codes (one per control)
- [ ] Fee routing verified — all five recipients receive correct amounts
- [ ] 0.44% Global Pool lock verified on-chain
- [ ] Empire custody oracle live and attesting at ~400ms
- [ ] OFAC/SDN oracle rejecting test-flagged wallets
- [ ] Circuit breakers triggering and recovering correctly
- [ ] All test transactions recorded in audit log
- [ ] CTO sign-off: G3 green

### G3 fails when:

Any control returns wrong result (false positive or false negative), any fee routes to wrong ATA or wrong amount, any oracle returns stale or incorrect data, circuit breaker fails to trigger or recover, or any error code does not match its expected control.

**G3 failure halts the gate chain.** No exceptions. G4 (public testnet) cannot begin until G3 is green. Escalation to CTO for root cause analysis, fix, and re-test.

---

## Dependencies

| Relationship | Item | Why |
|-------------|------|-----|
| Blocked by | #4 CEDEX Core v1.0 (G1) | Programs must be deployed and initialized |
| Blocked by | #21 Dual security audits (G1) | Audited bytecode required — can't canary test unaudited code |
| Blocked by | #22 Certora verification (G1) | Verified programs only |
| Blocked by | #25 Infrastructure deployment (G1) | RPC, oracle relays, monitoring must be live |
| Blocks | #7 Public testnet (G4) | Can't expose testers until internal validation passes |
| Blocks | #8 Public mainnet (G6) | G3 must be green for gate chain to proceed |

---

## Timeline

```
June 30          ← Code freeze — programs locked for audit
July 1           ← Day −60: Audits begin
August 30 09:00  ← G1: Contract deployment
August 30 10:00  ← G2: Protocol initialize
August 30 10:30  ← G3: Canary trading (THIS ITEM) — 84 test cases
August 30 15:00  ← G4: Public testnet begins (requires G3 green)
September 1      ← G6: Public mainnet
```

---

## Comment

> **@frankyglesias** — April 4, 2026
>
> Not yet started. Single-day execution on August 30 (Day 1), 10:30–18:00 UTC. This is the moment of truth — first real transactions on mainnet with audited, formally verified programs.
>
> 84 test cases minimum (42 positive + 42 negative). Every Transfer Hook control must produce the correct result in both directions. No margin for error.
>
> If G3 fails, we halt and fix before a single external user touches the system. Financial infrastructure requires zero-defect launch procedures.

---

*OTCM Protocol — Platform Roadmap — Genesis Phase — Item Card*
