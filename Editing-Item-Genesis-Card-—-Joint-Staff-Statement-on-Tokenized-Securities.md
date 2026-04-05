# Joint Staff Statement on Tokenized Securities

**Category 1 Model B architecture — SEC staff taxonomy for tokenized securities**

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
| End date | 2026-01-28 |

---

## Description

On January 28, 2026, the SEC's Division of Corporation Finance, Division of Investment Management, and Division of Trading and Markets jointly issued a statement establishing a two-category taxonomy for blockchain-based representations of securities. OTCM Protocol operates within **Category 1 (Issuer-Sponsored), Model B (Blockchain as Notification Layer)** — Empire Stock Transfer maintains the authoritative off-chain Master Securityholder File, Solana serves as the operational notification and enforcement layer with real-time synchronization via Ed25519-signed custody attestations every ~400ms.

Note: the Joint Staff Statement was persuasive but non-binding. It was subsequently **superseded on covered topics** by SEC Release No. 33-11412 (March 17, 2026), which carries binding federal authority. The architectural framework (Category 1 Model B) remains valid and is referenced throughout V8 and the no-action letter.

---

## Labels

| Label | Hex | Category |
|-------|-----|----------|
| `phase:genesis` | `#0E1829` | Phase |
| `track:regulatory` | `#0E7B54` | Track |
| `urgency:blocker` | `#A32D2D` | Urgency |

No layer label — external regulatory event. No gate label — prerequisite for the gate structure.

---

## Two-category taxonomy

The Joint Staff Statement defines two categories of tokenized securities based on who sponsors the tokenization and how the authoritative ownership record is maintained.

### Category 1: Issuer-sponsored tokenization

Tokenization occurs by or on behalf of the issuing company itself. The issuer retains control over the tokenization architecture and its SEC-registered transfer agent maintains the authoritative ownership records. Two models exist within Category 1:

| Model | Record of ownership | Blockchain role | OTCM fit |
|-------|-------------------|-----------------|----------|
| **Model A** | DLT integrated into the Master Securityholder File — transfer of the crypto asset IS the transfer of the security | Primary record | Not used by OTCM |
| **Model B** | Transfer agent maintains off-chain Master Securityholder File — crypto asset notifies the agent to record the transfer | Notification and enforcement layer | **OTCM Protocol architecture** |

### Category 2: Third-party-sponsored tokenization

Tokenization initiated by a third party (not the issuer), such as a broker-dealer or secondary market platform. Not applicable to OTCM Protocol — every ST22 tokenization is issuer-sponsored through the Issuer Gateway.

---

## OTCM Protocol — Category 1 Model B implementation

The Joint Staff Statement describes OTCM Protocol's architecture precisely: a crypto asset that notifies the issuer (or its agent) to record the transfer on a master securityholder file maintained off-chain.

| Component | Joint Staff Statement requirement | OTCM implementation |
|-----------|----------------------------------|---------------------|
| Authoritative record | Transfer agent maintains Master Securityholder File | Empire Stock Transfer — SEC §17A-registered, Rules 17Ad-2 through 17Ad-13 compliant |
| Blockchain role | Notification layer — crypto asset notifies agent to record | Solana Mainnet-Beta — every ST22 transfer triggers on-chain event, Empire relay syncs to MSF |
| Issuer control | Issuer retains control over tokenization architecture | Issuer authorizes tokenization via Issuer Gateway, signs custody agreement with Empire |
| Securities law application | Format does not alter federal securities law | Full Reg D / Reg S compliance, 42 Transfer Hook controls enforce on every transfer |
| Transfer agent registration | SEC-registered transfer agent required | Empire Stock Transfer — SEC §17A since 2006, 530+ companies, 5 continents |
| 1:1 attestation | Record synchronization between on-chain and off-chain | Empire Ed25519 custody oracle — cryptographic attestation every ~400ms confirming 1:1 ratio |
| Regulatory recordkeeping | Rules 17Ad-2 through 17Ad-13 | Maintained by Empire Stock Transfer as qualified custodian |

### Core principle

> "The format in which a security is issued or the methods by which holders are recorded (e.g., on-chain vs. off-chain) does not affect application of the federal securities laws to the security or to transactions in the security."

This principle is the legal foundation for the entire OTCM Protocol architecture. It means the 42 Transfer Hook controls are not a regulatory workaround — they are a valid implementation of federal securities law requirements, enforced on-chain instead of through paper-based broker-dealer compliance departments.

---

## Relationship to Release No. 33-11412

| Dimension | Joint Staff Statement (Jan 28, 2026) | Release No. 33-11412 (Mar 17, 2026) |
|-----------|--------------------------------------|--------------------------------------|
| Legal weight | Persuasive — non-binding staff guidance | **Binding** — federal interpretive release |
| Issuing authority | Three SEC divisions | SEC Chair + CFTC Chair jointly |
| Taxonomy | Two categories (Issuer-Sponsored / Third-Party-Sponsored) | Five categories (Digital Commodities, Collectibles, Tools, Stablecoins, Securities) |
| Category 1 Model B | Defined here — remains valid | Not superseded — architectural framework carries forward |
| Technology-neutral principle | Stated as staff position | Elevated to binding interpretation |
| OTCM citation | Secondary authority in V8 | Primary authority in V8 |

The Joint Staff Statement remains relevant because it defines the **Model A / Model B distinction** that Release No. 33-11412 does not redefine. The Category 1 Model B architecture — transfer agent maintains the authoritative record, blockchain serves as notification layer — is the Joint Staff Statement's lasting contribution to OTCM Protocol's regulatory framework.

---

## Key holdings relevant to OTCM Protocol

1. A tokenized security is a financial instrument within the definition of "security" under federal securities laws, formatted as or represented by a crypto asset where the record of ownership is maintained in whole or in part on or through one or more crypto networks.

2. Under the issuer-sponsored model, integrating DLT into the master securityholder file — such that a transfer of the crypto asset results in a transfer of the security — is a recognized compliant structure (Model A).

3. A crypto asset may alternatively notify the issuer (or its agent) to record the transfer on a master securityholder file maintained off-chain — directly describing OTCM Protocol's Category 1 Model B architecture.

4. Registration, exemption, and disclosure obligations apply equally regardless of tokenization format.

---

## Acceptance criteria

- [x] Joint Staff Statement published January 28, 2026
- [x] Category 1 Model B architecture confirmed as recognized compliant structure
- [x] OTCM Protocol architecture mapped to Model B requirements (7 components verified)
- [x] Empire Stock Transfer confirmed as qualifying SEC §17A transfer agent for Model B
- [x] Technology-neutral principle documented and applied across V8
- [x] Whitepaper V8 Section 10.2 references Joint Staff Statement as Category 1 Model B authority
- [x] Regulatory Analysis Memorandum updated to reflect Joint Staff Statement framework
- [x] No-action letter V7 cites Joint Staff Statement for Model B architectural justification
- [x] Relationship to subsequent Release No. 33-11412 documented — supersedure scope clarified

---

## Dependencies

| Relationship | Item | Why |
|-------------|------|-----|
| Preceded by | January 3, 2026 Roadmap Submission | Only prior SEC engagement — established OTCM on regulatory radar |
| Feeds into | #1 Whitepaper V8 | V8 Section 10.2 built on Category 1 Model B framework |
| Feeds into | #10 SEC Release No. 33-11412 | 33-11412 supersedes on covered topics but preserves Model B architecture |
| Feeds into | #12 Common Class B migration | Model B requires shares with genuine shareholder rights — led to Common B directive |
| Feeds into | #13 No-action letter V7 | No-action letter argues CEDEX operates within Model B notification architecture |
| Feeds into | #4 CEDEX Core v1.0 | Empire custody oracle (Ed25519 attestation) implements Model B synchronization |

---

## Timeline

```
January 3, 2026     ← OTCM Protocol Roadmap Submission to Chairman Atkins
January 28, 2026    ← Joint Staff Statement published — THIS ITEM COMPLETE
March 11, 2026      ← SEC–CFTC MOU — Joint Harmonization
March 17, 2026      ← Release No. 33-11412 (binding) — supersedes on covered topics
March 30, 2026      ← SEC Crypto Task Force — Common Class B directive
```

---

## Closing comment

> **@frankyglesias** — January 28, 2026
>
> The Joint Staff Statement validates the architecture we've been building since 2024. Category 1 Model B is a precise description of how OTCM Protocol works: Empire maintains the Master Securityholder File (authoritative record), Solana serves as the notification and enforcement layer (42 Transfer Hook controls), and the Ed25519 custody oracle synchronizes the two in real-time (~400ms).
>
> The technology-neutral principle — "the format in which a security is issued does not affect application of the federal securities laws" — is the single most important sentence in the document. It means on-chain compliance enforcement through Transfer Hooks is legally equivalent to off-chain compliance enforcement through broker-dealer compliance departments. Same law, different execution mechanism.
>
> This is staff guidance, not binding law. But it comes from three divisions simultaneously (Corp Fin, Investment Management, Trading and Markets) which signals institutional consensus within the SEC. We should expect this framework to be elevated to binding authority in the coming months.
>
> Update: confirmed — Release No. 33-11412 (March 17, 2026) elevated the technology-neutral principle to binding federal interpretation. The Category 1 Model B architecture defined here carries forward unchanged. Closing.

---

*OTCM Protocol — Platform Roadmap — Genesis Phase — Item Card*
