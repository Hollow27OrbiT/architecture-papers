# Architecture Papers

Public engineering architecture papers, system design write-ups, and production shipping logs by Timothy Moore.

## Papers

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

## Production Shipping Logs

Live shipping milestones and traction across production web applications:
- **[Live Product Shipping Logs (`CHANGELOG.md`)](./CHANGELOG.md)**
  - **Faithfulness.xyz (`v1.64.0`, 64+ releases):** [faithfulness.xyz/whats-new](https://faithfulness.xyz/whats-new)
  - **Next Hang (`v1.56.0`, 56 releases):** [nexthang.xyz/whats-new](https://nexthang.xyz/whats-new)
