# SEC Release No. 33-11412

**Category 5 Digital Securities classification — binding federal interpretation**

| Field | Value |
|-------|-------|
| Issue type | Milestone |
| Phase | Genesis |
| Track | Regulatory |
| Urgency | Blocker |
| Status | Done |
| Layer | None |
| Gate | None |
| Start date | 2026-01-03 |
| End date | 2026-03-17 |

---

## Description

SEC–CFTC Joint Interpretive Release Nos. 33-11412 and 34-105020, published March 17, 2026 under "Project Crypto." The most legally significant federal guidance on digital asset classification in U.S. regulatory history. Establishes a binding five-category taxonomy for crypto assets. ST22 Digital Securities classified as **Category 5: Digital Securities** — full federal securities law applies. Unlike the January 28, 2026 Joint Staff Statement (persuasive, non-binding), Release No. 33-11412 carries the full legal authority of a binding federal interpretation, jointly signed by SEC Chair Paul Atkins and CFTC Chair Michael Selig.

---

## Labels

| Label | Hex | Category |
|-------|-----|----------|
| `phase:genesis` | `#0E1829` | Phase |
| `track:regulatory` | `#0E7B54` | Track |
| `urgency:blocker` | `#A32D2D` | Urgency |

No layer label — this is an external regulatory event, not an OTCM Protocol deliverable. No gate label — this was a prerequisite for the gate structure, not gated by it.

---

## Five-category taxonomy

Release No. 33-11412 establishes five formal categories of crypto assets by reference to the definition of "security" in Securities Act Section 2(a)(1) and Exchange Act Section 3(a)(10). Only Category 5 falls under SEC jurisdiction.

| Category | Classification | SEC jurisdiction | OTCM relevance |
|----------|---------------|-----------------|----------------|
| **1: Digital Commodities** | NOT securities | No — CFTC jurisdiction | Solana (OTCM Layer 1) explicitly named. GROO Utility Token may qualify if it derives value from programmatic operation of the protocol. |
| **2: Digital Collectibles** | NOT securities | No | Not applicable to ST22 or GROO |
| **3: Digital Tools** | NOT securities | No | GROO governance credential and platform access functions may qualify |
| **4: Payment Stablecoins** | NOT securities | No | Directly applicable — USDC/PYUSD settlement layer for ST22 transactions (GENIUS Act) |
| **5: Digital Securities** | SECURITIES | Yes — full federal securities law | **ST22 Digital Securities are unambiguously Category 5** |

### Core principle (now binding)

> "The format in which a security is issued or the methods by which holders are recorded does not affect application of the federal securities laws to the security or to transactions in the security."

---

## Impact on OTCM Protocol

### ST22 Digital Securities

| Dimension | Prior classification | V8 classification | Authority |
|-----------|---------------------|-------------------|-----------|
| Token type | Securities — SEC Category 1 | Category 5: Digital Securities | Release No. 33-11412 (binding) |
| Securities law | Full federal securities law applies | Full federal securities law applies | Unchanged — confirmed and strengthened |
| Offering exemptions | Reg D / Reg S | Reg D / Reg S | Unchanged |
| Transfer Hook controls | 42 investor protections | 42 investor protections — confirmed and strengthened | Release validates on-chain compliance enforcement |

### GROO Utility Token

| Dimension | Prior classification | V8 classification | Authority |
|-----------|---------------------|-------------------|-----------|
| Token type | Utility Token — Howey analysis | Category 1 (Digital Commodity) or Category 3 (Digital Tool) — TBD by counsel | Release No. 33-11412 (binding) |
| SEC jurisdiction | Uncertain — depended on Howey analysis | Outside SEC jurisdiction if Category 1 or 3 | Five-category taxonomy supersedes Howey for classification |
| Asset backing | None | None — unchanged | Not a security regardless |

### Investment contract termination doctrine

Release No. 33-11412 introduces a new doctrine: investment contracts can terminate when the underlying network becomes sufficiently decentralized. This has potential implications for the GROO Utility Token's long-term classification path, though formal classification requires securities counsel analysis.

---

## Related regulatory events

| Date | Event | Legal weight | Relationship to 33-11412 |
|------|-------|-------------|--------------------------|
| January 3, 2026 | OTCM Protocol Roadmap Submission to Chairman Atkins | OTCM filing | Only prior SEC engagement to cite |
| January 28, 2026 | Joint Staff Statement on Tokenized Securities | Persuasive (non-binding) | Superseded by 33-11412 on topics it addresses |
| March 11, 2026 | SEC–CFTC MOU — Joint Harmonization | Operative agreement | Framework for joint jurisdiction |
| **March 17, 2026** | **Release Nos. 33-11412 / 34-105020** | **BINDING — primary authority** | **This item** |
| March 18, 2026 | SEC Release No. 34-105047 — Nasdaq Tokenized Securities | Binding — exchange rule | Confirms exchange-level adoption of tokenized securities framework |
| March 30, 2026 | SEC Crypto Task Force directive — Common Class B | Task Force directive | Required Common B shares with genuine shareholder rights for ST22 backing |

---

## Regulatory references

| Ref | Citation | Legal weight |
|-----|----------|-------------|
| [1] | SEC–CFTC Release Nos. 33-11412; 34-105020 (March 17, 2026) | BINDING — primary authority |
| [2] | Chair Atkins — Regulation Crypto Assets Speech (March 17, 2026) | Chair-level policy |
| [3] | Securities Act Section 2(a)(1) — definition of "security" | BINDING — statutory |
| [4] | Exchange Act Section 3(a)(10) — definition of "security" | BINDING — statutory |
| [5] | SEC v. W.J. Howey Co., 328 U.S. 293 (1946) | BINDING — SCOTUS |
| [6] | Regulation D, Rules 501–506 (17 CFR §§ 230.501–506) | BINDING |
| [7] | Regulation S (17 CFR §§ 230.901–905) | BINDING |

---

## Acceptance criteria

- [x] Release No. 33-11412 published in Federal Register
- [x] Five-category taxonomy analyzed against both OTCM token types (ST22 and GROO)
- [x] ST22 classified as Category 5 Digital Securities — confirmed
- [x] GROO classification path identified (Category 1 or Category 3) — formal counsel determination pending
- [x] Regulatory Analysis Memorandum V8 updated — supersedes V4.1
- [x] Whitepaper V8 updated — all 16 sections reference binding authority
- [x] Investment contract termination doctrine documented
- [x] All prior "persuasive" authority references updated to reflect 33-11412 supersedure

---

## Dependencies

| Relationship | Item | Why |
|-------------|------|-----|
| Feeds into | #1 Whitepaper V8 | V8 references 33-11412 as binding primary authority throughout |
| Feeds into | #11 Joint Staff Statement | 33-11412 supersedes the Joint Staff Statement on topics it addresses |
| Feeds into | #12 Common Class B migration | Crypto Task Force directive (March 30) follows from 33-11412 framework |
| Feeds into | #13 No-action letter V7 | No-action letter cites 33-11412 as governing classification authority |
| Feeds into | #14 Form D filing | Form D offering exemption operates within 33-11412 Category 5 classification |

---

## Timeline

```
January 3, 2026      ← OTCM Protocol Roadmap Submission to Chairman Atkins
January 28, 2026     ← Joint Staff Statement on Tokenized Securities (persuasive)
March 11, 2026       ← SEC–CFTC MOU — Joint Harmonization
March 17, 2026       ← Release No. 33-11412 published (BINDING) — THIS ITEM COMPLETE
March 18, 2026       ← Nasdaq Tokenized Securities rule (Release No. 34-105047)
March 30, 2026       ← SEC Crypto Task Force directive — Common Class B
April–May 2026       ← Regulation Crypto Assets: Token Safe Harbor (forthcoming — monitor)
```

---

## Closing comment

> **@frankyglesias** — March 17, 2026
>
> Release No. 33-11412 is the regulatory event we've been building toward since the January 3 Roadmap Submission. ST22 Digital Securities are now unambiguously Category 5 under binding federal interpretation — not Staff guidance, not an advisory letter, not a speech. Binding.
>
> The five-category taxonomy also clears the path for GROO. The utility token is no longer trapped in Howey analysis limbo — it falls into Category 1 (Digital Commodity) or Category 3 (Digital Tool), both entirely outside SEC jurisdiction. Formal classification by securities counsel is required, but the analytical framework is now settled law.
>
> Regulatory Analysis Memorandum updated to V8. Whitepaper V8 references 33-11412 as primary authority across all 16 sections. Every downstream regulatory item — no-action letter, Form D, FinCEN coordination — now cites 33-11412 as the governing classification. Closing.

---

*OTCM Protocol — Platform Roadmap — Genesis Phase — Item Card*
