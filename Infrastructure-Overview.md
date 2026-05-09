<html><head></head><body><h1>RWA Tokens Infrastructure Overview</h1>
<p><strong>Cloud Architecture · Security Posture · Development Pipeline · Module Overlay Services · Operational Maturity</strong></p>
<p>Public infrastructure documentation for institutional evaluators, auditors, prospective issuers, and developers. This page describes the architecture, security practices, and operational environment that support the RWA Tokens platform — without exposing operational details that would aid adversaries.</p>
<blockquote>
<p><strong>Security Note:</strong> This document intentionally omits IP addresses, hostnames, internal network topology, port configurations, and service-to-host mappings. Detailed infrastructure documentation is maintained internally and available to auditors under NDA.</p>
</blockquote>
<hr>
<h2>Table of Contents</h2>
<ol>
<li>Infrastructure Philosophy</li>
<li>Cloud Architecture</li>
<li>Environment Separation</li>
<li>Production Environment</li>
<li>Development Environment</li>
<li>CI/CD Pipeline</li>
<li>Network Security</li>
<li>Data Security</li>
<li>Monitoring and Alerting</li>
<li>Backup and Disaster Recovery</li>
<li>Blockchain Infrastructure</li>
<li><strong>Module Overlay Services</strong></li>
<li>Object Storage</li>
<li>Compliance Posture</li>
<li>Infrastructure Roadmap</li>
<li>References</li>
</ol>
<hr>
<h2>1. Infrastructure Philosophy</h2>
<p>RWA Tokens infrastructure follows three principles, each chosen because the alternatives have specific, demonstrated failure modes.</p>
<p><strong>Environment isolation.</strong> Development and production run on physically separate infrastructure with no shared credentials, no shared databases, and no network connectivity between them. <strong>A compromised dev environment cannot reach production.</strong></p>
<blockquote>
<p><em>Why this matters:</em> the 2023 CircleCI breach [1] compromised tens of thousands of customer secrets specifically because dev-environment credentials were trusted by production systems. Hard isolation is the only robust defense against credential-pivoting attacks. Cost: one extra DigitalOcean account and a deployment workflow that requires explicit promotion. Benefit: a compromise of any developer's laptop, CI runner, or test environment cannot cascade into production.</p>
</blockquote>
<p><strong>Defense in depth.</strong> No single control protects any asset. Every production service is behind multiple independent security layers — network firewall, application authentication, TLS encryption, access logging, and runtime monitoring. <strong>Compromise of any single layer does not grant access.</strong></p>
<blockquote>
<p><em>Why this matters:</em> defense in depth is the structural application of NIST CSF principles [2] — when any single layer fails (zero-day in a web framework, misconfigured firewall rule, social-engineered SSH key), the next layer still rejects the attack. The 2017 Equifax breach [3] occurred because a single failed control (unpatched Struts) had no compensating layer; a defense-in-depth architecture would have caught the attack at network egress monitoring or anomaly detection.</p>
</blockquote>
<p><strong>Minimal attack surface.</strong> Only the services required for production operation are exposed to the public internet. Internal services communicate over private networks. <strong>Administrative access requires key-based authentication</strong> — password authentication is disabled everywhere.</p>
<blockquote>
<p><em>Why this matters:</em> OWASP A05:2021 (Security Misconfiguration) [4] is consistently among the most common vulnerability categories. Every exposed port is an attack surface. Restricting public exposure to HTTPS 443 (and SSH from a small allowlist) means that the universe of attacks the platform must defend against is bounded by what those two protocols allow.</p>
</blockquote>
<hr>
<h2>2. Cloud Architecture</h2>
<h3>Provider</h3>

Attribute | Detail
-- | --
Primary provider | DigitalOcean
Compute | DigitalOcean Droplets (dedicated CPU available)
Object storage | DigitalOcean Spaces (S3-compatible)
Regions | US East and US West (multi-region)
Blockchain RPC | Helius (dedicated cluster) + Triton (failover) — not self-hosted
MEV protection | Jito Block Engine — not self-hosted
DNS and CDN | Cloudflare (DDoS protection, CDN caching, SSL termination)
Monitoring | Datadog (metrics, logs, APM) + PagerDuty (alerting)
Secrets | Encrypted environment configuration — not stored in source control


<hr>
<h2>Related Documentation</h2>
<ul>
<li><a href="https://claude.ai/chat/Security-Model">Security Model</a> — Threat model, key management, formal verification</li>
<li><a href="https://claude.ai/chat/Network-Configuration">Network Configuration</a> — Program IDs, RPC endpoints, PDA registry, module overlay endpoints</li>
<li><a href="https://claude.ai/chat/Incident-Response-Playbook">Incident Response Playbook</a> — P0–P3 runbooks, communication protocol, module-specific runbooks</li>
<li><a href="https://claude.ai/chat/Priority-Governance">Priority Governance</a> — Multi-sig architecture, upgrade authority, module-specific governance constraints</li>
<li><a href="https://claude.ai/chat/Compliance-Integration-Guide">Compliance Integration Guide</a> — 42 controls with three-module compliance overlays</li>
<li><a href="https://claude.ai/chat/AI-IDOS-Module">AI IDOS Module</a> — Layer 9 commercial intelligence engine</li>
</ul>
<hr>
<p><em>RWA Tokens Infrastructure Overview · Groovy Company, Inc. · CIK 1499275 · Wyoming · Confidential</em></p></body></html># RWA Tokens Infrastructure Overview

**Cloud Architecture · Security Posture · Development Pipeline · Module Overlay Services · Operational Maturity**

Public infrastructure documentation for institutional evaluators, auditors, prospective issuers, and developers. This page describes the architecture, security practices, and operational environment that support the RWA Tokens platform — without exposing operational details that would aid adversaries.

> **Security Note:** This document intentionally omits IP addresses, hostnames, internal network topology, port configurations, and service-to-host mappings. Detailed infrastructure documentation is maintained internally and available to auditors under NDA.

---

## Table of Contents

1. Infrastructure Philosophy
2. Cloud Architecture
3. Environment Separation
4. Production Environment
5. Development Environment
6. CI/CD Pipeline
7. Network Security
8. Data Security
9. Monitoring and Alerting
10. Backup and Disaster Recovery
11. Blockchain Infrastructure
12. **Module Overlay Services**
13. Object Storage
14. Compliance Posture
15. Infrastructure Roadmap
16. References

---

## 1. Infrastructure Philosophy

RWA Tokens infrastructure follows three principles, each chosen because the alternatives have specific, demonstrated failure modes.

**Environment isolation.** Development and production run on physically separate infrastructure with no shared credentials, no shared databases, and no network connectivity between them. **A compromised dev environment cannot reach production.**

> *Why this matters:* the 2023 CircleCI breach [1] compromised tens of thousands of customer secrets specifically because dev-environment credentials were trusted by production systems. Hard isolation is the only robust defense against credential-pivoting attacks. Cost: one extra DigitalOcean account and a deployment workflow that requires explicit promotion. Benefit: a compromise of any developer's laptop, CI runner, or test environment cannot cascade into production.

**Defense in depth.** No single control protects any asset. Every production service is behind multiple independent security layers — network firewall, application authentication, TLS encryption, access logging, and runtime monitoring. **Compromise of any single layer does not grant access.**

> *Why this matters:* defense in depth is the structural application of NIST CSF principles [2] — when any single layer fails (zero-day in a web framework, misconfigured firewall rule, social-engineered SSH key), the next layer still rejects the attack. The 2017 Equifax breach [3] occurred because a single failed control (unpatched Struts) had no compensating layer; a defense-in-depth architecture would have caught the attack at network egress monitoring or anomaly detection.

**Minimal attack surface.** Only the services required for production operation are exposed to the public internet. Internal services communicate over private networks. **Administrative access requires key-based authentication** — password authentication is disabled everywhere.

> *Why this matters:* OWASP A05:2021 (Security Misconfiguration) [4] is consistently among the most common vulnerability categories. Every exposed port is an attack surface. Restricting public exposure to HTTPS 443 (and SSH from a small allowlist) means that the universe of attacks the platform must defend against is bounded by what those two protocols allow.

---

## 2. Cloud Architecture

### Provider

| Attribute | Detail |
|---|---|
| **Primary provider** | DigitalOcean |
| **Compute** | DigitalOcean Droplets (dedicated CPU available) |
| **Object storage** | DigitalOcean Spaces (S3-compatible) |
| **Regions** | US East and US West (multi-region) |
| **Blockchain RPC** | Helius (dedicated cluster) + Triton (failover) — not self-hosted |
| **MEV protection** | Jito Block Engine — not self-hosted |
| **DNS and CDN** | Cloudflare (DDoS protection, CDN caching, SSL termination) |
| **Monitoring** | Datadog (metrics, logs, APM) + PagerDuty (alerting) |
| **Secrets** | Encrypted environment configuration — not stored in source control |

### Architecture Diagram

```
                            INTERNET
                               │
                        ┌──────▼──────┐
                        │  Cloudflare │  DDoS protection · WAF · SSL
                        │  CDN + WAF  │  Rate limiting · Bot mitigation
                        └──────┬──────┘
                               │
                ┌──────────────┼──────────────┐
                │              │              │
          ┌─────▼─────┐  ┌─────▼─────┐  ┌─────▼──────┐
          │  Frontend │  │   CEDEX   │  │ RWA Tokens │
          │  (Web App)│  │    API    │  │   Portal   │
          └─────┬─────┘  └─────┬─────┘  └─────┬──────┘
                │              │              │
          ┌─────▼──────────────▼──────────────▼──────┐
          │              PRIVATE NETWORK              │
          │                                           │
          │  ┌──────────┐         ┌────────────────┐  │
          │  │ Backend  │         │  Oracle Relays │  │
          │  │ Services │         │  (custody/OFAC │  │
          │  └──────────┘         │   /AML/TWAP/   │  │
          │  ┌──────────┐         │   EDGAR/...)   │  │
          │  │ Database │         └────────────────┘  │
          │  │  Layer   │                             │
          │  └──────────┘    ┌─────────────────────┐  │
          │                  │ Module Overlay Svcs │  │
          │  ┌──────────┐    │  M1: otc-tier/idos/ │  │
          │  │ AI/IDOS  │    │       reporting     │  │
          │  │  Module  │    │  M2: firpta/nrs/    │  │
          │  └──────────┘    │       title-bridge  │  │
          │                  │  M3: cfius/usgs/    │  │
          │                  │       msha/ear      │  │
          │                  └─────────────────────┘  │
          └────────────────────┬─────────────────────┘
                               │  (outbound HTTPS only)
            ┌──────────────────┼──────────────────┐
            │                  │                  │
      ┌─────▼─────┐    ┌──────▼──────┐    ┌──────▼──────┐
      │  Helius   │    │   Pyth /    │    │   Empire    │
      │   RPC     │    │   Switch-   │    │   Stock     │
      │ (Solana)  │    │   board     │    │  Transfer   │
      └───────────┘    └─────────────┘    └─────────────┘
              EXTERNAL SERVICES (not self-hosted)

      ┌───────────────────────────────────────────────┐
      │ External APIs consumed by overlay services    │
      │  (outbound only, authenticated TLS)           │
      │                                               │
      │  M1: SEC EDGAR · OTC Markets Group            │
      │  M2: County recorders · Nevada SOS · FinCEN   │
      │      BOI · Title insurance APIs               │
      │  M3: USGS · MSHA · BIS (EAR/ITAR) · CFIUS     │
      │      UBO graph providers                      │
      └───────────────────────────────────────────────┘
```

> **Why a single primary provider with multi-region rather than multi-cloud.** Multi-cloud sounds robust but in practice doubles operational complexity, doubles the surface area of credential management, and requires every monitoring/alerting/IaC tool to be configured twice. DigitalOcean's US East + US West regions are independent failure domains for everything below the DigitalOcean control plane — the only shared failure mode is "DigitalOcean Inc. as a corporate entity," which is mitigated by GitLab backups stored separately and the on-chain state being permanently replicated across the Solana validator set. This architecture is documented as standard practice in the AWS Well-Architected Framework reliability pillar [5].

---

## 3. Environment Separation

| Property | Production | Development |
|---|---|---|
| **Purpose** | Live CEDEX trading, oracle relays, investor-facing services | Feature development, testing, staging |
| **Isolation** | Physically separate infrastructure | No access to production data or credentials |
| **Shared resources** | None | None |
| **Credential overlap** | Zero — no shared keys, tokens, or API credentials | Zero |
| **Network connectivity** | Not connected to dev | Not connected to prod |
| **Deployment** | Manual promotion with approval gates | CI/CD automated |
| **Access** | Restricted to authorized operations personnel | Available to engineering team |
| **Data** | Real investor/issuer data (encrypted) | Synthetic/test data only |

---

## 4. Production Environment

### Compute

| Service Category | Instances | Specifications | Purpose |
|---|---|---|---|
| **Frontend** | 1 | Lightweight | rwatokens.net and cedex.market web applications |
| **Backend API** | 1 | Standard | CEDEX REST API, WebSocket, order management |
| **Oracle relays** | Colocated with backend | Standard | Custody, OFAC, AML, TWAP, EDGAR relay services |
| **Module overlay services** | Colocated with backend | Standard | M1/M2/M3 compliance overlay services (§12) |

> **Why so few instances at launch.** A pre-launch platform should not over-provision. The Q3 2026 launch target [6] requires capacity to handle initial CEDEX trading load, not theoretical mainnet peak. The Kubernetes migration in Q4 2026–Q1 2027 (§15) is the explicit horizontal-scaling pathway. Pre-launch infrastructure cost discipline is what allows the platform to fund three independent security audit engagements (Quantstamp, Halborn, OtterSec) without compromising audit depth.

### Production Hardening

| Control | Implementation |
|---|---|
| **SSH access** | Key-based only — password authentication disabled (`PasswordAuthentication no` in `sshd_config`) |
| **Root login** | Disabled — sudo via named user accounts (`PermitRootLogin no`) |
| **Firewall** | DigitalOcean Cloud Firewall — default deny inbound, explicit allow per service port |
| **Exposed ports** | Minimum required (HTTPS 443). All other ports firewalled. |
| **OS updates** | Automated security patches (`unattended-upgrades` on Ubuntu LTS) |
| **TLS** | TLS 1.2+ enforced on all public endpoints. HSTS enabled. |
| **DDoS protection** | Cloudflare proxy — production IPs not publicly exposed |
| **Rate limiting** | Application-level (CEDEX API tiers) + Cloudflare WAF rules |
| **Logging** | All access logs shipped to Datadog. Retention: 30 days hot, 1 year cold. |
| **Intrusion detection** | Automated alerting on SSH login, sudo usage, and failed auth attempts |

### Uptime Target

| Service | Target | Monitoring |
|---|---|---|
| CEDEX API | 99.9% | Datadog synthetic checks + uptime monitoring |
| Oracle relays | 99.95% (custody relay critical) | Datadog custom metrics + PagerDuty escalation |
| Frontend | 99.9% | Cloudflare analytics + Datadog |
| Module overlay services | 99.9% | Datadog + PagerDuty per-service alerts |

> **Why custody relay gets 99.95% specifically.** The custody relay is the only oracle whose staleness causes the runtime to **REJECT ALL TRANSFERS** (CV-02 hard fail-safe). 99.9% uptime is ~8.76 hours/year of allowed downtime; 99.95% is ~4.38 hours. Every minute of custody relay downtime is a minute of complete trading halt across every ST22 token. The extra reliability target is achieved through a colocation-with-backend deployment (eliminates one network hop), pre-emptive instance restart on memory pressure, and the failover relay's hot-standby configuration (§11).

---

## 5. Development Environment

### Services

| Service | Purpose |
|---|---|
| **GitLab (self-hosted)** | Source control, issue tracking, CI/CD pipelines, code review |
| **Development backends** | CEDEX API dev, oracle relay dev, integration testing |
| **Design and project management** | Penpot (open-source design), Plane (project tracking) |
| **AI / IDOS development** | EDGAR NLP pipeline, IDOS model training, wallet profiling |
| **IPFS node** | Decentralized content storage for on-chain metadata references |
| **Module overlay dev services** | M1/M2/M3 compliance overlay service development and testing |

### Development Specifications

| Resource | Allocation |
|---|---|
| **Total compute** | 6 development droplets across US East and US West |
| **Total RAM** | 45 GB aggregate development capacity |
| **Total disk** | 465 GB aggregate development storage |
| **Largest instance** | 16 GB RAM / 80 GB disk (AI module training + project management backends) |

### Development Tools

| Tool | Purpose | Hosting |
|---|---|---|
| **GitLab CE** | Source control, CI/CD, container registry | Self-hosted (dedicated droplet) |
| **Penpot** | Open-source design tool (UI/UX) | Self-hosted |
| **Plane** | Open-source project management | Self-hosted |
| **IPFS** | Decentralized storage for metadata | Self-hosted node |
| **Docker** | Containerization for all services | On each droplet |

> **Why self-hosted GitLab rather than GitHub/GitLab.com.** Self-hosting source control means: (a) the platform's security-critical Rust source for `rwa_transfer_hook` and the Certora invariant proofs are not stored on a third-party SaaS that could be subpoenaed, account-banned, or breached; (b) audit firms reviewing source can connect via VPN to a controlled environment rather than depending on third-party access controls; (c) the CI runners that produce signed build artifacts run on infrastructure controlled by the platform rather than shared CI runners that have historically been a source of supply-chain attacks (e.g., CircleCI 2023 [1]). The cost is one dedicated droplet plus the operational overhead of GitLab CE updates — well-bounded and well-understood.

---

## 6. CI/CD Pipeline

### Pipeline Architecture

```
DEVELOPER
    │
    ├─ git push → GitLab (self-hosted)
    │
    ├─ GitLab CI triggers:
    │    ├─ Lint (cargo fmt + clippy + prettier + eslint)
    │    ├─ Unit tests (cargo test --workspace)
    │    ├─ Integration tests (anchor test)
    │    ├─ Cross-module equivalence test (M1=M2=M3 on-chain logic)
    │    ├─ Security scan (cargo audit + npm audit)
    │    ├─ Terminology linter (no banned strings: OTCM, otcm.io, etc.)
    │    └─ Build artifacts (anchor build + docker build)
    │
    ├─ Merge to develop → auto-deploy to dev environment
    │
    ├─ Merge to main → requires:
    │    ├─ 2 code review approvals
    │    ├─ All CI gates pass
    │    ├─ No critical/high security findings
    │    ├─ Cross-module equivalence test green
    │    └─ Chairman & CTO sign-off (for smart contract changes)
    │
    └─ Production deployment → manual promotion with checklist
```

### CI/CD Security

| Control | Implementation |
|---|---|
| **Secrets in CI** | GitLab CI/CD variables — masked and protected. Never in source code. |
| **Container scanning** | Automated vulnerability scanning on Docker images |
| **Dependency audit** | `cargo audit` (Rust) + `npm audit` (Node.js) on every pipeline run |
| **Branch protection** | `main` and `develop` branches protected — no force push, no direct commit |
| **Artifact signing** | Build artifacts include SHA-256 hash for reproducibility verification |
| **Cross-module equivalence gate** | CI test asserts identical 42-control set executes across M1/M2/M3 fixtures [7] |

> **Why the cross-module equivalence test is a CI gate, not a runtime check.** If cross-module equivalence is enforced only at runtime, a regression introduced in a PR could ship to production and only manifest when the first M2 or M3 transfer occurs — by which time the code is deployed and a smart-contract upgrade is required to fix it (5-of-9 multi-sig + audit attestation + 48h timelock). Catching the regression in CI means it never merges. The cost is ~30 seconds of CI time; the cost of a runtime regression is days of timelock plus lost issuer trust [7].

---

## 7. Network Security

### Defense Layers

```
LAYER 1: Cloudflare (edge)
  ├─ DDoS mitigation (L3/L4/L7)
  ├─ Web Application Firewall (WAF)
  ├─ Bot management
  ├─ Rate limiting
  ├─ SSL/TLS termination
  └─ Origin IP masking — production IPs not publicly resolvable

LAYER 2: DigitalOcean Cloud Firewall
  ├─ Default deny inbound
  ├─ Explicit allow rules per service
  ├─ SSH restricted to authorized IPs
  └─ Inter-droplet communication via private network only

LAYER 3: Application layer
  ├─ Wallet signature authentication (CEDEX API)
  ├─ Empire Stock Transfer verification gate
  ├─ API rate limiting per tier
  └─ Request validation and input sanitization

LAYER 4: Runtime monitoring
  ├─ Datadog APM (application performance)
  ├─ Anomaly detection on all endpoints
  ├─ Failed authentication alerting
  └─ PagerDuty escalation (P0–P3)
```

> **Why four layers and not three.** OWASP ASVS Level 2 [8] specifies layered controls covering edge, network, application, and observability domains. Removing any one layer creates a single-point-of-failure for one attack class: removing edge (L1) exposes origin IPs to L3/L4 DDoS; removing network (L2) means inter-service traffic is not isolated; removing application (L3) means request validation is the WAF's job (which is a generic component, not a domain-aware one); removing monitoring (L4) means an active attacker could persist undetected. Four layers is the minimum that satisfies institutional security review across all four domains.

### Network Isolation

| Network Segment | Visibility | Communication |
|---|---|---|
| **Public-facing** (frontend, API) | Internet via Cloudflare | Inbound HTTPS only |
| **Private services** (backend, oracles, DB, module overlays) | Private network only | Not internet-accessible |
| **Development** | Separate infrastructure entirely | No production connectivity |
| **External APIs (M1)** | Outbound only | SEC EDGAR, OTC Markets — public APIs over TLS |
| **External APIs (M2)** | Outbound only | County recorders, Nevada SOS, FinCEN BOI, title insurance APIs over TLS |
| **External APIs (M3)** | Outbound only | USGS, MSHA, BIS, CFIUS UBO graph providers over TLS |
| **External APIs (compliance)** | Outbound only | Empire, Chainalysis KYT, TRM Labs, Helius, Triton, Jito over TLS |

> **Why all module overlay external API traffic is outbound only.** Inbound traffic requires the platform to expose a service for callbacks/webhooks, which is an attack surface. Outbound polling requires only outbound TLS with certificate validation — a strictly smaller surface. The cost is increased latency for some signals (e.g., USGS classification updates polled every 6 hours instead of webhook-pushed within seconds), but the relevant module overlay signals are not latency-critical at minute granularity. The CFIUS pre-screen, FIRPTA queue, and similar Module 2 / Module 3 services are designed around outbound polling cadences documented in Network Configuration §8.

---

## 8. Data Security

### Encryption

| Data State | Encryption | Standard |
|---|---|---|
| **In transit** | TLS 1.2+ on all connections | HTTPS enforced, HSTS headers |
| **At rest (disk)** | DigitalOcean volume encryption | AES-256 |
| **At rest (database)** | Application-level encryption for PII | AES-256 |
| **At rest (object storage)** | DigitalOcean Spaces server-side encryption | AES-256 |
| **Backups** | Encrypted snapshots | DigitalOcean managed |

### Sensitive Data Handling

| Data Category | Storage | Access | Retention |
|---|---|---|---|
| **Investor PII** | Empire Stock Transfer (not RWA Tokens) | Empire only | Per BSA — 5 years [9] |
| **KYC/KYB documents** | Empire Stock Transfer | Empire only | Per BSA — 5 years [9] |
| **Transaction records** | On-chain (immutable) + compliance DB | Authorized compliance personnel | Per Securities Act §17A — 7 years [10] |
| **Oracle attestations** | On-chain (immutable) | Public (Solana ledger) | Permanent |
| **API credentials** | Encrypted environment variables | Operations team only | Rotated per schedule |
| **Multi-sig keys** | Ledger Enterprise HSM (not on servers) | Key holders only | Rotated annually |
| **CFIUS UBO graph (M3)** | Empire Stock Transfer (qualified custodian) | Empire + Legal Counsel only | Per CFIUS retention guidance [11] |

> **Why Empire holds investor PII and not RWA Tokens.** Empire Stock Transfer is registered with the SEC under Section 17A of the Exchange Act of 1934 [10]. As a registered transfer agent, Empire has the regulatory infrastructure, examination posture, and recordkeeping obligations to lawfully hold investor PII. RWA Tokens is not a registered transfer agent — and the V11 no-action letter Position II [12] specifically requests confirmation that Empire's qualified-custodian role is the platform's compliance-bearing entity. Storing PII at RWA Tokens infrastructure would (a) duplicate liability without adding compliance value, (b) require RWA Tokens to obtain its own §17A registration (a 12–18 month process with no clear benefit), and (c) create a redundant attack surface. The clean separation is the regulatory architecture.

### Access Control

| Resource | Authentication | Authorization |
|---|---|---|
| **Server SSH** | Ed25519 key-based only | Named user accounts, sudo logging |
| **GitLab** | SSO + 2FA enforced | Role-based (developer, maintainer, admin) |
| **CEDEX API (public)** | Wallet signature | Empire-verified investors only |
| **CEDEX API (admin)** | Key-based + IP whitelist | Operations team only |
| **Datadog / PagerDuty** | SSO + 2FA | Role-based |
| **DigitalOcean console** | SSO + 2FA + hardware FIDO2 | Chairman & CTO + Operations team only |

---

## 9. Monitoring and Alerting

### Monitoring Stack

| Tool | Purpose | Coverage |
|---|---|---|
| **Datadog** | Infrastructure metrics, application logs, APM traces | All production services |
| **PagerDuty** | Alert routing and on-call management | P0–P3 escalation policies |
| **Cloudflare Analytics** | Edge traffic, DDoS events, WAF blocks | All public endpoints |
| **DigitalOcean Monitoring** | Droplet CPU, memory, disk, network | All droplets |
| **Custom health endpoints** | Per-service health checks | Oracle relays, CEDEX API, module overlays |

### Key Dashboards

| Dashboard | Metrics |
|---|---|
| **CEDEX Trading** | Order volume, fill rate, latency (p50/p95/p99), error rate |
| **Oracle Health** | Custody freshness (slot age), OFAC staleness, AML cache hit rate |
| **Transfer Hook** | Control pass/fail distribution, error code frequency, latency |
| **Module Overlays** | Per-service health (M1 OTC tier feed, IDOS pipeline, M1 reporting; M2 FIRPTA queue, NRS conversion, title bridge; M3 CFIUS pre-screen, USGS classifier, MSHA monitor, EAR pre-screen) |
| **Infrastructure** | CPU, memory, disk, network per droplet. RPC latency. |
| **Security** | Failed SSH attempts, failed API auth, WAF blocks, rate limit triggers |

### Alert Thresholds

| Alert | Condition | Severity | Response |
|---|---|---|---|
| Custody oracle stale | Slot age > 5 | P0 | Immediate — all transfers halt |
| CEDEX API 5xx > 10% | 5-minute window | P1 | 1-hour response |
| RPC failover triggered | Primary Helius unreachable | P2 | 4-hour response |
| Module overlay service down (M2 FIRPTA / M3 CFIUS) | Health check fail >5 min | P1 | 1-hour response — affects new issuer onboarding |
| Module overlay service down (M1 OTC tier) | Health check fail >15 min | P2 | 4-hour response — affects IDOS scoring, not compliance |
| Disk usage > 85% | Any production droplet | P3 | 24-hour response |
| Failed SSH login | Any production server | P2 | 4-hour review |

> **Why M2 FIRPTA and M3 CFIUS overlay outages are P1, but M1 OTC tier feed is P2.** FIRPTA and CFIUS pre-screen are pre-flight gates for new issuer onboarding — without them, M2 real-estate or M3 critical-minerals tokenizations cannot proceed (Issuer Onboarding Guide §6, §7). Their downtime directly blocks platform revenue. The M1 OTC tier feed is an input to IDOS scoring (a commercial-intelligence overlay) — its downtime degrades outreach prioritization but does not block any compliance enforcement, because the 42 controls run independently regardless of IDOS state. The severity distinction reflects business impact, not engineering ownership.

---

## 10. Backup and Disaster Recovery

### Backup Strategy

| Asset | Method | Frequency | Retention | Tested |
|---|---|---|---|---|
| **Production droplets** | DigitalOcean snapshots | Weekly | 4 weeks | Quarterly restore test |
| **Databases** | Automated managed backups | Daily | 30 days | Monthly restore test |
| **GitLab** | Full backup (repos + CI config + issues) | Daily | 30 days | Monthly restore test |
| **Object storage** | DigitalOcean Spaces versioning | Continuous | 90 days | Quarterly |
| **On-chain state** | Solana ledger (immutable) | N/A — permanent | Permanent | N/A |
| **Configuration** | Infrastructure-as-code in GitLab | Every change | Git history | Every deployment |

### Disaster Recovery Targets

| Metric | Target | Notes |
|---|---|---|
| **RPO (Recovery Point Objective)** | 24 hours (worst case) | Most data is on-chain (permanent). Off-chain data: daily backup. |
| **RTO (Recovery Time Objective)** | 4 hours | New droplet from snapshot + restore config + verify services |
| **On-chain data** | Zero data loss — permanent | Solana ledger is the authoritative record |

### Recovery Procedures

| Scenario | Procedure | RTO |
|---|---|---|
| Single droplet failure | Restore from latest snapshot to new droplet | 1–2 hours |
| Database corruption | Restore from managed backup + replay from on-chain state | 2–4 hours |
| Region failure (US East) | Redeploy to alternate region (US West) from snapshots + IaC | 4–8 hours |
| Complete provider failure | Redeploy to alternate provider from GitLab backups + IaC | 8–24 hours |
| On-chain programs | Programs are deployed on Solana — independent of platform infrastructure | 0 (already available) |
| Module overlay service failure | Redeploy from container image + reconfigure external API credentials | 1–2 hours |

> **Why on-chain RTO is zero.** This is the single most important architectural property of the platform. The 42 controls do not run on RWA Tokens infrastructure — they run on Solana validators globally distributed across the validator set. Even total destruction of every RWA Tokens droplet, every backup, and every credential would leave the deployed programs (`rwa_transfer_hook`, `rwa_amm`, `rwa_liquidity_pool`, etc.) running unchanged. Investors could continue trading their ST22 holdings via any Solana wallet using direct CPI calls. This is the structural realization of the V11 Position I claim that compliance is enforced by Solana validators, not by Groovy Company's application logic [12].

---

## 11. Blockchain Infrastructure

### Solana Connectivity

| Component | Provider | Self-Hosted? | Purpose |
|---|---|---|---|
| **Primary RPC** | Helius (dedicated cluster) | No — managed | All Solana reads, transaction submission |
| **Failover RPC** | Triton | No — managed | Automatic failover on Helius outage |
| **WebSocket** | Helius enhanced | No — managed | Real-time slot/block subscriptions |
| **MEV protection** | Jito Block Engine | No — managed | Private transaction submission |

### Why RPC Is Not Self-Hosted

Running a Solana full node requires 512 GB RAM, 2 TB NVMe, and enterprise-grade networking — a $2,000+/month dedicated server [13]. Operating a redundant cluster doubles that to $4,000+/month plus the dedicated SRE headcount to operate ledger replay, snapshot management, and validator-level monitoring. **Helius and Triton both operate fleets of full nodes with operational SLAs and dedicated support — engaging them is strictly better economics than self-hosting at the platform's current scale.**

The decision to self-host would only become correct at the scale where (a) RPC fees exceed ~$10K/month, (b) latency to managed providers becomes a competitive disadvantage, or (c) regulatory requirements force on-premise validators. None of these conditions apply at the Q3 2026 launch [6]. The infrastructure roadmap (§15) revisits this decision at the 2027–2028 maturity phase.

> *Why this is documented explicitly:* institutional evaluators routinely ask "why don't you self-host RPC?" The answer is a calibrated build-vs-buy decision based on current scale, not an architectural limitation. Documenting the decision criteria proactively avoids the impression of operational immaturity.

---

## 12. Module Overlay Services

The three-module architecture introduces module-specific compliance overlay services that run alongside the core oracle relays. **These services are off-chain pre-flight gates — they do not participate in the on-chain 42-control runtime, which remains identical across all three modules per cross-module equivalence (Priority Governance §12.1).**

### Module 1 (Equities) Overlay Services

| Service | Internal Endpoint | Purpose | Severity |
|---|---|---|---|
| OTC tier feed | `m1-otc-tier:3010` | OTC Markets Group tier classifier (OTCQB/OTCID/Pink/Grey/Expert) | P2 |
| IDOS pipeline | `m1-idos:3011` | Layer 9 EDGAR NLP + composite IDOS scoring | P2 |
| Reporting issuer flag | `m1-reporting:3012` | HP-25 input — bifurcates Reg S §903(b)(2) vs §903(b)(3) holding period | P1 |

### Module 2 (Real Estate) Overlay Services

| Service | Internal Endpoint | Purpose | Severity |
|---|---|---|---|
| FIRPTA queue | `m2-firpta-queue:3013` | IRC §897/§1445 withholding pre-flight gate [14] | P1 |
| NRS 92A.105 conversion engine | `m2-nrs-conversion:3014` | LLC-to-corporation conversion validator [15] | P2 |
| Title insurance bridge | `m2-title-bridge:3015` | Lis pendens + title-defect monitor → PC-38 binary trigger | P1 |

### Module 3 (CORECM) Overlay Services

| Service | Internal Endpoint | Purpose | Severity |
|---|---|---|---|
| CFIUS pre-screen | `m3-cfius-prescreen:3016` | Foreign-government-backing UBO graph at 5% threshold per 31 CFR Part 800 [16] | P1 |
| USGS classifier | `m3-usgs-classify:3017` | Critical minerals classification per 87 Fed. Reg. 10381 [17] | P2 |
| MSHA POV monitor | `m3-msha-monitor:3018` | Pattern of Violations data per 30 CFR Part 104 [18] | P2 |
| EAR/ITAR pre-screen | `m3-ear-prescreen:3019` | Export control classification per BIS guidance [19] | P1 |

### Architectural Properties

All module overlay services share the following design constraints:

| Property | Implementation |
|---|---|
| **Deployment** | Colocated with backend on production droplets |
| **External traffic** | Outbound HTTPS only (no inbound webhooks) |
| **Authentication** | Per-service API credentials in encrypted environment variables |
| **Logging** | All requests logged to Datadog with PII redaction |
| **Health checks** | Per-service `/health` endpoint polled by Datadog every 60s |
| **On-chain dependency** | None — overlays do not write to on-chain state directly |
| **Cross-module independence** | A failure in any M2 or M3 service does not affect M1 transfers |

> **Why module overlays are off-chain rather than on-chain.** This is the single architectural decision that preserves the V11 Position I argument [12]. If FIRPTA logic, NRS conversion validation, or CFIUS UBO graph traversal ran on-chain, the 42-control set would have to differ across modules — defeating cross-module equivalence and inviting the SEC argument that the platform's compliance is policy-based per asset class rather than structural across the platform. By keeping module-specific behavior in off-chain pre-flight services that decide whether to *submit* a transaction (but never override the 42-control runtime once submitted), the on-chain runtime remains module-agnostic. Overlay failures cause transactions to never reach the chain; they do not weaken on-chain enforcement.

> **Why M2 FIRPTA queue is colocated with backend rather than separate microservice.** Lower latency (~5ms vs ~50ms for cross-droplet calls) on every issuer onboarding flow, lower operational complexity (no inter-service auth required), and shared monitoring/alerting. The trade-off is that FIRPTA queue cannot be horizontally scaled independently — but FIRPTA processing volume is bounded by the rate of new M2 issuer onboardings (a small number per week, not per second), so independent scaling is not yet required. The Q4 2026–Q1 2027 Kubernetes migration (§15) provides the pathway when needed.

---

## 13. Object Storage

DigitalOcean Spaces provides S3-compatible object storage for:

| Asset Type | Storage Pattern |
|---|---|
| Static frontend assets (CSS, images, fonts) | CDN-fronted via Cloudflare |
| AI Module training data snapshots | Encrypted at rest, access-restricted |
| Backup snapshots | Versioned, 90-day retention |
| Public regulatory documents | CDN-fronted, immutable references |

**No investor PII is stored in object storage.** All investor data is maintained exclusively by Empire Stock Transfer (§8). Investor data flow does not pass through DigitalOcean Spaces — Empire's API responses are processed in memory by the relevant oracle relay or module overlay service and discarded after the transaction is signed.

---

## 14. Compliance Posture

### Infrastructure Compliance

| Requirement | Implementation |
|---|---|
| **Data encryption at rest** | AES-256 on all volumes and object storage |
| **Data encryption in transit** | TLS 1.2+ enforced on all connections |
| **Access logging** | All SSH, API, and admin actions logged to Datadog (30-day hot, 1-year cold) |
| **Secrets management** | Encrypted environment variables — not in source control, not on disk in plaintext |
| **Patch management** | Automated security updates (`unattended-upgrades`) |
| **Backup verification** | Monthly restore tests with documented results |
| **Incident response** | Documented runbooks (Incident Response Playbook) with quarterly tabletop exercises |
| **Change management** | All infrastructure changes tracked in GitLab with approval workflows |
| **SOC 2 alignment** | Controls aligned with SOC 2 Type II trust service criteria [20] (audit pending Q3 2026) |
| **NIST CSF alignment** | Identify-Protect-Detect-Respond-Recover function coverage [2] |

### Three-Module External API Posture

All module-specific external API integrations follow the same outbound-only TLS pattern:

| Module | External APIs | Direction |
|---|---|---|
| **M1** | SEC EDGAR, OTC Markets Group | Outbound only |
| **M2** | County recorders, Nevada SOS, FinCEN BOI, title insurance APIs | Outbound only |
| **M3** | USGS, MSHA, BIS (EAR/ITAR), CFIUS UBO graph providers | Outbound only |

**No external API has inbound webhook access to platform infrastructure.** Module overlay services poll external APIs at documented cadences (Network Configuration §8) and produce structured outputs consumed by issuer onboarding workflows.

### Separation of Duties

| Function | Personnel | Overlap |
|---|---|---|
| **Smart contract deployment** | Chairman & CTO + multi-sig holders | No overlap with operations |
| **Infrastructure operations** | Operations team + Chairman & CTO | No overlap with compliance |
| **Investor data (KYC/KYB)** | Empire Stock Transfer exclusively | RWA Tokens has no access |
| **Compliance decisions** | Legal Counsel | Independent of engineering |
| **Key management** | Designated multi-sig holders (Ledger Enterprise) | Geographically distributed across ≥5 jurisdictions, no key overlap |
| **Module overlay operations** | Operations team (M1/M2/M3 unified ops) | Engineering writes; ops runs |

> **Why SOC 2 Type II is in the roadmap rather than already complete.** SOC 2 Type II is a six-to-twelve-month observation-window audit conducted by an AICPA-licensed firm [20]. The platform's first eligible window opens at the Q3 2026 mainnet launch (§15) — running a Type II audit on pre-launch infrastructure produces a report covering a system that does not yet have production traffic, which has limited institutional value. The right sequencing is launch → operate steady-state for ~6 months → SOC 2 Type II audit covering that production window. This timing is also referenced in the V11 no-action letter as the institutional readiness signal for the platform's compliance maturity [12].

---

## 15. Infrastructure Roadmap

### Q3 2026 (Mainnet Launch)

| Initiative | Status | Purpose |
|---|---|---|
| Production hardening review | In progress | Pre-launch security audit of all production infrastructure |
| Load testing at 600 TPS | Planned | Verify production capacity under mainnet trading load |
| Disaster recovery drill | Planned | Full region-failover test before launch |
| SOC 2 Type II audit (window start) | Planned | Institutional compliance — observation window begins at launch |
| Module overlay services production rollout | In progress | M1/M2/M3 overlay services ready for first issuer onboardings per module |

### Q4 2026 – Q1 2027

| Initiative | Purpose |
|---|---|
| **Kubernetes migration** | Container orchestration for auto-scaling, rolling deployments, self-healing |
| **Multi-region production** | Active-active deployment across US East + US West for latency and redundancy |
| **Dedicated database cluster** | Managed PostgreSQL with read replicas and automated failover |
| **Infrastructure-as-Code** | Full Terraform/Pulumi coverage for reproducible deployments |
| **WAF rule hardening** | Custom Cloudflare WAF rules tuned to CEDEX API traffic patterns |
| **Module overlay horizontal scaling** | Independent scaling of M2 FIRPTA queue and M3 CFIUS pre-screen as issuer volume grows |

### 2027+

| Initiative | Purpose |
|---|---|
| **CDN edge compute** | Cloudflare Workers for pre-flight compliance caching at the edge |
| **HSM-backed API signing** | Hardware security module for CEDEX API response signing |
| **Zero-trust networking** | BeyondCorp-style access [21] — no VPN, identity-verified per request |
| **Cross-region oracle relays** | Geographically distributed relay services for oracle latency reduction |
| **Self-hosted RPC evaluation** | Reconsider build-vs-buy at scale where economics shift |

---

## 16. References

- [1] CircleCI Security Incident Report. *January 2023.* https://circleci.com/blog/jan-4-2023-incident-report — supply-chain compromise via dev-environment credential pivot; demonstrates necessity of hard environment isolation.
- [2] National Institute of Standards and Technology. *Cybersecurity Framework (CSF) 2.0.* February 2024. https://www.nist.gov/cyberframework — Identify-Protect-Detect-Respond-Recover function model.
- [3] U.S. Government Accountability Office. *GAO-18-559: Equifax Data Breach.* August 2018 — single-control failure analysis; demonstrates necessity of defense in depth.
- [4] OWASP Foundation. *OWASP Top 10:2021 — A05:2021 Security Misconfiguration.* https://owasp.org/Top10/A05_2021-Security_Misconfiguration/
- [5] Amazon Web Services. *AWS Well-Architected Framework — Reliability Pillar.* https://aws.amazon.com/architecture/well-architected/ — reliability principles applied generally to cloud infrastructure.
- [6] Whitepaper V8 Section 13 — Roadmap. Q3 2026 mainnet launch target.
- [7] Cross-module equivalence test, RWA Tokens repository at `tests/e2e/cross-module-equivalence.ts`. CI-gated assertion that identical 42-control set executes on every transfer regardless of module.
- [8] OWASP Foundation. *Application Security Verification Standard (ASVS) 4.0 — Level 2.* https://owasp.org/www-project-application-security-verification-standard/
- [9] Bank Secrecy Act, 31 U.S.C. §5311 *et seq.*; recordkeeping requirements at 31 CFR §1010.430 — 5-year retention for KYC/KYB records.
- [10] Securities Exchange Act of 1934, §17A, 15 U.S.C. §78q-1 — transfer agent registration and recordkeeping requirements; 7-year retention under Rule 17Ad-7.
- [11] 31 CFR Part 800 — Regulations Pertaining to Certain Investments in the United States by Foreign Persons (CFIUS); §800.504 (recordkeeping for mitigation orders).
- [12] V11 consolidated no-action letter to SEC Division of Trading and Markets — Position I (CEDEX as non-exchange AMM trading venue), Position II (Empire Stock Transfer as qualified custodian), Position III (liquidity provider status).
- [13] Solana Labs. *Validator Hardware Requirements.* https://docs.solanalabs.com/operations/requirements — minimum 256 GB RAM, recommended 512+ GB for production validators; 2 TB NVMe storage.
- [14] 26 U.S.C. §897 (FIRPTA — Foreign Investment in Real Property Tax Act); 26 U.S.C. §1445 (withholding); 26 CFR §1.1445.
- [15] Nevada Revised Statutes Chapter 92A — Mergers, Conversions, Exchanges, and Domestications. §92A.105 (LLC-to-corporation conversion procedures).
- [16] 31 CFR Part 800, §800.302 (covered transactions) and §800.501 (mitigation agreements and orders). 5% threshold reference: 31 CFR §800.244 (foreign government-controlled transaction definition).
- [17] U.S. Geological Survey. *2022 Final List of Critical Minerals.* 87 Fed. Reg. 10381 (Feb. 24, 2022).
- [18] Federal Mine Safety and Health Act of 1977, 30 U.S.C. §801 *et seq.*; MSHA Pattern of Violations criteria, 30 CFR Part 104.
- [19] Bureau of Industry and Security, U.S. Department of Commerce. Export Administration Regulations, 15 CFR Parts 730–774; ECCN classification guidance.
- [20] American Institute of Certified Public Accountants. *SOC 2 Reporting on an Examination of Controls at a Service Organization Relevant to Security, Availability, Processing Integrity, Confidentiality, or Privacy.* 2018 (revised 2022). Trust Service Criteria.
- [21] Google. *BeyondCorp: A New Approach to Enterprise Security.* https://cloud.google.com/beyondcorp — zero-trust network architecture model.

---

## For Auditors

Detailed infrastructure documentation — including service-to-host mapping, network topology, firewall configurations, and credential management procedures — is available under NDA. Contact:

| Purpose | Contact |
|---|---|
| Security audit / penetration test | security@rwatokens.net |
| Infrastructure review (institutional) | frank@rwatokens.net |
| Compliance audit | compliance@rwatokens.net |
| Operational coordination | operations@rwatokens.net |

---

## Related Documentation

- [[Security Model](https://claude.ai/chat/Security-Model)](Security-Model) — Threat model, key management, formal verification
- [[Network Configuration](https://claude.ai/chat/Network-Configuration)](Network-Configuration) — Program IDs, RPC endpoints, PDA registry, module overlay endpoints
- [[Incident Response Playbook](https://claude.ai/chat/Incident-Response-Playbook)](Incident-Response-Playbook) — P0–P3 runbooks, communication protocol, module-specific runbooks
- [[Priority Governance](https://claude.ai/chat/Priority-Governance)](Priority-Governance) — Multi-sig architecture, upgrade authority, module-specific governance constraints
- [[Compliance Integration Guide](https://claude.ai/chat/Compliance-Integration-Guide)](Compliance-Integration-Guide) — 42 controls with three-module compliance overlays
- [[AI IDOS Module](https://claude.ai/chat/AI-IDOS-Module)](AI-IDOS-Module) — Layer 9 commercial intelligence engine

---

*RWA Tokens Infrastructure Overview · Groovy Company, Inc. · CIK 1499275 · Wyoming · Confidential*