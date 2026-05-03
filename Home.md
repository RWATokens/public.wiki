<html><head></head><body><h1>RWA Tokens GitHub Wiki</h1>
<p><strong>Institutional Infrastructure for Tokenized Real-World Assets on Solana</strong></p>
<p>Groovy Company, Inc.</p>
<blockquote>
<p><strong>Brand transition note.</strong> Releases up to and including V8.0.0 (March 2026) shipped under the predecessor brand "OTCM Protocol." The "OTCM Protocol" dba was cancelled May 1, 2026; corporate identity is now Groovy Company, Inc. (Wyoming domicile, Atlanta GA principal office). The platform brand is RWA Tokens. CEDEX, ST22, and GROO remain valid product / instrument names.</p>
</blockquote>
<hr>
<h2>Overview</h2>
<p>RWA Tokens is a nine-layer Solana Mainnet-Beta infrastructure platform for tokenizing real-world assets across three asset-class modules served by a single five-program backbone:</p>

Module | Asset Class | Backing Instrument | Reference Price
-- | -- | -- | --
Module 1 — ST22 Digital Securities | OTC microcap equity | 1:1 issuer Common Class B (Empire custody) | Pyth TWAP
Module 2 — Real Estate Tokens | Commercial real estate | Common Class B in property-holding Nevada corporation (Empire custody) | Independent appraiser NAV (cadence-based)
Module 3 — CORECM Tokens | Mineral and hydrocarbon revenue interests | Royalty assignment units or operator Common B (Empire custody) | SPE-PRMS reserve attestation


<hr>
<h2>Getting Started</h2>
<h3>Prerequisites</h3>
<pre><code>Rust 1.75+  ·  Solana CLI 1.18+  ·  Anchor 0.30+  ·  Node.js 20 LTS
</code></pre>
<h3>Build and Test</h3>
<pre><code class="language-bash">git clone https://github.com/groovy-company/rwa-tokens.git
cd rwa-tokens &amp;&amp; yarn install
anchor build
anchor test
</code></pre>
<h3>SDK</h3>
<pre><code class="language-typescript">import {
  RwaTokensClient,
  isST22,
  isRealEstate,
  isCORECM,
} from '@rwa-tokens/sdk';

const client = new RwaTokensClient({ network: 'devnet' });

// Fetch a mint and route by module
const mint = await client.fetchMint(mintAddress);

if (isST22(mint)) {
  const auth = await client.equity.getCommonBAuth(mintAddress);
  // M1 — auth.disposition: 'Active' | 'PendingRenewal' | 'Expired'
} else if (isRealEstate(mint)) {
  const appraisal = await client.appraisal.getLatest(mintAddress);
  // M2 — appraisal.attestedNav, appraisal.nextReappraisalAt
} else if (isCORECM(mint)) {
  const reserve = await client.reserves.getAttestation(mintAddress);
  // M3 — reserve.reserveVolumeBoe, reserve.quartersSinceAttestation
}

// Verify Transfer Hook is attached and active (module-aware)
const hook = await client.verifyTransferHook(mintAddress);
// hook.controlsActive:   42 baseline + module-conditional checks
// hook.module:           'ST22' | 'RealEstate' | 'CORECM'
// hook.bypassPossible:   false
</code></pre>
<hr>
<p><em>RWA Tokens — Infrastructure for tokenized real-world assets.</em></p>
<p><em>Groovy Company, Inc. · Wyoming · Atlanta GA · May 2026</em></p></body></html>