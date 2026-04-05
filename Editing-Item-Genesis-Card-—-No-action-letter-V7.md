# No-Action Letter — Consolidated V7

**Two positions: Empire qualified custodian + CEDEX non-exchange/non-ATS**

| Field | Value |
|-------|-------|
| Issue type | Milestone |
| Phase | Genesis |
| Track | Regulatory |
| Urgency | Blocker |
| Status | Blocked |
| Layer | None |
| Gate | None |
| Start date | 2026-01-03 |
| End date | — (blocked on external dependency) |
| External dependency | SEC Crypto Task Force |

---

## Description

`GROO_CEDEX_EST_Consolidated_NoAction_V7` — a consolidated no-action letter requesting SEC staff confirmation on exactly two positions: (1) Empire Stock Transfer operating as a qualified custodian for Digital Securities held in Common Class B share custody, and (2) CEDEX operating as a compliant secondary trading venue that does not require registration as a national securities exchange or Alternative Trading System (ATS). Technical appendices and executive brief submitted per 48–72 hour pre-meeting protocol. Currently blocked pending SEC Crypto Task Force follow-through after the March 30, 2026 meeting.

---

## Labels

| Label | Hex | Category |
|-------|-----|----------|
| `phase:genesis` | `#0E1829` | Phase |
| `track:regulatory` | `#0E7B54` | Track |
| `urgency:blocker` | `#A32D2D` | Urgency |
| `status:blocked` | `#BA7517` | Status |

No layer label — regulatory submission, not an architectural component. No gate label — this runs on the regulatory parallel path that must converge with the technical gate chain at G6. `status:blocked` label applied because this item is waiting on an external party (SEC Crypto Task Force) and needs to be visible in repo-level issue searches.

---

## Two positions — exactly two

The no-action letter contains exactly two positions. Not three, not five. Two.

### Position 1: Empire Stock Transfer as qualified custodian

| Element | Detail |
|---------|--------|
| Entity | Empire Stock Transfer, Inc. |
| Registration | SEC §17A-registered transfer agent since 2006 |
| Custodial role | Qualified custodian for Digital Securities — holds Common Class B shares in irrevocable custody on behalf of ST22 token holders |
| Record maintenance | Maintains Master Securityholder File per Rules 17Ad-2 through 17Ad-13 |
| On-chain synchronization | Ed25519-signed custody attestation published to Solana every ~400ms confirming 1:1 ratio between Common B shares held and ST22 tokens outstanding |
| Investor onboarding | Sole investor onboarding authority — KYC (individuals), KYB (entities), AML (Chainalysis KYT + TRM Labs), OFAC/SDN screening, wallet verification |
| Conflict disclosure | Patrick Mokros serves as COO of OTCM Protocol and President of Empire Stock Transfer — dual role disclosed as conflict of interest |
| Regulatory basis | Category 1 Model B architecture per Joint Staff Statement (January 28, 2026), confirmed under Release No. 33-11412 (March 17, 2026) |
| Request | Staff confirmation that Empire's custody architecture satisfies qualified custodian requirements for Digital Securities under existing SEC rules |

### Position 2: CEDEX as non-exchange/non-ATS

| Element | Detail |
|---------|--------|
| Entity | CEDEX (Compliant Exchange for Digital Securities) at cedex.market |
| Architecture | Custom AMM (CPMM, x × y = k) with Solana settlement — not a traditional order-matching exchange |
| Trading model | Investors swap against the Global Unified CEDEX Liquidity Pool, not against other investors' resting orders |
| Compliance enforcement | 42 Transfer Hook controls execute on every swap — compliance is the execution path, not a pre-trade check |
| Access restriction | Empire-verified investors only — KYC/KYB/AML/OFAC/accreditation required before any trade |
| No admin override | No `forceTransfer()`, no admin bypass — all transfers subject to all 42 controls without exception |
| Regulatory basis | CPMM pool-based trading does not constitute "exchange" activity under Exchange Act Section 3(a)(1) because investors do not trade with each other — they trade with a protocol-owned pool |
| Request | Staff confirmation that CEDEX does not require registration as a national securities exchange under Section 6 of the Exchange Act or as an ATS under Regulation ATS |

---

## Submission history

| Date | Event | Document |
|------|-------|----------|
| January 3, 2026 | Roadmap Submission to Chairman Atkins | Initial SEC engagement — only prior submission to cite |
| March 17, 2026 | Release No. 33-11412 published | Governing classification authority for both positions |
| March 28, 2026 | Pre-meeting materials delivered | Technical appendices + executive brief per 48–72 hour protocol |
| March 30, 2026 | SEC Crypto Task Force meeting | In-person meeting — Common Class B directive issued, no-action positions discussed |
| March 30, 2026 | Common Class B directive received | Backing instrument updated per Task Force direction — no-action letter V7 incorporates Common B |
| March 31, 2026 | Board Resolution No. 2026-BR-003 | Special meeting — majority vote (Berj, Patrick, Frank); JDT Legal released as SEC counsel of record pending no-action resolution |
| April 4, 2026 | Current status | **Blocked** — awaiting SEC Crypto Task Force follow-through on both positions |

---

## Why this blocks G6

The no-action letter sits on the **regulatory parallel path** that must converge with the technical gate chain at G6 (public mainnet launch, September 1, 2026).

```
TECHNICAL CHAIN:
Core v1.0 → Audits → G1 → G2 → G3 → G4 → G5 → G6 ──┐
                                                        │
REGULATORY CHAIN:                                       ├── Both must be green
No-action letter → Form D → FinCEN ────────────────────┘
```

Without Position 1 confirmed, Empire cannot operate as qualified custodian in production — every ST22 token's legal backing is in question. Without Position 2 confirmed, CEDEX cannot open for secondary trading — every trade is potentially an unregistered exchange transaction. The platform can deploy (G1–G5) but cannot open to the public (G6) until both positions are resolved.

---

## What "resolved" means

The no-action letter can resolve in three ways:

| Resolution | Outcome | Impact on OTCM |
|------------|---------|----------------|
| **Staff no-action letter issued** | SEC staff confirms it will not recommend enforcement action on either position | Best outcome — proceed to G6 with regulatory clarity |
| **Staff declines to issue no-action letter** | SEC staff responds but does not grant the requested positions | Requires Legal Counsel analysis — may need to restructure Empire's role or CEDEX's trading model before G6 |
| **No response within reasonable timeframe** | SEC staff does not respond | Requires Legal Counsel risk assessment — may proceed under counsel's legal opinion without staff confirmation, accepting regulatory risk |

A no-action letter is not a rule, not a regulation, and not binding on the Commission. It is a staff-level indication that the SEC will not recommend enforcement action based on the facts presented. It provides practical comfort for institutional partners and investors, not legal immunity.

---

## Acceptance criteria

- [ ] SEC Crypto Task Force responds to the consolidated no-action request
- [ ] Position 1 (Empire qualified custodian) — staff confirmation received or Legal Counsel risk assessment completed
- [ ] Position 2 (CEDEX non-exchange/non-ATS) — staff confirmation received or Legal Counsel risk assessment completed
- [ ] Legal Counsel provides written opinion on launch authorization based on resolution outcome
- [ ] Form D filing (#14) unblocked by resolution
- [ ] Public mainnet launch (#8, G6) unblocked by resolution
- [ ] Resolution documented in regulatory file and referenced in issuer disclosure materials

---

## Dependencies

| Relationship | Item | Why |
|-------------|------|-----|
| Depends on | #10 SEC Release No. 33-11412 | No-action letter cites 33-11412 as governing classification authority |
| Depends on | #11 Joint Staff Statement | No-action letter cites Category 1 Model B for Empire custodian position |
| Depends on | #12 Common Class B migration | No-action letter V7 references Common B as backing instrument (updated from Series M) |
| Blocks | #14 Form D filing | Cannot file Form D until regulatory classification is confirmed operational |
| Blocks | #8 Public mainnet launch (G6) | Both positions must resolve before public launch |
| Feeds into | #19 First 10 ST22 listings | Issuer disclosure materials reference no-action positions |

---

## Risk assessment

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| SEC staff delays response beyond August 2026 | Medium | Critical — September 1 launch blocked | Legal Counsel engages Task Force liaison for timeline commitment; prepare legal opinion pathway as fallback |
| SEC staff grants Position 1 but declines Position 2 | Low | High — CEDEX must evaluate ATS registration before G6 | CEDEX architecture designed to accommodate ATS registration without structural changes (V8 Section 10) |
| SEC staff requests additional information | Medium | Medium — delays but doesn't block permanently | Technical appendices already comprehensive; prepare supplemental materials for anticipated follow-up topics |
| SEC staff issues adverse guidance | Very low | Critical — requires fundamental restructuring | Architecture designed for compliance flexibility; 42 controls exceed ATS requirements regardless of classification |

---

## Timeline

```
January 3, 2026      ← Roadmap Submission to Chairman Atkins (only prior SEC engagement)
January 28, 2026     ← Joint Staff Statement — establishes Category 1 Model B framework
March 17, 2026       ← Release No. 33-11412 — binding classification authority
March 28, 2026       ← Pre-meeting materials delivered (48–72 hour protocol)
March 30, 2026       ← SEC Crypto Task Force meeting — positions discussed, Common B directive issued
March 31, 2026       ← Board Resolution 2026-BR-003 — JDT Legal released pending no-action resolution
April 4, 2026        ← Current status: BLOCKED — awaiting Task Force follow-through
[TBD]                ← SEC response received
[TBD]                ← Legal Counsel launch authorization based on resolution
[TBD → Day −45]      ← Form D filing unblocked
September 1, 2026    ← G6 Public mainnet (requires both positions resolved)
```

---

## Comment

> **@frankyglesias** — April 4, 2026
>
> This is the highest-risk item on the entire Genesis board. The technical chain (G1–G5) is within our control — we build it, we audit it, we test it, we deploy it. The regulatory chain is not within our control. The SEC Crypto Task Force has the no-action request, they've met with us (March 30), and they've issued one directive (Common Class B). But they haven't responded on the two core positions.
>
> If this doesn't resolve by mid-August, September 1 is at risk regardless of how perfectly the technical chain executes. Legal Counsel is monitoring and will escalate timeline concerns through appropriate channels. The fallback — proceeding under counsel's legal opinion without staff confirmation — is available but carries regulatory risk that the board must accept.
>
> The no-action letter contains exactly two positions. Not a platform-wide blessing, not a regulatory sandbox approval, not a safe harbor. Two specific, narrowly scoped requests: (1) Empire can custody Digital Securities, (2) CEDEX doesn't need to register as an exchange. Everything else in our regulatory framework rests on binding law (33-11412, Reg D, Reg S, BSA) — we don't need staff comfort letters for those.

---

*OTCM Protocol — Platform Roadmap — Genesis Phase — Item Card*
