# Search Guide

> [!IMPORTANT]
> **Value Proposition:** Memory Journal ranks results with FTS5, date filters, vector similarity, and hybrid reciprocal rank fusion so agents can recover past decisions by keyword, time, or meaning.

Complete guide to the search system for querying project context and providing AI with historical decisions.

---

## Search System

Memory Journal provides four complementary search engines—FTS5 keyword matching, temporal filtering, semantic retrieval, and hybrid ranking:

1. **Full-Text Search** - Find exact keywords (e.g., "Redis caching decision")
2. **Date Range Search** - Find context from specific time periods (e.g., "what did we decide in Q3?")
3. **Semantic Search** - Find conceptually similar work (e.g., find "authentication" when searching for "user login")
4. **Hybrid Search (RRF)** - Combines Full-Text and Semantic using Reciprocal Rank Fusion for high-precision discovery.

**Why This Matters for AI:** Intelligent context retrieval requires multiple strategies. By unifying exact keyword matching, temporal filtering, and conceptual semantic search into a hybrid RRF engine, Memory Journal can surface architectural context across different query phrasings. The `search_entries` tool uses a heuristic `auto` mode by default to pick a strategy, or can be forced into `hybrid` mode.

> [!TIP]
> **Cross-Database Search:** When `TEAM_DB_PATH` is configured and `include_team` is `true` (default), `search_entries` (across `fts`, `semantic`, `hybrid`, and `auto` modes, querying `teamVectorManager` with FTS fallback when team embeddings are unavailable) and `search_by_date_range` automatically merge team results with a `source` marker (`"personal"` or `"team"`), giving you results from both your personal journal and the team database in a single query. Use `team_semantic_search` or `team_search` to query the team database directly, or `cross_team_search` to query across multiple configured team databases simultaneously.

---

## Full-Text Search

### `search_entries` Tool

Fast keyword-based search with result highlighting - **use this when you know the exact terms** in past decisions or implementations.

**Primary AI Use Case:** Find specific technical decisions, architecture choices, or implementation details by exact keywords.

**Parameters:**

- `query` (optional): The search query string (note: `search_entries` requires at least one of `query` or a metadata filter such as `tags`, `entry_type`, `project_number`, `issue_number`, `pr_number`, `pr_status`, `workflow_run_id`, `start_date`, `end_date`, `is_personal`, `anchor_path`, `exclude_invalidated_anchors`, `min_trust_score`, `validation_status`, or `session_id`)
- `mode` (optional): `"auto"` (default), `"fts"`, `"semantic"`, or `"hybrid"`
- `limit` (optional): Max results (default: 10)
- `cursor` (optional): Cursor for pagination (persists the active FTS cascade `strategy` across pages)
- `sort_by` (optional): `"timestamp"` (default), `"importance"`, or `"blended"`
- `exclude_tags` (optional, `string[]`): Exclude entries carrying any of these tags (also supported on `search_by_date_range`, `semantic_search`, `team_search`, `team_search_by_date_range`, and `cross_team_search`)
- `workspace_id` (`string`, optional): Workspace identifier for multi-tenant isolation
- `is_personal`, `project_number`, `issue_number`, `pr_number`, `pr_status`, `workflow_run_id` (optional): Filtering
- `tags`, `entry_type`, `start_date`, `end_date` (optional): Filtering
- `anchor_path` (optional, `string`): Filter entries anchored to a file or directory prefix (case-sensitive BINARY prefix/exact match, backslash-normalized; supports `file#symbol`, or `file:line`/`file:Lstart-Lend`)
- `exclude_invalidated_anchors` (optional, `boolean`): Exclude entries having any linked anchor marked `invalidated`
- `min_trust_score` (optional, `0.0–1.0`): Filter entries with `trust_score >= min_trust_score` (while omitted raw DB `trust_score` defaults to `0.5` in SQL filters, unaudited `commit` entries carry an explicit `trust_score = 0.25` baseline — see [Audit-Driven Trust](Audit-Driven-Trust) — so `min_trust_score: 0.5` excludes unaudited commits)
- `validation_status` (optional, `'passed' | 'none' | 'failed'`): Filter entries by verification state
- `session_id` (optional, `string`): Explicitly filter entries from a specific conversation/session UUID (Code Mode never auto-injects the active top-level `session_id` into `search_entries`, `team_search`, or `cross_team_search`)
- `compact` (optional, `boolean`): Strip nullable metadata fields and default `max_content_chars` to `300` for dense result scanning
- `max_content_chars` (optional, `integer`, `50–50000`): Surrogate-safe content truncation with `truncated: true` and `contentLength` metadata
- `max_content_bytes` (optional, `integer`, `50–150000`; alias `maxContentBytes`): Zero-allocation code-point-safe UTF-8 byte truncation reserving 3 bytes for `'…'` so returned `content` never exceeds `max_content_bytes` UTF-8 bytes while preserving original `contentLength` (when combined with `max_content_chars`, the tighter bound wins with a single `'…'`)
- `include_neighbors` (optional, `boolean`): Attach tenant-isolated 1-hop relationship summaries (`neighbors`, capped at 5 per entry and 100 unique peers total, ordered by signal priority `blocked_by > caused > resolved > implements > evolves_from > other`, preferring non-`commit-narrative` peers before `rel_id DESC` tie-breaking, with post-`LIMIT` 512-byte preview hydration)
- `include_team` (optional, default `true`): Merges `TEAM_DB_PATH` across `fts`, `semantic`, `hybrid`, and `auto` modes in `search_entries` (querying `teamVectorManager` with FTS fallback when team embeddings are unavailable) and in `search_by_date_range`. When defaulted, team results are silently omitted if unauthorized or unscoped; explicit `include_team: true` enforces Team RBAC, OAuth `team` scope, and scoped `project_number`.
- `include_archived` (optional): Honored on FTS, hybrid, and semantic filtering
- `include_facets` (optional): Include facet distributions (tags, entry types) for the search results
- `include_highlights` (optional): Include bounded `«...»` highlight snippets universally across `fts`, `trigram`, `fts_relaxed`, `like`, `hybrid`, and `semantic` modes
- `fts_weight`, `semantic_weight` (optional): Weight multipliers for hybrid search (default: 1.0)
- `fuzzy_match` (optional, boolean): Enable Levenshtein typo-tolerant matching (`maxDistance = 2`) against the journal's tag and entry-type ontology when exact FTS yields no results. `exact_match: true` maps to `fuzzy_match: false` and disables the relaxed multi-term OR cascade; `exact_match: false` sets `fuzzy_match: true` and `auto_correct: true`. With default agent healing enabled (`MCP_AGENT_HEALING !== 'false'`), `fuzzy_match: true` with `auto_correct` omitted also auto-enables `auto_correct: true` in both direct MCP and Code Mode, except on `cross_team_search` (disabled only when `MCP_AGENT_HEALING=false`, where `fuzzy_match: true` leaves `auto_correct: false`).
- `auto_correct` (optional, boolean): Automatically re-run search with the corrected query when Levenshtein fuzzy matching finds a high-confidence match (`distance <= 1`)

**Basic Usage (Finding Past Decisions):**

```javascript
search_entries({
  query: "PostgreSQL decision", // Find that database architecture decision
  limit: 10,
  mode: "hybrid" // "auto" (default), "fts", "semantic", or "hybrid"
});
```

**With filtering:**

```javascript
search_entries({
  query: "lazy loading startup",
  limit: 5,
  is_personal: false,
  workspace_id: "default",
});
```

**Output (`EntriesListOutputSchema`):**

```json
{
  "success": true,
  "entries": [
    {
      "id": 42,
      "entryType": "technical_achievement",
      "content": "Implemented lazy loading for ML dependencies - startup improved...",
      "timestamp": "2025-10-04T16:45:30.000Z",
      "isPersonal": false,
      "importanceScore": 0.68,
      "source": "personal"
    },
    {
      "id": 38,
      "entryType": "research",
      "content": "Researching lazy initialization patterns for performance...",
      "timestamp": "2025-10-03T14:20:15.000Z",
      "isPersonal": false,
      "importanceScore": 0.42,
      "source": "personal"
    }
  ],
  "count": 2,
  "searchMode": "fts (auto)",
  "matchStrategy": "fts",
  "degraded": false
}
```

### How It Works

**Search Modes & Hybrid RRF:**

The `search_entries` tool supports a `mode` parameter with four strategies:

- `fts` - Standard FTS5 keyword matching with BM25 (automatically merges `TEAM_DB_PATH` results when `include_team: true`).
- `semantic` - Vector similarity search (default `0.25` similarity threshold; merges `teamVectorManager` hits with FTS fallback when `TEAM_DB_PATH` is configured and `include_team: true`; use `team_semantic_search` to query only the team index).
- `hybrid` - Executes both FTS and Semantic searches concurrently (using a broader `0.15` vector similarity threshold to maximize candidate recall) across the personal store and (when `TEAM_DB_PATH` is configured and `include_team: true`) the team store (`teamDb` + `teamVectorManager`), merging results with Reciprocal Rank Fusion (RRF) and collapsing personal/team mirror pairs. Both the FTS and vector legs honor `include_archived`.
- `auto` (Default) - Uses a deterministic 3-rule classifier (`classifyQuery` in `src/handlers/tools/search/auto.ts`) to analyze your query (with automatic fallback to `fts` if `vectorManager` is unavailable):
  1. **Empty/whitespace or quoted phrases** (`"..."`) -> `fts`
  2. **Short keyword queries** (1–2 words) -> `fts`
  3. **Multi-word queries** (3+ words, unquoted) -> `hybrid`

**SQLite FTS5 Search & Strategy Cascade (`matchStrategy`):**

- Content search via FTS5 `MATCH` with BM25 relevance ranking, cascading cleanly on page-1 zero-hit queries:
  1. **`fts`** (`fts_content`, Porter unicode61 tokenizer) — exact/stemmed terms, phrases, prefix (`auth*`), and boolean `AND`/`OR`/`NOT`
  2. **`trigram`** (`fts_trigram`, trigram tokenizer with `detail=none`) — indexed substring matching for `>= 3`-char non-wildcard tokens (`fts.content LIKE ?` via `INDEX 32:L0` + exact `ESCAPE '\'` verification across all tokens, `degraded: false`), ideal for error codes, mid-word identifiers, and file paths
  3. **`fts_relaxed`** — relaxed multi-term `OR` over multi-term non-quoted queries without explicit `OR`/`NOT` operators (`degraded: false`, weighted `0.5×` in hybrid RRF; plain 4+ word prose skips `trigram` first, single hyphenated slugs skip relaxed-OR, and `exact_match: true` disables it)
  4. **`like`** — substring `LIKE` fallback for punctuation-only or `< 3`-char zero-hit queries (`degraded: true`)
- The resolved strategy is returned in `matchStrategy` and encoded in `next_cursor` so subsequent pages preserve the same retrieval tier.
- Universal query term highlighting: when `include_highlights: true`, returns a top-level `highlights: [{ id, snippet, source }]` array using guillemets `«...»` via FTS5 `snippet(...)` on `fts`/`fts_relaxed` and bounded JS term excerpts on `trigram`/`like`/`hybrid`/`semantic`.

**How Multi-Keyword Matching Works:**

- Query is split on whitespace into individual terms
- FTS5 MATCH operator provides BM25 relevance ranking
- All terms must match for an entry to appear in results (implicit AND)
- Phrase matching with quotes and prefix matching with `*` are supported
- Compound tokens containing `.`, `/`, `:`, or `@` (e.g., `AGENTS.md`, `@scope/pkg`, `memory://agent-context`) are automatically quoted as exact FTS5 phrases; hyphenated tokens without those delimiters (e.g., `"CMS-04"`, `"memory-journal-mcp"`) split on `-` unless wrapped in double quotes (single hyphenated slugs also skip `fts_relaxed` OR fallback)
- Matched terms are highlighted in result snippets when `include_highlights: true` is passed across all search modes (`fts`, `trigram`, `fts_relaxed`, `like`, `hybrid`, and `semantic`), returning bounded snippets in a top-level `highlights: [{ id, snippet, source }]` array using guillemets `«...»` (`snippet(fts_content, 0, '«', '»', '…', 64)` on FTS5 matches, with bounded term excerpts for trigram/hybrid/semantic hits)
- Queries whose FTS5 expression fails after sanitization (such as punctuation-only queries like `()[]{}`) fall back to `LIKE` matching (`degraded: true`)

> [!NOTE]
> This uses FTS5 for ranked full-text search with automatic cascade to `fts_trigram` (for `>= 3`-char substrings, `degraded: false`) and `fts_relaxed` (unless `exact_match: true`). Boolean operators (`AND`/`OR`/`NOT`, matched case-insensitively and normalized to uppercase), phrase search (`"exact phrase"`), and prefix matching (`optim*`) **are** supported directly. Punctuation-only or `< 3`-char zero-hit queries fall back to LIKE matching (`degraded: true`). Highlighting requires passing `include_highlights: true` and returns snippets in a top-level `highlights: [{ id, snippet, source }]` array using guillemets `«...»` across all search modes. Use `semantic_search` for conceptual matching.

**Examples:**

```javascript
// Multiple terms — all must appear in the entry
search_entries({ query: "database performance" });

// Specific technical term
search_entries({ query: "lazy loading" });

// Narrow by topic (3+ word queries default to "hybrid (auto)" unless mode: "fts" is passed)
search_entries({ query: "PostgreSQL connection pooling", mode: "fts" });

// Punctuation & special characters sanitized automatically
search_entries({ query: "C++ memory-leak (urgent)", mode: "fts" });
```

### Best Practices

**Good queries:**

- ✅ `"performance optimization"` - Specific
- ✅ `lazy loading startup` - Multiple keywords
- ✅ `bug fix database` - Related terms

**Poor queries:**

- ❌ `()[]{}` - Unsafe characters like `()[]{}` are stripped before FTS5 execution; queries containing only special characters fall back to `LIKE` matching (`degraded: true`)
- ❌ `a` - Too common
- ❌ Single letter searches

---

## Date Range Search

### `search_by_date_range` Tool

Filter entries by date with additional criteria.

**Parameters:**

- `start_date` (required, `YYYY-MM-DD`). With agent healing enabled (both direct MCP and Code Mode), omitting `start_date` when `end_date` is set defaults `start_date` to `'1970-01-01'`.
- `end_date` (required, `YYYY-MM-DD`). With agent healing enabled (both direct MCP and Code Mode), omitting `end_date` when `start_date` is set defaults `end_date` to today's UTC date.
- `workspace_id` (`string`, optional): Workspace identifier for multi-tenant isolation
- `entry_type`, `tags`, `is_personal`, `project_number`, `issue_number`, `pr_number`, `workflow_run_id` (optional): Filtering criteria
- `sort_by` (optional): `"timestamp"` (default) or `"importance"`
- `exclude_tags` (optional, `string[]`): Exclude entries carrying any of these tags
- `limit` (optional): Max results (default: 500, max: 500)
- `cursor` (optional): Pagination cursor
- `compact` (optional, `boolean`): Strip null/empty metadata fields and cap returned entry `content`
- `max_content_chars` (optional, `number`, `50–50000`): Truncate returned entry `content` to a custom character budget
- `max_content_bytes` (optional, `integer`, `50–150000`; alias `maxContentBytes`): Code-point-safe UTF-8 byte truncation (`<= max_content_bytes` UTF-8 bytes including `'…'`) with `truncated: true` and original `contentLength`
- `include_team` (optional, default `true`): Merge `TEAM_DB_PATH` results
- `include_archived` (optional): Include archived entries

**Basic Usage:**

```javascript
search_by_date_range({
  start_date: "2025-10-01",
  end_date: "2025-10-31",
});
```

**With filters:**

```javascript
search_by_date_range({
  start_date: "2025-10-01",
  end_date: "2025-10-31",
  tags: ["performance", "optimization"],
  entry_type: "technical_achievement",
  is_personal: false,
  workspace_id: "default",
});
```

**Output:**

```json
{
  "success": true,
  "entries": [
    {
      "id": 42,
      "entryType": "technical_achievement",
      "content": "Implemented lazy loading for ML dependencies...",
      "timestamp": "2025-10-04T16:45:30.000Z",
      "isPersonal": false,
      "source": "personal"
    },
    {
      "id": 38,
      "entryType": "research",
      "content": "Researching lazy initialization patterns...",
      "timestamp": "2025-10-03T14:20:15.000Z",
      "isPersonal": false,
      "source": "personal"
    }
  ],
  "count": 2,
  "degraded": false
}
```

### Use Cases

**Sprint reviews:**

```javascript
search_by_date_range({
  start_date: "2025-10-01",
  end_date: "2025-10-14",
  tags: ["sprint-15"],
});
```

**Monthly summaries:**

```javascript
search_by_date_range({
  start_date: "2025-10-01",
  end_date: "2025-10-31",
  is_personal: false,
});
```

**Milestone tracking:**

```javascript
search_by_date_range({
  start_date: "2025-01-01",
  end_date: "2025-12-31",
  entry_type: "technical_achievement",
});
```

---

## Semantic Search

### `semantic_search` Tool

Find conceptually similar entries using ML embeddings.

**Included by default!** No additional installation required - uses @huggingface/transformers in pure JavaScript.

**Key Parameters:**

- `query` (optional if using `entry_id`): Natural language search query
- `entry_id` (optional): Find entries semantically related to this existing entry ID
- `limit` (optional): Max results (default: 10)
- `similarity_threshold` (optional): Minimum cosine similarity 0.0–1.0 (default: `0.25`)
- `workspace_id` (`string`, optional): Workspace identifier for multi-tenant isolation
- `is_personal`, `project_number`, `issue_number`, `pr_number`, `workflow_run_id`, `tags`, `exclude_tags`, `entry_type`, `start_date`, `end_date`, `include_team` (default `true`; when authorized and team vector search is configured, queries the team vector index alongside the personal index and merges/deduplicates hits by similarity), `include_archived`, `hint_on_empty` (optional): Filtering and response flags

**Basic Usage:**

```javascript
semantic_search({
  query: "improving application startup time",
  limit: 5,
});
```

**With threshold:**

```javascript
semantic_search({
  query: "performance optimization strategies",
  limit: 3,
  similarity_threshold: 0.5,
  is_personal: false,
  workspace_id: "default",
});
```

**Output (`SemanticSearchOutputSchema`):**

```json
{
  "success": true,
  "query": "improving application startup time",
  "entries": [
    {
      "id": 42,
      "entryType": "technical_achievement",
      "content": "Implemented lazy loading for ML dependencies...",
      "timestamp": "2025-10-04T16:45:30.000Z",
      "isPersonal": false,
      "similarity": 0.69,
      "source": "personal"
    },
    {
      "id": 38,
      "entryType": "research",
      "content": "Researching lazy initialization patterns...",
      "timestamp": "2025-10-03T14:20:15.000Z",
      "isPersonal": false,
      "similarity": 0.52,
      "source": "personal"
    }
  ],
  "count": 2
}
```

### How It Works

**Vector Embeddings:**

- Model: `Xenova/all-MiniLM-L6-v2` (via @huggingface/transformers)
- Dimensions: 384
- Storage: sqlite-vec virtual table (vec_embeddings, float[384])
- Similarity: Cosine similarity

**First Use:**

- Loads model (~80–90MB on disk, ~100MB in memory)
- Takes ~5 seconds first time
- Subsequent searches: <1 second

**Similarity Scores:**

- 1.0 = Identical
- 0.7+ = Very similar
- 0.5-0.7 = Moderately similar
- 0.25-0.5 = Somewhat similar
- <0.25 = Not similar (filtered out by default)

### Use Cases

**Concept-based search:**

```javascript
// Find entries about performance even if they don't use that word
semantic_search({
  query: "making things faster and more efficient",
});
```

**Find related work:**

```javascript
// Find similar implementations
semantic_search({
  query: "lazy loading pattern for improving startup performance",
});
```

**Discover connections:**

```javascript
// Find entries you might have forgotten about
semantic_search({
  query: "debugging concurrent database access issues",
});
```

---

## Cross-Team Federated Search

### `cross_team_search` Tool

Search across multiple configured team databases (`TEAM_DB_PATH`—automatically included under label `"primary"`—plus any `ADDITIONAL_TEAM_DBS` JSON map entries) simultaneously in parallel for organization-wide discovery. Each returned entry is tagged with its originating `team_db` label, and unreachable databases degrade gracefully without failing the overall query.

**Parameters:**

- `query` (required): Search query string (1–250 characters)
- `team_dbs` (optional, string[]): Specific team DB labels to search (omit to search all configured team DBs)
- `workspace_id` (optional, string): Optional workspace isolation identifier
- `project_number` (required, integer): Explicit positive integer GitHub Project number bound to the workspace (auto-resolved from registered `workspace_id` / `DEFAULT_PROJECT_NUMBER` when scope healing applies; fails closed with `ValidationError` if unresolved)
- `tags` (optional, string[]): Filter by tags
- `exclude_tags` (optional, string[]): Exclude entries carrying any of these tags
- `entry_type` (optional, string): Filter by entry type
- `start_date` / `end_date` (optional, `YYYY-MM-DD`): Date range filter
- `limit` (optional, integer): Max results (default: 20, max: 500)
- `sort_by` (optional): `"timestamp"` (default) or `"importance"` (forwards `sortBy` to each federated team database and merges results by `importanceScore` descending with timestamp tie-breaking)
- `include_archived` (optional, boolean): Include archived entries (default: `false`)
- `anchor_path` (optional, string): Filter by relative code anchor file, directory prefix, or `file#symbol`
- `exclude_invalidated_anchors` (optional, boolean): Exclude entries having any `invalidated` anchor (default: `false`)
- `min_trust_score` (optional, number): Minimum `trust_score` (`0.0–1.0`; while omitted raw DB `trust_score` defaults to `0.5` in SQL filters, unaudited `commit` entries carry explicit `trust_score = 0.25`, so `min_trust_score: 0.5` excludes them)
- `validation_status` (optional, string): Filter by `validation_status` (`'passed'`, `'none'`, or `'failed'`)
- `session_id` (optional, string): Filter by originating agent `session_id`
- `compact` (optional, boolean): Strip nullable metadata fields and truncate content (default: `false`, defaults `max_content_chars` to `300`)
- `max_content_chars` (optional, integer): Maximum content characters per entry (`50–50000`)
- `max_content_bytes` (optional, integer): Maximum UTF-8 content bytes per entry (`50–150000`, code-point-safe; tighter bound wins when paired with `max_content_chars`)
- `include_neighbors` (optional, boolean): Attach up to 5 store-isolated 1-hop relationship neighbors per entry, ranked `blocked_by > caused > resolved > implements > evolves_from > other` with non-`commit-narrative` peer tie-breaking (default: `false`)
- `fuzzy_match` (optional, boolean): Enable typo-tolerant matching (default: `false`)

**Output (`CrossTeamSearchOutputSchema`):**

```json
{
  "success": true,
  "entries": [
    {
      "id": 15,
      "entryType": "project_decision",
      "content": "Adopted shared OAuth JWKS discovery across services...",
      "timestamp": "2026-03-10T14:00:00.000Z",
      "isPersonal": false,
      "team_db": "platform-team",
      "author": "alice",
      "importanceScore": 0.78
    }
  ],
  "count": 1,
  "searched_dbs": ["platform-team", "core-team"],
  "matchStrategy": "fts",
  "degraded": false
}
```
*(When `fuzzy_match` produces spelling corrections with no exact hits, `suggestions: string[]` is also returned.)*

---

## Importance-Sorted Search

Personal and team search/listing tools (`search_entries`, `search_by_date_range`, `get_recent_entries`, `cross_team_search`, `team_search`, `team_search_by_date_range`, `team_get_recent`) support a `sort_by` parameter that switches result ordering from chronological to importance-ranked.

### Usage

```javascript
// Search by importance instead of recency
search_entries({
  query: "authentication",
  sort_by: "importance",  // default: "timestamp"
  limit: 10,
});

// Recent entries ranked by importance
get_recent_entries({
  limit: 10,
  sort_by: "importance",
});

// Date range sorted by importance
search_by_date_range({
  start_date: "2026-01-01",
  end_date: "2026-03-31",
  sort_by: "importance",
});
```

### How It Works

When `sort_by: "importance"` is used, each entry in the result set includes a computed `importanceScore` (base score `0.0–1.0` from four core factors, scaled by anchor and trust/validation multipliers up to `1.80`):

| Factor               | Weight | Calculation                       |
| -------------------- | ------ | --------------------------------- |
| Significance / Impact| 30%    | Combines `significanceType` and `impact_score` (`MAX(impact_score, significance_type ? 0.5 : 0.0)`) |
| Relationship Count   | 35%    | min(relationshipCount / 5, 1.0)   |
| Causal Relationships | 20%    | min(causalCount / 3, 1.0)         |
| Recency              | 15%    | max(0, 1 − daysOld / 90)         |

In the canonical importance engine, the base weighted sum is scaled by `anchorMultiplier * trustMultiplier` (derived from `entry_anchors`, `trust_score`, and `validation_status`, where `trustMultiplier = MAX(0.1, 0.65 + 1.15 * COALESCE(trust_score, 0.25) + (validation_status === 'failed' ? -0.55 : 0.0))` — scaling `0.9375x` at the `0.25` unaudited baseline up to `1.80x` at `trust_score = 1.0`, capping total `importanceScore` at `1.80`; see [Audit-Driven Trust](Audit-Driven-Trust)), directly modifying runtime importance scoring. Across both search rankings (`buildImportanceSqlExpression` / `getEntriesByIdsWithImportance`) and single-entry inspection (`calculateImportance` in `get_entry_by_id`), a set `significanceType` contributes a baseline raw score of `0.5` (`MAX(impact_score, 0.5)`). When inspecting an individual entry via `get_entry_by_id`, `importanceBreakdown` exposes the combined multiplier as `trustModifier` (`round2(anchorMultiplier * trustMultiplier)`). For FTS and date-range queries, the canonical formula is computed inline in SQL and rounded with `ROUND(..., 2)` to match 2-decimal JS rounding so `ORDER BY importanceScore DESC, timestamp DESC, id DESC` pagination never duplicates or skips rows across pages (zero N+1 overhead); for semantic and hybrid search modes, scores are computed post-fetch.

### Response Format

When `sort_by: "importance"` is active, each entry includes the computed score:

```json
{
  "entries": [
    {
      "id": 42,
      "content": "Architecture decision...",
      "importanceScore": 0.72,
      "significanceType": "decision"
    },
    {
      "id": 38,
      "content": "Research notes...",
      "importanceScore": 0.45
    }
  ]
}
```

In FTS/keyword search (`db.searchEntries`, including `search_entries` in `fts`/`auto`-fts mode, `cross_team_search`, `team_search`, and `team_get_recent`), `importanceScore` is always attached (hydrated in a single batched pass when `sort_by` is `"timestamp"`, or computed inline in SQL when `sort_by` is `"importance"` or `"blended"` where supported). By contrast, in `search_by_date_range`, `get_recent_entries` (without `is_personal` filter), `team_search_by_date_range`, and semantic/hybrid modes of `search_entries`, `importanceScore` is computed and returned when `sort_by` is explicitly set to `"importance"` (or `"blended"` where supported). Note that `sort_by: "blended"` applies only to `search_entries`, `team_search`, `team_get_recent`, and `team_search_by_date_range`, whereas `get_recent_entries`, `search_by_date_range`, and `cross_team_search` accept only `"timestamp"` or `"importance"`.

> [!TIP]
> **When to use importance sorting:** Use `sort_by: "importance"` when you want to surface the most structurally significant entries (decisions, milestones, highly-connected nodes) rather than just the most recent. This is especially useful for context retrieval before major decisions or when reviewing a large date range.

---

## Search Comparison

| Feature          | Full-Text | Date Range  | Semantic    | Hybrid (RRF) |
| ---------------- | --------- | ----------- | ----------- | ------------ |
| **Speed**        | Fast      | Fast        | Medium      | Medium       |
| **Precision**    | High      | High        | Variable    | Highest      |
| **Use Case**     | Keywords  | Time-based  | Concepts    | Combined keyword + conceptual |
| **Highlighting** | Yes (`include_highlights: true` -> `highlights: [{ id, snippet, source }]` with `«...»`) | No          | Yes (`search_entries` with `include_highlights: true`) | Yes (`include_highlights: true`) |
| **Dependencies** | None      | None        | Built-in ML | Built-in ML  |
| **Filters**      | All filters | `search_by_date_range` filters (no `pr_status`; use `search_entries` with `start_date`/`end_date` to filter by `pr_status`) | `semantic_search` filters (no `pr_status`; use `search_entries` with `mode: "semantic"` to filter by `pr_status`) | All filters |
| **Sort by**      | BM25 rank / Timestamp (merged or filter-only), Importance, Blended (FTS5 queries) | Timestamp, Importance | Cosine similarity (`semantic_search`, no `sort_by`); Cosine similarity (default / `sort_by: "timestamp"`), Importance, Blended (`search_entries` with `mode: "semantic"`) | RRF score (default / `sort_by: "timestamp"`), Importance, Blended (`search_entries`) |

---

## Search Strategies

### Strategy 1: Start with Full-Text

```javascript
// 1. Try keywords first
search_entries({ query: "performance optimization" });

// 2. If too many results, add filters
search_entries({
  query: "performance optimization",
  is_personal: false,
});

// 3. If still too many, use date range
search_by_date_range({
  start_date: "2025-10-01",
  end_date: "2025-10-31",
  tags: ["performance"],
});
```

### Strategy 2: Use Semantic for Discovery

```javascript
// When you're not sure of exact keywords
semantic_search({
  query: "strategies for reducing initialization overhead",
  limit: 10,
});

// Then use full-text on specific entries found
```

### Strategy 3: Combine Multiple Searches

```javascript
// 1. Date range to narrow down
const oct_entries = search_by_date_range({
  start_date: "2025-10-01",
  end_date: "2025-10-31",
});

// 2. Full-text within that period
search_entries({ query: "performance" });

// 3. Semantic to find related concepts
semantic_search({ query: "optimization techniques" });
```

### Strategy 4: Structural, Compact & Graph-Enriched Hybrid Recall

```javascript
// Single-call hybrid recall with structural filters, token-saving compact output,
// universal highlights, and tenant-isolated 1-hop causal neighbors
search_entries({
  query: "vector index background rebuild",
  mode: "hybrid",
  exclude_tags: ["commit-narrative"],
  anchor_path: "src/vector/",
  exclude_invalidated_anchors: true,
  min_trust_score: 0.7,
  validation_status: "passed",
  compact: true,
  include_highlights: true,
  include_neighbors: true,
  limit: 10,
});
```

---

## Search Limitations

> [!NOTE]
> Full-text search uses FTS5 with BM25 relevance ranking and a 4-stage cascade (`fts` → `trigram` `detail=none` for `>= 3`-char substrings with `degraded: false` → `fts_relaxed` unless `exact_match: true` → `like` with `degraded: true` only for punctuation-only or `< 3`-char zero-hit queries). Boolean operators (`AND`/`OR`/`NOT`, matched case-insensitively and normalized to uppercase), phrase search (`"exact phrase"`), and prefix matching (`optim*`) are supported.

**Size limits:**

- `query`: max 250 characters (`cross_team_search` also requires min 1 character)
- `cursor`: max 500 characters (`search_entries`, `search_by_date_range`)
- `workspace_id`: max 255 characters; `session_id`: max 255 characters; `anchor_path`: max 500 characters
- `max_content_chars`: `50–50,000` characters (`compact: true` defaults to `300`)
- `max_content_bytes`: `50–150,000` UTF-8 bytes (`search_entries`, `search_by_date_range`, `get_recent_entries`, `team_search`, `cross_team_search`; alias `maxContentBytes`, fail-closed on conflicting snake/camel values)
- `tags` / `exclude_tags`: max 100 items × 100 characters each on `search_entries`, `search_by_date_range`, and `cross_team_search` (`team_dbs`: max 50 items × 100 characters on `cross_team_search`)
- `limit`: max 500 results per query (`MAX_QUERY_LIMIT`)
- Entry `content`: max 50,000 characters (`MAX_CONTENT_LENGTH`); batch operations: max 50 items (`MAX_BATCH_SIZE`)

See [Schema](Schema) for the full database schema and constraint reference.

**For advanced matching needs**, use `semantic_search` which finds conceptually related content using ML embeddings:

```javascript
// Find entries about optimization even if they use different wording
semantic_search({
  query: "performance optimization techniques",
  similarity_threshold: 0.25,
  limit: 10,
});
```

See **[Semantic Search](Semantic-Search)** for full documentation.

---

## Search Tips

### Improve Full-Text Results

**Use specific terms:**

- ✅ "lazy loading pattern"
- ❌ "loading"

**Multiple keywords:**

- ✅ "database connection pool leak"
- ❌ "problem"

**Use tags:**

```javascript
// More effective than text search for categorization
search_entries({ query: "optimization", is_personal: false });
```

### Improve Semantic Results

**Be descriptive:**

- ✅ "techniques for reducing application startup latency"
- ❌ "faster startup"

**Use context:**

- ✅ "debugging concurrent database locking in multi-threaded Python applications"
- ❌ "database locks"

**Adjust threshold:**

```javascript
// Strict (high quality, fewer results)
semantic_search({ query: "...", similarity_threshold: 0.6 });

// Loose (more results, lower quality)
semantic_search({ query: "...", similarity_threshold: 0.2 });
```

---

## Troubleshooting

### No Results

**Check:**

- Spelling of search terms
- Try broader terms
- Remove filters
- Check date range is correct
- Verify entries exist

**Solutions:**

- Try broader or shorter search terms
- Try semantic search
- Browse with `get_recent_entries`

### Too Many Results

**Solutions:**

- Add more specific keywords
- Use filters (`is_personal`, `entry_type`)
- Use date range
- Increase similarity threshold (semantic)

### Semantic Search Not Working

**Check:**

- Check vector index status (`itemCount`, `formatVersionStale`, `rebuildInProgress`, and `rebuildProgress`) using `get_vector_index_stats` (or `team_get_vector_index_stats`) or `memory://health`
- Rebuild the index if `itemCount` is `0` or `formatVersionStale` is `true` using `rebuild_vector_index` / `team_rebuild_vector_index` (pass `background: true` for large `> 1,000`-entry corpora inside Code Mode, or run CLI `memory-journal-mcp admin rebuild-index [--team] --all-workspaces`)
- Lower `similarity_threshold` (default: `0.25`) if valid conceptual matches are being filtered out
- Check server logs for model initialization or network errors during initial HuggingFace model download (`Xenova/all-MiniLM-L6-v2`)

---

## Performance

### Search Speed

**Full-Text (FTS5):**

- Small DB (<1000 entries): <10ms
- Medium DB (1000-10000): <50ms
- Large DB (>10000): <200ms

**Date Range:**

- Fast (indexed by timestamp)
- <10ms for most queries

**Semantic:**

- First search: ~5s (model load)
- Subsequent: 50-200ms
- Depends on index size

### Optimization Tips

1. **Use specific queries** - Faster than broad searches
2. **Limit results** - Default 10 is good
3. **Filter early** - Use `is_personal` to reduce search space
4. **Tag-based filtering** - Very fast with indexes

---

## AI-Powered Documentation Search

In addition to the built-in search tools, you can use the **[Adamic AI Search](https://search.adamic.tech)** to search across all MCP server documentation:

- **Coverage:** All tools across MySQL MCP, PostgreSQL MCP, and Memory Journal MCP
- **Intelligent Search:** AI-powered semantic search across GitHub wikis, Gists, and documentation
- **Quick Access:** Search across all supported MCP servers in the ecosystem
- **Real-World Examples:** Find usage patterns and best practices

**Use AI Search for:**

- Finding tools across multiple MCP servers
- Discovering related functionality in other servers
- Cross-referencing documentation
- Getting comprehensive answers about the MCP ecosystem

---

- **[Prompts](Prompts)** — Guided workflow prompts for standups, retrospectives, and journal optimization

**Next:** Explore [Examples](Examples) or learn about [Tools](Tools).
