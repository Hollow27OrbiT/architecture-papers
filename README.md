# Architecture Papers

Public engineering architecture papers, system design write-ups, and production shipping logs by Timothy Moore.

## Papers

### [Brain API (`bot-memory`): A Storage-Agnostic Shared Memory Service for Autonomous Agent Fleets](./brain-api-architecture-paper.pdf)

Most multi-agent setups hit the same bottleneck: shared memory. Either every agent stays siloed, or teams burn tokens and cloud spend bolting on heavy infrastructure before they need it.

This 5-page architecture paper documents `bot-memory`, a lightweight, storage-agnostic Brain API built to give an autonomous multi-agent fleet shared episodic memory, typed records, three-dimensional scoping, metadata filtering, and blended relevance ranking with zero external runtime dependencies.

**Verified Phase 1 Highlights:**
- **Four-layer architecture:** Autonomous agents and web applications talk to an authenticated loopback-only HTTP API backed by an 11-method `StorageBackend` contract.
- **Lean live footprint:** Runs in approximately 12 MB of RAM under a 128 MB service cap using only the Python standard library and SQLite FTS5, with 53 of 53 automated tests passing (100% pass rate).
- **Structured retrieval:** Seven typed record classes, three-dimensional scoping (`project`, `agent_id`, `thread_id`), SODA-style metadata filter operators, and blended relevance ranking (BM25 text match, 30-day recency decay, importance, logarithmic access feedback, and thread boost).
- **Zero-idle-cost maintenance:** SHA-256 deduplication, atomic supersede chains, dry-run archival purge, and nightly WAL/FTS maintenance with zero external model calls.
- **Clean Phase 2 scaling path:** Swaps from SQLite FTS5 to PostgreSQL, `JSONB`, and `pgvector` behind the exact same API contract with zero agent rewrites.

[Read the full 5-page PDF](./brain-api-architecture-paper.pdf)

## Production Shipping Logs

Live shipping milestones and traction across production web applications:
- **[Live Product Shipping Logs (`CHANGELOG.md`)](./CHANGELOG.md)**
  - **Faithfulness.xyz (`v1.64.0`, 64+ releases):** [faithfulness.xyz/whats-new](https://faithfulness.xyz/whats-new)
  - **Next Hang (`v1.56.0`, 56 releases):** [nexthang.xyz/whats-new](https://nexthang.xyz/whats-new)
