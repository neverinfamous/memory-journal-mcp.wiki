# Performance

> [!TIP]
> **Value Proposition:** Memory Journal delivers sub-second project memory retrieval. It ensures your AI workflow remains exceptionally fast and highly responsive, providing deep historical context without the latency penalty.

Optimization strategies and best practices for Memory Journal MCP Server.

**Design Philosophy:** Fast context retrieval is critical for AI workflows. Memory Journal is optimized for sub-second query response times, enabling AI to access project history without noticeable latency.

---

## Performance Overview

Memory Journal achieves:

- **`<1s` server startup readiness** (non-blocking background embedding model warmup)
- **~0.6–1.3ms entry creation** (~1,974 ops/sec native [`0.78ms` p75, `1.33ms` mean], **~2,145 ops/sec** [`0.60ms` p75, `0.97ms` mean] through full MCP tool pipeline)
- **~3.1ms full-text search** (~343 ops/sec native FTS5 BM25 + batch importance hydration; ~1.89ms / ~594 ops/sec via MCP rotating-term dispatch)
- **~1.9ms vector k-NN search** across 1,000 indexed entries (~572 ops/sec after one-time model load; <100ms end-to-end with embedding generation)
- **~3.1–4.2ms warm Code Mode worker dispatch** (**~353 ops/sec** end-to-end scalar execution, **~268 ops/sec** / `4.23ms` RPC dispatch, **~118 ops/sec** 4x concurrent burst; **~4.59M ops/sec** warm bundle cache)
- **Engineered for consistent asynchronous performance and stable execution latency.**

---

## Startup Performance

### Non-Blocking Background Warmup

**Problem (early versions):**

- Startup time: 14 seconds
- ML dependencies loaded synchronously on the main thread during startup

**Solution:**

- **Non-Blocking Background Warmup**: Server startup returns in `<1s` while `VectorSearchManager.initialize()` warms up the ONNX embedding model (`Xenova/all-MiniLM-L6-v2`, `dtype: 'fp32'`) asynchronously in the background
- If a semantic search arrives before background warmup finishes, it awaits the shared `initializationPromise` rather than triggering duplicate loads

### Modular Architecture

**TypeScript architecture:**

- Modular TypeScript codebase with clear separation of concerns
- Handler layer, manager layer, and database layer
- Each module focused on a single responsibility

**Performance Impact:**

- ✅ **No degradation** - All async operations preserved
- ✅ **Sub-second startup** - `<1s` server readiness with non-blocking background model warmup
- ✅ **No overhead** from modularization
- ✅ **Better maintainability** - Easy to optimize specific components
- ✅ **Full TypeScript strict mode** - Zero type errors

The modular architecture makes it easier to identify and optimize performance bottlenecks!

**Implementation (TypeScript):**

```typescript
// Non-blocking background initialization with shared promise deduplication
public async initialize(): Promise<void> {
  if ((this.dbAdapter as unknown) == null) {
    throw new Error('Vector database not available');
  }

  if (this.initializationPromise) {
    return this.initializationPromise;
  }

  this.initializationPromise = this._initialize().catch((error: unknown) => {
    this.initializationPromise = null;
    throw error;
  });
  return this.initializationPromise;
}
```

**Timeline:**

- Server startup: `<1s` (non-blocking; `VectorSearchManager.initialize()` runs in background)
- Background ONNX model warmup (`Xenova/all-MiniLM-L6-v2`, `dtype: 'fp32'`): ~2–5s asynchronously
- Post-boot v1→v2 vector format upgrade check (15s after startup settles, non-blocking): small corpora (`<= 1,000` entries) auto-upgrade in the background; large corpora opt into throttled (50ms/batch) upgrades via `--auto-upgrade-vectors` / `AUTO_UPGRADE_VECTORS` / `autoUpgradeVectors`
- Semantic searches after warmup: <100ms end-to-end (~1.87ms `sqlite-vec` k-NN lookup + batch hydration across 1,000 entries)

---

## Database Performance

### SQLite Optimization

Memory Journal uses optimal SQLite settings:

```sql
-- better-sqlite3 uses native file-based database with WAL mode
PRAGMA journal_mode = WAL;           -- Write-Ahead Logging for concurrent reads
PRAGMA synchronous = NORMAL;         -- Balanced durability/performance
PRAGMA foreign_keys = ON;
PRAGMA trusted_schema = OFF;         -- Disable untrusted schema/trigger extensions
PRAGMA busy_timeout = 5000;          -- 5s wait for concurrent locks
PRAGMA cache_size = -64000;          -- 64MB page cache in RAM
PRAGMA temp_store = MEMORY;          -- Keep temporary B-trees in RAM
PRAGMA mmap_size = 268435456;        -- 256MB memory-mapped I/O (applied when unencrypted / non-SQLCipher)
```

**Benefits:**

- WAL mode: Concurrent readers with single writer
- Native file-based: Direct disk access for reliable persistence
- Efficient I/O for queries

---

### Indexing Strategy

**Indexes created:**

```sql
-- Entry lookups (core + active-partition partial covering indexes, migrations 001–030)
CREATE INDEX idx_memory_journal_deleted ON memory_journal(deleted_at);
CREATE INDEX idx_memory_journal_recent ON memory_journal(deleted_at, timestamp DESC, id DESC);
CREATE INDEX idx_memory_journal_type_timestamp ON memory_journal(entry_type, timestamp DESC, id DESC) WHERE deleted_at IS NULL;
CREATE INDEX idx_memory_journal_project_recent ON memory_journal(project_number, timestamp DESC, id DESC) WHERE deleted_at IS NULL AND project_number IS NOT NULL;
CREATE INDEX idx_memory_journal_issue_ws_recent ON memory_journal(issue_number, workspace_id, timestamp DESC, id DESC) WHERE deleted_at IS NULL AND issue_number IS NOT NULL;
CREATE INDEX idx_memory_journal_pr_ws_recent ON memory_journal(pr_number, workspace_id, timestamp DESC, id DESC) WHERE deleted_at IS NULL AND pr_number IS NOT NULL;
CREATE INDEX idx_memory_journal_ws_validation ON memory_journal(workspace_id, validation_status, timestamp DESC, id DESC) WHERE deleted_at IS NULL AND validation_status != 'none';

-- Tag lookups
CREATE INDEX idx_tags_lower_name ON tags(LOWER(name), id);
CREATE INDEX idx_entry_tags_tag_entry ON entry_tags(tag_id, entry_id);

-- Relationship & anchor signal lookups (including Migration 028 partial covering indexes)
CREATE INDEX idx_relationships_from ON relationships(from_entry_id);
CREATE INDEX idx_relationships_to ON relationships(to_entry_id);
CREATE INDEX idx_relationships_created_at ON relationships(created_at DESC, id DESC, from_entry_id, to_entry_id);
CREATE INDEX idx_relationships_blocked_by ON relationships(created_at DESC, id DESC, from_entry_id, to_entry_id) WHERE relationship_type = 'blocked_by';
CREATE INDEX idx_entry_anchors_stale ON entry_anchors(entry_id DESC) WHERE status = 'stale';

-- Composite & partial indexes for active workspace, project, workflow, validation, revision, and code anchor queries (migrations 005–030)
CREATE INDEX idx_memory_journal_ws_active_recent
  ON memory_journal(workspace_id, timestamp DESC, id DESC)
  WHERE deleted_at IS NULL AND is_archived = 0;
CREATE INDEX idx_memory_journal_ws_recent
  ON memory_journal(workspace_id, timestamp DESC, id DESC)
  WHERE deleted_at IS NULL;
CREATE INDEX idx_memory_journal_ws_proj_recent
  ON memory_journal(workspace_id, project_number, timestamp DESC, id DESC)
  WHERE deleted_at IS NULL;
CREATE INDEX idx_memory_journal_workflow
  ON memory_journal(workflow_run_id, workspace_id, timestamp DESC, id DESC)
  WHERE deleted_at IS NULL AND workflow_run_id IS NOT NULL;
CREATE INDEX idx_entry_revisions_entry_id ON entry_revisions(entry_id, revision_number DESC);
CREATE INDEX idx_entry_anchors_path_entry ON entry_anchors(anchor_path, entry_id);
CREATE INDEX idx_entry_anchors_entry_status_path ON entry_anchors(entry_id, status, anchor_path);
```

**Query optimization:**

- All queries use appropriate indexes
- No full table scans (except ANALYZE)
- Covering indexes where possible

---

### Full-Text Search Performance

**Full-text search speed:**

| Entries | Search Time |
| ------- | ----------- |
| 100     | <5ms        |
| 1,000   | <10ms       |
| 10,000  | <50ms       |
| 100,000 | <200ms      |

**Optimization:**

- FTS5 (`fts_content`) BM25 ranking with compact `detail=none` `fts_trigram` (unescaped `fts.content LIKE ?`, `INDEX 32:L0` / `0:L0`, ~8.6× smaller index than `detail=full`, ~2× faster `createEntry` writes, paired with exact `ESCAPE '\'` token verification) and `fts_relaxed` multi-term OR fallback
- Structural filter indexes (`idx_entry_anchors_path_entry`, `idx_entry_anchors_entry_status_path`, `idx_memory_journal_ws_validation`) keep `anchor_path` prefix queries (`~0.9–1.0ms`) and batched 1-hop neighbor hydration (`~1.2–1.5ms` for 20 entries) sub-millisecond to low single-digit milliseconds
- Proportional KNN over-fetching on selective workspace/project filters (`~3.6ms` at 2% selectivity) and length-sorted ONNX micro-batching (`MAX_ONNX_CHUNK_BATCH = 32`, `MAX_CHUNKS_PER_ENTRY = 6`, `HEAD_CHUNK_WEIGHT = 1.5`) for head-weighted chunk-pooled long-entry embeddings
- Query term escaping for safe search, result limits (default 10), and `LIKE` fallback only for punctuation-only or `< 3`-char zero-hit queries

---

## Transaction Management

### Single Connection Pattern

**Anti-pattern (causes locking):**

```typescript
function updateEntry(...) {
  const db1 = getDb();
  db1.prepare("UPDATE memory_journal ...").run(...);
  // Nested connection - causes lock!
  autoCreateTags(tags); // Opens separate db handle
}
```

**Correct pattern (`better-sqlite3` synchronous transaction):**

```typescript
function updateEntry(...) {
  const db = getDb();
  const tx = db.transaction(() => {
    db.prepare("UPDATE memory_journal ...").run(...);
    // Use same synchronous connection inside transaction
    db.prepare("INSERT OR IGNORE INTO tags ...").run(...);
  });
  tx();
  // No nested connections = no locks
}
```

**Benefits:**

- No database locking
- Atomic transactions
- Better concurrency

---

### Thread-Safe Tag Creation

**Prepared-statement & chunked lookup pattern (`TagsManager.linkTagsToEntry()`):**

```typescript
// Inside runImmediateWriteTx(db, ...) (or active tx): reuse a single prepared statement per tag
const insertTagStmt = db.prepare(
  "INSERT OR IGNORE INTO tags (name, usage_count) VALUES (?, 0)",
);
for (const tag of uniqueTags) {
  insertTagStmt.run(tag);
}

// Chunked IN (...) lookup via bucketInParams() stays within SQLite parameter limits
const tagIds: number[] = [];
for (const { placeholders, params } of bucketInParams(uniqueTags)) {
  const rows = db
    .prepare(`SELECT id FROM tags WHERE name IN (${placeholders})`)
    .all(...params);
  for (const row of rows) tagIds.push(row.id);
}
```

**Benefits:**

- Single prepared `INSERT OR IGNORE INTO tags (name, usage_count) VALUES (?, 0)` reused inside an immediate write transaction (`runImmediateWriteTx`), paired with `bucketInParams`-chunked `SELECT id FROM tags WHERE name IN (...)` lookups
- No duplicates, no parameter-limit overflows, no conflicts
- Multiple entries creating the same tag handled atomically

---

## Search Performance

### Full-Text Search (FTS5)

**Fastest option:**

- better-sqlite3 native file-based database
- FTS5 with BM25 ranking
- No external dependencies

**Best practices:**

```javascript
// Use specific terms
search_entries({ query: "lazy loading pattern" }); // Fast

// Avoid overly broad
search_entries({ query: "a" }); // Slow (too many matches)

// Use limits
search_entries({ query: "optimization", limit: 10 }); // Fast
```

---

### Date Range Search

**Very fast:**

- Indexed by timestamp
- Simple range query
- ~5ms typical

**Best practices:**

```javascript
// Reasonable ranges
search_by_date_range({
  start_date: "2025-10-01",
  end_date: "2025-10-31", // 1 month
});

// Add filters for large ranges
search_by_date_range({
  start_date: "2025-01-01",
  end_date: "2025-12-31", // 1 year
  tags: ["performance"], // Filter!
});
```

---

### Semantic Search

**Performance characteristics:**

| Operation                 | Time         |
| ------------------------- | ------------ |
| First search (model load) | ~5s          |
| Generate embedding        | 50-100ms     |
| sqlite-vec k-NN search    | ~1.87ms (1,000 rows + hydration) |
| Fetch entries & hydrate   | ~2-5ms       |
| **Total (subsequent)**    | **~55-110ms** (or **~1.87ms** for pre-computed/entry-ID vector lookup) |

**Optimization:**

- Model cached after first load
- sqlite-vec index in SQLite database
- Batch entry fetching

**Best practices:**

```javascript
// Use reasonable limits
semantic_search({ query: "...", limit: 10 }); // Fast

// A higher threshold drops rows after k-NN (default 0.25). It does not shrink the SQLite k-NN.
// limit default is 10, maximum 500.
semantic_search({
  query: "...",
  similarity_threshold: 0.5,
});
```

---

## Visualization Performance

### Mermaid Generation

**Performance:**

- Entry-centric (depth 2): <100ms
- Tag-based (20 entries): <50ms
- Recursive CTE: efficient graph traversal

**Best practices:**

```javascript
// Reasonable depth
visualize_relationships({ entry_id: 42, depth: 2 }); // Good

// Reasonable limits
visualize_relationships({ tags: ["feature"], limit: 20 }); // Good

// Avoid huge graphs
visualize_relationships({ depth: 3, limit: 500 }); // Max allowed values; slow to render
```

---

## Memory Usage

### Typical Memory Footprint

**Minimal (no semantic search):**

- Server: 20-30 MB
- SQLite cache: 64 MB
- **Total: ~100 MB**

**With semantic search:**

- Server: 20-30 MB
- SQLite cache: 64 MB
- Model: 80-100 MB
- sqlite-vec index: 1-10 MB (depends on entries)
- **Total: ~200 MB**

---

## Scaling Considerations

> [!TIP]
> For a detailed breakdown of database growth rates, RAM usage overhead, and exact size estimates, see the **[Capacity Planning](Capacity-Planning)** guide.


### Small Journal (<1000 entries)

**Performance:**

- All operations <50ms
- Startup: `<1s` (with background embedding warmup)
- No optimization needed

---

### Medium Journal (1000-10000 entries)

**Performance:**

- Full-text search: <50ms
- Semantic search: <200ms
- Startup: `<1s` (with background embedding warmup)

**Recommendations:**

- Use search filters (tags, dates)
- Limit visualization size
- Regular ANALYZE (monthly)

---

### Large Journal (>10000 entries)

**Performance:**

- Full-text search: <200ms
- Semantic search: <500ms
- Startup: `<1s` (with background embedding warmup)

**Recommendations:**

- Archive old entries
- Use specific search queries
- Raise `similarity_threshold` to drop rows after k-NN (default 0.25). It does not shrink the SQLite k-NN. `limit` default is 10, maximum 500.
- Consider database partitioning

---

## Token Efficiency

### Tool Filtering

Reduce context window consumption by disabling unused tool groups or using presets like `essential` or `codemode` (can also be configured via `"toolFilter"` in `memory-journal.config.json`; always use `MEMORY_JOURNAL_MCP_TOOL_FILTER` rather than `TOOL_FILTER` to ensure startup filtering takes effect):

```bash
MEMORY_JOURNAL_MCP_TOOL_FILTER="-search,-analytics,-relationships,-io,-admin,-github,-git,-backup,-team"
# Or use built-in presets:
MEMORY_JOURNAL_MCP_TOOL_FILTER="essential" # or "codemode"
```

**Token savings:** From the full tool set (full baseline token footprint), filtering can save up to **~98%** with `codemode` or **~85–90%** with `essential` / `starter` by exposing only core workflows. Excluding unused domain groups such as `-github` or `-admin,-github,-team` also provides substantial token savings with zero impact on core journaling operations.

**Learn More:**

- **[Tools Reference](Tools)** - Complete guide to all available tools
- **[Tool Filtering](Tool-Filtering)** - Reduce token usage by up to 90%
- **[Prompts Guide](Prompts)** - All available workflow prompts
- **Better tool selection** - AI makes better choices with fewer options

**[Complete Tool Filtering Guide →](Tool-Filtering)**

---

## Optimization Tips

### For Faster Searches

**1. Use specific queries:**

```javascript
// Good
search_entries({ query: "lazy loading pattern" });

// Poor
search_entries({ query: "loading" });
```

**2. Filter early:**

```javascript
// Good
search_entries({
  query: "optimization",
  is_personal: false, // Reduces search space
});
```

**3. Use appropriate limits:**

```javascript
// Default 10 is good
search_entries({ query: "...", limit: 10 });

// Only increase if needed
search_entries({ query: "...", limit: 50 }); // Slower
```

---

### For Faster Entry Creation

**1. Omit external GitHub URL resolution when offline:**

```javascript
create_entry({
  content: "Note",
  // Omitting issue_number / pr_number skips GitHub URL resolution
});
```

**2. Tag batching is automatic:**

Currently, `linkTagsToEntry` batches all tag inserts and lookups internally. No user action needed — passing multiple tags is already optimized.

**3. Use Batch Operations:**

When creating, updating, or deleting multiple entries, use the batch operations tools instead of calling the individual tool multiple times in sequence.

```javascript
// Good (1 execution)
batch_create_entries({ entries: [...] });

// Poor (50 executions)
for (const entry of entries) {
  create_entry(entry);
}
```

Available tools: `batch_create_entries`, `batch_update_entries`, `batch_delete_entries`, `team_batch_create_entries`, `team_batch_update_entries`, `team_batch_delete_entries`.

---

### For Faster Visualization

**1. Use appropriate depth:**

```javascript
// Good balance
visualize_relationships({ entry_id: 42, depth: 2 });

// Only use depth 3 if necessary
visualize_relationships({ entry_id: 42, depth: 3 }); // Slower
```

**2. Limit graph size:**

```javascript
visualize_relationships({
  tags: ["feature"],
  limit: 20, // Sweet spot
});
```

---

## Benchmarks

Memory Journal is designed for extremely low overhead during AI task execution. We include a sequential `vitest bench --run --no-file-parallelism` suite (24 benchmarks across core SQLite, MCP server dispatch, Code Mode sandbox, and 1,000-entry vector search suites, running with zero Vitest module export-getter warnings) to maintain these baseline guarantees:

| Suite | Benchmark | Throughput (ops/sec) | Mean Latency | Notes |
| --- | --- | ---: | ---: | --- |
| `sqlite-adapter.bench.ts` | `calculateImportance` | **~4,194 Hz** | **0.27 ms** | 256-entry LRU prepared statement cache + scoped stats hydration |
| `sqlite-adapter.bench.ts` | `updateEntry` | **~4,404 Hz** | **0.55 ms** | Narrow pre-update existence & version check + `inTransaction` guard (`0.32 ms` p75) |
| `sqlite-adapter.bench.ts` | `getRecentEntries (limit 50)` | **~2,676 Hz** | **0.43 ms** | Composite index + batch tag hydration (post-seed `ANALYZE`) |
| `sqlite-adapter.bench.ts` | `getRecentEntries (scoped workspace + project)` | **~2,757 Hz** | **0.41 ms** | Covering `idx_memory_journal_ws_proj_recent` index |
| `sqlite-adapter.bench.ts` | `getEntriesByIds (batch 50)` | **~2,577 Hz** | **0.45 ms** | Chunked `IN (...)` batch hydration |
| `sqlite-adapter.bench.ts` | `createEntry` | **~1,974 Hz** | **1.33 ms** | `inTransaction` guard + static `INSERT` SQL + batched tag insert (`0.78 ms` p75) |
| `sqlite-adapter.bench.ts` | `searchEntries (content match)` | **~343 Hz** | **3.11 ms** | FTS5 `CROSS JOIN` outer loop + post-`LIMIT` importance hydration |
| `mcp-server.bench.ts` | `getTools` | **~8.87M Hz** | **0.0001 ms** | Cached O(1) tool definition list |
| `mcp-server.bench.ts` | `getTools (filtered -team,-github)` | **~7.55M Hz** | **0.0002 ms** | `WeakMap`-cached filtered tool view |
| `mcp-server.bench.ts` | `callTool get_recent_entries` | **~1,380 Hz** | **0.83 ms** | Full MCP dispatch + `WeakMap` token estimate cache |
| `mcp-server.bench.ts` | `callTool get_recent_entries (with progressToken)` | **~1,593 Hz** | **0.73 ms** | Full MCP dispatch with coalesced progress + registry ALS context |
| `mcp-server.bench.ts` | `callTool create_entry` | **~2,145 Hz** | **0.97 ms** | Full MCP dispatch + validation + SQLite transaction (`0.60 ms` p75) |
| `mcp-server.bench.ts` | `callTool batch_create_entries (5 entries)` | **~649 Hz** | **14.95 ms** | Batched 5-entry MCP write (`2.62 ms` p75; includes WAL autocheckpoint tail) |
| `mcp-server.bench.ts` | `callTool search_entries` | **~594 Hz** | **1.89 ms** | Full MCP dispatch + rotating 8-term FTS5 cache-miss workload |
| `codemode-sandbox.bench.ts` | `getOrCreateCodemodeBundle (warm cache hit)` | **~4.59M Hz** | **0.0003 ms** | `WeakMap`-cached Code Mode API bundle |
| `codemode-sandbox.bench.ts` | `healCodeModeScript (fast-path no-op)` | **~488,196 Hz** | **0.0023 ms** | Fast-path syntax check for clean scripts |
| `codemode-sandbox.bench.ts` | `healCodeModeScript (import rewrite)` | **~58,534 Hz** | **0.0197 ms** | Guarded lexical comment/string scan + import rewrite |
| `codemode-sandbox.bench.ts` | `validateSandboxCode (valid script)` | **~190,004 Hz** | **0.0058 ms** | Combined blocked-keyword fast-path + single-pass stripper |
| `codemode-sandbox.bench.ts` | `callTool mj_execute_code (warm worker scalar)` | **~353 Hz** | **3.15 ms** | End-to-end warm `worker_threads` scalar dispatch + lazy `_topLevel` |
| `codemode-sandbox.bench.ts` | `callTool mj_execute_code (warm worker RPC)` | **~268 Hz** | **4.23 ms** | End-to-end warm `worker_threads` RPC dispatch (`mj.core.*`, per-iter auth `sub`) |
| `codemode-sandbox.bench.ts` | `callTool mj_execute_code (4x concurrent burst)` | **~118 Hz** | **9.40 ms** | 4-way parallel `mj_execute_code` worker-pool burst |
| `vector-search.bench.ts` | `addEntry` | **~5,355 Hz** | **0.41 ms** | Transactional `vec0` upsert (`chunk_size=256`, 1,000-row table, `0.23 ms` p75) |
| `vector-search.bench.ts` | `search` | **~572 Hz** | **1.87 ms** | `sqlite-vec` k-NN across 1,000 rows + batch `getEntriesByIds` hydration |
| `vector-search.bench.ts` | `search (scoped workspace + project)` | **~331 Hz** | **3.16 ms** | Scoped k-NN across 1,000 rows + workspace/project filtering |

To run the benchmarking suite locally:

```bash
pnpm run bench
```

---

## Internal Optimizations

Performance improvements implemented in the server internals. These are transparent to users — no API changes.

### FTS5 Query Plan & Post-`LIMIT` Importance Hydration

In SQLite, joining `FROM memory_journal e JOIN fts_content fts ON fts.rowid = e.id` when filtering by `workspace_id` can cause the query planner to scan `idx_memory_journal_workspace` as the outer loop and probe the FTS5 virtual table (`0:=M1`) per row. Furthermore, materializing full-database `rel_stats` and `anchor_stats` CTEs on every search query adds tens of milliseconds of overhead even when sorting by timestamp or BM25 rank.

- **FTS5 Outer-Loop Driving**: `searchEntries` and `getSearchFacets` use `FROM fts_content fts CROSS JOIN memory_journal e ON e.id = fts.rowid`, forcing SQLite to drive from the FTS5 inverted index (`0:M1`) and perform O(1) `INTEGER PRIMARY KEY` lookups on `memory_journal`.
- **Deferred Batch Importance Hydration**: When neither `'importance'` nor `'blended'` is passed for `sortBy` (default `timestamp` ordering), `searchEntries` skips the global CTEs entirely and batch-hydrates `importanceScore` on the post-`LIMIT` result set in 2 targeted `WHERE id IN (...)` queries (`attachImportanceScoresToEntries`), accelerating FTS5 search **~94×** (from ~321ms to ~3.4ms).
- **SARGable Tag & Date Filters**: Tag filtering in `searchEntries` and `searchByDateRange` uses `EXISTS (SELECT 1 FROM entry_tags ...)` instead of `JOIN` + wide-row `SELECT DISTINCT` temporary B-trees, and timestamp range filters compare canonical UTC ISO strings directly against the active composite timestamp indexes (`idx_memory_journal_recent` / `idx_memory_journal_ws_recent`).

### LRU Prepared Statement Cache

`NativeConnectionManager` installs a 256-entry LRU cache on `db.prepare()` (`installStatementCache`). Cache hits refresh recency (`delete` + `set`), the least-recently-used statement is evicted at capacity, and DDL (`CREATE`, `ALTER`, `DROP`) clears it. Hot-path queries such as `calculateImportance` (~4,194 ops/sec, ~0.27ms mean) and `updateEntry` (~4,404 ops/sec, ~0.55ms mean) avoid repetitive SQLite SQL compilation overhead.

### Batch Vector Search Hydration

`VectorSearchManager.search()` and `searchByEntryId()` run the SQLite k-NN first. A higher `similarity_threshold` drops rows after k-NN (default 0.25) and does not shrink that k-NN. `limit` default is 10, maximum 500. Qualifying entries and their tags are then hydrated in a single `db.getEntriesByIds()` call (instead of 2N+1 per-candidate `getEntryById` queries), keeping k-NN search at ~1.87ms across 1,000 indexed entries.

### Single-Pass Token Estimation & Interceptor Caching

Tool payloads pass through `wrapWithMetrics`, `createAuditInterceptor`, and `injectTokenEstimate`. A `WeakMap<object, number>` cache in `token-estimator.ts` ensures `JSON.stringify` and UTF-8 byte counting run only once per result object across all observability and audit layers, while `detectContentType` uses O(1) structural boundary checks instead of `JSON.parse`.

### Batch Tag Fetching (N+1 Elimination)

Multi-row methods (`getRecentEntries`, `getEntriesPage`, `searchEntries`, `searchByDateRange`) previously called `getTagsForEntry()` per row, causing N+1 queries. Now uses `batchGetTagsForEntries()` + `rowsToEntries()` to fetch all tags in a single `IN (...)` query.

| Operation                    | Before     | After     |
| ---------------------------- | ---------- | --------- |
| `getRecentEntries(50)`       | 51 queries | 2 queries |
| `searchEntries` (20 results) | 21 queries | 2 queries |

### Batch Tag Linking & Incremental Usage Counts

`linkTagsToEntry()` batches tag inserts and lookups and increments `usage_count = COALESCE(usage_count, 0) + 1` only when `INSERT OR IGNORE INTO entry_tags` inserts a new link (`changes > 0`), eliminating correlated `SELECT COUNT(*) FROM entry_tags` subqueries per tag.

### Tool Dispatch, Code Mode & Schema Registration Caches

`callTool()` caches instrumented tool definitions in a `Map` for O(1) lookup, `getTools()` caches filtered tool subsets in a `WeakMap` (~7.55M ops/sec), `schema-relaxation.ts` caches Zod v4 `.partial().loose()` / `.loose()` relaxed schemas in a `WeakMap`, `getOrCreateCodemodeBundle()` caches warm Code Mode bundles (~4.59M ops/sec), `security-stripper.ts` and `code-healer-rewrites.ts` pre-guard per-character comment scans (`'/'`, `'<'`, `'-'`), and `getLatestEntryPerProject()` resolves project staleness in a single `ROW_NUMBER()` covering-index query (`idx_memory_journal_ws_proj_recent`).

---

## Maintenance for Performance

### Monthly

```sql
-- Update statistics
ANALYZE;

-- Check index usage
EXPLAIN QUERY PLAN SELECT ...;
```

### Quarterly

```sql
-- Reclaim space
VACUUM;

-- Integrity check
PRAGMA integrity_check;
```

### As Needed

- Archive old entries
- Review slow queries
- Check database size

---

## Observability & Metrics

Memory Journal features advanced in-memory observability (`src/observability/`) to track server performance:

- **Metrics Tracked**: Tool execution counts (`mcp_tool_calls_total`, `mcp_tool_calls_by_name_total`), errors (`mcp_tool_errors_total`, `mcp_tool_errors_by_name_total`), latencies (p50/p95/p99), token estimates, and per-URI resource reads (`mcp_resource_reads_total{resource}`).
- **Export**: Passing `--metrics-export prometheus` (`METRICS_EXPORT=prometheus`) automatically starts a standalone Prometheus `/metrics` server bound to loopback (`127.0.0.1:9465` by default; customizable via `--metrics-port` / `MJ_METRICS_PORT` and `MJ_METRICS_HOST`) in both `stdio` and `http` modes, in addition to mounting `GET /metrics` on the HTTP transport. Non-loopback bindings require Bearer authentication (`--auth-token` / `MCP_AUTH_TOKEN`), and when OAuth 2.1 (`--oauth-enabled`) is active without a static `--auth-token` / `MCP_AUTH_TOKEN`, the standalone `:9465` listener is skipped fail-closed.
- **Self-Hosted Monitoring & Dashboards**: See [`examples/observability/`](https://github.com/neverinfamous/memory-journal-mcp/tree/main/examples/observability) for a portable Prometheus, Grafana, Loki, Grafana Alloy, and Datadog OpenMetrics Autodiscovery v2 template stack with pre-built overview, AI efficiency, and audit-log dashboards.
- **Persistence**: Metrics can survive server restarts when `--persist-metrics` is enabled, using `--metrics-path` (`METRICS_PATH`) to configure the file path for disk-persisted metrics JSON state.

For the full 17-metric Prometheus reference, MCP metric resources, and Prometheus/Grafana/Loki/Datadog integration guides, see [Observability](Observability) and [Audit Trail](Audit-Trail).

---

## Troubleshooting Performance Issues

### Slow Startup

**Check:**

- Version (should be latest)
- ML dependencies installed
- System resources (CPU, disk)

**Fix:**

- Update to the latest version (includes all performance optimizations)
- Use Docker image (optimized)
- Remove ML dependencies if not needed

### Slow Searches

**Check:**

- Database size
- Query complexity
- Filters applied

**Fix:**

- Use more specific queries
- Add filters (tags, dates, is_personal)
- Run ANALYZE
- Consider archiving

### Database Locks

**Check:**

- Multiple connections
- Long transactions
- Nested database calls

**Fix:**

- Update to the latest version (includes all locking fixes)
- Use single connection per transaction
- Avoid nested database calls

---

## Automated Maintenance

Routine optimization, index parity checks, backups, and lifecycle pruning run via **[Nightly CMS Automations](Automations)** (`CMS-02` / `CMS-04`) or OS-level schedulers (`cron`, `systemd`, Kubernetes `CronJob`, Task Scheduler) invoking the one-shot `memory-journal-mcp admin` CLI commands (`backup`, `vacuum`, `prune`, `rebuild-index [--team] --all-workspaces`). For live MCP maintenance, `optimize_database` runs integrity/FK checks, dead-tag/stale-vector cleanup, FTS5 compaction, `PRAGMA optimize`, `PRAGMA wal_checkpoint(TRUNCATE)`, and conditional `VACUUM` followed by an automatic post-`VACUUM` `PRAGMA wal_checkpoint(TRUNCATE)` so `-wal` drops to `0` bytes in a single call, while `rebuild_vector_index` / `team_rebuild_vector_index({ workspace_id: '*', background: true })` runs single-flight async host upgrades for large corpora. Note that `run_auto_prune` executes `PRAGMA optimize` automatically after live prune runs, `memory-journal-mcp admin vacuum` runs `PRAGMA optimize` and then closes the database (which executes `PRAGMA wal_checkpoint(TRUNCATE)`), and clean server shutdown also runs `PRAGMA wal_checkpoint(TRUNCATE)` on connection close. Physically shrinking the database file after permanent deletions uses SQL `VACUUM`. See [Automations](Automations) and [CLI Reference](CLI#admin) for setup.

---

**Next:** Check [Architecture](Architecture) or [Security](https://github.com/neverinfamous/memory-journal-mcp/blob/main/SECURITY.md).
