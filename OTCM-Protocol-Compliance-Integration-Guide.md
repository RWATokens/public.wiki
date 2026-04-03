# OTCM Protocol Compliance Integration Guide

**Regulatory Mapping · BSA/AML Program · On-Chain Verification · Institutional Due Diligence**

Technical compliance reference for compliance officers, institutional risk teams, legal counsel evaluating the platform, and auditors verifying regulatory alignment. This document maps every regulatory obligation to the specific on-chain control or off-chain procedure that satisfies it — with verification commands an auditor can execute independently.

---

## Table of Contents

1. Regulatory Framework
2. Category 1 Model B Requirements
3. The 42 Controls — Regulatory Mapping
4. Empire Stock Transfer Compliance Architecture
5. BSA / AML Program
6. OFAC Sanctions Program
7. Holding Period Enforcement
8. Investor Eligibility
9. Record Keeping and Audit Trail
10. Protective Conversion
11. On-Chain Compliance Verification
12. Institutional Due Diligence Checklist
13. Regulatory Contact Matrix

---

## 1. Regulatory Framework

### 1.1 Governing Authorities

| Authority | Jurisdiction | OTCM Relevance |
|---|---|---|
| **SEC** | Federal securities law | Release No. 33-11412, Category 1 Model B, Reg D / Reg S, Form D, beneficial ownership |
| **FinCEN** | Bank Secrecy Act / AML | BSA compliance program, SAR/CTR filing, CIP, beneficial ownership |
| **OFAC** | Sanctions enforcement | SDN list screening, comprehensively sanctioned countries, secondary sanctions |
| **State securities regulators** | Blue Sky laws | State notice filings per Reg D |
| **Wyoming Secretary of State** | OTCM Protocol incorporation | Wyoming Business Corporation Act, W.S. 34-29-101 (Digital Asset Statute) |
| **Issuer states of incorporation** | Corporate governance | Certificate of Designation filing, Common B share class authorization |

### 1.2 Primary Regulatory Citations

| Citation | Date | Relevance |
|---|---|---|
| **SEC Release No. 33-11412** | March 17, 2026 | Establishes Digital Securities taxonomy. ST22 tokens classified as Category 5 Digital Securities. |
| **January 28, 2026 Joint Staff Statement** | January 28, 2026 | Defines Category 1 (issuer-sponsored) vs. Category 2 (third-party sponsored) tokenization. OTCM operates under Category 1 Model B. |
| **SEC Crypto Task Force directive** | March 30, 2026 | Common Class B shares specified as sole backing instrument for third-party ST22 tokens. |
| **Securities Act of 1933** | As amended | Registration requirements, Reg D (§230.501–506) and Reg S (§230.901–905) exemptions. |
| **Securities Exchange Act of 1934 §17A** | As amended | Transfer agent registration requirements. Empire Stock Transfer compliance basis. |
| **Bank Secrecy Act (31 U.S.C. §5311)** | As amended | AML program requirements, CIP, CTR/SAR filing, recordkeeping. |
| **31 CFR Part 1010** | As amended | FinCEN regulations implementing BSA. |
| **GENIUS Act** | Pending | USDC/PYUSD stablecoin settlement framework. |
| **Wyoming W.S. 34-29-101** | As amended | Wyoming Digital Asset Statute — statutory support for DLT-based securities. |
| **UCC Article 8** | Uniform | ST22 transfers on CEDEX constitute effective instructions to update Empire Master Securityholder File per §8-102(a)(8). |

### 1.3 Mathematical vs. Legal Enforcement

| Dimension | Legal Enforcement | OTCM Mathematical Enforcement |
|---|---|---|
| **Timing** | After violation (detective) | Before violation (preventive) — transaction reverts |
| **Certainty** | Subject to interpretation | Binary: compliant or blocked |
| **Dependence** | Good faith of intermediaries | Solana runtime — cannot be circumvented |
| **Override** | Administrative discretion | No override exists — immutable program logic |
| **Audit** | Reconstructed from logs | Immutable on-chain record per transaction |
| **Speed** | Weeks to months | ~400ms (1 Solana block) |

---

## 2. Category 1 Model B Requirements

Release No. 33-11412 and the January 28, 2026 Joint Staff Statement establish seven requirements for Category 1 Model B compliance. OTCM Protocol satisfies all seven:

| Requirement | Implementation | Status | Verification |
|---|---|---|---|
| **1. Direct issuer authorization** | Board resolution required before Common B creation. Corporate action of the issuer — not OTCM. | Binding | Board resolution on file with OTCM |
| **2. Official shareholder register** | Empire Master Securityholder File — DLT-integrated. Certificate of Designation filed with issuer's state of incorporation. | Binding | Empire MSF + state filing |
| **3. Regulated custody** | Empire Stock Transfer — SEC §17A-registered qualified custodian. Irrevocable custody. | Binding | `solana program show` + `custody oracle` |
| **4. True equity backing** | 1:1 Common Class B shares. Issuer-designated voting, dividends, liquidation per Certificate of Designation. | Binding | Ed25519 attestation every ~400ms |
| **5. Clear ownership chain** | CUSIP assigned per Common B class. UCC Article 8 transfer mechanics. | Binding | Empire records |
| **6. Investor protection** | 42 Transfer Hook controls + protective conversion triggers (Controls 35–38). | Binding | On-chain verification (Section 11) |
| **7. Token standard compliance** | SPL Token-2022 with Transfer Hook extension on Solana Mainnet-Beta. | Binding | Mint account extensions query |

### Category 1 vs. Category 2

| Dimension | Category 1 Model B (OTCM) | Category 2 (Third-Party Sponsored) |
|---|---|---|
| Issuer authorization | Required — board resolution | Not required |
| Counterparty risk | None — direct ownership | Significant — intermediary holds assets |
| Custody | Empire §17A qualified custodian | Varies — often unregulated |
| DLT in official records | Yes — Empire MSF | Not typically |
| Onboarding | Empire — sole authority | Third-party, platform-dependent |
| Compliance enforcement | 42 immutable Transfer Hook controls | Application-layer — bypassable |

---

## 3. The 42 Controls — Regulatory Mapping

Every Transfer Hook control maps to a specific regulatory obligation:

### Custody Verification (Controls 1–6)

| Control | Function | Regulatory Basis | Error |
|---|---|---|---|
| **CV-01** | Verify Empire custody balance matches token supply — per block (~400ms) | Category 1 Model B Req. 3 (regulated custody) | 6001 |
| **CV-02** | Confirm 1:1 ratio (supply ≤ custodied Common B) — per transfer | Category 1 Model B Req. 4 (true equity backing) | 6001 |
| **CV-03** | Confirm Empire Stock Transfer operational status — per transfer | Exchange Act §17A | 6002 |
| **CV-04** | Ed25519 oracle health and latency — continuous | Category 1 Model B Req. 7 (token standard compliance) | 6002 |
| **CV-05** | CUSIP match — custodied shares match CUSIP assignment — per transfer | Category 1 Model B Req. 5 (clear ownership chain) | 6001 |
| **CV-06** | Wallet registered in Empire MSF under UCC Article 8 — per transfer | Category 1 Model B Req. 2 (official shareholder register) | 6002 |

### Investor Verification (Controls 7–14)

| Control | Function | Regulatory Basis | Error |
|---|---|---|---|
| **IV-07** | Block unverified wallets — Empire KYC required | BSA CIP (31 CFR §1020.220) | 6003 |
| **IV-08** | Block non-accredited — Reg D (U.S.) / Reg S (non-U.S.) | Securities Act §4(a)(2), Reg D Rule 501 | 6003 |
| **IV-09** | AML risk scoring — Chainalysis KYT + TRM Labs | BSA (31 U.S.C. §5318), 31 CFR §1010.210 | 6006 |
| **IV-10** | Verified identity linked to wallet | BSA CIP, FinCEN CDD Rule | 6003 |
| **IV-11** | Block prohibited jurisdictions (comprehensively sanctioned) | OFAC regulations (31 CFR Parts 510, 515, 542, 560, 589) | 6003 |
| **IV-12** | Block minors from all trading | State securities laws, platform policy | 6003 |
| **IV-13** | Track investor classification (accredited, institutional, non-U.S.) | Reg D Rule 501, Reg S | 6003 |
| **IV-14** | Require re-verification when KYC/accreditation expires | BSA ongoing due diligence, FinCEN CDD Rule | 6003 |

### Position Limits (Controls 15–19)

| Control | Function | Regulatory Basis | Error |
|---|---|---|---|
| **PL-15** | Wallet registration — Empire MSF whitelist required | Exchange Act §17A (transfer agent records) | 6004 |
| **PL-16** | Wallet concentration ≤4.99% of supply | Market manipulation prevention (Exchange Act §9, §10) | 6020 |
| **PL-17** | Velocity limit — 50 tx/hour max per wallet | Wash trading prevention | 6022 |
| **PL-18** | Cross-wallet clustering detection | Coordinated activity detection | 6023 |
| **PL-19** | Cumulative position tracking | Beneficial ownership monitoring | 6020 |

### Circuit Breakers (Controls 20–23)

| Control | Function | Regulatory Basis | Error |
|---|---|---|---|
| **CB-20** | Halt on >10% price move in 5 minutes — 15-min cooldown | NYSE Rule 80B equivalent, SEC market structure | 6005 |
| **CB-21** | Block single trade with >2% price impact vs TWAP | SEC market manipulation prevention | 6021 |
| **CB-22** | Velocity limit enforcement — per-wallet transaction rate | Flash crash prevention | 6022 |
| **CB-23** | Halt all trading if custody oracle fails | Fail-safe — data integrity | 6002/6038 |

### Holding Period Enforcement (Controls 24–29)

| Control | Function | Regulatory Basis | Error |
|---|---|---|---|
| **HP-24** | Rule 144 (6 months, US) / Reg S (12 months, non-US) | Securities Act Rule 144; Reg S §230.903 | 6024 |
| **HP-25** | Jurisdiction flag verification | Reg S Category 1 (equity of non-reporting issuers) | 6024 |
| **HP-26** | Purchase timestamp immutability | Securities Act (no backdating) | — |
| **HP-27** | Timer cannot be shortened by governance | Statutory minimum enforcement | — |
| **HP-28** | Per-investor-mint tracking (one account per pair) | Individual investor compliance | — |
| **HP-29** | Reg S US person check during compliance period | Reg S §230.903(b) — flowback prevention | 6024 |

### Sanctions Compliance (Controls 30–34)

| Control | Function | Regulatory Basis | Error |
|---|---|---|---|
| **SC-30** | Exact wallet address match against SDN list | OFAC SDN screening (50 Fed. Reg. 5342) | 6003/6004 |
| **SC-31** | Fuzzy entity name matching for entity investors | OFAC guidance on name matching | 6003/6004 |
| **SC-32** | 2-hop graph clustering — funding source analysis | OFAC secondary sanctions, proxy detection | 6003/6004 |
| **SC-33** | Continuous re-screening (every transfer, not just onboarding) | OFAC ongoing screening requirement | 6005 |
| **SC-34** | Blacklist enforcement — confirmed matches permanently blocked | OFAC blocking requirements | 6003 |

### Protective Conversion (Controls 35–38)

| Control | Trigger | Action | Regulatory Basis |
|---|---|---|---|
| **PC-35** | Issuer bankruptcy filing | Automatic conversion of Common B to common stock | Investor protection — Certificate of Designation |
| **PC-36** | SEC enforcement action / criminal indictment | Automatic conversion | Investor protection |
| **PC-37** | Loss of Empire Stock Transfer services | Automatic conversion | §17A continuity, investor protection |
| **PC-38** | Material breach of tripartite agreement | Conversion at OTCM + Empire discretion | Contract enforcement |

### Record Keeping & Governance (Controls 39–42)

| Control | Function | Regulatory Basis | Error |
|---|---|---|---|
| **RK-39** | Immutable on-chain compliance audit trail per transfer | BSA recordkeeping (31 CFR §1010.410), Securities Act |  — |
| **RK-40** | Hash chain verification of audit record integrity | Data integrity |  — |
| **GOV-41** | Controlled migration — upgrades in progress | Governance protocol | 6041 |
| **REG-42** | Regulatory compliance freeze — immediate halt | Legal Counsel + 3-of-5 multi-sig. No timelock. | 6042 |

---

## 4. Empire Stock Transfer Compliance Architecture

### 4.1 Empire's Dual Role

| Role | Scope | Regulatory Basis |
|---|---|---|
| **Qualified Custodian** | Holds all Common Class B shares in irrevocable, perpetual custody. Maintains Master Securityholder File. Ed25519 attestation every ~400ms. | Exchange Act §17A; SEC custody requirements |
| **Sole Investor Onboarding Authority** | KYC (individuals), KYB (entities), AML (Chainalysis KYT + TRM Labs), OFAC/SDN screening, wallet verification. | BSA CIP (31 CFR §1020.220); FinCEN CDD/Beneficial Ownership Rules |

OTCM Protocol does not perform investor onboarding. The OTCM Portal routes to Empire's dashboard for all verification. This architectural decision ensures that investor verification is performed by a regulated entity with §17A obligations — not by the platform operator.

### 4.2 Empire Verification Types

| Verification | Individual (KYC) | Entity (KYB) |
|---|---|---|
| **Identity** | Government-issued photo ID, full legal name, DOB, SSN/ITIN | Entity formation docs, registration number, EIN |
| **Address** | Residential proof of address | Principal business address |
| **Accreditation** | Income ($200K+/$300K joint), net worth ($1M+ excl. residence), or professional certification | $5M+ assets, or all equity owners accredited |
| **Beneficial ownership** | N/A | UBO at ≥25% ownership threshold |
| **OFAC screening** | SDN list check | SDN list check + entity officer/director check |
| **AML scoring** | Chainalysis KYT + TRM Labs wallet risk score | Same + entity risk assessment |
| **Wallet** | Solana wallet address linked to verified identity | Same — per authorized signer |

### 4.3 Empire Credentials

| Credential | Detail |
|---|---|
| SEC registration | Section 17A of the Securities Exchange Act of 1934 |
| Operating since | 2006 |
| Companies served | 530+ publicly traded companies |
| Geographic scope | Operations across 5 continents |
| DLT integration | Master Securityholder File with DLT record per Category 1 Model B |
| Conflict disclosure | OTCM COO (Patrick Mokros) is President of Empire Stock Transfer |

---

## 5. BSA / AML Program

### 5.1 Program Elements

| Element | Implementation | CFR Reference |
|---|---|---|
| **Customer Identification Program (CIP)** | Empire performs 4-pillar identity verification at onboarding | 31 CFR §1020.220 |
| **Customer Due Diligence (CDD)** | Risk-based due diligence at onboarding + ongoing monitoring | 31 CFR §1010.210 |
| **Beneficial Ownership** | Empire identifies UBOs at ≥25% for all entity investors | 31 CFR §1010.230 |
| **Transaction Monitoring** | Transfer Hook Controls 9, 11–15 screen every transfer. Chainalysis + TRM Labs analyze 200+ behavioral features. | 31 CFR §1010.210 |
| **Suspicious Activity Reports** | Empire files SARs with FinCEN for transactions ≥$5,000 meeting BSA criteria | 31 CFR §1010.320 |
| **Currency Transaction Reports** | Fiat on-ramp transactions ≥$10,000 trigger CTR filing | 31 CFR §1010.311 |
| **Recordkeeping** | 5-year retention for KYC/KYB/AML records. 7-year for transaction records. | 31 CFR §1010.410 |
| **Independent Testing** | Annual external audit of AML program effectiveness | 31 CFR §1010.210(b) |
| **Compliance Officer** | Designated BSA compliance officer | 31 CFR §1010.210(b) |
| **Training** | Annual AML training for all staff. Quarterly for compliance officers. | 31 CFR §1010.210(b) |

### 5.2 Three-Layer AML Architecture

```
LAYER 1: EMPIRE ONBOARDING (one-time + periodic refresh)
  ├─ Identity verification (CIP)
  ├─ Accreditation verification (Reg D Rule 501)
  ├─ Beneficial ownership (entities)
  ├─ OFAC/SDN screening
  ├─ AML risk assessment
  └─ Wallet registration in MSF

LAYER 2: TRANSFER HOOK (every transfer — real-time)
  ├─ Control 1-6:  Custody verification (Ed25519)
  ├─ Control 7-14: Investor eligibility check
  ├─ Control 8-10: OFAC re-screening (SDN current)
  ├─ Control 11:   AML risk score check (Chainalysis + TRM)
  ├─ Control 24:   Holding period enforcement
  └─ Controls 15-42: Position limits, circuit breakers, audit trail

LAYER 3: PLATFORM ANALYTICS (continuous)
  ├─ Chainalysis KYT: real-time transaction monitoring
  ├─ TRM Labs: behavioral pattern analysis
  ├─ Volume spike detection (100x threshold)
  ├─ Cross-wallet clustering (coordinated activity)
  └─ SAR trigger analysis
```

### 5.3 AML Risk Disposition

| Score | Tier | Action | SAR Trigger |
|---|---|---|---|
| 0–30 | Low | Approve — transfer proceeds | No |
| 31–70 | Medium | Approve + flag — compliance reviews within 24h | If investigation confirms suspicious activity |
| 71–100 | High | Reject (Error 6006) — wallet blocked | Yes — SAR filed if ≥$5,000 |

---

## 6. OFAC Sanctions Program

### 6.1 Three-Layer Screening

| Layer | Method | Catches |
|---|---|---|
| **Layer 1: Exact address** | Direct Solana wallet match against SDN addresses | Directly sanctioned wallets |
| **Layer 2: Fuzzy entity** | Entity name/alias matching via Chainalysis entity resolution | Slight name variations ("ACME Corp" vs "ACME Corporation LLC") |
| **Layer 3: 2-hop clustering** | Transaction graph analysis — wallets within 2 degrees of SDN entities | Proxy wallet strategies, indirect funding paths |

### 6.2 Comprehensively Sanctioned Jurisdictions

Transfer Hook Control 11 blocks wallets associated with OFAC comprehensively sanctioned jurisdictions:

| Jurisdiction | CFR Reference |
|---|---|
| Iran | 31 CFR Part 560 |
| North Korea | 31 CFR Part 510 |
| Syria | 31 CFR Part 542 |
| Cuba | 31 CFR Part 515 |
| Crimea region | 31 CFR Part 589 |

### 6.3 Continuous Re-Screening

OFAC screening is not a one-time onboarding event. Controls 8–10 re-screen every wallet on every ST22 transfer against the current SDN list (refreshed hourly + emergency push). A wallet clean at onboarding but later added to the SDN list is blocked immediately on its next transfer attempt.

### 6.4 Staleness Safeguards

| SDN List Age | Behavior |
|---|---|
| 0–24 hours | Normal operation — screening on every transfer |
| 24–48 hours | Cached list used. P2 alert raised. OFAC indexer investigated. |
| >48 hours | **ALL transfers halt** — Error 6005 until SDN list refreshed |

---

## 7. Holding Period Enforcement

### 7.1 On-Chain Mechanism

Transfer Hook Control 24 enforces mandatory holding periods at the Solana runtime level. This is not a contractual agreement — it is mathematically enforced code that rejects transfers before the statutory period elapses.

| Investor Type | Exemption | Holding Period | Enforcement | Statutory Basis |
|---|---|---|---|---|
| US accredited (Reg D) | Rule 144 | 6 months (15,778,800 sec) | On-chain (Control 24) | Securities Act Rule 144(d) |
| Non-US (Reg S) | Reg S distribution compliance | 12 months (31,536,000 sec) | On-chain (Control 24) | Reg S §230.903(b)(3) |

### 7.2 HoldingPeriodAccount

Created at token delivery for each investor-mint pair:

```
PDA: [b"holding-period", mint, investor_wallet]

Fields:
  purchase_timestamp:    Unix timestamp at token delivery
  jurisdiction:          US (Rule 144) or NonUS (Reg S)
  holding_period_secs:   15,778,800 (US) or 31,536,000 (NonUS)
  is_locked:             true until elapsed
```

### 7.3 Properties

| Property | Enforcement |
|---|---|
| Cannot be shortened | `holding_period_secs` is immutable — governance cannot reduce |
| Cannot be backdated | `purchase_timestamp` set by `Clock::unix_timestamp` at transaction execution |
| Cannot be overridden | No admin override path. OTCM Protocol cannot unlock early. |
| Per-investor tracking | One HoldingPeriodAccount per investor × mint pair |
| Jurisdiction immutable | Set by Empire at onboarding. Cannot be changed post-delivery. |

### 7.4 Verification

```bash
# Check holding period status for a specific investor-mint pair
curl -s https://api.cedex.market/v1/portfolio \
  -H "Authorization: Bearer <TOKEN>" | jq '.positions[].holding_period'

# On-chain verification
anchor account otcm_transfer_hook HoldingPeriodAccount <PDA_ADDRESS> \
  --provider.cluster mainnet | jq '{
    jurisdiction: .jurisdiction,
    purchase: .purchaseTimestamp,
    holding_secs: .holdingPeriodSecs,
    locked: .isLocked
  }'
```

---

## 8. Investor Eligibility

### 8.1 Accredited Investor Definition (SEC Rule 501)

| Qualification Path | Threshold |
|---|---|
| **Income** | $200,000 individual ($300,000 joint) in each of 2 most recent years with reasonable expectation |
| **Net worth** | $1,000,000+ excluding primary residence |
| **Professional certification** | Series 7, 65, or 82 license holders |
| **Entity** | $5,000,000+ in assets, or all equity owners accredited |
| **Knowledgeable employee** | Of private fund issuer |

### 8.2 Verification by Empire

Empire Stock Transfer performs all accreditation verification. Accepted methods:
- Third-party accreditation letter (valid 90 days)
- Tax return verification (IRS Form W-2, 1099, K-1)
- Account statements (broker-dealer, bank)
- Professional license verification
- Entity documentation (audited financials, formation docs)

### 8.3 Reg S Investor Qualification

Non-US investors must satisfy Reg S requirements:
- Not a "U.S. person" per Reg S §230.902(k)
- Transaction occurs in an "offshore transaction"
- No "directed selling efforts" into the U.S.
- Verified by Empire Stock Transfer

---

## 9. Record Keeping and Audit Trail

### 9.1 Dual Record Architecture

| Record Layer | What | Retention | Regulatory Basis |
|---|---|---|---|
| **On-chain (immutable)** | Every ST22 transfer with all 42 control results, amounts, timestamps, wallet addresses, error codes | Permanent (Solana ledger) | BSA §1010.410; Securities Act |
| **Empire Stock Transfer** | KYC/KYB records, accreditation docs, MSF entries, SAR/CTR filings | 5–7 years per BSA | 31 CFR §1010.410 |
| **OTCM compliance database** | Oracle attestation history, circuit breaker events, AML scores, OFAC screening results | 7 years | BSA + Securities Act |

### 9.2 On-Chain Audit Record

Every successful transfer emits a `TransferValidated` event:

```rust
TransferValidated {
    mint:                Pubkey,
    from:                Pubkey,
    to:                  Pubkey,
    amount:              u64,
    timestamp:           i64,
    all_controls_passed: true,
}
```

Every rejected transfer returns a specific error code identifying which control failed. Both outcomes are recorded on the Solana ledger — immutable and independently verifiable by any party with an RPC connection.

### 9.3 Retention Summary

| Record Type | Retention | Regulatory Basis |
|---|---|---|
| KYC records | 5 years after account closure | BSA |
| KYB records | 5 years after relationship ends | BSA, FinCEN CDD |
| Transaction records | 7 years | Securities Act, IRS |
| Accreditation records | 5 years | Reg D |
| OFAC screening records | 5 years | OFAC regulations |
| SAR filings | 5 years from filing | BSA |
| CTR filings | 5 years | BSA |
| Audit reports | 5 years | BSA |
| Training records | 5 years | BSA |
| On-chain transfer records | **Permanent** | Solana ledger |

---

## 10. Protective Conversion

### 10.1 Trigger Events

Controls 35–38 implement automatic protective conversion — converting Common B shares to common stock upon adverse events, protecting investors even if the issuer fails:

| Trigger | Control | Action | Investor Impact |
|---|---|---|---|
| Issuer bankruptcy filing | PC-35 | Automatic conversion per Certificate of Designation | Investor holds common stock through bankruptcy proceedings |
| SEC enforcement action | PC-36 | Automatic conversion | Investor holds common stock — exits tokenized structure |
| Criminal indictment (officer/director) | PC-36 | Automatic conversion | Same |
| Loss of Empire services | PC-37 | Automatic conversion | Investor holds common stock — custody transfers |
| Material breach of tripartite agreement | PC-38 | Conversion at OTCM + Empire discretion | Case-by-case determination |

### 10.2 Purpose

Protective conversion ensures that investors retain genuine equity ownership (common stock) even if the tokenization infrastructure fails. This is the safety valve that separates Category 1 Model B from Category 2 — the investor is never left holding a token with no underlying claim.

---

## 11. On-Chain Compliance Verification

Auditors and institutional risk teams can independently verify every compliance claim without relying on OTCM's representations.

### 11.1 Verify Transfer Hook Permanently Attached

```bash
solana account <MINT_ADDRESS> --output json | \
  jq '.data.parsed.info.extensions[] | select(.extension == "transferHook")'
# Must return: { "programId": "<OTCM_HOOK_PROGRAM>" }
# This cannot be removed — SPL Token-2022 standard property
```

### 11.2 Verify 1:1 Custody Backing

```bash
curl -s https://api.cedex.market/v1/oracle/<MINT>/custody | jq '{
  common_b_balance: .common_b_balance,
  token_supply: .token_supply,
  ratio: .ratio,
  ed25519_verified: .ed25519_verified,
  discrepancy_detected: .discrepancy_detected
}'
# ratio MUST be 1.0. discrepancy MUST be false.
```

### 11.3 Verify Holding Period Enforcement

```bash
# Check a specific investor's holding status
anchor account otcm_transfer_hook HoldingPeriodAccount <PDA> \
  --provider.cluster mainnet | jq '{
    jurisdiction: .jurisdiction,
    purchase: .purchaseTimestamp,
    holding_secs: .holdingPeriodSecs,
    locked: .isLocked
  }'
# US investor: holding_secs = 15778800. NonUS: 31536000.
```

### 11.4 Verify Global Pool Is Permanently Locked

```bash
# LP supply must be 0
spl-token supply <LP_MINT> --program-id TokenzQdBNbLqP5VEhdkAS6EPFLC1PHnBqCXEpPxuEb
# Expected: 0

# Pool program must be immutable
solana program show <POOL_PROGRAM_ID> | grep "Authority"
# Expected: "Authority: none"
```

### 11.5 Verify OFAC Oracle Is Current

```bash
curl -s https://api.cedex.market/v1/oracle/ofac/status | jq '{
  is_fresh: .is_fresh,
  entry_count: .entry_count,
  last_refresh: .last_refresh
}'
# is_fresh MUST be true. entry_count should be ~12,000+.
```

### 11.6 Verify SecurityConfig Parameters

```bash
anchor account otcm_transfer_hook SecurityConfig <PDA> \
  --provider.cluster mainnet | jq '{
    max_wallet_pct: .maxWalletPercent,
    price_impact_bps: .priceImpactMaxBps,
    circuit_breaker: .circuitBreakerThreshold,
    holding_enabled: .holdingPeriodConfig.enabled,
    paused: .isPaused
  }'
# max_wallet_pct: 499 (4.99%). price_impact: 200 (2%). paused: false.
```

### 11.7 Verify Immutability of Holding Period Constants

```bash
# These values are hard-coded in the program — not adjustable by governance
# An auditor can verify by examining the deployed program bytecode
# or by checking the Certora verification that holding_period_secs
# cannot be reduced below statutory minimums
```

---

## 12. Institutional Due Diligence Checklist

For institutional investors, fund managers, or compliance teams evaluating OTCM Protocol:

### Regulatory

```
[ ] Verify SEC Release No. 33-11412 applies (March 17, 2026)
[ ] Confirm Category 1 Model B alignment (7 requirements — Section 2)
[ ] Verify Empire Stock Transfer §17A registration
[ ] Confirm Reg D / Reg S offering framework
[ ] Review Form D filing status
[ ] Verify no SEC enforcement actions against OTCM (EDGAR query)
[ ] Review OFAC sanctions program (Section 6)
[ ] Review BSA/AML program elements (Section 5)
```

### Custody

```
[ ] Verify Empire holds Common B shares in irrevocable custody
[ ] Verify Ed25519 attestation updating per block (Section 11.2)
[ ] Verify 1:1 backing ratio on-chain
[ ] Confirm zero discrepancy history
[ ] Review protective conversion triggers (Section 10)
```

### Technology

```
[ ] Verify Transfer Hook permanently attached to mint (Section 11.1)
[ ] Verify all 42 controls active (SecurityConfig query)
[ ] Verify Global Pool immutability (Section 11.4)
[ ] Review audit reports (Quantstamp, Halborn, OtterSec, Certora)
[ ] Review 6 Certora formal verification invariants
[ ] Verify holding period enforcement (Section 11.3)
```

### Operational

```
[ ] Review conflict of interest disclosure (COO dual role)
[ ] Verify multi-sig configuration (5-of-9 for upgrades)
[ ] Review incident response procedures
[ ] Verify monitoring and alerting infrastructure
[ ] Review bug bounty program ($100K critical)
```

---

## 13. Regulatory Contact Matrix

| Matter | Contact | Channel |
|---|---|---|
| **Issuer onboarding** | John Morgan, VP Issuer Services | issuers@otcm.io |
| **Compliance inquiries** | Compliance team | compliance@otcm.io |
| **Security vulnerabilities** | Security team | security@otcm.io |
| **SEC / regulatory** | Legal Counsel | legal@otcm.io |
| **Empire Stock Transfer** | Empire compliance team | Through OTCM coordination |
| **Technical / CTO** | Frank Yglesias, CTO | frank@otcm.io |

### SAR Filing

Empire Stock Transfer files SARs with FinCEN per 31 CFR §1010.320. OTCM Protocol provides transaction data and AML analytics to support Empire's filing obligations. SAR filings are confidential — contents are not disclosed to the subject of the report.

### Regulatory Examination Support

In the event of an SEC, FinCEN, or OFAC examination, OTCM Protocol and Empire Stock Transfer cooperate fully. On-chain records are independently verifiable and cannot be altered. Off-chain records are maintained per the retention schedule in Section 9.3.

---

## Related Documentation

- [Smart Contract Reference](Smart-Contract-Reference) — Transfer Hook control implementations
- [Security Model](Security-Model) — Threat model and formal verification
- [Oracle Integration Guide](Oracle-Integration-Guide) — Oracle architecture and fail-safes
- [Issuer Onboarding Guide](Issuer-Onboarding-Guide) — 9-stage issuer process
- [Whitepaper V8 Section 10](Whitepaper-V8) — Regulatory compliance architecture

---

*OTCM Protocol Compliance Integration Guide · V8.0 · March 2026*
