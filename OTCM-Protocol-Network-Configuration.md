# OTCM Protocol Network Configuration

**Program IDs · RPC Endpoints · Oracle Accounts · Multi-Sig Addresses · Parameters**

Authoritative reference for all deployed program addresses, infrastructure endpoints, oracle account addresses, multi-sig configurations, and production parameters across mainnet and devnet environments. This page is updated with every deployment.

---

## Table of Contents

1. Program IDs
2. RPC Configuration
3. Oracle Accounts
4. Multi-Sig Wallets
5. Global Pool Accounts
6. Production Parameters
7. SDK Configuration
8. Environment Variables
9. Token-2022 Program Reference
10. Verification Commands

---

## 1. Program IDs

### Mainnet-Beta

| Program | Program ID | Upgrade Authority | Status |
|---|---|---|---|
| `otcm_transfer_hook` | `OTCMhk...` | 5-of-9 multi-sig + 24h timelock | Deployed |
| `otcm_amm` | `OTCMam...` | 5-of-9 multi-sig + 24h timelock | Deployed |
| `otcm_liquidity_pool` | `OTCMpl...` | **None — immutable** | Deployed |
| `otcm_governance` | `OTCMgv...` | 3-of-5 multi-sig | Deployed |
| `otcm_oracle_aggregator` | `OTCMor...` | 5-of-9 multi-sig + 24h timelock | Deployed |

### Devnet

| Program | Program ID | Upgrade Authority | Status |
|---|---|---|---|
| `otcm_transfer_hook` | `OTCMhkDev...` | Deployer keypair | Deployed |
| `otcm_amm` | `OTCMamDev...` | Deployer keypair | Deployed |
| `otcm_liquidity_pool` | `OTCMplDev...` | Deployer keypair | Deployed |
| `otcm_governance` | `OTCMgvDev...` | Deployer keypair | Deployed |
| `otcm_oracle_aggregator` | `OTCMorDev...` | Deployer keypair | Deployed |

### External Programs

| Program | Program ID | Network | Purpose |
|---|---|---|---|
| SPL Token-2022 | `TokenzQdBNbLqP5VEhdkAS6EPFLC1PHnBqCXEpPxuEb` | All | Token standard with Transfer Hook |
| SPL Token (legacy) | `TokenkegQfeZyiNwAJbNbGKPFXCWuBvf9Ss623VQ5DA` | All | SOL transfers, USDC/PYUSD |
| Associated Token | `ATokenGPvbdGVxr1b2hvZbsiqW5xWH25efTNsLJA8knL` | All | ATA derivation |
| Ed25519 Precompile | `Ed25519SigVerify111111111111111111111111111` | All | Custody attestation verification |
| System Program | `11111111111111111111111111111111` | All | Account creation, SOL transfers |
| Sysvar Clock | `SysvarC1ock11111111111111111111111111111111` | All | Timestamp, slot |
| Sysvar Rent | `SysvarRent111111111111111111111111111111111` | All | Rent exemption |

> **Note:** Mainnet program IDs are populated at deployment (Q3 2026). Placeholder values shown above. This page will be updated with production addresses upon mainnet launch.

---

## 2. RPC Configuration

### Mainnet-Beta

| Parameter | Value |
|---|---|
| **Primary RPC** | `https://mainnet.helius-rpc.com/?api-key=<OTCM_KEY>` |
| **Fallback RPC** | `https://otcm-triton.rpcpool.com` |
| **WebSocket** | `wss://mainnet.helius-rpc.com/?api-key=<OTCM_KEY>` |
| **Provider** | Helius (dedicated cluster) |
| **Fallback provider** | Triton (backup) |
| **Commitment (reads)** | `confirmed` |
| **Commitment (settlement)** | `finalized` |
| **Preflight simulation** | Enabled |
| **Priority fee strategy** | Dynamic — Jito tip based on congestion |
| **Max retries** | 3 (exponential backoff: 1s, 2s, 4s) |
| **Timeout** | 30 seconds |

### Devnet

| Parameter | Value |
|---|---|
| **Primary RPC** | `https://devnet.helius-rpc.com/?api-key=<OTCM_KEY>` |
| **Fallback RPC** | `https://api.devnet.solana.com` |
| **WebSocket** | `wss://devnet.helius-rpc.com/?api-key=<OTCM_KEY>` |
| **Commitment** | `confirmed` |
| **Preflight** | Enabled |
| **Priority fee** | None |
| **Max retries** | 3 |

### Localnet

| Parameter | Value |
|---|---|
| **RPC** | `http://localhost:8899` |
| **WebSocket** | `ws://localhost:8900` |
| **Commitment** | `confirmed` |

### Rate Limits

| Tier | Requests/sec | sendTransaction/sec | Provider |
|---|---|---|---|
| **OTCM Production** | 500+ | 100+ | Helius dedicated |
| **OTCM Devnet** | 100 | 25 | Helius shared |
| **Public fallback** | Rate limited | Rate limited | Triton / Solana public |

### Failover Behavior

```
PRIMARY (Helius) ──request──► Success → return
         │
         └── Failure (timeout / 5xx / rate limit)
              │
              ▼
         FALLBACK (Triton) ──request──► Success → return
              │
              └── Failure
                   │
                   ▼
              ERROR → retry with exponential backoff (1s, 2s, 4s)
              After 3 retries → surface error to caller
              P2 alert raised on failover trigger
```

---

## 3. Oracle Accounts

### Mainnet PDA Accounts

| Oracle | PDA Seeds | Address | Cardinality |
|---|---|---|---|
| **CustodyOracle** | `[b"custody-oracle", mint]` | Per-mint derived | One per ST22 mint |
| **OFACOracle** | `[b"ofac-oracle"]` | `OFAC1111...` | Global singleton |
| **AMLOracle** | `[b"aml-oracle", wallet]` | Per-wallet derived | One per wallet |
| **SecurityConfig** | `[b"security-config", mint]` | Per-mint derived | One per ST22 mint |
| **HoldingPeriodAccount** | `[b"holding-period", mint, beneficiary]` | Per-pair derived | One per investor × mint |
| **ExtraAccountMetaList** | Token-2022 standard | Per-mint derived | One per ST22 mint |

### PDA Derivation Code

```typescript
import { PublicKey } from '@solana/web3.js';

function derivePDA(seeds: Buffer[], programId: PublicKey): [PublicKey, number] {
  return PublicKey.findProgramAddressSync(seeds, programId);
}

// SecurityConfig
const [securityConfig] = derivePDA(
  [Buffer.from('security-config'), mint.toBuffer()],
  TRANSFER_HOOK_PROGRAM_ID,
);

// HoldingPeriodAccount
const [holdingPeriod] = derivePDA(
  [Buffer.from('holding-period'), mint.toBuffer(), beneficiary.toBuffer()],
  TRANSFER_HOOK_PROGRAM_ID,
);

// CustodyOracle
const [custodyOracle] = derivePDA(
  [Buffer.from('custody-oracle'), mint.toBuffer()],
  ORACLE_AGGREGATOR_PROGRAM_ID,
);

// OFACOracle (singleton)
const [ofacOracle] = derivePDA(
  [Buffer.from('ofac-oracle')],
  ORACLE_AGGREGATOR_PROGRAM_ID,
);

// AMLOracle
const [amlOracle] = derivePDA(
  [Buffer.from('aml-oracle'), wallet.toBuffer()],
  ORACLE_AGGREGATOR_PROGRAM_ID,
);

// Pool
const [pool] = derivePDA(
  [Buffer.from('pool'), mint.toBuffer()],
  AMM_PROGRAM_ID,
);

// GlobalPool (singleton)
const [globalPool] = derivePDA(
  [Buffer.from('global-pool')],
  LIQUIDITY_POOL_PROGRAM_ID,
);
```

### Oracle Relay Service Endpoints

| Service | Internal Endpoint | Health Check |
|---|---|---|
| Custody Relay | `custody-relay:3001` | `GET /health` |
| OFAC Indexer | `ofac-indexer:3002` | `GET /health` |
| AML Bridge | `aml-bridge:3003` | `GET /health` |
| TWAP Consumer | `twap-consumer:3004` | `GET /health` |
| EDGAR Pipeline | `edgar-pipeline:3005` | `GET /health` |

### Oracle External Data Sources

| Oracle | External API | Authentication | Rate Limit |
|---|---|---|---|
| **Empire Custody** | `https://api.empirestocktransfer.com/v1/custody` | API key + IP whitelist | Per-block (~400ms) |
| **OFAC/SDN** | `https://api.treasury.gov/ofac/sdn` | None (public) | Hourly refresh |
| **Chainalysis KYT** | `https://api.chainalysis.com/v2/kyt` | API key | Per-transfer |
| **TRM Labs** | `https://api.trmlabs.com/v1/risk` | API key | Per-transfer |
| **Pyth Network** | On-chain (Solana native) | None | Sub-second |
| **SEC EDGAR RSS** | `https://www.sec.gov/cgi-bin/browse-edgar?RSS` | None (public) | 60-second polling |
| **SEC EDGAR EFTS** | `https://efts.sec.gov/LATEST/search-index` | None (public) | Daily batch |

---

## 4. Multi-Sig Wallets

### Mainnet Multi-Sig Addresses

| Multi-Sig | Address | Threshold | Signers | Purpose |
|---|---|---|---|---|
| **Upgrade Authority (5-of-9)** | `MSIG5of9...` | 5 of 9 | Geographically distributed | Transfer Hook, AMM, Oracle program upgrades |
| **Parameter Authority (3-of-5)** | `MSIG3of5...` | 3 of 5 | — | Fee, threshold, cooldown adjustments |
| **Emergency Authority (3-of-5 + Legal)** | `MSIG3of5...` | 3 of 5 + Legal Counsel | — | Control 42 regulatory freeze |

### Timelock Configuration

| Authority | Timelock | Cancellation |
|---|---|---|
| 5-of-9 (upgrade) | 24 hours | 2-of-5 during window |
| 3-of-5 (parameter) | 48 hours | 2-of-5 during window |
| Emergency (Control 42) | **None — immediate** | N/A |

### Signer Distribution

| Signer # | Jurisdiction | Key Storage | Backup |
|---|---|---|---|
| 1 | US East | Ledger Enterprise HSM | Encrypted cold backup |
| 2 | US West | Ledger Enterprise HSM | Encrypted cold backup |
| 3 | EU | Ledger Enterprise HSM | Encrypted cold backup |
| 4 | APAC | Ledger Enterprise HSM | Encrypted cold backup |
| 5 | US Central | Ledger Enterprise HSM | Encrypted cold backup |
| 6–9 | Distributed | Ledger Enterprise HSM | Encrypted cold backup |

No signer holds more than one signing position in any quorum. Key rotation follows the same multi-sig threshold as the actions the keys authorize.

---

## 5. Global Pool Accounts

### Mainnet

| Account | Address | Purpose |
|---|---|---|
| **GlobalPool PDA** | Derived: `[b"global-pool"]` | Pool state account |
| **SOL Vault** | `GPvault...` | SOL reserve (permanently locked) |
| **LP Mint** | `GPlpmint...` | LP mint (supply = 0, burned) |

### Pool Properties

| Property | Value | Verifiable? |
|---|---|---|
| LP supply | 0 (burned at initialization) | `solana account <LP_MINT> --output json \| jq '.data.parsed.info.supply'` |
| LP mint authority | None | `solana account <LP_MINT> --output json \| jq '.data.parsed.info.mintAuthority'` |
| Pool program upgrade authority | None (immutable) | `solana program show <POOL_PROGRAM_ID> \| grep Authority` |
| Withdrawal function | Does not exist in bytecode | Certora invariant E.3 |

---

## 6. Production Parameters

### Transfer Hook Parameters

| Parameter | Value | Governance Range | Immutable? |
|---|---|---|---|
| `max_wallet_percent` | 499 (4.99%) | 100–999 (1%–9.99%) | No |
| `circuit_breaker_threshold` | 3000 (30%) | 1000–5000 (10%–50%) | No |
| `circuit_breaker_cooldown` | 86,400 sec (24h) | 3,600–259,200 (1h–72h) | No |
| `price_impact_max_bps` | 200 (2%) | 100–500 (1%–5%) | No |
| `twap_window_secs` | 1,800 (30 min) | 900–3,600 (15min–1h) | No |
| `twap_min_observations` | 60 | — | **Yes** |
| `outlier_rejection_sigma` | 3 | — | **Yes** |
| `holding_period_rule_144` | 15,778,800 sec (6 months) | — | **Yes** |
| `holding_period_reg_s` | 31,536,000 sec (12 months) | — | **Yes** |

### Fee Configuration

| Parameter | Value (BPS) | Percentage |
|---|---|---|
| `total_fee` | 500 | 5.00% |
| `pool_fee` | 44 | 0.44% |
| `issuer_fee` | 200 | 2.00% |
| `staking_fee` | 150 | 1.50% |
| `protocol_fee` | 106 | 1.06% |

**Invariant:** `pool_fee + issuer_fee + staking_fee + protocol_fee == total_fee`

### Oracle Staleness Thresholds

| Oracle | Cache Valid | Warning | Halt |
|---|---|---|---|
| Custody | 1 slot (~400ms) | >3 slots | >1 slot (Error 6002) |
| OFAC | 24 hours | >12 hours | >48 hours (Error 6005) |
| AML | 6 hours | >3 hours | No score available (Error 6006) |
| TWAP | 5 minutes | >2 minutes | >5 minutes (breaker disabled) |
| EDGAR | 36 hours | >24 hours | No halt (continue with last batch) |

### Circuit Breaker Parameters

| Breaker | Trigger | Response | Cooldown |
|---|---|---|---|
| Price halt | >10% move in 5 minutes | 15-minute trading halt | Automatic on TWAP normalization |
| Price impact | >2% single-trade impact vs TWAP | Block trade (Error 6021) | Immediate (per-trade) |
| Volume halt | >30% daily sell by single wallet | 24-hour wallet halt | 24 hours |
| Oracle failure | Custody stale >1 slot | Halt ALL transfers | Until oracle restored |

### AML Risk Thresholds

| Score Range | Disposition | Action |
|---|---|---|
| 0–30 | Approve | Transfer proceeds |
| 31–70 | Enhanced review | Transfer proceeds, flagged for 24h compliance review |
| 71–100 | Reject | Transfer rejected (Error 6006) |

---

## 7. SDK Configuration

### Mainnet

```typescript
import { OtcmClient } from '@otcm-protocol/sdk';

const client = new OtcmClient({
  network: 'mainnet-beta',
  rpcEndpoint: 'https://mainnet.helius-rpc.com/?api-key=YOUR_KEY',
  wsEndpoint: 'wss://mainnet.helius-rpc.com/?api-key=YOUR_KEY',
  commitment: 'confirmed',
  jitoEnabled: true,
  priorityFee: 'auto',
  maxRetries: 3,
  timeoutMs: 30_000,
});
```

### Devnet

```typescript
const client = new OtcmClient({
  network: 'devnet',
  rpcEndpoint: 'https://devnet.helius-rpc.com/?api-key=YOUR_KEY',
  commitment: 'confirmed',
  jitoEnabled: false,
  priorityFee: 'none',
});
```

### Localnet

```typescript
const client = new OtcmClient({
  network: 'localnet',
  rpcEndpoint: 'http://localhost:8899',
});
```

---

## 8. Environment Variables

### Production (.env.mainnet)

```bash
# ── Network ──────────────────────────────────────────
SOLANA_CLUSTER=mainnet-beta
RPC_ENDPOINT=https://mainnet.helius-rpc.com/?api-key=<HELIUS_KEY>
WS_ENDPOINT=wss://mainnet.helius-rpc.com/?api-key=<HELIUS_KEY>
FALLBACK_RPC=https://otcm-triton.rpcpool.com

# ── MEV Protection ───────────────────────────────────
JITO_ENABLED=true
JITO_BLOCK_ENGINE=https://mainnet.block-engine.jito.wtf
JITO_TIP_ACCOUNT=<JITO_TIP_ACCOUNT>

# ── Program IDs ──────────────────────────────────────
HOOK_PROGRAM_ID=<MAINNET_HOOK_ID>
AMM_PROGRAM_ID=<MAINNET_AMM_ID>
POOL_PROGRAM_ID=<MAINNET_POOL_ID>
GOV_PROGRAM_ID=<MAINNET_GOV_ID>
ORACLE_PROGRAM_ID=<MAINNET_ORACLE_ID>

# ── Oracle APIs ──────────────────────────────────────
EMPIRE_API_ENDPOINT=https://api.empirestocktransfer.com/v1
EMPIRE_ED25519_PUBKEY=<EMPIRE_PUBLIC_KEY>
OFAC_API_ENDPOINT=https://api.treasury.gov/ofac/sdn
CHAINALYSIS_API_KEY=<CHAINALYSIS_KEY>
TRM_API_KEY=<TRM_KEY>
PYTH_PRICE_FEED_ID=<PYTH_SOL_USD_FEED>

# ── CEDEX API ────────────────────────────────────────
CEDEX_API_BASE=https://api.cedex.market/v1
CEDEX_WS_BASE=wss://api.cedex.market/ws/v1

# ── Monitoring ───────────────────────────────────────
DATADOG_API_KEY=<DD_KEY>
PAGERDUTY_ROUTING_KEY=<PD_KEY>
LOG_LEVEL=info

# ── Multi-Sig ────────────────────────────────────────
UPGRADE_MULTISIG=<5_OF_9_ADDRESS>
PARAM_MULTISIG=<3_OF_5_ADDRESS>
EMERGENCY_MULTISIG=<3_OF_5_ADDRESS>
```

### Development (.env.devnet)

```bash
SOLANA_CLUSTER=devnet
RPC_ENDPOINT=https://devnet.helius-rpc.com/?api-key=<HELIUS_KEY>
FALLBACK_RPC=https://api.devnet.solana.com
JITO_ENABLED=false

HOOK_PROGRAM_ID=<DEVNET_HOOK_ID>
AMM_PROGRAM_ID=<DEVNET_AMM_ID>
POOL_PROGRAM_ID=<DEVNET_POOL_ID>
GOV_PROGRAM_ID=<DEVNET_GOV_ID>
ORACLE_PROGRAM_ID=<DEVNET_ORACLE_ID>

# Devnet uses simulated oracle data
EMPIRE_API_ENDPOINT=https://api.devnet.otcm.io/mock-empire
CHAINALYSIS_API_KEY=devnet-test-key
TRM_API_KEY=devnet-test-key

CEDEX_API_BASE=https://api.devnet.cedex.market/v1
LOG_LEVEL=debug
```

### Local (.env.local)

```bash
SOLANA_CLUSTER=localnet
RPC_ENDPOINT=http://localhost:8899
JITO_ENABLED=false

# Local programs deployed by `anchor deploy`
HOOK_PROGRAM_ID=<LOCAL_HOOK_ID>
AMM_PROGRAM_ID=<LOCAL_AMM_ID>
POOL_PROGRAM_ID=<LOCAL_POOL_ID>
GOV_PROGRAM_ID=<LOCAL_GOV_ID>
ORACLE_PROGRAM_ID=<LOCAL_ORACLE_ID>

LOG_LEVEL=debug
```

---

## 9. Token-2022 Program Reference

### Key Addresses

| Component | Address |
|---|---|
| Token-2022 Program | `TokenzQdBNbLqP5VEhdkAS6EPFLC1PHnBqCXEpPxuEb` |
| Associated Token Program | `ATokenGPvbdGVxr1b2hvZbsiqW5xWH25efTNsLJA8knL` |

### ST22 Mint Extensions

Every ST22 mint is created with these Token-2022 extensions:

| Extension | Purpose | Permanent? |
|---|---|---|
| **Transfer Hook** | Points to `otcm_transfer_hook` program — 42 controls on every transfer | **Yes — cannot be removed** |
| **Metadata** | On-chain: issuer name, symbol, CUSIP, classification | Yes |
| **Transfer Fee** | 5% protocol fee enforced at token program level | Yes |
| **Permanent Delegate** | Empire Stock Transfer — emergency freeze capability | Yes |

### Verifying a Mint's Extensions

```bash
# Get all extensions for an ST22 mint
solana account <MINT_ADDRESS> --output json | \
  jq '.data.parsed.info.extensions'

# Expected output includes:
# - transferHook: { programId: "<OTCM_HOOK_PROGRAM>" }
# - transferFeeConfig: { ... }
# - metadata: { name, symbol, uri }
```

### Settlement Tokens

| Stablecoin | Mint Address (Mainnet) | Program | Decimals |
|---|---|---|---|
| **USDC** (Circle) | `EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v` | SPL Token | 6 |
| **PYUSD** (PayPal/Paxos) | `2b1kV6DkPAnxd5ixfnxCpjxmKwqjjaYmCZfHsFu24GXo` | SPL Token | 6 |

---

## 10. Verification Commands

### Verify Program Deployment

```bash
# Check all 5 programs are deployed
for PROG in $HOOK_ID $AMM_ID $POOL_ID $GOV_ID $ORACLE_ID; do
  echo "$(solana program show $PROG 2>&1 | head -1)"
done
```

### Verify Upgrade Authorities

```bash
# Transfer Hook — should be 5-of-9 multi-sig
solana program show $HOOK_PROGRAM_ID | grep "Authority"

# AMM — should be 5-of-9 multi-sig
solana program show $AMM_PROGRAM_ID | grep "Authority"

# Liquidity Pool — should be "none" (IMMUTABLE)
solana program show $POOL_PROGRAM_ID | grep "Authority"

# Governance — should be 3-of-5 multi-sig
solana program show $GOV_PROGRAM_ID | grep "Authority"

# Oracle — should be 5-of-9 multi-sig
solana program show $ORACLE_PROGRAM_ID | grep "Authority"
```

### Verify Transfer Hook on Mint

```bash
# Confirm hook is attached and points to OTCM program
solana account <MINT_ADDRESS> --output json | \
  jq '.data.parsed.info.extensions[] | select(.extension == "transferHook")'

# Expected: { "extension": "transferHook", "state": { "programId": "<HOOK_ID>" } }
```

### Verify Oracle Health

```bash
# Custody oracle freshness
curl -s https://api.cedex.market/v1/oracle/<MINT>/custody | jq '{
  ratio: .ratio,
  ed25519_verified: .ed25519_verified,
  slot_age: .slot_age,
  discrepancy: .discrepancy_detected
}'

# OFAC oracle status
curl -s https://api.cedex.market/v1/oracle/ofac/status | jq '{
  is_fresh: .is_fresh,
  entry_count: .entry_count,
  last_refresh: .last_refresh
}'

# Full system health
curl -s https://api.cedex.market/v1/health | jq '.oracle_status'
```

### Verify Global Pool

```bash
# LP supply must be 0 (burned)
spl-token supply <LP_MINT> --program-id TokenzQdBNbLqP5VEhdkAS6EPFLC1PHnBqCXEpPxuEb

# Pool program must have no upgrade authority
solana program show $POOL_PROGRAM_ID | grep "Authority"
# Expected: "Authority: none"
```

### Verify SecurityConfig Parameters

```bash
# Read SecurityConfig for a specific mint
anchor account otcm_transfer_hook SecurityConfig \
  --provider.cluster mainnet | jq '{
    max_wallet_percent: .maxWalletPercent,
    price_impact_max_bps: .priceImpactMaxBps,
    circuit_breaker_threshold: .circuitBreakerThreshold,
    holding_period_enabled: .holdingPeriodConfig.enabled,
    is_paused: .isPaused
  }'
```

### Quick Health Check Script

```bash
#!/bin/bash
# scripts/quick-health.sh — run from any machine with curl + jq

API="https://api.cedex.market/v1"

echo "=== OTCM Protocol Health Check ==="
echo ""

# System health
HEALTH=$(curl -s "$API/health")
echo "Status: $(echo $HEALTH | jq -r '.status')"
echo "Version: $(echo $HEALTH | jq -r '.version')"
echo "Solana slot: $(echo $HEALTH | jq -r '.solana_slot')"
echo "MEV protection: $(echo $HEALTH | jq -r '.mev_protection')"
echo ""

# Oracle status
echo "--- Oracles ---"
echo "Custody: $(echo $HEALTH | jq -r '.oracle_status.custody')"
echo "OFAC:    $(echo $HEALTH | jq -r '.oracle_status.ofac')"
echo "AML:     $(echo $HEALTH | jq -r '.oracle_status.aml')"
echo "TWAP:    $(echo $HEALTH | jq -r '.oracle_status.twap')"
echo "EDGAR:   $(echo $HEALTH | jq -r '.oracle_status.edgar')"
echo ""

# Circuit breaker
echo "Circuit breaker (global): $(echo $HEALTH | jq -r '.circuit_breaker_global')"
echo ""
echo "=== Done ==="
```

---

## Related Documentation

- [Deployment Guide](Deployment-Guide) — How to deploy and initialize all programs
- [Oracle Integration Guide](Oracle-Integration-Guide) — Oracle relay service configuration
- [SDK Reference](SDK-Reference) — SDK initialization using these endpoints
- [Smart Contract Reference](Smart-Contract-Reference) — Program instruction specifications
- [Security Model](Security-Model) — Multi-sig architecture and key management

---

*OTCM Protocol Network Configuration · V8.0 · March 2026*
*Updated: [DATE] — Last deployment: [DEPLOY_TX]*
