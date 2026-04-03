<html><head></head><body><h1>OTCM Protocol Github WiKi</h1>
<p><strong>Institutional-Grade Digital Securities Infrastructure on Solana</strong></p>
<p>Groovy Company, Inc. dba OTCM Protocol | OTC: GROO | Wyoming Corporation</p>
<hr>
<h2>Overview</h2>
<p>OTCM Protocol is a nine-layer Solana Mainnet-Beta infrastructure platform for tokenizing OTC Microcap companies and foreign exchanges as <strong>ST22 Digital Securities</strong>. Each ST22 token represents 1:1 beneficial ownership in Common Class B shares held in perpetual custody by Empire Stock Transfer, an SEC §17A-registered transfer agent and qualified custodian.</p>
<p>ST22 tokens are classified as <strong>Category 5 Digital Securities</strong> under SEC Release No. 33-11412 (March 17, 2026), operating within the <strong>Category 1 Model B</strong> architecture defined by the January 28, 2026 Joint Staff Statement on Tokenized Securities.</p>
<hr>
<h2>Platform Metrics</h2>

Metric | Value
-- | --
Token Standard | SPL Token-2022 (Solana)
Security Controls | 42 immutable Transfer Hook controls per transfer
Validation Latency | <10ms per hook invocation
Block Time | ~400ms (matches Empire custody oracle refresh)
Transaction Cost | ~$0.00025 per ST22 transfer
Settlement Finality | ~13 seconds (32 confirmations)
Compliance-Verified TPS | 400–600
Full Swap Compute | ~800,000 CU (57% of Solana limit)
Codebase | ~560,000 lines of original source
Bypass Possibility | Zero — Solana runtime-enforced
Beta Validation | 3 issuers, $7M+ processed, 42/42 controls validated


<hr>
<p><em>OTCM Protocol — Creating markets where none exist.</em></p></body></html># OTCM Protocol

**Institutional-Grade Digital Securities Infrastructure on Solana**

Groovy Company, Inc. dba OTCM Protocol | OTC: GROO | Wyoming Corporation

---

## Overview

OTCM Protocol is a nine-layer Solana Mainnet-Beta infrastructure platform for tokenizing OTC Microcap companies and foreign exchanges as **ST22 Digital Securities**. Each ST22 token represents 1:1 beneficial ownership in Common Class B shares held in perpetual custody by Empire Stock Transfer, an SEC §17A-registered transfer agent and qualified custodian.

ST22 tokens are classified as **Category 5 Digital Securities** under SEC Release No. 33-11412 (March 17, 2026), operating within the **Category 1 Model B** architecture defined by the January 28, 2026 Joint Staff Statement on Tokenized Securities.

---

## Platform Metrics

| Metric | Value |
|---|---|
| Token Standard | SPL Token-2022 (Solana) |
| Security Controls | 42 immutable Transfer Hook controls per transfer |
| Validation Latency | <10ms per hook invocation |
| Block Time | ~400ms (matches Empire custody oracle refresh) |
| Transaction Cost | ~$0.00025 per ST22 transfer |
| Settlement Finality | ~13 seconds (32 confirmations) |
| Compliance-Verified TPS | 400–600 |
| Full Swap Compute | ~800,000 CU (57% of Solana limit) |
| Codebase | ~560,000 lines of original source |
| Bypass Possibility | Zero — Solana runtime-enforced |
| Beta Validation | 3 issuers, $7M+ processed, 42/42 controls validated |

---

## Architecture — Nine Layers

```
  L9  │ Predictive AI Module     │ EDGAR NLP · IDOS · XGBoost
  L8  │ Wallet Infrastructure    │ iOS/Android · Ledger/Trezor
  L7  │ Protocol Governance      │ Multi-sig · 48h timelock
  L6  │ Oracle Network           │ Empire Ed25519 · OFAC · AML · TWAP
  L5  │ CEDEX Exchange           │ cedex.market · Web2 + Web3
  L4  │ Custom AMM Engine        │ CPMM (x × y = k) · u128
  L3  │ Global Unified Liquidity │ Protocol-owned · LP burned
  L2  │ Security Enforcement     │ 42 Transfer Hook controls
  L1  │ Solana Foundation        │ PoH + Tower BFT · 65K TPS
```

---

## Wiki Navigation

### Technical Whitepaper V8.0

The complete technical specification — 16 sections covering all nine layers, account schemas, error codes, CPI interfaces, formal verification invariants, CEDEX API, deployment architecture, and beta validation forensics.

| Section | Topic | Key Content |
|---|---|---|
| **Section 1** | Protocol Overview | Vision, ST22 lifecycle, key differentiators |
| **Section 2** | Technical Architecture | Nine-layer stack, cross-layer communication, Solana foundation, deployment architecture, testing methodology |
| **Section 3** | Transfer Hooks | 42 controls (8 categories), Rust implementation, account schemas (SecurityConfig, HoldingPeriodAccount, CustodyOracle, OFACOracle, AMLOracle), PDA derivations, error code registry (6001–6042), CPI interface, formal verification invariants, beta validation forensics |
| **Section 4** | Liquidity Pool | Global Unified CEDEX Pool, funding sources, permanence guarantee, fee structure |
| **Section 5** | AMM & CEDEX | CPMM math, u128 arithmetic, rounding policy, dual-layer execution, order types, MEV protection, compute unit budget, REST API specification |
| **Section 6** | Oracle Network | Five oracle categories, asymmetric fail-safe, custody Ed25519, OFAC/SDN, AML scoring, TWAP, EDGAR intelligence |
| **Section 7** | Governance | Authority levels, governance boundaries, timelock mechanism |
| **Section 8** | Wallet | iOS/Android, Ledger Enterprise, KYC gate, hardware wallet integration |
| **Section 9** | AI Module | IDOS scoring, EDGAR NLP, wallet profiling, LTOE, model governance gates |
| **Section 10** | Regulatory | Category 1 Model B, Reg D/Reg S, holding periods, BSA/AML, regulatory-to-control mapping |
| **Section 11** | ERC-3643 vs ST22 | T-REX vs CEDEX comparison, bypass vulnerability analysis |
| **Section 12** | Tokenomics | Two-token architecture (GROO Utility + ST22), fee structure, staking tiers |
| **Section 13** | Roadmap | Q3 2026 launch, cross-chain interoperability, Solana network stability |
| **Section 14** | Conclusion | |
| **Section 15** | References | 48 citations — securities regulation, AML/sanctions, state law, blockchain technical, audit/verification |
| **Glossary** | Definitions | 40+ terms — OTC tiers, regulatory, blockchain, infrastructure |

---

## Two Token Classes

| | GROO Utility Token | ST22 Digital Securities |
|---|---|---|
| **Type** | Utility Token — NOT a security | Category 5 Digital Security |
| **Backing** | None | 1:1 Common Class B shares (Empire custody) |
| **Regulator** | CFTC (pending) | SEC |
| **Function** | Governance, fee discounts, staking, AI access, Solana Treasury funding | Equity tokenization for OTC Microcap companies and foreign exchanges |
| **Venue** | CEDEX + CEXs | CEDEX exclusively |

---

## Tech Stack

| Component | Technology |
|---|---|
| Blockchain | Solana Mainnet-Beta |
| Token Standard | SPL Token-2022 |
| Smart Contracts | Rust + Anchor |
| Key Management | Ledger Enterprise (HSM) |
| AML / Sanctions | Chainalysis KYT + TRM Labs |
| Settlement | USDC / PYUSD (GENIUS Act) |
| Price Oracle | Pyth Network |
| RPC | Helius (dedicated cluster) |
| MEV Protection | Jito Block Engine |
| Formal Verification | Certora Prover |
| Security Audits | Quantstamp + Halborn + OtterSec |

---

## Quick Reference

### Transfer Hook Error Codes

| Code | Name | Trigger |
|---|---|---|
| 6001 | CustodyDiscrepancy | Token supply exceeds Empire-custodied Common B |
| 6002 | CustodyOracleUnavailable | Attestation stale (>1 slot) |
| 6003–6006 | Sanctions / AML | OFAC match or AML score >70 |
| 6020 | WalletLimitExceeded | Destination >4.99% of supply |
| 6021 | PriceImpactExceeded | >2% impact vs TWAP |
| 6024 | TokensLocked | Rule 144 (6mo) / Reg S (12mo) not elapsed |
| 6042 | RegulatoryOverride | Legal Counsel + 3-of-5 freeze |

### Oracle SLAs

| Oracle | Source | SLA | Fail-Safe |
|---|---|---|---|
| Custody | Empire (Ed25519) | <200ms | Reject all transfers |
| OFAC/SDN | U.S. Treasury | <50ms | Cached <24h |
| AML | Chainalysis + TRM | <400ms | Cached <6h |
| TWAP | Pyth Network | <100ms | Last confirmed price |
| EDGAR | SEC RSS + EFTS | <60s | Last batch |

### PDA Seeds

```
SecurityConfig:      [b"security-config", mint]
HoldingPeriodAccount: [b"holding-period", mint, beneficiary]
CustodyOracle:       [b"custody-oracle", mint]
```

---

## Regulatory Framework

| Authority | Reference | Application |
|---|---|---|
| SEC | Release No. 33-11412 | Category 5 Digital Securities |
| SEC | Joint Staff Statement (Jan 28, 2026) | Category 1 Model B |
| SEC | Section 17A, Exchange Act | Empire custody authority |
| SEC | Reg D / Reg S | Offering exemptions |
| SEC | Rule 144 | 6-month holding (Control 24) |
| SEC | Rule 15c2-11 | OTC quotation eligibility |
| FinCEN | 31 U.S.C. §5311 (BSA) | AML program |
| OFAC | 31 CFR §§500–598 | SDN screening (Controls 30–34) |
| Wyoming | W.S. 17-16-101 | Incorporation / governing law |

---

## Getting Started

### Prerequisites

```
Rust 1.75+  ·  Solana CLI 1.18+  ·  Anchor 0.30+  ·  Node.js 20 LTS
```

### Build & Test

```bash
git clone https://github.com/otcm-protocol/otcm-protocol.git
cd otcm-protocol && yarn install
anchor build
anchor test
```

### SDK

```typescript
import { OtcmClient } from '@otcm-protocol/sdk';
const client = new OtcmClient({ network: 'devnet' });

const hook = await client.verifyTransferHook(mintAddress);
// hook.controlsActive === 42
// hook.bypassPossible === false
```

---

## Links

| Resource | URL |
|---|---|
| Website | [[otcm.io](https://otcm.io/)](https://otcm.io) |
| CEDEX Exchange | [[cedex.market](https://cedex.market/)](https://cedex.market) |
| Lightpaper V8 | [[otcm.io/lightpaper](https://otcm.io/lightpaper)](https://otcm.io/lightpaper) |
| Contact | frank@otcm.io |

---

*OTCM Protocol — Creating markets where none exist.*
