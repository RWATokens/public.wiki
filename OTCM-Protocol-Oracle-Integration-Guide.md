# OTCM Protocol Oracle Integration Guide

**Five Oracle Categories · Ed25519 Attestation · Fail-Safe Architecture · Relay Operations**

Technical reference for oracle operators, the Empire Stock Transfer technical team, compliance provider integrators (Chainalysis, TRM Labs), and infrastructure engineers responsible for maintaining the real-time data feeds that drive every Transfer Hook compliance decision.

---

## Table of Contents

1. Architecture Overview
2. Custody Verification Oracle (Empire)
3. OFAC/SDN Sanctions Oracle
4. AML Risk Scoring Oracle
5. TWAP / Price Discovery Oracle (Pyth)
6. SEC EDGAR Intelligence Oracle
7. On-Chain Account Schemas
8. Relay Service Architecture
9. Fail-Safe Cascade
10. Health Monitoring
11. Failure Injection Testing
12. Key Rotation
13. Troubleshooting

---

## 1. Architecture Overview

### 1.1 Role in the Nine-Layer Stack

The Oracle Network is Layer 6 — the real-time data backbone feeding Layer 2 (Transfer Hook) compliance decisions. Oracle data flows directly to the Transfer Hook without passing through OTCM's application stack. An oracle failure is a compliance failure.

```
                     EXTERNAL DATA SOURCES
     ┌──────────┬──────────┬──────────┬──────────┬──────────┐
     │ Empire   │ Treasury │Chainalys │  Pyth    │   SEC    │
     │ Stock    │  OFAC    │ KYT +    │ Network  │  EDGAR   │
     │ Transfer │  API     │ TRM Labs │          │  RSS     │
     └────┬─────┴────┬─────┴────┬─────┴────┬─────┴────┬─────┘
          │          │          │          │          │
     ┌────▼─────┬────▼─────┬────▼─────┬────▼─────┬────▼─────┐
     │ Custody  │  OFAC    │   AML    │  TWAP    │  EDGAR   │
     │ Relay    │ Indexer  │  Bridge  │ Consumer │ Pipeline │
     └────┬─────┴────┬─────┴────┬─────┴────┬─────┴────┬─────┘
          │          │          │          │          │
     LAYER 6: ORACLE AGGREGATOR PROGRAM (on-chain)
          │
     ┌────▼──────────────────────────────────────────────────┐
     │ LAYER 2: TRANSFER HOOK (42 controls)                  │
     │   Control 1:  reads CustodyOracle                     │
     │   Controls 8-10: reads OFACOracle                     │
     │   Control 11: reads AMLOracle                         │
     │   Control 24: reads HoldingPeriodAccount (no oracle)  │
     │   Control 25: reads TWAP from SecurityConfig          │
     │   Control 12: reads EDGAR issuer eligibility          │
     └──────────────────────────────────────────────────────┘
```

### 1.2 Five Oracle Categories

| Oracle | Transfer Hook Controls | Source | Update Cadence | Fail-Safe |
|---|---|---|---|---|
| **Custody** | 1–6 | Empire Ed25519 API | Every block (~400ms) | **REJECT ALL TRANSFERS** |
| **OFAC/SDN** | 8–10, 30–34 | U.S. Treasury OFAC | Hourly + emergency push | Cache <24h; halt >48h |
| **AML** | 11, 14 | Chainalysis KYT + TRM Labs | Per-transfer (cached 6h) | Cache <6h |
| **TWAP/Price** | 20–23, 25 | Pyth Network | Sub-second | Last confirmed price |
| **EDGAR** | 12, 37 + Layer 9 | SEC EDGAR RSS + EFTS | Real-time + daily batch | Last batch |

### 1.3 Asymmetric Fail-Safe Principle

Not all oracle failures are equal. The custody oracle has the strictest fail-safe because a custody discrepancy threatens the 1:1 backing guarantee — the foundational property of every ST22 token. A stale AML score is manageable risk. A wrong custody count is existential.

| Oracle Failure | Risk Level | Response |
|---|---|---|
| Custody stale >1 slot | **Catastrophic** | Reject ALL transfers (Error 6001/6002) |
| OFAC stale >24h | **High** | Use cached list |
| OFAC stale >48h | **Critical** | Halt ALL transfers |
| AML stale >6h | **Medium** | Mandatory on-demand refresh |
| TWAP unavailable >5 min | **Medium** | Disable circuit breaker |
| EDGAR batch delayed | **Low** | Continue with last batch, flag stale |

---

## 2. Custody Verification Oracle (Empire)

The most critical oracle. Zero-tolerance. Zero-discrepancy. Hard fail-safe.

### 2.1 Data Source

Empire Stock Transfer — SEC §17A-registered transfer agent and qualified custodian. Empire holds the authoritative record of Common Class B shares in custody for each ST22 issuer.

### 2.2 Attestation Payload

Empire signs a 64-byte payload with Ed25519 on every Solana block:

```rust
pub struct CustodyAttestationPayload {
    pub mint:              Pubkey, // 32 bytes — ST22 mint address
    pub common_b_balance:  u64,    //  8 bytes — Empire-custodied share count
    pub token_supply:      u64,    //  8 bytes — On-chain circulating supply
    pub slot:              u64,    //  8 bytes — Current Solana slot
    pub timestamp:         i64,    //  8 bytes — Unix timestamp
}
// Total signed payload: 64 bytes
// Signed with: Empire Ed25519 private key (HSM-backed)
// Verified with: Solana Ed25519 precompile
```

### 2.3 Relay Service

The custody relay service bridges Empire's API to the on-chain CustodyOracle account.

```typescript
// oracle-services/custody-relay.ts

interface EmpireCustodyResponse {
  mint: string;
  common_b_balance: number;
  token_supply: number;
  signature: string;    // Base58-encoded Ed25519 signature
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
          // 1. Fetch attestation from Empire API
          const attestation = await this.fetchEmpireAttestation(mint);

          // 2. Verify Ed25519 signature locally (pre-check)
          this.verifySignature(attestation);

          // 3. Submit on-chain update
          await this.updateCustodyOracle(mint, attestation);

          // 4. Check for discrepancy
          if (attestation.common_b_balance !== attestation.token_supply) {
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
    const tx = await this.oracleProgram.methods
      .updateCustodyOracle(
        {
          mint: new PublicKey(attestation.mint),
          commonBBalance: new BN(attestation.common_b_balance),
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

When the Transfer Hook reads the CustodyOracle, it executes this sequence:

```rust
pub fn verify_custody_oracle(
    oracle: &CustodyOracle,
    clock: &Clock,
) -> Result<()> {
    // 1. Ed25519 signature valid?
    require!(oracle.is_valid,
        TransferHookError::CustodyOracleUnavailable); // 6002

    // 2. Attestation fresh? (≤1 slot old)
    let slot_age = clock.slot.saturating_sub(oracle.attestation_slot);
    require!(slot_age <= 1,
        TransferHookError::CustodyOracleUnavailable); // 6002

    // 3. Supply ≤ custodied shares? (zero tolerance)
    require!(oracle.token_supply <= oracle.common_b_balance,
        TransferHookError::CustodyDiscrepancy); // 6001

    // 4. No active discrepancy?
    require!(!oracle.discrepancy_detected,
        TransferHookError::CustodyDiscrepancyHalt); // 6038

    Ok(())
}
```

### 2.5 Discrepancy Response Procedure

```
CustodyOracle detects: common_b_balance ≠ token_supply
  │
  ├─ IMMEDIATE: Error 6001 on ALL subsequent transfers (affected mint)
  ├─ IMMEDIATE: Circuit breaker activates
  ├─ IMMEDIATE: CustodyDiscrepancyDetected event emitted
  │
  ├─ 0–15 min: P0 dual notification
  │    ├─ OTCM operations: PagerDuty alert
  │    └─ Empire compliance: dedicated hotline
  │
  ├─ Investigation:
  │    ├─ Empire confirms actual share count
  │    ├─ OTCM verifies on-chain supply
  │    └─ Root cause identified
  │
  └─ Resolution:
       ├─ 2-of-3 oracle consensus confirms count matches
       │    ├─ Primary: Empire Ed25519
       │    ├─ Secondary: OTCM verification node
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
| Latency SLA | <200ms from custody change to oracle update |
| Fail-safe | REJECT ALL TRANSFERS — hard halt |
| Production record | Zero discrepancy events across 3 beta issuers, $7M+ processed |

---

## 3. OFAC/SDN Sanctions Oracle

### 3.1 Data Source

U.S. Treasury Department Office of Foreign Assets Control (OFAC) SDN list via official API.

### 3.2 Three-Layer Screening

| Layer | Method | Purpose | Example |
|---|---|---|---|
| **Layer 1: Exact Address** | Direct Solana wallet address match against known SDN addresses | Catches directly sanctioned wallets | Wallet `ABC123` matches SDN entry |
| **Layer 2: Fuzzy Entity** | Entity name/alias matching via Chainalysis KYT entity resolution | Catches slight name variations in entity investors | "ACME Corp" matches "ACME Corporation LLC" |
| **Layer 3: 2-Hop Clustering** | Transaction graph analysis — wallets within 2 degrees of SDN entities | Catches proxy wallet strategies | Wallet funded by wallet funded by SDN address |

### 3.3 Indexer Service

```typescript
// oracle-services/ofac-indexer.ts

class OFACIndexer {
  private readonly ofacApiUrl = 'https://api.treasury.gov/ofac/sdn';
  private readonly refreshIntervalMs = 3_600_000; // 1 hour
  private sdnList: SDNEntry[] = [];
  private listHash: Buffer;

  async run(): Promise<void> {
    // Scheduled hourly refresh
    setInterval(() => this.refreshSDNList(), this.refreshIntervalMs);

    // Emergency push listener (Treasury webhook)
    this.listenForEmergencyUpdates();
  }

  private async refreshSDNList(): Promise<void> {
    // 1. Fetch current SDN list
    const response = await fetch(this.ofacApiUrl);
    const entries: SDNEntry[] = await response.json();

    // 2. Compute list hash (SHA-256)
    const hash = crypto.createHash('sha256')
      .update(JSON.stringify(entries))
      .digest();

    // 3. Compare with current — skip if unchanged
    if (hash.equals(this.listHash)) return;

    // 4. Index new entries
    this.sdnList = entries;
    this.listHash = hash;

    // 5. Update on-chain oracle
    await this.updateOFACOracle(hash, entries.length);

    // 6. Re-screen all active wallets against new list
    await this.rescreenActiveWallets();
  }

  private async updateOFACOracle(
    listHash: Buffer,
    entryCount: number,
  ): Promise<string> {
    return await this.oracleProgram.methods
      .updateOfacOracle(
        Array.from(listHash),    // [u8; 32]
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

### 3.4 Transfer Hook Integration

Controls 8–10 check the OFAC oracle on every transfer:

```rust
pub fn check_ofac_sender(sender: &Pubkey, ofac_oracle: &OFACOracle) -> Result<()> {
    // 1. Oracle freshness check
    let age_secs = Clock::get()?.unix_timestamp - ofac_oracle.last_refresh;

    if age_secs > ofac_oracle.halt_threshold {  // >48h → halt
        return Err(TransferHookError::OfacOracleStale.into()); // 6005
    }

    // 2. Exact address match
    if ofac_oracle.is_sanctioned(sender) {
        return Err(TransferHookError::SenderSanctioned.into()); // 6003
    }

    Ok(())
}
```

### 3.5 Staleness Thresholds

| Age | Status | Behavior |
|---|---|---|
| 0–24 hours | Fresh | Normal operation — SDN check on every transfer |
| 24–48 hours | Stale (cached) | Continue with cached list. P2 alert raised. |
| >48 hours | Critical | **HALT ALL TRANSFERS** — Error 6005 on every transfer until refresh |

### 3.6 False Positive Handling

If a legitimate wallet is flagged:
1. Transfer rejected with Error 6003 or 6004
2. Compliance team notified automatically (5-minute SLA)
3. Empire Stock Transfer notified for investor record annotation
4. Manual review determines whether flag is accurate
5. If false positive: wallet cleared in oracle, investor can retry
6. Typical resolution: 1–4 hours

---

## 4. AML Risk Scoring Oracle

### 4.1 Dual-Provider Architecture

Two independent blockchain analytics providers score every wallet. Different ML models and training data reduce single-provider blind spots.

| Provider | Capabilities | Integration |
|---|---|---|
| **Chainalysis KYT** | Industry standard. Widest entity coverage. Law enforcement relationships. | REST API per-wallet query |
| **TRM Labs** | 200+ behavioral features. Strong pattern detection for emerging threats. | REST API per-wallet query |

### 4.2 Risk Disposition

| Score Range | Disposition | Transfer Action | Post-Transfer |
|---|---|---|---|
| 0–30 | **Approve** | Transfer proceeds | — |
| 31–70 | **Enhanced Review** | Transfer proceeds but flagged | Compliance team reviews within 24h |
| 71–100 | **Reject** | Transfer rejected — Error 6006 | Wallet blocked. Empire notified. |

The higher of the two provider scores determines disposition. If Chainalysis scores 25 (approve) but TRM scores 72 (reject), the wallet is rejected.

### 4.3 Bridge Service

```typescript
// oracle-services/aml-bridge.ts

class AMLBridge {
  private readonly chainalysisApi: ChainalysisKYT;
  private readonly trmApi: TRMLabs;
  private readonly cacheValidSecs = 21_600; // 6 hours

  async scoreWallet(wallet: PublicKey): Promise<AMLScore> {
    // 1. Check cache
    const cached = await this.getCache(wallet);
    if (cached && !this.isStale(cached)) return cached;

    // 2. Query both providers in parallel
    const [chainalysisScore, trmScore] = await Promise.all([
      this.chainalysisApi.getScore(wallet.toBase58()),
      this.trmApi.getScore(wallet.toBase58()),
    ]);

    // 3. Aggregate — take higher score
    const aggregateScore = Math.max(
      chainalysisScore.risk_score,
      trmScore.risk_score,
    );

    // 4. Determine disposition
    const disposition =
      aggregateScore <= 30 ? 'approve' :
      aggregateScore <= 70 ? 'review' :
      'reject';

    // 5. Update on-chain oracle
    await this.updateAMLOracle(wallet, aggregateScore, disposition);

    // 6. Cache result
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
        { chainalysis: {} },  // AMLProvider enum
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

### 4.4 Cache Management

| Scenario | Behavior |
|---|---|
| Cached score < 6 hours old | Use cached. No API call. |
| Cached score 6–12 hours old | Mandatory refresh before transfer proceeds. |
| No cached score (new wallet) | On-demand fresh query. Both providers. |
| Provider API timeout (>2s) | Use partner provider score only. Log degradation. |
| Both providers timeout | Use last cached score if <12h. Reject if no score exists. |

### 4.5 Specifications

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

## 5. TWAP / Price Discovery Oracle (Pyth)

### 5.1 Data Source

Pyth Network — pull-based high-frequency price oracle. First-party data publishers (institutional market makers, trading firms) publish price attestations directly on-chain.

### 5.2 TWAP Calculation

Control 25 enforces maximum 2% price impact per transfer against a rolling TWAP.

```rust
pub struct TWAPState {
    pub observations:       Vec<PriceObservation>,  // Rolling window
    pub window_secs:        u32,     // 1800 (30 min default)
    pub min_observations:   u32,     // 60 (immutable)
    pub outlier_sigma:      u8,      // 3 (immutable — 3σ rejection)
    pub last_twap:          u64,     // Most recent calculated TWAP
    pub last_calculated_at: i64,
}

pub struct PriceObservation {
    pub price:     u64,
    pub timestamp: i64,
    pub slot:      u64,
    pub weight:    u64,  // Time-weighted
}
```

### 5.3 TWAP Parameters

| Parameter | Default | Governance Range | Immutable? |
|---|---|---|---|
| Calculation window | 30 minutes | 15–60 min | No |
| Minimum observations | 60 | — | **Yes** |
| Max price impact per transfer | 2% (200 bps) | 1–5% (100–500 bps) | No |
| Outlier rejection | >3σ from rolling median | — | **Yes** |
| Circuit breaker reset | Automatic on TWAP normalization | — | N/A |

### 5.4 Consumer Service

```typescript
// oracle-services/twap-consumer.ts

class TWAPConsumer {
  private readonly pythConnection: PythConnection;
  private observations: PriceObservation[] = [];

  async run(): Promise<void> {
    // Subscribe to Pyth SOL/USD price feed
    this.pythConnection.onPriceChange(this.priceFeedId, (price) => {
      // 1. Add observation
      this.observations.push({
        price: price.price,
        confidence: price.confidence,
        timestamp: Date.now() / 1000,
        slot: price.slot,
      });

      // 2. Prune observations outside window
      const windowStart = Date.now() / 1000 - this.windowSecs;
      this.observations = this.observations
        .filter(o => o.timestamp >= windowStart);

      // 3. Reject outliers (>3σ)
      const filtered = this.rejectOutliers(this.observations);

      // 4. Calculate TWAP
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

### 5.5 Circuit Breaker Integration

| Trigger | Threshold | Response | Control |
|---|---|---|---|
| Single-trade price impact | >2% vs TWAP | Block trade (Error 6021) | 21 |
| 5-minute price movement | >10% | 15-minute trading halt (Error 6005) | 20 |
| TWAP unavailable | >5 minutes | Circuit breaker disabled. P2 alert. | 22 |
| Volume spike | >100x 24h avg | Enhanced monitoring. P2 alert. | 23 |

### 5.6 Manipulation Resistance

| Attack | Defense | Why It Fails |
|---|---|---|
| Single-block price manipulation | 60-observation minimum across 30-min window | One manipulated observation cannot move TWAP |
| Sustained manipulation (30 min) | Cost of sustained manipulation across 60+ observations exceeds extractable value | Economically irrational |
| Outlier injection | 3σ rejection excludes extreme values | Manipulated observations automatically excluded |
| TWAP stale attack (force disable) | Circuit breaker disabled after 5 min — trades proceed without impact limit | Attacker gains no advantage; other controls (wallet limits, volume halt) still active |

---

## 6. SEC EDGAR Intelligence Oracle

### 6.1 Dual Consumer Architecture

The EDGAR oracle is unique — it feeds both Layer 2 (Transfer Hook Control 12) and Layer 9 (Predictive AI Module). Single pipeline, two consumers.

| Consumer | Layer | Purpose |
|---|---|---|
| **Control 12** | Layer 2 (Transfer Hook) | Issuer eligibility — SEC registration current, no enforcement action, 15c2-11 compliance |
| **IDOS scoring** | Layer 9 (AI Module) | Issuer distress/opportunity analysis for acquisition pipeline |

### 6.2 Data Pipeline

```
SEC EDGAR RSS Feed ──────────────────────────────────────────┐
  │ Real-time: new filings across ~15,000 OTC companies       │
  │ Polling interval: 60 seconds                              │
  ▼                                                           │
Deduplication + Normalization ──────────────────────┐         │
  ▲                                                 │         │
SEC EDGAR EFTS API ─────────────────────────────────┘         │
  │ Daily batch: full-text search across complete corpus       │
  │ Throughput: 1,000 CIKs per batch                          │
  ▼                                                           │
┌──────────────────────────────────────────────────────────────┘
│
├──► Layer 2: Control 12 (issuer eligibility)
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

### 6.3 Filing Type Mapping

| Filing | Control 12 (L2) | IDOS (L9) | Latency |
|---|---|---|---|
| **8-K** | Enforcement detection → halt on match | Material event → immediate IDOS update | <60s from RSS |
| **10-K / 10-Q** | Current filing status verification | Financial distress NLP scan | <60s from RSS |
| **Form D** | Reg D registration verification | Capital raise urgency scoring | <60s from RSS |
| **DEF 14A** | SEC reporting compliance confirmation | Shareholder count extraction | Daily batch |
| **15c2-11** | Trading eligibility (Expert Market detection) | Tier degradation scoring | 15-min polling |

### 6.4 Pipeline Service

```typescript
// oracle-services/edgar-pipeline.ts

class EDGARPipeline {
  private readonly rssUrl = 'https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&type=8-K&dateb=&owner=include&count=40&search_text=&action=getcompany&RSS';
  private readonly eftsUrl = 'https://efts.sec.gov/LATEST/search-index';

  async run(): Promise<void> {
    // Real-time: RSS polling every 60 seconds
    setInterval(() => this.pollRSS(), 60_000);

    // Daily: EFTS full-text search batch
    cron.schedule('0 2 * * *', () => this.runFullBatch());
  }

  private async pollRSS(): Promise<void> {
    const filings = await this.fetchRSS();
    for (const filing of filings) {
      // Check if filing is from a monitored CIK
      if (this.isMonitoredIssuer(filing.cik)) {
        // Layer 2: update issuer eligibility
        await this.updateIssuerEligibility(filing);

        // Layer 9: update IDOS score
        await this.updateIDOSScore(filing);
      }
    }
  }

  private async updateIssuerEligibility(filing: EDGARFiling): Promise<void> {
    // Detect enforcement actions in 8-K filings
    if (filing.type === '8-K' && this.isEnforcementAction(filing)) {
      // Trigger Control 12 halt for this issuer's ST22 tokens
      await this.haltIssuerTokens(filing.cik);
    }

    // Verify 10-K/10-Q current
    if (['10-K', '10-Q'].includes(filing.type)) {
      await this.updateFilingStatus(filing.cik, 'current');
    }
  }
}
```

### 6.5 Specifications

| Parameter | Value |
|---|---|
| RSS polling interval | 60 seconds |
| EFTS batch schedule | Daily at 02:00 UTC |
| EFTS throughput | 1,000 CIKs per batch |
| Monitored universe | ~15,000 OTC companies |
| 8-K processing latency | <60 seconds from RSS publication |
| Fail-safe | Continue with last batch. IDOS flagged stale. P2 alert. |

---

## 7. On-Chain Account Schemas

### 7.1 CustodyOracle (164 bytes)

```rust
#[account]
pub struct CustodyOracle {
    pub version:               u8,         //  1 byte
    pub mint:                  Pubkey,     // 32 bytes
    pub common_b_balance:      u64,        //  8 bytes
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
// One per ST22 mint
```

### 7.2 OFACOracle

```rust
#[account]
pub struct OFACOracle {
    pub version:             u8,
    pub last_refresh:        i64,       // Unix timestamp
    pub list_hash:           [u8; 32],  // SHA-256 of current SDN list
    pub entry_count:         u32,
    pub staleness_threshold: i64,       // 86,400 (24h)
    pub halt_threshold:      i64,       // 172,800 (48h)
    pub bump:                u8,
}
// PDA: [b"ofac-oracle"]
// Global singleton
```

### 7.3 AMLOracle

```rust
#[account]
pub struct AMLOracle {
    pub version:          u8,
    pub wallet:           Pubkey,
    pub risk_score:       u8,         // 0–100
    pub provider:         AMLProvider,
    pub scored_at:        i64,
    pub cache_valid_secs: i64,        // 21,600 (6h)
    pub bump:             u8,
}
// PDA: [b"aml-oracle", wallet]
// One per wallet

pub enum AMLProvider { Chainalysis = 0, TRMLabs = 1 }
```

### 7.4 PDA Registry (Oracle PDAs)

| PDA | Seeds | Cardinality |
|---|---|---|
| CustodyOracle | `[b"custody-oracle", mint]` | One per ST22 mint |
| OFACOracle | `[b"ofac-oracle"]` | Global singleton |
| AMLOracle | `[b"aml-oracle", wallet]` | One per wallet |

---

## 8. Relay Service Architecture

### 8.1 Service Registry

| Service | Process | Restart Policy | Health Check |
|---|---|---|---|
| `custody-relay` | pm2 managed | Auto-restart on crash | `/health` endpoint + slot age check |
| `ofac-indexer` | pm2 managed | Auto-restart on crash | `/health` endpoint + staleness check |
| `aml-bridge` | pm2 managed | Auto-restart on crash | `/health` endpoint + provider status |
| `twap-consumer` | pm2 managed | Auto-restart on crash | `/health` endpoint + observation count |
| `edgar-pipeline` | pm2 managed | Auto-restart on crash | `/health` endpoint + last batch time |

### 8.2 Infrastructure

```
┌────────────────────────────────────────────────┐
│           Kubernetes (EKS)                      │
├────────────────────────────────────────────────┤
│  custody-relay     │  Dedicated pod (critical)  │
│  ofac-indexer      │  Shared pod               │
│  aml-bridge        │  Shared pod               │
│  twap-consumer     │  Shared pod               │
│  edgar-pipeline    │  Shared pod               │
├────────────────────────────────────────────────┤
│  Helius RPC        │  Primary Solana connection │
│  Triton RPC        │  Failover connection       │
│  MongoDB Atlas     │  Cache + state storage     │
│  Datadog Agent     │  Metrics + logging         │
│  PagerDuty         │  Alert routing             │
└────────────────────────────────────────────────┘
```

### 8.3 Relay Key Management

| Service | Key Type | Storage | Rotation |
|---|---|---|---|
| custody-relay | Ed25519 (relay authority) | AWS KMS | Quarterly |
| ofac-indexer | Ed25519 (relay authority) | AWS KMS | Quarterly |
| aml-bridge | API keys (Chainalysis + TRM) | AWS Secrets Manager | Annual or on compromise |
| twap-consumer | Ed25519 (no write — read-only) | AWS KMS | Annual |
| edgar-pipeline | None (SEC API is public) | — | — |

---

## 9. Fail-Safe Cascade

When multiple oracles fail simultaneously, the cascade follows priority order:

```
CUSTODY ORACLE FAILS
  └─ IMMEDIATE: All transfers halt (Error 6001/6002)
     └─ Downstream: OFAC, AML, TWAP, EDGAR irrelevant
        (no transfers executing to check against)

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

## 10. Health Monitoring

### 10.1 Monitoring Endpoints

| Endpoint | Checks | Alert On |
|---|---|---|
| `GET /health/custody` | Oracle freshness (slot age), signature validity, discrepancy status | Slot age > 5 |
| `GET /health/ofac` | SDN list age, entry count, refresh status | Age > 12h |
| `GET /health/aml` | Provider API availability, cache hit rate, avg score latency | Timeout > 2s |
| `GET /health/twap` | Observation count, TWAP staleness, Pyth feed status | Observations < 60 |
| `GET /health/edgar` | Last RSS poll, last batch completion, pipeline status | Batch > 36h old |

### 10.2 Datadog Dashboards

| Dashboard | Key Metrics |
|---|---|
| **Oracle Overview** | All 5 oracle statuses, global health score |
| **Custody Deep Dive** | Attestation latency histogram, slot age trend, discrepancy counter (should always be 0) |
| **OFAC/AML** | SDN list freshness, AML query latency by provider, score distribution histogram |
| **TWAP/Circuit Breaker** | TWAP vs spot price, observation count, breaker trigger count |
| **EDGAR Pipeline** | Filing processing latency, RSS poll success rate, batch completion times |

### 10.3 Alert Thresholds

| Alert | Condition | Severity | Escalation |
|---|---|---|---|
| Custody oracle stale | Slot age > 5 | P0 | CTO + all multi-sig holders |
| Custody discrepancy | `discrepancy_detected == true` | P0 | CTO + Legal Counsel + Empire |
| OFAC stale >24h | `last_refresh` > 24h ago | P1 | CTO + compliance |
| AML both providers down | Both Chainalysis + TRM timeout | P1 | CTO + DevOps |
| TWAP unavailable >5 min | Observation count < 60 or feed stale | P2 | On-call engineer |
| EDGAR batch failed | Last batch > 36h ago | P2 | On-call engineer |
| Relay service crash | pm2 status ≠ online | P2 | On-call engineer |
| RPC failover triggered | Primary Helius → Triton backup | P2 | DevOps |

---

## 11. Failure Injection Testing

Chaos testing validates that fail-safes work correctly under degraded conditions.

### 11.1 Test Scenarios

| Test | Method | Expected Behavior | Frequency |
|---|---|---|---|
| **Custody relay killed** | `pm2 stop custody-relay` | All transfers halt after 1 slot stale. Error 6002. | Monthly |
| **Empire API returns 500** | Mock error response | Relay retries 3x, then stale. Transfers halt. | Monthly |
| **False custody discrepancy** | Inject `common_b_balance ≠ token_supply` | Error 6001 on all transfers. P0 alert. | Quarterly |
| **OFAC indexer killed** | `pm2 stop ofac-indexer` | Cached SDN list used <24h. Halt >48h. | Monthly |
| **Both AML providers timeout** | Network partition on AML bridge | Cached scores used <6h. New wallets blocked. | Monthly |
| **Pyth feed stale** | Mock stale Pyth data | Circuit breaker disabled after 5 min. P2 alert. | Monthly |
| **EDGAR RSS down** | Block SEC RSS endpoint | Last batch used. IDOS flagged stale. P2 alert. | Monthly |
| **RPC failover** | Block Helius endpoint | Automatic failover to Triton. P2 alert. | Monthly |
| **All oracles fail simultaneously** | Kill all relay services | All transfers halt (custody fail-safe dominates). P0. | Quarterly |

### 11.2 Running Chaos Tests

```bash
# Individual oracle failure
./scripts/chaos/kill-custody-relay.sh
./scripts/chaos/kill-ofac-indexer.sh
./scripts/chaos/inject-custody-discrepancy.sh

# Full cascade test
./scripts/chaos/full-oracle-failure.sh

# Verify recovery
./scripts/chaos/verify-recovery.sh
```

---

## 12. Key Rotation

### 12.1 Rotation Schedule

| Key | Rotation | Process |
|---|---|---|
| Empire Ed25519 (attestation) | Empire-managed per §17A | Empire rotates → new pubkey registered on-chain via multi-sig |
| Relay authority keys | Quarterly | New key generated in AWS KMS → governance proposal → 48h timelock → on-chain update |
| Chainalysis API key | Annual | Rotate in Secrets Manager → restart aml-bridge |
| TRM Labs API key | Annual | Rotate in Secrets Manager → restart aml-bridge |

### 12.2 Empire Key Rotation

```
1. Empire generates new Ed25519 keypair (HSM-backed)
2. Empire communicates new public key to OTCM via secure channel
3. OTCM creates governance proposal to update empire_pubkey on CustodyOracle
4. 48-hour timelock
5. 3-of-5 multi-sig executes on-chain update
6. Old key deauthorized in same transaction
7. Verification: next attestation signed with new key, verified on-chain
```

---

## 13. Troubleshooting

### 13.1 Common Issues

| Symptom | Diagnosis | Resolution |
|---|---|---|
| All transfers failing with 6002 | Custody oracle stale | Check `pm2 status custody-relay`. Verify Helius RPC. Restart relay. |
| Transfers failing with 6005 | OFAC oracle stale >48h | Check `pm2 status ofac-indexer`. Verify Treasury API access. Restart indexer. |
| New wallets rejected with 6006 | AML providers unreachable | Check Chainalysis + TRM API keys. Verify network. Restart aml-bridge. |
| Circuit breaker stuck active | TWAP stale or miscalculated | Check Pyth feed status. Verify observation count ≥ 60. Restart twap-consumer. |
| Issuer tokens halted unexpectedly | Control 12 detected enforcement action | Check EDGAR pipeline logs. Verify 8-K filing. May be correct behavior. |
| AML scores all returning 0 | API key expired | Rotate API keys in AWS Secrets Manager. Restart aml-bridge. |
| Oracle accounts not found | PDAs not initialized | Run `scripts/initialize-oracles.ts` for the affected mint. |

### 13.2 Diagnostic Commands

```bash
# Check custody oracle freshness
anchor account otcm_oracle_aggregator CustodyOracle \
  --provider.cluster mainnet | jq '.attestationSlot'
# Compare with: solana slot

# Check OFAC oracle age
anchor account otcm_oracle_aggregator OFACOracle \
  --provider.cluster mainnet | jq '.lastRefresh'

# Check AML score for a wallet
curl https://api.cedex.market/v1/oracle/aml/9aB2xY... | jq

# Check all oracle health
curl https://api.cedex.market/v1/health | jq '.oracle_status'

# View relay service logs
pm2 logs custody-relay --lines 100
pm2 logs ofac-indexer --lines 100
pm2 logs aml-bridge --lines 100
```

---

## Related Documentation

- [Smart Contract Reference](Smart-Contract-Reference) — Oracle account schemas and update instructions
- [Security Model](Security-Model) — Oracle attack surface analysis and fail-safe design
- [Deployment Guide](Deployment-Guide) — Oracle relay service deployment
- [Whitepaper V8 Section 6](Whitepaper-V8) — Oracle Network architecture

---

*OTCM Protocol Oracle Integration Guide · V8.0 · March 2026*
