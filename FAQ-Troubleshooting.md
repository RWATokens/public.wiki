<html><head></head><body><h1>RWA Tokens FAQ &amp; Troubleshooting</h1>
<p><strong>Issuers · Investors · Developers · Compliance · Module-Specific · Error Resolution</strong></p>
<p>Answers to common questions about the RWA Tokens platform, organized by audience and module. Part 2 provides step-by-step error resolution for every Transfer Hook error code (6001–6042), CEDEX trading issues, wallet problems, oracle and system issues, SDK/API problems, and module-specific overlay troubleshooting (Module 2 real estate, Module 3 CORECM critical minerals).</p>
<blockquote>
<p><strong>Why this is a single canonical FAQ.</strong> Support tickets are dominated by the same 30–40 questions. Centralizing the authoritative answer here — with citations to the underlying SEC release, federal regulation, or Solana program behavior — means support engineers, integrators, and counsel quote the same source. Conflicting answers across pages are a primary cause of compliance defects [1].</p>
</blockquote>
<hr>
<h2>Table of Contents</h2>
<p><strong>Part 1 — Frequently Asked Questions</strong></p>
<ol>
<li>Platform Overview</li>
<li>For Investors</li>
<li>For Issuers</li>
<li>For Developers</li>
<li>Regulatory &amp; Compliance</li>
<li>GROO Utility Token</li>
<li>Three-Module Questions (Module 1 / 2 / 3)</li>
</ol>
<p><strong>Part 2 — Troubleshooting</strong>
8. Transfer Hook Error Code Reference (6001–6042)
9. CEDEX Trading Issues
10. Wallet &amp; Connection Issues
11. Oracle &amp; System Issues
12. SDK &amp; API Issues
13. Module-Specific Troubleshooting</p>
<p><strong>Reference</strong>
14. Quick Reference: Error Resolution
15. Getting Help
16. References</p>
<hr>
<h1>Part 1 — Frequently Asked Questions</h1>
<hr>
<h2>1. Platform Overview</h2>
<p><strong>Q: What is RWA Tokens?</strong></p>
<p>RWA Tokens is institutional-grade infrastructure for tokenizing real-world assets on Solana, operated by Groovy Company, Inc. (Wyoming, CIK 1499275). The platform supports three asset modules — Module 1 (equities across US OTC, NASDAQ, AMEX, TSX, and global exchanges), Module 2 (real estate via Nevada SPE conversion), and Module 3 (CORECM — Carbon Ore, Rare Earth, and Critical Minerals). All three modules execute the same 42 immutable Transfer Hook controls in the Solana runtime, share the same Global Unified CEDEX Liquidity Pool, and share the same Empire Stock Transfer custody architecture.</p>
<p><strong>Q: What is an ST22 Digital Security?</strong></p>
<p>An ST22 Digital Security is a token on Solana (SPL Token-2022 standard) representing direct equity ownership in a company via Common Class B shares. Each ST22 token is backed 1:1 by Common Class B shares held in irrevocable custody at Empire Stock Transfer (an SEC §17A-registered transfer agent acting as qualified custodian for the ST22 program). ST22 tokens are classified as Category 5 Digital Securities under SEC Release No. 33-11412 (March 17, 2026) [2].</p>
<p><strong>Q: What is CEDEX?</strong></p>
<p>CEDEX (Compliant Exchange for Digital Securities) is the <strong>non-exchange AMM trading venue</strong> for ST22 tokens at cedex.market. It is purpose-built to execute SPL Token-2022 Transfer Hooks on every transfer and the only venue that preserves all 42 controls on every trade. CEDEX is <strong>not</strong> an exchange under Exchange Act §3(a)(1) and <strong>not</strong> an Alternative Trading System under Reg ATS — it is protocol-owned constant-product liquidity with no order matching, no market-maker bids, and no broker-dealer intermediation. This distinction is the foundation of Position I in the V11 consolidated no-action letter [3][4].</p>
<p><strong>Q: Why can't ST22 tokens trade on Raydium, Orca, or Jupiter?</strong></p>
<p>Those DEXs call the original SPL Token Program — not SPL Token-2022. This bypasses the Transfer Hook entirely, disabling all 42 security controls including custody verification, OFAC/SDN screening, AML scoring, accreditation checks, holding period enforcement, and (for Module 3) CFIUS pre-screen. Without those controls, ST22 tokens would become non-compliant securities. CEDEX exists to solve this architectural incompatibility (see ADR-002).</p>
<p><strong>Q: What is the Global Unified CEDEX Liquidity Pool?</strong></p>
<p>A single protocol-owned capital reserve shared across all ST22 issuers in all three modules. LP tokens were burned at initialization — withdrawal is mathematically impossible (no withdrawal function exists in the bytecode, the program is immutable, and Certora Prover formally verified this property as invariant E.3) [5]. Every new issuer inherits immediate secondary market depth. Every trade deepens the pool via a 0.44% permanent allocation.</p>
<p><strong>Q: What happens to my tokens if Groovy Company goes out of business?</strong></p>
<p>Your Common Class B shares remain in Empire Stock Transfer's irrevocable custody regardless of Groovy Company's status. Empire is an independent, SEC §17A-registered entity. Your direct equity claim is protected through the Certificate of Designation. Protective conversion controls (PC-35 through PC-38) automatically convert Common Class B into common stock upon material adverse events including loss of platform services [6][7].</p>
<hr>
<h2>2. For Investors</h2>
<p><strong>Q: Who can invest in ST22 Digital Securities?</strong></p>
<p>ST22 tokens are available to:</p>
<ul>
<li><strong>US accredited investors</strong> under Reg D</li>
<li><strong>Non-US persons</strong> under Reg S</li>
<li><strong>US retail investors</strong> under Reg CF (with applicable per-investor limits)</li>
</ul>
<p>All investors complete KYC/KYB/AML verification through Empire Stock Transfer before any ST22 token is delivered.</p>
<blockquote>
<p><strong>Why exact form names matter.</strong> "Reg D" is the regulation; specific exemptions inside Reg D include Rule 504, Rule 506(b), and Rule 506(c). Different exemptions impose different general-solicitation, accredited-investor, and verification standards. RWA Tokens uses "Reg D" as the canonical reference because the platform supports the relevant exemptions per offering rather than committing to a single rule [8].</p>
</blockquote>
<p><strong>Q: How do I become a verified investor?</strong></p>
<p>Complete the verification flow at portal.rwatokens.net, which routes to Empire's verification dashboard. Required documents:</p>

Investor Type | Required
-- | --
Individual | Government ID, proof of address, accreditation (income/net-worth/license) for Reg D
Entity | Formation documents, UBO identification, accredited-entity verification
Non-US person | Same plus Reg S non-US status attestation


<hr>
<h2>16. References</h2>
<ul>
<li>[1] OWASP Top 10 — A06:2021 Vulnerable and Outdated Components. Single canonical source pattern.</li>
<li>[2] U.S. Securities and Exchange Commission and U.S. Commodity Futures Trading Commission. <em>Joint Release Nos. 33-11412 and 34-105020 — Project Crypto.</em> March 17, 2026.</li>
<li>[3] U.S. Securities and Exchange Commission. <em>Joint Staff Statement on Tokenized Securities.</em> January 28, 2026.</li>
<li>[4] Galaxy Digital. <em>Submission to SEC Crypto Task Force — Tokenization framework and liquidity provider considerations.</em> April 14, 2026.</li>
<li>[5] Certora Prover for Solana documentation. https://docs.certora.com/en/latest/docs/solana/index.html — invariant E.3 (pool non-extractability).</li>
<li>[6] Empire Stock Transfer Integration documentation — SEC §17A custodian; Master Securityholder File; Ed25519 attestation lifecycle.</li>
<li>[7] Wyoming Statutes Title 17, Chapter 16 — Wyoming Business Corporation Act.</li>
<li>[8] Securities Act Rule 144, 17 CFR §230.144 — resale safe harbor; 6-month holding period for reporting issuers.</li>
<li>[9] Regulation S, 17 CFR §230.901 <em>et seq.</em> — offshore offerings; §903(b)(2) and §903(b)(3) holding-period bifurcation.</li>
<li>[10] Securities Exchange Act §13(d), 15 U.S.C. §78m(d); Schedule 13D / 13G beneficial-ownership reporting (5% threshold).</li>
<li>[11] <em>Guiding and Establishing National Innovation for U.S. Stablecoins (GENIUS) Act.</em> H.R. 4766, 118th Cong. (2024).</li>
<li>[12] Bank Secrecy Act, 31 U.S.C. §5311 <em>et seq.</em>; 31 CFR §1010.</li>
<li>[13] NYSE Rule 80B — Trading halts due to extraordinary market volatility (architectural reference for CB-20).</li>
<li>[14] SPL Token-2022 Transfer Hook Extension specification. https://spl.solana.com/token-2022/extensions</li>
<li>[15] V11 consolidated no-action letter to SEC Division of Trading and Markets, Position I (CEDEX as non-exchange AMM), Position II (Empire as qualified custodian), Position III (liquidity provider status under Exchange Act §3(a)(5) and §15(a)).</li>
<li>[16] RWA Tokens repository: https://github.com/groovy-company/rwa-tokens</li>
<li>[17] Board Resolution No. 2026-BR-003 — disclosure of Patrick Mokros's dual role as RWA Tokens COO and Empire Stock Transfer founder; conflict-of-interest disclosure.</li>
<li>[18] U.S. Department of the Treasury, Office of Foreign Assets Control. <em>Specially Designated Nationals List.</em> https://www.treasury.gov/ofac/downloads/sdn.xml</li>
<li>[19] Cross-module equivalence test, RWA Tokens repository at <code>tests/e2e/cross-module-equivalence.ts</code>. Asserts identical 42-control set executes on every transfer regardless of module.</li>
<li>[20] U.S. Geological Survey. <em>2022 Final List of Critical Minerals.</em> 87 Fed. Reg. 10381 (Feb. 24, 2022).</li>
<li>[21] 31 CFR Part 800 — Regulations Pertaining to Certain Investments in the United States by Foreign Persons (CFIUS).</li>
<li>[22] Export Administration Regulations, 15 CFR Parts 730–774; International Traffic in Arms Regulations, 22 CFR Parts 120–130.</li>
<li>[23] Nevada Revised Statutes Chapter 92A — Mergers, Conversions, Exchanges, and Domestications. §92A.105.</li>
<li>[24] OTC Markets Group. <em>OTCID Composite Disclosure tier</em> (formerly Pink Current). https://www.otcmarkets.com</li>
<li>[25] 26 U.S.C. §897 (FIRPTA); 26 U.S.C. §1445 (withholding); 26 CFR §1.1445.</li>
<li>[26] Federal Mine Safety and Health Act of 1977, 30 U.S.C. §801 <em>et seq.</em> MSHA Pattern of Violations criteria, 30 CFR Part 104.</li>
</ul>
<hr>
<h2>Related Documentation</h2>
<ul>
<li><a href="https://claude.ai/chat/CEDEX-API-Reference">CEDEX API Reference</a> — Full API documentation with error codes</li>
<li><a href="https://claude.ai/chat/SDK-Reference">SDK Reference</a> — TypeScript SDK with error handling patterns</li>
<li><a href="https://claude.ai/chat/Smart-Contract-Reference">Smart Contract Reference</a> — Transfer Hook error code registry (6001–6042) and 42-control catalog</li>
<li><a href="https://claude.ai/chat/Issuer-Onboarding-Guide">Issuer Onboarding Guide</a> — 9-stage issuer walkthrough with module-specific branches</li>
<li><a href="https://claude.ai/chat/Compliance-Integration-Guide">Compliance Integration Guide</a> — Regulatory framework + three-module overlays</li>
<li><a href="https://claude.ai/chat/Incident-Response-Playbook">Incident Response Playbook</a> — Operational escalation procedures</li>
<li><a href="https://claude.ai/chat/Network-Configuration">Network Configuration</a> — Program IDs, multi-sig, module overlay endpoints</li>
</ul>
<hr>
<p><em>RWA Tokens FAQ &amp; Troubleshooting · Groovy Company, Inc. · CIK 1499275 · Wyoming · Confidential</em></p></body></html># RWA Tokens FAQ & Troubleshooting

**Issuers · Investors · Developers · Compliance · Module-Specific · Error Resolution**

Answers to common questions about the RWA Tokens platform, organized by audience and module. Part 2 provides step-by-step error resolution for every Transfer Hook error code (6001–6042), CEDEX trading issues, wallet problems, oracle and system issues, SDK/API problems, and module-specific overlay troubleshooting (Module 2 real estate, Module 3 CORECM critical minerals).

> **Why this is a single canonical FAQ.** Support tickets are dominated by the same 30–40 questions. Centralizing the authoritative answer here — with citations to the underlying SEC release, federal regulation, or Solana program behavior — means support engineers, integrators, and counsel quote the same source. Conflicting answers across pages are a primary cause of compliance defects [1].

---

## Table of Contents

**Part 1 — Frequently Asked Questions**
1. Platform Overview
2. For Investors
3. For Issuers
4. For Developers
5. Regulatory & Compliance
6. GROO Utility Token
7. Three-Module Questions (Module 1 / 2 / 3)

**Part 2 — Troubleshooting**
8. Transfer Hook Error Code Reference (6001–6042)
9. CEDEX Trading Issues
10. Wallet & Connection Issues
11. Oracle & System Issues
12. SDK & API Issues
13. Module-Specific Troubleshooting

**Reference**
14. Quick Reference: Error Resolution
15. Getting Help
16. References

---

# Part 1 — Frequently Asked Questions

---

## 1. Platform Overview

**Q: What is RWA Tokens?**

RWA Tokens is institutional-grade infrastructure for tokenizing real-world assets on Solana, operated by Groovy Company, Inc. (Wyoming, CIK 1499275). The platform supports three asset modules — Module 1 (equities across US OTC, NASDAQ, AMEX, TSX, and global exchanges), Module 2 (real estate via Nevada SPE conversion), and Module 3 (CORECM — Carbon Ore, Rare Earth, and Critical Minerals). All three modules execute the same 42 immutable Transfer Hook controls in the Solana runtime, share the same Global Unified CEDEX Liquidity Pool, and share the same Empire Stock Transfer custody architecture.

**Q: What is an ST22 Digital Security?**

An ST22 Digital Security is a token on Solana (SPL Token-2022 standard) representing direct equity ownership in a company via Common Class B shares. Each ST22 token is backed 1:1 by Common Class B shares held in irrevocable custody at Empire Stock Transfer (an SEC §17A-registered transfer agent acting as qualified custodian for the ST22 program). ST22 tokens are classified as Category 5 Digital Securities under SEC Release No. 33-11412 (March 17, 2026) [2].

**Q: What is CEDEX?**

CEDEX (Compliant Exchange for Digital Securities) is the **non-exchange AMM trading venue** for ST22 tokens at cedex.market. It is purpose-built to execute SPL Token-2022 Transfer Hooks on every transfer and the only venue that preserves all 42 controls on every trade. CEDEX is **not** an exchange under Exchange Act §3(a)(1) and **not** an Alternative Trading System under Reg ATS — it is protocol-owned constant-product liquidity with no order matching, no market-maker bids, and no broker-dealer intermediation. This distinction is the foundation of Position I in the V11 consolidated no-action letter [3][4].

**Q: Why can't ST22 tokens trade on Raydium, Orca, or Jupiter?**

Those DEXs call the original SPL Token Program — not SPL Token-2022. This bypasses the Transfer Hook entirely, disabling all 42 security controls including custody verification, OFAC/SDN screening, AML scoring, accreditation checks, holding period enforcement, and (for Module 3) CFIUS pre-screen. Without those controls, ST22 tokens would become non-compliant securities. CEDEX exists to solve this architectural incompatibility (see ADR-002).

**Q: What is the Global Unified CEDEX Liquidity Pool?**

A single protocol-owned capital reserve shared across all ST22 issuers in all three modules. LP tokens were burned at initialization — withdrawal is mathematically impossible (no withdrawal function exists in the bytecode, the program is immutable, and Certora Prover formally verified this property as invariant E.3) [5]. Every new issuer inherits immediate secondary market depth. Every trade deepens the pool via a 0.44% permanent allocation.

**Q: What happens to my tokens if Groovy Company goes out of business?**

Your Common Class B shares remain in Empire Stock Transfer's irrevocable custody regardless of Groovy Company's status. Empire is an independent, SEC §17A-registered entity. Your direct equity claim is protected through the Certificate of Designation. Protective conversion controls (PC-35 through PC-38) automatically convert Common Class B into common stock upon material adverse events including loss of platform services [6][7].

---

## 2. For Investors

**Q: Who can invest in ST22 Digital Securities?**

ST22 tokens are available to:
- **US accredited investors** under Reg D
- **Non-US persons** under Reg S
- **US retail investors** under Reg CF (with applicable per-investor limits)

All investors complete KYC/KYB/AML verification through Empire Stock Transfer before any ST22 token is delivered.

> **Why exact form names matter.** "Reg D" is the regulation; specific exemptions inside Reg D include Rule 504, Rule 506(b), and Rule 506(c). Different exemptions impose different general-solicitation, accredited-investor, and verification standards. RWA Tokens uses "Reg D" as the canonical reference because the platform supports the relevant exemptions per offering rather than committing to a single rule [8].

**Q: How do I become a verified investor?**

Complete the verification flow at portal.rwatokens.net, which routes to Empire's verification dashboard. Required documents:

| Investor Type | Required |
|---|---|
| Individual | Government ID, proof of address, accreditation (income/net-worth/license) for Reg D |
| Entity | Formation documents, UBO identification, accredited-entity verification |
| Non-US person | Same plus Reg S non-US status attestation |

**Q: What is the holding period?**

| Offering | Holding Period | Reference |
|---|---|---|
| Reg D (US accredited) | 6 months (≈15,552,000 sec) | SEC Rule 144 [8] |
| Reg S (non-US, non-reporting issuer) | 12 months (≈31,536,000 sec) | Reg S §903(b)(3) [9] |
| Reg S (non-US, reporting issuer) | 6 months | Reg S §903(b)(2) [9] |

These periods are enforced on-chain by Transfer Hook Control HP-24 — they cannot be shortened, bypassed, or overridden by anyone, including Groovy Company. The timer starts at the moment tokens are delivered to your wallet [6].

**Q: How do I check when my holding period ends?**

```bash
curl -s https://api.cedex.market/v1/portfolio \
  -H "Authorization: Bearer <TOKEN>" | jq '.positions[] | {
    mint:              .mint,
    unlock_date:       .holding_period.unlock_date,
    seconds_remaining: .holding_period.seconds_remaining
  }'
```

The CEDEX portfolio dashboard at cedex.market shows the same data with a countdown.

**Q: What is the 4.99% wallet limit?**

No single wallet can hold more than 4.99% of any ST22 token's total supply. Transfer Hook Control PL-15 enforces this on every transfer — if the post-transfer balance would exceed 4.99%, the transaction reverts with Error 6020.

> **Why 4.99% specifically.** The 5% threshold is the Schedule 13D / 13G beneficial-ownership reporting trigger under Exchange Act §13(d) [10]. Capping at 4.99% means no single wallet can passively trigger a Schedule 13D/G filing obligation simply by accumulating tokens through ordinary trading. The 0.01% buffer prevents off-by-one rounding from causing the violation.

**Q: What are the trading fees?**

5.00% total per trade (500 basis points), distributed atomically on-chain:

| Component | Rate (bps) | Destination |
|---|---|---|
| Issuer treasury | 200 | Issuer's designated treasury wallet |
| GROO staking pool | 150 | Distributed to GROO stakers per epoch |
| Protocol operations | 106 | Groovy Company operating treasury |
| Global Pool | **44** | **Permanently locked — Certora E.3 [5]** |
| **Total** | **500** | **5.00%** |

Fees are deducted from each trade — they are not charged separately.

**Q: What wallet do I need?**

Any Solana-compatible wallet that supports SPL Token-2022. Phantom, Solflare, and Backpack are recommended. Hardware wallet support: Ledger and Trezor. Your wallet must be registered with Empire Stock Transfer before any ST22 transfer is permitted [6].

**Q: What payment methods are accepted?**

All ST22 purchases settle via GENIUS Act-compliant stablecoins:
- **USDC** (Circle) — mint `EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v`
- **PYUSD** (PayPal/Paxos) — mint `2b1kV6DkPAnxd5ixfnxCpjxmKwqjjaYmCZfHsFu24GXo`

No fiat wire. No SOL. No other cryptocurrency [11].

> **Why stablecoin only.** Investor consideration must be denominated in a stable unit of account for BSA/FinCEN recordkeeping, GAAP accounting, accreditation income tests, and Form 8-K materiality assessments. Pricing in SOL would mean a $50,000 Reg D investment is worth a different dollar amount the next day [12]. GENIUS Act-compliant stablecoins solve this without leaving the Solana settlement domain.

**Q: What are circuit breakers?**

Automated trading halts modeled on traditional exchange mechanisms (NYSE Rule 80B). If the price moves >10% in 5 minutes, trading halts for 15 minutes (CB-20). If a single trade would cause >2% price impact vs. the TWAP, the trade is blocked (CB-21). These operate at the smart contract level — there is no administrative override [13].

**Q: Can I lose my tokens?**

Your tokens are in your Solana wallet — you control the keys. You must safeguard your wallet seed phrase. If you lose your seed phrase, there is no recovery path (Groovy Company cannot access your wallet). Transfer Hook controls protect against market manipulation, sanctioned counterparties, and fraud; they do not protect against loss of wallet access. Use hardware wallets for any meaningful position.

---

## 3. For Issuers

**Q: What does tokenization cost?**

| Cost | Amount | When |
|---|---|---|
| Minting fee | $1,000–$25,000 (tiered by market cap) | One-time at Stage 7 |
| Legal documentation | Varies (issuer counsel) | Stages 3–6 |
| Empire custody agreement | Included in tripartite agreement | Stage 4 |
| CEDEX listing fee | $0 | Stage 8 |
| Ongoing platform fee | 5% of trading volume — paid by traders, not issuer | Continuous |
| Market maker | $0 — not required | N/A |

**Q: How long does onboarding take?**

Approximately 8–12 weeks from application to live CEDEX trading. The primary variable is legal documentation preparation (Certificate of Designation, board resolution), which depends on issuer counsel responsiveness. Detailed timeline in the Issuer Onboarding Guide §13.

**Q: What does the issuer earn from secondary trading?**

2.00% of every CEDEX trade routes automatically to the issuer's designated treasury wallet. Worked example:

| Daily CEDEX Volume | Issuer Revenue (2%) | Annualized |
|---|---|---|
| $10,000 | $200/day | $73,000 |
| $100,000 | $2,000/day | $730,000 |
| $1,000,000 | $20,000/day | $7,300,000 |

This is on-chain and automatic — no action required from the issuer once the treasury wallet is configured.

**Q: Do we need a market maker?**

No. The Global Unified CEDEX Liquidity Pool serves all issuers simultaneously. Eliminating the per-issuer market-maker requirement is a principal cost saving vs. ATS-based platforms ($5K–$20K/month per issuer in market-maker retainers).

**Q: Who controls token issuance?**

You do — through your board resolution authorizing the Common Class B issuance. Empire Stock Transfer mints exactly the number of ST22 tokens equal to the Common Class B shares deposited in irrevocable custody. The custody attestation oracle verifies this 1:1 backing every ~400 ms [6][14].

**Q: Can I revoke or recall tokens?**

No. There is no `forceTransfer` or `recoveryAddress` function in the ST22 program. Token movement always requires the holder's signature. The only platform-level intervention path is Control 42 (Regulatory Override), which requires Legal Counsel + 3-of-5 multi-sig and is reserved for SEC enforcement actions, court orders, active exploit containment, and OFAC emergency designations [15]. Issuers cannot trigger Control 42 — it is a platform-level control with documented legal basis required.

**Q: What happens if my company is acquired or goes private?**

Two paths:
1. **PC-37 (Material Corporate Event)** — automatic protective conversion of Common Class B into the surviving entity's equivalent securities, with token holders receiving the corresponding instrument
2. **Buy-back via Reg D / tender offer** — issuer purchases ST22 tokens from holders in a registered transaction; tokens are burned and Common Class B returns to issuer treasury

Either path requires legal counsel coordination at planning, not at execution.

---

## 4. For Developers

**Q: How do I install the SDK?**

```bash
npm install @rwa-tokens/sdk
# or
yarn add @rwa-tokens/sdk
# or
pnpm add @rwa-tokens/sdk
```

Peer dependencies: `@solana/web3.js@^1.95.0`, `@solana/spl-token@^0.4.0`, `@coral-xyz/anchor@^0.30.0`. Node.js 20 LTS+ required.

**Q: How do I initialize the client?**

```typescript
import { RwaTokensClient } from "@rwa-tokens/sdk";

const client = new RwaTokensClient({
  network:      "mainnet-beta",
  rpcEndpoint:  "https://mainnet.helius-rpc.com/?api-key=YOUR_KEY",
  commitment:   "confirmed",
  jitoEnabled:  true,
  priorityFee:  "auto",
});
```

See Network Configuration §9 for full options.

**Q: How do I subscribe to real-time custody attestations?**

```typescript
const ws = new WebSocket("wss://api.cedex.market/ws/v1");
ws.send(JSON.stringify({ action: "subscribe", channel: "custody", mint: "7xK9p2..." }));

ws.onmessage = (event) => {
  const msg = JSON.parse(event.data);
  if (msg.discrepancy_detected) {
    console.error("CUSTODY DISCREPANCY — all transfers halted");
  }
};
```

Custody attestations stream every ~400 ms (one per Solana slot). The `discrepancy_detected` flag triggers when on-chain supply > Empire-attested Common Class B balance, halting all transfers per Control CV-01 [6].

**Q: How do I simulate a transfer before submitting?**

```typescript
const result = await client.simulateTransfer({
  mint:        mintAddress,
  from:        senderWallet,
  to:          recipientWallet,
  amount:      1_000_000_000n,  // 1.0 token at 9 decimals
});

if (!result.allControlsPassed) {
  console.error("Pre-flight failed:", result.failedControl, result.errorCode);
}
```

Simulation runs all 42 controls without committing on-chain. Failed simulation returns the specific control ID (e.g., `HP-24`) and error code (e.g., `6024`) so the UI can give actionable feedback.

**Q: Where are the Anchor IDLs?**

Anchor IDLs ship with the SDK at `@rwa-tokens/sdk/idl/*.json` for all five programs (`rwa_transfer_hook`, `rwa_amm`, `rwa_liquidity_pool`, `rwa_governance`, `rwa_oracle_aggregator`). They are also published to the GitHub release per version [16].

**Q: What rate limits apply to the API?**

| Tier | REST | sendTransaction | WebSocket subscriptions |
|---|---|---|---|
| RWA Tokens Production (Helius dedicated) | 500+/sec | 100+/sec | Per-connection |
| Devnet | 100/sec | 25/sec | Per-connection |
| Public fallback (Triton) | Rate-limited | Rate-limited | — |

429 responses include `Retry-After` headers. SDK retries with exponential backoff (1s, 2s, 4s, max 3 retries).

---

## 5. Regulatory & Compliance

**Q: Are ST22 tokens securities?**

Yes. ST22 tokens are Category 5 Digital Securities under SEC Release No. 33-11412 (March 17, 2026) [2]. The platform embraces securities classification under Category 1 Model B per the January 28, 2026 Joint Staff Statement on Tokenized Securities [3].

**Q: What is Category 1 Model B?**

The SEC framework for compliant tokenization where:
1. The issuer directly authorizes tokenization (board resolution required)
2. DLT is used in official shareholder records (Empire MSF + Solana on-chain MSF)
3. A regulated custodian holds the backing assets (Empire as SEC §17A custodian)
4. No third-party intermediary holds tokens (direct ownership; no platform broker-dealer)
5. Compliance enforcement is at the issuance layer (42 controls in Solana runtime)
6. Real-time recordkeeping (Ed25519 attestation every ~400 ms)
7. Counterparty risk eliminated (no platform middleware)

RWA Tokens satisfies all seven requirements [3][6].

**Q: Who handles investor verification?**

Empire Stock Transfer is the sole ST22 program onboarding authority. Empire performs:
- KYC (individuals)
- KYB (entities, including UBO identification)
- AML screening (Chainalysis KYT + TRM Labs)
- OFAC/SDN screening
- Wallet address registration in the on-chain MSF

Groovy Company does not perform investor onboarding [6][17].

**Q: How does OFAC screening work?**

Three-layer screening on every transfer (not just at onboarding):

| Layer | Method | Catches |
|---|---|---|
| 1 | Exact wallet address match | Direct SDN listings |
| 2 | Fuzzy entity name matching | Aliases, transliterations |
| 3 | 2-hop graph clustering | Proxy wallets, layering |

The SDN list refreshes hourly with emergency push capability for priority designations [18].

**Q: What happens if my wallet gets flagged by OFAC after onboarding?**

Controls SC-30 through SC-32 re-screen every wallet on every transfer. If your wallet is added to the SDN list after onboarding, your next transfer attempt blocks immediately (Error 6003 sender-side or 6004 receiver-side). Contact compliance@rwatokens.net.

**Q: What is the regulatory freeze (Control 42)?**

An immediate halt of all transfers on a specific mint, authorized by Legal Counsel + 3-of-5 emergency multi-sig. Used for SEC enforcement actions, court orders, active exploit containment, and OFAC emergency designations. No timelock — executes immediately. The freeze can be targeted (specific mints or wallet clusters) rather than platform-wide. Every Control 42 invocation creates a permanent on-chain audit record per RK-39 [15].

**Q: What is the V11 no-action letter?**

A consolidated submission to the SEC Division of Trading and Markets covering three positions:
- **Position I** — CEDEX as a non-exchange AMM trading venue (not an ATS, not an exchange)
- **Position II** — Empire Stock Transfer as qualified custodian for the ST22 program
- **Position III** — Liquidity Provider status under Exchange Act §3(a)(5) and §15(a)

The Galaxy Digital April 14, 2026 SEC Crypto Task Force submission [4] supports the architectural model. V11 is pending as of this writing.

---

## 6. GROO Utility Token

**Q: Is GROO a security?**

**No.** GROO is a Utility Token — NOT a security, NOT an STO, NOT backed by shares. GROO and ST22 are distinct token classes with different regulatory frameworks. Under Release No. 33-11412, GROO is classified as Category 1 (Digital Commodity) or Category 3 (Digital Tool) — formal counsel determination required per offering [2].

> **Why this distinction matters.** Conflating GROO with the Groovy Security Token (STO) or with ST22 Digital Securities is the primary internal communication risk. GROO has no founder allocation, no pre-sale, no treasury reserve — distribution is organic via a deterministic linear bonding curve starting at 0.000001 SOL. The Groovy Security Token (STO) is a separate $20M Reg D raise of Common Class B shares that seeds the Solana Treasury → Global Pool. ST22 Digital Securities are per-issuer Common Class B tokenizations (the platform product). All three are distinct.

**Q: What does GROO do?**

Ecosystem utility:
- Governance voting rights (formal activation 2028+)
- Staking rewards (1.50% of all CEDEX trading fees distributed to stakers per epoch)
- Platform feature access tiers
- Future functionality per the protocol roadmap

It does not represent equity ownership in any company.

**Q: How is GROO distributed?**

Organic distribution via a deterministic linear bonding curve starting at 0.000001 SOL. No pre-sale, no founder allocation, no treasury reserve, no ICO. Anyone can purchase GROO at the curve price; price increases linearly with supply minted.

**Q: Can I stake GROO?**

Staking activates after the bonding curve graduates. Stakers receive a pro-rata share of the 1.50% staking-pool fee allocation per epoch (≈2.6 days / ~563,000 Solana slots). APY ranges depend on total staked supply.

---

## 7. Three-Module Questions

**Q: Does Module 2 (Real Estate) work the same way as Module 1 (Equities)?**

Yes — at the runtime level. All three modules execute the **identical 42-control set** on every transfer. The cross-module equivalence test asserts this in CI [19]. What differs is the off-chain compliance overlay:

| Overlay | Module 1 | Module 2 | Module 3 |
|---|---|---|---|
| Reporting issuer flag (HP-25) | OTC Markets API | N/A | N/A |
| FIRPTA queue | N/A | 15% withholding on non-US distributions | N/A |
| NRS 92A.105 conversion engine | N/A | LLC → corporation pre-tokenization | N/A |
| Title insurance bridge | N/A | Lis pendens / claim detection | N/A |
| CFIUS pre-screen | N/A | N/A | 5% UBO foreign-government-backing graph |
| USGS critical mineral classifier | N/A | N/A | 50-mineral list mapping |
| MSHA POV monitor | N/A | N/A | Pattern of Violations alerting |

> **Why off-chain overlays.** Putting module-specific behavior in the on-chain Transfer Hook would (1) require redeploying the program for new module types and (2) violate the cross-module equivalence guarantee. Off-chain overlays let the platform add Module 4 (e.g., infrastructure debt) without touching the core 42-control runtime [19].

**Q: What's different about Module 3 (CORECM)?**

Module 3 covers equity in US-domiciled issuers operating in the strategic minerals supply chain — lithium, cobalt, nickel, manganese, graphite, rare earth elements, and the 50 minerals on the USGS 2022 Final List [20]. Three module-specific differences:

1. **CFIUS pre-screen at 5% UBO** — beneficial-ownership tracking uses the 5% CFIUS threshold under 31 CFR Part 800, not the 25% FinCEN baseline [21]. The off-chain `m3-cfius-prescreen` service maintains a foreign-government-backing graph that flags wallet clusters whose cumulative UBO would trigger CFIUS jurisdiction.
2. **Selective Control 42** — when CFIUS issues a mitigation order targeting specific foreign acquirers, RWA Tokens supports freezing only the flagged wallet cluster while non-flagged wallets continue trading. Platform-wide freeze is reserved for actual platform-wide events.
3. **Export control pre-screen** — `m3-ear-prescreen` checks ECCN classification and end-use against EAR (15 CFR Parts 730–774) and ITAR (22 CFR Parts 120–130) [22] before allowing distribution flows that could be construed as deemed exports.

**Q: Can a single wallet hold ST22 tokens from different modules?**

Yes. Module categorization is a property of the issuer (and the off-chain overlay applied), not the wallet. A single wallet can hold a Module 1 OTCID equity ST22, a Module 2 real estate SPE ST22, and a Module 3 critical-minerals junior ST22 simultaneously. Each token executes the same 42 controls plus any module-specific overlay associated with its issuer.

**Q: Does Module 2 work for non-US real estate?**

Currently US-domiciled commercial real estate only, with the underlying SPE incorporated as a Nevada corporation (post-NRS 92A.105 conversion from LLC if applicable) [23]. Non-US real estate is a Phase 3 expansion; the FIRPTA withholding logic is US-specific and would need replacement with the relevant withholding regime (e.g., HMRC for UK property, ATO for Australia).

**Q: Does Module 3 cover commodities or just equity in mining issuers?**

Module 3 tokenizes **equity in mining/processing/refining issuers**, not the commodity itself. Tether Gold (XAUT) and Pax Gold (PAXG) are bearer commodity tokens — a different asset class. Module 3 is for tokenizing the equity of, e.g., a US lithium mining junior or a rare-earth processing facility, with Common Class B at Empire and the full 42-control runtime plus CFIUS/USGS/MSHA overlays.

---

# Part 2 — Troubleshooting

---

## 8. Transfer Hook Error Code Reference (6001–6042)

When a transfer fails, the SPL Token-2022 program returns the error code raised by the Transfer Hook. Codes are organized by control category. The full registry is in the Smart Contract Reference; this section is the actionable resolution guide.

### 8.1 Custody Errors (6001–6002)

| Code | Name | Cause | Resolution |
|---|---|---|---|
| **6001** | `CustodyDiscrepancy` | On-chain supply > Empire-attested Common Class B | **System-level.** All transfers for this mint halt automatically per CV-01. Wait for incident response (target SLA: <2 hours per Incident Response Playbook §7). Check status.cedex.market. |
| **6002** | `CustodyOracleUnavailable` | Custody attestation stale (>5 slots / ~2 sec) | **System-level.** Custody relay degraded. Auto-recovery typical within minutes. If persistent, P1 escalation. |

### 8.2 Sanctions / AML Errors (6003–6006)

| Code | Name | Cause | Resolution |
|---|---|---|---|
| **6003** | `SenderSanctioned` | Sender wallet matches OFAC SDN | **Permanent.** Contact compliance@rwatokens.net. |
| **6004** | `ReceiverSanctioned` | Receiver wallet matches OFAC SDN | **Permanent.** Receiver must clear the SDN listing through OFAC, not through RWA Tokens. |
| **6005** | `OfacOracleStale` | OFAC oracle stale >48 hours | **System-level.** All transfers halt per CB-23. Check status.cedex.market. |
| **6006** | `AMLHighRisk` | Chainalysis KYT or TRM Labs risk score >70/100 | **Not auto-recoverable.** Contact compliance@rwatokens.net for review. Score is the maximum of the two providers' scores. |

### 8.3 Holding Period Error (6024)

| Code | Name | Cause | Resolution |
|---|---|---|---|
| **6024** | `TokensLocked` | Holding period not elapsed | **Wait.** Check unlock date via portfolio endpoint. **This cannot be shortened or overridden** [8][9]. |

```bash
curl -s https://api.cedex.market/v1/portfolio \
  -H "Authorization: Bearer <TOKEN>" | jq '.positions[] | select(.mint=="<MINT>") | .holding_period'
```

### 8.4 Position Limit Errors (6020–6023)

| Code | Name | Cause | Resolution |
|---|---|---|---|
| **6020** | `WalletLimitExceeded` | Post-transfer balance would exceed 4.99% of supply | **Reduce amount.** `max_allowed = total_supply × 0.0499 - current_balance`. |
| **6021** | `PriceImpactExceeded` | Single trade would move price >2% vs TWAP | **Split your order** into smaller trades. Each must cause <2% impact individually. |
| **6022** | `VelocityExceeded` | Wallet exceeded 50 transactions/hour | **Wait.** Velocity window resets after the limit period (see Network Configuration §7.1). |
| **6023** | `CrossWalletDetected` | Behavioral clustering flagged coordinated activity | **Not auto-recoverable.** Contact compliance@rwatokens.net. |

### 8.5 Circuit Breaker Errors (6005, 6036–6038)

| Code | Name | Cause | Resolution |
|---|---|---|---|
| **6036** | `GlobalCircuitBreaker` | Platform-wide trading halt | **System-level.** All ST22 trading paused. Check status.cedex.market. |
| **6037** | `DailySellLimitExceeded` | Wallet sold >30% of circulating supply in 24h | **Wait 24 hours.** Other wallets unaffected. |
| **6038** | `CustodyDiscrepancyHalt` | Custody discrepancy confirmed for affected mint | **System-level.** Trading halted for that mint pending oracle consensus. |

### 8.6 Emergency Errors (6039–6042)

| Code | Name | Cause | Resolution |
|---|---|---|---|
| **6039** | `OFACEmergencyBlock` | Treasury emergency SDN designation matched your wallet | **Permanent.** Contact compliance@rwatokens.net immediately. |
| **6040** | `OracleConsensusFail` | 2-of-3 oracle consensus not reached | **Transient.** Retry after a few minutes. If persistent, oracle services under investigation. |
| **6041** | `ControlledMigration` | Smart contract upgrade in progress | **Temporary.** Wait for the 24-hour timelock to complete. Status updates at status.cedex.market. |
| **6042** | `RegulatoryOverride` | Control 42 freeze active (Legal Counsel + 3-of-5) | **Indefinite.** Freeze remains until lifted by 3-of-5. See [15]. |

---

## 9. CEDEX Trading Issues

**"My order shows pending for >30 seconds."**

CEDEX submits orders through Jito Block Engine for MEV protection. During Solana congestion, Jito bundling can add 15–60 seconds. If pending >5 minutes, the bundle was likely dropped — retry. SDK handles this automatically with priority-fee escalation.

**"Price impact warning on a small trade."**

The 2% price impact limit is calculated against the 30-minute TWAP, not the spot mid. If the pool has been quiet, a small absolute trade can still trigger >2% TWAP deviation. Wait for additional volume to update the TWAP, or use a limit order at a price within the threshold.

**"Slippage on my swap exceeded my tolerance."**

Set a higher slippage tolerance for low-liquidity pairs (1–3% is reasonable for newly listed Module 1 issuers). For Module 2 and Module 3 ST22 pairs at launch, expect higher slippage until the pool depth grows.

---

## 10. Wallet & Connection Issues

**"Phantom doesn't show my ST22 token."**

Phantom auto-detects most SPL tokens, but Token-2022 with Transfer Hook extensions sometimes require manual addition:

1. Wallet → Manage Token List → Add Custom Token
2. Paste the ST22 mint address (base58)
3. Confirm

If still not showing: check that you're on Mainnet-Beta, not Devnet.

**"Transaction fails with 'mint not found'."**

The wallet is not registered in Empire's MSF. Until Empire registers the wallet (post-KYC), the ST22 program rejects all transfers to that wallet. Complete verification at portal.rwatokens.net.

**"Hardware wallet won't sign Token-2022 transactions."**

Older Ledger / Trezor firmware lacks Token-2022 support. Update to the latest firmware. Specifically, Ledger Solana app v1.4.0+ is required for Token-2022 with Transfer Hook signatures.

---

## 11. Oracle & System Issues

**"Status page shows 'OFAC Oracle: Stale'."**

The OFAC SDN list has not refreshed within the expected window. If stale <24h, trading continues on the cached list. If stale >48h, all transfers halt (Error 6005). The operations team is actively refreshing per Incident Response Playbook §9.

**"Status page shows 'MEV Protection: Degraded'."**

Jito Block Engine unavailable. Trading continues without private transaction submission — your trades are visible in the public mempool. Consider waiting before executing large orders. All other 42 controls remain active.

**"Solana network is congested."**

Transactions may fail with `TransactionExpiredBlockheightExceeded`. Retry with a higher priority fee. The SDK handles this automatically with exponential backoff (1s, 2s, 4s, max 3 retries).

**"Custody attestation shows discrepancy detected."**

This is a **P0 incident**. All transfers for the affected mint halt automatically per CV-01. Do not retry — wait for the operations team. Real custody discrepancies are extremely rare; the more common cause is a transient oracle relay issue, which auto-resolves.

---

## 12. SDK & API Issues

**"`@rwa-tokens/sdk` installation fails."**

```bash
# Verify Node.js 20+
node --version

# Clear npm cache
npm cache clean --force

# Install with explicit registry
npm install @rwa-tokens/sdk --registry https://registry.npmjs.org
```

**"API returns 401 Unauthorized."**

Bearer token expired (24-hour TTL). Re-authenticate:

```bash
# 1. Get challenge
curl -X POST https://api.cedex.market/v1/auth/challenge \
  -H "Content-Type: application/json" \
  -d '{"wallet": "YOUR_WALLET_ADDRESS"}'

# 2. Sign and verify
curl -X POST https://api.cedex.market/v1/auth/verify \
  -H "Content-Type: application/json" \
  -d '{"wallet": "...", "challenge": "...", "signature": "..."}'
```

**"API returns `EMPIRE_VERIFICATION_REQUIRED`."**

Wallet has not completed Empire KYC/KYB. Complete verification at portal.rwatokens.net before accessing authenticated endpoints.

**"`simulateTransfer` returns unexpected error."**

Verify: mint is base58, wallets are valid, amount is in raw units (with decimals applied). For 9-decimal tokens, 1.0 token = `1_000_000_000n` (BigInt — not Number, which loses precision above 2^53).

**"WebSocket connection drops frequently."**

Implement ping/pong handling:

```typescript
ws.on("ping", () => ws.pong());

ws.onclose = () => {
  setTimeout(
    () => reconnect(),
    Math.min(1000 * 2 ** retryCount, 30_000),
  );
};
```

The server pings every 30 seconds; missing 2 pongs terminates the connection.

**"TypeScript types not resolving."**

```json
// tsconfig.json
{
  "compilerOptions": {
    "moduleResolution": "node",
    "esModuleInterop": true,
    "target": "ES2020"
  }
}
```

---

## 13. Module-Specific Troubleshooting

### 13.1 Module 1 (Equities)

**"OTC tier classification looks wrong."**

The `m1-otc-tier` overlay polls OTC Markets Group's API hourly. Tier changes (e.g., OTCID → Pink Limited) propagate within ~1 hour. If you believe the classification is incorrect, contact compliance@rwatokens.net with the OTC Markets ticker and OTCID Composite Disclosure status.

> **Why OTCID and not Pink Current.** OTC Markets Group renamed Pink Current to OTCID effective 2025. RWA Tokens uses OTCID throughout to match the current OTC Markets nomenclature [24].

**"Reporting-issuer status flag toggled unexpectedly."**

HP-25 reads the SEC EDGAR oracle for current reporting status (Form 10-K / 10-Q / 8-K). If a Form 15 deregistration was filed, the issuer becomes non-reporting and the Reg S holding period bifurcates: 6 months → 12 months. The flag toggle is correct; the underlying SEC filing changed [9].

### 13.2 Module 2 (Real Estate)

**"FIRPTA withholding shows pending."**

The `m2-firpta-queue` overlay processes FIRPTA 15% withholding on non-US distributions. SLA: 24–48 hours. Distribution events queued before this window show as pending. If pending >48 hours, contact compliance@rwatokens.net [25].

**"NRS 92A.105 conversion blocked."**

The `m2-nrs-conversion` engine requires:
1. Nevada Secretary of State Articles of Conversion filed
2. Plan of Conversion adopted by the LLC's members
3. Articles of Incorporation for the resulting corporation filed
4. Common Class B Certificate of Designation filed

Verify all four documents are recorded with Nevada SOS before retrying. The engine cross-checks the filing receipt; a missing receipt is the most common blocker [23].

**"Title insurance bridge shows lis pendens."**

The `m2-title-bridge` overlay detects recorded lis pendens (notices of pending lawsuit) on the underlying real property. ST22 transfers for the affected mint halt pending resolution per PC-38 (Protective Conversion — title defect). Resolution requires either dismissal of the underlying suit or activation of PC-38 to convert ST22 holders into common stock of the SPE.

### 13.3 Module 3 (CORECM)

**"CFIUS pre-screen flagged my purchase."**

The `m3-cfius-prescreen` overlay flagged your wallet's UBO graph as potentially crossing the 5% CFIUS threshold for a foreign-government-backed cluster. Submit:
1. UBO documentation (FinCEN BOI Reports for relevant entities)
2. Ownership chain disclosure (cumulative percentage)
3. Foreign-government-affiliation attestation

Send to compliance@rwatokens.net. Resolution typically 5–10 business days [21].

**"USGS critical mineral classification disputed."**

The `m3-usgs-classify` overlay maps issuer SIC/NAICS codes to the USGS 2022 Final List of Critical Minerals (87 Fed. Reg. 10381) [20]. Disputes typically arise when an issuer operates across multiple mineral categories. Submit:
1. Most recent 10-K with mining operations summary
2. Production volumes by mineral
3. USGS classification appeal (if filed)

Send to compliance@rwatokens.net.

**"MSHA POV monitor triggered an alert."**

The `m3-msha-monitor` overlay detected a Pattern of Violations notice or Imminent Danger Order against a mine operated by the issuer (30 CFR Part 104) [26]. ST22 transfers continue but the issuer's IDOS score drops, which may affect investor disclosure obligations. The alert is informational unless escalated to a federal enforcement action.

**"EAR/ITAR pre-screen blocked a distribution."**

The `m3-ear-prescreen` overlay flagged the distribution flow as a potential deemed export under EAR (15 CFR Parts 730–774) or ITAR (22 CFR Parts 120–130) [22]. Common cause: a non-US wallet receiving distributions tied to ECCN-classified rare-earth processing technology. Resolution requires either an export license or exclusion verification.

---

## 14. Quick Reference: Error Resolution

| Symptom | Most Likely Error | Action |
|---|---|---|
| "Transfer failed" on sell | **6024** (TokensLocked) | Check holding period — wait for unlock |
| "Transfer failed" on large buy | **6020** (WalletLimit) | Reduce amount below 4.99% |
| "Transfer failed" on large trade | **6021** (PriceImpact) | Split into smaller orders |
| All transfers failing for one mint | **6001 / 6002** (Custody) | System issue — check status.cedex.market |
| All transfers failing platform-wide | **6036** or **6042** | System issue — check status.cedex.market |
| "Not verified" on auth endpoint | `EMPIRE_VERIFICATION_REQUIRED` | Complete KYC at portal.rwatokens.net |
| Trade rejected before on-chain | Pre-flight compliance failure | Read error code in response |
| Wallet not showing tokens | Token not added | Add ST22 mint address manually |
| 429 Too Many Requests | Rate limit | Reduce request frequency |
| WebSocket disconnects | Missed pong | Implement ping/pong handler |
| FIRPTA withholding pending | M2 overlay queue | Wait 24–48h SLA |
| CFIUS pre-screen flagged | M3 overlay | Submit UBO documentation |
| MSHA POV alert | M3 overlay | Informational unless federal enforcement |

---

## 15. Getting Help

| Channel | Use |
|---|---|
| **Status page** | status.cedex.market — system health, active incidents |
| **Investor support** | support@rwatokens.net — account, KYC, trading questions |
| **Issuer support** | issuers@rwatokens.net — onboarding, tokenization, revenue |
| **Developer support** | developers@rwatokens.net — SDK, API, integration |
| **Compliance** | compliance@rwatokens.net — OFAC flags, AML reviews, regulatory, module-specific (FIRPTA, CFIUS, USGS, MSHA, EAR/ITAR) |
| **Security** | security@rwatokens.net — vulnerability reports (NEVER in public issues; RFC 9580 PGP available) |
| **Incidents** | incidents@rwatokens.net — operational incidents (see Incident Response Playbook §3) |
| **Documentation** | wiki.rwatokens.net |

---

## 16. References

- [1] OWASP Top 10 — A06:2021 Vulnerable and Outdated Components. Single canonical source pattern.
- [2] U.S. Securities and Exchange Commission and U.S. Commodity Futures Trading Commission. *Joint Release Nos. 33-11412 and 34-105020 — Project Crypto.* March 17, 2026.
- [3] U.S. Securities and Exchange Commission. *Joint Staff Statement on Tokenized Securities.* January 28, 2026.
- [4] Galaxy Digital. *Submission to SEC Crypto Task Force — Tokenization framework and liquidity provider considerations.* April 14, 2026.
- [5] Certora Prover for Solana documentation. https://docs.certora.com/en/latest/docs/solana/index.html — invariant E.3 (pool non-extractability).
- [6] Empire Stock Transfer Integration documentation — SEC §17A custodian; Master Securityholder File; Ed25519 attestation lifecycle.
- [7] Wyoming Statutes Title 17, Chapter 16 — Wyoming Business Corporation Act.
- [8] Securities Act Rule 144, 17 CFR §230.144 — resale safe harbor; 6-month holding period for reporting issuers.
- [9] Regulation S, 17 CFR §230.901 *et seq.* — offshore offerings; §903(b)(2) and §903(b)(3) holding-period bifurcation.
- [10] Securities Exchange Act §13(d), 15 U.S.C. §78m(d); Schedule 13D / 13G beneficial-ownership reporting (5% threshold).
- [11] *Guiding and Establishing National Innovation for U.S. Stablecoins (GENIUS) Act.* H.R. 4766, 118th Cong. (2024).
- [12] Bank Secrecy Act, 31 U.S.C. §5311 *et seq.*; 31 CFR §1010.
- [13] NYSE Rule 80B — Trading halts due to extraordinary market volatility (architectural reference for CB-20).
- [14] SPL Token-2022 Transfer Hook Extension specification. https://spl.solana.com/token-2022/extensions
- [15] V11 consolidated no-action letter to SEC Division of Trading and Markets, Position I (CEDEX as non-exchange AMM), Position II (Empire as qualified custodian), Position III (liquidity provider status under Exchange Act §3(a)(5) and §15(a)).
- [16] RWA Tokens repository: https://github.com/groovy-company/rwa-tokens
- [17] Board Resolution No. 2026-BR-003 — disclosure of Patrick Mokros's dual role as RWA Tokens COO and Empire Stock Transfer founder; conflict-of-interest disclosure.
- [18] U.S. Department of the Treasury, Office of Foreign Assets Control. *Specially Designated Nationals List.* https://www.treasury.gov/ofac/downloads/sdn.xml
- [19] Cross-module equivalence test, RWA Tokens repository at `tests/e2e/cross-module-equivalence.ts`. Asserts identical 42-control set executes on every transfer regardless of module.
- [20] U.S. Geological Survey. *2022 Final List of Critical Minerals.* 87 Fed. Reg. 10381 (Feb. 24, 2022).
- [21] 31 CFR Part 800 — Regulations Pertaining to Certain Investments in the United States by Foreign Persons (CFIUS).
- [22] Export Administration Regulations, 15 CFR Parts 730–774; International Traffic in Arms Regulations, 22 CFR Parts 120–130.
- [23] Nevada Revised Statutes Chapter 92A — Mergers, Conversions, Exchanges, and Domestications. §92A.105.
- [24] OTC Markets Group. *OTCID Composite Disclosure tier* (formerly Pink Current). https://www.otcmarkets.com
- [25] 26 U.S.C. §897 (FIRPTA); 26 U.S.C. §1445 (withholding); 26 CFR §1.1445.
- [26] Federal Mine Safety and Health Act of 1977, 30 U.S.C. §801 *et seq.* MSHA Pattern of Violations criteria, 30 CFR Part 104.

---

## Related Documentation

- [[CEDEX API Reference](https://claude.ai/chat/CEDEX-API-Reference)](CEDEX-API-Reference) — Full API documentation with error codes
- [[SDK Reference](https://claude.ai/chat/SDK-Reference)](SDK-Reference) — TypeScript SDK with error handling patterns
- [[Smart Contract Reference](https://claude.ai/chat/Smart-Contract-Reference)](Smart-Contract-Reference) — Transfer Hook error code registry (6001–6042) and 42-control catalog
- [[Issuer Onboarding Guide](https://claude.ai/chat/Issuer-Onboarding-Guide)](Issuer-Onboarding-Guide) — 9-stage issuer walkthrough with module-specific branches
- [[Compliance Integration Guide](https://claude.ai/chat/Compliance-Integration-Guide)](Compliance-Integration-Guide) — Regulatory framework + three-module overlays
- [[Incident Response Playbook](https://claude.ai/chat/Incident-Response-Playbook)](Incident-Response-Playbook) — Operational escalation procedures
- [[Network Configuration](https://claude.ai/chat/Network-Configuration)](Network-Configuration) — Program IDs, multi-sig, module overlay endpoints

---

*RWA Tokens FAQ & Troubleshooting · Groovy Company, Inc. · CIK 1499275 · Wyoming · Confidential*