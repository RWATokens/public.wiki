# CEDEX Core v1.0

**CPMM AMM, Transfer Hook, staking, Global Pool**

| Field | Value |
|-------|-------|
| Issue type | Milestone |
| Phase | Genesis |
| Track | Technical |
| Urgency | Blocker |
| Status | Backlog |
| Layer | L4 — AMM, L5 — CEDEX |
| Gate | G1 |
| Start date | 2026-04-07 |
| End date | 2026-06-30 |

---

## Description

Five Rust/Anchor programs for Solana Mainnet-Beta — CPMM AMM engine (x × y = k, u128), 42 Transfer Hook security controls via Token-2022 CPI, Global Unified CEDEX Liquidity Pool (LP burned, immutable), GROO staking (4 tiers), and oracle aggregator (Empire Ed25519, OFAC, AML, TWAP). Code freeze June 30 — auditors (Quantstamp, Halborn, Certora) need full 60 days before September 1 mainnet.

---

## Labels

| Label | Hex | Category |
|-------|-----|----------|
| `phase:genesis` | `#0E1829` | Phase |
| `track:technical` | `#0C447C` | Track |
| `urgency:blocker` | `#A32D2D` | Urgency |
| `layer:L4` | `#185FA5` | Layer |
| `layer:L5` | `#185FA5` | Layer |
| `gate:G1` | `#5F5E5A` | Gate |

---

## Five programs in scope

| Program | Purpose | Upgrade authority |
|---------|---------|-------------------|
| `otcm_transfer_hook` | 42 sequential security controls on every ST22 transfer via Token-2022 CPI | 5-of-9 multi-sig + 24h timelock |
| `otcm_amm` | CPMM trading engine (x × y = k) with u128 overflow-safe arithmetic | 5-of-9 multi-sig + 24h timelock |
| `otcm_liquidity_pool` | Global Unified CEDEX Liquidity Pool — protocol-owned, LP burned at inception | **Immutable** (no upgrade authority) |
| `otcm_governance` | Proposal / vote / execute with 48h mandatory timelock | 3-of-5 multi-sig |
| `otcm_oracle_aggregator` | Empire Ed25519 custody, OFAC/SDN, AML, TWAP, EDGAR data feeds | 5-of-9 multi-sig + 24h timelock |

### Deployment order

```
1. otcm_transfer_hook     ← foundation, no dependencies
2. otcm_oracle_aggregator ← Transfer Hook reads oracle accounts
3. otcm_liquidity_pool    ← AMM deposits fees here
4. otcm_amm              ← depends on Transfer Hook + Oracle + Pool
5. otcm_governance        ← can modify params on all above
```

### Dependencies

```toml
[dependencies]
anchor-lang = "0.30.1"
anchor-spl = "0.30.1"
spl-token-2022 = "3.0"
spl-transfer-hook-interface = "0.7"
```

---

## Performance targets

| Metric | Target |
|--------|--------|
| Full swap compute | ~800,000 CU (57% of Solana 1.4M limit) |
| Compliance-verified TPS | 400–600 |
| Transfer Hook validation latency | <10ms per hook invocation |
| Settlement finality | ~13 seconds (32 confirmations) |
| Transaction cost | ~$0.00025 per ST22 transfer |

---

## Acceptance criteria

- [ ] CPMM AMM engine — constant product (x × y = k) with u128 arithmetic, no floating point
- [ ] Transfer Hook integration — all 42 controls execute on every swap via Token-2022 CPI
- [ ] Global Pool initialization — permanent LP burn, withdrawal function does not exist in contract
- [ ] 5% fee routing: 2.00% issuer, 1.50% staking, 1.06% operations, 0.44% Global Pool (permanent)
- [ ] GROO staking — four tiers (Bronze 1K/10%, Silver 10K/25%, Gold 50K/35%, Platinum 100K/50%)
- [ ] Fee discounts apply to secondary trading only — primary offering fee fixed at 5%
- [ ] 0.44% Global Pool allocation calculated on full pre-discount amount
- [ ] Oracle relay services — Empire Ed25519 (~400ms), OFAC hourly, AML real-time, TWAP per-block
- [ ] Circuit breakers — per-token and global, triggered by volume anomalies or oracle staleness
- [ ] Issuer Gateway backend — ST22 mint creation with Transfer Hook attachment
- [ ] CPI map verified: Token-2022 → Transfer Hook → Oracle; AMM → Token-2022 → Transfer Hook + Pool
- [ ] All programs pass cargo fmt, cargo clippy, cargo test, anchor test
- [ ] Bytecode hashes recorded for audit comparison at G1 deployment

---

## Dependencies

| Relationship | Item | Why |
|-------------|------|-----|
| Blocked by | #1 Whitepaper V8 | Built to V8 specification |
| Blocked by | #3 Beta validation | Architecture from beta findings |
| Blocks | #6 Canary trading (G3) | Can't test what isn't deployed |
| Blocks | #21 Dual security audits (G1) | Auditors audit this code |
| Blocks | #22 Certora verification (G1) | Certora verifies these programs |
| Parallel with | #25 Infrastructure deployment (G1) | Both required for G1 to pass |

---

## Timeline

```
April 7          ← Development starts (12 weeks)
June 30          ← CODE FREEZE — final bytecode to auditors
July 1           ← Day −60: Audits begin (Quantstamp + Halborn + Certora)
August 30        ← Day 1: G1 contract deployment
September 1      ← Day 3: G6 public mainnet
```

---

## Comment

> **@frankyglesias** — April 4, 2026
>
> Not yet started. Five programs specified in V8, architecture decisions finalized, beta codebase exists as starting point. Mainnet launch: September 1, 2026 (G6). Code freeze June 30 gives auditors (#21, #22) the full 60-day window. 12 weeks of development from April 7.
>
> Any slip past June 30 compresses the audit window or pushes September 1.
>
> The critical architectural decision here is the Global Pool immutability. Once `otcm_liquidity_pool` deploys to mainnet and upgrade authority is set to `--final`, there is no undo. The withdrawal function was never written — this is a mathematical impossibility, not a governance parameter. CTO sign-off required before executing the final authority transfer.

---

*OTCM Protocol — Platform Roadmap — Genesis Phase — Item Card*
