# Performance

> [!TIP]
> **Value Proposition:** Memory Journal delivers sub-second project memory retrieval. It ensures your AI workflow remains exceptionally fast and highly responsive, providing deep historical context without the latency penalty.

Optimization strategies and best practices for Memory Journal MCP Server.

**Design Philosophy:** Fast context retrieval is critical for AI workflows. Memory Journal is optimized for sub-second query response times, enabling AI to access project history without noticeable latency.

---

## Performance Overview

Memory Journal achieves:

- **2-3 second startup** (10x improvement from initial release)
- **<10ms entry creation** (typical)
- **<50ms full-text search** (for 1000 entries)
- **<1s semantic search** (reliable on first load after recent fixes)
- **Engineered for consistent asynchronous performance and stable execution latency.**

---

## Startup Performance

### Lazy Loading Optimization

**Problem (early versions):**

- Startup time: 14 seconds
- ML dependencies loaded eagerly

**Solution:**

- Lazy initialization of ML model (`@huggingface/transformers`)
- Model loads only on first semantic search
- Startup: 2-3 seconds

### Modular Architecture

**TypeScript architecture:**

- Modular TypeScript codebase with clear separation of concerns
- Handler layer, manager layer, and database layer
- Each module focused on a single responsibility

**Performance Impact:**

- ✅ **No degradation** - All async operations preserved
- ✅ **Fast startup** - 2-3 seconds
- ✅ **No overhead** from modularization
- ✅ **Better maintainability** - Easy to optimize specific components
- ✅ **Full TypeScript strict mode** - Zero type errors

The modular architecture makes it easier to identify and optimize performance bottlenecks!

**Implementation (TypeScript):**

```typescript
// Lazy initialization - model loads on first semantic search
private async ensureInitialized(): Promise<void> {
  if (this.initialized) return;

  // Load embeddings model (lazy, ~5s first time)
  this.embedder = await pipeline(
    'feature-extraction',
    'Xenova/all-MiniLM-L6-v2'
  );

  this.initialized = true;
}
```

**Timeline:**

- Server startup: 2-3s
- First semantic search: +5s (one-time model load)
- Subsequent searches: <1s

---

## Database Performance

### SQLite Optimization

Memory Journal uses optimal SQLite settings:

```sql
-- better-sqlite3 uses native file-based database with WAL mode
PRAGMA journal_mode = WAL;           -- Write-Ahead Logging for concurrent reads
PRAGMA synchronous = NORMAL;         -- Balanced durability/performance
PRAGMA foreign_keys = ON;
PRAGMA busy_timeout = 30000;         -- 30s wait for locks
```

**Benefits:**

- WAL mode: Concurrent readers with single writer
- Native file-based: Direct disk access for reliable persistence
- Efficient I/O for queries

---

### Indexing Strategy

**Indexes created:**

```sql
-- Entry lookups
CREATE INDEX idx_memory_journal_timestamp ON memory_journal(timestamp);
CREATE INDEX idx_memory_journal_type ON memory_journal(entry_type);
CREATE INDEX idx_memory_journal_personal ON memory_journal(is_personal);
CREATE INDEX idx_memory_journal_deleted ON memory_journal(deleted_at);

-- Tag lookups
CREATE INDEX idx_tags_name ON tags(name);
CREATE INDEX idx_entry_tags_entry ON entry_tags(entry_id);
CREATE INDEX idx_entry_tags_tag ON entry_tags(tag_id);

-- Relationship lookups
CREATE INDEX idx_relationships_from ON relationships(from_entry_id);
CREATE INDEX idx_relationships_to ON relationships(to_entry_id);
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

- FTS5 queries with BM25 ranking
- Query term escaping for safe search
- Result limits (default 10)
- Fallback to LIKE for queries with special characters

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

**Batched race-safe pattern:**

```typescript
// Batch insert all tags at once — INSERT OR IGNORE prevents race conditions
const placeholders = tags.map(() => "(?, 0)").join(", ");
db.prepare(
  `INSERT OR IGNORE INTO tags (name, usage_count) VALUES ${placeholders}`,
).run(...tags);

// Batch lookup all tag IDs in one query
const inClause = tags.map(() => "?").join(", ");
const result = db.prepare(
  `SELECT id, name FROM tags WHERE name IN (${inClause})`,
).all(...tags);
```

**Benefits:**

- Batch insert + batch lookup (2 queries instead of 2N)
- No duplicates, no conflicts
- Multiple entries creating same tag handled atomically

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
| sqlite-vec search          | 10-50ms      |
| Fetch entries             | 10-50ms      |
| **Total (subsequent)**    | **70-200ms** |

**Optimization:**

- Model cached after first load
- sqlite-vec index in SQLite database
- Batch entry fetching

**Best practices:**

```javascript
// Use reasonable limits
semantic_search({ query: "...", limit: 10 }); // Fast

// Higher thresholds = faster
semantic_search({
  query: "...",
  similarity_threshold: 0.5, // Fewer results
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
visualize_relationships({ depth: 5, limit: 100 }); // Slow to render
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
- Startup: 2-3s
- No optimization needed

---

### Medium Journal (1000-10000 entries)

**Performance:**

- Full-text search: <50ms
- Semantic search: <200ms
- Startup: 2-3s

**Recommendations:**

- Use search filters (tags, dates)
- Limit visualization size
- Regular ANALYZE (monthly)

---

### Large Journal (>10000 entries)

**Performance:**

- Full-text search: <200ms
- Semantic search: <500ms
- Startup: 2-3s

**Recommendations:**

- Archive old entries
- Use specific search queries
- Increase similarity_threshold
- Consider database partitioning

---

## Token Efficiency

### Tool Filtering

Reduce context window consumption by disabling unused tool groups or using presets like `essential` or `codemode`:

```bash
MEMORY_JOURNAL_MCP_TOOL_FILTER="-search,-analytics,-relationships,-io,-admin,-github,-git,-backup,-team"
# Or use built-in presets:
MEMORY_JOURNAL_MCP_TOOL_FILTER="essential" # or "codemode"
```

**Token savings:** From the full tool set (full baseline token footprint), filtering can save up to **~86%** by exposing only the core tools. Common configurations like `-github` (~36%) or `-admin,-github` (~48%) provide significant savings with minimal functionality loss.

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

Memory Journal is designed for extremely low overhead during AI task execution. We include a `vitest bench` suite to maintain these baseline guarantees:

- **Database Reads**: Operations execute in fractions of a millisecond. `calculateImportance` is ~7x faster than retrieving 50 recent entries (composite index optimization narrows this gap by accelerating `getRecentEntries` ~4x).
- **Vector Search Engine**: Both search (780 ops/sec) and indexing (640 ops/sec) are high-throughput via `sqlite-vec` with SQL-native KNN queries.
- **Core MCP Routines**: `getTools` uses cached O(1) dispatch (~4800x faster than tool execution). `create_entry` and `search_entries` execute through the full MCP layer with sub-millisecond overhead.

To run the benchmarking suite locally:

```bash
npm run bench
```

---

## Internal Optimizations

Performance improvements implemented in the server internals. These are transparent to users — no API changes.

### Batch Tag Fetching (N+1 Elimination)

Multi-row methods (`getRecentEntries`, `getEntriesPage`, `searchEntries`, `searchByDateRange`) previously called `getTagsForEntry()` per row, causing N+1 queries. Now uses `batchGetTagsForEntries()` + `rowsToEntries()` to fetch all tags in a single `IN (...)` query.

| Operation                    | Before     | After     |
| ---------------------------- | ---------- | --------- |
| `getRecentEntries(50)`       | 51 queries | 2 queries |
| `searchEntries` (20 results) | 21 queries | 2 queries |

### Batch Tag Linking

`linkTagsToEntry()` batches tag inserts and lookups:

| Step                 | Before (per tag)       | After (batched)           |
| -------------------- | ---------------------- | ------------------------- |
| Insert tags          | N × `INSERT OR IGNORE` | 1 × multi-value `INSERT`  |
| Lookup IDs           | N × `SELECT id`        | 1 × `SELECT ... WHERE IN` |
| **Total statements** | **4N**                 | **2 + 2N**                |

### Tool Dispatch Cache

`callTool()` caches tool definitions in a `Map` for O(1) lookup instead of rebuilding all `ToolDefinition` objects on every call.

| Benchmark            | Before      | After       | Speedup  |
| -------------------- | ----------- | ----------- | -------- |
| `create_entry`       | 103 ops/sec | 800 ops/sec | **7.6×** |
| `search_entries`     | 95 ops/sec  | 733 ops/sec | **7.7×** |
| `get_recent_entries` | 82 ops/sec  | 106 ops/sec | **1.3×** |

Cache invalidates when context parameters change (`db`, `github`, `vectorManager`, `config`, `teamDb`).

### Conditional JOIN in Date Range Search

`searchByDateRange` only JOINs tag tables (`entry_tags`, `tags`) when a tag filter is provided. Without tags, queries skip the JOIN and `DISTINCT`, avoiding unnecessary row multiplication.

### Consolidated Statistics Queries

`getStatistics()` reduced from 5 sequential `db.prepare(...).all()` queries to 3 using consolidated `SUM(CASE ...)` aggregation.

### Simplified Vector Index Rebuild

`rebuildIndex()` removed a redundant orphan detection pass that preceded a delete-all pass. Now performs a single delete-all before re-indexing.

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

- **Metrics Tracked**: Tool execution counts, latencies (p50/p95/p99), and token estimates.
- **Export**: Metrics can be exported in Prometheus format via the `--metrics-export` flag — exposed at `/metrics` on the HTTP transport or on a standalone HTTP port via `--metrics-port` (`MJ_METRICS_PORT`).
- **Persistence**: Metrics can survive server restarts when `--persist-metrics` is enabled, using `--metrics-path` (`METRICS_PATH`) to configure the file path for disk-persisted metrics JSON state.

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

## Automated Maintenance (HTTP Only)

For long-running HTTP/SSE deployments, the server includes a built-in scheduler that can automate database optimization, index rebuilds, backups, and garbage collection (via `--auto-prune-interval`, `--backup-interval`, `--vacuum-interval`, `--rebuild-index-interval`, `--digest-interval`, and `--report-interval`) on configurable intervals. See [Configuration → Automated Scheduler](Configuration#automated-scheduler-http-only) for CLI flags and setup.

---

**Next:** Check [Architecture](Architecture) or [Security](https://github.com/neverinfamous/memory-journal-mcp/blob/main/SECURITY.md).
