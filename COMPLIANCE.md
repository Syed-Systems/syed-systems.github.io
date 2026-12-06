# Legal, Privacy & Compliance Posture — Syed Systems

**Last Updated:** 2026-12-06  
**Live Compliance Page:** [https://syed-systems.github.io/legal/](https://syed-systems.github.io/legal/)

This document summarizes the legal governance, data-protection principles, intellectual property terms, and product-level security controls maintained across **Syed Systems** (operating division of **Syed Monsur Construction Technology & ideas Ltd. / SMCTi**).

---

## 1. Governing Legal Documents

| Document | Scope | Canonical URL |
| :--- | :--- | :--- |
| **Corporate Information** | Legal operator (SMCTi), division relationship, Dhaka office, leadership | [syedsystems.dev/company/corporate-information](https://syedsystems.dev/company/corporate-information) |
| **Privacy Policy** | Data controller identity, inquiry handling, no-sale commitment, institutional tenant boundaries | [syedsystems.dev/privacy](https://syedsystems.dev/privacy) |
| **Terms of Service** | SOW-governed engagements, deliverable IP transfer, proprietary product ownership, liability | [syedsystems.dev/terms](https://syedsystems.dev/terms) |
| **Security & Disclosure Policy** | Private vulnerability reporting (`info@syedsystems.dev`) and 48-business-hour SLA | [SECURITY.md](./SECURITY.md) |

---

## 2. Data Privacy & Controller Boundaries

- **Website & Direct Consultancy Data:** SMCTi acts as legal operator and data controller for inquiry details (name, email, phone, business scope) collected via `syedsystems.dev`. Syed Systems **never sells or rents** customer or inquiry data.
- **Product & Institutional Workspaces:** Products such as **LogBook**, **LogBook Institution**, **Sydlayer**, **Vendryx**, and **HallSight** operate under product-specific data boundaries where the subscribing educator, merchant, or institution controls its own operational records.
- **Data Minimization:** Operational databases avoid storing unnecessary sensitive payloads; content-first platforms (such as Sydlayer) keep canonical content in private customer-scoped Git repositories while operational metadata remains isolated.

---

## 3. Intellectual Property & Licensing

- **Consultancy Deliverables:** Per [syedsystems.dev/terms](https://syedsystems.dev/terms), custom code and deliverables commissioned under a Statement of Work (SOW) transfer to the client upon full payment, while SMCTi / Syed Systems retain ownership of pre-existing frameworks, tooling, and first-party products.
- **First-Party Proprietary Products:** LogBook, Sydlayer, Vendryx, LogBook Institution, HallSight, Space, and AI Factory Hub are proprietary products of Syed Systems (SMCTi) unless a repository carries an explicit open-source license file (e.g., MIT in `email-automator`).
- **Upstream Open-Source Attribution:** Where products incorporate or extend open-source components (such as MIT-licensed `pagescms@3.0.0` in Sydlayer or standard Rust/Go/TypeScript ecosystems), upstream licenses and notices are preserved.

---

## 4. Product-Level Security & Safety Controls

| Product | Key Technical & Compliance Safeguards |
| :--- | :--- |
| **LogBook** | Application-managed **AES-256-GCM** envelope encryption, strict workspace isolation, encrypted offline browser cache, read-only Google Classroom sync, **FERPA/GDPR-aligned** data ownership, zero student logins, zero ads, individualized email dispatch (no CC/BCC leaks). |
| **Sydlayer** *(SyedLayer)* | Fail-closed access policy (`PAGESCMS_REQUIRE_ACCESS_POLICY`), Better Auth + TOTP/passkey hardening, single-use expiring invitations, repo-scoped GitHub App tokens, **3-bucket Cloudflare R2 media pipeline** (`Quarantine` -> EXIF/GPS-stripped WebP reconstruction via Cloudflare Images -> `Public`/`Private`), isolated PDF CDR release gate (`qpdf` + `ClamAV`), and deterministic `site.contract.yml` layout guards. |
| **Vendryx** | Database-enforced multi-tenancy via **PostgreSQL 16 `FORCE ROW LEVEL SECURITY`** (`tenant_id` on every row), exact decimal money arithmetic (zero floating-point drift), durable Postgres SAGA workflows, and verified payment/courier provider integrations. |
| **LogBook Institution** | Single Go authorization surface writing to PostgreSQL 16 with strict `org_id` JWT-derived RLS isolation (Next.js never queries the database directly), tenant-isolation automated tests, and negative capability permission tests. |
| **HallSight** *(Hall Site)* | **Observe-only by design** (`ObserveOnly` hardware boundary — cannot unlock, lock, or actuate doors), uncalibrated thresholds rejected explicitly, single-database-owner control service, authenticated mTLS node transport, written-reason audit logs, and explicit biometric-template sensitivity safeguards. |
| **Space** | Isolated internal staff control plane with Microsoft Entra ID OIDC/PKCE authentication, immutable audit store, and strict connector API boundaries (never reads product databases directly). |

---

## 5. Contact for Legal, Privacy & Compliance Inquiries

Email **[info@syedsystems.dev](mailto:info@syedsystems.dev)** or write to:  
**Syed Monsur Construction Technology & ideas Ltd. (SMCTi)** — Attn: Syed Systems  
395 Purba Goran, Adarsha School Road, Khilgaon, Dhaka 1219, Bangladesh
