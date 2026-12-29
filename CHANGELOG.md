# Live Product Shipping Logs

Public milestone summary of production web applications built and maintained by Timothy Moore. Full version histories stay live on each product's What's New page.

---

## Two Server Architecture

Dedicated production Linux host plus an isolated staging, off host encrypted backup and external watchdog Linux host.

**Latest Milestones:**
- **Two server production and staging architecture (Dec 26, 2026): Live and verified.** Production runs on a 4 vCPU, 8 GB RAM NVMe host. The former production server became an isolated staging, backup and watchdog host with zero production secrets. Public port 22 is closed on both hosts, administration and daily AES-256 encrypted backups run over a private WireGuard mesh VPN, both hosts use default deny inbound and outbound firewalls, and a 5 minute external watchdog checks production HTTPS health, TLS certificate lifetime, closed production SSH and backup freshness. A full restore drill matched production records byte for byte.

---

## Proof of Control: Agent Lockdown

Plain English breakdown of METR's December 2026 agent control assessment and four newly verified deterministic lockdowns.
Architecture paper: [proof-of-control-agent-lockdown-architecture-paper.pdf](./proof-of-control-agent-lockdown-architecture-paper.pdf)

**Latest Milestones:**
- **Architecture paper and 4 production lockdowns (Dec 27, 2026): Published and verified.** A 5 page styled architecture paper PDF matching the Brain API, Project Sentinel, Lean AI Governance Stack, and Untrusted Context at Scale papers. Pairs each failure mode from METR's December 22, 2026 assessment with plain English Proof of Control defenses, documenting three controls the stack already held plus four new verified lockdowns: scope bound single use grants with server stamped memory provenance, short cadence off host hash chained audit digests, covert loop and timer detection across both hosts, and deterministic diff and deletion integrity receipts.

---

## Untrusted Context at Scale

Indirect prompt injection, agent hijacking, and drift governance in multi agent ecosystems.
Architecture paper: [untrusted-context-at-scale-architecture-paper.pdf](./untrusted-context-at-scale-architecture-paper.pdf)

**Latest Milestones:**
- **Architecture paper (Dec 27, 2026): Published.** A 12 page styled architecture paper PDF, matching the Brain API, Project Sentinel, and Lean AI Governance Stack papers. It reviews indirect prompt injection evidence from 2023 through December 2026, sets out defenses that enforce authority outside the model, and includes a practical checklist for protecting agents, an incident response runbook, and fleet governance for drift. The live stack is referenced lightly through the paper using the public pillars Lean AI Governance, Brain API, and Project Sentinel, at the architectural pattern level only.

---

## Lean AI Governance Stack

Separating advisory AI review from deterministic enforcement.
Architecture paper: [lean-ai-governance-stack-architecture-paper.pdf](./lean-ai-governance-stack-architecture-paper.pdf)

**Latest Milestones:**
- **Phase 1 core reference implementation (Dec 26, 2026): Built and verified.** Machine readable constitution with strict precedence, canonical request digests, payload tamper rejection, single use grant replay rejection, tool call rate caps, untrusted content write blocking and Tier 2 human approval enforcement. 15 of 15 self tests passing. Shadow mode for Tier 0 and Tier 1, with Tier 2 enforced.

---

## Project Sentinel

Read only security watcher for a lean Linux server.
Architecture paper: [project-sentinel-architecture-paper.pdf](./project-sentinel-architecture-paper.pdf)

**Latest Milestones:**
- **SMB Field Report and Live Hardening (Dec 24, 2026): Shipped and verified.** Published the 5 page SMB Security Incident and Hardening Report analyzing 41,736 logged events and 39,202 blocked SSH probes with zero unauthorized logins ([sentinel-smb-security-incident-report-2026-12-24.pdf](./sentinel-smb-security-incident-report-2026-12-24.pdf)). Disabled SSH forwarding, moved `bot-memory` to a locked service account, and reached 100 of 100 baseline posture on the live server.
- **Tier 1.1 (Dec 23, 2026): Read only baseline and reverted edit detection. Shipped and verified.** The approved baseline moved to a root owned file the watcher account cannot write, the no network probe now catches edits reverted between polls, and both watchers run in their own user namespace. 64 of 64 tests passing. systemd exposure score 1.5 to 1.3 on both watchers.
- **Tier 1 (Dec 23, 2026): Hardening. Shipped and verified.** Unprivileged sandboxed services, self monitoring, an approved file baseline, an anti tamper watchdog, a reliable alert outbox, a hash chained audit trail and CIS inspired posture scoring. 46 of 46 tests passing. systemd exposure score 8.8 to 1.5.
- **Tier 2 (Dec 26, 2026): Live on both hosts.** Probe signed file integrity with host encrypted keys, coverage of Python `site-packages/*.pth` startup loaders, an always alert monitor guard, posture refresh on package changes, a pinned component inventory, an AI risk taxonomy and semi active threat memory. 100 of 100 posture and 0 drift on both the production host and the staging, backup and watchdog host.

---

## Brain API (`bot-memory`)

Shared memory service for an autonomous agent fleet.
Architecture paper: [brain-api-architecture-paper.pdf](./brain-api-architecture-paper.pdf)

**Latest Milestones:**
- **Paper revision (Dec 23, 2026):** Added top 1 accuracy (41 to 59 of 61) beside top 5 recall (48 to 61), explained past value scoring, clarified that the outcome loop starts empty and is agent reported, noted the open Phase 2 embedding and ranking decisions, and restored exact citation titles.
- **Phase 1.5 (Dec 23, 2026): Identity, Trust, and Outcome Learning. Shipped and verified.** Added a token identity for every agent, strict scope isolation, server enforced trust levels, facts with validity dates, a pinned core, retrieval logging with outcome feedback, and a review queue for proposed changes. 82 of 82 tests passing. Top 5 recall on a self written benchmark rose from 78.7% to 100% (all gains on synonym questions), and top 1 accuracy from 41 to 59 of 61. About 15 MB of service memory under a 128 MB cap.
- **Phase 2 (Dec 26, 2026): PostgreSQL, `pgvector` and local semantic retrieval. Live in production.** PostgreSQL 18.7 with `pgvector 0.8.1` bound to localhost, local offline embeddings, pre vector scope filtering, hybrid reciprocal rank fusion with abstention, secret redaction, write provenance with automatic quarantine of untrusted external writes, per service tokens and scoped delete. 97 of 97 records migrated with embeddings ready, and all Phase 1.5 routes still working.

---

## Canon

Deterministic scripture verification gate for [faithfulness.xyz](https://faithfulness.xyz).
Architecture paper: [canon-architecture-paper.pdf](./canon-architecture-paper.pdf)

**Latest Milestones:**
- **Architecture paper (Dec 23, 2026):** Canon is now published as a 4 page styled architecture paper PDF, matching the Brain API and Project Sentinel papers.
- **Production verification gate (Dec 2026): Deterministic scripture and transcript checks. Live.** Verifies citations against public domain translations (KJV, WEB, ASV, Darby, Douay-Rheims 1899, Bible in Basic English, Young's Literal Translation), refuses unlicensed copyrighted texts, grades sermon transcripts with hard fail gates, logs verdicts in Postgres (or embedded PGLite) without storing drafts, and generates social review drafts strictly from verified verses.

---

## Faithfulness.xyz (`v1.65.0`)

Free, ad-free public daily devotional and Scripture study web application.
Full live release log: [faithfulness.xyz/whats-new](https://faithfulness.xyz/whats-new)

**Latest Milestones (65+ releases since June 2026):**
- **v1.65.0 (Dec 25, 2026): Christmas Essays, Church Notes & Easier Finding.** Two new Christmas Day essays: "High Above, Still Stooping Low" on Psalm 113:3 and praise that is not tied to the weather of the day. Eight more pieces are now on Essays: "Great and Greatly to Be Praised" (Monday Night Prayer, December 14), "Come In, You Belong" (December 16). Monday Night Prayer is now a weekly series. Six more prayers are scheduled for Monday nights from December 28 through February 1, 2027.
- **Search, Verse Notes, Monday Night Prayers, and Security Hardening (Dec 22 to Dec 24, 2026): Shipped and verified.** Added instant live search with suggestions across all 66 Bible books (`/bible`), full keyword and verse search on the Blog (`/blog`), private verse notes inside the Bible reader, and a six week scheduled rotation of Monday Night Prayers (Dec 28, 2026 through Feb 1, 2027). Cleaned up dependencies (including Zod 4) and locked down public auth signup and unused OAuth endpoints.
- **v1.64.0 (Dec 20, 2026): Library Expansion and Illustrated Reader.** Published *Live Life How God Meant It: Kids' Edition* (eight illustrated graphic study stories, mobile and desktop page reader, plain-text option, and printable PDF with a seven-day challenge), plus a preview of the upcoming adult novel.
- **v1.63.0 (Dec 13, 2026): Dedicated Knowledge Backend for Lum, Voice Chat, and Renewed Daily Spark.** Connected Ask Lum to a private knowledge server holding every devotion, essay, topic, 120 Biblical Virtues, and Spark card, synced daily at 9:00 AM PT with graceful fallback. Added optional voice conversation inside Chat with Lum, renewed Spark the Lamp with 60 Biblical Virtues paired with verbatim World English Bible verses, upgraded the Bible reader chapter routing and multi-part Read Aloud, and expanded Lum's seasonal wardrobe to 22 outfits.
- **Core Platform (v1.0.0 to v1.62.0):** Built morning, midday, and evening devotionals on a 90-day cycle, Community Prayer Wall, reading plans, essays, quick Bible studies, SEO and structured metadata, and a privacy-first no-sign-in architecture.

---

## Next Hang (`v1.56.0`)

Private, invite-only Las Vegas social club web application with event hangs, RSVPs, passes, crew messaging, and host/admin tooling.
Full live release log: [nexthang.xyz/whats-new](https://nexthang.xyz/whats-new)

**Q4 2026 Live Traction Snapshot (as published on nexthang.xyz/whats-new):**
- **Members and Conversion:** 26 vouched members across 2 active crews, 74.3% invite-code conversion (26 of 35 codes used), 98% organic intake (13 of 15 code requests approved).
- **Engagement:** 99% mobile usage, 54 passes claimed, 161 curated hangs (capacity capped at 30), 60 DMs, 16 Lounge messages, 53 hype photos, and 25 game sessions.
- **Traffic (Nov 1 to Nov 27, 2026):** 331 visits, 1,212 page views, 23% bounce rate, and 51s average session duration.

**Latest Milestones (56+ releases since June 2026):**
- **One Time OTP Auth Hardening (Dec 24, 2026): Shipped and verified.** Replaced password return on invite code entry with one time verification token sign in and rate limiting, disabled direct public signup endpoints, and verified the closure with outside in bypass retesting.
- **v1.56.0 (Dec 13, 2026): Shared Dining Directory.** Added in-app Add Spot workflows for hosts and admins inside Reserve a Table with shared persistence, walk-in labeling, and faster Memories feed access.
- **v1.55.0 (Dec 12, 2026): Reserve a Table.** Launched a curated Las Vegas restaurant directory with cuisine filters, group dining notes, and external booking links.
- **v1.54.0 and v1.53.0 (Dec 11 to Dec 12, 2026): Self-Hosted Infrastructure and Email Relay.** Migrated background infrastructure to a dedicated virtual private server to reduce AI credit overhead, routed email delivery through an HTTPS relay with automated welcome emails and resend tracking, and shipped Promote Your Event plus sponsor logo uploads.
- **v1.52.0 and v1.51.0 (Dec 5, 2026): Admin Operations and Crew Targeting.** Added tabbed admin workflows (Inbox, Hangs, Members and Crews, Overview), collapsible archive sections, and crew-scoped hang publishing.
- **Core Platform (v1.0.0 to v1.50.0):** Built invite-code onboarding, 21+ age gating, realtime Lounge chat, 1:1 DMs, self-hosted Web Push (VAPID), XP and 10-tier leaderboards, photo drops, polls, and hardened role isolation with row-level security.

---

## Ugh Money Gone

Personal finance guide site by Timothy Moore, home of the free ebook *UGH Money Gone* (2027 Edition, V5; 12 chapters plus 2 bonus chapters), an upcoming physical collection, the Working Papers research series, and the Field Notes articles.
Live site: [ughmoneygone.com](https://ughmoneygone.com)

**Working Papers:** [ughmoneygone.com/papers](https://ughmoneygone.com/papers)
- **[WP-002: The Fractured Ladder](https://ughmoneygone.com/papers/the-fractured-ladder)** (issued Dec 23, 2026). *Homelessness, Housing and Fentanyl in America's Richest Cities.* 14 pages. Why the richest coastal cities have so many people with no home: the lower rungs of the housing ladder were removed, and fentanyl made the fall far more deadly. [Read online](https://ughmoneygone.com/papers/the-fractured-ladder/read)
- **[WP-001: Running Out of Money in the Richest Nation](https://ughmoneygone.com/papers/running-out-of-money-in-the-richest-nation)** (issued Nov 27, 2026). *Bankruptcy, Debt-Based Money and the AI Shock.* A 36 page working paper on household bankruptcy, debt based money and the AI shock to jobs, including a calibrated scenario model of how AI displacement could add to consumer bankruptcy filings over a decade. [Read online](https://ughmoneygone.com/papers/running-out-of-money-in-the-richest-nation/read)

**Field Notes:** [ughmoneygone.com/notes/](https://ughmoneygone.com/notes/)
- **[FN-003: Two AI Security Stories Everyone Is Mixing Up: The Immediate Fraud Risk and the Long-Term Encryption Shift](https://ughmoneygone.com/notes/two-ai-security-stories-fraud-risk-encryption-shift)** (Dec 11, 2026). Unemployment system fraud, rising cybercrime and the encryption headlines behind recent market reactions, with the practical steps that protect people now.
- **[FN-002: Proof of Control: AI, Quantum Computing and the Cryptographic Foundations of Money](https://ughmoneygone.com/notes/proof-of-control-ai-quantum-bitcoin)** (Dec 4, 2026). Why the December 3 quantum sell-off matters, and why Bitcoin's hardest upgrade is political.
- **[FN-001: Bitcoin Fell 26%. Digital Credit Fell 6 to 15%. Here's Why, and Here's the Catch.](https://ughmoneygone.com/notes/bitcoin-crashed-boring-stuff-barely-blinked)** (Nov 29, 2026). Bitcoin's November decline versus crypto backed preferred stock: yields, price support, seniority and the risks behind digital credit.

**Latest Milestones:**
- **2027 Edition (V5) and Physical Editions Coming Soon (Dec 24, 2026): Live.** Shipped the updated 2027 Edition (V5) ebook across `/download` and `/read`, and added the Coming Soon showcase for the hard copy print edition, 54 card playing deck (52 tips plus 2 jokers), personal finance flashcard deck, and complete bundle.
- **WP-002 (Dec 23, 2026): Working Paper published.** The Fractured Ladder.
- **FN-003 (Dec 11, 2026): AI security Field Note published.** Distinguishes the immediate fraud risk from the long term encryption shift.
- **FN-002 (Dec 4, 2026): Proof of Control published.** Examines AI, quantum computing and the cryptographic foundations of money.
- **FN-001 and Field Notes launch (Nov 29, 2026): Field Notes series opened.** First note compares Bitcoin's November drop with digital credit products.
- **WP-001 (Nov 27, 2026): Working Papers series opened.** First working paper, 36 pages, released with an online reader and PDF.
