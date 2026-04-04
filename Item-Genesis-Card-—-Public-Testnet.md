# Public Testnet

**500–1,000 whitelisted testers, stress test, circuit breaker validation**

| Field | Value |
|-------|-------|
| Issue type | Task |
| Phase | Genesis |
| Track | Technical |
| Urgency | Blocker |
| Status | Backlog |
| Layer | L2 — Security Enforcement, L5 — CEDEX, SDK/API |
| Gate | G4 |
| Start date | 2026-08-30 |
| End date | 2026-08-31 |

---

## Description

500–1,000 whitelisted testers on live mainnet programs. Simulated volume stress test targeting 600 TPS sustained. Circuit breaker trigger test under adversarial conditions. API gateway load test at 500 req/sec. RPC capacity verification. Day 1, 15:00 UTC through Day 2. Gate G4 — must pass before Go/No-Go (G5).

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
| `gate:G4` | `#5F5E5A` | Gate |

---

## Day 1–2 timeline

| Date | Time (UTC) | Gate | Activity |
|------|------------|------|----------|
| August 30 | 09:00 | G1 | Contract deployment |
| August 30 | 10:00 | G2 | Protocol initialize |
| August 30 | 10:30 | G3 | Canary trading (internal) |
| **August 30** | **15:00** | **G4** | **Public testnet begins — THIS ITEM** |
| August 30 | 18:00 | — | Load testing begins |
| August 30 | 23:59 | — | Day 1 complete, monitoring handoff |
| August 31 | 00:00–23:59 | G4 | Sustained load, expanded tester pool, adversarial testing |
| September 1 | 08:00 | G5 | Go/No-Go review (requires G4 green) |
| September 1 | 09:00 | G6 | Public mainnet launch |

---

## Tester recruitment and preparation

| Requirement | Specification |
|-------------|---------------|
| Tester count | 500–1,000 whitelisted wallets |
| Tester source | Empire-verified investors from beta program, institutional partners, developer community |
| Onboarding | Empire KYC/KYB completed before Day 1 — wallets pre-registered in Master Securityholder File |
| Tester guide | Published 7 days before Day 1 — endpoints, SDK version, expected behavior, error reporting process |
| Communication channel | Dedicated channel for tester feedback and incident reports during G4 window |
| Test tokens | ST22 test tokens minted on mainnet from test issuer accounts — real programs, synthetic issuers |

---

## Load test targets

| Metric | Target | Failure threshold |
|--------|--------|-------------------|
| Sustained TPS | 600 compliance-verified transactions per second | <400 TPS sustained for >5 minutes |
| API latency (p50) | <200ms | >500ms sustained |
| API latency (p99) | <1s | >2s sustained |
| WebSocket delivery | <100ms from on-chain event to client | >500ms sustained |
| RPC throughput | 500 req/sec (Helius capacity) | Throttling errors (429) >1% of requests |
| Oracle freshness | Empire attestation <2 slots stale | >5 slots stale |
| Uptime | 99.9% through G4 window | Any unplanned downtime |
| Security incidents | 0 | Any security incident |

---

## Test scenarios executed by testers

| Scenario | What it tests | Success criteria |
|----------|--------------|-----------------|
| Buy ST22 token on CEDEX | Full swap path: auth → estimate → order → AMM → Transfer Hook (42 controls) → settlement | Order fills, tokens in wallet, fees routed correctly |
| Sell ST22 token on CEDEX | Reverse swap path with holding period check (Control 24) | Tokens past holding period sell successfully, tokens within period rejected with Error 6024 |
| Portfolio query | `GET /v1/portfolio` returns balances, holding periods, unlock dates | Correct data within 1 block of actual on-chain state |
| Order history | `GET /v1/orders/history` returns fills with timestamps and fees | All executed trades appear with correct fee breakdown |
| WebSocket subscription | Subscribe to `orderbook`, `trades`, `custody` channels | Real-time updates within <100ms of on-chain events |
| Pre-flight estimate | `POST /v1/estimate` before large order | Returns expected output, price impact, and compliance check result |
| Wallet concentration test | Attempt purchase that would exceed 4.99% of supply | Rejected with Error 6020 (WalletLimitExceeded) |
| Circuit breaker trigger | Coordinated volume spike from multiple testers | Circuit breaker fires, trading halts, Error 6035/6036 returned, recovery after cooldown |

---

## Stress test methodology

| Phase | Duration | Load profile |
|-------|----------|-------------|
| Ramp-up | 30 minutes | 100 → 600 TPS linear increase |
| Sustained | 2 hours | 600 TPS constant — every transaction through all 42 controls |
| Spike | 15 minutes | 900 TPS burst — 50% above target to test headroom |
| Recovery | 30 minutes | Return to 600 TPS — verify no degradation after spike |
| Adversarial | 1 hour | Mixed load: valid + deliberately invalid transactions (wrong KYC, OFAC-flagged, over wallet limit) — verify error handling under load |

---

## Circuit breaker adversarial testing

| Test | Trigger condition | Expected behavior |
|------|-------------------|-------------------|
| Per-token breaker | >200% of 24h average volume on single ST22 mint within 1 hour | Trading halts for that mint, other mints unaffected, Error 6035 |
| Global breaker | >500% of platform-wide 24h average volume within 30 minutes | All trading halts, Error 6036, monitoring alerts fire |
| Breaker recovery | Cooldown period elapses with no further anomalies | Trading resumes automatically, no manual intervention required |
| Breaker + oracle stale | Circuit breaker active AND oracle attestation goes stale simultaneously | Both controls enforce independently — neither masks the other |

---

## Monitoring during G4

| System | What to watch | Alert threshold |
|--------|--------------|-----------------|
| Prometheus + Grafana | TPS, latency percentiles, error rates, CU usage per swap | Dashboard live on CTO screen for full G4 window |
| PagerDuty | P0/P1 alerts | <1 minute incident detection, 24/7 on-call active |
| Transfer Hook event log | `TransferValidated` and error events per control | Any unexpected error code distribution |
| Oracle relay | Attestation freshness per oracle (custody, OFAC, AML, TWAP) | Staleness beyond configured thresholds |
| API gateway | Request rates per endpoint, rate limit hits, 4xx/5xx error rates | 429 errors >1%, any 5xx errors |
| Database | Query latency, connection pool utilization, replication lag | Replication lag >100ms, connection pool >80% |

---

## Pass/fail criteria

### G4 passes when:

- [ ] 500+ unique wallets successfully completed at least one buy and one sell transaction
- [ ] 600 TPS sustained for 2+ hours with <1s p99 API latency
- [ ] 900 TPS spike handled without unplanned downtime
- [ ] Circuit breakers triggered correctly on all adversarial tests and recovered without manual intervention
- [ ] Zero security incidents
- [ ] Zero data inconsistencies between on-chain state and API responses
- [ ] All Transfer Hook controls enforced correctly under load — no false positives, no false negatives
- [ ] Oracle freshness maintained throughout — no stale attestation windows
- [ ] WebSocket delivery <100ms sustained
- [ ] 99.9%+ uptime through the full G4 window

### G4 fails when:

Sustained TPS drops below 400 for >5 minutes, any unplanned downtime, any security incident, circuit breaker fails to trigger or recover, Transfer Hook control produces wrong result under load (a result that differed from G3 canary under identical conditions), API returns data inconsistent with on-chain state, or oracle staleness exceeds threshold with no circuit breaker response.

**G4 failure halts the gate chain.** G5 Go/No-Go cannot proceed. Escalation to CTO for root cause analysis. Depending on severity: fix and re-test within Day 2 window, or delay September 1 mainnet.

---

## Dependencies

| Relationship | Item | Why |
|-------------|------|-----|
| Blocked by | #6 Canary trading (G3) | G3 must be green — can't expose testers to untested controls |
| Blocked by | #5 CEDEX API v1.0.0 | Testers interact through the API |
| Blocked by | #9 SDK v1.0.x release | Testers use the SDK |
| Blocked by | #25 Infrastructure deployment | Full monitoring stack must be live to observe G4 |
| Blocks | #8 Public mainnet (G6) | G5 Go/No-Go at 08:00 UTC September 1 requires G4 green |

---

## Timeline

```
July 1           ← Day −60: Audits begin
July 30          ← Day −30: Tester recruitment begins, Empire KYC/KYB must complete before Day 1
August 23        ← Day −7: Tester guide published and distributed
August 30 09:00  ← G1: Contract deployment
August 30 10:00  ← G2: Protocol initialize
August 30 10:30  ← G3: Canary trading (84 test cases)
August 30 15:00  ← G4: Public testnet begins (THIS ITEM)
August 31 23:59  ← G4 window closes
September 1 08:00 ← G5: Go/No-Go review (requires G4 green)
September 1 09:00 ← G6: Public mainnet
```

---

## Comment

> **@frankyglesias** — April 4, 2026
>
> Not yet started. This is the last validation gate before the Go/No-Go decision at 08:00 UTC September 1. G3 proves the controls work. G4 proves the full stack holds under load from real external users. 600 TPS sustained for 2 hours, 900 TPS spike, adversarial circuit breaker testing.
>
> If anything fails here, we know before a single public investor touches the system.
>
> Tester recruitment from beta program participants should begin 30 days before Day 1 — Empire KYC/KYB must be completed before they can interact with mainnet programs. That puts the recruitment kickoff at July 30.

---

*OTCM Protocol — Platform Roadmap — Genesis Phase — Item Card*
