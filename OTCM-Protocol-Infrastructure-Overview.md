# OTCM Protocol Infrastructure Overview

**Cloud Architecture · Security Posture · Development Pipeline · Operational Maturity**

Public infrastructure documentation for institutional evaluators, auditors, prospective issuers, and developers. This page describes the architecture, security practices, and operational environment that support the OTCM Protocol platform — without exposing operational details that would aid adversaries.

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
12. Object Storage
13. Compliance Posture
14. Infrastructure Roadmap

---

## 1. Infrastructure Philosophy

OTCM Protocol's infrastructure follows three principles:

**Environment isolation.** Development and production run on physically separate infrastructure with no shared credentials, no shared databases, and no network connectivity between them. A compromised dev environment cannot reach production.

**Defense in depth.** No single control protects any asset. Every production service is behind multiple independent security layers — network firewall, application authentication, TLS encryption, access logging, and runtime monitoring. Compromise of any single layer does not grant access.

**Minimal attack surface.** Only the services required for production operation are exposed to the public internet. Internal services communicate over private networks. Administrative access requires key-based authentication — password authentication is disabled everywhere.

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
| **DNS and CDN** | Cloudflare (DDoS protection, CDN caching, SSL termination) |
| **Monitoring** | Datadog (metrics, logs, APM) + PagerDuty (alerting) |
| **Secrets** | Encrypted environment configuration — not stored in source control |

### Architecture Diagram

```
                         INTERNET
                            │
                     ┌──────▼──────┐
                     │  Cloudflare  │  DDoS protection · WAF · SSL
                     │  CDN + WAF   │  Rate limiting · Bot mitigation
                     └──────┬──────┘
                            │
              ┌─────────────┼─────────────┐
              │             │             │
        ┌─────▼─────┐ ┌────▼────┐ ┌──────▼──────┐
        │  Frontend  │ │ CEDEX   │ │   OTCM      │
        │  (Web App) │ │  API    │ │   Portal    │
        └─────┬─────┘ └────┬────┘ └──────┬──────┘
              │             │             │
        ┌─────▼─────────────▼─────────────▼─────┐
        │           PRIVATE NETWORK              │
        │  ┌──────────┐  ┌───────────────────┐   │
        │  │ Backend   │  │  Oracle Relay     │   │
        │  │ Services  │  │  Services         │   │
        │  └──────────┘  └───────────────────┘   │
        │  ┌──────────┐  ┌───────────────────┐   │
        │  │ Database  │  │  AI / IDOS        │   │
        │  │ Layer     │  │  Module           │   │
        │  └──────────┘  └───────────────────┘   │
        └──────────────────┬────────────────────┘
                           │
              ┌────────────┼────────────┐
              │            │            │
        ┌─────▼─────┐ ┌───▼───┐ ┌─────▼─────┐
        │  Helius    │ │ Pyth  │ │  Empire   │
        │  RPC       │ │ Oracle│ │  Stock    │
        │  (Solana)  │ │       │ │  Transfer │
        └───────────┘ └───────┘ └───────────┘
              EXTERNAL SERVICES (not self-hosted)
```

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
| **Frontend** | 1 | Lightweight | otcm.io and cedex.market web applications |
| **Backend API** | 1 | Standard | CEDEX REST API, WebSocket, order management |
| **Oracle relays** | Colocated with backend | Standard | Custody, OFAC, AML, TWAP, EDGAR relay services |

### Production Hardening

| Control | Implementation |
|---|---|
| **SSH access** | Key-based only — password authentication disabled |
| **Root login** | Disabled — sudo via named user accounts |
| **Firewall** | DigitalOcean Cloud Firewall — default deny inbound, explicit allow per service port |
| **Exposed ports** | Minimum required (HTTPS 443). All other ports firewalled. |
| **OS updates** | Automated security patches (unattended-upgrades) |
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
| **CDN development** | CDN origin testing and static asset staging |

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
    │    ├─ Security scan (cargo audit + npm audit)
    │    └─ Build artifacts (anchor build + docker build)
    │
    ├─ Merge to develop → auto-deploy to dev environment
    │
    ├─ Merge to main → requires:
    │    ├─ 2 code review approvals
    │    ├─ All CI gates pass
    │    ├─ No critical/high security findings
    │    └─ CTO sign-off (for smart contract changes)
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

### Network Isolation

| Network Segment | Visibility | Communication |
|---|---|---|
| **Public-facing** (frontend, API) | Internet via Cloudflare | Inbound HTTPS only |
| **Private services** (backend, oracles, DB) | Private network only | Not internet-accessible |
| **Development** | Separate infrastructure entirely | No production connectivity |
| **External APIs** (Helius, Empire, Chainalysis, TRM) | Outbound only | Authenticated API calls over TLS |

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
| **Investor PII** | Empire Stock Transfer (not OTCM) | Empire only | Per BSA (5 years) |
| **KYC/KYB documents** | Empire Stock Transfer | Empire only | Per BSA (5 years) |
| **Transaction records** | On-chain (immutable) + compliance DB | Authorized compliance personnel | 7 years (Securities Act) |
| **Oracle attestations** | On-chain (immutable) | Public (Solana ledger) | Permanent |
| **API credentials** | Encrypted environment variables | Operations team only | Rotated per schedule |
| **Multi-sig keys** | Ledger Enterprise HSM (not on servers) | Key holders only | Rotated annually |

### Access Control

| Resource | Authentication | Authorization |
|---|---|---|
| **Server SSH** | Ed25519 key-based only | Named user accounts, sudo logging |
| **GitLab** | SSO + 2FA enforced | Role-based (developer, maintainer, admin) |
| **CEDEX API (public)** | Wallet signature | Empire-verified investors only |
| **CEDEX API (admin)** | Key-based + IP whitelist | Operations team only |
| **Datadog / PagerDuty** | SSO + 2FA | Role-based |
| **DigitalOcean console** | SSO + 2FA | CTO + DevOps lead only |

---

## 9. Monitoring and Alerting

### Monitoring Stack

| Tool | Purpose | Coverage |
|---|---|---|
| **Datadog** | Infrastructure metrics, application logs, APM traces | All production services |
| **PagerDuty** | Alert routing and on-call management | P0–P3 escalation policies |
| **Cloudflare Analytics** | Edge traffic, DDoS events, WAF blocks | All public endpoints |
| **DigitalOcean Monitoring** | Droplet CPU, memory, disk, network | All droplets |
| **Custom health endpoints** | Per-service health checks | Oracle relays, CEDEX API |

### Key Dashboards

| Dashboard | Metrics |
|---|---|
| **CEDEX Trading** | Order volume, fill rate, latency (p50/p95/p99), error rate |
| **Oracle Health** | Custody freshness (slot age), OFAC staleness, AML cache hit rate |
| **Transfer Hook** | Control pass/fail distribution, error code frequency, latency |
| **Infrastructure** | CPU, memory, disk, network per droplet. RPC latency. |
| **Security** | Failed SSH attempts, failed API auth, WAF blocks, rate limit triggers |

### Alert Thresholds

| Alert | Condition | Severity | Response |
|---|---|---|---|
| Custody oracle stale | Slot age > 5 | P0 | Immediate — all transfers halt |
| CEDEX API 5xx > 10% | 5-minute window | P1 | 1-hour response |
| RPC failover triggered | Primary Helius unreachable | P2 | 4-hour response |
| Disk usage > 85% | Any production droplet | P3 | 24-hour response |
| Failed SSH login | Any production server | P2 | 4-hour review |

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
| Region failure (SFO2) | Redeploy to alternate region from snapshots + IaC | 4–8 hours |
| Complete provider failure | Redeploy to alternate provider from GitLab backups + IaC | 8–24 hours |
| On-chain programs | Programs are deployed on Solana — independent of OTCM infrastructure | 0 (already available) |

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

Running a Solana full node requires 512 GB RAM, 2 TB NVMe, and enterprise-grade networking — a $2,000+/month dedicated server. Helius dedicated clusters provide equivalent performance with 99.9% SLA, geographic redundancy, and enhanced WebSocket support at a fraction of the operational burden. The Triton failover ensures no single-provider dependency.

### Oracle Relay Architecture

Oracle relay services run on OTCM infrastructure, bridging external data sources to on-chain oracle accounts:

| Relay Service | External Source | Update Cadence | On-Chain Target |
|---|---|---|---|
| Custody relay | Empire Stock Transfer API | Every block (~400ms) | CustodyOracle PDA |
| OFAC indexer | U.S. Treasury OFAC API | Hourly + emergency push | OFACOracle PDA |
| AML bridge | Chainalysis KYT + TRM Labs | Per-transfer (cached 6h) | AMLOracle PDA |
| TWAP consumer | Pyth Network (on-chain) | Continuous | SecurityConfig TWAP |
| EDGAR pipeline | SEC EDGAR RSS + EFTS | 60s poll + daily batch | Layer 9 IDOS |

---

## 12. Object Storage

### DigitalOcean Spaces

| Property | Configuration |
|---|---|
| **Provider** | DigitalOcean Spaces (S3-compatible) |
| **Region** | US West |
| **Encryption** | Server-side AES-256 |
| **Access** | Private by default — authenticated access only |
| **CDN** | DigitalOcean Spaces CDN enabled for static assets |
| **Versioning** | Enabled — 90-day retention |

### Storage Use Cases

| Bucket Category | Content | Access |
|---|---|---|
| **Issuer communications** | Issuer onboarding documents, communication records | Authenticated OTCM personnel only |
| **Static assets** | Frontend assets, documentation files | CDN (public) |
| **Backup artifacts** | Database dumps, configuration backups | Encrypted, operations team only |

> No investor PII, KYC documents, or financial records are stored in OTCM-managed object storage. All investor data is maintained exclusively by Empire Stock Transfer.

---

## 13. Compliance Posture

### Infrastructure Compliance

| Requirement | Implementation |
|---|---|
| **Data encryption at rest** | AES-256 on all volumes and object storage |
| **Data encryption in transit** | TLS 1.2+ enforced on all connections |
| **Access logging** | All SSH, API, and admin actions logged to Datadog (30-day hot, 1-year cold) |
| **Secrets management** | Encrypted environment variables — not in source control, not on disk in plaintext |
| **Patch management** | Automated security updates (unattended-upgrades) |
| **Backup verification** | Monthly restore tests with documented results |
| **Incident response** | Documented runbooks (see Incident Response Playbook) with quarterly tabletop exercises |
| **Change management** | All infrastructure changes tracked in GitLab with approval workflows |
| **SOC 2 alignment** | Controls aligned with SOC 2 Type II trust service criteria (audit pending) |

### Separation of Duties

| Function | Personnel | Overlap |
|---|---|---|
| **Smart contract deployment** | CTO + multi-sig holders | No overlap with operations |
| **Infrastructure operations** | DevOps + CTO | No overlap with compliance |
| **Investor data (KYC/KYB)** | Empire Stock Transfer exclusively | OTCM has no access |
| **Compliance decisions** | Legal Counsel | Independent of engineering |
| **Key management** | Designated multi-sig holders (Ledger Enterprise) | Geographically distributed, no key overlap |

---

## 14. Infrastructure Roadmap

### Q3 2026 (Mainnet Launch)

| Initiative | Status | Purpose |
|---|---|---|
| Production hardening review | In progress | Pre-launch security audit of all production infrastructure |
| Load testing at 600 TPS | Planned | Verify production capacity under mainnet trading load |
| Disaster recovery drill | Planned | Full region-failover test before launch |
| SOC 2 Type II audit | Planned | Institutional compliance requirement |

### Q4 2026 – Q1 2027

| Initiative | Purpose |
|---|---|
| **Kubernetes migration** | Container orchestration for auto-scaling, rolling deployments, and self-healing |
| **Multi-region production** | Active-active deployment across US East + US West for latency and redundancy |
| **Dedicated database cluster** | Managed PostgreSQL or MongoDB Atlas with read replicas and automated failover |
| **Infrastructure-as-Code** | Full Terraform/Pulumi coverage for reproducible deployments |
| **WAF rule hardening** | Custom Cloudflare WAF rules tuned to CEDEX API traffic patterns |

### 2027+

| Initiative | Purpose |
|---|---|
| **CDN edge compute** | Cloudflare Workers for pre-flight compliance caching at the edge |
| **HSM-backed API signing** | Hardware security module for CEDEX API response signing |
| **Zero-trust networking** | BeyondCorp-style access — no VPN, identity-verified per request |
| **Cross-region oracle relays** | Geographically distributed relay services for oracle latency reduction |

---

## For Auditors

Detailed infrastructure documentation — including service-to-host mapping, network topology, firewall configurations, and credential management procedures — is available under NDA. Contact:

| Purpose | Contact |
|---|---|
| Security audit / penetration test | security@otcm.io |
| Infrastructure review (institutional) | frank@otcm.io |
| Compliance audit | compliance@otcm.io |

---

## Related Documentation

- Security Model — Threat model, key management, formal verification
- Network Configuration — Program IDs, RPC endpoints, PDA registry, production parameters
- Incident Response Playbook — P0–P3 runbooks, communication protocol
- Deployment Guide — Build, deploy, verify procedures
- Oracle Integration Guide — Relay service architecture, fail-safe cascade

---

*OTCM Protocol Infrastructure Overview · V8.0 · March 2026*
