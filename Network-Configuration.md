<html><head></head><body><h1>RWA Tokens Network Configuration</h1>
<p><strong>Program IDs · RPC Endpoints · Oracle Accounts · Multi-Sig Addresses · Stablecoin Settlement · Module Overlay Endpoints · Production Parameters</strong></p>
<p>Authoritative reference for all deployed program addresses, infrastructure endpoints, oracle account addresses, multi-sig configurations, stablecoin settlement programs, module overlay services, and production parameters across Mainnet-Beta, Devnet, and Localnet environments. This page is updated with every deployment.</p>
<blockquote>
<p><strong>Why this document is the single source of truth.</strong> Integrators (institutional desks, issuer counsel, compliance officers) need exact identifiers — program IDs, PDA seeds, multi-sig addresses, stablecoin mints — to verify on-chain state independently. A copy-pasted address from a tweet or an outdated wiki is a phishing vector. This document is the only authoritative source; every other location should link here, not duplicate values [1].</p>
</blockquote>
<hr>
<h2>Table of Contents</h2>
<ol>
<li>Program IDs</li>
<li>RPC Configuration</li>
<li>Oracle Accounts and PDAs</li>
<li>Multi-Sig Wallets</li>
<li>Global Pool Accounts</li>
<li>Stablecoin Settlement (USDC / PYUSD)</li>
<li>Production Parameters</li>
<li><strong>Module Overlay Service Endpoints</strong></li>
<li>SDK Configuration</li>
<li>Environment Variables</li>
<li>Token-2022 Program Reference</li>
<li>Verification Commands</li>
<li>References</li>
</ol>
<hr>
<h2>1. Program IDs</h2>
<h3>1.1 Mainnet-Beta</h3>

Program | Program ID | Upgrade Authority | Status
-- | -- | -- | --
rwa_transfer_hook | RWAhk... (populated at deployment) | 5-of-9 multi-sig + 24h timelock | Pending Q3 2026
rwa_amm | RWAam... | 5-of-9 multi-sig + 24h timelock | Pending Q3 2026
rwa_liquidity_pool | RWApl... | None — immutable | Pending Q3 2026
rwa_governance | RWAgv... | 3-of-5 multi-sig | Pending Q3 2026
rwa_oracle_aggregator | RWAor... | 5-of-9 multi-sig + 24h timelock | Pending Q3 2026


<h3>11.2 Mint Initialization Pattern</h3>
<pre><code class="language-typescript">import {
  TOKEN_2022_PROGRAM_ID,
  createInitializeMintInstruction,
  createInitializeTransferHookInstruction,
  ExtensionType,
  getMintLen,
} from "@solana/spl-token";

const extensions = [ExtensionType.TransferHook, ExtensionType.MetadataPointer];
const mintLen = getMintLen(extensions);

// Order matters: extensions MUST be initialized before mint init
const tx = new Transaction()
  .add(SystemProgram.createAccount({ /* ... */ space: mintLen }))
  .add(createInitializeTransferHookInstruction(
    mintAddress,
    issuerAuthority,
    TRANSFER_HOOK_PROGRAM_ID,
    TOKEN_2022_PROGRAM_ID,
  ))
  .add(createInitializeMetadataPointerInstruction(/* ... */))
  .add(createInitializeMintInstruction(
    mintAddress,
    decimals,
    issuerAuthority,
    null,                    // freezeAuthority — null (no freeze on mint level)
    TOKEN_2022_PROGRAM_ID,
  ));
</code></pre>
<blockquote>
<p><strong>Why no <code>PermanentDelegate</code>.</strong> The <code>PermanentDelegate</code> extension would let a single key revoke any holder's tokens at any time. This breaks the self-custody guarantee that Empire's §17A custody and the on-chain MSF jointly establish. Control 42 (regulatory freeze) is the only mechanism for involuntary movement, and it requires Legal Counsel + 3-of-5 multi-sig with a documented legal basis [19].</p>
</blockquote>
<hr>
<h2>12. Verification Commands</h2>
<h3>12.1 System Health</h3>
<pre><code class="language-bash"># Quick health check
curl -s https://api.cedex.market/v1/health | jq '{
  status:                   .status,
  version:                  .version,
  solana_slot:              .solana_slot,
  rpc_provider:             .rpc_provider,
  oracle_status:            .oracle_status,
  circuit_breaker_global:   .circuit_breaker_global,
  mev_protection:           .mev_protection
}'
</code></pre>
<h3>12.2 Custody Oracle (per mint)</h3>
<pre><code class="language-bash">curl -s "https://api.cedex.market/v1/oracle/&lt;MINT&gt;/custody" | jq '{
  mint:                  .mint,
  common_b_balance:      .common_b_balance,
  token_supply:          .token_supply,
  ratio:                 .ratio,
  ed25519_verified:      .ed25519_verified,
  slot_age:              .slot_age,
  discrepancy:           .discrepancy_detected
}'
</code></pre>
<h3>12.3 OFAC Oracle</h3>
<pre><code class="language-bash">curl -s https://api.cedex.market/v1/oracle/ofac/status | jq '{
  is_fresh:        .is_fresh,
  entry_count:     .entry_count,
  last_refresh:    .last_refresh,
  staleness_secs:  .staleness_secs
}'
</code></pre>
<h3>12.4 Global Pool Verification</h3>
<pre><code class="language-bash"># LP supply must be 0 (burned)
spl-token supply &lt;LP_MINT&gt; --program-id TokenzQdBNbLqP5VEhdkAS6EPFLC1PHnBqCXEpPxuEb
# Expected: 0

# LP mint authority must be None
solana account &lt;LP_MINT&gt; --output json | jq '.data.parsed.info.mintAuthority'
# Expected: null

# Pool program must have no upgrade authority
solana program show &lt;POOL_PROGRAM_ID&gt; | grep "Authority"
# Expected: "Authority: none"
</code></pre>
<h3>12.5 SecurityConfig Parameters (per mint)</h3>
<pre><code class="language-bash">anchor account rwa_transfer_hook SecurityConfig \
  --provider.cluster mainnet | jq '{
    max_wallet_percent:         .maxWalletPercent,
    price_impact_max_bps:       .priceImpactMaxBps,
    circuit_breaker_threshold:  .circuitBreakerThreshold,
    circuit_breaker_cooldown:   .circuitBreakerCooldown,
    twap_window_secs:           .twapWindowSecs,
    holding_period_enabled:     .holdingPeriodConfig.enabled,
    is_paused:                  .isPaused
  }'
</code></pre>
<h3>12.6 On-Chain Bytecode SHA-256 (audit chain link)</h3>
<pre><code class="language-bash"># Dump on-chain program
solana program dump &lt;PROGRAM_ID&gt; /tmp/onchain.so --url mainnet

# Compute hash
sha256sum /tmp/onchain.so

# Compare against published release SHA-256 (in repo's CHANGELOG.md and audit attestation)
</code></pre>
<h3>12.7 Quick Health Script</h3>
<pre><code class="language-bash">#!/bin/bash
# scripts/quick-health.sh — run from any machine with curl + jq

API="https://api.cedex.market/v1"

echo "=== RWA Tokens Health Check ==="
echo ""

HEALTH=$(curl -s "$API/health")
echo "Status:           $(echo $HEALTH | jq -r '.status')"
echo "Version:          $(echo $HEALTH | jq -r '.version')"
echo "Solana slot:      $(echo $HEALTH | jq -r '.solana_slot')"
echo "RPC provider:     $(echo $HEALTH | jq -r '.rpc_provider')"
echo "MEV protection:   $(echo $HEALTH | jq -r '.mev_protection')"
echo ""

echo "--- Oracles ---"
echo "Custody:  $(echo $HEALTH | jq -r '.oracle_status.custody')"
echo "OFAC:     $(echo $HEALTH | jq -r '.oracle_status.ofac')"
echo "AML:      $(echo $HEALTH | jq -r '.oracle_status.aml')"
echo "TWAP:     $(echo $HEALTH | jq -r '.oracle_status.twap')"
echo "EDGAR:    $(echo $HEALTH | jq -r '.oracle_status.edgar')"
echo ""

echo "Circuit breaker (global): $(echo $HEALTH | jq -r '.circuit_breaker_global')"
echo ""
echo "=== Done ==="
</code></pre>
<hr>
<h2>13. References</h2>
<ul>
<li>[1] OWASP Top 10 — A06:2021 Vulnerable and Outdated Components. Authoritative configuration source pattern.</li>
<li>[2] SPL Token-2022 Transfer Hook Extension specification. https://spl.solana.com/token-2022/extensions</li>
<li>[3] Solana Ed25519 program documentation (~120 CU per check). https://docs.solana.com/developing/runtime-facilities/programs#ed25519-program</li>
<li>[4] Certora Prover Solana documentation — invariant E.3 (pool non-extractability). https://docs.certora.com/en/latest/docs/solana/index.html</li>
<li>[5] Jito Labs. <em>Block Engine and MEV protection for Solana.</em> https://jito.wtf</li>
<li>[6] Beta 2 (MSPC, November 2025) post-mortem. RPC capacity exhaustion → cooldown bypass at &gt;50 sendTx/sec. Architectural fix: dedicated Helius cluster (500+ req/sec) + Triton failover. See Whitepaper V8 §11.3.</li>
<li>[7] Solana documentation. <em>Program-Derived Addresses.</em> https://docs.solana.com/developing/programming-model/calling-between-programs#program-derived-addresses</li>
<li>[8] U.S. Securities and Exchange Commission. <em>Joint Staff Statement on Tokenized Securities.</em> January 28, 2026.</li>
<li>[9] <em>Guiding and Establishing National Innovation for U.S. Stablecoins (GENIUS) Act.</em> H.R. 4766, 118th Cong. (2024).</li>
<li>[10] Bank Secrecy Act, 31 U.S.C. §5311 et seq.; 31 CFR §1010 (recordkeeping).</li>
<li>[11] Securities Act Rule 144, 17 CFR §230.144.</li>
<li>[12] Regulation S, 17 CFR §230.901 <em>et seq.</em></li>
<li>[13] 26 U.S.C. §897 (FIRPTA); 26 U.S.C. §1445 (withholding); 26 CFR §1.1445.</li>
<li>[14] Nevada Revised Statutes Chapter 92A — Mergers, Conversions, Exchanges, and Domestications. §92A.105.</li>
<li>[15] 31 CFR Part 800 — Regulations Pertaining to Certain Investments in the United States by Foreign Persons (CFIUS).</li>
<li>[16] U.S. Geological Survey. <em>2022 Final List of Critical Minerals.</em> 87 Fed. Reg. 10381 (Feb. 24, 2022).</li>
<li>[17] Federal Mine Safety and Health Act of 1977, 30 U.S.C. §801 <em>et seq.</em> MSHA Pattern of Violations criteria, 30 CFR Part 104.</li>
<li>[18] Export Administration Regulations, 15 CFR Parts 730–774; International Traffic in Arms Regulations, 22 CFR Parts 120–130.</li>
<li>[19] U.S. Securities and Exchange Commission and U.S. Commodity Futures Trading Commission. <em>Joint Release Nos. 33-11412 and 34-105020 — Project Crypto.</em> March 17, 2026.</li>
</ul>
<hr>
<h2>Related Documentation</h2>
<ul>
<li><a href="https://claude.ai/chat/Deployment-Guide">Deployment Guide</a> — How to deploy and initialize all programs</li>
<li><a href="https://claude.ai/chat/Oracle-Integration-Guide">Oracle Integration Guide</a> — Oracle relay service configuration</li>
<li><a href="https://claude.ai/chat/SDK-Reference">SDK Reference</a> — SDK initialization using these endpoints</li>
<li><a href="https://claude.ai/chat/Smart-Contract-Reference">Smart Contract Reference</a> — Program instruction specifications and 42-control catalog</li>
<li><a href="https://claude.ai/chat/Security-Model">Security Model</a> — Multi-sig architecture and key management</li>
<li><a href="https://claude.ai/chat/Compliance-Integration-Guide">Compliance Integration Guide</a> — Regulatory mapping and three-module overlays</li>
<li><a href="https://claude.ai/chat/Incident-Response-Playbook">Incident Response Playbook</a> — Module-aware runbooks; Control 42 procedure</li>
<li><a href="https://claude.ai/chat/Testing-Guide">Testing Guide</a> — Build reproducibility and SHA-256 verification chain</li>
</ul>
<hr>
<p><em>RWA Tokens Network Configuration · Groovy Company, Inc. · CIK 1499275 · Wyoming · Confidential</em>
<em>Updated: [DATE] — Last deployment: [DEPLOY_TX_SIGNATURE]</em></p></body></html># RWA Tokens Network Configuration

**Program IDs · RPC Endpoints · Oracle Accounts · Multi-Sig Addresses · Stablecoin Settlement · Module Overlay Endpoints · Production Parameters**

Authoritative reference for all deployed program addresses, infrastructure endpoints, oracle account addresses, multi-sig configurations, stablecoin settlement programs, module overlay services, and production parameters across Mainnet-Beta, Devnet, and Localnet environments. This page is updated with every deployment.

> **Why this document is the single source of truth.** Integrators (institutional desks, issuer counsel, compliance officers) need exact identifiers — program IDs, PDA seeds, multi-sig addresses, stablecoin mints — to verify on-chain state independently. A copy-pasted address from a tweet or an outdated wiki is a phishing vector. This document is the only authoritative source; every other location should link here, not duplicate values [1].

---

## Table of Contents

1. Program IDs
2. RPC Configuration
3. Oracle Accounts and PDAs
4. Multi-Sig Wallets
5. Global Pool Accounts
6. Stablecoin Settlement (USDC / PYUSD)
7. Production Parameters
8. **Module Overlay Service Endpoints**
9. SDK Configuration
10. Environment Variables
11. Token-2022 Program Reference
12. Verification Commands
13. References

---

## 1. Program IDs

### 1.1 Mainnet-Beta

| Program | Program ID | Upgrade Authority | Status |
|---|---|---|---|
| `rwa_transfer_hook` | `RWAhk...` *(populated at deployment)* | 5-of-9 multi-sig + 24h timelock | Pending Q3 2026 |
| `rwa_amm` | `RWAam...` | 5-of-9 multi-sig + 24h timelock | Pending Q3 2026 |
| `rwa_liquidity_pool` | `RWApl...` | **None — immutable** | Pending Q3 2026 |
| `rwa_governance` | `RWAgv...` | 3-of-5 multi-sig | Pending Q3 2026 |
| `rwa_oracle_aggregator` | `RWAor...` | 5-of-9 multi-sig + 24h timelock | Pending Q3 2026 |

### 1.2 Devnet

| Program | Program ID | Upgrade Authority | Status |
|---|---|---|---|
| `rwa_transfer_hook` | `RWAhkDev...` | Deployer keypair | Deployed |
| `rwa_amm` | `RWAamDev...` | Deployer keypair | Deployed |
| `rwa_liquidity_pool` | `RWAplDev...` | Deployer keypair | Deployed |
| `rwa_governance` | `RWAgvDev...` | Deployer keypair | Deployed |
| `rwa_oracle_aggregator` | `RWAorDev...` | Deployer keypair | Deployed |

### 1.3 External Programs (All Networks)

| Program | Program ID | Purpose |
|---|---|---|
| SPL Token-2022 | `TokenzQdBNbLqP5VEhdkAS6EPFLC1PHnBqCXEpPxuEb` | Token standard with Transfer Hook extension [2] |
| SPL Token (legacy) | `TokenkegQfeZyiNwAJbNbGKPFXCWuBvf9Ss623VQ5DA` | SOL transfers, USDC, PYUSD |
| Associated Token | `ATokenGPvbdGVxr1b2hvZbsiqW5xWH25efTNsLJA8knL` | ATA derivation |
| Ed25519 Precompile | `Ed25519SigVerify111111111111111111111111111` | Custody attestation verification (~120 CU per check) [3] |
| Secp256k1 Precompile | `KeccakSecp256k11111111111111111111111111111` | EIP-191 message signing (governance proposal signing) |
| System Program | `11111111111111111111111111111111` | Account creation, SOL transfers |
| Sysvar Clock | `SysvarC1ock11111111111111111111111111111111` | Timestamp, slot |
| Sysvar Rent | `SysvarRent111111111111111111111111111111111` | Rent exemption |
| Sysvar Instructions | `Sysvar1nstructions1111111111111111111111111` | Instruction introspection (CPI guard) |

> **Why immutable matters for `rwa_liquidity_pool`.** The Global Unified CEDEX Liquidity Pool has no upgrade authority, no withdrawal function in bytecode, and an LP supply burned to zero at initialization. The immutability is what allows the Certora invariant E.3 (pool non-extractability) to be a proof rather than a promise — even Groovy Company, Inc. cannot drain the pool [4]. Mainnet program IDs published here can be checked against the audit attestation hash in the Testing Guide §12.

### 1.4 Verification

```bash
# Verify program is immutable
solana program show <PROGRAM_ID> --url mainnet | grep "Authority"
# Expected for rwa_liquidity_pool: "Authority: none"

# Verify on-chain bytecode SHA-256 matches audited release
solana program dump <PROGRAM_ID> /tmp/onchain.so --url mainnet
sha256sum /tmp/onchain.so
# Compare against release notes' published SHA-256
```

---

## 2. RPC Configuration

### 2.1 Mainnet-Beta

| Parameter | Value |
|---|---|
| **Primary RPC** | `https://mainnet.helius-rpc.com/?api-key=<RWA_KEY>` |
| **Fallback RPC** | `https://rwa-tokens-triton.rpcpool.com` |
| **WebSocket** | `wss://mainnet.helius-rpc.com/?api-key=<RWA_KEY>` |
| **Provider** | Helius (dedicated cluster) |
| **Fallback provider** | Triton (backup) |
| **Commitment (reads)** | `confirmed` |
| **Commitment (settlement)** | `finalized` |
| **Preflight simulation** | Enabled |
| **Priority fee strategy** | Dynamic — Jito tip based on congestion [5] |
| **Max retries** | 3 (exponential backoff: 1s, 2s, 4s) |
| **Timeout** | 30 seconds |

### 2.2 Devnet

| Parameter | Value |
|---|---|
| **Primary RPC** | `https://devnet.helius-rpc.com/?api-key=<RWA_KEY>` |
| **Fallback RPC** | `https://api.devnet.solana.com` |
| **WebSocket** | `wss://devnet.helius-rpc.com/?api-key=<RWA_KEY>` |
| **Commitment** | `confirmed` |
| **Preflight** | Enabled |
| **Priority fee** | None |
| **Max retries** | 3 |

### 2.3 Localnet

| Parameter | Value |
|---|---|
| **RPC** | `http://localhost:8899` |
| **WebSocket** | `ws://localhost:8900` |
| **Commitment** | `confirmed` |

### 2.4 Rate Limits

| Tier | Requests / sec | sendTransaction / sec | Provider |
|---|---|---|---|
| **RWA Tokens Production** | 500+ | 100+ | Helius dedicated cluster |
| **RWA Tokens Devnet** | 100 | 25 | Helius shared |
| **Public fallback** | Rate limited | Rate limited | Triton / Solana public |

> **Why the dedicated cluster.** Beta 2 (MSPC, November 2025) failed because the shared Helius tier (200 req/sec, 50 sendTx/sec) was saturated by adversary bots, which effectively bypassed the 30-second cooldown control for any transaction issued past the rate limit. The architectural fix — dedicated cluster (500+ req/sec) plus Triton failover — is the load-bearing infrastructure that makes 600 TPS sustained achievable [6]. Don't downgrade RPC tier without re-running the load test (Testing Guide §7).

### 2.5 Failover Behavior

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
              P2 alert raised on failover trigger (see Incident Response Playbook §8)
```

---

## 3. Oracle Accounts and PDAs

### 3.1 PDA Registry

| Account | PDA Seeds | Cardinality | Owner Program |
|---|---|---|---|
| **CustodyOracle** | `[b"custody-oracle", mint]` | One per ST22 mint | `rwa_oracle_aggregator` |
| **OFACOracle** | `[b"ofac-oracle"]` | Global singleton | `rwa_oracle_aggregator` |
| **AMLOracle** | `[b"aml-oracle", wallet]` | One per wallet | `rwa_oracle_aggregator` |
| **TWAPState** | `[b"twap", mint]` | One per ST22 mint | `rwa_amm` |
| **EDGAROracle** | `[b"edgar-oracle", issuer_cik]` | One per CIK | `rwa_oracle_aggregator` |
| **SecurityConfig** | `[b"security-config", mint]` | One per ST22 mint | `rwa_transfer_hook` |
| **HoldingPeriodAccount** | `[b"holding-period", mint, beneficiary]` | One per investor × mint | `rwa_transfer_hook` |
| **Pool** | `[b"pool", mint]` | One per ST22 mint | `rwa_amm` |
| **GlobalPool** | `[b"global-pool"]` | Global singleton | `rwa_liquidity_pool` |
| **FeeConfig** | `[b"fee-config"]` | Global singleton | `rwa_amm` |
| **Proposal** | `[b"proposal", id.to_le_bytes()]` | One per proposal | `rwa_governance` |
| **ExtraAccountMetaList** | Token-2022 standard derivation | One per ST22 mint | `rwa_transfer_hook` |

### 3.2 PDA Derivation (TypeScript)

```typescript
import { PublicKey } from "@solana/web3.js";

// SecurityConfig
const [securityConfig] = PublicKey.findProgramAddressSync(
  [Buffer.from("security-config"), mint.toBuffer()],
  TRANSFER_HOOK_PROGRAM_ID,
);

// HoldingPeriodAccount (per investor × mint)
const [holdingPeriod] = PublicKey.findProgramAddressSync(
  [Buffer.from("holding-period"), mint.toBuffer(), beneficiary.toBuffer()],
  TRANSFER_HOOK_PROGRAM_ID,
);

// CustodyOracle (per mint)
const [custodyOracle] = PublicKey.findProgramAddressSync(
  [Buffer.from("custody-oracle"), mint.toBuffer()],
  ORACLE_AGGREGATOR_PROGRAM_ID,
);

// OFACOracle (singleton)
const [ofacOracle] = PublicKey.findProgramAddressSync(
  [Buffer.from("ofac-oracle")],
  ORACLE_AGGREGATOR_PROGRAM_ID,
);

// AMLOracle (per wallet)
const [amlOracle] = PublicKey.findProgramAddressSync(
  [Buffer.from("aml-oracle"), wallet.toBuffer()],
  ORACLE_AGGREGATOR_PROGRAM_ID,
);

// Pool (per mint)
const [pool] = PublicKey.findProgramAddressSync(
  [Buffer.from("pool"), mint.toBuffer()],
  AMM_PROGRAM_ID,
);

// GlobalPool (singleton)
const [globalPool] = PublicKey.findProgramAddressSync(
  [Buffer.from("global-pool")],
  LIQUIDITY_POOL_PROGRAM_ID,
);
```

> **Why PDAs over fixed addresses.** Program-Derived Addresses are deterministically derived from seeds + program ID; they cannot be impersonated, transferred, or overridden. `[b"global-pool"]` produces exactly one address — there can never be a second GlobalPool. This is the cryptographic basis for the architectural promise that Layer 3 has a single, canonical reserve [7].

### 3.3 Oracle Relay Service Endpoints (Internal)

These services run on internal infrastructure. Public consumption is through the CEDEX API (§3.5), not these endpoints.

| Service | Internal Endpoint | Health Check | P0 Trigger |
|---|---|---|---|
| Custody Relay | `custody-relay:3001` | `GET /health` | Slot age >5; signature failure |
| OFAC Indexer | `ofac-indexer:3002` | `GET /health` | Stale >48h |
| AML Bridge | `aml-bridge:3003` | `GET /health` | Both providers down >30 min |
| TWAP Consumer | `twap-consumer:3004` | `GET /health` | Pyth feed stale >5 min |
| EDGAR Pipeline | `edgar-pipeline:3005` | `GET /health` | RSS unreachable >24h |
| FIRPTA Queue *(Module 2)* | `firpta-queue:3006` | `GET /health` | Queue depth >48h delayed |
| CFIUS Pre-screen *(Module 3)* | `cfius-prescreen:3007` | `GET /health` | Cluster-graph unreachable |

### 3.4 Oracle External Data Sources

| Oracle | External API | Authentication | Rate Limit |
|---|---|---|---|
| **Empire Custody** | `https://api.empirestocktransfer.com/v1/custody` | API key + IP allow-list | Per-block (~400ms) |
| **OFAC / SDN** | `https://www.treasury.gov/ofac/downloads/sdn.xml` | None (public) | Hourly refresh |
| **Chainalysis KYT** | `https://api.chainalysis.com/v2/kyt` | API key | Per-transfer |
| **TRM Labs** | `https://api.trmlabs.com/v1/risk` | API key | Per-transfer |
| **Pyth Network** | On-chain (Solana native) | None | Sub-second |
| **SEC EDGAR RSS** | `https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&type=8-K&output=atom` | None (public) | 60-second polling |
| **SEC EDGAR EFTS** | `https://efts.sec.gov/LATEST/search-index` | None (public) | Daily batch |
| **OTC Markets Tier API** *(Module 1)* | `https://api.otcmarkets.com/v1/symbols` | API key | Hourly |
| **USGS Critical Minerals** *(Module 3)* | `https://www.usgs.gov/centers/national-minerals-information-center/...` | None (public) | Daily |

### 3.5 Public Oracle Status (CEDEX API)

```bash
# Custody attestation for a specific mint
curl -s https://api.cedex.market/v1/oracle/<MINT>/custody | jq

# OFAC oracle freshness
curl -s https://api.cedex.market/v1/oracle/ofac/status | jq

# Full system health (all five core oracles)
curl -s https://api.cedex.market/v1/health | jq '.oracle_status'
```

---

## 4. Multi-Sig Wallets

### 4.1 Mainnet Multi-Sig Addresses

| Multi-Sig | Address | Threshold | Signers | Purpose |
|---|---|---|---|---|
| **Upgrade Authority** | `MSIG5of9...` | 5-of-9 | Geographically distributed | `rwa_transfer_hook`, `rwa_amm`, `rwa_oracle_aggregator` upgrades |
| **Parameter Authority** | `MSIG3of5...` | 3-of-5 | — | Fee, threshold, cooldown adjustments within governance ranges |
| **Emergency Authority** | `MSIG3of5LG...` | 3-of-5 + Legal Counsel | — | Control 42 regulatory freeze (Incident Response Playbook §10) |

### 4.2 Timelock Configuration

| Authority | Timelock | Cancellation |
|---|---|---|
| 5-of-9 (upgrade) | 24 hours | 2-of-5 during window |
| 3-of-5 (parameter) | 48 hours | 2-of-5 during window |
| Emergency (Control 42) | **None — immediate** | N/A |

> **Why Control 42 has no timelock.** Every other governance action has a 24h or 48h timelock to allow community inspection and counter-signer cancellation. Control 42 is the single exception because the trigger is typically a court order, an OFAC emergency designation, or an active exploit — events that require *immediate* freeze. The protection against misuse is the multi-sig threshold and the on-chain audit record (RK-39, RK-40), plus the requirement that the freeze be targeted (specific mints, not platform-wide except in catastrophic scenarios) [8].

### 4.3 Signer Distribution

| Signer # | Jurisdiction | Key Storage | Backup |
|---|---|---|---|
| 1 | US East | Ledger Enterprise HSM | Encrypted cold backup, geographically separate safe deposit |
| 2 | US West | Ledger Enterprise HSM | Encrypted cold backup |
| 3 | EU | Ledger Enterprise HSM | Encrypted cold backup |
| 4 | APAC | Ledger Enterprise HSM | Encrypted cold backup |
| 5 | US Central | Ledger Enterprise HSM | Encrypted cold backup |
| 6–9 | Distributed across 4+ additional jurisdictions | Ledger Enterprise HSM | Encrypted cold backup |

**Hard rules:**

- No signer holds more than one signing position in any quorum.
- Minimum 5 jurisdictions for the 5-of-9 upgrade authority — single-jurisdiction collusion or compulsion cannot reach threshold.
- Key rotation follows the same multi-sig threshold as the actions the keys authorize (rotating a 5-of-9 key requires 5-of-9 approval).
- Hardware-backed only — software wallets are non-conformant for production multi-sig signers.

---

## 5. Global Pool Accounts

### 5.1 Mainnet

| Account | Address | Purpose |
|---|---|---|
| **GlobalPool PDA** | Derived: `[b"global-pool"]` | Pool state account |
| **SOL Vault** | `GPvault...` | SOL reserve (permanently locked) |
| **LP Mint** | `GPlpmint...` | LP mint (supply = 0, burned at init) |

### 5.2 Pool Properties (Verifiable)

| Property | Value | Verification |
|---|---|---|
| LP supply | 0 (burned at initialization) | `solana account <LP_MINT> --output json \| jq '.data.parsed.info.supply'` |
| LP mint authority | None | `solana account <LP_MINT> --output json \| jq '.data.parsed.info.mintAuthority'` |
| Pool program upgrade authority | None (immutable) | `solana program show <POOL_PROGRAM_ID> \| grep Authority` |
| Withdrawal function | Does not exist in bytecode | Certora invariant E.3 |

### 5.3 Pool Funding Sources

The Global Unified CEDEX Liquidity Pool is seeded and grown by five permanent inflows:

1. Groovy Security Token (STO) proceeds — $20M Reg D raise, deposited via Solana Treasury
2. Staking Pool allocation
3. 0.44% permanent lock on all CEDEX transaction volume
4. Investor secondary-sale proceeds
5. 2% staking-reward reinvestment

**No outflow paths exist.** This is the architectural promise that the pool only deepens over time, validated by Certora invariant E.3 [4].

---

## 6. Stablecoin Settlement (USDC / PYUSD)

ST22 token purchases are settled via GENIUS Act-compliant stablecoins — never SOL, never fiat wire [9]. SOL is held in the Global Pool only as the AMM reserve asset; all purchase consideration is stablecoin.

### 6.1 Mainnet

| Stablecoin | Mint Address | Issuer | Compliance |
|---|---|---|---|
| **USDC** | `EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v` | Circle Internet Financial | NYDFS BitLicense, GENIUS Act-compliant |
| **PYUSD** | `2b1kV6DkPAnxd5ixfnxCpjxmKwqjjaYmCZfHsFu24GXo` | PayPal / Paxos Trust | NYDFS, GENIUS Act-compliant |

### 6.2 Devnet

| Stablecoin | Mint Address | Note |
|---|---|---|
| USDC (devnet) | `4zMMC9srt5Ri5X14GAgXhaHii3GnPAEERYPJgZJDncDU` | Circle devnet faucet |
| PYUSD (devnet) | *(populated when Paxos publishes devnet mint)* | TBD |

### 6.3 Settlement Flow

```
INVESTOR (USDC / PYUSD)
    │
    ├─ POST /v1/orders (CEDEX API)
    │     └─ stablecoin escrow → CEDEX settlement program
    │
    ├─ Transfer Hook executes 42 controls on ST22 receipt
    │     └─ atomic: stablecoin → issuer + ST22 → investor
    │
    └─ Empire Master Securityholder File updated post-settlement
```

> **Why stablecoin and not SOL.** Investor consideration must be denominated in a stable unit of account for both regulatory recordkeeping (BSA, FinCEN) and accounting (GAAP) purposes. SOL price volatility would mean a $50,000 Reg D investment is worth a different dollar amount the next day — making SAR threshold determinations, accreditation income tests, and Form 8-K materiality assessments unreliable. GENIUS Act-compliant stablecoins solve this without leaving the Solana settlement domain [9][10].

---

## 7. Production Parameters

### 7.1 Transfer Hook Parameters

| Parameter | Value | Governance Range | Immutable? |
|---|---|---|---|
| `max_wallet_percent` | 499 (4.99%) | 100–999 (1.00–9.99%) | No |
| `circuit_breaker_threshold` | 1000 (10.00%) | 500–3000 (5.00–30.00%) | No |
| `circuit_breaker_cooldown` | 900 sec (15 min) | 300–7200 (5 min–2 h) | No |
| `price_impact_max_bps` | 200 (2.00%) | 100–500 (1.00–5.00%) | No |
| `twap_window_secs` | 1,800 (30 min) | 900–3,600 (15 min–1 h) | No |
| `twap_min_observations` | 60 | — | **Yes** |
| `outlier_rejection_sigma` | 3 | 2–5 | No |
| `holding_period_rule_144` | 15,552,000 sec (≈6 months) | — | **Yes** |
| `holding_period_reg_s` | 31,536,000 sec (≈12 months) | — | **Yes** |
| `velocity_limit_per_hour` | 50 transactions | — | No |
| `daily_sell_limit_pct` | 30.00% | — | No |

> **Why some parameters are immutable.** Holding-period durations encode statutory minima (Rule 144, Reg S) [11][12]. Allowing governance to shorten them would create a trivial path to bypass federal securities law. The Certora invariant E.4 (hook completeness) explicitly excludes shortening these values from the upgrade-authorized parameter space.

### 7.2 Fee Configuration

| Component | Basis Points | Percentage |
|---|---|---|
| `total_fee` | 500 | 5.00% |
| `pool_fee` | 44 | 0.44% |
| `issuer_fee` | 200 | 2.00% |
| `staking_fee` | 150 | 1.50% |
| `protocol_fee` | 106 | 1.06% |

**Hard invariant** (enforced on-chain by `rwa_amm`):

```
pool_fee + issuer_fee + staking_fee + protocol_fee == total_fee
44 + 200 + 150 + 106 == 500 ✓
```

### 7.3 Oracle Staleness Thresholds

| Oracle | Cache Valid | Warning | Halt |
|---|---|---|---|
| Custody | 1 slot (~400 ms) | Slot age >3 | Slot age >5 (Error 6002) |
| OFAC | 24 hours | >12 hours | >48 hours (Error 6005) |
| AML | 6 hours | >3 hours | No score available (Error 6006) |
| TWAP | 5 minutes | >2 minutes | >5 minutes (CB-21 disabled) |
| EDGAR | 36 hours | >24 hours | No halt (continue with last batch) |

### 7.4 Circuit Breaker Parameters

| Breaker | Trigger | Response | Cooldown |
|---|---|---|---|
| Price halt (CB-20) | >10% move in 5 min | 15-min trading halt | Automatic on TWAP normalization |
| Price impact (CB-21) | >2% single-trade impact vs. TWAP | Block trade (Error 6021) | Immediate (per-trade) |
| Velocity (PL-17) | >50 transactions / hour by single wallet | 24-hour wallet halt | 24 hours |
| Daily sell (CB-22) | >30% daily sell by single wallet | 24-hour wallet halt | 24 hours |
| Oracle failure (CB-23) | Custody stale >5 slots | Halt ALL transfers | Until oracle restored |

### 7.5 AML Risk Thresholds

| Score Range | Disposition | Action |
|---|---|---|
| 0–30 | Approve | Transfer proceeds |
| 31–70 | Enhanced review | Transfer proceeds, flagged for 24h compliance review (BSA-aligned) |
| 71–100 | Reject | Transfer rejected (Error 6006) |

---

## 8. Module Overlay Service Endpoints

The 42 on-chain controls and the runtime mechanics are **identical across all three modules**. What differs is the off-chain compliance overlay. The endpoints below are module-specific overlay services that integrate with the same shared on-chain programs.

### 8.1 Module 1 — Equities Overlay

| Service | Internal Endpoint | Purpose |
|---|---|---|
| OTC tier feed | `m1-otc-tier:3010` | OTCID / Caveat Emptor / Pink Limited classification per issuer |
| IDOS scoring | `m1-idos:3011` | Issuer Distress and Opportunity Score (Layer 9) |
| Reporting issuer flag | `m1-reporting:3012` | HP-25 reporting/non-reporting flag for Reg S 6/12-month bifurcation [12] |

### 8.2 Module 2 — Real Estate Overlay

| Service | Internal Endpoint | Purpose |
|---|---|---|
| FIRPTA queue | `m2-firpta-queue:3013` | 15% withholding queue on non-US distributions per IRC §897 / §1445 [13] |
| NRS 92A.105 conversion engine | `m2-nrs-conversion:3014` | Nevada LLC → corporation conversion automation [14] |
| Title insurance bridge | `m2-title-bridge:3015` | Title policy claim and lis pendens detection |

### 8.3 Module 3 — CORECM Overlay

| Service | Internal Endpoint | Purpose |
|---|---|---|
| CFIUS pre-screen | `m3-cfius-prescreen:3016` | 5% UBO threshold + foreign-government-backing graph at 31 CFR Part 800 [15] |
| USGS critical mineral classifier | `m3-usgs-classify:3017` | 50-mineral list mapping per 87 Fed. Reg. 10381 [16] |
| MSHA POV monitor | `m3-msha-monitor:3018` | Pattern of Violations / Imminent Danger Order alerting per 30 CFR Part 104 [17] |
| EAR / ITAR pre-screen | `m3-ear-prescreen:3019` | Export control classification (ECCN) and end-use screening [18] |

### 8.4 Cross-Module Equivalence Constraint

> **Hard rule from Compliance Integration Guide.** Module overlay services run *off-chain*. They MUST NOT introduce conditional logic into the on-chain programs (Layer 2 Transfer Hook, Layer 4 AMM, Layer 6 Oracle Aggregator). The Testing Guide §9.4 cross-module equivalence test asserts that all three modules execute identical 42-control sets on every transfer. Any architectural change that violates this constraint is rejected at PR review (Contributing Guide §10.3).

---

## 9. SDK Configuration

### 9.1 Mainnet

```typescript
import { RwaTokensClient } from "@rwa-tokens/sdk";

const client = new RwaTokensClient({
  network:      "mainnet-beta",
  rpcEndpoint:  "https://mainnet.helius-rpc.com/?api-key=YOUR_KEY",
  wsEndpoint:   "wss://mainnet.helius-rpc.com/?api-key=YOUR_KEY",
  commitment:   "confirmed",
  jitoEnabled:  true,
  priorityFee:  "auto",
  maxRetries:   3,
  timeoutMs:    30_000,
});
```

### 9.2 Devnet

```typescript
const client = new RwaTokensClient({
  network:      "devnet",
  rpcEndpoint:  "https://devnet.helius-rpc.com/?api-key=YOUR_KEY",
  commitment:   "confirmed",
  jitoEnabled:  false,
  priorityFee:  "none",
});
```

### 9.3 Localnet

```typescript
const client = new RwaTokensClient({
  network:      "localnet",
  rpcEndpoint:  "http://localhost:8899",
});
```

### 9.4 Module Overlay Selection (Optional)

```typescript
const client = new RwaTokensClient({
  network:        "mainnet-beta",
  // ... base config
  moduleOverlay:  "module-3",  // "module-1" | "module-2" | "module-3" | "all"
});
```

When `moduleOverlay` is set, the SDK auto-routes module-specific calls to the correct overlay service. For most integrators (single-module institutional desks), set it to the relevant module to avoid cross-module overhead.

---

## 10. Environment Variables

```bash
# .env — production
RWA_NETWORK=mainnet-beta
RWA_RPC_ENDPOINT=https://mainnet.helius-rpc.com/?api-key=YOUR_KEY
RWA_WS_ENDPOINT=wss://mainnet.helius-rpc.com/?api-key=YOUR_KEY
RWA_FALLBACK_RPC=https://rwa-tokens-triton.rpcpool.com
RWA_COMMITMENT=confirmed
RWA_JITO_ENABLED=true
RWA_PRIORITY_FEE=auto
RWA_MAX_RETRIES=3
RWA_TIMEOUT_MS=30000

# CEDEX API
CEDEX_API_BASE_URL=https://api.cedex.market/v1
CEDEX_WS_BASE_URL=wss://api.cedex.market/ws/v1

# Oracle data sources (server-side only)
EMPIRE_API_KEY=<empire_api_key>
EMPIRE_API_URL=https://api.empirestocktransfer.com/v1
CHAINALYSIS_API_KEY=<chainalysis_kyt_key>
TRMLABS_API_KEY=<trmlabs_api_key>

# Module overlay (optional)
RWA_MODULE_OVERLAY=module-1   # or module-2, module-3, all
```

> **Storage discipline.** Production secrets never live in `.env` files committed to source control or on disk in plaintext. Use AWS Secrets Manager (or equivalent KMS-backed store), inject at runtime via the orchestration layer, rotate on a documented schedule, and audit every access. The `.env` shown above is for local-dev convenience only — see Infrastructure-Overview for the production secret-handling pattern.

---

## 11. Token-2022 Program Reference

### 11.1 Required Extensions for ST22 Mints

| Extension | Required? | Purpose |
|---|---|---|
| `TransferHook` | **Yes** | Permanently attaches `rwa_transfer_hook` for 42-control execution [2] |
| `MetadataPointer` | Yes | Points to on-chain mint metadata account |
| `MintCloseAuthority` | No | Reserved (not used — mints are not closed) |
| `PermanentDelegate` | No | NEVER use — would weaken self-custody guarantees |
| `ConfidentialTransfer` | No | Incompatible with Transfer Hook + audit trail requirements |

### 11.2 Mint Initialization Pattern

```typescript
import {
  TOKEN_2022_PROGRAM_ID,
  createInitializeMintInstruction,
  createInitializeTransferHookInstruction,
  ExtensionType,
  getMintLen,
} from "@solana/spl-token";

const extensions = [ExtensionType.TransferHook, ExtensionType.MetadataPointer];
const mintLen = getMintLen(extensions);

// Order matters: extensions MUST be initialized before mint init
const tx = new Transaction()
  .add(SystemProgram.createAccount({ /* ... */ space: mintLen }))
  .add(createInitializeTransferHookInstruction(
    mintAddress,
    issuerAuthority,
    TRANSFER_HOOK_PROGRAM_ID,
    TOKEN_2022_PROGRAM_ID,
  ))
  .add(createInitializeMetadataPointerInstruction(/* ... */))
  .add(createInitializeMintInstruction(
    mintAddress,
    decimals,
    issuerAuthority,
    null,                    // freezeAuthority — null (no freeze on mint level)
    TOKEN_2022_PROGRAM_ID,
  ));
```

> **Why no `PermanentDelegate`.** The `PermanentDelegate` extension would let a single key revoke any holder's tokens at any time. This breaks the self-custody guarantee that Empire's §17A custody and the on-chain MSF jointly establish. Control 42 (regulatory freeze) is the only mechanism for involuntary movement, and it requires Legal Counsel + 3-of-5 multi-sig with a documented legal basis [19].

---

## 12. Verification Commands

### 12.1 System Health

```bash
# Quick health check
curl -s https://api.cedex.market/v1/health | jq '{
  status:                   .status,
  version:                  .version,
  solana_slot:              .solana_slot,
  rpc_provider:             .rpc_provider,
  oracle_status:            .oracle_status,
  circuit_breaker_global:   .circuit_breaker_global,
  mev_protection:           .mev_protection
}'
```

### 12.2 Custody Oracle (per mint)

```bash
curl -s "https://api.cedex.market/v1/oracle/<MINT>/custody" | jq '{
  mint:                  .mint,
  common_b_balance:      .common_b_balance,
  token_supply:          .token_supply,
  ratio:                 .ratio,
  ed25519_verified:      .ed25519_verified,
  slot_age:              .slot_age,
  discrepancy:           .discrepancy_detected
}'
```

### 12.3 OFAC Oracle

```bash
curl -s https://api.cedex.market/v1/oracle/ofac/status | jq '{
  is_fresh:        .is_fresh,
  entry_count:     .entry_count,
  last_refresh:    .last_refresh,
  staleness_secs:  .staleness_secs
}'
```

### 12.4 Global Pool Verification

```bash
# LP supply must be 0 (burned)
spl-token supply <LP_MINT> --program-id TokenzQdBNbLqP5VEhdkAS6EPFLC1PHnBqCXEpPxuEb
# Expected: 0

# LP mint authority must be None
solana account <LP_MINT> --output json | jq '.data.parsed.info.mintAuthority'
# Expected: null

# Pool program must have no upgrade authority
solana program show <POOL_PROGRAM_ID> | grep "Authority"
# Expected: "Authority: none"
```

### 12.5 SecurityConfig Parameters (per mint)

```bash
anchor account rwa_transfer_hook SecurityConfig \
  --provider.cluster mainnet | jq '{
    max_wallet_percent:         .maxWalletPercent,
    price_impact_max_bps:       .priceImpactMaxBps,
    circuit_breaker_threshold:  .circuitBreakerThreshold,
    circuit_breaker_cooldown:   .circuitBreakerCooldown,
    twap_window_secs:           .twapWindowSecs,
    holding_period_enabled:     .holdingPeriodConfig.enabled,
    is_paused:                  .isPaused
  }'
```

### 12.6 On-Chain Bytecode SHA-256 (audit chain link)

```bash
# Dump on-chain program
solana program dump <PROGRAM_ID> /tmp/onchain.so --url mainnet

# Compute hash
sha256sum /tmp/onchain.so

# Compare against published release SHA-256 (in repo's CHANGELOG.md and audit attestation)
```

### 12.7 Quick Health Script

```bash
#!/bin/bash
# scripts/quick-health.sh — run from any machine with curl + jq

API="https://api.cedex.market/v1"

echo "=== RWA Tokens Health Check ==="
echo ""

HEALTH=$(curl -s "$API/health")
echo "Status:           $(echo $HEALTH | jq -r '.status')"
echo "Version:          $(echo $HEALTH | jq -r '.version')"
echo "Solana slot:      $(echo $HEALTH | jq -r '.solana_slot')"
echo "RPC provider:     $(echo $HEALTH | jq -r '.rpc_provider')"
echo "MEV protection:   $(echo $HEALTH | jq -r '.mev_protection')"
echo ""

echo "--- Oracles ---"
echo "Custody:  $(echo $HEALTH | jq -r '.oracle_status.custody')"
echo "OFAC:     $(echo $HEALTH | jq -r '.oracle_status.ofac')"
echo "AML:      $(echo $HEALTH | jq -r '.oracle_status.aml')"
echo "TWAP:     $(echo $HEALTH | jq -r '.oracle_status.twap')"
echo "EDGAR:    $(echo $HEALTH | jq -r '.oracle_status.edgar')"
echo ""

echo "Circuit breaker (global): $(echo $HEALTH | jq -r '.circuit_breaker_global')"
echo ""
echo "=== Done ==="
```

---

## 13. References

- [1] OWASP Top 10 — A06:2021 Vulnerable and Outdated Components. Authoritative configuration source pattern.
- [2] SPL Token-2022 Transfer Hook Extension specification. https://spl.solana.com/token-2022/extensions
- [3] Solana Ed25519 program documentation (~120 CU per check). https://docs.solana.com/developing/runtime-facilities/programs#ed25519-program
- [4] Certora Prover Solana documentation — invariant E.3 (pool non-extractability). https://docs.certora.com/en/latest/docs/solana/index.html
- [5] Jito Labs. *Block Engine and MEV protection for Solana.* https://jito.wtf
- [6] Beta 2 (MSPC, November 2025) post-mortem. RPC capacity exhaustion → cooldown bypass at >50 sendTx/sec. Architectural fix: dedicated Helius cluster (500+ req/sec) + Triton failover. See Whitepaper V8 §11.3.
- [7] Solana documentation. *Program-Derived Addresses.* https://docs.solana.com/developing/programming-model/calling-between-programs#program-derived-addresses
- [8] U.S. Securities and Exchange Commission. *Joint Staff Statement on Tokenized Securities.* January 28, 2026.
- [9] *Guiding and Establishing National Innovation for U.S. Stablecoins (GENIUS) Act.* H.R. 4766, 118th Cong. (2024).
- [10] Bank Secrecy Act, 31 U.S.C. §5311 et seq.; 31 CFR §1010 (recordkeeping).
- [11] Securities Act Rule 144, 17 CFR §230.144.
- [12] Regulation S, 17 CFR §230.901 *et seq.*
- [13] 26 U.S.C. §897 (FIRPTA); 26 U.S.C. §1445 (withholding); 26 CFR §1.1445.
- [14] Nevada Revised Statutes Chapter 92A — Mergers, Conversions, Exchanges, and Domestications. §92A.105.
- [15] 31 CFR Part 800 — Regulations Pertaining to Certain Investments in the United States by Foreign Persons (CFIUS).
- [16] U.S. Geological Survey. *2022 Final List of Critical Minerals.* 87 Fed. Reg. 10381 (Feb. 24, 2022).
- [17] Federal Mine Safety and Health Act of 1977, 30 U.S.C. §801 *et seq.* MSHA Pattern of Violations criteria, 30 CFR Part 104.
- [18] Export Administration Regulations, 15 CFR Parts 730–774; International Traffic in Arms Regulations, 22 CFR Parts 120–130.
- [19] U.S. Securities and Exchange Commission and U.S. Commodity Futures Trading Commission. *Joint Release Nos. 33-11412 and 34-105020 — Project Crypto.* March 17, 2026.

---

## Related Documentation

- [[Deployment Guide](https://claude.ai/chat/Deployment-Guide)](Deployment-Guide) — How to deploy and initialize all programs
- [[Oracle Integration Guide](https://claude.ai/chat/Oracle-Integration-Guide)](Oracle-Integration-Guide) — Oracle relay service configuration
- [[SDK Reference](https://claude.ai/chat/SDK-Reference)](SDK-Reference) — SDK initialization using these endpoints
- [[Smart Contract Reference](https://claude.ai/chat/Smart-Contract-Reference)](Smart-Contract-Reference) — Program instruction specifications and 42-control catalog
- [[Security Model](https://claude.ai/chat/Security-Model)](Security-Model) — Multi-sig architecture and key management
- [[Compliance Integration Guide](https://claude.ai/chat/Compliance-Integration-Guide)](Compliance-Integration-Guide) — Regulatory mapping and three-module overlays
- [[Incident Response Playbook](https://claude.ai/chat/Incident-Response-Playbook)](Incident-Response-Playbook) — Module-aware runbooks; Control 42 procedure
- [[Testing Guide](https://claude.ai/chat/Testing-Guide)](Testing-Guide) — Build reproducibility and SHA-256 verification chain

---

*RWA Tokens Network Configuration · Groovy Company, Inc. · CIK 1499275 · Wyoming · Confidential*
*Updated: [DATE] — Last deployment: [DEPLOY_TX_SIGNATURE]*