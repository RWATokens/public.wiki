# Empire Stock Transfer Integration

**Qualified Custodian · Sole Investor Onboarding Authority · Ed25519 Attestation · Master Securityholder File**

Deep-dive into the regulatory and technical integration between OTCM Protocol and Empire Stock Transfer — the SEC §17A-registered entity that holds every Common Class B share, verifies every investor, and signs every custody attestation that makes the 42 Transfer Hook controls function.

Empire is not a vendor. Empire is load-bearing infrastructure. Without Empire, no ST22 token can exist.

---

## Table of Contents

1. Empire's Dual Role
2. Regulatory Foundation
3. Custody Architecture
4. Ed25519 Attestation Lifecycle
5. Master Securityholder File
6. Investor Onboarding Flow
7. KYC — Individual Verification
8. KYB — Entity Verification
9. AML and OFAC Screening
10. Wallet Verification (KYW)
11. Accredited Investor Verification
12. Transfer Hook Integration Map
13. Protective Conversion Mechanics
14. Tripartite Agreement Structure
15. Conflict of Interest Disclosure
16. Empire Operational Continuity

---

## 1. Empire's Dual Role

Empire Stock Transfer serves two distinct functions in the OTCM Protocol architecture. Both are mandatory for Category 1 Model B compliance. Neither can be replaced by OTCM Protocol or any other platform component.

| Role | Scope | Regulatory Basis | Replaceable? |
|---|---|---|---|
| **Qualified Custodian** | Holds all Common Class B shares in irrevocable, perpetual custody. Signs Ed25519 attestations every Solana block (~400ms). Maintains authoritative share count. | SEC Exchange Act §17A | No — custody must be §17A-registered entity |
| **Sole Investor Onboarding Authority** | Performs all KYC (individuals), KYB (entities), AML (Chainalysis KYT + TRM Labs), OFAC/SDN screening, accreditation verification, and wallet registration. | BSA CIP (31 CFR §1020.220), FinCEN CDD Rule, Reg D Rule 501 | No — OTCM does not perform onboarding |

**Why this architecture exists:** Category 1 Model B requires that investor verification and custody are performed by a regulated entity with §17A obligations — not by the platform operator. If OTCM Protocol performed investor onboarding, the architecture would be Category 2 (third-party sponsored) with counterparty risk. Empire's independence is the structural guarantee that eliminates counterparty risk.

### What OTCM Protocol Does NOT Do

| Function | Performed By | OTCM Role |
|---|---|---|
| Hold investor assets | Empire Stock Transfer | None — OTCM holds no shares |
| Verify investor identity | Empire Stock Transfer | Portal routes to Empire dashboard |
| Store KYC/KYB documents | Empire Stock Transfer | OTCM has no access to investor PII |
| File SARs with FinCEN | Empire Stock Transfer | OTCM provides transaction analytics |
| Make accreditation determinations | Empire Stock Transfer | OTCM enforces via Transfer Hook (Control 12) |
| Maintain shareholder records | Empire Stock Transfer (MSF) | Solana blockchain serves as notification layer |

---

## 2. Regulatory Foundation

### Empire's Registrations

| Registration | Authority | Since | Scope |
|---|---|---|---|
| **Transfer Agent** | SEC, Exchange Act §17A | 2006 | Shareholder record maintenance, proxy distribution, dividend disbursement, ownership transfer |
| **Qualified Custodian** | SEC custody requirements | Operating | Irrevocable custody of securities on behalf of beneficial owners |

### Regulatory Obligations

| Requirement | CFR Reference | Implementation |
|---|---|---|
| Customer Identification Program (CIP) | 31 CFR §1020.220 | Four-pillar identity verification at onboarding |
| Customer Due Diligence (CDD) | 31 CFR §1010.210 | Risk-based assessment at onboarding + ongoing |
| Beneficial Ownership | 31 CFR §1010.230 | UBO identification at ≥25% for entities |
| Suspicious Activity Reports (SARs) | 31 CFR §1010.320 | Filing for transactions ≥$5,000 meeting BSA criteria |
| Currency Transaction Reports (CTRs) | 31 CFR §1010.311 | Filing for fiat transactions ≥$10,000 |
| Recordkeeping | 31 CFR §1010.410 | 5-year retention for KYC/KYB/AML records |
| OFAC Screening | Executive Orders + 31 CFR Parts 500–598 | Real-time SDN screening at onboarding + hourly refresh |
| Transfer Agent Rules | 17 CFR §§240.17Ad-1 through 17Ad-22 | Timely processing, recordkeeping, safeguarding |

### Empire's Credentials

| Attribute | Detail |
|---|---|
| SEC registration | Section 17A of the Securities Exchange Act of 1934 |
| Operating since | 2006 |
| Companies served | 530+ publicly traded companies |
| Geographic scope | Operations across 5 continents |
| DLT integration | Master Securityholder File with blockchain notification layer (Category 1 Model B) |

---

## 3. Custody Architecture

### Custody Flow

```
ISSUER
  │
  ├─ Board resolution authorizing Common B creation
  ├─ Certificate of Designation filed with Secretary of State
  │
  ▼
EMPIRE STOCK TRANSFER — IRREVOCABLE CUSTODY
  │
  ├─ Common B shares deposited
  ├─ CUSIP assigned to share class
  ├─ Shares recorded in Master Securityholder File
  ├─ Ed25519 attestation key activated
  ├─ Oracle relay begins publishing per-block attestations
  │
  ▼
ON-CHAIN (Solana)
  │
  ├─ CustodyOracle PDA created: [b"custody-oracle", mint]
  ├─ Empire Ed25519 public key registered
  ├─ Attestation: common_b_balance ≥ token_supply (every ~400ms)
  │
  ▼
TRANSFER HOOK — Control 1
  │
  └─ Every ST22 transfer: verify supply ≤ custodied shares
     └─ Discrepancy → Error 6001 → ALL transfers halt
```

### Custody Properties

| Property | Specification |
|---|---|
| **Custody type** | Irrevocable — shares cannot be withdrawn by the issuer |
| **Duration** | Perpetual — no expiration, no termination by issuer |
| **Custodian independence** | Empire is an independent entity — not owned by OTCM Protocol |
| **Segregation** | Common B shares segregated per issuer — no commingling |
| **Insurance** | Per Empire's §17A insurance requirements |
| **Audit** | Quarterly independent custody audit published on-chain |
| **CUSIP** | Each Common B share class receives a unique CUSIP identifier |
| **Attestation** | Ed25519 signed per Solana block (~400ms) |

### What "Irrevocable" Means

Once Common B shares are deposited with Empire, the issuer cannot withdraw them. This is not a policy — it is a contractual commitment in the tripartite agreement. The only way shares leave custody is through protective conversion (Controls 35–38), which converts them to common stock delivered to shareholders — not returned to the issuer.

This irrevocability is what makes the 1:1 backing guarantee credible. If the issuer could withdraw shares at any time, the custody attestation would be meaningless — the issuer could empty the custody account and leave token holders with worthless tokens. Irrevocable custody eliminates this attack vector by design.

---

## 4. Ed25519 Attestation Lifecycle

### How It Works

Empire Stock Transfer signs a custody balance attestation on every Solana block (~400ms). The signed payload is submitted to the on-chain CustodyOracle account by the OTCM relay service. The Transfer Hook reads this account on every ST22 transfer (Control 1).

### Attestation Payload

```
┌──────────────────────────────────────────────────────┐
│              Ed25519 SIGNED PAYLOAD (64 bytes)        │
├──────────────────────────────────────────────────────┤
│  mint:              Pubkey     (32 bytes)             │
│  common_b_balance:  u64        ( 8 bytes)             │
│  token_supply:      u64        ( 8 bytes)             │
│  slot:              u64        ( 8 bytes)             │
│  timestamp:         i64        ( 8 bytes)             │
├──────────────────────────────────────────────────────┤
│  SIGNED BY: Empire Ed25519 private key (HSM-backed)  │
│  VERIFIED BY: Solana Ed25519 precompile (~120 CU)    │
└──────────────────────────────────────────────────────┘
```

### Attestation Lifecycle

```
1. EMPIRE INTERNAL
   Empire custody system calculates current Common B share count
   per issuer (per mint). System runs continuously.

2. EMPIRE SIGNS
   Empire HSM signs the 64-byte payload with Ed25519 private key.
   One signature per mint per Solana block.

3. RELAY TRANSMITS
   OTCM relay service fetches signed attestation from Empire API.
   Relay submits update_custody_oracle transaction to Solana.

4. ON-CHAIN VERIFICATION
   otcm_oracle_aggregator program:
   ├─ Verifies Ed25519 signature via Solana precompile
   ├─ Verifies slot is current (≤1 slot old)
   ├─ Updates CustodyOracle account state
   └─ If common_b_balance < token_supply:
      └─ Sets discrepancy_detected = true
      └─ Emits CustodyDiscrepancyDetected event

5. TRANSFER HOOK READS (every transfer)
   Control 1:
   ├─ Is oracle valid? (Ed25519 verified)
   ├─ Is oracle fresh? (≤1 slot)
   ├─ supply ≤ balance? (zero tolerance)
   └─ Any discrepancy? (halt if true)
```

### Attestation Security Properties

| Property | Mechanism |
|---|---|
| **Authentication** | Ed25519 — only Empire's HSM-backed private key can produce valid signatures |
| **Freshness** | Slot number in payload — stale attestations rejected (>1 slot = Error 6002) |
| **Replay prevention** | Slot + timestamp — captured attestations cannot be replayed in future blocks |
| **Tamper detection** | Signature covers all payload fields — any modification invalidates signature |
| **Independence** | Empire signs — OTCM relay transmits — Solana verifies. No single entity controls all three. |
| **Public verifiability** | Empire's public key is registered on-chain. Anyone can verify attestation signatures independently. |

### Key Lifecycle

| Phase | Process |
|---|---|
| **Key generation** | Empire generates Ed25519 keypair on HSM (hardware security module) |
| **Key registration** | Empire public key registered in CustodyOracle account at oracle initialization |
| **Key usage** | Empire signs every attestation with private key. Relay submits. Solana verifies with registered public key. |
| **Key rotation** | Empire generates new keypair → communicates new public key to OTCM → governance proposal to update on-chain → 48h timelock → 3-of-5 multi-sig executes → old key deauthorized |
| **Key compromise** | Immediate: halt all transfers (Control 42). Empire revokes key. New key registered. 2-of-3 oracle consensus before resume. |

### 2-of-3 Oracle Consensus

For discrepancy resolution and post-halt resume, 2-of-3 independent sources must agree:

| Source | Type | Authority |
|---|---|---|
| **Primary** | Empire Ed25519 per-block attestation | Authoritative — Empire holds the shares |
| **Secondary** | OTCM internal verification node | Cross-references Empire data against on-chain supply |
| **Tertiary** | Quarterly third-party audit (published on-chain) | Independent institutional confirmation |

### Production Record

Zero discrepancy events across 3 beta issuers (GROO, GRLF, MSPC) and $7M+ in processed liquidity. The 1:1 backing ratio has been maintained at every block with zero exceptions. This record reflects the integrity of Empire's custody operations and the reliability of the attestation architecture.

---

## 5. Master Securityholder File

### What Is the MSF?

The Master Securityholder File is the authoritative, legally binding record of all Common Class B share ownership. Maintained by Empire Stock Transfer. It IS the official shareholder register for all ST22-backed securities.

Under Category 1 Model B, the Solana blockchain serves as the operational notification layer — not the legal record of ownership. Empire's MSF is the legal record. The blockchain notifies Empire of transfers, and Empire updates the MSF accordingly.

### Legal Basis

Every ST22 transfer on CEDEX constitutes an effective entitlement order under UCC Article 8 (§8-102(a)(8)), triggering an update to the MSF. Wyoming Digital Asset Statute (W.S. 34-29-101) provides additional statutory support for DLT-based securities ownership records.

### MSF Update Flow

```
INVESTOR A sells ST22 tokens to INVESTOR B on CEDEX
  │
  ▼
SOLANA: Token-2022 transfer executes (with Transfer Hook — 42 controls pass)
  │
  ├─ TransferValidated event emitted on-chain
  │
  ▼
EMPIRE NOTIFICATION LAYER
  │
  ├─ OTCM backend detects TransferValidated event
  ├─ Constructs UCC Article 8 entitlement order
  ├─ Submits to Empire MSF API
  │
  ▼
EMPIRE STOCK TRANSFER
  │
  ├─ Validates entitlement order
  ├─ Updates Master Securityholder File:
  │    Investor A: balance decreased by transfer amount
  │    Investor B: balance increased by transfer amount
  ├─ Confirms update
  │
  ▼
MSF STATE NOW REFLECTS ON-CHAIN STATE
  │
  └─ Next custody attestation (≤400ms) reflects updated balances
```

### MSF Data Architecture

| Field | Description | Source |
|---|---|---|
| **Investor legal name** | Full name as verified during KYC/KYB | Empire CIP |
| **Investor wallet address** | Solana wallet linked to verified identity | Empire KYW |
| **Mint address** | ST22 token mint (Common B share class) | OTCM mint creation |
| **Share balance** | Number of Common B shares held | On-chain balance (authoritative) |
| **CUSIP** | Securities identifier for the Common B class | Empire CUSIP assignment |
| **Jurisdiction** | US (Reg D) or NonUS (Reg S) | Empire onboarding determination |
| **Accreditation status** | Verified accredited / non-US person | Empire verification |
| **KYC expiry** | Date KYC verification expires | Empire records |
| **Holding period start** | Date tokens were delivered | On-chain HoldingPeriodAccount |

---

## 6. Investor Onboarding Flow

### End-to-End Process

```
INVESTOR visits portal.otcm.io
  │
  ├─ Selects issuer / ST22 offering
  ├─ OTCM Portal routes to Empire Stock Transfer verification dashboard
  │
  ▼
EMPIRE VERIFICATION (sole onboarding authority)
  │
  ├─ Step 1: Identity verification (KYC or KYB)
  │    ├─ Individual: government ID, address, SSN/passport
  │    └─ Entity: formation docs, UBO identification, EIN
  │
  ├─ Step 2: Accreditation verification
  │    ├─ US: income ($200K+/$300K joint) or net worth ($1M+) or professional cert
  │    └─ NonUS: non-US person verification under Reg S
  │
  ├─ Step 3: AML screening
  │    ├─ Chainalysis KYT wallet risk score
  │    └─ TRM Labs behavioral analysis
  │    └─ Score 0–30: approve | 31–70: enhanced review | 71–100: reject
  │
  ├─ Step 4: OFAC/SDN screening
  │    ├─ Layer 1: exact wallet address match
  │    ├─ Layer 2: fuzzy entity name match
  │    └─ Layer 3: 2-hop transaction graph clustering
  │
  ├─ Step 5: Wallet verification (KYW)
  │    ├─ Investor provides Solana wallet address
  │    ├─ Empire sends Ed25519 signature challenge
  │    ├─ Investor signs with wallet private key
  │    └─ Empire registers wallet in MSF + Transfer Hook whitelist
  │
  ▼
EMPIRE DETERMINATION
  │
  ├─ APPROVED → investor can participate in ST22 offering
  │    ├─ Wallet added to Empire's verified registry
  │    ├─ On-chain: wallet whitelisted for Transfer Hook Controls 7–14
  │    └─ Investor proceeds to stablecoin purchase (USDC/PYUSD)
  │
  ├─ ENHANCED REVIEW → additional documentation required
  │    └─ AML score 31–70 triggers manual review (24h SLA)
  │
  └─ REJECTED → investor cannot participate
       ├─ AML score 71–100 → wallet blocked
       ├─ OFAC match → wallet permanently blocked
       └─ KYC failure → may reapply with correct documentation
```

---

## 7. KYC — Individual Verification

Empire Stock Transfer performs all individual identity verification per BSA CIP requirements (31 CFR §1020.220).

### Required Information

| Field | Required | Verification Method |
|---|---|---|
| Full legal name | Yes | Government-issued photo ID |
| Date of birth | Yes | Government ID match |
| Residential address | Yes (no P.O. boxes) | Utility bill or bank statement (<90 days) |
| SSN/TIN (US persons) | Yes | Database verification (LexisNexis or equivalent) |
| Passport number (non-US) | Yes | Document verification + country of issuance |
| Email address | Yes | Email confirmation |
| Phone number | Yes | SMS verification |
| Solana wallet address | Yes | Ed25519 signature challenge (KYW) |

### Accepted Documents

| Document Type | US Persons | Non-US Persons |
|---|---|---|
| Government-issued photo ID | Driver's license, state ID, passport | Passport (required) |
| Address proof | Utility bill, bank statement (<90 days) | Same |
| Liveness verification | Biometric selfie match | Same |

### Re-Verification

KYC is not one-time. Empire re-verifies investors periodically and on trigger events:

| Trigger | Action |
|---|---|
| KYC expiry (annual) | Re-verification required — Transfer Hook Control 14 blocks expired KYC |
| Material change (name, address, citizenship) | Update required — investor provides new documentation |
| AML score change (crosses threshold) | Automatic re-review by Empire compliance |
| OFAC SDN list update | Re-screening on every transfer (Controls 8–10) |
| Unusual transaction pattern | Enhanced review triggered by platform analytics |

---

## 8. KYB — Entity Verification

For corporate, fund, trust, and other non-individual investors. Per FinCEN Beneficial Ownership Rule (31 CFR §1010.230).

### Required Information

| Field | Required | Verification Method |
|---|---|---|
| Legal entity name | Yes | Formation documents |
| DBA names | If applicable | State registration |
| Principal business address | Yes | Business utility bill or lease |
| EIN/TIN | Yes | IRS confirmation letter |
| State/country of formation | Yes | Articles of incorporation/organization |
| Entity type | Yes | Formation documents |
| Authorized signatories | Yes | Board resolution or operating agreement |
| Ultimate Beneficial Owners (≥25%) | Yes | UBO declaration + identity verification per KYC |

### UBO Requirements

Every individual who directly or indirectly owns ≥25% of the entity must be identified and verified through the same KYC process as individual investors. This includes government-issued ID, residential address, and SSN/passport.

---

## 9. AML and OFAC Screening

### AML — Dual-Provider Architecture

Empire integrates two independent blockchain analytics providers. The higher score determines disposition.

| Provider | Capabilities | Integration |
|---|---|---|
| **Chainalysis KYT** | Industry standard. Widest entity coverage. Law enforcement data. | REST API per-wallet |
| **TRM Labs** | 200+ behavioral features. Strong emerging threat detection. | REST API per-wallet |

### AML Risk Disposition

| Score | Tier | Onboarding | Trading | SAR Trigger |
|---|---|---|---|---|
| 0–30 | Low risk | Approved | Transfer Hook approves | No |
| 31–70 | Medium risk | Enhanced review (24h) | Approved but flagged — compliance reviews within 24h | If investigation confirms suspicious activity |
| 71–100 | High risk | Rejected | Transfer Hook rejects (Error 6006) | Yes — SAR filed if ≥$5,000 |

### OFAC — Three-Layer Screening

| Layer | Method | Catches |
|---|---|---|
| **1: Exact address** | Direct Solana wallet match against SDN addresses | Directly sanctioned wallets |
| **2: Fuzzy entity** | Entity name/alias matching via Chainalysis entity resolution | Slight name variations ("ACME Corp" vs "ACME Corporation LLC") |
| **3: 2-hop clustering** | Transaction graph analysis — wallets within 2 degrees of SDN entities | Proxy wallet strategies, indirect funding paths |

### Continuous vs. Onboarding Screening

| Checkpoint | When | Performed By |
|---|---|---|
| **Onboarding** | Once — at initial verification | Empire Stock Transfer |
| **Every transfer** | Continuous — on every ST22 transfer | Transfer Hook Controls 8–10 (on-chain) |
| **SDN list refresh** | Hourly + emergency push | OTCM OFAC oracle indexer |

A wallet that was clean at onboarding but later added to the SDN list is blocked immediately on its next transfer attempt. This continuous re-screening is architecturally impossible in an application-layer compliance system — the Transfer Hook enforces it at the Solana runtime level.

---

## 10. Wallet Verification (KYW)

### Purpose

Every Solana wallet that will hold ST22 tokens must be cryptographically linked to a verified identity in Empire's Master Securityholder File. Unregistered wallets cannot receive ST22 tokens — the Transfer Hook rejects all transfers to unverified wallets (Control 15).

### Verification Process

```
1. Investor provides Solana wallet address to Empire during onboarding

2. Empire sends Ed25519 signature challenge:
   "EMPIRE-KYW-{timestamp}-{random_nonce}"

3. Investor signs the challenge with their wallet's private key
   (proving they control the wallet)

4. Empire verifies the signature matches the provided wallet address

5. Empire registers the wallet in:
   ├─ Master Securityholder File (legal record)
   └─ Transfer Hook whitelist (on-chain enforcement)

6. Wallet can now receive ST22 tokens
```

### One Wallet Per Identity

Each verified identity is linked to a specific Solana wallet address. If an investor needs to change wallets (e.g., lost key, hardware wallet upgrade), they must re-verify with Empire, and the old wallet is deregistered.

---

## 11. Accredited Investor Verification

### US Persons — SEC Rule 501

Empire verifies accreditation using one of these qualification paths:

| Path | Threshold | Accepted Documentation |
|---|---|---|
| **Income** | $200,000 individual ($300,000 joint) in each of 2 most recent years | IRS W-2, 1099, K-1, tax returns |
| **Net worth** | $1,000,000+ excluding primary residence | Broker statements, bank statements, property appraisals |
| **Professional certification** | Series 7, 65, or 82 license | FINRA BrokerCheck verification |
| **Entity** | $5,000,000+ in assets, or all equity owners accredited | Audited financials, formation documents |
| **Knowledgeable employee** | Of the private fund issuer | Employer certification |
| **Third-party letter** | Valid for 90 days | CPA, attorney, registered broker-dealer, or investment advisor letter |

### Non-US Persons — Reg S

Empire verifies that the investor is not a "U.S. person" per Reg S §230.902(k):

- Not a natural person resident in the United States
- Not a partnership or corporation organized under US law
- Not an estate or trust with a US executor, administrator, or trustee
- Transaction occurs in an "offshore transaction"

### On-Chain Enforcement

Empire's verification determination is reflected on-chain. Transfer Hook Controls 12–14 check the investor's status on every transfer. If accreditation lapses or KYC expires, transfers are blocked until re-verification.

---

## 12. Transfer Hook Integration Map

Every Transfer Hook control that depends on Empire data:

| Control | Empire Data Source | Update Frequency | Error on Failure |
|---|---|---|---|
| **1–6 (Custody)** | Ed25519 custody attestation | Every block (~400ms) | 6001/6002 |
| **7 (KYC Status)** | Empire verified investor registry | At onboarding + re-verification | 6003 |
| **8 (Accreditation)** | Empire accreditation determination | At onboarding + annual refresh | 6003 |
| **9 (AML)** | Chainalysis + TRM via Empire integration | Per transfer (cached 6h) | 6006 |
| **10 (Identity)** | Empire CIP verification | At onboarding | 6003 |
| **11 (Jurisdiction)** | Empire Reg D/Reg S determination | At onboarding | 6003 |
| **12 (Age)** | Empire DOB verification | At onboarding | 6003 |
| **13 (Classification)** | Empire investor type classification | At onboarding | 6003 |
| **14 (Expiry)** | Empire KYC expiry date | Continuous — blocks expired | 6003 |
| **15 (Wallet)** | Empire MSF wallet registration | At KYW + wallet changes | 6004 |
| **24 (Holding Period)** | Empire jurisdiction flag (US/NonUS) | Set at onboarding — immutable | 6024 |
| **30–34 (OFAC)** | Empire onboarding + OTCM oracle (continuous) | Hourly refresh + per-transfer | 6003–6005 |
| **35–38 (Protective Conversion)** | Empire custody records + adverse event triggers | Event-driven | 6008 |

### Data Flow Summary

```
EMPIRE STOCK TRANSFER
  │
  ├──── Custody balance ────────► CustodyOracle (on-chain, per block)
  │                                  └─► Control 1 reads per transfer
  │
  ├──── Investor registry ──────► Controls 7–14 read per transfer
  │     (KYC, KYB, accreditation,     (whitelist + status checks)
  │      jurisdiction, wallet)
  │
  ├──── AML scoring ────────────► AMLOracle (on-chain, cached 6h)
  │     (via Chainalysis + TRM)       └─► Control 9 reads per transfer
  │
  ├──── OFAC screening ─────────► OFACOracle (on-chain, hourly)
  │     (onboarding + continuous)      └─► Controls 30–34 per transfer
  │
  └──── Adverse event triggers ─► Controls 35–38 (protective conversion)
        (bankruptcy, enforcement,
         loss of services)
```

---

## 13. Protective Conversion Mechanics

Controls 35–38 implement automatic conversion of Common B shares to common stock upon defined adverse events — protecting investors even if the issuer or OTCM Protocol fails.

### Trigger Events

| Control | Trigger | Detection | Action |
|---|---|---|---|
| **PC-35** | Issuer bankruptcy filing | EDGAR 8-K detection (Layer 9) + manual notification | Common B automatically converts to common stock per Certificate of Designation |
| **PC-36** | SEC enforcement action or criminal indictment of officer/director | EDGAR 8-K detection + SEC notification | Same — automatic conversion |
| **PC-37** | Loss of Empire Stock Transfer services | Empire notification + operational detection | Same — custody transfers to successor entity |
| **PC-38** | Material breach of tripartite agreement | Determination by OTCM + Empire | Conversion at discretion of non-breaching parties |

### Conversion Mechanics

```
TRIGGER EVENT DETECTED
  │
  ├─ On-chain: Controls 35–38 activate
  │    └─ ST22 transfers for affected mint halted (preventive)
  │
  ├─ Off-chain: Empire initiates conversion process
  │    ├─ Empire updates MSF: Common B shares → Common A shares
  │    ├─ Investors now hold common stock (not tokenized)
  │    ├─ Standard transfer agent processes apply
  │    └─ Investors can exercise shareholder rights directly
  │
  └─ Result: investor equity claim survives issuer distress
     regardless of blockchain infrastructure status
```

### Why This Matters

Protective conversion is the safety valve separating Category 1 Model B from Category 2. In a Category 2 architecture, if the platform fails, investors may be left holding tokens with no underlying claim. In Category 1, protective conversion ensures investors retain genuine equity ownership (common stock held at Empire) even if OTCM Protocol, CEDEX, and the entire Solana blockchain ceased to exist.

---

## 14. Tripartite Agreement Structure

### Three Parties

| Party | Responsibilities |
|---|---|
| **Issuer** | Board resolution, Certificate of Designation, share deposit, ongoing SEC reporting, cooperation with regulatory inquiries |
| **OTCM Protocol** | Technical infrastructure (ST22 minting, Transfer Hook, CEDEX, oracle relays), platform operations, compliance monitoring |
| **Empire Stock Transfer** | Irrevocable custody, investor onboarding (KYC/KYB/AML/OFAC), MSF maintenance, Ed25519 attestation, regulatory compliance |

### Key Terms

| Term | Detail |
|---|---|
| **Custody** | Irrevocable, perpetual. Empire cannot release shares to issuer. |
| **Attestation** | Empire authorizes Ed25519 signing per Solana block |
| **Fee structure** | 5% of all ST22 transactions (distribution per fee config) |
| **Onboarding authority** | Empire is sole investor onboarding authority — non-negotiable |
| **Data handling** | Investor PII stays at Empire. OTCM receives verification status only. |
| **Termination** | Triggers protective conversion (Control 37). No unilateral termination without investor protection. |
| **Dispute resolution** | Governed by the State of Wyoming |
| **Duration** | Co-terminous with ST22 token existence. No expiration. |

---

## 15. Conflict of Interest Disclosure

**Patrick Mokros serves as both OTCM Protocol COO and President of Empire Stock Transfer.** This dual role is fully disclosed.

### Disclosure Framework

| Aspect | Handling |
|---|---|
| **Public disclosure** | Disclosed in all SEC filings (10-K, 10-Q, 8-K), whitepaper, pitch deck, and legal documents |
| **Related party transactions** | All transactions between OTCM Protocol and Empire automatically classified as related party transactions |
| **Approval requirement** | Material Empire-related decisions require Audit Committee review per OTCM Related Party Policy |
| **Fee arrangements** | Standard custody and onboarding fees — modified fee arrangements require CEO/Compliance Officer approval |
| **Equity/partnership arrangements** | Require Full Board approval |

### Why the Dual Role Exists

The dual role provides an operational advantage: direct coordination between platform operations (OTCM) and custody/onboarding operations (Empire) without inter-company communication latency. For a platform that requires per-block custody attestation (~400ms), this tight integration is architecturally valuable.

The conflict is managed through disclosure, governance controls, and the structural independence of Empire's §17A regulatory obligations — Empire's regulatory duties to its registered companies exist independently of any OTCM relationship.

---

## 16. Empire Operational Continuity

### What Happens If Empire Services Are Disrupted?

| Scenario | Impact | Resolution |
|---|---|---|
| **Empire API temporary outage** | Custody relay stops updating → oracle stales → Error 6002 after 1 slot | Transfers halt automatically. Resume when API recovers. |
| **Empire API extended outage (>24h)** | All ST22 transfers halted | P0 incident. Direct Empire coordination. Backup attestation from quarterly audit data. |
| **Empire business disruption** | Control 37 trigger — protective conversion | Common B converts to common stock. Investors hold equity at successor entity. |
| **Empire regulatory action** | Control 36 trigger — protective conversion | Same — conversion protects investors. |
| **Empire key compromise** | False attestations possible | Immediate Control 42 freeze. Empire revokes key. New key registered. 2-of-3 consensus before resume. |

### Successor Custodian

If Empire Stock Transfer ceases operations or loses §17A registration, the tripartite agreement requires designation of a successor transfer agent/custodian. Common B shares transfer to the successor, and the MSF transfers with them. Investors retain equity ownership throughout the transition.

The protective conversion mechanism (Control 37) activates automatically, converting tokenized Common B shares to standard common stock — ensuring investor rights are protected even during the transition period when no custody attestation is available.

---

## Related Documentation

- Oracle Integration Guide — Ed25519 relay service implementation, custody oracle architecture
- Issuer Onboarding Guide — 9-stage process including Empire custody and share deposit
- Compliance Integration Guide — BSA/AML program, OFAC sanctions, regulatory mapping
- Smart Contract Reference — CustodyOracle account schema, Control 1 implementation
- Security Model — Key compromise scenarios, oracle fail-safe design
- Whitepaper V8 Section 6 — Oracle Network architecture

---

*OTCM Protocol — Empire Stock Transfer Integration · V8.0 · March 2026*
