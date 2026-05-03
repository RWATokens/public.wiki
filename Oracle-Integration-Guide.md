<html><head></head><body><h1>RWA Tokens Oracle Integration Guide</h1>
<p><strong>Five Oracle Categories · Module-Aware Attestation · Ed25519 · Fail-Safe Architecture · Relay Operations</strong></p>
<hr>

## Table of Contents

1. Architecture Overview
2. Custody Verification Oracle (Empire) — Module-Aware
3. Real Estate Appraisal Oracle (Module 2)
4. CORECM Reserve Attestation Oracle (Module 3)
5. OFAC/SDN Sanctions Oracle
6. AML Risk Scoring Oracle
7. TWAP / Price Discovery Oracle (Pyth)
8. SEC EDGAR Intelligence Oracle
9. On-Chain Account Schemas
10. Relay Service Architecture
11. Fail-Safe Cascade
12. Health Monitoring
13. Failure Injection Testing
14. Key Rotation
15. Troubleshooting
16. Change Register

---

## 1. Architecture Overview

### 1.1 Role in the Nine-Layer Stack

The Oracle Network is Layer 6 — the real-time data backbone feeding Layer 2 (Transfer Hook) compliance decisions. Oracle data flows directly to the Transfer Hook without passing through the RWA Tokens application stack. An oracle failure is a compliance failure.

```
                          EXTERNAL DATA SOURCES
   ┌────────┬────────┬────────┬────────┬────────┬────────┬────────┐
   │Empire  │Indep.  │Qualif. │Treasury│Chainal.│  Pyth  │  SEC   │
   │Stock   │Apprais.│Petrol. │ OFAC   │  KYT + │Network │ EDGAR  │
   │Transfer│ Firm   │Engineer│  API   │TRM Labs│        │  RSS   │
   └───┬────┴───┬────┴───┬────┴───┬────┴───┬────┴───┬────┴───┬────┘
       │        │        │        │        │        │        │
   ┌───▼────┬───▼────┬───▼────┬───▼────┬───▼────┬───▼────┬───▼────┐
   │Custody │Apprais.│Reserve │  OFAC  │  AML   │ TWAP   │ EDGAR  │
   │ Relay  │ Relay  │ Relay  │Indexer │ Bridge │Consumer│Pipeline│
   │ (M1)   │ (M2)   │ (M3)   │  (All) │  (All) │  (All) │  (All) │
   └───┬────┴───┬────┴───┬────┴───┬────┴───┬────┴───┬────┴───┬────┘
       │        │        │        │        │        │        │
   LAYER 6: ORACLE AGGREGATOR PROGRAM (on-chain)
       │
   ┌───▼─────────────────────────────────────────────────────────┐
   │ LAYER 2: TRANSFER HOOK (42 baseline + module-conditional)   │
   │   Control 1:    reads CustodyOracle (module-aware)          │
   │   Control 1.M2: reads AppraisalOracle (Real Estate only)    │
   │   Control 1.M3: reads ReserveOracle (CORECM only)           │
   │   Controls 8-10: reads OFACOracle                           │
   │   Control 11:   reads AMLOracle                             │
   │   Control 24:   reads HoldingPeriodAccount (no oracle)      │
   │   Control 25:   reads TWAP from SecurityConfig              │
   │   Control 12:   reads EDGAR issuer eligibility (M1 only)    │
   └─────────────────────────────────────────────────────────────┘
```

### 1.2 Seven Oracle Categories

V10 expands the oracle network from five to seven categories. Two new oracles serve the Real Estate and CORECM modules; the remaining five are shared infrastructure across all three modules.

| Oracle | Module Scope | Transfer Hook Controls | Source | Update Cadence | Fail-Safe |
|---|---|---|---|---|---|
| **Custody (Equity)** | M1 ST22 | 1–6 | Empire Ed25519 API | Every block (~400ms) | **REJECT ALL TRANSFERS** |
| **Custody (Real Estate)** | M2 | 1–6 | Empire Ed25519 API (Nevada corp shares) | Every block (~400ms) | **REJECT ALL TRANSFERS** |
| **Custody (CORECM)** | M3 | 1–6 | Empire Ed25519 API (operator B shares / royalty units) | Every block (~400ms) | **REJECT ALL TRANSFERS** |
| **Appraisal NAV** | M2 only | 1.M2, 25 | Independent appraiser attestation | Cadence-based (90/180/365d) | Halt if reappraisal overdue |
| **Reserve Attestation** | M3 only | 1.M3, 25 | Qualified petroleum engineer (SPE-PRMS) | Quarterly (90 days) | Halt if attestation overdue |
| **OFAC/SDN** | All | 8–10, 30–34 | U.S. Treasury OFAC | Hourly + emergency push | Cache <24h; halt >48h |
| **AML** | All | 11, 14 | Chainalysis KYT + TRM Labs | Per-transfer (cached 6h) | Cache <6h |
| **TWAP/Price** | All | 20–23, 25 | Pyth Network | Sub-second | Last confirmed price |
| **EDGAR** | M1 only + Layer 9 | 12, 37 + Layer 9 | SEC EDGAR RSS + EFTS | Real-time + daily batch | Last batch |

### 1.3 Module-Aware Custody Architecture

The Custody Oracle is the only oracle whose attestation payload differs by module. The on-chain schema is a tagged union — the Transfer Hook reads the `module` discriminator first, then dispatches to the correct verification path. Empire signs all three variants with the same Ed25519 keypair (HSM-backed); the discriminator is part of the signed payload and cannot be forged.

| Module | What Empire Custodies | Attestation Subject | Backing Ratio |
|---|---|---|---|
| **M1 — ST22 Equity** | Issuer Common Class B shares | Share count vs. token supply | 1:1 share-to-token |
| **M2 — Real Estate** | Common Class B in property-holding Nevada corporation | Share count vs. token supply | 1:1 share-to-token (NAV via separate Appraisal Oracle) |
| **M3 — CORECM** | Operator Common Class B OR royalty assignment units | Unit count vs. token supply | 1:1 unit-to-token (volume via separate Reserve Oracle) |

The "what's backing this token" question is always answered by the Custody Oracle. The "what is the underlying asset worth" question is answered by either Pyth (M1 — last reported trade), the Appraisal Oracle (M2 — NAV), or the Reserve Oracle (M3 — proved reserve volume). Separating these concerns lets the same custody verification code path serve all three modules without conditional logic.

### 1.4 Asymmetric Fail-Safe Principle

Not all oracle failures are equal. The custody oracle has the strictest fail-safe because a custody discrepancy threatens the 1:1 backing guarantee — the foundational property of every RWA Tokens instrument. A stale AML score is manageable risk. A wrong custody count is existential.

| Oracle Failure | Risk Level | Response |
|---|---|---|
| Custody stale >1 slot (any module) | **Catastrophic** | Reject ALL transfers (Error 6001/6002) |
| Real Estate reappraisal overdue | **High** | Reject M2 transfers for affected mint (Error 6041) |
| CORECM reserve attestation overdue | **High** | Reject M3 transfers for affected mint (Error 6042) |
| OFAC stale >24h | **High** | Use cached list |
| OFAC stale >48h | **Critical** | Halt ALL transfers |
| AML stale >6h | **Medium** | Mandatory on-demand refresh |
| TWAP unavailable >5 min | **Medium** | Disable circuit breaker |
| EDGAR batch delayed | **Low** | Continue with last batch, flag stale |

---

## 2. Custody Verification Oracle (Empire) — Module-Aware

The most critical oracle. Zero-tolerance. Zero-discrepancy. Hard fail-safe. Module-aware.

### 2.1 Data Source

Empire Stock Transfer — SEC §17A-registered transfer agent and qualified custodian. Empire holds the authoritative record of:

- **M1 (ST22 Equity):** Common Class B shares of the issuer
- **M2 (Real Estate):** Common Class B shares of the property-holding Nevada corporation
- **M3 (CORECM):** Common Class B shares of the mineral-rights operator OR royalty assignment units, depending on the deal structure

Empire's role is identical across all three modules — sole qualified custodian and sole investor onboarding authority for KYC, KYB, AML, OFAC/SDN, and Wallet Verification.

### 2.2 Module-Aware Attestation Payload

V10 introduces a tagged-union attestation payload. The `module` field is signed, so Empire cannot accidentally cross-attest a Real Estate token with M1 semantics.

```rust
pub struct CustodyAttestationPayload {
    pub module:               ModuleTag,  //  1 byte — ST22 | RealEstate | CORECM
    pub mint:                 Pubkey,     // 32 bytes — Token mint address
    pub backing_count:        u64,        //  8 bytes — Module-specific count (see below)
    pub token_supply:         u64,        //  8 bytes — On-chain circulating supply
    pub slot:                 u64,        //  8 bytes — Current Solana slot
    pub timestamp:            i64,        //  8 bytes — Unix timestamp
    pub _padding:             [u8; 7],    //  7 bytes — alignment to 64 + 8
}
// Total signed payload: 72 bytes
// Signed with: Empire Ed25519 private key (HSM-backed)
// Verified with: Solana Ed25519 precompile

pub enum ModuleTag {
    ST22       = 0,  // backing_count = Common B share count
    RealEstate = 1,  // backing_count = Common B share count (Nevada corp)
    CORECM     = 2,  // backing_count = operator Common B count OR royalty units
}
```

The `backing_count` field is module-specific in meaning but identical in mechanics: in every module, on-chain `token_supply` MUST be ≤ `backing_count` at every slot.

### 2.3 Relay Service

A single relay service (`custody-relay`) handles all three modules. Empire's API exposes a `module` field per mint; the relay reads it and routes the attestation to the correct on-chain PDA path.

```typescript
// oracle-services/custody-relay.ts (V10)

interface EmpireCustodyResponse {
  module: 'ST22' | 'RealEstate' | 'CORECM';
  mint: string;
  backing_count: number;     // Module-specific (see Section 2.2)
  token_supply: number;
  signature: string;         // Base58-encoded Ed25519 signature
  timestamp: number;
}

class CustodyRelay {
  private readonly empireApi: string;
  private readonly connection: Connection;
  private readonly relayKeypair: Keypair;

  async run(): Promise<void> {
    // Poll every Solana block (~400ms)
    this.connection.onSlotChange(async (slotInfo) => {
      for (const mint of this.activeMints) {
        try {
          const attestation = await this.fetchEmpireAttestation(mint);
          this.verifySignature(attestation);
          await this.updateCustodyOracle(mint, attestation);

          if (attestation.backing_count !== attestation.token_supply) {
            this.triggerP0Alert(mint, attestation);
          }
        } catch (error) {
          this.handleRelayError(mint, error);
        }
      }
    });
  }

  private async updateCustodyOracle(
    mint: PublicKey,
    attestation: EmpireCustodyResponse,
  ): Promise<string> {
    const moduleTag = { ST22: 0, RealEstate: 1, CORECM: 2 }[attestation.module];

    const tx = await this.oracleProgram.methods
      .updateCustodyOracle(
        {
          module: moduleTag,
          mint: new PublicKey(attestation.mint),
          backingCount: new BN(attestation.backing_count),
          tokenSupply: new BN(attestation.token_supply),
          slot: new BN(slotInfo.slot),
          timestamp: new BN(attestation.timestamp),
        },
        Buffer.from(bs58.decode(attestation.signature)),
      )
      .accounts({
        custodyOracle: this.deriveCustodyOraclePda(mint),
        mint,
        relayAuthority: this.relayKeypair.publicKey,
        clock: SYSVAR_CLOCK_PUBKEY,
        ed25519Program: Ed25519Program.programId,
      })
      .signers([this.relayKeypair])
      .rpc();

    return tx;
  }
}
```

### 2.4 On-Chain Verification Flow

When the Transfer Hook reads the CustodyOracle, it executes this sequence regardless of module — the discriminator is checked but verification is uniform:

```rust
pub fn verify_custody_oracle(
    oracle: &CustodyOracle,
    expected_module: ModuleTag,
    clock: &Clock,
) -> Result<()> {
    // 1. Module discriminator matches expected? (prevents cross-module attestation)
    require!(oracle.module == expected_module,
        TransferHookError::CustodyModuleMismatch); // 6043

    // 2. Ed25519 signature valid?
    require!(oracle.is_valid,
        TransferHookError::CustodyOracleUnavailable); // 6002

    // 3. Attestation fresh? (≤1 slot old)
    let slot_age = clock.slot.saturating_sub(oracle.attestation_slot);
    require!(slot_age <= 1,
        TransferHookError::CustodyOracleUnavailable); // 6002

    // 4. Supply ≤ backing count? (zero tolerance — applies to all modules)
    require!(oracle.token_supply <= oracle.backing_count,
        TransferHookError::CustodyDiscrepancy); // 6001

    // 5. No active discrepancy?
    require!(!oracle.discrepancy_detected,
        TransferHookError::CustodyDiscrepancyHalt); // 6038

    Ok(())
}
```

### 2.5 Discrepancy Response Procedure

Identical procedure across all three modules. The only thing that changes is which Empire team is paged — equity custody, real-estate custody, or mineral-rights custody — and which set of off-chain records is reconciled.

```
CustodyOracle detects: backing_count ≠ token_supply (any module)
  │
  ├─ IMMEDIATE: Error 6001 on ALL subsequent transfers (affected mint)
  ├─ IMMEDIATE: Circuit breaker activates
  ├─ IMMEDIATE: CustodyDiscrepancyDetected event emitted with module tag
  │
  ├─ 0–15 min: P0 dual notification
  │    ├─ RWA Tokens operations: PagerDuty alert
  │    └─ Empire compliance team for the affected module
  │
  ├─ Investigation:
  │    ├─ Empire confirms actual backing count (shares OR units)
  │    ├─ RWA Tokens verifies on-chain supply
  │    └─ Root cause identified
  │
  └─ Resolution:
       ├─ 2-of-3 oracle consensus confirms count matches
       │    ├─ Primary: Empire Ed25519
       │    ├─ Secondary: RWA Tokens verification node
       │    └─ Tertiary: quarterly audit record
       ├─ discrepancy_detected set to false
       └─ Trading resumes
```

### 2.6 Specifications

| Parameter | Value |
|---|---|
| Update cadence | Every Solana block (~400ms) |
| Signature algorithm | Ed25519 (NIST-standardized) |
| Verification | Solana native Ed25519 precompile (~120 CU) |
| Staleness threshold | 1 slot (>1 slot = Error 6002) |
| Discrepancy threshold | Zero tolerance (≥1 token = Error 6001) |
| Module discriminator | Signed in payload — Error 6043 on mismatch |
| Latency SLA | <200ms from custody change to oracle update |
| Fail-safe | REJECT ALL TRANSFERS for affected mint — hard halt |
| Production record (M1) | Zero discrepancy events across 3 beta issuers, $7M+ processed |
| Production record (M2/M3) | Pre-launch — Q3 2026 target |

---

## 3. Real Estate Appraisal Oracle (Module 2)

NEW IN V10. The Appraisal Oracle answers the "what is one share of the Nevada property-holding corporation worth" question for Module 2 tokens. Custody answers backing; appraisal answers price.

### 3.1 Data Source

Independent licensed appraiser engaged by the issuer per the property-holding corporation's appraisal cadence schedule. Appraisers must hold a state Certified General Appraiser license and follow the Uniform Standards of Professional Appraisal Practice (USPAP).

### 3.2 Reappraisal Cadence

Cadence is set per-mint at issuance based on property type. Faster cadence is permitted; slower is not.

| Property Type | Default Cadence | Max Cadence |
|---|---|---|
| Stabilized commercial (multifamily, office, retail) | 365 days | 365 days |
| Value-add / repositioning | 180 days | 180 days |
| Development / pre-stabilization | 90 days | 90 days |

### 3.3 Attestation Payload

```rust
pub struct AppraisalAttestationPayload {
    pub mint:               Pubkey,    // 32 bytes — Module 2 token mint
    pub attested_nav_cents: u64,       //  8 bytes — Per-share NAV in USD cents
    pub valuation_date:     i64,       //  8 bytes — Effective date of appraisal
    pub next_due_date:      i64,       //  8 bytes — Next reappraisal deadline
    pub appraiser_license:  [u8; 32],  // 32 bytes — Hashed license number
    pub timestamp:          i64,       //  8 bytes — Submission timestamp
}
// Signed with: appraiser-registered Ed25519 key (registered via governance)
```

### 3.4 On-Chain Enforcement

Control 1.M2 (Real Estate appraisal currency) checks the AppraisalOracle on every M2 transfer:

```rust
pub fn check_appraisal_currency(
    oracle: &AppraisalOracle,
    clock: &Clock,
) -> Result<()> {
    require!(oracle.is_valid,
        TransferHookError::AppraisalOracleUnavailable); // 6040

    // Reappraisal must not be overdue
    require!(clock.unix_timestamp <= oracle.next_due_date,
        TransferHookError::AppraisalOverdue); // 6041

    Ok(())
}
```

### 3.5 CPMM Pricing Linkage

The attested NAV feeds the M2 CPMM pricing model. The fractionalization premium (default +22% above NAV at issuance, governance-tunable) is applied at the AMM layer; the oracle exposes only the unmodified appraised NAV. Circuit breakers (Section 7.5) trigger when CEDEX market price diverges from oracle NAV by more than the governance-set band (default ±15% pre-circuit, ±30% halt).

### 3.6 Specifications

| Parameter | Value |
|---|---|
| Update cadence | Per-property (90 / 180 / 365 days) |
| Signature algorithm | Ed25519 |
| Appraiser registration | Governance proposal + USPAP license verification |
| Overdue threshold | 1 day past `next_due_date` |
| Fail-safe | Reject M2 transfers for affected mint (Error 6041) |
| Conversion requirement | Underlying entity must be Nevada corporation (LLC→Corp pre-issuance) |

---

## 4. CORECM Reserve Attestation Oracle (Module 3)

NEW IN V10. The Reserve Oracle provides reserve-volume attestation for CORECM (Carbon Ore, Rare Earth & Critical Minerals) tokens. CORECM tokens represent revenue interests in mineral basin assets; price discovery without an attested reserve volume is meaningless.

### 4.1 Data Source

Qualified petroleum engineer or qualified mining engineer holding SPE (Society of Petroleum Engineers) or SME (Society for Mining, Metallurgy & Exploration) credentials, performing reserve assessments per the SPE Petroleum Resources Management System (SPE-PRMS) for hydrocarbons or per CRIRSCO-aligned national codes (JORC, NI 43-101, SAMREC, PERC) for hard-rock minerals.

### 4.2 Asset Universe

Module 3 covers the US strategic minerals supply chain as defined by:

- USGS Critical Minerals List
- DOE Critical Materials Strategy
- Section 232 of the Trade Expansion Act of 1962
- Defense Production Act Title III
- Inflation Reduction Act critical minerals provisions
- Executive Order 14017 (America's Supply Chains)
- Energy Act of 2020

Carbon Ore covers DOE coal-derived Rare Earth Element (REE) recovery. "Basin-asset" in this guide means a mineral basin or mining concession underlying a CORECM token issuance.

### 4.3 Attestation Payload

```rust
pub struct ReserveAttestationPayload {
    pub mint:                 Pubkey,    // 32 bytes — Module 3 token mint
    pub reserve_class:        ReserveClass, //  1 byte — see enum below
    pub reserve_volume_units: u128,      // 16 bytes — proved/probable volume in canonical units
    pub canonical_unit:       UnitTag,   //  1 byte — BOE | tonnes | kg-REO | lbs-U3O8
    pub valuation_date:       i64,       //  8 bytes
    pub next_due_date:        i64,       //  8 bytes — Next attestation deadline (~90 days)
    pub engineer_license:     [u8; 32],  // 32 bytes — Hashed PE/SPE/SME credential ID
    pub framework:            Framework, //  1 byte — SpePrms | Jorc | Ni43101 | Samrec | Perc
    pub timestamp:            i64,       //  8 bytes
}

pub enum ReserveClass {
    Proved1P     = 0,  // SPE-PRMS 1P / proven
    Proved2P     = 1,  // SPE-PRMS 2P / proven + probable
    Proved3P     = 2,  // SPE-PRMS 3P / proven + probable + possible (informational only)
    MeasuredJorc = 3,
    IndicatedJorc = 4,
}
```

Only `Proved1P` and `MeasuredJorc` reserve classes are accepted as backing for the on-chain enforcement check (Control 1.M3). Probable / indicated / inferred classes are surfaced for analytics but cannot satisfy the eligibility predicate.

### 4.4 On-Chain Enforcement

```rust
pub fn check_reserve_attestation(
    oracle: &ReserveOracle,
    clock: &Clock,
) -> Result<()> {
    require!(oracle.is_valid,
        TransferHookError::ReserveOracleUnavailable); // 6042

    // Attestation must not be overdue (90-day cadence)
    require!(clock.unix_timestamp <= oracle.next_due_date,
        TransferHookError::ReserveAttestationOverdue); // 6042

    // Only proved classes are acceptable backing
    require!(matches!(
        oracle.reserve_class,
        ReserveClass::Proved1P | ReserveClass::MeasuredJorc
    ), TransferHookError::ReserveClassIneligible); // 6044

    Ok(())
}
```

### 4.5 Specifications

| Parameter | Value |
|---|---|
| Update cadence | 90 days (quarterly) |
| Signature algorithm | Ed25519 |
| Engineer registration | Governance proposal + license verification |
| Acceptable reserve class | SPE-PRMS 1P or JORC Measured |
| Overdue threshold | 1 day past `next_due_date` |
| Fail-safe | Reject M3 transfers for affected mint (Error 6042) |
| Frameworks supported | SPE-PRMS, JORC, NI 43-101, SAMREC, PERC |

---

## 5. OFAC/SDN Sanctions Oracle

Shared infrastructure across all three modules. Unchanged from V8 except for documentation alignment to the RWA Tokens brand.

### 5.1 Data Source

U.S. Treasury Department Office of Foreign Assets Control (OFAC) SDN list via official API.

### 5.2 Three-Layer Screening

| Layer | Method | Purpose | Example |
|---|---|---|---|
| **Layer 1: Exact Address** | Direct Solana wallet address match against known SDN addresses | Catches directly sanctioned wallets | Wallet `ABC123` matches SDN entry |
| **Layer 2: Fuzzy Entity** | Entity name/alias matching via Chainalysis KYT entity resolution | Catches slight name variations in entity investors | "ACME Corp" matches "ACME Corporation LLC" |
| **Layer 3: 2-Hop Clustering** | Transaction graph analysis — wallets within 2 degrees of SDN entities | Catches proxy wallet strategies | Wallet funded by wallet funded by SDN address |

### 5.3 Indexer Service

```typescript
// oracle-services/ofac-indexer.ts

class OFACIndexer {
  private readonly ofacApiUrl = 'https://api.treasury.gov/ofac/sdn';
  private readonly refreshIntervalMs = 3_600_000; // 1 hour
  private sdnList: SDNEntry[] = [];
  private listHash: Buffer;

  async run(): Promise<void> {
    setInterval(() => this.refreshSDNList(), this.refreshIntervalMs);
    this.listenForEmergencyUpdates();
  }

  private async refreshSDNList(): Promise<void> {
    const response = await fetch(this.ofacApiUrl);
    const entries: SDNEntry[] = await response.json();

    const hash = crypto.createHash('sha256')
      .update(JSON.stringify(entries))
      .digest();

    if (hash.equals(this.listHash)) return;

    this.sdnList = entries;
    this.listHash = hash;

    await this.updateOFACOracle(hash, entries.length);
    await this.rescreenActiveWallets();
  }

  private async updateOFACOracle(
    listHash: Buffer,
    entryCount: number,
  ): Promise<string> {
    return await this.oracleProgram.methods
      .updateOfacOracle(
        Array.from(listHash),
        entryCount,
      )
      .accounts({
        ofacOracle: this.ofacOraclePda,
        authority: this.relayKeypair.publicKey,
        clock: SYSVAR_CLOCK_PUBKEY,
      })
      .signers([this.relayKeypair])
      .rpc();
  }
}
```

### 5.4 Transfer Hook Integration

Controls 8–10 check the OFAC oracle on every transfer:

```rust
pub fn check_ofac_sender(sender: &Pubkey, ofac_oracle: &OFACOracle) -> Result<()> {
    let age_secs = Clock::get()?.unix_timestamp - ofac_oracle.last_refresh;

    if age_secs > ofac_oracle.halt_threshold {  // >48h → halt
        return Err(TransferHookError::OfacOracleStale.into()); // 6005
    }

    if ofac_oracle.is_sanctioned(sender) {
        return Err(TransferHookError::SenderSanctioned.into()); // 6003
    }

    Ok(())
}
```

### 5.5 Staleness Thresholds

| Age | Status | Behavior |
|---|---|---|
| 0–24 hours | Fresh | Normal operation — SDN check on every transfer |
| 24–48 hours | Stale (cached) | Continue with cached list. P2 alert raised. |
| >48 hours | Critical | **HALT ALL TRANSFERS** — Error 6005 on every transfer until refresh |

### 5.6 False Positive Handling

If a legitimate wallet is flagged:
1. Transfer rejected with Error 6003 or 6004
2. Compliance team notified automatically (5-minute SLA)
3. Empire Stock Transfer notified for investor record annotation
4. Manual review determines whether flag is accurate
5. If false positive: wallet cleared in oracle, investor can retry
6. Typical resolution: 1–4 hours

---
## 6. AML Risk Scoring Oracle

Shared infrastructure across all three modules. Module-agnostic — wallet risk is wallet risk regardless of which token is being transferred.

### 6.1 Dual-Provider Architecture

Two independent blockchain analytics providers score every wallet. Different ML models and training data reduce single-provider blind spots.

| Provider | Capabilities | Integration |
|---|---|---|
| **Chainalysis KYT** | Industry standard. Widest entity coverage. Law enforcement relationships. | REST API per-wallet query |
| **TRM Labs** | 200+ behavioral features. Strong pattern detection for emerging threats. | REST API per-wallet query |

### 6.2 Risk Disposition

| Score Range | Disposition | Transfer Action | Post-Transfer |
|---|---|---|---|
| 0–30 | **Approve** | Transfer proceeds | — |
| 31–70 | **Enhanced Review** | Transfer proceeds but flagged | Compliance team reviews within 24h |
| 71–100 | **Reject** | Transfer rejected — Error 6006 | Wallet blocked. Empire notified. |

The higher of the two provider scores determines disposition. If Chainalysis scores 25 (approve) but TRM scores 72 (reject), the wallet is rejected.

### 6.3 Bridge Service

```typescript
// oracle-services/aml-bridge.ts

class AMLBridge {
  private readonly chainalysisApi: ChainalysisKYT;
  private readonly trmApi: TRMLabs;
  private readonly cacheValidSecs = 21_600; // 6 hours

  async scoreWallet(wallet: PublicKey): Promise<AMLScore> {
    const cached = await this.getCache(wallet);
    if (cached && !this.isStale(cached)) return cached;

    const [chainalysisScore, trmScore] = await Promise.all([
      this.chainalysisApi.getScore(wallet.toBase58()),
      this.trmApi.getScore(wallet.toBase58()),
    ]);

    const aggregateScore = Math.max(
      chainalysisScore.risk_score,
      trmScore.risk_score,
    );

    const disposition =
      aggregateScore <= 30 ? 'approve' :
      aggregateScore <= 70 ? 'review' :
      'reject';

    await this.updateAMLOracle(wallet, aggregateScore, disposition);
    await this.setCache(wallet, aggregateScore, disposition);

    return { score: aggregateScore, disposition };
  }

  private async updateAMLOracle(
    wallet: PublicKey,
    riskScore: number,
    disposition: string,
  ): Promise<string> {
    return await this.oracleProgram.methods
      .updateAmlOracle(
        wallet,
        riskScore,
        { chainalysis: {} },
      )
      .accounts({
        amlOracle: this.deriveAMLOraclePda(wallet),
        authority: this.relayKeypair.publicKey,
        clock: SYSVAR_CLOCK_PUBKEY,
      })
      .signers([this.relayKeypair])
      .rpc();
  }
}
```

### 6.4 Cache Management

| Scenario | Behavior |
|---|---|
| Cached score < 6 hours old | Use cached. No API call. |
| Cached score 6–12 hours old | Mandatory refresh before transfer proceeds. |
| No cached score (new wallet) | On-demand fresh query. Both providers. |
| Provider API timeout (>2s) | Use partner provider score only. Log degradation. |
| Both providers timeout | Use last cached score if <12h. Reject if no score exists. |

### 6.5 Specifications

| Parameter | Value |
|---|---|
| Providers | Chainalysis KYT + TRM Labs |
| Aggregation | Higher score determines disposition |
| Approve threshold | 0–30 |
| Review threshold | 31–70 |
| Reject threshold | 71–100 (Error 6006) |
| Cache validity | 6 hours |
| Refresh cadence | Every 6h for active wallets; on-demand for new wallets |
| Latency SLA | <400ms (cached), <2s (fresh query) |
| Fail-safe | Cache <6h; reject if no score available |

---

## 7. TWAP / Price Discovery Oracle (Pyth)

Shared infrastructure across all three modules. M1 uses TWAP as the primary reference price; M2 and M3 use TWAP as a sanity check against the appraisal-based and reserve-based reference prices respectively.

### 7.1 Data Source

Pyth Network — pull-based high-frequency price oracle. First-party data publishers (institutional market makers, trading firms) publish price attestations directly on-chain.

### 7.2 Module Pricing Hierarchy

| Module | Primary Reference Price | TWAP Role |
|---|---|---|
| **M1 — ST22 Equity** | Pyth TWAP of last reported trade | Primary — drives circuit breaker |
| **M2 — Real Estate** | Independent appraiser NAV | Secondary — flags deviation > governance band from CEDEX market price |
| **M3 — CORECM** | SPE-PRMS reserve-volume × commodity reference price | Secondary — flags deviation > governance band from CEDEX market price |

### 7.3 TWAP Calculation

Control 25 enforces maximum 2% price impact per transfer against a rolling TWAP.

```rust
pub struct TWAPState {
    pub observations:       Vec<PriceObservation>,
    pub window_secs:        u32,     // 1800 (30 min default)
    pub min_observations:   u32,     // 60 (immutable)
    pub outlier_sigma:      u8,      // 3 (immutable — 3σ rejection)
    pub last_twap:          u64,
    pub last_calculated_at: i64,
}

pub struct PriceObservation {
    pub price:     u64,
    pub timestamp: i64,
    pub slot:      u64,
    pub weight:    u64,
}
```

### 7.4 TWAP Parameters

| Parameter | Default | Governance Range | Immutable? |
|---|---|---|---|
| Calculation window | 30 minutes | 15–60 min | No |
| Minimum observations | 60 | — | **Yes** |
| Max price impact per transfer | 2% (200 bps) | 1–5% (100–500 bps) | No |
| Outlier rejection | >3σ from rolling median | — | **Yes** |
| Circuit breaker reset | Automatic on TWAP normalization | — | N/A |

### 7.5 Consumer Service

```typescript
// oracle-services/twap-consumer.ts

class TWAPConsumer {
  private readonly pythConnection: PythConnection;
  private observations: PriceObservation[] = [];

  async run(): Promise<void> {
    this.pythConnection.onPriceChange(this.priceFeedId, (price) => {
      this.observations.push({
        price: price.price,
        confidence: price.confidence,
        timestamp: Date.now() / 1000,
        slot: price.slot,
      });

      const windowStart = Date.now() / 1000 - this.windowSecs;
      this.observations = this.observations
        .filter(o => o.timestamp >= windowStart);

      const filtered = this.rejectOutliers(this.observations);

      if (filtered.length >= this.minObservations) {
        const twap = this.calculateTWAP(filtered);
        this.updateSecurityConfigTWAP(twap);
      }
    });
  }

  private rejectOutliers(obs: PriceObservation[]): PriceObservation[] {
    const median = this.median(obs.map(o => o.price));
    const stddev = this.stddev(obs.map(o => o.price));
    return obs.filter(o =>
      Math.abs(o.price - median) <= 3 * stddev
    );
  }

  private calculateTWAP(obs: PriceObservation[]): number {
    let weightedSum = 0;
    let totalWeight = 0;
    for (let i = 1; i < obs.length; i++) {
      const timeDelta = obs[i].timestamp - obs[i - 1].timestamp;
      weightedSum += obs[i].price * timeDelta;
      totalWeight += timeDelta;
    }
    return weightedSum / totalWeight;
  }
}
```

### 7.6 Circuit Breaker Integration

| Trigger | Threshold | Response | Control |
|---|---|---|---|
| Single-trade price impact | >2% vs TWAP | Block trade (Error 6021) | 21 |
| 5-minute price movement | >10% | 15-minute trading halt (Error 6005) | 20 |
| TWAP unavailable | >5 minutes | Circuit breaker disabled. P2 alert. | 22 |
| Volume spike | >100x 24h avg | Enhanced monitoring. P2 alert. | 23 |
| **M2 NAV deviation** | CEDEX price > ±15% from oracle NAV | Pre-circuit warning. ±30% halt. | 25.M2 |
| **M3 reserve-implied deviation** | CEDEX price > ±15% from reserve-implied valuation | Pre-circuit warning. ±30% halt. | 25.M3 |

### 7.7 Manipulation Resistance

| Attack | Defense | Why It Fails |
|---|---|---|
| Single-block price manipulation | 60-observation minimum across 30-min window | One manipulated observation cannot move TWAP |
| Sustained manipulation (30 min) | Cost of sustained manipulation across 60+ observations exceeds extractable value | Economically irrational |
| Outlier injection | 3σ rejection excludes extreme values | Manipulated observations automatically excluded |
| TWAP stale attack (force disable) | Circuit breaker disabled after 5 min — trades proceed without impact limit | Attacker gains no advantage; other controls (wallet limits, volume halt) still active |

---

## 8. SEC EDGAR Intelligence Oracle

Module-scoped: M1 (ST22 Equity) only. EDGAR-monitored filings are not relevant to property-holding Nevada corporations (M2) or operator-held mineral rights entities (M3) unless those entities are independently SEC-reporting, in which case their CIKs are added to the M1 monitoring universe.

### 8.1 Dual Consumer Architecture

The EDGAR oracle is unique — it feeds both Layer 2 (Transfer Hook Control 12) and Layer 9 (Predictive AI Module). Single pipeline, two consumers.

| Consumer | Layer | Purpose |
|---|---|---|
| **Control 12** | Layer 2 (Transfer Hook) | Issuer eligibility — SEC registration current, no enforcement action, 15c2-11 compliance |
| **IDOS scoring** | Layer 9 (AI Module) | Issuer distress/opportunity analysis for acquisition pipeline |

### 8.2 Data Pipeline

```
SEC EDGAR RSS Feed ──────────────────────────────────────────┐
  │ Real-time: new filings across ~15,000 OTC companies      │
  │ Polling interval: 60 seconds                             │
  ▼                                                          │
Deduplication + Normalization ──────────────────────┐        │
  ▲                                                 │        │
SEC EDGAR EFTS API ─────────────────────────────────┘        │
  │ Daily batch: full-text search across complete corpus     │
  │ Throughput: 1,000 CIKs per batch                         │
  ▼                                                          │
┌─────────────────────────────────────────────────────────────┘
│
├──► Layer 2: Control 12 (M1 issuer eligibility)
│      ├─ 10-K/10-Q current? → allow
│      ├─ 8-K enforcement action? → halt (Error 6008)
│      ├─ Form D filed? → Reg D verified
│      └─ Rule 15c2-11 status → eligibility flag
│
└──► Layer 9: IDOS scoring
       ├─ NLP extraction from 8-K, 10-K, 10-Q
       ├─ Going concern detection
       ├─ Tier degradation tracking
       └─ Capital raise timing analysis
```

### 8.3 Filing Type Mapping

| Filing | Control 12 (L2) | IDOS (L9) | Latency |
|---|---|---|---|
| **8-K** | Enforcement detection → halt on match | Material event → immediate IDOS update | <60s from RSS |
| **10-K / 10-Q** | Current filing status verification | Financial distress NLP scan | <60s from RSS |
| **Form D** | Reg D registration verification | Capital raise urgency scoring | <60s from RSS |
| **DEF 14A** | SEC reporting compliance confirmation | Shareholder count extraction | Daily batch |
| **15c2-11** | Trading eligibility (Expert Market detection) | Tier degradation scoring | 15-min polling |

### 8.4 Pipeline Service

```typescript
// oracle-services/edgar-pipeline.ts

class EDGARPipeline {
  private readonly rssUrl = 'https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&type=8-K&dateb=&owner=include&count=40&search_text=&action=getcompany&RSS';
  private readonly eftsUrl = 'https://efts.sec.gov/LATEST/search-index';

  async run(): Promise<void> {
    setInterval(() => this.pollRSS(), 60_000);
    cron.schedule('0 2 * * *', () => this.runFullBatch());
  }

  private async pollRSS(): Promise<void> {
    const filings = await this.fetchRSS();
    for (const filing of filings) {
      if (this.isMonitoredIssuer(filing.cik)) {
        await this.updateIssuerEligibility(filing);
        await this.updateIDOSScore(filing);
      }
    }
  }

  private async updateIssuerEligibility(filing: EDGARFiling): Promise<void> {
    if (filing.type === '8-K' && this.isEnforcementAction(filing)) {
      await this.haltIssuerTokens(filing.cik);
    }

    if (['10-K', '10-Q'].includes(filing.type)) {
      await this.updateFilingStatus(filing.cik, 'current');
    }
  }
}
```

### 8.5 Specifications

| Parameter | Value |
|---|---|
| RSS polling interval | 60 seconds |
| EFTS batch schedule | Daily at 02:00 UTC |
| EFTS throughput | 1,000 CIKs per batch |
| Monitored universe | ~15,000 OTC companies (M1 issuers + SEC-reporting M2/M3 entities) |
| 8-K processing latency | <60 seconds from RSS publication |
| Fail-safe | Continue with last batch. IDOS flagged stale. P2 alert. |

---

## 9. On-Chain Account Schemas

### 9.1 CustodyOracle (Module-Aware)

```rust
#[account]
pub struct CustodyOracle {
    pub version:               u8,         //  1 byte (V10 = 10)
    pub module:                ModuleTag,  //  1 byte — ST22 | RealEstate | CORECM
    pub mint:                  Pubkey,     // 32 bytes
    pub backing_count:         u64,        //  8 bytes — module-specific
    pub token_supply:          u64,        //  8 bytes
    pub attestation_slot:      u64,        //  8 bytes
    pub attestation_timestamp: i64,        //  8 bytes
    pub empire_pubkey:         Pubkey,     // 32 bytes
    pub signature:             [u8; 64],   // 64 bytes
    pub is_valid:              bool,       //  1 byte
    pub discrepancy_detected:  bool,       //  1 byte
    pub bump:                  u8,         //  1 byte
}
// PDA: [b"custody-oracle", mint]
// One per RWA Tokens mint (any module)
```

### 9.2 AppraisalOracle (Module 2 — NEW)

```rust
#[account]
pub struct AppraisalOracle {
    pub version:            u8,
    pub mint:               Pubkey,
    pub attested_nav_cents: u64,
    pub valuation_date:     i64,
    pub next_due_date:      i64,
    pub appraiser_pubkey:   Pubkey,
    pub appraiser_license:  [u8; 32],
    pub signature:          [u8; 64],
    pub is_valid:            bool,
    pub bump:               u8,
}
// PDA: [b"appraisal-oracle", mint]
// One per Module 2 mint
```

### 9.3 ReserveOracle (Module 3 — NEW)

```rust
#[account]
pub struct ReserveOracle {
    pub version:              u8,
    pub mint:                 Pubkey,
    pub reserve_class:        ReserveClass,
    pub reserve_volume_units: u128,
    pub canonical_unit:       UnitTag,
    pub framework:            Framework,
    pub valuation_date:       i64,
    pub next_due_date:        i64,
    pub engineer_pubkey:      Pubkey,
    pub engineer_license:     [u8; 32],
    pub signature:            [u8; 64],
    pub is_valid:             bool,
    pub bump:                 u8,
}
// PDA: [b"reserve-oracle", mint]
// One per Module 3 mint
```

### 9.4 OFACOracle

```rust
#[account]
pub struct OFACOracle {
    pub version:             u8,
    pub last_refresh:        i64,
    pub list_hash:           [u8; 32],
    pub entry_count:         u32,
    pub staleness_threshold: i64,       // 86,400 (24h)
    pub halt_threshold:      i64,       // 172,800 (48h)
    pub bump:                u8,
}
// PDA: [b"ofac-oracle"]
// Global singleton
```

### 9.5 AMLOracle

```rust
#[account]
pub struct AMLOracle {
    pub version:          u8,
    pub wallet:           Pubkey,
    pub risk_score:       u8,
    pub provider:         AMLProvider,
    pub scored_at:        i64,
    pub cache_valid_secs: i64,
    pub bump:             u8,
}
// PDA: [b"aml-oracle", wallet]
```

### 9.6 PDA Registry

| PDA | Seeds | Cardinality |
|---|---|---|
| CustodyOracle | `[b"custody-oracle", mint]` | One per mint (any module) |
| AppraisalOracle | `[b"appraisal-oracle", mint]` | One per Module 2 mint |
| ReserveOracle | `[b"reserve-oracle", mint]` | One per Module 3 mint |
| OFACOracle | `[b"ofac-oracle"]` | Global singleton |
| AMLOracle | `[b"aml-oracle", wallet]` | One per wallet |

---

## 10. Relay Service Architecture

### 10.1 Service Registry

| Service | Module Scope | Process | Restart Policy | Health Check |
|---|---|---|---|---|
| `custody-relay` | All | pm2 managed | Auto-restart on crash | `/health` endpoint + slot age check |
| `appraisal-relay` | M2 only | pm2 managed | Auto-restart on crash | `/health` endpoint + next-due-date check |
| `reserve-relay` | M3 only | pm2 managed | Auto-restart on crash | `/health` endpoint + next-due-date check |
| `ofac-indexer` | All | pm2 managed | Auto-restart on crash | `/health` endpoint + staleness check |
| `aml-bridge` | All | pm2 managed | Auto-restart on crash | `/health` endpoint + provider status |
| `twap-consumer` | All | pm2 managed | Auto-restart on crash | `/health` endpoint + observation count |
| `edgar-pipeline` | M1 + Layer 9 | pm2 managed | Auto-restart on crash | `/health` endpoint + last batch time |

### 10.2 Infrastructure

```
┌────────────────────────────────────────────────┐
│           Kubernetes (EKS)                     │
├────────────────────────────────────────────────┤
│  custody-relay     │  Dedicated pod (critical) │
│  appraisal-relay   │  Shared pod (M2)          │
│  reserve-relay     │  Shared pod (M3)          │
│  ofac-indexer      │  Shared pod               │
│  aml-bridge        │  Shared pod               │
│  twap-consumer     │  Shared pod               │
│  edgar-pipeline    │  Shared pod               │
├────────────────────────────────────────────────┤
│  Helius RPC        │  Primary Solana connection│
│  Triton RPC        │  Failover connection      │
│  MongoDB Atlas     │  Cache + state storage    │
│  Datadog Agent     │  Metrics + logging        │
│  PagerDuty         │  Alert routing            │
└────────────────────────────────────────────────┘
```

### 10.3 Relay Key Management

| Service | Key Type | Storage | Rotation |
|---|---|---|---|
| custody-relay | Ed25519 (relay authority) | AWS KMS | Quarterly |
| appraisal-relay | Ed25519 (relay authority) | AWS KMS | Quarterly |
| reserve-relay | Ed25519 (relay authority) | AWS KMS | Quarterly |
| ofac-indexer | Ed25519 (relay authority) | AWS KMS | Quarterly |
| aml-bridge | API keys (Chainalysis + TRM) | AWS Secrets Manager | Annual or on compromise |
| twap-consumer | Ed25519 (no write — read-only) | AWS KMS | Annual |
| edgar-pipeline | None (SEC API is public) | — | — |

---

## 11. Fail-Safe Cascade

When multiple oracles fail simultaneously, the cascade follows priority order:

```
CUSTODY ORACLE FAILS (any module)
  └─ IMMEDIATE: All transfers for affected mint halt (Error 6001/6002)
     └─ Downstream: appraisal/reserve/OFAC/AML/TWAP/EDGAR irrelevant
        (no transfers executing to check against)

CUSTODY OK + APPRAISAL ORACLE OVERDUE (M2 only)
  └─ M2 transfers for affected mint halt (Error 6041)
     └─ M1 and M3 transfers unaffected
     └─ Other M2 mints with current appraisals unaffected

CUSTODY OK + RESERVE ORACLE OVERDUE (M3 only)
  └─ M3 transfers for affected mint halt (Error 6042)
     └─ M1 and M2 transfers unaffected
     └─ Other M3 mints with current attestations unaffected

CUSTODY OK + OFAC ORACLE STALE >48h
  └─ All transfers halt (Error 6005)
     └─ Downstream: AML, TWAP, EDGAR irrelevant

CUSTODY OK + OFAC OK + AML FAILS
  └─ Use cached scores (<6h). Reject if no score exists.
     └─ Transfers continue for wallets with cached scores
     └─ New wallets blocked until AML service restored

CUSTODY OK + OFAC OK + AML OK + TWAP FAILS >5 min
  └─ Circuit breaker disabled
     └─ Transfers continue WITHOUT price impact protection
     └─ All other 41 controls still active
     └─ P2 alert — engineering investigation

CUSTODY OK + OFAC OK + AML OK + TWAP OK + EDGAR FAILS
  └─ Continue with last batch data
     └─ IDOS scores flagged stale
     └─ Control 12 uses last confirmed status
     └─ P2 alert — operations review
```

---

## 12. Health Monitoring

### 12.1 Monitoring Endpoints

| Endpoint | Checks | Alert On |
|---|---|---|
| `GET /health/custody` | Oracle freshness (slot age), signature validity, discrepancy status, module discriminator integrity | Slot age > 5 |
| `GET /health/appraisal` | Per-mint next-due-date status, cadence compliance | Overdue or <7 days from due |
| `GET /health/reserve` | Per-mint next-due-date status, framework validity | Overdue or <14 days from due |
| `GET /health/ofac` | SDN list age, entry count, refresh status | Age > 12h |
| `GET /health/aml` | Provider API availability, cache hit rate, avg score latency | Timeout > 2s |
| `GET /health/twap` | Observation count, TWAP staleness, Pyth feed status | Observations < 60 |
| `GET /health/edgar` | Last RSS poll, last batch completion, pipeline status | Batch > 36h old |

### 12.2 Datadog Dashboards

| Dashboard | Key Metrics |
|---|---|
| **Oracle Overview** | All 7 oracle statuses, global health score, per-module breakdown |
| **Custody Deep Dive** | Attestation latency histogram, slot age trend, discrepancy counter (should always be 0), module distribution |
| **Appraisal & Reserve** | Days-until-due distribution by mint, overdue counter (should be 0), cadence compliance heatmap |
| **OFAC/AML** | SDN list freshness, AML query latency by provider, score distribution histogram |
| **TWAP/Circuit Breaker** | TWAP vs spot price, observation count, breaker trigger count, M2/M3 NAV-deviation tracking |
| **EDGAR Pipeline** | Filing processing latency, RSS poll success rate, batch completion times |

### 12.3 Alert Thresholds

| Alert | Condition | Severity | Escalation |
|---|---|---|---|
| Custody oracle stale | Slot age > 5 | P0 | CTO + all multi-sig holders |
| Custody discrepancy | `discrepancy_detected == true` | P0 | CTO + Legal Counsel + Empire |
| Custody module mismatch | Error 6043 emitted | P0 | CTO + Empire engineering |
| Appraisal overdue | M2 mint past `next_due_date` | P1 | CTO + issuer counsel |
| Reserve attestation overdue | M3 mint past `next_due_date` | P1 | CTO + issuer counsel |
| OFAC stale >24h | `last_refresh` > 24h ago | P1 | CTO + compliance |
| AML both providers down | Both Chainalysis + TRM timeout | P1 | CTO + DevOps |
| TWAP unavailable >5 min | Observation count < 60 or feed stale | P2 | On-call engineer |
| M2/M3 NAV/price deviation | CEDEX vs oracle deviation > governance band | P2 | On-call engineer |
| EDGAR batch failed | Last batch > 36h ago | P2 | On-call engineer |
| Relay service crash | pm2 status ≠ online | P2 | On-call engineer |
| RPC failover triggered | Primary Helius → Triton backup | P2 | DevOps |

---

## 13. Failure Injection Testing

Chaos testing validates that fail-safes work correctly under degraded conditions.

### 13.1 Test Scenarios

| Test | Method | Expected Behavior | Frequency |
|---|---|---|---|
| **Custody relay killed** | `pm2 stop custody-relay` | All transfers halt after 1 slot stale (all modules). Error 6002. | Monthly |
| **Empire API returns 500** | Mock error response | Relay retries 3x, then stale. Transfers halt. | Monthly |
| **False custody discrepancy (M1)** | Inject `backing_count ≠ token_supply` on ST22 | Error 6001 on all transfers. P0 alert. | Quarterly |
| **False custody discrepancy (M2)** | Inject discrepancy on Real Estate token | Error 6001 isolated to M2 mint. M1/M3 unaffected. | Quarterly |
| **False custody discrepancy (M3)** | Inject discrepancy on CORECM token | Error 6001 isolated to M3 mint. M1/M2 unaffected. | Quarterly |
| **Cross-module attestation attack** | Sign M1 attestation for M2 mint | Error 6043 (module mismatch) on first verify. | Quarterly |
| **Appraisal expiry** | Advance clock past `next_due_date` for M2 mint | Error 6041 on M2 transfers. M1/M3 unaffected. | Monthly |
| **Reserve expiry** | Advance clock past `next_due_date` for M3 mint | Error 6042 on M3 transfers. M1/M2 unaffected. | Monthly |
| **OFAC indexer killed** | `pm2 stop ofac-indexer` | Cached SDN list used <24h. Halt >48h. | Monthly |
| **Both AML providers timeout** | Network partition on AML bridge | Cached scores used <6h. New wallets blocked. | Monthly |
| **Pyth feed stale** | Mock stale Pyth data | Circuit breaker disabled after 5 min. P2 alert. | Monthly |
| **EDGAR RSS down** | Block SEC RSS endpoint | Last batch used. IDOS flagged stale. P2 alert. | Monthly |
| **RPC failover** | Block Helius endpoint | Automatic failover to Triton. P2 alert. | Monthly |
| **All oracles fail simultaneously** | Kill all relay services | All transfers halt (custody fail-safe dominates). P0. | Quarterly |

### 13.2 Running Chaos Tests

```bash
# Individual oracle failure
./scripts/chaos/kill-custody-relay.sh
./scripts/chaos/kill-ofac-indexer.sh
./scripts/chaos/inject-custody-discrepancy.sh --module M1
./scripts/chaos/inject-custody-discrepancy.sh --module M2
./scripts/chaos/inject-custody-discrepancy.sh --module M3
./scripts/chaos/cross-module-attestation.sh

# Module-specific failures
./scripts/chaos/expire-appraisal.sh --mint <M2_MINT_PUBKEY>
./scripts/chaos/expire-reserve.sh --mint <M3_MINT_PUBKEY>

# Full cascade test
./scripts/chaos/full-oracle-failure.sh

# Verify recovery
./scripts/chaos/verify-recovery.sh
```

---

## 14. Key Rotation

### 14.1 Rotation Schedule

| Key | Rotation | Process |
|---|---|---|
| Empire Ed25519 (custody attestation) | Empire-managed per §17A | Empire rotates → new pubkey registered on-chain via multi-sig |
| Appraiser Ed25519 (M2 attestation) | Per appraiser engagement; on license expiry | Governance proposal → on-chain registration update |
| Engineer Ed25519 (M3 attestation) | Per engineer engagement; on credential expiry | Governance proposal → on-chain registration update |
| Relay authority keys | Quarterly | New key generated in AWS KMS → governance proposal → 48h timelock → on-chain update |
| Chainalysis API key | Annual | Rotate in Secrets Manager → restart aml-bridge |
| TRM Labs API key | Annual | Rotate in Secrets Manager → restart aml-bridge |

### 14.2 Empire Key Rotation

```
1. Empire generates new Ed25519 keypair (HSM-backed)
2. Empire communicates new public key to RWA Tokens via secure channel
3. RWA Tokens creates governance proposal to update empire_pubkey on CustodyOracle
4. 48-hour timelock
5. 3-of-5 multi-sig executes on-chain update
6. Old key deauthorized in same transaction
7. Verification: next attestation signed with new key, verified on-chain
```

### 14.3 Appraiser / Engineer Key Rotation

```
1. New appraiser/engineer engaged; license verified by Legal Counsel
2. New Ed25519 keypair generated in counterparty HSM
3. Governance proposal: register new pubkey + license hash for affected mint(s)
4. 48-hour timelock
5. 3-of-5 multi-sig executes on-chain update
6. Old appraiser/engineer key deauthorized for those mints
7. Verification: next attestation signed with new key, verified on-chain
```

---

## 15. Troubleshooting

### 15.1 Common Issues

| Symptom | Diagnosis | Resolution |
|---|---|---|
| All transfers failing with 6002 | Custody oracle stale (any module) | Check `pm2 status custody-relay`. Verify Helius RPC. Restart relay. |
| Specific M2 mint failing with 6041 | Appraisal overdue | Contact issuer for fresh appraisal. Re-attest via `appraisal-relay`. |
| Specific M3 mint failing with 6042 | Reserve attestation overdue | Contact qualified petroleum/mining engineer. Re-attest via `reserve-relay`. |
| Transfers failing with 6043 | Module discriminator mismatch in attestation | P0 — possible relay misconfiguration or attack. Halt and audit. |
| Transfers failing with 6044 | Reserve class ineligible (not Proved 1P / Measured) | Issuer must obtain proved-class reserve report. |
| Transfers failing with 6005 | OFAC oracle stale >48h | Check `pm2 status ofac-indexer`. Verify Treasury API access. Restart indexer. |
| New wallets rejected with 6006 | AML providers unreachable | Check Chainalysis + TRM API keys. Verify network. Restart aml-bridge. |
| Circuit breaker stuck active | TWAP stale or miscalculated | Check Pyth feed status. Verify observation count ≥ 60. Restart twap-consumer. |
| M1 issuer tokens halted unexpectedly | Control 12 detected enforcement action | Check EDGAR pipeline logs. Verify 8-K filing. May be correct behavior. |
| AML scores all returning 0 | API key expired | Rotate API keys in AWS Secrets Manager. Restart aml-bridge. |
| Oracle accounts not found | PDAs not initialized | Run `scripts/initialize-oracles.ts` for the affected mint and module. |

### 15.2 Diagnostic Commands

```bash
# Check custody oracle freshness (any module)
anchor account rwa_tokens_oracle_aggregator CustodyOracle \
  --provider.cluster mainnet | jq '{slot: .attestationSlot, module: .module}'
# Compare with: solana slot

# Check Module 2 appraisal status
anchor account rwa_tokens_oracle_aggregator AppraisalOracle \
  --provider.cluster mainnet | jq '{nav: .attestedNavCents, dueDate: .nextDueDate}'

# Check Module 3 reserve status
anchor account rwa_tokens_oracle_aggregator ReserveOracle \
  --provider.cluster mainnet | jq '{class: .reserveClass, dueDate: .nextDueDate}'

# Check OFAC oracle age
anchor account rwa_tokens_oracle_aggregator OFACOracle \
  --provider.cluster mainnet | jq '.lastRefresh'

# Check AML score for a wallet
curl https://api.cedex.market/v1/oracle/aml/9aB2xY... | jq

# Check all oracle health
curl https://api.cedex.market/v1/health | jq '.oracle_status'

# View relay service logs
pm2 logs custody-relay --lines 100
pm2 logs appraisal-relay --lines 100
pm2 logs reserve-relay --lines 100
pm2 logs ofac-indexer --lines 100
pm2 logs aml-bridge --lines 100
```

---

## 16. Change Register (V8.0 → V10.0)

| # | Change | Section(s) | Rationale |
|---|---|---|---|
| 1 | Brand: OTCM Protocol → RWA Tokens; corporate: Groovy Company, Inc. (no dba) | All | dba cancelled May 1, 2026 |
| 2 | Added Module 2 (Real Estate) and Module 3 (CORECM) throughout | All | Platform RWA Token product line expanded May 1, 2026 |
| 3 | Five oracle categories → seven oracle categories | §1.2 | New AppraisalOracle (M2) and ReserveOracle (M3) |
| 4 | CustodyAttestationPayload extended with `module` discriminator | §2.2, §9.1 | Prevents cross-module attestation; signed in payload |
| 5 | New Error 6043 (CustodyModuleMismatch), 6041 (AppraisalOverdue), 6042 (ReserveAttestationOverdue), 6044 (ReserveClassIneligible) | §2.4, §3.4, §4.4 | Module-specific fail-safes |
| 6 | Renamed `common_b_balance` → `backing_count` in Custody payload | §2.2 | Generalizes across modules (shares OR royalty units) |
| 7 | Added Section 3 — Real Estate Appraisal Oracle | §3 (new) | M2 NAV reference price |
| 8 | Added Section 4 — CORECM Reserve Attestation Oracle | §4 (new) | M3 reserve volume reference |
| 9 | TWAP role differentiated by module (primary M1, secondary M2/M3) | §7.2, §7.6 | Appraisal/reserve are primary for M2/M3; Pyth is sanity check |
| 10 | EDGAR oracle scope clarified — M1 only + opt-in M2/M3 if SEC-reporting | §8 | M2/M3 entities are private corporations unless independently SEC-reporting |
| 11 | Fail-safe cascade extended for module-isolated halts | §11 | M2 appraisal expiry should not halt M1 or M3 transfers |
| 12 | Datadog dashboards extended with per-module breakdown | §12.2 | Operational visibility for three-module platform |
| 13 | Chaos test matrix extended with module-isolated discrepancy and cross-module attestation tests | §13.1 | New attack surface from module-aware payload |
| 14 | New PDA seeds: `[b"appraisal-oracle", mint]` and `[b"reserve-oracle", mint]` | §9.6 | Module-specific oracle accounts |
| 15 | Diagnostic command program name updated `otcm_oracle_aggregator` → `rwa_tokens_oracle_aggregator` | §15.2 | Anchor program rename per rebrand |

---

## Related Documentation

- [[Smart Contract Reference](https://claude.ai/chat/Smart-Contract-Reference)](Smart-Contract-Reference) — Oracle account schemas and update instructions
- [[Security Model](https://claude.ai/chat/Security-Model)](Security-Model) — Oracle attack surface analysis and fail-safe design
- [[Deployment Guide](https://claude.ai/chat/Deployment-Guide)](Deployment-Guide) — Oracle relay service deployment
- [[RWA Tokens Whitepaper V10 Section 6](https://claude.ai/chat/Whitepaper-V10)](Whitepaper-V10) — Oracle Network architecture
- [[Issuer Onboarding Guide](https://claude.ai/chat/Issuer-Onboarding-Guide)](Issuer-Onboarding-Guide) — Module-specific onboarding workflows
- [[Empire Stock Transfer Integration](https://claude.ai/chat/Empire-Stock-Transfer-Integration)](Empire-Stock-Transfer-Integration) — Custody attestation API contract

---

*RWA Tokens Oracle Integration Guide · V10.0 · May 2026*
*Public — Groovy Company, Inc. · Wyoming · Atlanta GA*