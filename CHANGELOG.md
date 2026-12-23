# Live Product Shipping Logs

Public milestone summary of production web applications built and maintained by Timothy Moore. Full version histories stay live on each product's What's New page.

---

## Project Sentinel

Read only security watcher for a lean Linux server.
Architecture paper: [project-sentinel-architecture-paper.pdf](./project-sentinel-architecture-paper.pdf)

**Latest Milestones:**
- **Tier 1.1 (Dec 23, 2026): Read only baseline and reverted edit detection. Shipped and verified.** The approved baseline moved to a root owned file the watcher account cannot write, the no network probe now catches edits reverted between polls, and both watchers run in their own user namespace. 64 of 64 tests passing. systemd exposure score 1.5 to 1.3 on both watchers.
- **Tier 1 (Dec 23, 2026): Hardening. Shipped and verified.** Unprivileged sandboxed services, self monitoring, an approved file baseline, an anti tamper watchdog, a reliable alert outbox, a hash chained audit trail and CIS inspired posture scoring. 46 of 46 tests passing. systemd exposure score 8.8 to 1.5.
- **Tier 2 (coming soon): Commercial and multi tenant.** Workload isolation, guardrails as code, egress policy and write only off host telemetry.

---

## Brain API (`bot-memory`)

Shared memory service for an autonomous agent fleet.
Architecture paper: [brain-api-architecture-paper.pdf](./brain-api-architecture-paper.pdf)

**Latest Milestones:**
- **Paper revision (Dec 23, 2026):** Added top 1 accuracy (41 to 59 of 61) beside top 5 recall (48 to 61), explained past value scoring, clarified that the outcome loop starts empty and is agent reported, noted the open Phase 2 embedding and ranking decisions, and restored exact citation titles.
- **Phase 1.5 (Dec 23, 2026): Identity, Trust, and Outcome Learning. Shipped and verified.** Added a token identity for every agent, strict scope isolation, server enforced trust levels, facts with validity dates, a pinned core, retrieval logging with outcome feedback, and a review queue for proposed changes. 82 of 82 tests passing. Top 5 recall on a self written benchmark rose from 78.7% to 100% (all gains on synonym questions), and top 1 accuracy from 41 to 59 of 61. About 15 MB of service memory under a 128 MB cap.
- **Phase 2 (coming soon): PostgreSQL and `pgvector`.** Semantic retrieval behind the same API contract, planned for the upcoming server upgrade.

---

## Faithfulness.xyz (`v1.64.0`)

Free, ad-free public daily devotional and Scripture study web application.
Full live release log: [faithfulness.xyz/whats-new](https://faithfulness.xyz/whats-new)

**Latest Milestones (64+ releases since June 2026):**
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

**Latest Milestones (56 releases since June 2026):**
- **v1.56.0 (Dec 13, 2026): Shared Dining Directory.** Added in-app Add Spot workflows for hosts and admins inside Reserve a Table with shared persistence, walk-in labeling, and faster Memories feed access.
- **v1.55.0 (Dec 12, 2026): Reserve a Table.** Launched a curated Las Vegas restaurant directory with cuisine filters, group dining notes, and external booking links.
- **v1.54.0 and v1.53.0 (Dec 11 to Dec 12, 2026): Self-Hosted Infrastructure and Email Relay.** Migrated background infrastructure to a dedicated virtual private server to reduce AI credit overhead, routed email delivery through an HTTPS relay with automated welcome emails and resend tracking, and shipped Promote Your Event plus sponsor logo uploads.
- **v1.52.0 and v1.51.0 (Dec 5, 2026): Admin Operations and Crew Targeting.** Added tabbed admin workflows (Inbox, Hangs, Members and Crews, Overview), collapsible archive sections, and crew-scoped hang publishing.
- **Core Platform (v1.0.0 to v1.50.0):** Built invite-code onboarding, 21+ age gating, realtime Lounge chat, 1:1 DMs, self-hosted Web Push (VAPID), XP and 10-tier leaderboards, photo drops, polls, and hardened role isolation with row-level security.
