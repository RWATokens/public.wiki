# Common Class B Migration

**Series M retired — Common Class B shares as sole ST22 backing instrument**

| Field | Value |
|-------|-------|
| Issue type | Milestone |
| Phase | Genesis |
| Track | Regulatory |
| Urgency | Blocker |
| Status | Done |
| Layer | L2 — Security Enforcement, L6 — Oracle Network |
| Gate | None |
| Start date | 2026-03-30 |
| End date | 2026-04-02 |

---

## Description

Per SEC Crypto Task Force directive issued March 30, 2026: Common Class B shares replace Preferred Series M as the sole backing instrument for all third-party ST22 Digital Securities tokens. Common B shares carry full shareholder rights by operation of state law — voting, dividends, liquidation participation. Each issuer files a Certificate of Designation with the Secretary of State of their jurisdiction of incorporation (not Wyoming). Series M is now fully obsolete for issuer-facing tokenization. 45-item change register produced across nine categories to track migration impacts. Architecture Decision Record ADR-008 documents the rationale.

---

## Labels

| Label | Hex | Category |
|-------|-----|----------|
| `phase:genesis` | `#0E1829` | Phase |
| `track:regulatory` | `#0E7B54` | Track |
| `urgency:blocker` | `#A32D2D` | Urgency |
| `layer:L2` | `#A32D2D` | Layer |
| `layer:L6` | `#854F0B` | Layer |

Two layer labels — L2 because Transfer Hook Controls 1–7, 38, and 40 now verify against Common B shares (field rename in CustodyOracle), and L6 because the oracle attestation field changed from `series_m_balance` to `common_b_balance`.

---

## Regulatory directive

The SEC Crypto Task Force meeting on March 30, 2026 produced a directive requiring that the backing instrument for third-party ST22 tokens carry genuine shareholder rights. Preferred Series M — while valid as a corporate instrument — was designed primarily as a tokenization vehicle. Common Class B shares carry full rights by operation of state law without requiring contractual interpretation of preference terms.

| Dimension | Series M (obsolete) | Common Class B (current) |
|-----------|-------------------|-------------------------|
| Share class | Preferred | Common |
| Voting rights | Issuer-designated in Certificate of Designation | By operation of state law — one vote per share (unless limited by Certificate) |
| Dividend rights | Issuer-designated — non-cumulative, declared at board discretion | By operation of state law — ratable participation with existing common |
| Liquidation rights | Issuer-designated — pari passu with existing preferred | By operation of state law — ratable participation after preferred classes |
| Conversion rights | Issuer-designated — holder-elective to Common A | Issuer-designated in Certificate of Designation |
| Legal complexity | Requires detailed preference terms in Certificate | Simpler — state law provides default rights without contractual specification |
| SEC Crypto Task Force alignment | Does not satisfy March 30 directive | Directly responsive to directive |

---

## 45-item change register

The migration from Series M to Common Class B cascades across nine categories of platform infrastructure. Every item was tracked with a named owner and priority rating (P0–P3).

| Category | Item count | Examples |
|----------|-----------|----------|
| Legal documents | 8 | Custody agreement, subscription agreement, investor disclosure, Certificate of Designation template |
| SEC filings | 5 | Form 8-K (Items 5.02, 3.02, 8.01, 9.01), Form D update, no-action letter V7 update |
| Offering documents | 4 | PPM, term sheet, issuer onboarding guide, investor FAQ |
| Smart contracts | 6 | CustodyOracle field rename (`series_m_balance` → `common_b_balance`), Error 6001 display string, Controls 1–7/38/40 verification target |
| Websites/portals | 5 | otcm.io, cedex.market, portal.otcm.io, investor portal, issuer portal |
| Empire systems | 4 | Master Securityholder File schema, custody agreement templates, KYC/KYB onboarding flow, oracle relay payload |
| Marketing/social | 5 | Pitch deck, social media profiles, LinkedIn investor outreach templates, press materials |
| GAAP/valuation | 3 | Software valuation methodology, balance sheet classification, revenue recognition |
| Internal ops | 5 | Board resolutions, officer termination documentation, conflict of interest disclosures, internal wikis, training materials |

---

## Technical migration scope

### On-chain changes

| Component | Change | Impact |
|-----------|--------|--------|
| CustodyOracle account | Field renamed: `series_m_balance` → `common_b_balance` | All oracle reads must use new field name |
| Error 6001 | Display string updated: "custodied shares" → "Common B shares" | Error code unchanged — only human-readable message |
| Controls 1–7, 38, 40 | Verify against Common B share count instead of Series M | No logic change — field name change only |
| Schema version | SecurityConfig, HoldingPeriodAccount, CustodyOracle version fields → 8 | No structural schema change |

### Off-chain changes

| Component | Change |
|-----------|--------|
| Empire oracle relay | Payload field renamed in relay service configuration |
| SDK | `CustodyAttestation.commonBBalance` replaces `.seriesMBalance` |
| API | `/v1/oracle/{mint}/custody` response field renamed |
| Documentation | All 26 wiki pages updated — "Series M" / "Preferred Series M" replaced with "Common Class B" |

---

## Certificate of Designation

Each issuer files a Certificate of Designation with the Secretary of State of **their jurisdiction of incorporation** (not Wyoming — Wyoming is OTCM Protocol's governing law, not the issuer's).

| Field | Specification |
|-------|---------------|
| Filing jurisdiction | Issuer's state of incorporation |
| Share class | Common Class B |
| Authorized quantity | Issuer-designated — matches ST22 token supply |
| Voting rights | By operation of state law unless limited |
| Dividend rights | Ratable participation with existing common |
| Liquidation rights | Ratable participation after preferred classes |
| Conversion rights | Issuer-designated — holder-elective conversion to Common A via Empire |
| Transfer restrictions | Restricted per Reg D / Reg S — Transfer Hook Control 24 enforces on-chain |
| Custody | Held in irrevocable custody by Empire Stock Transfer |
| 1:1 attestation | Empire Ed25519 oracle confirms Common B balance matches ST22 supply every ~400ms |

---

## Acceptance criteria

- [x] SEC Crypto Task Force March 30 directive analyzed and incorporated
- [x] ADR-008 authored and approved (CEO, CTO, Legal Counsel)
- [x] 45-item change register produced across nine categories with named owners and P0–P3 priorities
- [x] CustodyOracle field renamed: `series_m_balance` → `common_b_balance`
- [x] Error 6001 display string updated
- [x] Controls 1–7, 38, 40 verification target confirmed as Common B
- [x] Schema version fields updated to 8
- [x] Whitepaper V8 updated — all 16 sections reference Common Class B exclusively
- [x] Certificate of Designation template language produced for issuer counsel
- [x] All "Series M" / "Preferred Series M" references eliminated from V8 documentation
- [x] Form 8-K produced (Items 5.02, 3.02, 8.01, 9.01) — filing deadline April 7, 2026
- [x] Board Resolution No. 2026-BR-003 executed — majority vote (Berj, Patrick, Frank)
- [x] Terminology guardrail established: "Series M" is now obsolete — never use in any document

---

## Dependencies

| Relationship | Item | Why |
|-------------|------|-----|
| Triggered by | #10 SEC Release No. 33-11412 | 33-11412 established Category 5 framework; Crypto Task Force applied it to backing instruments |
| Triggered by | #11 Joint Staff Statement | Model B requires shares with genuine shareholder rights — led to Common B directive |
| Feeds into | #1 Whitepaper V8 | V8 final version incorporates Common B throughout all 16 sections |
| Feeds into | #4 CEDEX Core v1.0 | Oracle field rename propagates through all five programs |
| Feeds into | #5 CEDEX API v1.0.0 | API custody endpoint returns `common_b_balance` |
| Feeds into | #9 SDK v1.0.x | SDK types use `commonBBalance` |
| Feeds into | #13 No-action letter V7 | No-action letter references Common B as backing instrument |
| Feeds into | #16 Issuer state filing coordination | Each issuer files Certificate of Designation for Common B |

---

## Timeline

```
March 17, 2026       ← Release No. 33-11412 published (Category 5 framework)
March 30, 2026       ← SEC Crypto Task Force meeting — Common Class B directive issued
March 30, 2026       ← ADR-008 authored and approved same day
March 31, 2026       ← Board Resolution No. 2026-BR-003 executed (Special Meeting)
March 31, 2026       ← 45-item change register produced
April 1–2, 2026      ← Whitepaper V8 final pass — all Series M references replaced
April 7, 2026        ← Form 8-K filing deadline
```

---

## Closing comment

> **@frankyglesias** — April 2, 2026
>
> Migration complete. The March 30 Crypto Task Force directive gave us 48 hours of intensive document work — ADR-008 authored same day, Board Resolution 2026-BR-003 executed March 31, 45-item change register produced March 31, Whitepaper V8 final pass completed April 2.
>
> The technical change is small — one field rename (`series_m_balance` → `common_b_balance`) propagating through the oracle, five programs, SDK, and API. The legal change is significant — Common B shares carry full shareholder rights by operation of state law, which is exactly what the Crypto Task Force wanted. No more arguing whether Preferred Series M preference terms constitute "genuine shareholder rights." Common stock is universally understood by every corporate counsel and every court.
>
> 45-item change register is the tracking artifact. P0 items (legal docs, SEC filings, smart contracts) are complete. P1–P3 items (websites, marketing, GAAP) cascade through the Genesis phase. Form 8-K due April 7. Closing this item — downstream items pick up the remaining cascade.

---

*OTCM Protocol — Platform Roadmap — Genesis Phase — Item Card*
