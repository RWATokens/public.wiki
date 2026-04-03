# OTCM Protocol Glossary

**Authoritative Terminology Reference · V8.0**

Every OTCM Protocol-specific term, regulatory framework, technical concept, and blockchain primitive used across the documentation suite. Terms marked **V7** were introduced in Version 7.0. Terms marked **V8** reflect the Common Class B transition or are new in Version 8.0. Obsolete terms are listed in the Deprecated Terminology section at the end — they must never appear in any current document.

---

## Table of Contents

1. Platform & Architecture
2. Token Classes
3. Security Controls
4. On-Chain Programs & Accounts
5. Regulatory Framework
6. Compliance & Verification
7. Trading & Liquidity
8. Oracle Network
9. Blockchain & Solana
10. Key Management & Governance
11. Audit & Formal Verification
12. People & Entities
13. Deprecated Terminology

---

## 1. Platform & Architecture

**OTCM Protocol** — The ST22 Digital Securities platform operated by Groovy Company, Inc. dba OTCM Protocol (Over the Counter Microcap), a Wyoming Corporation (CIK: 1499275, OTC: GROO). Provides compliant tokenization and secondary trading infrastructure for OTC Microcap securities and foreign exchange issuances through a nine-layer technology stack.

**Nine-Layer Architecture** — OTCM Protocol's complete technology stack: Layer 1 (Solana Foundation), Layer 2 (Transfer Hook Security Enforcement — 42 controls), Layer 3 (Global Unified CEDEX Liquidity Pool), Layer 4 (Custom AMM Engine — CPMM), Layer 5 (CEDEX Trading Infrastructure), Layer 6 (Oracle Network), Layer 7 (Protocol Governance), Layer 8 (Wallet Infrastructure), Layer 9 (Predictive Marketing AI Module — IDOS).

**Alesia Doctrine** — OTCM Protocol's core security philosophy: compliance enforcement at the lowest possible layer of the technology stack, making regulatory bypass structurally impossible rather than merely discouraged. Named for the Roman siege of Alesia — circumvallation (contain the threat) plus contravallation (defend against external relief). In OTCM's context: liquidity containment (Global Pool, LP burned) plus bot defense (42 controls, Jito MEV protection).

**CEDEX (Compliant Exchange for Digital Securities)** — OTCM Protocol's purpose-built trading venue at cedex.market. Combines centralized order matching (Web2 performance) with decentralized Solana settlement (Web3 finality). The exclusive venue for all ST22 secondary trading — the only exchange that preserves all 42 Transfer Hook controls on every trade. External DEXs (Raydium, Orca, Jupiter, Meteora) disable Transfer Hook functionality.

**OTCM Global Unified CEDEX Liquidity Pool** — Single protocol-owned liquidity reserve shared by all ST22 issuers. Seeded by OTCM Protocol's Solana Treasury and OTCM Staking Pool. Deepened continuously by the 0.44% allocation from every trade. LP tokens burned at initialization — liquidity withdrawal is mathematically impossible. Formally verified by Certora Prover invariant E.3. **V7**

**Custom AMM Engine** — OTCM Protocol's proprietary Automated Market Maker operating against the Global Pool using a Constant Product Market Maker (CPMM) formula (x × y = k) with u128 overflow-safe arithmetic. Purpose-built because all major external DEXs disable SPL Token-2022 Transfer Hooks at swap execution. See ADR-002.

**IDOS (Issuer Distress and Opportunity Score)** — Composite score from the Layer 9 Predictive AI Module rating the tokenization readiness of OTC Microcap companies. Inputs include EDGAR filing health, shareholder count, trading history, and corporate action indicators. Used to prioritize the issuer acquisition pipeline — not a public-facing metric.

---

## 2. Token Classes

OTCM Protocol has exactly two token classes. They are architecturally and legally distinct.

**ST22 Digital Securities** — Tokens on Solana (SPL Token-2022 with Transfer Hook extension) representing direct beneficial ownership in Common Class B shares held in irrevocable custody at Empire Stock Transfer. Classified as Category 5 Digital Securities under SEC Release No. 33-11412. Issued exclusively under Reg D (US accredited investors) and Reg S (non-US investors). All 42 Transfer Hook controls enforced on every transfer. Each ST22 token is backed 1:1 by a Common B share with issuer-designated shareholder rights (voting, dividends, liquidation). **V8**

**GROO Utility Token** — Ecosystem utility token of Groovy Company, Inc. dba OTCM Protocol. NOT a security, NOT an STO, NOT backed by shares. GROO provides governance voting rights, staking rewards (1.5% of all CEDEX trading fees), platform feature tiers, and Solana Treasury funding (which seeds the Global Pool). Under Release No. 33-11412, classified as either Category 1 (Digital Commodity) or Category 3 (Digital Tool) — formal counsel determination pending. **V8**

**Common Class B Shares** — A class of common stock created by an issuer via Certificate of Designation, filed with the Secretary of State of the issuer's jurisdiction of incorporation. Common B shares carry full shareholder rights by operation of state law. Issuer-designated terms include voting, dividends, and liquidation participation. Deposited with Empire Stock Transfer under irrevocable, perpetual custody. Backing instrument for all third-party ST22 Digital Securities tokens. Replaced Preferred Series M in V8 per SEC Crypto Task Force March 30, 2026 directive. **V8**

**Certificate of Designation** — Corporate governance document filed with the Secretary of State of the issuer's state of incorporation (not Wyoming — Wyoming is OTCM Protocol's governing law, not the issuer's). Specifies Common B shareholder rights. A public document, verifiable by any party. **V8**

---

## 3. Security Controls

**Transfer Hook** — SPL Token-2022 program extension executing 42 sequential security controls on every ST22 token transfer before allowing the transaction to complete. Operates at the Solana runtime level — cannot be disabled, bypassed, or routed around by any party, including OTCM Protocol. Any control failure causes atomic transaction reversion with a specific error code (6001–6042). Permanently attached at mint creation.

**42 Controls** — The complete set of Transfer Hook security controls, organized into eight categories: Custody Verification (1–6), Investor Verification (7–14), Position Limits (15–19), Circuit Breakers (20–23), Holding Period Enforcement (24–29), Sanctions Compliance (30–34), Protective Conversion (35–38), and Record Keeping & Governance (39–42). All execute on every transfer with no exceptions.

**Control 1 (Custody Verification)** — Verifies on every transfer that circulating ST22 token supply does not exceed Common Class B shares held in Empire custody. Uses Ed25519 attestation from the custody oracle. Zero-tolerance discrepancy threshold. Error 6001 (CustodyDiscrepancy). **V8**

**Control 24 (Holding Period Lock)** — Enforces Rule 144 six-month holding period (US accredited investors, Reg D) and Regulation S twelve-month distribution compliance period (non-US investors) on every transfer attempt. Records purchase timestamp on-chain at token delivery. Rejects with Error 6024 (TokensLocked) until applicable period elapses. No administrative override. Timer cannot be shortened by governance. **V7**

**Control 42 (Regulatory Freeze)** — Emergency halt of all transfers on a specific mint or platform-wide. Authorized by Legal Counsel + 3-of-5 multi-sig. No timelock — executes immediately. Used for SEC enforcement actions, court orders, active exploits, or OFAC emergency designations.

**Circuit Breaker** — Automated trading halt triggered by predefined market conditions. Price halt: >10% move in 5 minutes → 15-minute cooldown. Price impact: >2% single-trade impact vs TWAP → trade blocked (Error 6021). Volume halt: >30% daily sell by single wallet → 24-hour wallet suspension. Oracle failure: custody stale → all transfers halt.

**Protective Conversion** — Controls 35–38. Automatic conversion of Common B shares to common stock upon adverse events: issuer bankruptcy (35), SEC enforcement or criminal indictment (36), loss of Empire services (37), or material breach (38). Ensures investor equity claim survives issuer distress.

---

## 4. On-Chain Programs & Accounts

**otcm_transfer_hook** — Solana program implementing 42 security controls. Invoked via CPI by SPL Token-2022 on every ST22 transfer. Upgrade authority: 5-of-9 multi-sig with 24-hour timelock. Controls are immutable — governance cannot weaken.

**otcm_amm** — Solana program implementing the CPMM trading engine. Upgrade authority: 5-of-9 multi-sig with 24-hour timelock.

**otcm_liquidity_pool** — Solana program managing the Global Unified CEDEX Liquidity Pool. **Immutable — no upgrade authority.** The withdrawal function does not exist in the bytecode.

**otcm_governance** — Solana program for on-chain proposal, voting, and execution. Upgrade authority: 3-of-5 multi-sig.

**otcm_oracle_aggregator** — Solana program aggregating and validating oracle data from five sources. Upgrade authority: 5-of-9 multi-sig with 24-hour timelock.

**SecurityConfig** — On-chain account (PDA: `[b"security-config", mint]`) storing all 42 Transfer Hook parameters for a specific ST22 mint. One per mint. Created at mint initialization. Contains max wallet percent, circuit breaker thresholds, cooldown periods, price impact limits, TWAP window, and holding period configuration.

**HoldingPeriodAccount** — On-chain account (PDA: `[b"holding-period", mint, beneficiary]`) recording an individual investor's holding period for a specific ST22 token. Created at token delivery. Contains purchase timestamp, jurisdiction (US/NonUS), holding period duration, and lock status. One per investor-mint pair. **V7**

**CustodyOracle** — On-chain account (PDA: `[b"custody-oracle", mint]`) storing Empire Stock Transfer's Ed25519 custody attestation. Updated every Solana block (~400ms). Contains Common B share balance, token supply, attestation slot, signature, and discrepancy flag. **V8**

**GlobalPool** — On-chain account (PDA: `[b"global-pool"]`) storing Global Unified CEDEX Liquidity Pool state. Global singleton. Contains SOL vault reference, LP mint reference (supply = 0), cumulative deposits, and initialization timestamp.

**PDA (Program Derived Address)** — Deterministic Solana account address derived from seeds and a program ID. Used for all OTCM Protocol state accounts. No private key — accounts are program-owned.

**ExtraAccountMetaList** — Token-2022 standard account enabling the Transfer Hook program to specify additional accounts it needs during hook execution (SecurityConfig, CustodyOracle, OFACOracle, AMLOracle, HoldingPeriodAccount).

---

## 5. Regulatory Framework

**SEC Release No. 33-11412** — Joint SEC/CFTC release (March 17, 2026) establishing the Digital Securities taxonomy. Defines five categories of crypto assets. ST22 tokens classified as Category 5 (Digital Securities). Binding federal interpretation. **V8**

**January 28, 2026 Joint Staff Statement** — SEC Joint Staff Statement on Tokenized Securities distinguishing Category 1 (issuer-sponsored tokenization with DLT in official records) from Category 2 (third-party sponsored with counterparty risk). OTCM Protocol operates under Category 1 Model B. **V8**

**Category 1 Model B** — SEC's preferred architecture for compliant tokenization. Seven requirements: (1) direct issuer authorization, (2) official shareholder register, (3) regulated custody, (4) true equity backing, (5) clear ownership chain, (6) investor protection, (7) token standard compliance. OTCM Protocol satisfies all seven.

**Category 5 (Digital Securities)** — SEC classification for crypto assets that are financial instruments with ownership recorded on a crypto network. ST22 tokens satisfy this definition under Release No. 33-11412.

**Reg D** — SEC registration exemption (17 CFR §§230.501–506) allowing private offerings to accredited investors. All US ST22 purchases conducted under Reg D. General solicitation permitted. Form D filed within 15 days of first sale.

**Reg S** — SEC registration exemption (17 CFR §§230.901–905) for offshore transactions to non-US persons. All non-US ST22 purchases conducted under Reg S. Twelve-month distribution compliance period enforced by Control 24.

**Rule 144** — SEC rule (17 CFR §230.144) governing resale of restricted securities. Six-month holding period for securities of reporting issuers. Enforced on-chain by Transfer Hook Control 24.

**GENIUS Act** — Guiding and Establishing National Innovation for U.S. Stablecoins Act. Legislative framework for compliant stablecoin usage. OTCM Protocol uses GENIUS Act-compliant stablecoins (USDC/PYUSD) for all ST22 settlement.

**Form D** — SEC filing (17 CFR §230.503) notifying the SEC of a Reg D offering. Filed electronically via EDGAR within 15 days of first sale. Annual amendments as required.

---

## 6. Compliance & Verification

**Empire Stock Transfer** — SEC §17A-registered transfer agent and qualified custodian. Sole investor onboarding authority for all ST22 issuers. Dual role: (1) holds Common B shares in irrevocable custody; (2) performs all KYC, KYB, AML, OFAC/SDN screening, and wallet verification. Operating since 2006, serving 530+ publicly traded companies across 5 continents. **V8**

**KYC (Know Your Customer)** — Identity verification for individual investors. Performed by Empire Stock Transfer at onboarding. Four-pillar CIP: government-issued ID, full legal name, DOB, SSN/ITIN. Regulatory basis: BSA CIP (31 CFR §1020.220).

**KYB (Know Your Business)** — Entity verification for corporate/institutional investors. Includes entity formation documents, registration number, EIN, and Ultimate Beneficial Owner identification at ≥25% threshold. Performed by Empire Stock Transfer. Regulatory basis: FinCEN Beneficial Ownership Rule (31 CFR §1010.230). **V7**

**KYW (Know Your Wallet)** — Wallet verification linking a Solana wallet address to a verified identity in Empire's Master Securityholder File. Unregistered wallets cannot receive ST22 tokens. **V7**

**AML (Anti-Money Laundering)** — Compliance program detecting and preventing money laundering, terrorist financing, and sanctions evasion. Dual-provider: Chainalysis KYT + TRM Labs. Three-tier risk disposition: 0–30 approve, 31–70 enhanced review, 71–100 reject (Error 6006). Regulatory basis: BSA (31 U.S.C. §5311), 31 CFR Part 1010.

**OFAC/SDN** — Office of Foreign Assets Control / Specially Designated Nationals list. Three-layer screening on every transfer: Layer 1 (exact wallet address), Layer 2 (fuzzy entity name), Layer 3 (2-hop graph clustering). Refreshed hourly + emergency push. Stale >48h halts all transfers. Regulatory basis: 50 Fed. Reg. 5342, Executive Orders.

**Accredited Investor** — SEC-defined investor (Rule 501): individual income $200K+/$300K joint in each of 2 most recent years, OR net worth $1M+ excluding primary residence, OR professional certification (Series 7/65/82), OR entity with $5M+ assets. Verified by Empire Stock Transfer.

**Master Securityholder File (MSF)** — Empire Stock Transfer's authoritative, legally binding record of all Common B share ownership. The official shareholder register for all ST22-backed securities. Updated via UCC Article 8 entitlement orders on every ST22 transfer. **V8**

**BSA (Bank Secrecy Act)** — Federal anti-money laundering legislation (31 U.S.C. §5311 et seq.). Requires: CIP, CDD, beneficial ownership, transaction monitoring, SAR/CTR filing, recordkeeping, independent testing, compliance officer, and training.

**SAR (Suspicious Activity Report)** — Filing with FinCEN for transactions ≥$5,000 meeting BSA suspicious activity criteria. Empire Stock Transfer files SARs. Confidential — not disclosed to the subject. Regulatory basis: 31 CFR §1010.320.

**CTR (Currency Transaction Report)** — Filing for fiat on-ramp transactions ≥$10,000. Regulatory basis: 31 CFR §1010.311.

---

## 7. Trading & Liquidity

**CPMM (Constant Product Market Maker)** — Mathematical trading formula: x × y = k, where x = SOL reserve, y = ST22 reserve, k = constant product invariant. Fee (5%) applied before invariant calculation, ensuring k only increases. All intermediate calculations use u128 arithmetic to prevent overflow.

**Slippage** — Difference between expected and actual trade price. Configurable per order (default 1%, max 5%). If output falls below minimum after slippage, the trade reverts with Error 7002 (SlippageExceeded).

**Price Impact** — Price movement caused by a single trade. Transfer Hook Control 21 blocks any trade causing >2% impact versus TWAP. Measured in basis points (bps).

**TWAP (Time-Weighted Average Price)** — Rolling average price calculated across a configurable window (default: 30 minutes) with minimum 60 observations. Used as the reference for circuit breaker calculations. 3σ outlier rejection prevents single-block manipulation.

**Basis Points (bps)** — 1/100th of a percentage point. 100 bps = 1%. 499 bps = 4.99%. Used throughout for fee configuration, wallet limits, and price impact thresholds.

**LP (Liquidity Provider) Token** — Token representing a share of a liquidity pool. In OTCM Protocol, LP tokens are burned at Global Pool initialization — supply is permanently zero. No LP token holder exists. No withdrawal function exists.

**Fee Distribution** — 5% total (500 bps) per CEDEX trade: 2.00% issuer treasury (200 bps), 1.50% GROO staking pool (150 bps), 1.06% protocol operations (106 bps), 0.44% Global Pool — permanently locked (44 bps).

**Jito Block Engine** — Solana MEV protection infrastructure. CEDEX submits transactions to the Jito relayer for private inclusion — transactions are not visible in the public mempool until block inclusion. Prevents front-running and sandwich attacks. See ADR-010.

---

## 8. Oracle Network

**1:1 Attestation Oracle** — Empire Stock Transfer's cryptographic custody verification feed, updated every Solana block (~400ms). Confirms circulating ST22 supply does not exceed custodied Common B shares. Ed25519 signed. Zero-tolerance discrepancy. **V8**

**Ed25519** — NIST-standardized digital signature algorithm (EdDSA on Curve25519). Used by Empire Stock Transfer to sign custody attestation payloads. Verified natively by Solana's Ed25519 precompile (~120 CU). Replay prevention via slot + timestamp in signed payload.

**Oracle Staleness** — Duration since the last oracle update. Each oracle has a defined staleness threshold beyond which its data is considered unreliable. Custody: 1 slot. OFAC: 24h cache / 48h halt. AML: 6h cache. TWAP: 5 minutes.

**Byzantine Fault Tolerance (BFT)** — The property that a system continues operating correctly even when some nodes provide incorrect data. OTCM's oracle network requires 2-of-3 consensus for discrepancy resolution (primary Empire, backup OTCM node, quarterly audit).

**Chainalysis KYT** — Know Your Transaction. Blockchain analytics platform for AML compliance and investigation. Integrated in Transfer Hook Controls 11–15 for real-time risk scoring. Industry standard with widest entity coverage.

**TRM Labs** — Machine learning risk scoring for cryptocurrency transactions. 200+ behavioral features. Co-integrated with Chainalysis KYT as dual-provider AML. Different ML models reduce single-provider blind spots.

**Pyth Network** — Pull-based high-frequency price oracle on Solana. First-party data publishers (institutional market makers). Provides SOL/USD and ST22/SOL price data for TWAP calculation. Sub-second update cadence.

---

## 9. Blockchain & Solana

**Solana** — Layer 1 blockchain. Proof of History (PoH) + Tower BFT consensus. ~400ms block time. ~65,000 TPS theoretical. ~$0.00025 average transaction cost. Home chain for all OTCM Protocol programs and ST22 tokens.

**SPL Token-2022** — Solana Program Library next-generation token standard. Adds Transfer Hook, Metadata, Transfer Fee, Permanent Delegate, and Confidential Transfer extensions. The token program used for all ST22 mints. Program ID: `TokenzQdBNbLqP5VEhdkAS6EPFLC1PHnBqCXEpPxuEb`.

**CPI (Cross-Program Invocation)** — Solana mechanism for one program to call another. Token-2022 invokes the Transfer Hook via CPI on every transfer — this invocation is mandatory and cannot be skipped.

**Anchor** — Solana smart contract development framework by Coral. All five OTCM Protocol programs are built with Anchor 0.30+. Provides account serialization, instruction dispatch, PDA derivation, and IDL generation.

**Compute Units (CU)** — Solana's measure of on-chain computation cost. Each transaction has a CU budget. A complete CEDEX swap with all 42 Transfer Hook controls requires ~800,000 CU.

**Slot** — Solana's unit of time for block production. One slot ≈ 400ms. Custody oracle attestation is measured in slot age — attestations older than 1 slot are considered stale.

**Block Finality** — The point at which a transaction is irreversible. Solana: ~13 seconds (32 confirmations). CEDEX uses `confirmed` for reads and `finalized` for settlement.

**Helius** — Enterprise Solana RPC infrastructure provider. OTCM Protocol's primary RPC. Dedicated cluster (500+ req/sec). Enhanced WebSocket support.

**Triton** — Backup Solana RPC provider. Automatic failover when Helius is unavailable.

**Ledger Enterprise** — Institutional-grade HSM-backed key management. Used by OTCM Protocol for ST22 token operations (minting, transfers). Multi-sig governance with hardware security modules.

---

## 10. Key Management & Governance

**5-of-9 Multi-Sig** — Multi-signature wallet requiring 5 of 9 geographically distributed key holders to authorize program upgrades. 24-hour timelock on all actions. Keys stored on Ledger Enterprise HSMs.

**3-of-5 Multi-Sig** — Multi-signature wallet for parameter adjustments and emergency actions. 48-hour timelock for parameters. No timelock for Control 42 (requires Legal Counsel authorization).

**Timelock** — Mandatory waiting period between authorization and execution. Parameter changes: 48 hours. Program upgrades: 24 hours. Emergency freeze (Control 42): none — immediate. Timelocked actions can be cancelled by 2-of-5 during the window.

**Governance Proposal** — On-chain proposal for protocol changes. Three types: ParameterAdjustment (simple majority, 48h timelock), ProgramUpgrade (66.67% supermajority, 24h timelock, Certora re-verification), EmergencyAction (3-of-5 + Legal Counsel, immediate).

---

## 11. Audit & Formal Verification

**Certora Prover** — Symbolic execution and formal verification tool for smart contracts. Verifies mathematical properties hold under ALL possible execution conditions — not just tested scenarios. Six invariants verified for OTCM Protocol.

**Certora Invariant E.1** — No unauthorized minting: supply cannot increase without verified Empire custody deposit and Ed25519 signature.

**Certora Invariant E.2** — Custody ratio: every executed transfer has verified 1:1 backing at the moment of execution.

**Certora Invariant E.3** — Pool non-extractability: no instruction in any OTCM program can reduce Global Pool balance. Withdrawal is mathematically impossible.

**Certora Invariant E.4** — Hook completeness: every transfer on a hook-enabled mint triggers the Transfer Hook. Rejection causes atomic revert.

**Certora Invariant E.5** — Fee accuracy: actual fee is within 1 lamport of expected (5% of input amount). Rounding floors (favors pool).

**Certora Invariant E.6** — Circuit breaker correctness: breaker activates if and only if the threshold is exceeded. No false positives or false negatives.

**Quantstamp** — Smart contract security audit firm. Engaged for Transfer Hook and Oracle Aggregator programs.

**Halborn** — Penetration testing and security assessment firm. Engaged for Transfer Hook and Governance programs.

**OtterSec** — Smart contract audit firm. Engaged for AMM program.

---

## 12. People & Entities

**Berj Abajian** — CEO, Groovy Company, Inc. dba OTCM Protocol.

**Frank Yglesias** — CTO and Board Member, Groovy Company, Inc. dba OTCM Protocol. Technical authority over smart contract architecture and security decisions. frank@otcm.io.

**Patrick Mokros** — COO, Groovy Company, Inc. dba OTCM Protocol, and President of Empire Stock Transfer. Dual role disclosed as conflict of interest.

**John Morgan** — VP Issuer Services, OTCM Protocol.

**Legal Counsel** — Legal advisory role for OTCM Protocol. Authorizes Control 42 regulatory freeze. Reviews all regulatory filings and SEC engagement.

**Groovy Company, Inc.** — Wyoming Corporation, CIK: 1499275, OTC: GROO, 12 Daniel Rd East, Fairfield, NJ 07004. Operating entity for OTCM Protocol.

---

## 13. Deprecated Terminology

The following terms are obsolete and must never appear in any current document. They are listed here for historical reference and to prevent accidental reuse.

| Deprecated Term | Correct Replacement | Reason |
|---|---|---|
| **Series M** / **Preferred Series M** | Common Class B | SEC Crypto Task Force March 2026 directive. **V8** |
| **Security Meme Token (SMT)** | ST22 Digital Securities (issuers) or GROO Utility Token (GROO) | Terminology fully replaced. **V8** |
| **Howey Shield** | *(removed entirely)* | Framework obsolete. Category 1 Model B embraces Howey, does not avoid it. |
| **OTCM.VIP** | cedex.market | URL obsolete. |
| **cedex.otcm.io** | cedex.market | URL updated. **V8** |
| **frank@otcmeme.com** | frank@otcm.io | Contact updated. |
| **Jeff Turner** / **JDT Legal** / **CLO** | Legal Counsel | Attribution retired per board resolution March 31, 2026. |
| **Pink Current** | OTCID | OTC Markets Group renamed the tier. |
| **VestingConfig** | HoldingPeriodAccount | Account schema replaced in V7. Complete rewrite. |
| **VestingLocked** (Error 6024) | TokensLocked (Error 6024) | Error code retained, meaning changed in V7. |
| **Per-issuer bonding curve / FLP** | Global Unified CEDEX Liquidity Pool | Architecture changed in V6+. |
| **"illiquid OTC microcap"** | Professional, capability-led framing | No distress or pity narratives. Lead with infrastructure. **V8** |
| **"trapped shareholders"** | Professional framing | Same — no broken-market narratives. **V8** |
| **Five-layer architecture** | Nine-layer architecture | Layers 6–9 added in V7. |
| **Whitepaper V6** / **V7** references | Whitepaper V8 | All prior versions superseded. |
| **Rule 506(c)** or any 506(c) qualifier | Reg D (US accredited investors) | Do not append qualifiers to the exemption reference. |
| **"Empire as just a transfer agent"** | Empire Stock Transfer — qualified custodian AND sole investor onboarding authority | Empire's role is broader than transfer agent alone. |
| **OTCM's own STO/PPM** in issuer-facing docs | *(remove)* | Issuer-facing documents are platform infrastructure, not GROO corporate governance. |

---

## Usage Notes

- When uncertain about a term, check this glossary first — it is the authoritative source across all documentation
- V8 terminology is legally load-bearing — using obsolete terms can create regulatory confusion
- Terms should be used consistently across all documents: whitepaper, wiki, SDK, API docs, legal documents, marketing, and social media
- If a term is not in this glossary and is domain-specific to OTCM Protocol, it should be added via a PR to this page

---

## Related Documentation

- [Whitepaper V8 Glossary](Whitepaper-V8) — Inline glossary within the whitepaper
- [Contributing Guide](CONTRIBUTING) — Terminology requirements for contributors
- [Changelog](Changelog) — Version history including terminology changes

---

*OTCM Protocol Glossary · V8.0 · March 2026*
