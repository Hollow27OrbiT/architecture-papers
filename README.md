# Hollow27OrbiT: Governed Autonomous Infrastructure

Public architecture papers, live security field reports, and production shipping logs by **Timothy Moore**.

Hollow27OrbiT builds **governed autonomous infrastructure**: autonomous systems that retain useful knowledge, verify their own outputs, and operate continuously without surrendering control over trust, identity, or operational integrity.

## How the System Fits Together

Rather than standalone experiments, each architecture paper documents one core layer of the same governed stack:

- **Shared Memory ([Brain API / `bot-memory`](./brain-api-architecture-paper.pdf)):** Gives an autonomous agent fleet typed, scope isolated memory with validity windows, standing core rules, and outcome feedback on a lean footprint.
- **Security and Runtime Boundaries ([Project Sentinel](./project-sentinel-architecture-paper.pdf)):** Runs least privilege, read only monitoring with root owned file integrity baselines, hash chained audit logs, and strict runtime boundaries.
- **Deterministic Verification ([Canon](./canon-architecture-paper.pdf)):** Acts as a fail closed verification gate that checks citations against primary public domain sources before anything publishes.
- **AI Governance ([The Lean AI Governance Stack](./lean-ai-governance-stack-architecture-paper.pdf)):** Separates advisory AI review from deterministic enforcement, so language models advise while a credential holding execution gateway, policy as code, and signed single use grants decide and act.
- **Live Production Proof ([SMB Security Field Report](./sentinel-smb-security-incident-report-2026-12-24.pdf)):** Documents 41,736 real security events across 14 live days on a single lean Linux server with zero unauthorized logins and an over 95% drop in attack volume.

## Architecture Papers Index

| Paper | Layer | Scope | PDF |
| --- | --- | --- | --- |
| **Brain API (`bot-memory`)** | Shared Memory | Scope first multi agent memory architecture (Phase 1.5 shipped, Phase 2 planned) | [7 page PDF](./brain-api-architecture-paper.pdf) |
| **Project Sentinel** | Security and Boundaries | Least privilege security monitoring for a lean Linux server (Tier 1.1 shipped, Tier 2 planned) | [6 page PDF](./project-sentinel-architecture-paper.pdf) |
| **Project Sentinel Field Report** | Live Production Proof | 14 day analysis of 41,736 live security events for small and medium businesses | [5 page PDF](./sentinel-smb-security-incident-report-2026-12-24.pdf) |
| **Canon** | Verification Gate | Deterministic scripture verification gate for faithfulness.xyz | [4 page PDF](./canon-architecture-paper.pdf) |
| **The Lean AI Governance Stack** | AI Governance | Separating advisory review from deterministic enforcement, with the Oversight Committee System Constitution (v1.0) | [8 page PDF](./lean-ai-governance-stack-architecture-paper.pdf) |

---

## Paper Summaries

### [Brain API (`bot-memory`): Scope First Multi Agent Memory Architecture](./brain-api-architecture-paper.pdf)

Most multi agent setups hit the same bottleneck: shared memory. Either every agent stays siloed, or teams burn tokens and cloud spend bolting on heavy infrastructure before they need it.

This 7 page architecture paper documents `bot-memory`, a lightweight, storage agnostic Brain API that gives an autonomous agent fleet shared, typed memory with strict scope isolation, facts with validity dates, a pinned core of standing rules, and an outcome feedback loop, using only the Python standard library and SQLite FTS5.

**Phase 1.5: shipped and verified**
- **Identity and trust:** A separate hashed token for every agent, one scope policy on every route, and server enforced trust levels for external and derived content.
- **Tested:** 82 of 82 automated tests passing on the build host and the server.
- **Measured retrieval:** On a self written 61 question regression benchmark, top 1 accuracy rose from 41 to 59 and top 5 recall from 48 to 61 (49 without writer supplied search terms).
- **Where the gain comes from:** Phase 1 already scored 45 of 61 outside the synonym questions. All 13 top 5 gains are synonym questions, 12 of them needing search terms.
- **Outcome feedback:** Built and tested. Live counters start empty and record agent reported success or failure without a separate verification rubric.
- **Lean live footprint:** About 15 MB of service memory under a 128 MB cap, zero external dependencies in the core server.
- **Safe rollout:** In place, idempotent migration with every existing record preserved, and a snapshot based rollback path.
- **Optional dreaming worker:** Ships switched off until its review gate is run.

**Phase 2: coming soon**
- PostgreSQL with `JSONB` and `pgvector` on the upcoming server upgrade, behind the same API contract. It is designed and not yet shipped.

[Read the full 7 page PDF](./brain-api-architecture-paper.pdf)

### [Project Sentinel: Least Privilege Security Monitoring for a Lean Linux Server](./project-sentinel-architecture-paper.pdf)

Small servers carry real workloads and often get the weakest monitoring. This 6 page architecture paper documents Project Sentinel, a compact read only security watcher built with the Python standard library, SQLite and systemd.

**Tier 1.1: shipped and verified**
- **Least privilege:** The watcher services run unprivileged with an empty capability set. systemd exposure score moved from 8.8 to 1.3 (lower is better).
- **Approved baseline:** 41 files held against a root owned integrity baseline that the watcher account can read but cannot write. Changes stay flagged until approved or reverted.
- **Reverted edits:** File change events in the no network probe catch edits that are put back between polls. This is user space inotify, not kernel tracing.
- **Durable alerts and audit:** A persistent retry outbox and SHA-256 hash chained incidents and logs.
- **Tested:** 64 of 64 automated tests passing on the build host and the server.
- **Posture:** A lightweight CIS inspired check scoring 90 of 100 on the live server.

**Tier 2: coming soon**
- Commercial and multi tenant controls: workload isolation, guardrails as code, egress policy and write only off host telemetry. Planned and not yet shipped.

[Read the full 6 page PDF](./project-sentinel-architecture-paper.pdf)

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

Governing autonomous agents with more agents leaves probabilistic models judging other probabilistic models. This 8 page architecture paper describes the Lean AI Governance Stack, a reference architecture built on one core axiom: probabilistic AI models advise, while deterministic systems and accountable humans enforce.

**Reference architecture: published**
- **Execution funnel:** A Tool Execution Gateway holds every real credential, requests are canonicalized into a `request_digest`, and policy as code fails closed before any model sees the request.
- **Tiered review:** Tier 0 deterministic pass, Tier 1 single spot check, and Tier 2 multi reviewer or human escalation, with advisory reviewers used only when policy requires review.
- **Single use grants:** Signed grants bind approval to the exact canonical request, closing the time of check to time of use (TOCTOU) gap, and every decision is written to an append only accountability ledger.
- **Oversight Committee System Constitution (v1.0):** Ten articles covering advisory authority, prohibitions, human escalation, three gate authorization, six level conflict precedence, evidence independence, change management, kill switches, appeals, and the Oversight Integrity Authority.
- **Standards alignment:** Maps the stack to NIST AI RMF 1.0 and the SI RMF 2.0 draft, the OWASP Top 10 for Agentic Applications 2026 (`ASI01` to `ASI10`), and AIUC-1 (October 2026) reference controls, as design alignment rather than a certification claim.
- **Phased blueprint:** A deterministic core around one high stakes action, an adversarial bypass suite, shadow mode with staging benchmarks, and reviewer expansion earned through evaluations.

[Read the full 8 page PDF](./lean-ai-governance-stack-architecture-paper.pdf)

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
  - **Faithfulness.xyz (`v1.64.0+`, 64+ releases):** [faithfulness.xyz/whats-new](https://faithfulness.xyz/whats-new) (live Bible and Blog search, private verse notes, Monday Night Prayers, and auth lockdown)
  - **Next Hang (`v1.56.0+`, 56+ releases):** [nexthang.xyz/whats-new](https://nexthang.xyz/whats-new) (one time OTP invite sign in and auth lockdown)
  - **Ugh Money Gone (2027 Edition, V5):** [ughmoneygone.com](https://ughmoneygone.com), with physical editions coming soon, [Working Papers](https://ughmoneygone.com/papers), and [Field Notes](https://ughmoneygone.com/notes/)
