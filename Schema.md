# Database Schema

> [!IMPORTANT]
> **Value Proposition:** Memory Journal's schema is designed for efficient AI retrieval. By utilizing native FTS5, vector search, and indexed relationships, your AI can reliably pull context from large datasets.

Complete reference for Memory Journal's SQLite database schema - the persistent storage layer for project context.

**Schema Design:** Optimized for three critical AI context operations: fast entry retrieval, relationship graph traversal, and full-text search.

---

## Overview

Memory Journal uses SQLite via `better-sqlite3-multiple-ciphers` (aliased as `better-sqlite3`):

- Native file-based database with WAL mode
- FTS5 full-text search with BM25 ranking
- Foreign key constraints
- Comprehensive indexes
- Automatic schema migrations

---

## Core Tables

### `memory_journal`

Main table storing journal entries.

```sql
CREATE TABLE memory_journal (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    entry_type TEXT NOT NULL,
    content TEXT NOT NULL,
    timestamp TEXT DEFAULT CURRENT_TIMESTAMP,
    is_personal INTEGER DEFAULT 1,
    significance_type TEXT,
    auto_context TEXT,
    deleted_at TEXT,
    is_archived INTEGER DEFAULT 0,
    version INTEGER NOT NULL DEFAULT 1,
    workspace_id TEXT DEFAULT 'default',
    -- GitHub Projects
    project_number INTEGER,
    project_owner TEXT,
    -- GitHub Issues & PRs
    issue_number INTEGER,
    issue_url TEXT,
    pr_number INTEGER,
    pr_url TEXT,
    pr_status TEXT,
    -- GitHub Actions
    workflow_run_id INTEGER,
    workflow_name TEXT,
    workflow_status TEXT,
    -- Analysis
    trust_score REAL DEFAULT 0.5,
    validation_status TEXT DEFAULT 'none',
    impact_score REAL DEFAULT 0.0,
    session_id TEXT,
    -- Team databases only
    author TEXT,
    origin_personal_id INTEGER
);
```

**Columns:**

| Column              | Type    | Nullable | Description                                                      |
| ------------------- | ------- | -------- | ---------------------------------------------------------------- |
| `id`                | INTEGER | No       | Primary key (auto-increment)                                     |
| `entry_type`        | TEXT    | No       | Type of entry (personal_reflection, technical_achievement, etc.) |
| `content`           | TEXT    | No       | Entry content (non-empty Markdown/text)                          |
| `timestamp`         | TEXT    | Yes      | ISO 8601 timestamp (auto-set)                                    |
| `is_personal`       | INTEGER | Yes      | 1 = personal, 0 = project (default: 1)                           |
| `significance_type` | TEXT    | Yes      | Significance marker (milestone, breakthrough, architecture, etc.) |
| `auto_context`      | TEXT    | Yes      | JSON string of Git/GitHub context                                |
| `deleted_at`        | TEXT    | Yes      | Soft delete timestamp (NULL = not deleted)                       |
| `is_archived`       | INTEGER | Yes      | 1 = archived, 0 = active (default: 0)                            |
| `version`           | INTEGER | No       | Concurrency version (default: 1)                                 |
| `project_number`    | INTEGER | Yes      | GitHub Project number                                   |
| `project_owner`     | TEXT    | Yes      | GitHub Project owner (user or org)                      |
| `issue_number`      | INTEGER | Yes      | GitHub Issue number                                     |
| `issue_url`         | TEXT    | Yes      | Full URL to GitHub Issue                                |
| `pr_number`         | INTEGER | Yes      | Pull Request number                                     |
| `pr_url`            | TEXT    | Yes      | Full URL to Pull Request                                |
| `pr_status`         | TEXT    | Yes      | PR status: draft/open/merged/closed                     |
| `workflow_run_id` | INTEGER | Yes | GitHub Actions workflow run ID |
| `workflow_name` | TEXT | Yes | Workflow name for quick reference |
| `workflow_status` | TEXT | Yes | Workflow status: queued/in_progress/completed |
| `workspace_id`      | TEXT    | Yes      | Workspace ID for data isolation. Bound to automated project registration via `memory-journal-mcp project create` or `registerProject` (default: 'default')             |
| `trust_score`       | REAL    | Yes      | Content trust/veracity score (`0.0–1.0`; SQL DDL `DEFAULT 0.5` on raw entry inserts, whereas unaudited `commit` entries write an explicit `0.25` baseline and `importance.ts` evaluates `COALESCE(e.trust_score, 0.25)`; see [Audit-Driven Trust](Audit-Driven-Trust)) |
| `validation_status` | TEXT    | Yes      | Code verification state (passed, none, failed)        |
| `impact_score`      | REAL    | Yes      | Blast radius/significance multiplier (0.0+)                      |
| `session_id`        | TEXT    | Yes      | Session identifier (Conversation ID)                             |
| `author` | TEXT | Yes | Author name (identifies who shared the entry; Team DB only, migration 007) |
| `origin_personal_id` | INTEGER | Yes | Personal entry ID back-reference for mirrored entries (Team DB only, migration 020) |

Create and update still write the documented defaults for columns that are nullable in SQL (`timestamp`, `is_personal`, `is_archived`, `workspace_id`, `trust_score`, `validation_status`, `impact_score`, `tags.usage_count`, `relationships.created_at`, `entry_anchors.status`, `entry_revisions.changed_at`, `analytics_snapshots.created_at`, `schema_migrations.applied_at`).

**Indexes:**

```sql
CREATE INDEX idx_memory_journal_deleted ON memory_journal(deleted_at);
-- Composite covering & partial indexes (migrations 001–038)
CREATE INDEX idx_memory_journal_recent ON memory_journal(deleted_at, timestamp DESC, id DESC);
CREATE INDEX idx_memory_journal_ws_active_recent ON memory_journal(workspace_id, timestamp DESC, id DESC) WHERE deleted_at IS NULL AND is_archived = 0;
CREATE INDEX idx_memory_journal_ws_recent ON memory_journal(workspace_id, timestamp DESC, id DESC) WHERE deleted_at IS NULL;
CREATE INDEX idx_memory_journal_ws_deleted ON memory_journal(workspace_id, deleted_at DESC, id DESC) WHERE deleted_at IS NOT NULL;
CREATE INDEX idx_memory_journal_ws_proj_recent ON memory_journal(workspace_id, project_number, timestamp DESC, id DESC) WHERE deleted_at IS NULL;
CREATE INDEX idx_memory_journal_project_recent ON memory_journal(project_number, timestamp DESC, id DESC) WHERE deleted_at IS NULL AND project_number IS NOT NULL;
CREATE INDEX idx_memory_journal_type_timestamp ON memory_journal(entry_type, timestamp DESC, id DESC) WHERE deleted_at IS NULL;
CREATE INDEX idx_memory_journal_session ON memory_journal(session_id, workspace_id, timestamp DESC, id DESC) WHERE deleted_at IS NULL AND session_id IS NOT NULL;
CREATE INDEX idx_memory_journal_workflow ON memory_journal(workflow_run_id, workspace_id, timestamp DESC, id DESC) WHERE deleted_at IS NULL AND workflow_run_id IS NOT NULL;
CREATE INDEX idx_memory_journal_ws_workflow_recent ON memory_journal(workspace_id, timestamp DESC, id DESC) WHERE deleted_at IS NULL AND workflow_run_id IS NOT NULL;
CREATE INDEX idx_memory_journal_workflow_recent ON memory_journal(deleted_at, timestamp DESC, id DESC) WHERE deleted_at IS NULL AND workflow_run_id IS NOT NULL;
CREATE INDEX idx_memory_journal_ws_significant ON memory_journal(workspace_id, timestamp DESC, id DESC) WHERE deleted_at IS NULL AND significance_type IS NOT NULL;
CREATE INDEX idx_memory_journal_significant_recent ON memory_journal(deleted_at, timestamp DESC, id DESC) WHERE deleted_at IS NULL AND significance_type IS NOT NULL;
CREATE INDEX idx_memory_journal_issue_ws_recent ON memory_journal(issue_number, workspace_id, timestamp DESC, id DESC) WHERE deleted_at IS NULL AND issue_number IS NOT NULL;
CREATE INDEX idx_memory_journal_pr_ws_recent ON memory_journal(pr_number, workspace_id, timestamp DESC, id DESC) WHERE deleted_at IS NULL AND pr_number IS NOT NULL;
CREATE INDEX idx_memory_journal_ws_autocontext ON memory_journal(workspace_id, id) WHERE deleted_at IS NULL AND auto_context IS NOT NULL;
CREATE INDEX idx_memory_journal_autocontext_id ON memory_journal(deleted_at, id) WHERE deleted_at IS NULL AND auto_context IS NOT NULL;
CREATE INDEX idx_memory_journal_ws_validation ON memory_journal(workspace_id, validation_status, timestamp DESC, id DESC) WHERE deleted_at IS NULL AND validation_status != 'none';
CREATE INDEX idx_memory_journal_validation_recent ON memory_journal(validation_status, timestamp DESC, id DESC) WHERE deleted_at IS NULL AND validation_status != 'none';
-- Team databases only (migration 020)
CREATE INDEX idx_memory_journal_origin_personal ON memory_journal(origin_personal_id) WHERE origin_personal_id IS NOT NULL;
```

**Entry Types:**

- `personal_reflection`
- `project_decision`
- `technical_achievement`
- `technical_note`
- `development_note`
- `bug_fix`
- `enhancement`
- `feature_implementation`
- `code_review`
- `meeting_notes`
- `learning`
- `research`
- `planning`
- `retrospective`
- `standup`
- `system_integration_test`
- `test_entry`
- `plan_draft`
- `adversarial_review`
- `plan_refinement`
- `copilot_validation`
- `plan_finalized`
- `milestone`
- `maintenance`
- `other`

**Significance Types:**

- `milestone`
- `breakthrough`
- `decision`
- `architecture`
- `lesson_learned`
- `blocker_resolved`
- `release`
- `security`

---

### `tags`

Tag definitions with usage tracking.

```sql
CREATE TABLE tags (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT UNIQUE NOT NULL,
    usage_count INTEGER DEFAULT 0
);
```

**Columns:**

| Column        | Type    | Nullable | Description                      |
| ------------- | ------- | -------- | -------------------------------- |
| `id`          | INTEGER | No       | Primary key (auto-increment)     |
| `name`        | TEXT    | No       | Tag name (unique, normalized to lowercase kebab-case on entry write) |
| `usage_count` | INTEGER | Yes      | Number of entries using this tag |

**Indexes:**

```sql
CREATE INDEX idx_tags_lower_name ON tags(LOWER(name), id);
```

**Tag Management:**

- Auto-created on first use (`INSERT OR IGNORE`)
- `usage_count` updated automatically
- Automatically normalized to lowercase kebab-case (preserving `:` and `@`) on entry creation and updates (note: `merge_tags` / `team_merge_tags` matches `source_tag` and inserts `target_tag` verbatim, so supply normalized lowercase hyphenated tag names when merging)

---

### `entry_tags`

Junction table linking entries to tags (many-to-many).

```sql
CREATE TABLE entry_tags (
    entry_id INTEGER NOT NULL,
    tag_id INTEGER NOT NULL,
    PRIMARY KEY (entry_id, tag_id),
    FOREIGN KEY (entry_id) REFERENCES memory_journal(id) ON DELETE CASCADE,
    FOREIGN KEY (tag_id) REFERENCES tags(id) ON DELETE CASCADE
);
```

**Columns:**

| Column     | Type    | Nullable | Description                    |
| ---------- | ------- | -------- | ------------------------------ |
| `entry_id` | INTEGER | No       | Reference to memory_journal.id |
| `tag_id`   | INTEGER | No       | Reference to tags.id           |

**Composite Primary Key:** `(entry_id, tag_id)`

**Indexes:**

```sql
CREATE INDEX idx_entry_tags_tag_entry ON entry_tags(tag_id, entry_id);
```

**Cascading Deletes:**

- Deleting an entry removes all its tag associations
- Deleting a tag removes all entry associations

---

### `relationships`

Typed relationships between entries.

```sql
CREATE TABLE relationships (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    from_entry_id INTEGER NOT NULL,
    to_entry_id INTEGER NOT NULL,
    relationship_type TEXT NOT NULL,
    description TEXT,
    created_at TEXT DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (from_entry_id) REFERENCES memory_journal(id) ON DELETE CASCADE,
    FOREIGN KEY (to_entry_id) REFERENCES memory_journal(id) ON DELETE CASCADE
);
```

**Columns:**

| Column              | Type    | Nullable | Description                   |
| ------------------- | ------- | -------- | ----------------------------- |
| `id`                | INTEGER | No       | Primary key (auto-increment)  |
| `from_entry_id`     | INTEGER | No       | Source entry ID               |
| `to_entry_id`       | INTEGER | No       | Target entry ID               |
| `relationship_type` | TEXT    | No       | Type of relationship          |
| `description`       | TEXT    | Yes      | Optional description          |
| `created_at`        | TEXT    | Yes      | ISO 8601 timestamp (auto-set) |

**Indexes:**

```sql
CREATE UNIQUE INDEX idx_relationships_from_to_type ON relationships(from_entry_id, to_entry_id, relationship_type);
CREATE INDEX idx_relationships_to_from_type ON relationships(to_entry_id, from_entry_id, relationship_type);
CREATE INDEX idx_relationships_created_at ON relationships(created_at DESC, id DESC, from_entry_id, to_entry_id, relationship_type);
CREATE INDEX idx_relationships_blocked_by ON relationships(created_at DESC, id DESC, from_entry_id, to_entry_id) WHERE relationship_type = 'blocked_by';
```

**Relationship Types:**

- `references` - General connection
- `implements` - Implementation
- `clarifies` - Explanation
- `evolves_from` - Iteration
- `response_to` - Reply
- `blocked_by` - Blocked by (causal)
- `resolved` - Resolved (causal)
- `caused` - Caused (causal)

**Cascading Deletes:**

- Deleting an entry removes all its relationships (both directions)

---

### `entry_anchors`

Filesystem anchors validating entry veracity and impact.

```sql
CREATE TABLE entry_anchors (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    entry_id INTEGER NOT NULL,
    anchor_path TEXT NOT NULL,
    anchor_type TEXT NOT NULL,
    status TEXT DEFAULT 'pending',
    last_checked_at TEXT,
    reviewed_at TEXT,
    FOREIGN KEY (entry_id) REFERENCES memory_journal(id) ON DELETE CASCADE
);
```

**Columns:**

| Column             | Type    | Nullable | Description                                  |
| ------------------ | ------- | -------- | -------------------------------------------- |
| `id`               | INTEGER | No       | Primary key (auto-increment)                 |
| `entry_id`         | INTEGER | No       | Reference to memory_journal.id               |
| `anchor_path`      | TEXT    | No       | Filesystem path                              |
| `anchor_type`      | TEXT    | No       | Type of anchor (file, component, etc.)       |
| `status`           | TEXT    | Yes      | Current validation state (`'pending'`, `'valid'`, `'stale'`, `'invalidated'`, `'unresolvable'`) |
| `last_checked_at`  | TEXT    | Yes      | Timestamp of last existence check            |
| `reviewed_at`      | TEXT    | Yes      | ISO review baseline stamped when the anchor becomes `valid` (migration 034); `NULL` means the entry timestamp is the staleness baseline |

**Indexes:**

```sql
CREATE INDEX idx_entry_anchors_stale ON entry_anchors(entry_id DESC) WHERE status = 'stale';
CREATE INDEX idx_entry_anchors_path_entry ON entry_anchors(anchor_path, entry_id);
CREATE INDEX idx_entry_anchors_entry_status_path ON entry_anchors(entry_id, status, anchor_path);
```

**Cascading Deletes:**

- Deleting an entry removes all its anchors automatically

---

### `audit_runs`

Audit execution ledger (`STRICT` table added in Migration `036`, partial `entry_id` index added in Migration `037`, and nullable `model` provenance column added in Migration `038`) powering [Audit-Driven Trust](Audit-Driven-Trust) (`get_audit_trust`, `record_audit_run`, `list_audit_runs`), briefing `Assurance` rollups, and `commit` `--confidence` auto-resolution. Constraints intentionally omit SQL function calls inside `CHECK (...)` so `backup-ddl-validators.ts` restore allowlists validate cleanly; non-empty `workspace_id`, positive `project_number`, `audit_kind`, `scope_paths_json`, and `head_sha` invariants are enforced at the Zod/application layer.

```sql
CREATE TABLE IF NOT EXISTS audit_runs (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    workspace_id TEXT NOT NULL,
    project_number INTEGER,
    audit_kind TEXT NOT NULL,
    tier TEXT NOT NULL CHECK (tier IN ('core', 'supplementary', 'domain')),
    scope_paths_json TEXT NOT NULL,
    head_sha TEXT NOT NULL,
    pass_count INTEGER NOT NULL CHECK (pass_count >= 1),
    outcome TEXT NOT NULL CHECK (outcome IN ('converged', 'passed', 'findings_open')),
    open_critical INTEGER NOT NULL DEFAULT 0 CHECK (open_critical >= 0),
    open_high INTEGER NOT NULL DEFAULT 0 CHECK (open_high >= 0),
    open_moderate INTEGER NOT NULL DEFAULT 0 CHECK (open_moderate >= 0),
    open_low INTEGER NOT NULL DEFAULT 0 CHECK (open_low >= 0),
    fixed_counts_json TEXT,
    entry_id INTEGER REFERENCES memory_journal(id) ON DELETE SET NULL,
    audited_at TEXT NOT NULL,
    model TEXT -- Migration 038 (038-add-audit-runs-model.ts)
) STRICT;

-- Migration 036
CREATE INDEX IF NOT EXISTS idx_audit_runs_ws_kind_at
    ON audit_runs(workspace_id, audit_kind, audited_at DESC, id DESC);
CREATE INDEX IF NOT EXISTS idx_audit_runs_ws_at
    ON audit_runs(workspace_id, audited_at DESC, id DESC);

-- Migration 037 (037-add-audit-runs-entry-id-index.ts)
CREATE INDEX IF NOT EXISTS idx_audit_runs_entry_id
    ON audit_runs(entry_id)
    WHERE entry_id IS NOT NULL;
```

---

### `entry_revisions`

Entry revisions for history tracking. Updates to entries automatically save content snapshots (capped at 10 revisions per entry) in this table.

```sql
-- Revisions table (005-add-entry-revisions.ts)
CREATE TABLE entry_revisions (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    entry_id INTEGER NOT NULL,
    revision_number INTEGER NOT NULL,
    content_snapshot TEXT NOT NULL,
    changed_at TEXT DEFAULT CURRENT_TIMESTAMP,
    changed_by TEXT,
    FOREIGN KEY (entry_id) REFERENCES memory_journal(id) ON DELETE CASCADE
);
```

**Columns:**

| Column             | Type    | Nullable | Description                                         |
| ------------------ | ------- | -------- | --------------------------------------------------- |
| `id`               | INTEGER | No       | Primary key (auto-increment)                        |
| `entry_id`         | INTEGER | No       | Reference to memory_journal.id                      |
| `revision_number`  | INTEGER | No       | Revision sequence number for the entry              |
| `content_snapshot` | TEXT    | No       | Content of the entry at this revision               |
| `changed_at`       | TEXT    | Yes      | ISO 8601 timestamp of change                        |
| `changed_by`       | TEXT    | Yes      | User/author who made the change                     |

**Indexes:**

```sql
CREATE INDEX idx_entry_revisions_entry_id ON entry_revisions(entry_id, revision_number DESC);
```

**Cascading Deletes:**

- Deleting an entry removes all its revisions automatically

---

### `vec_embeddings`

Active vector embeddings for semantic search using the sqlite-vec `vec0` virtual table (configured with `chunk_size=256`). Note: Migration `001-init` creates a legacy `embeddings` table for backward compatibility, while active semantic search uses the `sqlite-vec` `vec_embeddings` (`vec0`) virtual table.

```sql
CREATE VIRTUAL TABLE vec_embeddings USING vec0(
    chunk_size=256,
    entry_id INTEGER PRIMARY KEY,
    embedding float[<dimensions>]
);
```

Default MiniLM model width is 384.

**Columns:**

| Column      | Type                    | Description                                 |
| ----------- | ----------------------- | ------------------------------------------- |
| `entry_id`  | INTEGER                 | Primary key, reference to memory_journal.id |
| `embedding` | float[<dimensions>]     | Binary vector data (detected model width; 384 for the default MiniLM model) |

**Storage:**

- Each embedding: ~1.5KB for the 384-float default (384 floats × 4 bytes)
- 1000 entries: ~1.5MB
- 10000 entries: ~15MB

**Cascading Deletes:**

- Managed manually via application logic when entries are deleted.

---

### `analytics_snapshots`

Persisted digest and analytics data across server restarts.

```sql
CREATE TABLE analytics_snapshots (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    snapshot_type TEXT NOT NULL DEFAULT 'digest',
    created_at TEXT DEFAULT CURRENT_TIMESTAMP,
    data TEXT NOT NULL
);
```

**Columns:**

| Column          | Type    | Nullable | Description                                      |
| --------------- | ------- | -------- | ------------------------------------------------ |
| `id`            | INTEGER | No       | Primary key (auto-increment)                     |
| `snapshot_type` | TEXT    | No       | Type of snapshot (e.g., 'digest')                |
| `created_at`    | TEXT    | Yes      | ISO 8601 timestamp (auto-set)                    |
| `data`          | TEXT    | No       | JSON string containing the analytics payload     |

**Indexes:**

```sql
CREATE INDEX idx_analytics_snapshots_type_created ON analytics_snapshots(snapshot_type, created_at DESC, id DESC);
```

---

### `team_members`

Team members and their roles. Created on every database, not team-only schema.

```sql
CREATE TABLE team_members (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    author TEXT NOT NULL UNIQUE COLLATE NOCASE,
    role TEXT NOT NULL DEFAULT 'member' CHECK (role IN ('admin', 'member', 'viewer')),
    display_name TEXT,
    added_by TEXT,
    created_at TEXT NOT NULL DEFAULT (datetime('now')),
    updated_at TEXT NOT NULL DEFAULT (datetime('now'))
);
```

**Columns:**

| Column         | Type    | Nullable | Description                                  |
| -------------- | ------- | -------- | -------------------------------------------- |
| `id`           | INTEGER | No       | Primary key (auto-increment)                 |
| `author`       | TEXT    | No       | Author identity (unique)                     |
| `role`         | TEXT    | No       | RBAC role: `'admin'`, `'member'`, or `'viewer'` (enforced at the Zod/application validation layer as well as SQL `CHECK`) |
| `display_name` | TEXT    | Yes      | Optional display name                        |
| `added_by`     | TEXT    | Yes      | Author who added this member                 |
| `created_at`   | TEXT    | No       | Creation timestamp                           |
| `updated_at`   | TEXT    | No       | Last update timestamp                        |

**Indexes:**

```sql
CREATE INDEX idx_team_members_role ON team_members(role);
```

---

### `author_aliases`

Author alias mappings for consolidating multiple author identities. Created on every database, not team-only schema. Only migrations `007` (`memory_journal.author`) and `020` (`memory_journal.origin_personal_id`) are team-conditional (`TEAM_ONLY_MIGRATION_VERSIONS = Set([7, 20])`).

```sql
CREATE TABLE author_aliases (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    alias TEXT NOT NULL COLLATE NOCASE,
    canonical_author TEXT NOT NULL COLLATE NOCASE,
    workspace_id TEXT,
    created_at TEXT NOT NULL DEFAULT (datetime('now')),
    created_by TEXT,
    UNIQUE (alias, workspace_id)
);
```

**Columns:**

| Column             | Type    | Nullable | Description                                                |
| ------------------ | ------- | -------- | ---------------------------------------------------------- |
| `id`               | INTEGER | No       | Primary key (auto-increment)                               |
| `alias`            | TEXT    | No       | Alias mapped to canonical author (unique per workspace)    |
| `canonical_author` | TEXT    | No       | Target canonical author                                    |
| `workspace_id`     | TEXT    | Yes      | Workspace scope (`NULL` for legacy shared-tier aliases)    |
| `created_at`       | TEXT    | No       | Creation timestamp                                         |
| `created_by`       | TEXT    | Yes      | Author who created this alias                              |

**Indexes:**

```sql
CREATE INDEX idx_author_aliases_canonical ON author_aliases(canonical_author COLLATE NOCASE);
CREATE INDEX idx_author_aliases_workspace ON author_aliases(workspace_id);
```

---

### `schema_migrations`

Tracks the applied schema migrations for version control.

```sql
CREATE TABLE schema_migrations (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    version INTEGER UNIQUE NOT NULL,
    name TEXT NOT NULL,
    applied_at TEXT DEFAULT CURRENT_TIMESTAMP
);
```

**Columns:**

| Column       | Type    | Nullable | Description                                  |
| ------------ | ------- | -------- | -------------------------------------------- |
| `id`         | INTEGER | No       | Primary key (auto-increment)                 |
| `version`    | INTEGER | No       | Unique migration version number              |
| `name`       | TEXT    | No       | Name of the migration script                 |
| `applied_at` | TEXT    | Yes      | Timestamp when the migration was applied     |

---

### `vector_metadata`

Tracks metadata and state for the vector index rebuild operations.

```sql
CREATE TABLE vector_metadata (
    key TEXT PRIMARY KEY,
    value TEXT NOT NULL
);
```

**Columns:**

| Column       | Type    | Nullable | Description                                  |
| ------------ | ------- | -------- | -------------------------------------------- |
| `key`        | TEXT    | No       | Primary key (`'model_name'`, `'dimensions'`, `'embedding_format_version'`; `'2'` drives `formatVersionStale`) |
| `value`      | TEXT    | No       | Stored value                                 |

---

## Full-Text Search

### FTS5 Full-Text Search

The codebase uses SQLite FTS5 for full-text search with BM25 relevance ranking, phrase queries, and prefix matching.

> [!NOTE]
> An FTS5 virtual table (`fts_content`) is maintained via triggers that sync with the `memory_journal` table on insert, update, and delete, alongside `fts_trigram` (`tokenize='trigram', detail=none`, 5 sync triggers) for the `fts` → `trigram` → `fts_relaxed` → `like` search cascade. `sanitizeFtsQuery` strips FTS control syntax and runs `MATCH`; `LIKE` (`degraded: true`) is the final fallback on empty sanitized input, `< 3`-char / punctuation zero-hit queries, or `MATCH` syntax errors.

**Current implementation:**

```sql
-- FTS5 virtual table (content-sync: reads from source table, no duplicate storage)
CREATE VIRTUAL TABLE fts_content USING fts5(
    content,
    content=memory_journal,
    content_rowid=id,
    tokenize='porter unicode61'
);

-- Triggers: fts_content_ai, fts_content_au, fts_content_ad, fts_content_soft_delete, fts_content_restore

-- FTS5 trigram virtual table (rebuilt with detail=none in Migration 030 for ~8.6x smaller index)
CREATE VIRTUAL TABLE fts_trigram USING fts5(
    content,
    content=memory_journal,
    content_rowid=id,
    tokenize='trigram',
    detail=none
);

-- Triggers: fts_trigram_ai, fts_trigram_au, fts_trigram_ad, fts_trigram_soft_delete, fts_trigram_restore

-- Full-text search uses FTS5 MATCH with CROSS JOIN (forcing virtual table scan first) and BM25 ranking:
SELECT e.* FROM fts_content fts
CROSS JOIN memory_journal e ON e.id = fts.rowid
WHERE fts_content MATCH ? AND e.deleted_at IS NULL AND e.is_archived = 0
ORDER BY rank, e.timestamp DESC, e.id DESC
LIMIT ?;
```

**Features:**

- BM25 relevance ranking
- Phrase search and prefix matching
- Porter stemming via unicode61 tokenizer
- `sanitizeFtsQuery` strips FTS control syntax and cascades `fts` → `trigram` (`fts_trigram` `detail=none`, `INDEX 32:L0` + `ESCAPE '\'` verification; because `detail=none` disables SQLite `snippet()`, trigram/like/hybrid/semantic `include_highlights` are hydrated in JS via `buildUniversalHighlights`) → `fts_relaxed` (unless `exact_match: true`) → `like` (`degraded: true`) on empty sanitized input, `< 3`-char / punctuation zero-hit queries, or `MATCH` syntax errors.

---

## Schema Migrations

Memory Journal implements a robust, version-controlled schema migrations framework managed by `MigrationManager` under `src/database/migrations/`. Migrations `001`–`038` exist, of which `007` and `020` are team-database-only, so a fresh personal database records **36** applied migrations (and a fresh team database records **38**).

### Migration Strategy

1. **Transactional Safety**: Migrations run sequentially in a strict immediate database transaction (`db.transaction(...).immediate()`) to guarantee atomicity. If any migration step fails, the entire run rolls back instantly.
2. **Self-Healing Legacy Retrofitting**: When connecting to a pre-existing legacy database created before the migration framework was introduced, `MigrationManager` dynamically inspects the database's schema elements (e.g., columns on `memory_journal`, presence of `entry_revisions` table). It automatically backfills the `schema_migrations` tracking table with the corresponding applied version records to ensure seamless backward compatibility.
3. **Idempotency**: All migrations check against `schema_migrations` and only execute pending steps. Running migrations multiple times is a safe, fast no-op.
4. **Conditional Team Schema**: Only migrations `007-add-team-author` (`memory_journal.author`) and `020-add-team-origin-personal-id` (`memory_journal.origin_personal_id`) are team-conditional (`TEAM_ONLY_MIGRATION_VERSIONS = Set([7, 20])`), applied when running in team mode or when `applyTeamSchema()` (`MigrationManager.applyTeamMigrations`) is explicitly invoked. `team_members` and `author_aliases` are created on every database.

### Versioned Migration Stages

The database schema is updated incrementally across sequential stages:

| Version | Migration Name | Applied Changes |
| :---: | --- | --- |
| **1** | `001-init` | Baseline core tables (`memory_journal` core fields, `tags`, `entry_tags`, `relationships`, and legacy `embeddings` table for backward compatibility; active semantic search uses the `sqlite-vec` `vec_embeddings` `vec0` virtual table) and FTS5 search index + triggers. |
| **2** | `002-add-significance-and-context` | Adds `significance_type` and `auto_context` columns to `memory_journal`. |
| **3** | `003-add-deleted-and-archived` | Adds soft deletes (`deleted_at`), archiving (`is_archived`), soft-delete index (`idx_memory_journal_deleted`), and FTS5 soft-delete trigger. |
| **4** | `004-add-github-and-workflow-integration` | Adds GitHub project/PR/issue/workflow metadata fields and performance indexes. |
| **5** | `005-add-entry-revisions` | Creates `entry_revisions` table for entry change tracking and covering performance indexes. |
| **6** | `006-add-analytics-snapshots` | Creates `analytics_snapshots` table and type/created indexes for digest persistence. |
| **7** | `007-add-team-author` | Adds team `author` column to `memory_journal` (applied in team mode). |
| **8** | `008-add-team-members` | Creates `team_members` on every database for RBAC roles. |
| **9** | `add-entry-version` (`009-add-entry-version.ts`) | Adds optimistic concurrency version tracking column. |
| **10** | `010-add-author-aliases` | Creates `author_aliases` on every database for author identity consolidation. |
| **11** | `011-add-workspace-id` | Adds `workspace_id` column to `memory_journal`, creates corresponding workspace index, and replaces `idx_memory_journal_active_recent` with `idx_memory_journal_ws_active_recent` for workspace-scoped routing. |
| **12** | `012-add-trust-and-anchors` | Adds `trust_score`, `validation_status`, `impact_score` to `memory_journal` and creates `entry_anchors` table. |
| **13** | `013-add-session-id` | Adds `session_id` column to `memory_journal`. |
| **14** | `014-add-alias-workspace` | Adds `workspace_id` column and index to `author_aliases` for workspace-scoped alias isolation. |
| **15** | `015-alias-workspace-unique` | Rebuilds `author_aliases` with workspace-scoped uniqueness while preserving legacy `NULL` workspace rows as shared tier. |
| **16** | `016-fts-soft-delete-triggers` | Rebuilds FTS5 triggers so `fts_content` holds exactly active (`deleted_at IS NULL`) rows across soft deletes and restores. |
| **17** | `017-add-performance-indexes` | Adds partial covering indexes for workspace recent, session, workflow, significance, lowercase tags, `entry_tags(tag_id, entry_id)`, and relationships recency. |
| **18** | `018-add-project-and-prune-duplicate-indexes` | Adds partial composite `(workspace_id, project_number, timestamp DESC, id DESC)` index and drops duplicate `entry_tags`/`team_members` indexes. |
| **19** | `019-normalize-legacy-commit-entries` | Tags legacy commit narratives with `commit-narrative` and canonicalizes legacy `entry_type` values. |
| **20** | `020-add-team-origin-personal-id` | Team-only: adds `origin_personal_id` back-reference so cross-DB search collapses personal/team mirror pairs. |
| **21** | `021-add-entity-lookup-and-prune-alias-index` | Adds partial covering indexes for workspace workflow/issue/PR lookups and drops redundant `idx_author_aliases_alias`. |
| **22** | `022-add-autocontext-index` | Adds partial index on `auto_context IS NOT NULL` for fast briefing commit→entry cross-link resolution. |
| **23** | `023-add-project-recent-index` | Replaces single-column `idx_memory_journal_project` with partial covering `(project_number, timestamp DESC, id DESC)`. |
| **24** | `024-prune-legacy-journal-indexes` | Prunes three redundant legacy `001-init` indexes (`personal`, `timestamp`, `type`) shadowed by partial covering indexes and adds `id DESC` tie-breaker to `idx_analytics_snapshots_type_created`. |
| **25** | `025-prune-workspace-single-index` | Drops legacy non-partial `idx_memory_journal_workspace` in favor of partial workspace covering indexes. |
| **26** | `026-optimize-relationships-created-at-index` | Rebuilds `idx_relationships_created_at` with explicit `id DESC` tie-breaker for `ORDER BY created_at DESC, id DESC`. |
| **27** | `027-optimize-timestamp-indexes` | Drops shadowed `idx_memory_journal_active_timestamp` and aligns timestamp indexes with `deleted_at IS NULL` covering plans. |
| **28** | `028-add-briefing-signal-indexes` | Adds partial covering indexes for conditional briefing pivot signals (`idx_relationships_blocked_by` and `idx_entry_anchors_stale`). |
| **29** | `029-add-fts-trigram-and-search-indexes` | Adds content-sync `fts_trigram` (`tokenize='trigram'`) virtual table with 5 canonical sync triggers populated atomically inside an `.immediate()` transaction, plus structural search indexes (`idx_entry_anchors_path_entry`, `idx_entry_anchors_entry_status_path`, and function-free partial `idx_memory_journal_ws_validation`). |
| **30** | `030-optimize-fts-trigram-detail-none` | Rebuilds `fts_trigram` with `detail=none` (~8.6× smaller trigram index) and recreates all 5 pure canonical sync triggers + atomic live-row population inside `.immediate()` tx, preserving native BM25 ranking (`INDEX 32:L0` via unescaped `fts.content LIKE ?` + exact `ESCAPE '\'` verification). |
| **31** | `031-add-ws-deleted-and-autocontext-indexes` | Adds partial workspace-scoped soft-delete index (`idx_memory_journal_ws_deleted`) for `getDeletedEntries` and partial `auto_context` index (`idx_memory_journal_autocontext_id`) for unscoped `workspace_id = '*'` commit-SHA lookups. |
| **32** | `032-add-validation-recent-index` | Adds partial covering index (`idx_memory_journal_validation_recent` with `WHERE deleted_at IS NULL AND validation_status != 'none'`) for unscoped `validation_status` queries. |
| **33** | `033-add-unscoped-workflow-and-significant-indexes` | Adds partial unscoped covering recency indexes (`idx_memory_journal_workflow_recent`, `idx_memory_journal_significant_recent`) for `getWorkflowActionEntries` and `getSignificantEntries`. |
| **34** | `034-add-anchor-reviewed-at` | Adds nullable `entry_anchors.reviewed_at` review baseline so `check_entry_staleness` counts semantic commits since `max(entry timestamp, reviewed_at)`; no backfill required. |
| **35** | `035-canonicalize-relationships-and-covering-indexes` | Deletes legacy self-loops, canonicalizes 9 legacy relationship aliases (`relates_to`/`related_to`/`duplicates` → `references`, `depends_on` → `blocked_by`, `builds_on`/`continues`/`evolves`/`supersedes` → `evolves_from`, `resolves` → `resolved`), deduplicates colliding `(from_entry_id, to_entry_id, relationship_type)` rows via `ROW_NUMBER()` (preferring non-null `description`, then lowest `id`), replaces single-column `idx_relationships_from`/`idx_relationships_to` with `UNIQUE INDEX idx_relationships_from_to_type` and covering `idx_relationships_to_from_type`, rebuilds 5-column covering `idx_relationships_created_at(..., relationship_type)`, and runs `PRAGMA optimize`. |
| **36** | `036-add-audit-runs` | Creates `STRICT` `audit_runs` table (function-free `CHECK` constraints for `backup-ddl-validators` compatibility, `ON DELETE SET NULL` `entry_id` FK) and covering indexes (`idx_audit_runs_ws_kind_at`, `idx_audit_runs_ws_at`) for Git-anchored audit-driven trust scoring. |
| **37** | `037-add-audit-runs-entry-id-index` | Adds partial covering index `idx_audit_runs_entry_id` on `audit_runs(entry_id) WHERE entry_id IS NOT NULL` so `ON DELETE SET NULL` foreign-key enforcement avoids full table scans during `memory_journal` hard deletes and retention purges. |
| **38** | `038-add-audit-runs-model` | Adds nullable `audit_runs.model TEXT` provenance column (`"<model>"` or `"<model> (<effort>)"`, function-free DDL for `backup-ddl-validators` compatibility) for auditability metadata without altering deterministic trust scoring. |

---

## Database Size Estimates

> [!NOTE]
> The figures below represent raw row payload sizes for concise notes (~500 bytes of content). For full on-disk capacity projections—including FTS5 virtual table indexes, B-tree indexes, revision history, and `sqlite-vec` chunk overhead on verbose agent-authored entries (~1.5–2.5 KB)—see [Capacity Planning](Capacity-Planning).

### Typical Entry

- Content: 500 bytes (average)
- Metadata: 200 bytes
- Tags: 50 bytes (2-3 tags)
- Embedding: 1500 bytes (if enabled)
- **Total:** ~2250 bytes per entry

### Size Projections

| Entries | With Embeddings | Without Embeddings |
| ------- | --------------- | ------------------ |
| 100     | 220 KB          | 75 KB              |
| 1,000   | 2.2 MB          | 750 KB             |
| 10,000  | 22 MB           | 7.5 MB             |
| 100,000 | 220 MB          | 75 MB              |

- Tags table: negligible
- Relationships: ~100 bytes each

---

## Query Examples

### Get Entry with Tags

```sql
SELECT
    e.*,
    GROUP_CONCAT(t.name, ', ') as tags
FROM memory_journal e
LEFT JOIN entry_tags et ON e.id = et.entry_id
LEFT JOIN tags t ON et.tag_id = t.id
WHERE e.id = ?
  AND e.deleted_at IS NULL
GROUP BY e.id;
```

### Full-Text Search

```sql
SELECT
    e.id,
    e.content,
    e.entry_type,
    e.timestamp
FROM fts_content fts
CROSS JOIN memory_journal e ON e.id = fts.rowid
WHERE fts_content MATCH ?
  AND e.deleted_at IS NULL
  AND e.is_archived = 0
ORDER BY rank, e.timestamp DESC, e.id DESC
LIMIT ?;
```

### Entry Relationships (Graph Traversal)

> [!NOTE]
> Production `visualize_relationships` traversal (`src/database/sqlite-adapter/insights/connected-graph-bfs.ts`) uses an $O(V + E)$ single-visit batched frontier BFS (`UNION` over covering `idx_relationships_from_to_type` and `idx_relationships_to_from_type`) rather than an `OR`-joined recursive CTE so SQLite never degrades to full index scans on multi-hop hubs. For ad-hoc manual SQL inspection:

```sql
WITH RECURSIVE related_entries(entry_id, depth) AS (
    VALUES(?, 0)
    UNION
    SELECT DISTINCT
        CASE
            WHEN r.from_entry_id = re.entry_id THEN r.to_entry_id
            ELSE r.from_entry_id
        END,
        re.depth + 1
    FROM relationships r
    JOIN related_entries re ON
        r.from_entry_id = re.entry_id OR r.to_entry_id = re.entry_id
    WHERE re.depth < ?
)
SELECT DISTINCT e.*, re.depth
FROM related_entries re
JOIN memory_journal e ON e.id = re.entry_id
WHERE e.deleted_at IS NULL
ORDER BY re.depth, e.timestamp DESC;
```

---

## Maintenance

### VACUUM

Reclaim space after deletes:

```sql
VACUUM;
```

**When to run:**

- After many permanent deletes
- Database size is much larger than data
- Typically monthly or quarterly

### ANALYZE

Update query planner statistics:

```sql
ANALYZE;
```

**When to run:**

- After bulk inserts
- After schema changes
- Typically monthly

**Note:** automatic ANALYZE from startup was removed (too expensive). Startup pragmas (`busy_timeout = 5000`, `journal_mode = WAL`, `synchronous = NORMAL`, `foreign_keys = ON`, `trusted_schema = OFF`, `temp_store = MEMORY`, `cache_size = -64000`, plus `mmap_size = 268435456` when unencrypted — i.e., when neither `MJ_DB_ENCRYPTION_KEY` nor `DB_ENCRYPTION_KEY` is set) run via `applyNativePragmas()` in `NativeConnectionManager.initialize()`, followed by post-migration `PRAGMA optimize = 0x10002` (`runOptimizeAfterMigrations()`) after cold/upgraded schema migrations. For active maintenance, the `optimize_database` MCP tool (`mj.admin.optimizeDatabase`, backed by `MaintenanceOperations.optimizeDatabase()`) runs `PRAGMA integrity_check` and `PRAGMA foreign_key_check` fail-closed before pruning dead zero-usage tags, reconciling `tags.usage_count`, cleaning stale vectors, running FTS5 `'optimize'`, refreshing planner stats (`PRAGMA optimize`), running `PRAGMA wal_checkpoint(TRUNCATE)`, and conditionally running `VACUUM` followed by a post-`VACUUM` `PRAGMA wal_checkpoint(TRUNCATE)` so `-wal` drops back to `0` bytes in a single call (`vacuum: 'auto' | 'always' | 'never'`, default `freelist_threshold = 0.10`). Additionally, `run_auto_prune` runs `PRAGMA optimize` on live prunes, `admin vacuum` runs `PRAGMA optimize` and then closes the database (which executes `PRAGMA wal_checkpoint(TRUNCATE)`), and shrinking the file after permanent deletes is SQL `VACUUM`.

### Integrity Check

Verify database integrity:

```sql
PRAGMA integrity_check;
```

### Index Usage

Check if indexes are being used:

```sql
EXPLAIN QUERY PLAN
SELECT * FROM memory_journal WHERE timestamp > '2025-10-01';
```

---

## Backup & Restore

### Backup

Use the built-in MCP backup tools rather than raw SQLite commands:

```javascript
// Create a backup
backup_journal({ name: "pre-migration" });

// List available backups
list_backups();

// Restore from backup (validates integrity and maintains an automatic rollback copy during swap)
restore_backup({ filename: "pre-migration.db", confirm: true });

// Clean up old backups
cleanup_backups({ keep_count: 5 });
```

> [!NOTE]
> `better-sqlite3-multiple-ciphers` (aliased as `better-sqlite3`) uses a native file-based database with WAL mode. Use the MCP backup tools for managed backup and restore operations.

---

## Schema Evolution

### Future Additions

Planned schema changes:

1. **Attachments table** - File attachments
2. **Collections table** - User-defined collections

### Backward Compatibility

- Migrations preserve existing data
- Old clients continue to work (graceful degradation)
- New columns have defaults

## Architectural Rules

### Importance Scoring Alignment

Both single-entry (`calculateImportance` in `get_entry_by_id`) and SQL/batch importance queries (`buildImportanceSqlExpression`, `attachImportanceScoresToEntries`, `getEntriesByIdsWithImportance`) uniformly use `SIGNIFICANCE_TYPE_BASELINE = 0.5` (`max(impact_score, significance_type ? 0.5 : 0.0)`) when `significance_type` is set without a higher `impact_score` (weighted at 30%), and apply the calibrated SQL+JS lockstep `trustMultiplier = MAX(0.1, 0.65 + 1.15 * COALESCE(trust_score, 0.25) + (validation_status === 'failed' ? -0.55 : 0.0))` (`0.9375x` at the `0.25` unaudited baseline so normal architectural decisions remain above `briefingImportanceThreshold = 0.30`, scaling up to `1.80x` at `trust_score = 1.0`). `buildImportanceSqlExpression()` wraps the score in `ROUND(..., 2)` to match 2-decimal JS rounding and prevent `OFFSET` pagination duplicates or skips across merged personal/team stores.

### Dual-Schema Pattern (MCP Builder Standards)
Most MCP `inputSchema` definitions (SDK-facing `*SchemaMcp` schemas) mark fields with explicit `.optional()` modifiers (alongside `.strict()` on entry and search schemas), and `buildToolRegistrationOptions` (via `src/server/mcp-server/tool-registration/schema-relaxation.ts`) wraps every `ZodObject` `inputSchema` with Zod v4 `.partial().loose()` (and `outputSchema` with `.loose()`, or returning non-`ZodObject` schemas without `.loose()` unmodified) at SDK registration time so missing required fields (including `workspace_id` on `CreateEntrySchemaMcp`) and unknown keys pass through the MCP SDK boundary into `call-interceptor.ts` and the handler's strict Zod parser instead of throwing raw `-32602` InvalidParams errors. Full domain validation using standard Zod validators (e.g., `z.string().min(1)`, `z.object(...).strict()`, limit coercion, opaque cursor pagination, idempotent create flags, optimistic concurrency controls) is paired with handler-level Zod safe parsing and `formatHandlerError()`. YAML text payloads are preferred for optimization. No `argsSchema` should be provided for empty or zero-argument prompts.

### Error Handling
All tool handlers catch errors (including `MemoryJournalMcpError` subclasses) and format them via `formatHandlerError()`, returning structured error objects (`{ success: false, error, code, category, suggestion, recoverable }`) without throwing raw MCP exceptions to the client.

### Token Estimation
Tool responses and JSON resources both inject `_meta.tokenEstimate` via `injectTokenEstimate` (`token-estimator.ts`: `4.0` bytes/token for prose, `2.8` bytes/token for JSON (`Math.ceil(rawBytes / 2.8)`), and `3.2` bytes/token for code), while raw YAML/Markdown resources return plain text without a JSON wrapper.

### Distribution Limits

- `DOCKER_README.md` must remain under Docker Hub's 25,000 UTF-8 byte hard limit. Use `latest` tags contextually when referencing standard usage unless version-pinning is required.
- `server.json` must use `:latest` for the identifier.

---

**Next:** Check [Architecture](Architecture) or [Performance](Performance).
