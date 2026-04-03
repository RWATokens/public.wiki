# OTCM Protocol Issuer Onboarding Technical Guide

**Common Class B Tokenization · 9 Stages · Board Resolution to CEDEX Trading**

Complete technical guide for OTC Microcap companies and foreign exchange issuers tokenizing equity through the OTCM Protocol ST22 Digital Securities platform. Covers corporate prerequisites, Empire Stock Transfer custody, on-chain token creation, offering mechanics, and secondary market activation.

---

## Table of Contents

1. Overview
2. Prerequisites
3. Stage 1 — Application
4. Stage 2 — Due Diligence
5. Stage 3 — Legal Documentation
6. Stage 4 — Empire Custody Agreement
7. Stage 5 — Share Deposit
8. Stage 6 — Reg D / Reg S Filing
9. Stage 7 — Token Minting
10. Stage 8 — CEDEX Listing
11. Stage 9 — Live Trading
12. Post-Launch Operations
13. Costs and Timeline
14. Technical Requirements for Issuer Counsel
15. Frequently Asked Questions

---

## 1. Overview

### What Happens

An OTC Microcap company authorizes Common Class B shares, deposits them with Empire Stock Transfer under irrevocable custody, and OTCM Protocol mints 1:1 ST22 Digital Securities tokens on Solana. The tokens trade 24/7 on CEDEX (cedex.market) with all 42 Transfer Hook security controls enforced on every trade.

### What Issuers Provide

| Issuer Responsibility | OTCM/Empire Responsibility |
|---|---|
| Board resolution authorizing Common B | Due diligence review |
| Certificate of Designation (filed with state) | Technical tokenization infrastructure |
| Share deposit to Empire custody | 42 Transfer Hook controls deployed |
| Reg D / Reg S offering documents | CEDEX listing and Global Pool seeding |
| Ongoing SEC reporting (10-K, 10-Q) | Real-time custody oracle, compliance monitoring |

### What Issuers Do NOT Provide

Issuers do not need blockchain expertise, smart contract development capability, market makers, liquidity providers, or exchange listing fees. The OTCM platform handles all technical infrastructure. Issuers provide the corporate authorization and securities — OTCM provides the technology.

### End-to-End Flow

```
Board Resolution → Certificate of Designation → Empire Custody Deposit
  → CUSIP Assignment → Oracle Integration → ST22 Mint Creation
  → Transfer Hook Attached (IRREVERSIBLE) → SecurityConfig Initialized
  → Reg D / Reg S Offering → Empire Investor Onboarding (KYC/KYB/AML)
  → Stablecoin Settlement (USDC/PYUSD) → Token Delivery
  → Holding Period Enforcement (Control 24)
  → CEDEX Pool Creation (protocol-controlled, LP burned)
  → 24/7 Secondary Trading on cedex.market
```

---

## 2. Prerequisites

### Corporate Prerequisites

| Requirement | Detail | Who Prepares |
|---|---|---|
| **Active corporate entity** | Must be in good standing with state of incorporation | Issuer |
| **Board of Directors** | Authorized to approve Common B share creation | Issuer |
| **Certificate of Incorporation** | Current with Secretary of State | Issuer counsel |
| **SEC reporting** (if applicable) | Current 10-K / 10-Q filings (not required for all tiers) | Issuer |
| **Transfer agent relationship** | Empire Stock Transfer engagement | OTCM coordinates |
| **No disqualifying events** | Bad actor check per Reg D Rule 506(d) | Legal Counsel reviews |

### What Issuer Counsel Needs to Prepare

| Document | Purpose | Filed With |
|---|---|---|
| **Board Resolution** | Authorizes creation and issuance of Common Class B shares | Corporate records |
| **Certificate of Designation** | Specifies Common B shareholder rights: voting, dividends, liquidation participation, conversion | Secretary of State of issuer's jurisdiction of incorporation |
| **Shareholder Approval** (if required) | Approval for new share class creation per articles of incorporation | Corporate records |
| **Tripartite Agreement** | Issuer + OTCM Protocol + Empire Stock Transfer custody and service agreement | All three parties |
| **Reg D / Reg S offering documents** | Subscription agreement, investor questionnaire, risk disclosures | SEC (Form D within 15 days of first sale) |

### Technical Prerequisites (OTCM Provides)

| Component | Status at Onboarding |
|---|---|
| Solana Mainnet-Beta programs | Deployed and audited |
| Transfer Hook program | Live — 42 controls operational |
| Empire custody oracle | Ed25519 attestation active (~400ms) |
| CEDEX trading venue | Live at cedex.market |
| Global Unified CEDEX Liquidity Pool | Funded, LP burned, permanently locked |
| Investor onboarding portal | Empire Stock Transfer dashboard active |

---

## 3. Stage 1 — Application

### Process

Issuer submits application via the OTCM Issuer Portal.

**Portal:** otcm.io/issuers

### Application Information Required

| Field | Example | Purpose |
|---|---|---|
| Company legal name | ACME Corporation | Issuer identification |
| State of incorporation | Delaware | Determines Certificate of Designation filing jurisdiction |
| CIK number (if SEC reporting) | 0001234567 | EDGAR data integration for Layer 9 IDOS |
| OTC tier (if applicable) | OTCQB / OTCID / Expert Market | Market context |
| Authorized shares | 100,000,000 Common | Capital structure review |
| Proposed Common B authorization | 10,000,000 Common Class B | Tokenization scope |
| Primary contact | CEO / CFO / General Counsel | Onboarding coordination |
| Issuer website | acme-corp.com | Due diligence |

### OTCM Response

Application acknowledged within 2 business days. VP Issuer Services (John Morgan) assigned as primary contact. Due diligence process initiated.

---

## 4. Stage 2 — Due Diligence

### OTCM Due Diligence Scope

| Diligence Area | What OTCM Reviews | Source |
|---|---|---|
| **Corporate standing** | Good standing confirmation, articles of incorporation, bylaws | Secretary of State records |
| **SEC filings** (if reporting) | 10-K, 10-Q current status, any delinquency, EDGAR filing history | SEC EDGAR (Layer 9 IDOS scoring) |
| **Shareholder structure** | Outstanding shares, beneficial ownership, control persons | Transfer agent records |
| **Officers and directors** | Identity verification, background, bad actor check per Rule 506(d) | SEC EDGAR, public records |
| **OTC Markets status** | Current tier, 15c2-11 compliance, Caveat Emptor flags | OTC Markets Group |
| **Litigation / enforcement** | Pending SEC actions, ongoing litigation | PACER, SEC EDGAR, public records |
| **Financial condition** | Going concern opinions, auditor status | Most recent 10-K / audited financials |

### IDOS Score (Layer 9)

The Predictive AI Module generates an IDOS (Issuer Distress and Opportunity Score) for each applicant, scoring tokenization readiness across EDGAR filing data, OTC Markets tier status, market maker presence, trading volume, and shareholder concentration. The score informs onboarding priority — it does not determine eligibility.

### Due Diligence Timeline

Typical: 5–10 business days. Complex situations (pending enforcement, going concern, disputed shareholder records): 15–30 business days.

### Outcome

| Result | Next Step |
|---|---|
| **Approved** | Proceed to Stage 3 — Legal Documentation |
| **Conditionally approved** | Specific issues identified for remediation. Re-review upon resolution. |
| **Declined** | Written explanation provided. May re-apply after conditions addressed. |

---

## 5. Stage 3 — Legal Documentation

### Documents Required

#### 5.1 Board Resolution

The issuer's Board of Directors passes a resolution authorizing:
- Creation of Common Class B share class
- Deposit of Common B shares with Empire Stock Transfer under irrevocable custody
- Tokenization of Common B shares as ST22 Digital Securities via OTCM Protocol
- Appointment of Empire Stock Transfer as qualified custodian for Common B shares
- Authorization of Reg D (US accredited) and Reg S (non-US) offering

The board resolution is a corporate action of the issuer — not an OTCM document. OTCM provides a template; issuer counsel customizes for the issuer's specific corporate governance requirements.

#### 5.2 Certificate of Designation

Filed with the Secretary of State of the **issuer's jurisdiction of incorporation** (not Wyoming — Wyoming is OTCM Protocol's governing law, not the issuer's).

The Certificate of Designation specifies:

| Term | Issuer Decision | Example |
|---|---|---|
| **Voting rights** | Per share or aggregate | 1 vote per Common B share |
| **Dividend rights** | Pari passu with Common A, or specified | Equal to Common A dividends |
| **Liquidation preference** | Pro rata or specified | Pro rata with all common shares |
| **Conversion rights** | Convertible to Common A, or not | 1:1 conversion at holder election |
| **Protective conversion triggers** | OTCM standard or customized | Bankruptcy, SEC enforcement, loss of Empire (Controls 35–38) |
| **Anti-dilution** | Standard or broad-based | Standard |
| **Redemption** | At issuer option, holder option, or none | None |

OTCM Protocol does not dictate these terms. Each issuer designates governance terms appropriate to their corporate structure and shareholder base. The Certificate of Designation is a public document — filed with the state, verifiable by any party.

#### 5.3 Tripartite Agreement

Three-party agreement between issuer, OTCM Protocol, and Empire Stock Transfer establishing:
- Custody terms (irrevocable, perpetual)
- Oracle attestation authorization (Empire signs Ed25519 per block)
- Fee structure (5% on all ST22 transactions)
- Compliance obligations (ongoing SEC reporting, cooperation with regulatory inquiries)
- Termination provisions (protective conversion triggers)

---

## 6. Stage 4 — Empire Custody Agreement

### Empire Stock Transfer Engagement

Empire Stock Transfer serves a dual role:
1. **Qualified Custodian** — SEC §17A-registered transfer agent holding Common B shares in irrevocable custody
2. **Sole Investor Onboarding Authority** — KYC, KYB, AML, OFAC/SDN screening, wallet verification for all ST22 investors

### Custody Agreement Terms

| Term | Specification |
|---|---|
| **Custody type** | Irrevocable — shares cannot be withdrawn by issuer |
| **Custody duration** | Perpetual — no expiration |
| **Recordkeeping** | Empire Master Securityholder File — the authoritative shareholder record |
| **DLT integration** | Category 1 Model B — DLT used in official shareholder records per January 28, 2026 Joint Staff Statement |
| **Oracle authorization** | Issuer authorizes Empire to sign Ed25519 custody attestations every Solana block (~400ms) |
| **CUSIP assignment** | Empire coordinates CUSIP assignment for the Common B share class |
| **Regulatory compliance** | Empire maintains Rules 17Ad-2 through 17Ad-13 compliance |
| **Protective conversion** | Empire executes conversion upon trigger events per Certificate of Designation |

### Empire Credentials

| Credential | Detail |
|---|---|
| SEC registration | Section 17A of the Securities Exchange Act of 1934 |
| Operating since | 2006 |
| Companies served | 530+ publicly traded companies |
| Geographic scope | Operations across 5 continents |
| Dual role disclosure | OTCM COO (Patrick Mokros) is President of Empire Stock Transfer — disclosed as conflict of interest |

---

## 7. Stage 5 — Share Deposit

### Deposit Process

```
1. CUSIP assigned to Common B share class (Empire coordinates)
2. Issuer executes irrevocable share transfer to Empire custody
3. Empire records deposit in Master Securityholder File
4. OTCM configures custody oracle for the new mint:
   - Empire Ed25519 public key registered on-chain
   - CustodyOracle PDA created: [b"custody-oracle", mint]
   - Oracle relay service begins attestation per block
5. 1:1 verification confirmed before any tokens are minted
```

### On-Chain Oracle Activation

Once shares are deposited, the custody oracle begins attesting the balance on every Solana block:

```
Empire API → Ed25519 signature → CustodyOracle account updated
  common_b_balance:  10,000,000 (deposited shares)
  token_supply:      0 (no tokens minted yet)
  ratio:             N/A (supply = 0)
  ed25519_verified:  true
  discrepancy_detected: false
```

The oracle operates continuously from this point — even before tokens are minted. This ensures the 1:1 backing verification is active before the first investor receives tokens.

---

## 8. Stage 6 — Reg D / Reg S Filing

### Offering Framework

All ST22 offerings are conducted exclusively under:
- **Reg D** — US accredited investors (17 CFR §§230.501–506)
- **Reg S** — Non-US investors, offshore transaction safe harbor (17 CFR §§230.901–905)

### Form D Filing

| Requirement | Detail |
|---|---|
| Filing deadline | Within 15 calendar days of first sale |
| Filed with | SEC (electronically via EDGAR) |
| Content | Issuer identity, offering amount, exemption claimed, sales commissions |
| Amendment | Annual amendments as required, or upon material changes |
| Prepared by | Issuer counsel (OTCM provides template guidance) |

### Investor Eligibility

| Investor Type | Verification | Holding Period | Enforced By |
|---|---|---|---|
| US accredited investor (Reg D) | Empire KYC + accreditation verification | 6 months (Rule 144) | Transfer Hook Control 24 |
| Non-US investor (Reg S) | Empire KYC + non-US person verification | 12 months (Reg S distribution compliance) | Transfer Hook Control 24 |
| Non-accredited investor | **Not eligible** | — | Transfer Hook rejects (Error 6003) |

### Settlement

All ST22 purchases settled via GENIUS Act-compliant stablecoins:
- **USDC** (Circle) — primary
- **PYUSD** (PayPal / Paxos) — secondary

Settlement is atomic with token delivery — stablecoin transfer and ST22 token delivery execute in a single Solana transaction with Transfer Hook enforcement.

**Issuer receives:** 95% of subscription proceeds in USD (5% platform fee deducted). Wire transfer to issuer's designated bank account.

---

## 9. Stage 7 — Token Minting

### Mint Creation — IRREVERSIBLE

The ST22 mint is created on Solana using SPL Token-2022 with the Transfer Hook extension. Once created, the Transfer Hook is permanently attached — it cannot be removed, disabled, or changed.

### Technical Process

```
Step 1: Create SPL Token-2022 mint with Transfer Hook extension
  → Hook program: otcm_transfer_hook
  → Token program: TokenzQdBNbLqP5VEhdkAS6EPFLC1PHnBqCXEpPxuEb
  → PERMANENT — cannot be removed after creation

Step 2: Initialize SecurityConfig PDA
  → Seeds: [b"security-config", mint]
  → Parameters:
     max_wallet_percent:        499  (4.99%)
     circuit_breaker_threshold: 3000 (30%)
     circuit_breaker_cooldown:  86400 (24h)
     price_impact_max_bps:      200  (2%)
     twap_window_secs:          1800 (30 min)
     holding_period_enabled:    true

Step 3: Initialize ExtraAccountMetaList
  → Registers all oracle and holding period PDAs for Token-2022 resolution
  → Enables Transfer Hook to read SecurityConfig, CustodyOracle,
     OFACOracle, AMLOracle, HoldingPeriodAccount on every transfer

Step 4: Initialize CustodyOracle PDA for this mint
  → Seeds: [b"custody-oracle", mint]
  → Links to Empire Ed25519 public key
  → Oracle relay begins attestation

Step 5: Mint ST22 tokens — 1:1 with deposited Common B shares
  → Managed via Ledger Enterprise (HSM-backed key management)
  → Mint amount must equal Empire-custodied Common B count exactly
  → CustodyOracle verifies: token_supply == common_b_balance

Step 6: Verify all 42 controls operational
  → Test transfer on devnet (or controlled mainnet test)
  → Confirm: Controls 1-42 execute, Error codes respond correctly
  → Confirm: Control 24 holding period enforcement active
```

### Token Characteristics

| Attribute | Value |
|---|---|
| Token standard | SPL Token-2022 (Solana) |
| Transfer Hook | OTCM Protocol — 42 controls, permanently attached |
| Decimals | 9 (standard) |
| Supply | Exactly equal to Empire-custodied Common B shares |
| Mint authority | Controlled — new minting requires Empire custody deposit first |
| Freeze authority | Empire permanent delegate (emergency freeze capability) |
| Metadata | On-chain: issuer name, symbol, CUSIP, Common B authorization reference |

### What the Issuer Sees

The issuer does not interact with Solana, Rust, or smart contracts. The technical process is executed by OTCM Protocol's engineering team. The issuer receives:
- ST22 mint address (Solana public key)
- CEDEX trading pair URL (cedex.market/trade/SYMBOL)
- SecurityConfig confirmation (42 controls active, parameters verified)
- CustodyOracle health dashboard (real-time 1:1 attestation status)

---

## 10. Stage 8 — CEDEX Listing

### Pool Creation

OTCM Protocol creates a CEDEX trading pool for the ST22 token. Pool creation is protocol-controlled — only OTCM can initialize pools. This prevents the unauthorized LP creation attack observed in beta deployments.

```
Pool initialization:
  → PDA: [b"pool", mint]
  → Initial SOL reserve: seeded from Global Unified CEDEX Liquidity Pool
  → Initial token reserve: ST22 tokens allocated for secondary market
  → LP tokens: BURNED at initialization — withdrawal impossible
  → CPMM formula: x × y = k (constant product)
  → Fee: 5% per trade (500 bps)
```

### Fee Distribution (Per Trade)

| Recipient | Rate | Purpose |
|---|---|---|
| **Issuer treasury** | 2.00% | Revenue to issuer — withdrawable |
| GROO staking pool | 1.50% | Distributed to GROO stakers |
| Protocol operations | 1.06% | Infrastructure, oracles, development |
| Global Pool | 0.44% | **Permanently locked** — pool deepening |
| **Total** | **5.00%** | |

The issuer earns 2% of every secondary trade on CEDEX. This is automatic, on-chain, and requires no action from the issuer. Revenue accrues to the issuer's designated treasury wallet.

### Listing Checklist

```
[ ] ST22 mint created with Transfer Hook
[ ] SecurityConfig initialized and verified
[ ] CustodyOracle active and fresh (within 1 slot)
[ ] ExtraAccountMetaList initialized
[ ] CEDEX trading pool created (LP burned)
[ ] Token metadata published (symbol, name, CUSIP)
[ ] Issuer treasury wallet configured for 2% fee revenue
[ ] Empire investor onboarding portal active for this issuer
[ ] Test trade executed and verified (all 42 controls passed)
[ ] Issuer approval for go-live
```

---

## 11. Stage 9 — Live Trading

### What Happens at Launch

```
1. CEDEX listing goes live at cedex.market/trade/SYMBOL
2. Empire investor onboarding portal open for this issuer's offering
3. Investors complete Empire KYC/KYB/AML/OFAC verification
4. Verified investors purchase ST22 tokens via stablecoin (USDC/PYUSD)
5. Token delivery triggers HoldingPeriodAccount creation:
   - PDA: [b"holding-period", mint, investor_wallet]
   - jurisdiction: US (Rule 144, 6 months) or NonUS (Reg S, 12 months)
   - purchase_timestamp: current Unix timestamp
   - is_locked: true
6. Holding period begins — Control 24 enforces on every transfer attempt
7. After holding period elapses:
   - is_locked transitions to false
   - Investor can sell on CEDEX secondary market
   - All 42 controls still execute on every trade (holding period is one of 42)
```

### 24/7 Trading

CEDEX operates 24 hours a day, 7 days a week, 365 days a year. No market hours. No geographic restrictions. Any Empire-verified accredited investor worldwide can trade.

### What the Issuer Sees Post-Launch

| Dashboard Feature | Description |
|---|---|
| **Real-time price** | Current CPMM price from CEDEX pool |
| **Trading volume** | 24h, 7d, 30d volume in SOL and USD |
| **Holder count** | Number of unique wallets holding ST22 tokens |
| **Custody status** | Real-time 1:1 attestation from Empire oracle |
| **Fee revenue** | Cumulative 2% issuer share of trading fees |
| **Holding period status** | Count of locked vs. unlocked positions |
| **Circuit breaker status** | Active or normal |

---

## 12. Post-Launch Operations

### Ongoing Issuer Obligations

| Obligation | Frequency | Consequence of Non-Compliance |
|---|---|---|
| **SEC reporting** (10-K, 10-Q) | Annual / quarterly (if applicable) | Control 37 may trigger — issuer eligibility lapse halts ST22 transfers |
| **Cooperate with regulatory inquiries** | As needed | Tripartite agreement obligation |
| **Maintain corporate good standing** | Continuous | Certificate of Designation validity depends on good standing |
| **Update material information** | As events occur | Investors rely on accurate disclosure |
| **Notify OTCM of material changes** | Immediately | Board changes, enforcement actions, M&A, bankruptcy |

### Protective Conversion Triggers

If any of these events occur, the 42 Transfer Hook controls include automatic protective conversion provisions (Controls 35–38):

| Trigger | Control | Action |
|---|---|---|
| Bankruptcy filing | PC-35 | Common B automatically converts to common stock per Certificate of Designation |
| SEC enforcement action | PC-36 | Automatic conversion |
| Criminal indictment (officer/director) | PC-36 | Automatic conversion |
| Loss of Empire Stock Transfer services | PC-37 | Automatic conversion |
| Material breach of tripartite agreement | PC-38 | Conversion at OTCM + Empire discretion |

### Oracle Monitoring

The issuer can monitor custody oracle health at any time:

```
GET https://api.cedex.market/v1/oracle/{mint}/custody

Response:
{
  "common_b_balance": 10000000,
  "token_supply": 10000000,
  "ratio": 1.0,
  "ed25519_verified": true,
  "discrepancy_detected": false,
  "latency_ms": 145
}
```

A `discrepancy_detected: true` response means all trading is halted on the issuer's ST22 token until 2-of-3 oracle consensus resolves the discrepancy. This has never occurred across 3 beta issuers and $7M+ processed.

---

## 13. Costs and Timeline

### Costs

| Cost | Amount | Paid By | When |
|---|---|---|---|
| **Minting fee** | $1,000–$25,000 (tiered by market cap) | Issuer | One-time at Stage 7 |
| **Legal documentation** | Varies (issuer counsel fees) | Issuer | Stages 3–6 |
| **Empire custody agreement** | Included in tripartite agreement | Covered by platform fee | Stage 4 |
| **CEDEX listing** | $0 | No listing fee | Stage 8 |
| **Ongoing platform fee** | 5% of trading volume (deducted per trade) | Traders (not issuer) | Continuous |
| **Ongoing custody** | Included in platform operations | Covered by platform fee | Continuous |
| **Market maker** | $0 — not required | N/A | N/A |

### Timeline

| Stage | Duration | Cumulative |
|---|---|---|
| 1. Application | 1–2 business days | 2 days |
| 2. Due Diligence | 5–10 business days | 12 days |
| 3. Legal Documentation | 10–20 business days (counsel-dependent) | 32 days |
| 4. Empire Custody Agreement | 5–10 business days | 42 days |
| 5. Share Deposit | 3–5 business days | 47 days |
| 6. Reg D Filing | 1–2 business days | 49 days |
| 7. Token Minting | 1–2 business days | 51 days |
| 8. CEDEX Listing | 1–2 business days | 53 days |
| 9. Live Trading | Immediate | **~55 business days** |

**Typical end-to-end: 8–12 weeks.** Primary variable: legal documentation preparation (Stage 3), which depends on issuer counsel responsiveness and corporate governance complexity.

### Comparison to Traditional Infrastructure

| Cost Category | Traditional Market Maker | OTCM Protocol |
|---|---|---|
| Market maker retainer | $5,000–$20,000/month | $0 |
| Exchange listing | $50,000–$250,000 | $0 |
| Annual compliance | $25,000–$75,000 | Included in 5% platform fee |
| Tokenization fee | N/A | $1,000–$25,000 (one-time) |
| Time to market | 6–12 months | 8–12 weeks |

---

## 14. Technical Requirements for Issuer Counsel

### What Counsel Needs to Know

Issuer counsel does not need blockchain expertise. The technical infrastructure is OTCM's responsibility. Counsel's role is limited to corporate governance and securities law:

| Counsel Responsibility | Technical Context |
|---|---|
| **Draft Certificate of Designation** | Specifies Common B shareholder rights. Filed with issuer's state of incorporation. OTCM provides template. Counsel customizes for issuer's capital structure. |
| **Board resolution** | Authorizes Common B creation and Empire custody. Standard corporate action. OTCM provides template. |
| **Reg D / Reg S compliance** | Standard private placement exemption. Form D filing within 15 days. Empire handles investor verification — counsel reviews offering documents. |
| **Bad actor check** | Rule 506(d) disqualification verification for officers, directors, and 20%+ beneficial owners. Standard Reg D requirement. |
| **Tripartite agreement review** | Three-party custody and service agreement. Counsel reviews terms on behalf of issuer. |

### What Counsel Does NOT Need to Know

- Solana blockchain architecture
- SPL Token-2022 Transfer Hook implementation
- Smart contract code (Rust, Anchor)
- CPMM AMM mathematics
- Oracle attestation mechanics
- CEDEX trading venue technology

### Key Legal Concepts for Counsel

| Concept | Explanation |
|---|---|
| **Category 1 Model B** | SEC classification per January 28, 2026 Joint Staff Statement. Issuer-sponsored tokenization with DLT in official shareholder records. Direct beneficial ownership. No counterparty risk. |
| **Release No. 33-11412** | March 17, 2026 SEC/CFTC release establishing Digital Securities taxonomy. ST22 tokens are Category 5 Digital Securities. |
| **Transfer Hook** | Solana runtime mechanism enforcing 42 compliance controls on every token transfer. Cannot be bypassed, disabled, or overridden. Counsel should understand this provides the structural compliance guarantee — not a policy or contractual commitment. |
| **Irrevocable custody** | Empire Stock Transfer holds Common B shares permanently. The shares cannot be withdrawn by the issuer. Custody is the basis for 1:1 token backing. |
| **Control 24** | On-chain enforcement of Rule 144 (6 months, US) and Reg S (12 months, non-US) holding periods. Investors cannot sell before the period elapses regardless of any agreement or instruction. |
| **UCC Article 8** | Each ST22 transfer on CEDEX constitutes an effective instruction to update Empire's Master Securityholder File under UCC §8-102(a)(8). Wyoming Digital Asset Statute (W.S. 34-29-101) provides additional statutory support. |

---

## 15. Frequently Asked Questions

### Corporate

**Q: Does tokenization change our corporate structure?**
A: No. Tokenization creates a new share class (Common B) alongside existing shares. Your existing Common A shareholders, board structure, and corporate governance are unchanged. Common B terms are specified by your Certificate of Designation.

**Q: Can we control how many tokens are created?**
A: Token supply is always exactly 1:1 with deposited Common B shares. If you deposit 10,000,000 shares, exactly 10,000,000 ST22 tokens are created. You control the supply by controlling the share deposit.

**Q: What happens if we want to stop?**
A: Common B shares are in irrevocable custody. You cannot withdraw them. However, protective conversion triggers (Controls 35–38) can convert Common B to common stock under defined conditions (bankruptcy, enforcement action, loss of Empire). This is a feature protecting investors, not a limitation — it ensures shareholder rights survive issuer distress.

### Financial

**Q: What does the issuer earn from secondary trading?**
A: 2% of every CEDEX trade (out of the 5% total fee) flows automatically to the issuer's treasury wallet. On $1M daily volume, the issuer earns $20,000/day in passive fee revenue.

**Q: Who pays the 5% fee?**
A: Traders pay the fee — it is deducted from each CEDEX trade. Issuers do not pay the 5% fee. Issuers pay only the one-time minting fee ($1,000–$25,000).

**Q: Do we need a market maker?**
A: No. The Global Unified CEDEX Liquidity Pool serves all issuers simultaneously. Protocol-owned. LP burned. No market maker required, no market maker fees, no risk of market maker withdrawal.

### Regulatory

**Q: Is this an STO?**
A: ST22 tokens are Digital Securities under SEC Release No. 33-11412. The offering is conducted under Reg D (US) and Reg S (non-US) exemptions. All investors must be accredited (US) or non-US persons verified by Empire Stock Transfer.

**Q: Who handles investor verification?**
A: Empire Stock Transfer is the sole investor onboarding authority. Empire handles KYC (individuals), KYB (entities), AML (Chainalysis KYT + TRM Labs), OFAC/SDN screening, and wallet verification. OTCM does not perform investor onboarding.

**Q: What if our SEC reporting lapses?**
A: Transfer Hook Control 37 monitors issuer eligibility via the EDGAR oracle (Layer 6). If SEC registration lapses or an enforcement action is detected, ST22 transfers may be halted for the affected mint until the condition is resolved.

### Technical

**Q: Do we need blockchain developers?**
A: No. OTCM handles all blockchain infrastructure. The issuer's technical involvement is zero — you provide corporate authorization and securities; we provide the technology.

**Q: Can someone copy our token on another platform?**
A: Not on CEDEX. ST22 token creation requires Empire Stock Transfer KYC/KYB verification and Common B custody deposit. Copycat deployment is structurally impossible because token creation requires on-chain issuer verification. On external platforms (Pump.fun, Raydium), anyone can create a token with any name — this is why CEDEX is the only official venue.

**Q: What is the holding period?**
A: US accredited investors (Reg D): 6 months under Rule 144. Non-US investors (Reg S): 12 months. Enforced on-chain by Transfer Hook Control 24. No early unlock. No exceptions. The timer starts at token delivery and is recorded in the investor's HoldingPeriodAccount PDA.

---

## Related Documentation

- [Smart Contract Reference](Smart-Contract-Reference) — Technical details of token minting and Transfer Hook initialization
- [CEDEX API Reference](CEDEX-API-Reference) — Trading API for institutional integrations
- [Security Model](Security-Model) — Threat model and investor protection architecture
- [Whitepaper V8 Section 1](Whitepaper-V8) — ST22 platform overview and token lifecycle
- [Whitepaper V8 Section 10](Whitepaper-V8) — Regulatory compliance architecture

---

*OTCM Protocol Issuer Onboarding Technical Guide · V8.0 · March 2026*
*Contact: John Morgan, VP Issuer Services · issuers@otcm.io*
