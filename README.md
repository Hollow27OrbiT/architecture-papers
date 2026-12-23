# Architecture Papers

Public engineering architecture papers, system design write-ups, and production shipping logs by Timothy Moore.

## Papers

### [Brain API (`bot-memory`): Scope First Multi Agent Memory Architecture](./brain-api-architecture-paper.pdf)

Most multi agent setups hit the same bottleneck: shared memory. Either every agent stays siloed, or teams burn tokens and cloud spend bolting on heavy infrastructure before they need it.

This 6 page architecture paper documents `bot-memory`, a lightweight, storage agnostic Brain API that gives an autonomous agent fleet shared, typed memory with strict scope isolation, facts with validity dates, a pinned core of standing rules, and learning from task outcomes, using only the Python standard library and SQLite FTS5.

**Phase 1.5: shipped and verified**
- **Identity and trust:** A separate hashed token for every agent, one scope policy on every route, and server enforced trust levels for external and derived content.
- **Tested:** 82 of 82 automated tests passing on the build host and the server.
- **Measured retrieval:** Top 5 recall of 100% (61 of 61) on a self written regression benchmark, up from 78.7% in Phase 1. Without writer supplied search terms the result is 80.3%, so read 100% as a ceiling, not a forecast.
- **Lean live footprint:** About 15 MB of service memory under a 128 MB cap, zero external dependencies in the core server.
- **Safe rollout:** In place, idempotent migration with every existing record preserved, and a snapshot based rollback path.
- **Optional dreaming worker:** Ships switched off until its review gate is run.

**Phase 2: coming soon**
- PostgreSQL with `JSONB` and `pgvector` on the upcoming server upgrade, behind the same API contract. It is designed and not yet shipped.

[Read the full 6 page PDF](./brain-api-architecture-paper.pdf)

## Production Shipping Logs

Live shipping milestones and traction across production web applications:
- **[Live Product Shipping Logs (`CHANGELOG.md`)](./CHANGELOG.md)**
  - **Faithfulness.xyz (`v1.64.0`, 64+ releases):** [faithfulness.xyz/whats-new](https://faithfulness.xyz/whats-new)
  - **Next Hang (`v1.56.0`, 56 releases):** [nexthang.xyz/whats-new](https://nexthang.xyz/whats-new)
