# Public Mainnet Launch

**CEDEX opens, Issuer Gateway live, SAR automation active**

| Field | Value |
|-------|-------|
| Issue type | Milestone |
| Phase | Genesis |
| Track | Technical |
| Urgency | Blocker |
| Status | Backlog |
| Layer | L1–L9 (full stack) |
| Gate | G6 |
| Start date | 2026-09-01 |
| End date | 2026-09-01 |

---

## Description

Day 3 — September 1, 2026. Final Go/No-Go review at 08:00 UTC. All gates G1–G5 must be green. CEDEX opens to all Empire-verified investors. Issuer Gateway begins accepting ST22 applications from any qualified OTC Microcap company. Full compliance monitoring with SAR automation activates. No launch date is sacrosanct — security and compliance integrity take precedence over schedule.

---

## Labels

| Label | Hex | Category |
|-------|-----|----------|
| `phase:genesis` | `#0E1829` | Phase |
| `track:technical` | `#0C447C` | Track |
| `urgency:blocker` | `#A32D2D` | Urgency |
| `layer:L2` | `#A32D2D` | Layer |
| `layer:L5` | `#185FA5` | Layer |
| `layer:sdk-api` | `#185FA5` | Layer |
| `gate:G6` | `#5F5E5A` | Gate |

---

## Day 3 timeline (September 1, 2026)

| Time (UTC) | Activity | Owner |
|------------|----------|-------|
| 08:00 | **G5 Go/No-Go review** — all G1–G4 green, dual audits published, Certora proofs verified, infrastructure metrics within SLA, no open P0 incidents | CTO + Legal Counsel |
| 08:30 | Go/No-Go decision announced to team | CTO |
| 09:00 | **G6 activates** — CEDEX frontend unrestricted, API rate limits set to production tiers, Issuer Gateway application form opens | CTO |
| 09:00 | Empire Stock Transfer investor onboarding opens to public — KYC/KYB for any accredited investor (Reg D) or non-US investor (Reg S) | COO (Patrick Mokros) |
| 09:00 | SAR automation activates — Chainalysis KYT + TRM Labs AML monitoring in production mode, automated suspicious activity flagging | Compliance |
| 09:00 | OFAC/SDN screening in production — three-layer matching (exact, fuzzy, alias) on every transfer | Compliance |
| 09:15 | First public ST22 trade confirmed on-chain — `SwapExecuted` event verified | CTO |
| 10:00 | Monitoring status check — TPS, latency, oracle freshness, error rates | CTO |
| 12:00 | Midday status check — first 3 hours of production traffic analyzed | CTO |
| 18:00 | End of Day 3 — 9 hours of production operation, first incident report (even if zero incidents) | CTO |

---

## G5 Go/No-Go checklist

The Go/No-Go review at 08:00 UTC requires every item below to be confirmed. A single "No" blocks G6.

### Gate chain

- [ ] G1 — Contract deployment: all five programs deployed, bytecode hashes match audited versions
- [ ] G2 — Protocol initialize: CEDEX configured, Global Pool LP burned, all 42 controls active
- [ ] G3 — Canary trading: 84 test cases passed (42 positive + 42 negative), fee routing verified
- [ ] G4 — Public testnet: 600 TPS sustained, circuit breakers validated, zero security incidents, 99.9%+ uptime

### Security

- [ ] Quantstamp audit report: all Critical and High findings remediated
- [ ] Halborn audit report: all Critical and High findings remediated
- [ ] Certora formal verification: all invariant proofs pass, no open counterexamples
- [ ] Audit reports published publicly
- [ ] Bug bounty scope and rules published (activation Q4 2026, but scope defined at launch)

### Regulatory

- [ ] No-action letter V7 resolved — both positions confirmed (EST custody + CEDEX non-exchange/non-ATS)
- [ ] Form D filed with SEC
- [ ] Blue sky notices filed in applicable states
- [ ] FinCEN BSA compliance verified, 314(b) enrolled
- [ ] OFAC/SDN screening operational — three-layer matching tested

### Infrastructure

- [ ] Helius RPC: 500 req/sec sustained, 100 sendTx/sec, 3 regions operational
- [ ] Jito Block Engine: priority fee estimation and MEV protection active
- [ ] PostgreSQL cluster: primary + 2 replicas, 10K TPS, AES-256 encryption at rest
- [ ] API gateway: load balanced, rate limited, DDoS protected, TLS 1.3
- [ ] Monitoring: Prometheus + Grafana dashboards live, PagerDuty on-call verified
- [ ] Disaster recovery: cross-region backup tested, 15-min RPO, 1-hour RTO verified

### Operations

- [ ] 24/7 on-call rotation confirmed for first 30 days
- [ ] Incident response playbook reviewed by all on-call engineers
- [ ] Communication templates prepared (status page, social media, issuer notification)
- [ ] Empire Stock Transfer custody agreement templates finalized for first 10 issuers
- [ ] Issuer Gateway application form tested end-to-end

---

## What activates at G6

| System | Pre-G6 state | Post-G6 state |
|--------|-------------|---------------|
| CEDEX frontend | Restricted to whitelisted testers (G4) | Open to all Empire-verified investors |
| CEDEX API | Test rate limits | Production rate limits (Standard/Verified/Institutional) |
| Issuer Gateway | Closed — test issuers only | Open — any qualified OTC Microcap company can apply |
| Empire onboarding | Pre-verified test wallets only | Public KYC/KYB for any accredited (Reg D) or non-US (Reg S) investor |
| SAR automation | Test mode — no real filings | Production — automated suspicious activity flagging and filing |
| OFAC/SDN screening | Test wallets with synthetic flags | Production — real SDN list, real screening on every transfer |
| Oracle relay | Production (active since G2) | Production — no change |
| Monitoring | Production (active since G1) | Production — 24/7 on-call rotation active |

---

## Post-launch stabilization (Weeks 2–4)

| Week | Activities | Success metrics |
|------|-----------|-----------------|
| Week 2 | Transaction volume monitoring, Transfer Hook alert review, compliance alert triage, infrastructure tuning | 99.9%+ uptime, <1s API latency, 0 security incidents |
| Week 3 | Onboard 10–25 ST22 issuers via Issuer Gateway, process 500–1,000 Empire KYC/KYB verifications, first ST22 offerings live | 10+ issuers active, 500+ verified investors onboarded |
| Week 4 | Analyze transaction patterns, optimize Solana CU usage, identify scaling bottlenecks, prepare for Growth phase | Scaling plan finalized, bottlenecks documented, Growth phase kickoff ready |

### Genesis exit criteria (confirmed at end of Week 4)

- [ ] 10+ issuers active on CEDEX
- [ ] 500+ Empire-verified investors onboarded
- [ ] 99.9%+ uptime sustained through Week 4
- [ ] Zero security incidents requiring emergency response
- [ ] Scaling plan and bottleneck documentation delivered
- [ ] CTO + Legal Counsel sign-off: Genesis phase complete, Growth phase authorized

---

## Dependencies

| Relationship | Item | Why |
|-------------|------|-----|
| Blocked by | #7 Public testnet (G4) | G5 Go/No-Go requires G4 green |
| Blocked by | #5 CEDEX API v1.0.0 | Investors trade through the API |
| Blocked by | #9 SDK v1.0.x release | Integrators connect through the SDK |
| Blocked by | #13 No-action letter V7 | Regulatory clearance required before public launch |
| Blocked by | #14 Form D filing | Federal offering exemption must be filed |
| Blocked by | #15 FinCEN coordination | BSA compliance verified, SAR automation ready |
| Blocked by | #19 First 10 ST22 listings | Issuers must be ready to list at G6 |
| Blocked by | #21 Dual security audits | Audit reports published before public launch |
| Blocked by | #22 Certora formal verification | Proofs verified before public launch |
| Blocked by | #24 Ledger Enterprise | HSM-backed key management operational |
| Blocked by | #25 Infrastructure deployment | Full stack operational |
| Triggers | Growth phase | Genesis exit criteria met at Week 4 → Growth phase items activate |

---

## Critical path convergence

```
TECHNICAL CHAIN:
#4 Core v1.0 (June 30) ──► #21 Audits + #22 Certora (July 1–Aug 29)
                              │
#25 Infrastructure ───────────┤
                              │
                              ▼
                         G1 (Aug 30 09:00)
                              │
                         G2 (Aug 30 10:00)
                              │
                         #6 G3 Canary (Aug 30 10:30)
                              │
                         #7 G4 Testnet (Aug 30 15:00)
                              │
                         G5 Go/No-Go (Sep 1 08:00)
                              │
REGULATORY CHAIN:             │
#13 No-action letter ──► #14 Form D ──► #15 FinCEN ───┤
                                                       │
BUSINESS CHAIN:                                        │
#19 First 10 issuers ─────────────────────────────────┤
                                                       │
                                                       ▼
                                              G6 PUBLIC MAINNET
                                              (Sep 1 09:00)
                                                       │
                                              Week 2–4 stabilization
                                                       │
                                              Genesis exit (Sep 28)
                                                       │
                                              Growth phase activates
```

Three parallel chains must converge at G6. The technical chain runs through the G1–G5 gate sequence. The regulatory chain runs through the no-action letter → Form D → FinCEN. The business chain runs through issuer preparation. All three must be green at 08:00 UTC September 1 for the Go/No-Go to pass.

---

## Timeline

```
April 7          ← CEDEX Core v1.0 development starts
June 30          ← Code freeze — final bytecode to auditors
July 1           ← Day −60: Audits begin
July 30          ← Day −30: Tester recruitment, FinCEN verification target
August 16        ← Day −14: Form D filed, Empire integration testing complete
August 23        ← Day −7: Tester guide published, issuer state filings confirmed
August 30        ← Day 1: G1→G2→G3→G4 gate sequence
August 31        ← Day 2: G4 continues, sustained monitoring
September 1      ← Day 3: G5 Go/No-Go (08:00) → G6 Public mainnet (09:00)
September 7      ← Week 2: Volume monitoring, infrastructure tuning
September 14     ← Week 3: 10–25 issuers, 500–1,000 verifications
September 21     ← Week 4: Scaling plan, bottleneck analysis
September 28     ← Genesis exit: CTO + Legal Counsel sign-off → Growth activates
```

---

## Comment

> **@frankyglesias** — April 4, 2026
>
> Not yet started. This is the terminal Genesis item — every other item in the phase feeds into this one. The Go/No-Go checklist has 25 items across four categories (gate chain, security, regulatory, infrastructure). A single "No" blocks launch.
>
> Three independent chains must converge: technical (G1–G5), regulatory (no-action letter → Form D → FinCEN), and business (first 10 issuers ready). The regulatory chain is the highest-risk path — the no-action letter (#13) is currently Blocked on the SEC Crypto Task Force. If that doesn't clear, September 1 doesn't happen regardless of how green the technical chain is.
>
> Post-launch Weeks 2–4 are not optional wind-down. They are the Genesis exit validation period. The Growth phase cannot activate until 10+ issuers are live, 500+ investors are onboarded, and 99.9%+ uptime is sustained for 4 consecutive weeks. That puts the earliest Growth activation at September 28.

---

*OTCM Protocol — Platform Roadmap — Genesis Phase — Item Card*
