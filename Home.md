# OTCM Protocol GitHub Wiki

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

## Documentation Suite — 26 Documents

### Whitepaper

| Document | Description |
|---|---|
| Technical White Paper V8 | Complete 16-section specification — all nine layers, account schemas, error codes, CPI interfaces, formal verification, CEDEX API, beta validation forensics |

### Tier 1 — Core Technical Reference

| # | Document | Audience | Description |
|---|---|---|---|
| 1 | SDK Reference | Developers | `@otcm-protocol/sdk` v1.0 — Transfer Hook, CEDEX trading, oracle monitoring, WebSocket, error handling, PDA utilities |
| 2 | Smart Contract Reference | Developers, Auditors | 5 on-chain programs — instructions, account schemas, PDA registry, events, state machines, CPI map, errors 6001–6042 / 7001–7010 |
| 3 | Security Model | Engineers, Auditors, Risk Teams | Trust assumptions, threat model, attack surface, key management, oracle fail-safe, economic attacks, Certora invariants, beta post-mortems, bug bounty ($100K critical) |
| 4 | CEDEX API Reference | Developers, Trading Desks | REST + WebSocket — 7 public / 5 authenticated endpoints, 5 WS channels, wallet auth, compliance pre-flight, error reference, code examples (TS/Python/cURL) |
| 5 | CEDEX API Changelog | Developers, Integrators | API versioning (semantic), v1.0.0 initial surface, planned v1.1/v1.2 additions, deprecation policy, SDK compatibility matrix |
| 6 | Architecture Decision Records | Engineers, Evaluators | 10 ADRs — Solana over Ethereum, Custom AMM, Global Pool, LP burned, Ed25519 custody, dual AML, 5% fee, Common Class B, GENIUS Act, Jito MEV |
| 7 | Deployment Guide | DevOps, Contributors | Build → deploy → verify → monitor — local/devnet/mainnet, 22-item checklist, initialization, upgrade/rollback, troubleshooting |
| 8 | Changelog | All | V5.0–V8.0 — breaking changes, features, deprecations, beta metrics, migration guides |

### Tier 2 — Operations and Integration

| # | Document | Audience | Description |
|---|---|---|---|
| 9 | Issuer Onboarding Technical Guide | Issuers, Issuer Counsel | 9 stages (application → live trading) — board resolution, Certificate of Designation, Empire custody, Reg D/S, minting, CEDEX listing, costs, timeline, counsel requirements |
| 10 | Oracle Integration Guide | Oracle Operators, DevOps | 5 oracle categories with TypeScript relay code — custody, OFAC indexer, AML bridge, TWAP consumer, EDGAR pipeline, fail-safe cascade, chaos testing, key rotation |
| 11 | OTCM Protocol Testing Guide | Contributors, QA | Unit (Rust) · integration (Anchor) · fuzz (100K+) · Certora (6 invariants) · load (600 TPS) · chaos — CI/CD GitHub Actions, coverage targets |
| 12 | OTCM Protocol Contributing Guide | Contributors | Branch strategy, Conventional Commits, PR process with layer-impact template, Rust/TypeScript style, security-critical requirements, V8 terminology, BSL 1.1 |
| 13 | OTCM Protocol Network Configuration | DevOps, Integrators | Program IDs, RPC endpoints (Helius/Triton), PDA derivation code, multi-sig addresses, production parameters, SDK config, env vars, Token-2022 reference |

### Tier 3 — Compliance, Strategy and Reference

| # | Document | Audience | Description |
|---|---|---|---|
| 14 | OTCM Protocol Compliance Integration Guide | Compliance Officers, Risk Teams | 42 controls → CFR citations, Category 1 Model B requirements, BSA/AML program, OFAC sanctions, holding period, record keeping, on-chain verification, institutional due diligence checklist |
| 15 | OTCM Protocol Incident Response Playbook | Operations, On-Call | P0–P3 classification, 7 runbooks (custody discrepancy, exploit, oracle failure, RPC, circuit breaker, regulatory freeze, key compromise), communication protocol, post-mortem template |
| 16 | OTCM Protocol Competitive Analysis | Investors, Executive Team | Securitize benchmark, ERC-3643 vs ST22, 9-platform landscape, SWOT, use case fit matrix, transaction economics, regulatory positioning, competitive moats |
| 17 | OTCM Protocol FAQ Troubleshooting | All | 35+ questions (investors, issuers, developers, compliance, GROO), Transfer Hook error resolution (6001–6042), CEDEX/wallet/oracle/SDK troubleshooting |
| 18 | OTCM Protocol Glossary | All | 75+ terms across 13 categories — authoritative terminology reference, V7/V8 tags, 17 deprecated terms with correct replacements |

### Platform Deep Dives

| # | Document | Audience | Description |
|---|---|---|---|
| 19 | Solana Blockchain Foundation | All — especially Ethereum-native developers | Why Solana, Proof of History, Sealevel, SPL Token-2022 vs SPL Token, Transfer Hook mechanics, the bypass problem, Ethereum comparison, network stability |
| 20 | Empire Stock Transfer Integration | Issuers, Compliance, Counsel, Auditors | Dual role deep-dive — custody architecture, Ed25519 attestation lifecycle, Master Securityholder File, KYC/KYB/AML/OFAC/KYW verification, Transfer Hook integration map, protective conversion, tripartite agreement, conflict disclosure |
| 21 | OTCM Protocol Tokenomics Deep Dive | Investors, Evaluators | Two-token architecture (GROO Utility + ST22), 5% fee flow diagrams, staking mechanics (8–60% APY, 2.6-day epochs, 2% reinvestment), GROO bonding curve and graduation, Global Pool funding sources, deflationary burns, fee justification |
| 22 | OTCM Protocol Priority Governance | Institutional Evaluators, Auditors, SEC | Governance philosophy, immutable vs adjustable parameters, corporate governance layer, multi-sig architecture, timelock mechanics, proposal lifecycle, upgrade protocol, Control 42, pool governance, emergency response, transparency |
| 23 | OTCM Protocol AI IDOS Module | Issuers, Investors, Data Teams | Layer 9 — EDGAR NLP pipeline, Liquidity Distress Index, 8-K trigger alerts, IDOS composite scoring (7 signals), Recovery Probability Score, wallet profiling, investor targeting, staking tier access gates, per-operation token burns, data moat |
| 24 | Priority Stablecoin | Investors, Issuers, Developers | USDC/PYUSD settlement — GENIUS Act compliance, end-to-end purchase flows (primary + secondary), fiat on-ramp options, on-chain settlement mechanics, settlement finality, stablecoin risk framework, CTR/BSA implications, developer integration |
| 25 | OTCM Protocol Infrastructure Overview | Operations, DevOps, Auditors | Cloud architecture (DigitalOcean), environment separation, production hardening, CI/CD pipeline, network security (4 layers), data encryption, monitoring/alerting, backup/DR, blockchain RPC, compliance posture — no IPs or hostnames |

---

## Whitepaper V8.0 — Section Index

| Section | Topic | Key Content |
|---|---|---|
| **Section 1** | Protocol Overview | Vision, ST22 lifecycle, key differentiators |
| **Section 2** | Technical Architecture | Nine-layer stack, cross-layer communication, Solana foundation, deployment architecture, testing methodology |
| **Section 3** | Transfer Hooks | 42 controls (8 categories), Rust implementation, account schemas, PDA derivations, error code registry (6001–6042), CPI interface, formal verification invariants, beta validation forensics |
| **Section 4** | Liquidity Pool | Global Unified CEDEX Pool, funding sources, permanence guarantee, fee structure |
| **Section 5** | AMM and CEDEX | CPMM math, u128 arithmetic, rounding policy, dual-layer execution, order types, MEV protection, compute unit budget, REST API specification |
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
SecurityConfig:       [b"security-config", mint]
HoldingPeriodAccount: [b"holding-period", mint, beneficiary]
CustodyOracle:        [b"custody-oracle", mint]
OFACOracle:           [b"ofac-oracle"]
AMLOracle:            [b"aml-oracle", wallet]
Pool:                 [b"pool", mint]
GlobalPool:           [b"global-pool"]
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

### Build and Test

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

*OTCM Protocol — Creating markets where none exist.*
