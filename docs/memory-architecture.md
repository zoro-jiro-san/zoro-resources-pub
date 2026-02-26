# Zoro Memory Architecture — Detailed Reference

**Status:** Updated 2026-02-26  
This document explains how Zoro collects, organizes, and queries memories—covering the hot/warm/cold layers, QMD semantic search, heartbeat protocols, and safety circuits. It references the tools you provided (QMD + agent infrastructure) and highlights operational practices.

---

## 1. Memory Layers

### Hot Layer
- **Scope:** Last 50 events, immediate recall (tasks, commands, short-lived context)
- **Storage:** In-memory LRU cache plus `memory/hot-cache.json` backup
- **Access speed:** ~1 ms
- **TTL:** 60 minutes
- **Flush:** Every 5 minutes into warm layer
- **Purpose:** Answer follow-up questions without hitting disk

### Warm Layer
- **Scope:** 300–500 durable entries (daily logs, Obsidian notes)
- **Storage:** Obsidian vault (`memory/YYYY-MM-DD.md`), SQLite metadata index
- **Metadata:** `type`, `tags`, `confidence`, `embedding_status`
- **Search:** SQL queries + QMD-based reranks for exact matches (titles, keywords)
- **Re-indexing:** Scheduled `qmd` pipeline runs every 6 hours

### Cold Layer
- **Scope:** Archive of every memory (append-only)
- **Storage:** PostgreSQL/SQLite (production vs local), `memory/archive/*.json`
- **Use Cases:** Compliance, long-term auditing, retrospective analysis
- **Access speed:** 100 ms+ (batch queries)

---

## 2. QMD & Semantic Search
- **Provider:** QMD (Query Memory Database) with hybrid search (BM25 + vectors)
- **Paths:** Configured under `/etc/zoro-memory-qmd.json` (or similar) to load:
  - `MEMORY.md` & `memory/YYYY/MM/DD.md`
  - All files under `/home/tokisaki/.openclaw/workspace/learnings/`
- **Behavior:** QMD returns semantically similar chunks but reranks on keywords when present (titles, IDs)
- **Maintenance:** Rebuild occurs during memory compaction prep (every 6 hours) via `qmd index --path ...`
- **Result:** Agents use the `'qmd` provider when they call `search_memory("topic")` so they get both keyword and semantic matches

---

## 3. Memory Workflow
1. **New memory generated** (task log, decision, error) → appended to `memory/YYYY-MM-DD.md` via write discipline:
   - Log decision + outcome
   - Append mistakes to `learnings/LEARNINGS.md`
   - Flag items for QMD indexing (metadata `pending`)
2. **During compaction:** Pre-compaction flush writes to daily files, QMD reindex, vector database updates
3. **Query resolution:** Memory router consults hot → warm → vector index → cold
   - Example: user asks “What was the last heartbeat issue?” → Hot layer matches or QMD search across daily logs
4. **Safety guard:** Circuit breaker around memory writes (3 retries, cutoff). If writing fails thrice, it escalates alert via Telegram notifier.

---

## 4. Safety & Monitoring
- **Heartbeat monitoring:** `heartbeat.directPolicy` ensures DM vs channel semantics; reminder cron uses `agents.defaults.heartbeat.directPolicy` for clarity
- **QMD & Safety:** When QMD returns flagged content (P90 match < 0.55), the router prompts for confirmation before using it
- **Rate limiting:** Memory writes have built-in `tokenManager` that tracks API calls (primary vs secondary). When a rate limit hits, a `NO_REPLY` is returned and cron logs the warning.

---

## 5. Tooling & Automation
- **Memory Files:** All durable memories live under `/home/tokisaki/.openclaw/workspace/memory/` (daily/log, hot cache, archives)
- **Learning Notes:** `learnings/LEARNINGS.md` _only_ during heartbeat reviews (per policy)
- **Instruments:** `memory-safety-guards.js`, `qmd-reindex.sh`, `run_scrapling_monitor.sh` maintain memory hygiene
- **Instructor link:** The `instructor/` repo references these files so agents learn the workflow before launching tasks

---

## 6. References & Commands
1. Flush memory manually before compaction:
   ```bash
   node memory-safety-guards.js --flush
   ```
2. Trigger QMD rebuild:
   ```bash
   qmd index --path memory/ --rate-limit 100 --chunk-size 200
   ```
3. Read the current daily log:
   ```bash
   cat memory/$(date +%F).md
   ```
4. Monitor hot cache stats:
   ```bash
   jq '.metadata' memory/hot-cache.json
   ```

---

**Link to review:** https://github.com/zoro-jiro-san/zoro-research/blob/main/memory-architecture.md

Let me know when you’ve reviewed it. If you want diagrams or a visual walk-through, I can auto-generate one with `graphviz` or `mermaid` next.#endif