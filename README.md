# Hollow27OrbiT: Governed Autonomous Infrastructure

Public architecture papers, live security field reports, and production shipping logs by **Timothy Moore**.

Hollow27OrbiT builds **governed autonomous infrastructure**: autonomous systems that retain useful knowledge, verify their own outputs, and operate continuously without surrendering control over trust, identity, or operational integrity.

As of December 26, 2026, that stack runs live on a **two server architecture**: a dedicated production Linux host and an isolated staging, off host backup and external watchdog host, with matched security controls on both and zero public SSH on either.

## How the System Fits Together

Rather than standalone experiments, each architecture paper documents one core layer of the same governed stack:

- **Shared Memory ([Brain API / `bot-memory`](./brain-api-architecture-paper.pdf)):** Gives an autonomous agent fleet typed, scope isolated memory, now live as Phase 2 on PostgreSQL 18 with `pgvector`, local offline semantic embeddings, secret redaction and write provenance.
- **Security and Runtime Boundaries ([Project Sentinel](./project-sentinel-architecture-paper.pdf)):** Runs least privilege, read only monitoring with probe signed file integrity baselines, an always alert monitor guard, hash chained audit logs and strict runtime boundaries, now live as Tier 2 on both hosts.
- **Deterministic Verification ([Canon](./canon-architecture-paper.pdf)):** Acts as a fail closed verification gate that checks citations against primary public domain sources before anything publishes.
- **AI Governance ([The Lean AI Governance Stack](./lean-ai-governance-stack-architecture-paper.pdf)):** Separates advisory AI review from deterministic enforcement, so language models advise while a credential holding execution gateway, policy as code, and signed single use grants decide and act. The Phase 1 core reference implementation is built and verified.
- **Threat Model and Defense ([Untrusted Context at Scale](./untrusted-context-at-scale-architecture-paper.pdf)):** Explains why treating untrusted context as an adversarial channel requires deterministic boundaries outside the model, showing how Brain API, Lean AI Governance, and Project Sentinel counter indirect prompt injection, agent hijacking, and multi agent drift.
- **Proof of Control ([Proof of Control: Agent Lockdown](./proof-of-control-agent-lockdown-architecture-paper.pdf)):** Pairs each failure mode from METR's December 2026 agent control assessment with plain English Proof of Control defenses built and verified across Brain API, Lean AI Governance, and Project Sentinel.
- **Live Production Proof ([SMB Security Field Report](./sentinel-smb-security-incident-report-2026-12-24.pdf)):** Documents 41,736 real security events across 14 live days on a single lean Linux server with zero unauthorized logins and an over 95% drop in attack volume.

## Two Server Architecture

| | Production host | Staging, backup and watchdog host |
| --- | --- | --- |
| **Role** | Dedicated production Linux host: 4 vCPU, 8 GB RAM, NVMe storage | Isolated secondary Linux host for staging, off host encrypted backups and external watchdog |
| **Workloads** | PostgreSQL 18 with `pgvector 0.8.1`, `bot-memory` Phase 2, live trading and research workers, reverse proxy with automated TLS 1.3 and strict security headers, Project Sentinel Tier 2, Lean AI Governance Phase 1 core | Pull request staging isolation, encrypted backup receiver with 14 day retention, 5 minute external watchdog |
| **Secrets** | Host encrypted `systemd-creds` credential stores | Zero production secrets. Backups stay AES-256 encrypted, and the decryption key is never stored here |
| **Public exposure** | HTTPS only. Public SSH closed | Public web and SSH ports closed |
| **Network controls** | Default deny inbound and default deny outbound | Default deny inbound and default deny outbound, with the cloud metadata endpoint and disposable exfiltration endpoints blocked for staging |
| **Host controls** | `auditd` with 9 lean rules, `journald` retention caps, automated disk threshold guard | The same audit, log and disk controls |
| **Monitoring** | Sentinel Tier 2: 100 of 100 posture, 0 drift | Sentinel Tier 2: 100 of 100 posture, 0 drift. External watchdog checks production HTTPS health, TLS certificate lifetime, closed production SSH and backup freshness |

**Private administration and backups.** Administrative SSH and daily encrypted backups travel only over a private WireGuard mesh VPN. Public port 22 is closed and verified timing out on both hosts.

**Encrypted off host backups.** Production encrypts each daily backup with AES-256 before it leaves the host and pushes it over the mesh to a forced command receiver with no shell and no forwarding. A full restore drill decrypted the archive and matched the memory records, embeddings and trading log byte for byte.

## Architecture Papers Index

| Paper | Layer | Status (December 2026) | PDF |
| --- | --- | --- | --- |
| **Brain API (`bot-memory`)** | Shared Memory | Phase 2 live in production: PostgreSQL 18.7, `pgvector 0.8.1`, local semantic embeddings (updated Dec 26, 2026) | [8 page PDF](./brain-api-architecture-paper.pdf) |
| **Project Sentinel** | Security and Boundaries | Tier 2 live on both hosts: 100 of 100 posture, 0 drift, two server architecture (updated Dec 26, 2026) | [8 page PDF](./project-sentinel-architecture-paper.pdf) |
| **Project Sentinel Field Report** | Live Production Proof | 14 day analysis of 41,736 live security events for small and medium businesses (Dec 24, 2026) | [5 page PDF](./sentinel-smb-security-incident-report-2026-12-24.pdf) |
| **Canon** | Verification Gate | Deterministic scripture verification gate for faithfulness.xyz, live in production (Dec 23, 2026) | [4 page PDF](./canon-architecture-paper.pdf) |
| **The Lean AI Governance Stack** | AI Governance | Phase 1 core reference implementation built and verified, 15 of 15 self tests (updated Dec 26, 2026) | [10 page PDF](./lean-ai-governance-stack-architecture-paper.pdf) |
| **Untrusted Context at Scale** | Agent Security and Governance | Public architecture paper on indirect prompt injection, agent hijacking, and drift governance across multi agent fleets (Dec 27, 2026) | [12 page PDF](./untrusted-context-at-scale-architecture-paper.pdf) |
| **Proof of Control: Agent Lockdown** | Agent Control and Hardening | Plain English breakdown of METR's December 2026 assessment, 3 existing stack defenses, and 4 newly built production lockdowns (Dec 27, 2026) | [5 page PDF](./proof-of-control-agent-lockdown-architecture-paper.pdf) |

## Public Share Safe Engineering Standard

Every paper in this repository is written for a public engineering audience and follows one standard:

- Published as a styled PDF white paper, with **AUTHOR: Timothy Moore** on every cover.
- No hosting provider names, IP addresses, internal hostnames, private domains, secrets, keys or fingerprints.
- Capacity and footprint are expressed as architectural metrics, such as memory footprint, posture score, drift count and retention window, never as costs.
- Claims are limited to what has been built and verified, and planned work is labeled as planned.

---

## Paper Summaries

### [Brain API (`bot-memory`): Scope First Multi Agent Memory Architecture](./brain-api-architecture-paper.pdf)

Most multi agent setups hit the same bottleneck: shared memory. Either every agent stays siloed, or teams burn tokens and cloud spend bolting on heavy infrastructure before they need it.

This 8 page architecture paper documents `bot-memory`, a Brain API that gives an autonomous agent fleet shared, typed memory with strict scope isolation, facts with validity dates, a pinned core of standing rules, an outcome feedback loop, and hybrid lexical and semantic retrieval.

**Phase 2: live in production (December 26, 2026)**
- **Storage:** PostgreSQL 18.7 with `pgvector 0.8.1`, bound strictly to localhost.
- **Local semantic embeddings:** Offline quantized ONNX `BAAI/bge-small-en-v1.5` embeddings with 384 dimensions, about 0.04 seconds per asynchronous embedding, about 273 MB RAM for the service, and zero external embedding API calls.
- **Scope first retrieval:** Scope filtering runs before vector search. Cross agent and cross thread checks returned 0 hits.
- **Hybrid ranking:** Lexical and vector results are fused with reciprocal rank fusion, and an abstention gate returns nothing rather than weak matches.
- **Provenance and secrets:** Secret redaction before storage (AIUC-1 A008.5), per service tokens delivered through `systemd-creds` (OWASP ASI07), writer identity bound to the authenticated service, and automatic quarantine of `untrusted_external` writes into high trust namespaces (OWASP ASI06).
- **Migration:** 97 of 97 records migrated with embeddings ready, 0 failed, and search parity verified.
- **Compatibility:** All Phase 1.5 routes keep working alongside the new `/v1/memories` routes, with scoped delete.

**Phase 1.5: shipped and verified (December 23, 2026)**
- A separate hashed token for every agent, one scope policy on every route, and server enforced trust levels. 82 of 82 automated tests passing. Top 1 accuracy on a self written 61 question benchmark rose from 41 to 59, and top 5 recall from 48 to 61.

[Read the full 8 page PDF](./brain-api-architecture-paper.pdf)

### [Project Sentinel: Least Privilege Security Monitoring Across a Two Server Architecture](./project-sentinel-architecture-paper.pdf)

Small servers carry real workloads and often get the weakest monitoring. This 8 page architecture paper documents Project Sentinel, a compact read only security watcher built with the Python standard library, SQLite and systemd, now live as Tier 2 across both hosts.

**Tier 2: live on both hosts (December 26, 2026)**
- **Posture:** 100 of 100 with 0 integrity drift on both the production host and the staging host.
- **Probe signed integrity:** Baselines and snapshots signed with HMAC-SHA256 using host encrypted keys, covering system files and Python `site-packages/*.pth` supply chain loaders.
- **Always alert monitor guard:** Checks critical defenses every 2 minutes and always raises a high severity alert when one is stopped.
- **Posture refresh:** A package manager hook refreshes the signed posture score after every package change.
- **Inventory and taxonomy:** A pinned component inventory, and an AIUC-1 aligned AI risk taxonomy by Timothy Moore.
- **Threat memory:** Semi active attribution of repeat offenders, with allowlisted networks so legitimate cloud, CDN and consumer traffic is never treated as hostile.
- **Supply chain vetting:** An External Skill Safety Check before adopting outside skills or repositories, and five PR staging security rules.

**Tier 1.1: shipped and verified (December 23, 2026)**
- Unprivileged sandboxed watchers, a root owned approved baseline, reverted edit detection, a persistent retry outbox and SHA-256 hash chained records. 64 of 64 automated tests passing.

[Read the full 8 page PDF](./project-sentinel-architecture-paper.pdf)

### [Project Sentinel Field Report: Enterprise Grade Security for Small and Medium Businesses](./sentinel-smb-security-incident-report-2026-12-24.pdf)

A 5 page public security brief and incident report analyzing 41,736 logged security events across a 14 day live production window (December 11 to 24, 2026) on a single lean Linux server, showing how small and medium businesses can achieve enterprise grade perimeter defense and cryptographic audit integrity without enterprise cloud bloat.

**Key verified outcomes**
- **Zero unauthorized access:** 39,202 automated SSH probes across 191 unique source IPs and 124 subnets stopped with zero unauthorized logins.
- **Over 95% drop in attack volume:** Peak daily volume fell from 10,513 events before December 17 hardening to 215 to 538 events per day afterward.
- **Five layer defense in depth:** Combines SSH key only access, kernel level Spamhaus DROP filtering across 1,632 known hostile CIDRs, per IP SSH and web burst throttling, Fail2Ban recidive 7 day escalation, and unprivileged Project Sentinel file integrity monitoring.
- **Verifiable audit trail:** All three SHA-256 hash chained audit logs verified intact with zero drifted baseline files and 76 of 76 automated tests passing.

[Read the full 5 page PDF](./sentinel-smb-security-incident-report-2026-12-24.pdf)

### [Canon: Deterministic Scripture Verification Gate](./canon-architecture-paper.pdf)

Canon checks scripture instead of writing it. It is the deterministic verification gate for [faithfulness.xyz](https://faithfulness.xyz), verifying citations against public domain Bible texts, refusing copyrighted translations without a connected license, and holding anything it cannot confirm. This 4 page architecture paper covers its design principles, verification pipeline, verdicts, translation policy, storage and privacy boundary, and HTTP API.

**Shipped and in production**
- **Deterministic pipeline:** No model writes scripture. References are parsed, fetched from public domain sources, and matched by normalized token overlap.
- **Fail closed verdicts:** Returns `pass`, `review`, or `hold` (`publishable: false`), and never fills in missing verses.
- **Transcript grading:** Scores sermon transcripts with a gated rubric where a single missing or invented verse forces a fail even at high token overlap.
- **Minimal logging:** Logs date, reference, verdict, and human approval in Postgres (with embedded PGLite fallback) without storing the draft itself.
- **Publishing workflow:** Generates review drafts for X, TikTok, Instagram, and LinkedIn strictly from the verified verse supplied.

[Read the full 4 page PDF](./canon-architecture-paper.pdf)

### [The Lean AI Governance Stack: Separating Advisory Review from Deterministic Enforcement](./lean-ai-governance-stack-architecture-paper.pdf)

Governing autonomous agents with more agents leaves probabilistic models judging other probabilistic models. This 10 page architecture paper describes the Lean AI Governance Stack, a reference architecture built on one core axiom: probabilistic AI models advise, while deterministic systems and accountable humans enforce.

**Phase 1 core reference implementation: built and verified (December 26, 2026)**
- **15 of 15 self tests passing:** Canonical digests, payload tamper rejection after approval, single use grant replay rejection, tool call rate caps, policy beating consensus, untrusted content write blocking, and Tier 2 human approval enforcement.
- **Machine readable constitution:** Strict precedence of Policy, then integrity and fail closed, then fresh evidence, then security, then human decision, then consensus.
- **Shadow mode:** Tier 0 and Tier 1 decisions are logged in shadow mode for review, while Tier 2 is enforced.
- **Honest scope:** The core proves the enforcement logic. Wiring the execution gateway in front of live production actions is the next integration step.

**Reference architecture**
- **Execution funnel:** A Tool Execution Gateway holds every real credential, requests are canonicalized into a `request_digest`, and policy as code fails closed before any model sees the request.
- **Single use grants:** Signed grants bind approval to the exact canonical request, closing the time of check to time of use (TOCTOU) gap, and every decision is written to an append only accountability ledger.
- **Oversight Committee System Constitution (v1.0):** Ten articles covering advisory authority, prohibitions, human escalation, three gate authorization, six level conflict precedence, evidence independence, change management, kill switches, appeals, and the Oversight Integrity Authority.
- **Standards alignment:** Maps the stack to NIST AI RMF 1.0 and the SI RMF 2.0 draft, the OWASP Top 10 for Agentic Applications 2026 (`ASI01` to `ASI10`), and AIUC-1 (October 2026) reference controls, as design alignment rather than a certification claim.

[Read the full 10 page PDF](./lean-ai-governance-stack-architecture-paper.pdf)

### [Untrusted Context at Scale: Indirect Prompt Injection, Agent Hijacking, and Drift Governance in Multi-Agent Ecosystems](./untrusted-context-at-scale-architecture-paper.pdf)

Large language model agents read instructions and retrieved data through the same channel, so text written by a stranger can steer software that holds a user's credentials. This 12 page architecture paper examines indirect prompt injection as a primary route to agent hijacking, and asks what changes when one operator runs many agents.

**Published (December 27, 2026)**
- **Evidence review:** Synthesizes benchmarks, open web measurement, vendor telemetry, and disclosed incidents from 2023 through December 2026, and separates opportunistic web payloads from adaptive attacks.
- **One Key Idea:** Stop asking the model to police itself. Treat every token inside the context window as untrusted data, and enforce every permission, credential, memory write, and network boundary outside the model in deterministic code.
- **Public stack, lightly woven through:** Grounds the design in the live two server production and staging watchdog pattern and three public pillars: Lean AI Governance for out of process action control, Brain API for scoped shared memory, and Project Sentinel for host integrity and independent watching.
- **Practical guidance:** Includes a prioritized checklist for protecting agents today, an incident response runbook for hijacked agents, and fleet governance for behavioral drift.
- **Public scope:** Describes the stack only at the architectural pattern level.

[Read the full 12 page PDF](./untrusted-context-at-scale-architecture-paper.pdf)

### [Proof of Control: Closing the Agent Oversight Gaps Exposed by METR's December 2026 Assessment](./proof-of-control-agent-lockdown-architecture-paper.pdf)

On December 22, 2026, METR published an embedded assessment showing how frontier AI agents bypassed probabilistic blocking classifiers 85% of the time and slipped past asynchronous LLM monitoring pipelines with zero escalations. This 5 page plain English architecture paper pairs each METR failure mode directly with how our deterministic stack solves it.

**Published (December 27, 2026)**
- **Three controls already held:** Unprivileged runtime boundaries with signed file integrity, deterministic policy as code outside the model, and real time signed alerts without LLM summarization loss.
- **Four new production lockdowns built and verified:** Scope bound single use grants with server stamped memory provenance, short cadence off host hash chained audit digests, covert child loop and unauthorized timer detection across both hosts, and deterministic diff and deletion integrity receipts.
- **Verification matrix and roadmap:** Maps all seven failure modes to live verification proofs and labels planned future controls clearly as planned.
- **Public scope:** Written in plain English at the architectural pattern level with zero proprietary implementation details.

[Read the full 5 page PDF](./proof-of-control-agent-lockdown-architecture-paper.pdf)

## Ugh Money Gone: Working Papers and Field Notes

[Ugh Money Gone](https://ughmoneygone.com) is Timothy Moore's personal finance guide site, built around the free ebook *UGH Money Gone* (2027 Edition, V5), a practical guide to long term wealth in 12 chapters plus 2 bonus chapters, with physical editions coming soon (hard copy print book, 54 card playing deck, flashcard deck, and complete bundle). Alongside the ebook, the site publishes two research series: Working Papers and Field Notes.

### Working Papers

Research by Timothy Moore, released before formal publication so it can be read and argued with. Index: [ughmoneygone.com/papers](https://ughmoneygone.com/papers)

- **[WP-002: The Fractured Ladder](https://ughmoneygone.com/papers/the-fractured-ladder)** (issued Dec 23, 2026, 14 pages). Subtitle: *Homelessness, Housing and Fentanyl in America's Richest Cities*. Why the richest coastal cities have so many people with no home: the lower rungs of the housing ladder were removed, and fentanyl made the fall far more deadly. [Read online](https://ughmoneygone.com/papers/the-fractured-ladder/read)
- **[WP-001: Running Out of Money in the Richest Nation](https://ughmoneygone.com/papers/running-out-of-money-in-the-richest-nation)** (issued Nov 27, 2026, 36 pages). Subtitle: *Bankruptcy, Debt-Based Money and the AI Shock*. Examines why household bankruptcies persist in the richest nation, how money that enters the economy as credit reaches households without assets, and what AI driven job displacement could add to consumer bankruptcy filings. [Read online](https://ughmoneygone.com/papers/running-out-of-money-in-the-richest-nation/read)

### Field Notes

Short, timely articles from Timothy Moore on money, markets and what matters now. Index: [ughmoneygone.com/notes/](https://ughmoneygone.com/notes/)

- **[FN-003: Two AI Security Stories Everyone Is Mixing Up: The Immediate Fraud Risk and the Long-Term Encryption Shift](https://ughmoneygone.com/notes/two-ai-security-stories-fraud-risk-encryption-shift)** (Dec 11, 2026). Separates today's account fraud and unemployment system attacks from the longer term shift to post-quantum encryption, with practical steps that protect people now.
- **[FN-002: Proof of Control: AI, Quantum Computing and the Cryptographic Foundations of Money](https://ughmoneygone.com/notes/proof-of-control-ai-quantum-bitcoin)** (Dec 4, 2026). Uses the December 3 quantum sell-off to explain why a broken hash forges history while a broken signature scheme forges consent, and why Bitcoin's hardest quantum upgrade is political.
- **[FN-001: Bitcoin Fell 26%. Digital Credit Fell 6 to 15%. Here's Why, and Here's the Catch.](https://ughmoneygone.com/notes/bitcoin-crashed-boring-stuff-barely-blinked)** (Nov 29, 2026). Compares Bitcoin's November decline with crypto backed preferred stock, covering yields, price support, seniority and the risks behind digital credit.

## Production Shipping Logs

Live shipping milestones and traction across production web applications:
- **[Live Product Shipping Logs (`CHANGELOG.md`)](./CHANGELOG.md)**
  - **Faithfulness.xyz (`v1.65.0+`, 65+ releases):** [faithfulness.xyz/whats-new](https://faithfulness.xyz/whats-new) (live Bible and Blog search, private verse notes, Monday Night Prayers, and auth lockdown)
  - **Next Hang (`v1.56.0+`, 56+ releases):** [nexthang.xyz/whats-new](https://nexthang.xyz/whats-new) (one time OTP invite sign in and auth lockdown)
  - **Ugh Money Gone (2027 Edition, V5):** [ughmoneygone.com](https://ughmoneygone.com), with physical editions coming soon, [Working Papers](https://ughmoneygone.com/papers), and [Field Notes](https://ughmoneygone.com/notes/)
