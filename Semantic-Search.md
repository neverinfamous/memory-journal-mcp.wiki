# Semantic Search - Conceptual Context Discovery

> [!IMPORTANT]
> **Value Proposition:** Semantic search uses local machine learning embeddings to understand the *meaning* of your entries, allowing AI agents to connect related architectures, bugs, and concepts based on conceptual similarity.

Run local ML similarity search directly on your machine. Empower your AI to instantly connect conceptually related architectures, bugs, and implementations—even when terminology shifts over time.

**Primary Use Case:** Find past decisions and implementations by **concept** rather than exact wording - critical when you can't remember the exact terms you used.

---

## Overview

Semantic search finds entries based on **meaning**, not just keywords. This is **essential for AI context management** because:

- **You may not remember exact wording** from past decisions
- **AI needs conceptual connections** beyond keyword matches
- **Related work may use different terminology** across time periods

The system uses machine learning embeddings to understand concepts in your entries and find semantically similar ones, even if they use completely different words.

**Example:**

- Query: "improving application startup time"
- Finds: Entries about "lazy loading", "initialization optimization", "boot performance"

---

## Installation

### Zero-Dependency Architecture

Semantic search is natively integrated using a self-contained local execution architecture via `@huggingface/transformers` (ONNX Runtime) and `sqlite-vec`. This eliminates external vector database provisioning while delivering on-device ML embedding capabilities out of the box.

```bash
npm install -g memory-journal-mcp
```

### Docker

Also included by default:

```bash
docker pull writenotenow/memory-journal-mcp:latest
```

---

## Using Semantic Search

Semantic search and Hybrid RRF are available natively through the primary `search_entries` tool (via the `mode` parameter), or directly via `semantic_search`.

### Basic Usage

```javascript
semantic_search({
  query: "strategies for improving application performance",
  limit: 5,
});
```

**Output:**

> [!NOTE]
> In Code Mode (`mj.search.semanticSearch`), if vector search returns 0 entries, the sandbox wrapper appends a `warning` field (`{ ...res, warning: 'Semantic search returned no entries' }`) rather than falling back to keyword search. Use `mj.search.searchEntries({ query, mode: 'hybrid' })` to combine vector similarity and FTS5 keyword matching when semantic search yields no results.

```json
{
  "success": true,
  "query": "strategies for improving application performance",
  "entries": [
    {
      "id": 42,
      "entryType": "technical_achievement",
      "content": "Implemented lazy loading for ML dependencies - startup time improved from 14s to 2-3s!",
      "timestamp": "2025-10-04 16:45:30",
      "isPersonal": false,
      "similarity": 0.69,
      "source": "personal"
    }
  ],
  "count": 1
}
```

---

### With Filters

```javascript
semantic_search({
  query: "database optimization techniques",
  limit: 10,
  similarity_threshold: 0.4,
  is_personal: false,
  workspace_id: "default",
});
```

**Parameters:**

- `query` (optional if using `entry_id`): Natural language query
- `entry_id` (optional): Find entries semantically related to this specific existing entry
- `limit` (optional): Max results, default 10
- `similarity_threshold` (optional): Min similarity 0.0-1.0, default `0.25`
- `is_personal` (optional): Filter by personal vs project
- `workspace_id` (optional): Workspace identifier for multi-tenant isolation
- `project_number` (optional): Filter results by GitHub project number
- `issue_number` (optional): Filter results by GitHub issue number
- `pr_number` (optional): Filter results by GitHub PR number (Note: `pr_status` filtering is available on `search_entries` with `mode: "semantic"`)
- `workflow_run_id` (optional): Filter results by GitHub Actions workflow run ID
- `tags` (optional): Filter results to include only these tags (array)
- `exclude_tags` (optional, `string[]`): Exclude entries having any of these tags
- `entry_type` (optional): Filter results to a specific entry type
- `start_date` / `end_date` (optional): Filter results to a specific date range (YYYY-MM-DD)
- `hint_on_empty` (optional): Include hint when no results found, default `true`
- `include_team` (optional): Default `true`; when authorized and team vector search is configured, `semantic_search` also queries the team vector index and merges/deduplicates personal and team results by similarity (use `team_semantic_search` to query only the team vector index directly—callers of `team_semantic_search` should always supply `project_number` to match project-scoped team entries)
- `include_archived` (optional): Include archived entries, default `false` (also honored by both FTS5 and vector legs in `search_entries` with `mode: "hybrid"`)

---

## How It Works

### Vector Embeddings

**Model:** `Xenova/all-MiniLM-L6-v2` (via @huggingface/transformers)

- **Dimensions:** 384
- **Speed:** Fast (50-100ms per embedding)
- **Size:** ~80–90MB on disk, ~100MB in memory (`dtype: 'fp32'`, self-contained local execution via `@huggingface/transformers` ONNX Runtime and `sqlite-vec`)
- **Quality:** Excellent for semantic similarity, enhanced with anchor-enriched chunk-pooled embeddings (`embedding_format_version = '2'`)
- **Chunk-Pooled Long-Entry Embeddings:** Entries `<= 850` chars embed in a single pass; longer entries are split into overlapping `700`-char chunks (`100`-char overlap, capped at `MAX_CHUNKS_PER_ENTRY = 6`, length-sorted and batched in `MAX_ONNX_CHUNK_BATCH = 32` ONNX micro-batches), head-weighted mean-pooled (`HEAD_CHUNK_WEIGHT = 1.5` on chunk 0 to prevent 6-chunk head dilution) and L2-normalized into a single 384D vector so both opening concepts and decisions late in long entries remain semantically searchable. Linked file/symbol `anchors` are batch-prefetched and prefixed as `[Anchors: ...]` alongside `[entryType]` and `[Tags: ...]`. Updating `anchors` via `update_entry` re-embeds automatically.
- **Non-Destructive Format Versioning & Auto-Upgrade:** `get_vector_index_stats`, `team_get_vector_index_stats`, and `memory://health` expose `formatVersionStale: boolean`, `rebuildInProgress: boolean`, and active `rebuildProgress` when a legacy v1 index predates chunk-pooled anchor-enriched embeddings. Small corpora (`<= 1,000` active entries) automatically upgrade post-boot (15s after startup settles, without blocking transport readiness); large corpora (`> 1,000` entries) surface a transient one-line maintenance notice in `memory://briefing` (which disappears as soon as an upgrade starts or finishes) and can upgrade via `rebuild_vector_index({ workspace_id: '*', background: true })` (or `team_rebuild_vector_index`), CLI `memory-journal-mcp admin rebuild-index [--team] --all-workspaces`, or opt-in throttled background upgrades via `--auto-upgrade-vectors` (`AUTO_UPGRADE_VECTORS=true`, config key `"autoUpgradeVectors": true`). Passing `background: true` starts a single-flight async host rebuild, fails closed on `MAINTENANCE_MODE`, and immediately returns `{ success, started, alreadyRunning, totalEntries, entriesIndexed, rebuildInProgress, rebuildProgress }`.

**Process:**

1. Entry `[entryType]` + `[Tags: ...]` + `[Anchors: ...]` + content → Single or chunk-pooled L2-normalized 384D embedding
2. Store directly in the `vec_embeddings` (`sqlite-vec` `vec0`) virtual table
3. Query → Query embedding
4. sqlite-vec finds nearest neighbors (with proportional KNN over-fetching when workspace/project filters are selective)
5. Fetch and rank results (with batch `getEntriesByIds` hydration)

---

### Similarity Scores

Semantic search uses **cosine similarity**:

| Score    | Meaning                               |
| -------- | ------------------------------------- |
| 1.0      | Identical                             |
| 0.8–1.0  | Extremely similar                     |
| 0.6–0.8  | Very similar                          |
| 0.4–0.6  | Moderately similar                    |
| 0.25–0.4 | Loosely related                       |
| <0.25    | Not similar (filtered out by default) |

**Default threshold:** `0.25`

---

## Performance

### Cold Start (If Queried Before Background Warm-Up Completes)

```
semantic_search({ query: "..." })
```

**Timeline:**

- Load ML model: ~5 seconds (if background warm-up on server startup has not finished yet)
- Generate query embedding: ~100ms
- Search sqlite-vec index: ~50ms
- Fetch results: ~50ms
- **Total: ~5 seconds** (cold model load only)

---

### Warm Uses (After Background Warm-Up or First Search)

```
semantic_search({ query: "..." })
```

**Timeline:**

- Model already loaded: 0ms
- Generate query embedding: ~100ms
- Search sqlite-vec index: ~50ms
- Fetch results: ~50ms
- **Total: ~200ms**

---

### Asynchronous Background Warm-Up

**Optimization:**

- ML model warms asynchronously in the background on server startup without blocking MCP transport initialization
- Server startup: 2-3 seconds (non-blocking)
- Search before warm-up finishes: ~5 seconds (waits for model load)
- Search after warm-up finishes: <1 second (~200ms)

---

## Use Cases

### Concept-Based Discovery

**Find entries about a concept:**

```javascript
semantic_search({
  query: "techniques for reducing memory usage",
});
```

**Finds entries mentioning:**

- Memory optimization
- Heap management
- Garbage collection
- Resource cleanup
- Leak prevention

---

### Natural Language Queries

**Ask questions:**

```javascript
semantic_search({
  query: "How did I handle database connection pooling?",
});
```

**Finds:**

- Entries about connection pools
- Database performance
- Connection management
- Thread safety

---

### Find Related Work

**Based on description:**

```javascript
semantic_search({
  query: "implementing lazy loading for heavy dependencies",
});
```

**Finds:**

- Deferred initialization
- Lazy imports
- On-demand loading
- Performance optimization

---

### Rediscover Forgotten Entries

**Vague recollection:**

```javascript
semantic_search({
  query: "that time I fixed the slow startup problem",
});
```

**Finds relevant entries even if you don't remember exact words used.**

---

### Finding Related Entries by ID

Pass `entry_id` instead of `query` to find entries semantically related to an existing entry:

```javascript
semantic_search({
  entry_id: 42,
  limit: 5,
});

// Or in Code Mode:
const related = await mj.search.semanticSearch({ entry_id: 42, limit: 5 });
```

> [!TIP]
> **Team Semantic Search (`team_semantic_search`):** To run vector similarity search against the shared team database (`TEAM_DB_PATH`), use `team_semantic_search` (or `mj.team.teamSemanticSearch`). `project_number` is required for cross-tenant isolation (pass explicitly or resolve via a registered `workspace_id` / `DEFAULT_PROJECT_NUMBER`; fails closed with `VALIDATION_ERROR` if unresolved). When using `search_entries` in `hybrid` mode, both the FTS5 and vector legs honor `include_archived: true`.

---

## Comparison with Full-Text Search

| Feature      | Semantic Search  | Full-Text Search |
| ------------ | ---------------- | ---------------- |
| **Matches**  | Concepts         | Keywords         |
| **Query**    | Natural language | Keywords         |
| **Speed**    | Slower (~200ms)  | Faster (<50ms)   |
| **Setup**    | Built-in (background-warmed ML) | Built-in |
| **Best for** | Discovery        | Specific terms   |

---

## Best Practices

### Writing Good Queries

**Descriptive queries:**
✅ "strategies for improving application startup latency"
✅ "debugging concurrent database access issues in multi-threaded applications"
✅ "patterns for implementing retry logic with exponential backoff"

**Poor queries:**
❌ "fast"
❌ "database"
❌ "help"

---

### Adjusting Threshold

**Recommended thresholds:**

| Threshold      | Use Case                        |
| -------------- | ------------------------------- |
| 0.25 (default) | Balanced precision and recall   |
| 0.2-0.25       | Broader matches, discovery mode |
| 0.4+           | Strict matches, high precision  |

**High threshold (0.4-0.6):**

- Fewer results
- Higher quality
- More specific

```javascript
semantic_search({
  query: "...",
  similarity_threshold: 0.5, // Strict
});
```

**Low threshold (0.2-0.3):**

- More results
- Broader discovery
- May include tangentially related entries

```javascript
semantic_search({
  query: "...",
  similarity_threshold: 0.2, // Loose
});
```

---

### Combining Search Methods

**Strategy: Single-call Hybrid RRF or multi-step refinement**

```javascript
// Preferred: single-call hybrid RRF with structural filters, compact output, highlights & signal-ranked 1-hop neighbors
// (include_neighbors orders peers blocked_by > caused > resolved > implements > evolves_from > other, preferring non-commit-narrative peers;
// create_entry / team_create_entry auto_link & suggested_links likewise prioritize non-commit-narrative shared-anchor peers ahead of semantic candidates)
const hybrid_results = search_entries({
  query: "performance optimization strategies",
  mode: "hybrid",
  exclude_tags: ["commit-narrative"],
  compact: true,
  include_highlights: true,
  include_neighbors: true,
});

// Or step-by-step refinement:
// 1. Semantic search for concepts
const semantic_results = semantic_search({
  query: "performance optimization strategies",
});

// 2. Full-text for specific entries
const specific_results = search_entries({
  query: "lazy loading",
});

// 3. Date range for time-based
const recent_results = search_by_date_range({
  start_date: "2025-10-01",
  end_date: "2025-10-31",
});
```

---

## Advanced Features

### Embedding Storage

Embeddings are stored in SQLite via `NativeConnectionManager.createVecTable` (replacing the legacy `vec_journal_entries` table):

```sql
CREATE VIRTUAL TABLE IF NOT EXISTS vec_embeddings USING vec0(
    chunk_size=256,
    entry_id INTEGER PRIMARY KEY,
    embedding float[384]
);
```

**Size per embedding:** ~1.5KB (384 floats × 4 bytes)

---

### sqlite-vec Index

**sqlite-vec (SQLite-native Vector Search):**

- SQLite-integrated vector index
- Fast nearest neighbor search via KNN queries
- Automatically updated when entries added
- No external dependencies (loaded as SQLite extension)

**Index characteristics:**

- Uses vector index for fast approximate search
- Efficient for typical journal sizes (<50,000 entries)
- Persistent storage directly in the `vec_embeddings` (`sqlite-vec` `vec0`) virtual table

### Auto-Rebuild on Startup

The vector index can get out of sync with the database if entries are added while the server is offline or if there are issues during indexing. To ensure the index is always accurate, you can enable auto-rebuild on server startup:

**Environment variable:**

```bash
AUTO_REBUILD_INDEX=true
```

**CLI flag:**

```bash
memory-journal-mcp --auto-rebuild-index
```

**MCP config:**

```json
{
  "mcpServers": {
    "memory-journal-mcp": {
      "command": "memory-journal-mcp",
      "env": {
        "AUTO_REBUILD_INDEX": "true"
      }
    }
  }
}
```

**When to use:**

- When `memory://health` shows `itemCount: 0` but `entryCount` has entries
- After restoring from backup
- When semantic search unexpectedly returns no results
- Note: startup auto-rebuild passes `allowFormatUpgrade: false` (backfilling missing vectors only so startup stays fast). After startup settles (15s delay), small corpora (`<= 1,000` entries) auto-upgrade v1→v2 in the background, while large corpora (`> 1,000`) use `rebuild_vector_index({ workspace_id: '*', background: true })` / `team_rebuild_vector_index({ workspace_id: '*', background: true })`, CLI `memory-journal-mcp admin rebuild-index [--team] --all-workspaces`, or `--auto-upgrade-vectors` (`AUTO_UPGRADE_VECTORS=true`, config key `"autoUpgradeVectors": true`)

---

### Automatic Embedding Generation

Embeddings generated automatically when:

1. Server startup warms the embedding model asynchronously in the background (use `rebuild_vector_index` or `--auto-rebuild-index` to backfill existing unindexed entries)
2. Creating entries (if semantic search enabled)
3. Updating entry content, tags/entry_type metadata, anchors, or workspace via `update_entry` (unless `auto_index: false` is passed on `update_entry` / `team_update_entry` or batch/per-item updates)

---

## Troubleshooting

### "Semantic search unavailable"

**By default,** this error should not occur as semantic search is included by default.

**If you see this error:**

- Restart the server
- Check for corrupted installation
- Try reinstalling: `npm install -g memory-journal-mcp@latest`

---

### Slow Cold Search

**Expected behavior:**

- Immediate search before background warm-up completes: ~5 seconds (loads model)
- Searches after warm-up completes: <1 second (~200ms)

**If slower:**

- Check system resources (CPU, RAM)
- Try Docker image (optimized)
- Ensure fast storage

---

### Low-Quality Results

**Solutions:**

**1. Adjust threshold:**

```javascript
semantic_search({
  query: "...",
  similarity_threshold: 0.5, // Increase for better quality
});
```

**2. More specific queries:**

```javascript
// Good
"implementing lazy loading with error handling for ML dependencies";

// Poor
"loading";
```

**3. Use full-text search:**
For specific keywords, full-text is better.

---

### No Results

**Check:**

- Do entries exist?
- Is threshold too high?
- Is query too specific?

**Fix:**

```javascript
// Lower threshold
semantic_search({
  query: "...",
  similarity_threshold: 0.2,
});

// Broader query
semantic_search({
  query: "database performance", // Instead of "PostgreSQL query optimization"
});
```

---

### Understanding Hints

When semantic search returns no results or low-confidence matches, a `hint` field is included by default (`hint_on_empty: true`):

```json
{
  "query": "...",
  "entries": [],
  "count": 0,
  "hint": "No entries matched your query above the similarity threshold (0.25). Try lowering similarity_threshold (e.g., 0.15) for broader matches."
}
```

**Hint messages (`src/handlers/tools/search/semantic-search-helpers.ts`):**

- **Empty index:** `"No entries in vector index. Use rebuild_vector_index to index existing entries."`
- **No matches above threshold:** `"No entries matched your query above the similarity threshold (0.25). Try lowering similarity_threshold (e.g., 0.15) for broader matches."`
- **Low-confidence matches (`QUALITY_FLOOR = 0.5`):** `"Results may be noise — best similarity (0.42) is below quality floor (0.5). Try a more specific query or raise similarity_threshold to filter weak matches."`

**Suppress empty-results hints (programmatic use):**

Passing `hint_on_empty: false` suppresses the empty-results hint when `entries` is empty (note that the low-confidence `< 0.5` quality-gate hint still triggers when non-empty results are all below `0.5`):

```javascript
semantic_search({
  query: "...",
  hint_on_empty: false, // Suppresses empty-results hint
});
```

---

## Technical Details

### Model Information

**Xenova/all-MiniLM-L6-v2:**

- Source: SentenceTransformers library
- Training: Microsoft MS MARCO dataset
- Context window: 256 tokens (~200 words)
- Output: 384-dimensional dense vector

**Performance:**

- Inference speed: 50-100ms per entry
- Memory: ~100MB loaded
- Disk: ~80–90MB on disk (`dtype: 'fp32'` ONNX model + tokenizer)

---

### Embedding Generation

```typescript
async generateEmbedding(text: string): Promise<Float32Array> {
  await this.initialize();
  // Entries are indexed with contextual prefixing (conditional [Tags: ...] and up to 16 [Anchors: ...]):
  // `[${entryType}]${tags.length ? ` [Tags: ${tags.join(', ')}]` : ''}${anchorPaths.length ? ` [Anchors: ${anchorPaths.slice(0, 16).join(', ')}]` : ''} ${content}`
  // Long entries (> 850 chars) are split into up to 6 overlapping 700-char chunks (100-char overlap),
  // micro-batched in ONNX, head-weighted mean-pooled (HEAD_CHUNK_WEIGHT = 1.5 on chunk 0), and L2-normalized.
  const output = await this.pipeline(text, {
    pooling: 'mean',
    normalize: true,
  });
  return new Float32Array(output.data);
}
```

---

### Similarity Calculation

```typescript
public search(
  query: string,
  limit = 10,
  threshold = 0.0,
  workspaceId?: string,
  projectNumber?: number,
): Promise<SemanticSearchResult[]> {
  return this.trackRead(async () => {
    const targetWs = effectiveWorkspace(workspaceId);
    // Validate inputs, clamp safeLimit = Math.min(limit, 10_000), and generate Float32Array embedding
    const queryEmbedding = await this.generateEmbedding(query);
    // Query sqlite-vec k-NN (filter oversampling is performed by the calling tool handlers
    // semantic_search / search_entries before invoking vectorManager.search())
    const results = this.dbAdapter.searchVectors(queryEmbedding, safeLimit, targetWs, projectNumber);
    // Collect candidates with similarity >= threshold, hydrate entries via getEntriesByIds(), and enforce workspace/project isolation
  });
}

// Cosine similarity for normalized vectors from sqlite-vec L2 distance:
const similarity = Math.max(-1, 1 - (row.distance * row.distance) / 2);
// Tool handler default threshold: similarity_threshold = 0.25
```

---

## Model Alternatives

### Custom Embedding Model
You can configure a custom embedding model at startup using the `--embedding-model` CLI flag or `EMBEDDING_MODEL` environment variable. Ensure the new model dimensions match your existing vector index or rebuild the index.

### Current: Xenova/all-MiniLM-L6-v2

**Pros:**

- Fast inference
- Good quality
- Compact size (~80–90MB on disk, ~100MB in memory)
- Low RAM usage

**Cons:**

- 256 token window per chunk (mitigated for long entries by v2 head-weighted chunk pooling across up to 6 overlapping 700-char chunks)
- English-focused

---

### Future Options

**Larger models (better quality, slower):**

- `all-mpnet-base-v2` (420MB, 512 tokens)
- `all-roberta-large-v1` (1.3GB, 512 tokens)

**Multilingual:**

- `paraphrase-multilingual-MiniLM-L12-v2`

**Specialized:**

- Code-specific models
- Domain-specific models

---

## Quick Reference Summary

**1. Use for discovery:**

- Finding related work
- Rediscovering forgotten entries
- Concept-based exploration

**2. Use full-text for specifics:**

- Exact terms
- Known keywords
- Fast lookups

**3. Combine with other searches:**

- Semantic → discover concepts
- Date range → narrow time period
- Full-text → specific entries

**4. Adjust threshold as needed:**

- Start with default (0.25)
- Increase for quality
- Decrease for breadth

---

**Next:** Explore [IO](IO) or [Search Guide](Search).
