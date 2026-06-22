# Team Collaboration

_Recently Redesigned_

## Overview

Memory Journal supports team collaboration through a **dedicated team database** with separate tools, resources, and author attribution. Team entries live in their own SQLite database, completely independent from your personal journal.

### Key Concepts

- **Separate database** — Team entries are stored in a dedicated file configured via `TEAM_DB_PATH`
- **Author attribution** — Every team entry records who created it
- **Dedicated tools** — 44 tools across 11 sub-categories for team operations
- **Team resources** — 5 read-only resources for browsing team data and flag status
- **Real-Time Subscriptions** — `resources/subscribe` notifies clients on team data changes
- **Cross-DB search** — `search_entries` and `search_by_date_range` automatically merge team results with a `source` marker

## 🔧 Configuration

### Environment Variables

| Variable       | Description                             | Default                  |
| -------------- | --------------------------------------- | ------------------------ |
| `TEAM_DB_PATH`      | Absolute path to the team database file | _(none — team disabled)_ |
| `TEAM_AUTHOR`       | Override author name for team entries   | `git config user.name`   |
| `TEAM_DEFAULT_ROLE` | Default role for auto-created members   | `viewer`                 |
| `TEAM_ADMIN`        | Bootstrap admins (comma-separated list) | _(none)_                 |

> ⚠️ **Security Warning:** Because `TEAM_DB_PATH` is accessed by multiple users or processes, it must be placed on a secure shared volume with strict access controls to prevent unauthorized data access or modification.

### MCP Client Configuration

```json
{
  "mcpServers": {
    "memory-journal-mcp": {
      "command": "memory-journal-mcp",
      "env": {
        "DB_PATH": "./data/memory_journal.db",
        "TEAM_DB_PATH": "./data/team.db",
        "TEAM_AUTHOR": "Alice",
        "TEAM_DEFAULT_ROLE": "member",
        "TEAM_ADMIN": "Alice,Bob",
        "GITHUB_TOKEN": "ghp_..."
      }
    }
  }
}
```

### Docker

```yaml
environment:
  - TEAM_DB_PATH=/data/team.db
  - TEAM_AUTHOR=Alice
  - TEAM_DEFAULT_ROLE=member
  - TEAM_ADMIN=Alice
volumes:
  - ./data:/data
```

> [!NOTE]
> If `TEAM_DB_PATH` is not set, all 44 team tools and 5 team resources return structured errors indicating team collaboration is disabled. No other functionality is affected.

## 🛡️ Role-Based Access Control (RBAC)

Memory Journal implements RBAC for team databases to enforce secure collaboration:

- **Admin**: Full access. Can create/update/delete any entry, manage roles, and perform dangerous operations (merging tags, backups, rebuild vector index).
- **Member**: Can create entries, update their own entries, and read all entries. Cannot delete entries or update other members' entries.
- **Viewer**: Read-only access. Cannot create, update, or delete entries.

**Bootstrapping Admins**: Use the `TEAM_ADMIN` environment variable to define initial administrators. For example, `TEAM_ADMIN="Alice,Bob"`.

**Automatic Member Creation**: If a user is not in the system, they are automatically added when they first interact, receiving the role defined in `TEAM_DEFAULT_ROLE` (defaults to `viewer`).

## 🔔 Real-Time Subscriptions

Memory Journal supports real-time updates for its team resources via the standard MCP `resources/subscribe` and `resources/unsubscribe` endpoints.

Clients that support subscriptions (like Cursor and Claude Desktop) will automatically receive notifications whenever the following resources change across the team:

- `memory://team/recent`
- `memory://flags`
- `memory://briefing` (including `memory://briefing/{repo_name}`)
- `memory://agent-context/{repo}`

This enables seamless collaboration, ensuring you're instantly notified when teammates raise blockers, add entries, or update project flags without needing to manually refresh.

## 🛠️ Tools (44)

> **Note:** The team database includes 44 tools across 11 categories, mirroring the standard journal tools but specifically scoped to team collaboration. In addition to the core CRUD and search tools detailed below, the team tools include Role-Based Access Control (RBAC) tools (`team_add_member`, `team_remove_member`, `team_update_member_role`, `team_list_members`, `team_get_member`), IO import/export tools (`team_export_markdown`, `team_import_markdown`, `team_import_external`), recovery tools (`team_list_deleted_entries`, `team_restore_entry`), and batch admin operations (`team_batch_create_entries`, `team_batch_update_entries`, `team_batch_delete_entries`).

### Core (4)

#### team_create_entry

Create an entry in the team database with author attribution.

**Parameters:**

| Parameter           | Type     | Required | Description                                      |
| ------------------- | -------- | -------- | ------------------------------------------------ |
| `content`           | string   | ✅       | Entry content (1–50,000 chars)                   |
| `author`            | string   | ❌       | Override author (default: auto-detected)         |
| `entry_type`        | string   | ❌       | Entry type (default: `personal_reflection`)      |
| `tags`              | string[] | ❌       | Tags to attach                                   |
| `significance_type` | string   | ❌       | Significance marker                              |
| `issue_number`      | number   | ❌       | Link to GitHub issue (auto-populates `issueUrl`) |
| `pr_number`         | number   | ❌       | Link to GitHub PR                                |
| `pr_status`         | string   | ❌       | PR status: draft/open/merged/closed              |
| `project_number`    | number   | ❌       | Link to GitHub Project                           |
| `workspace_id`      | string   | ❌       | Workspace ID for data isolation                  |
| `auto_context`      | string   | ❌       | JSON string of Git/GitHub context                |
| `trust_score`       | number   | ❌       | Trust/veracity score (0.0–1.0)                   |
| `validation_status` | string   | ❌       | Code verification state (passed, none, failed)     |
| `impact_score`      | number   | ❌       | Blast radius multiplier (0.0–1.0)                |
| `relationships`     | object[] | ❌       | Array of `{target_id, type}` (do not manually call link_entries) |

**Author Detection Priority:**

1. Explicit `author` parameter (if provided)
2. `TEAM_AUTHOR` environment variable
3. `git config user.name`
4. `"unknown"` (fallback)

**Example:**

```javascript
team_create_entry({
  content:
    "Decision: Switched to event-driven architecture for order processing.",
  entry_type: "project_decision",
  tags: ["architecture", "decisions"],
  issue_number: 42,
});
```

**Response:**

```json
{
  "success": true,
  "entry": {
    "id": 15,
    "content": "Decision: Switched to event-driven architecture...",
    "entry_type": "project_decision",
    "timestamp": "2026-03-05T19:00:00.000Z",
    "tags": ["architecture", "decisions"],
    "author": "Alice",
    "issueUrl": "https://github.com/org/repo/issues/42"
  },
  "author": "Alice"
}
```

#### team_get_recent

Retrieve recent entries from the team database.

**Parameters:**

| Parameter | Type   | Required | Description                         |
| --------- | ------ | -------- | ----------------------------------- |
| `limit`   | number | ❌       | Max entries to return (default: 10) |
| `sort_by` | string | ❌       | `"timestamp"` (default) or `"importance"` — when `"importance"`, entries include `importance_score` |
| `cursor`  | string | ❌       | Pagination cursor                   |

**Example:**

```javascript
team_get_recent({ limit: 5 });
```

**Response:**

```json
{
  "entries": [
    {
      "id": 15,
      "content": "Decision: Switched to event-driven architecture...",
      "entry_type": "project_decision",
      "timestamp": "2026-03-05T19:00:00.000Z",
      "tags": ["architecture"],
      "author": "Alice"
    }
  ],
  "count": 1
}
```

#### team_get_entry_by_id

Retrieve a specific team entry with relationships and importance scoring.

**Parameters:**

| Parameter                | Type    | Required | Description                                  |
| ------------------------ | ------- | -------- | -------------------------------------------- |
| `entry_id`               | number  | ✅       | ID of the team entry                         |
| `include_relationships`  | boolean | ❌       | Include linked entries (default: `true`)     |

**Example:**

```javascript
team_get_entry_by_id({ entry_id: 15 });
```

#### team_list_tags

List all tags used in the team database with usage counts.

**Parameters:** None

**Response:**

```json
{
  "success": true,
  "tags": [
    { "name": "architecture", "count": 12 },
    { "name": "decisions", "count": 8 }
  ],
  "count": 2
}
```

### Search (3)

#### team_search

Search team entries by text, tags, or both.

**Parameters:**

| Parameter | Type     | Required | Description               |
| --------- | -------- | -------- | ------------------------- |
| `query`   | string   | ❌       | Full-text search query    |
| `tags`    | string[] | ❌       | Filter by tags            |
| `limit`   | number   | ❌       | Max results (default: 10) |
| `sort_by` | string   | ❌       | `"timestamp"` (default) or `"importance"` |
| `project_number`| number | ❌     | Filter by GitHub Project (Required for cross-tenant search) |
| `workspace_id` | string | ❌   | Filter by workspace ID    |
| `mode`    | string   | ❌       | `"auto"`, `"fts"`, `"semantic"`, `"hybrid"` |
| `cursor`  | string   | ❌       | Pagination cursor         |
| `include_facets` | boolean | ❌ | Include tag/type facets   |
| `include_highlights` | boolean | ❌ | Include search snippets |
| `fuzzy_match` | boolean | ❌    | Enable typo tolerance     |
| `auto_correct` | boolean | ❌   | Auto-correct query terms  |

If neither `query` nor `tags` is provided, falls back to returning recent entries.

**Examples:**

```javascript
// Text search
team_search({ query: "authentication" });

// Tag filter
team_search({ tags: ["architecture", "security"] });

// Combined
team_search({ query: "JWT", tags: ["authentication"], limit: 5 });
```

#### team_search_by_date_range

Search team entries within a date range with optional filters.

**Parameters:**

| Parameter    | Type     | Required | Description                    |
| ------------ | -------- | -------- | ------------------------------ |
| `start_date` | string   | ✅       | Start date (YYYY-MM-DD)        |
| `end_date`   | string   | ✅       | End date (YYYY-MM-DD)          |
| `entry_type` | string   | ❌       | Filter by entry type           |
| `tags`       | string[] | ❌       | Filter by tags                 |
| `limit`      | number   | ❌       | Max results (default: 50)      |
| `sort_by`    | string   | ❌       | `"timestamp"` (default) or `"importance"` |
| `project_number`| number| ❌       | Filter by GitHub Project (Required for cross-tenant search) |
| `cursor`     | string   | ❌       | Pagination cursor              |
| `workspace_id` | string | ❌       | Filter by workspace ID         |

**Example:**

```javascript
team_search_by_date_range({
  start_date: "2026-03-01",
  end_date: "2026-03-31",
  tags: ["architecture"],
});
```

#### team_list_deleted_entries

List all recently soft-deleted team entries that can be restored.

**Parameters:**

| Parameter      | Type   | Required | Description               |
| -------------- | ------ | -------- | ------------------------- |
| `limit`        | number | ❌       | Max results (default: 50) |
| `workspace_id` | string | ❌       | Filter by workspace ID    |

### Admin (7)

#### team_batch_create_entries

Create multiple team journal entries at once (Max 50 per batch). Ideal for data imports or bulk processing.

> **Note:** Each entry in the array MUST include `project_number`, `impact_score`, `trust_score`, `validation_status`, and `relationships` anchors.

**Parameters:**

| Parameter      | Type     | Required | Description                                             |
| -------------- | -------- | -------- | ------------------------------------------------------- |
| `entries`      | object[] | ✅       | Array of entry objects to create                        |
| `auto_index`   | boolean  | ❌       | Auto-index in vector search (default: `true`)           |
| `workspace_id` | string   | ❌       | Filter by workspace ID                                  |
| `project_number`| number  | ✅       | REQUIRED. GitHub Project number                         |

#### team_batch_update_entries

Update multiple existing team journal entries in a single transaction (Max 50 per batch).

> **Note:** REQUIRED: You MUST include `project_number`. Pass `expected_version` for optimistic locking.

**Parameters:**

| Parameter      | Type     | Required | Description                                             |
| -------------- | -------- | -------- | ------------------------------------------------------- |
| `updates`      | object[] | ✅       | Array of update objects (each requires `entry_id`)      |
| `auto_index`   | boolean  | ❌       | Auto-index in vector search (default: `true`)           |
| `workspace_id` | string   | ❌       | Filter by workspace ID                                  |
| `project_number`| number  | ✅       | REQUIRED. GitHub Project number                         |

#### team_batch_delete_entries

Delete multiple existing team journal entries in a single transaction (Max 50 per batch).

> **Note:** REQUIRED: You MUST include `project_number`.

**Parameters:**

| Parameter      | Type     | Required | Description                                             |
| -------------- | -------- | -------- | ------------------------------------------------------- |
| `entry_ids`    | number[] | ✅       | Array of entry IDs to delete                            |
| `permanent`    | boolean  | ❌       | Permanently delete (default: `false` for soft-delete)   |
| `workspace_id` | string   | ❌       | Filter by workspace ID                                  |
| `project_number`| number  | ✅       | REQUIRED. GitHub Project number                         |

#### team_restore_entry

Restore a soft-deleted team entry.

**Parameters:**

| Parameter      | Type     | Required | Description                                             |
| -------------- | -------- | -------- | ------------------------------------------------------- |
| `entry_id`     | number   | ✅       | ID of team entry to restore                             |
| `workspace_id` | string   | ❌       | Filter by workspace ID                                  |

#### team_update_entry

Update an existing team entry.

**Parameters:**

| Parameter          | Type     | Required | Description                                          |
| ------------------ | -------- | -------- | ---------------------------------------------------- |
| `entry_id`         | number   | ✅       | ID of entry to update                                |
| `content`          | string   | ❌       | New content                                          |
| `entry_type`       | string   | ❌       | New entry type                                       |
| `tags`             | string[] | ❌       | Replace tags (not additive)                          |
| `significance_type`| string   | ❌       | Update significance marker (nullable to clear)       |
| `project_number`   | number   | ❌       | Update linked GitHub Project (nullable to clear)     |
| `workspace_id`     | string   | ❌       | Workspace ID for data isolation                      |
| `expected_version` | number   | ❌       | Pass expected_version for optimistic locking         |
| `project_owner`    | string   | ❌       | Update GitHub project owner (nullable to clear)      |
| `issue_number`     | number   | ❌       | Update linked GitHub Issue (nullable to clear)       |
| `issue_url`        | string   | ❌       | Update GitHub Issue URL (nullable to clear)          |
| `pr_number`        | number   | ❌       | Update linked Pull Request (nullable to clear)       |
| `pr_url`           | string   | ❌       | Update PR URL (nullable to clear)                    |
| `pr_status`        | string   | ❌       | Update PR status: draft/open/merged/closed (nullable)|
| `workflow_run_id`  | number   | ❌       | Update GitHub Actions run ID (nullable to clear)     |
| `workflow_name`    | string   | ❌       | Update workflow name (nullable to clear)             |
| `workflow_status`  | string   | ❌       | Update workflow status: queued/in_progress/completed (nullable) |
| `auto_context`     | string   | ❌       | Update auto_context JSON string (nullable to clear)  |
| `is_archived`      | boolean  | ❌       | Archive or unarchive the entry                       |
| `trust_score`      | number   | ❌       | Update trust/veracity score (0.0–1.0)                |
| `validation_status`| string   | ❌       | Update verification state (passed, none, failed)       |
| `impact_score`     | number   | ❌       | Update blast radius multiplier (0.0–1.0)             |
| `relationships`    | object[] | ❌       | Array of `{target_id, type}` (replaces manual link_entries) |

**Example:**

```javascript
team_update_entry({
  entry_id: 15,
  content: "Updated: Using RabbitMQ with 5-retry policy",
  tags: ["architecture", "decisions", "verified"],
  project_number: 5,
  significance_type: "decision",
});
```

#### team_delete_entry

Permanently delete a team entry.

**Parameters:**

| Parameter  | Type   | Required | Description           |
| ---------- | ------ | -------- | --------------------- |
| `entry_id` | number | ✅       | ID of entry to delete |

#### team_merge_tags

Merge a source tag into a target tag across all team entries.

**Parameters:**

| Parameter    | Type   | Required | Description                    |
| ------------ | ------ | -------- | ------------------------------ |
| `source_tag` | string | ✅       | Tag to merge from (deleted)    |
| `target_tag` | string | ✅       | Tag to merge into (kept)       |

**Response:**

```json
{
  "success": true,
  "message": "Merged tag 'arch' into 'architecture'",
  "entriesUpdated": 5,
  "sourceDeleted": true
}
```

### Identity & Aliases (5)

Tools for managing author identities and consolidating attributions. Requires `admin` role.

#### team_add_author_alias

Map a raw author name to a canonical identity.

**Parameters:**

| Parameter          | Type   | Required | Description                                          |
| ------------------ | ------ | -------- | ---------------------------------------------------- |
| `alias`            | string | ✅       | The raw author name to map                           |
| `canonical_author` | string | ✅       | The canonical author identity                        |

#### team_remove_author_alias

Remove an author alias mapping.

**Parameters:**

| Parameter | Type   | Required | Description                 |
| --------- | ------ | -------- | --------------------------- |
| `alias`   | string | ✅       | The alias mapping to remove |

#### team_list_author_aliases

List all registered author aliases.

**Parameters:**

| Parameter          | Type   | Required | Description                                |
| ------------------ | ------ | -------- | ------------------------------------------ |
| `canonical_author` | string | ❌       | Optional canonical author to filter by     |

#### team_resolve_author

Resolve a raw author name to its canonical identity using registered aliases.

**Parameters:**

| Parameter | Type   | Required | Description                    |
| --------- | ------ | -------- | ------------------------------ |
| `author`  | string | ✅       | The raw author name to resolve |

#### team_consolidate_authors

Retroactively rewrite all past entries matching an author's aliases to the canonical author name.

**Parameters:**

| Parameter          | Type   | Required | Description                    |
| ------------------ | ------ | -------- | ------------------------------ |
| `canonical_author` | string | ✅       | The canonical author name      |

### Analytics (3)

#### team_get_statistics

Get team database statistics including entry counts, type breakdown, top tags, and author activity.

**Parameters:**

| Parameter  | Type   | Required | Description                                   |
| ---------- | ------ | -------- | --------------------------------------------- |
| `group_by` | string | ❌       | Group by period: `day`, `week`, `month` (default: `week`) |

**Response:**

```json
{
  "success": true,
  "totalEntries": 42,
  "periodEntries": 12,
  "entryTypes": { "project_decision": 15, "technical_achievement": 12 },
  "topTags": [{ "name": "architecture", "count": 20 }],
  "authors": [
    { "author": "Alice", "count": 20 },
    { "author": "Bob", "count": 15 }
  ]
}
```

#### team_get_cross_project_insights

Analyze patterns across GitHub Projects tracked in the team database.

**Parameters:**

| Parameter     | Type    | Required | Description                                               |
| ------------- | ------- | -------- | --------------------------------------------------------- |
| `start_date`  | string  | ❌       | Start date (YYYY-MM-DD)                                   |
| `end_date`    | string  | ❌       | End date (YYYY-MM-DD)                                     |
| `min_entries` | integer | ❌       | Minimum entries to include a project (default: 3)         |

**Example:**

```javascript
team_get_cross_project_insights({
  start_date: "2026-01-01",
  end_date: "2026-03-31",
  min_entries: 1,
});
```

**Response:**

```json
{
  "project_count": 3,
  "total_entries": 28,
  "projects": [
    {
      "project_number": 2,
      "entry_count": 15,
      "entry_types": { "project_decision": 8, "technical_achievement": 7 },
      "date_range": { "first": "2026-01-05", "last": "2026-03-18" }
    }
  ]
}
```

#### team_get_collaboration_matrix

Evaluate team health and interactions by generating a matrix of cross-author interactions based on relationship data.

**Parameters:**

| Parameter     | Type    | Required | Description                                               |
| ------------- | ------- | -------- | --------------------------------------------------------- |
| `start_date`  | string  | ❌       | Start date (YYYY-MM-DD)                                   |
| `end_date`    | string  | ❌       | End date (YYYY-MM-DD)                                     |

**Example:**

```javascript
team_get_collaboration_matrix({
  start_date: "2026-01-01",
  end_date: "2026-03-31"
});
```

**Response:**

```json
{
  "matrix": {
    "Alice": { "Bob": 2, "Carol": 1 },
    "Bob": { "Alice": 1 }
  },
  "density": 0.35,
  "healthAssessment": "Strong cross-collaboration between Alice and Bob."
}
```

### Vector Search (4)

#### team_semantic_search

Search team entries using ML-powered semantic similarity.

**Parameters:**

| Parameter              | Type    | Required | Description                                       |
| ---------------------- | ------- | -------- | ------------------------------------------------- |
| `query`                | string  | ❌       | Search query (required if entry_id not provided)  |
| `entry_id`             | integer | ❌       | Find entries related to this ID                   |
| `limit`                | integer | ❌       | Max results (default: 10)                         |
| `similarity_threshold` | float   | ❌       | Min similarity 0.0–1.0 (default: 0.25)            |
| `is_personal`          | boolean | ❌       | Filter by personal vs project                     |
| `project_number`       | integer | ❌       | Filter by GitHub Project (Required for cross-tenant search) |
| `workspace_id`         | string  | ❌       | Filter by workspace ID                            |

**Example:**

```javascript
team_semantic_search({
  query: "authentication architecture decisions",
  limit: 5,
  similarity_threshold: 0.4,
});
```

**Response:**

```json
{
  "query": "authentication architecture decisions",
  "entries": [
    {
      "id": 15,
      "content": "Decision: Switched to event-driven architecture...",
      "entry_type": "project_decision",
      "timestamp": "2026-03-05T19:00:00.000Z",
      "tags": ["architecture"],
      "author": "Alice",
      "similarity": 0.687
    }
  ],
  "count": 1
}
```

#### team_get_vector_index_stats

Get statistics about the team vector index including entry counts and model information.

**Parameters:** None

**Response:**

```json
{
  "available": true,
  "itemCount": 42,
  "modelName": "all-MiniLM-L6-v2",
  "dimensions": 384,
  "success": true
}
```

#### team_rebuild_vector_index

Rebuild the team's semantic search vector index from all entries.

**Parameters:** None

**Response:**

```json
{
  "success": true,
  "entriesIndexed": 42
}
```

#### team_add_to_vector_index

Add or re-index a specific team entry in the vector index.

**Parameters:**

| Parameter  | Type    | Required | Description                    |
| ---------- | ------- | -------- | ------------------------------ |
| `entry_id` | integer | ✅       | ID of team entry to index      |

**Response:**

```json
{
  "success": true,
  "entryId": 15
}
```

### Relationships (2)

#### team_link_entries

Create a typed relationship between two team entries.

**Parameters:**

| Parameter           | Type   | Required | Description                                         |
| ------------------- | ------ | -------- | --------------------------------------------------- |
| `from_entry_id`     | number | ✅       | Source entry ID                                     |
| `to_entry_id`       | number | ✅       | Target entry ID                                     |
| `relationship_type` | string | ❌       | Type: `references`, `implements`, `clarifies`, etc. (default: `references`) |
| `description`       | string | ❌       | Description of the relationship                     |

#### team_visualize_relationships

Generate a Mermaid diagram of team entry relationships.

**Parameters:**

| Parameter  | Type   | Required | Description                              |
| ---------- | ------ | -------- | ---------------------------------------- |
| `entry_id` | number | ❌       | Root entry for visualization             |
| `tag`      | string | ❌       | Filter entries by tag                    |
| `depth`    | number | ❌       | Traversal depth 1–5 (default: 2)         |

### IO (4)

#### team_export_entries

Export team entries to JSON or Markdown.

**Parameters:**

| Parameter    | Type     | Required | Description                                  |
| ------------ | -------- | -------- | -------------------------------------------- |
| `format`     | string   | ❌       | `json` or `markdown` (default: `json`)       |
| `start_date` | string   | ❌       | Start date (YYYY-MM-DD)                      |
| `end_date`   | string   | ❌       | End date (YYYY-MM-DD)                        |
| `entry_type` | string   | ❌       | Filter by entry type                         |
| `tags`       | string[] | ❌       | Filter by tags                               |
| `limit`      | number   | ❌       | Max entries (default: 100, max: 5000)        |

**Example:**

```javascript
team_export_entries({
  format: "markdown",
  start_date: "2026-03-01",
  end_date: "2026-03-31",
  tags: ["architecture"],
});
```

### Backup (2)

#### team_backup

Create a timestamped backup of the team database.

**Parameters:**

| Parameter | Type   | Required | Description                                  |
| --------- | ------ | -------- | -------------------------------------------- |
| `name`    | string | ❌       | Custom backup name (default: auto-timestamp) |

**Response:**

```json
{
  "success": true,
  "filename": "team-backup-2026-03-20.db",
  "path": "/data/backups/team-backup-2026-03-20.db",
  "sizeBytes": 524288
}
```

#### team_list_backups

List all available team database backup files.

**Response:**

```json
{
  "success": true,
  "backups": [
    {
      "filename": "team-backup-2026-03-20.db",
      "path": "/data/backups/team-backup-2026-03-20.db",
      "sizeBytes": 524288,
      "createdAt": "2026-03-20T10:30:00Z"
    }
  ],
  "total": 1,
  "backupsDirectory": "/data/backups"
}
```

### Members (5)

Tools for managing team members and Role-Based Access Control (RBAC).

#### team_add_member

Add a new member to the team with a specified role. Requires admin privileges.

**Parameters:**

| Parameter | Type   | Required | Description                                  |
| --------- | ------ | -------- | -------------------------------------------- |
| `author`  | string | ✅       | The author name to add                       |
| `role`    | string | ❌       | Role: `viewer`, `member`, `admin` (default: `viewer`) |

#### team_remove_member

Remove a member from the team. Requires admin privileges.

**Parameters:**

| Parameter | Type   | Required | Description                                  |
| --------- | ------ | -------- | -------------------------------------------- |
| `author`  | string | ✅       | The author name to remove                    |

#### team_update_member_role

Update the role of an existing team member. Requires admin privileges.

**Parameters:**

| Parameter | Type   | Required | Description                                  |
| --------- | ------ | -------- | -------------------------------------------- |
| `author`  | string | ✅       | The author name to update                    |
| `role`    | string | ✅       | New role: `viewer`, `member`, `admin`        |

#### team_list_members

List all team members and their roles.

**Parameters:** None

#### team_get_member

Get details about a specific team member by their author name.

**Parameters:**

| Parameter | Type   | Required | Description                                  |
| --------- | ------ | -------- | -------------------------------------------- |
| `author`  | string | ✅       | The author name to retrieve                  |

### Flags — Hush Protocol (5)

#### team_pass_flag

Signal a team communication flag (blocker, needs_review, help_requested, fyi).

**Parameters:**

| Parameter       | Type   | Required | Description                                                       |
| --------------- | ------ | -------- | ----------------------------------------------------------------- |
| `flag_type`     | string | ✅       | Flag vocabulary term (e.g., `blocker`, `needs_review`)            |
| `message`       | string | ✅       | Description of the flag (1–49,000 chars)                          |
| `target_user`   | string | ❌       | Target user or team (with or without @)                           |
| `link`          | string | ❌       | Relatable URL or reference link                                   |
| `author`        | string | ❌       | Override author (default: auto-detected)                          |
| `project_number`| number | ❌       | Link to GitHub Project                                            |
| `workspace_id`  | string | ❌       | Workspace ID for data isolation                                   |
| `issue_number`  | number | ❌       | Link to GitHub Issue                                              |

**Example:**

```javascript
team_pass_flag({
  flag_type: "blocker",
  message: "DB migration blocks deploy — schema conflict on users table",
  tags: ["deploy", "database"],
  issue_number: 42
});
```

**Response:**

```json
{
  "success": true,
  "entry": {
    "id": 58,
    "content": "⚠️ [BLOCKER] DB migration blocks deploy \u2014 schema conflict on users table",
    "entry_type": "flag",
    "timestamp": "2026-04-12T17:00:00.000Z",
    "tags": ["deploy", "database"],
    "author": "Alice"
  },
  "flag_type": "blocker",
  "author": "Alice"
}
```

#### team_resolve_flag

Mark an active flag as resolved. Idempotent — resolving an already-resolved flag returns success.

**Parameters:**

| Parameter    | Type   | Required | Description                                     |
| ------------ | ------ | -------- | ----------------------------------------------- |
| `flag_id`    | number | ✅       | ID of the flag entry to resolve                 |
| `resolution` | string | ❌       | Resolution explanation                          |

**Example:**

```javascript
team_resolve_flag({
  flag_id: 58,
  resolution: "Resolved via PR #88 — migration reordered"
});
```

**Response:**

```json
{
  "success": true,
  "entry": {
    "id": 58,
    "content": "⚠️ [BLOCKER] DB migration blocks deploy \u2014 schema conflict on users table",
    "entry_type": "flag",
    "timestamp": "2026-04-12T17:00:00.000Z",
    "tags": ["deploy", "database"],
    "author": "Alice"
  },
  "flag_type": "blocker",
  "resolved": true,
  "resolution": "Resolved via PR #88 — migration reordered"
}
```

**Vocabulary:** Configurable via `FLAG_VOCABULARY` env var (CLI: `--flag-vocabulary`). Default: `blocker`, `needs_review`, `help_requested`, `fyi`.

#### team_list_flags

Query and filter Hush Protocol flags with structured metadata.

**Parameters:**

| Parameter     | Type   | Required | Description                                                  |
| ------------- | ------ | -------- | ------------------------------------------------------------ |
| `status`      | string | ❌       | Filter: `"active"` (default), `"resolved"`, or `"all"`       |
| `flag_type`   | string | ❌       | Filter by flag type (e.g., `blocker`)                        |
| `target_user` | string | ❌       | Filter by target user (with or without @)                    |
| `author`      | string | ❌       | Filter by flag author                                        |
| `sort_by`     | string | ❌       | `"timestamp"` (default) or `"priority"` (severity-first)     |
| `limit`       | number | ❌       | Max flags to return (default: 50)                            |

**Example:**

```javascript
team_list_flags({
  status: "active",
  sort_by: "priority"
});
```

**Response:**

```json
{
  "success": true,
  "flags": [
    {
      "id": 58,
      "flag_type": "blocker",
      "target_user": "bob",
      "author": "Alice",
      "message": "DB migration blocks deploy",
      "resolved": false,
      "age_hours": 36.2,
      "is_stale": true
    }
  ],
  "count": 1,
  "active_count": 1,
  "resolved_count": 0
}
```

#### team_update_flag

Update a flag's metadata without resolving it. Escalate severity, reassign, edit, add links, or reopen resolved flags.

**Parameters:**

| Parameter     | Type        | Required | Description                                           |
| ------------- | ----------- | -------- | ----------------------------------------------------- |
| `flag_id`     | number      | ✅       | ID of the flag entry                                  |
| `flag_type`   | string      | ❌       | New flag type (validated against vocabulary)           |
| `target_user` | string\|null | ❌       | New target user (null to clear)                       |
| `message`     | string      | ❌       | Updated message body                                  |
| `link`        | string\|null | ❌       | Updated reference URL (null to clear)                 |
| `reopen`      | boolean     | ❌       | Set `true` to reopen a resolved flag                  |

**Example:**

```javascript
team_update_flag({
  flag_id: 58,
  flag_type: "blocker",
  target_user: "devops",
  link: "https://github.com/org/repo/issues/99"
});
```

**Response:**

```json
{
  "success": true,
  "flag_type": "blocker",
  "target_user": "devops",
  "resolved": false,
  "changes": ["target_user: bob \u2192 devops", "link: updated"]
}
```

#### team_get_flag_analytics

Get aggregate Hush Protocol flag analytics.

**Parameters:**

| Parameter | Type   | Required | Description                                              |
| --------- | ------ | -------- | -------------------------------------------------------- |
| `period`  | string | ❌       | Trend period: `"day"`, `"week"` (default), or `"month"`  |

**Example:**

```javascript
team_get_flag_analytics({ period: "week" });
```

**Response:**

```json
{
  "success": true,
  "summary": {
    "total_flags": 24,
    "active_flags": 3,
    "resolved_flags": 21,
    "avg_resolution_hours": 4.2,
    "median_resolution_hours": 2.8,
    "stale_count": 1
  },
  "by_type": {
    "blocker": { "total": 8, "active": 1, "avg_resolution_hours": 2.1 },
    "needs_review": { "total": 10, "active": 2, "avg_resolution_hours": 5.6 }
  },
  "by_target": [
    { "user": "bob", "received": 8, "active": 1 },
    { "user": "alice", "received": 6, "active": 0 }
  ],
  "trend": {
    "current_period": 5,
    "previous_period": 8,
    "change_pct": -37
  }
}
```

## 📡 Resources (5)

### memory://team/recent

Returns the 10 most recent team entries, enriched with author information.

**Response:**

```json
{
  "entries": [
    {
      "id": 15,
      "content": "...",
      "entry_type": "project_decision",
      "timestamp": "2026-03-05T19:00:00.000Z",
      "tags": ["architecture"],
      "author": "Alice"
    }
  ],
  "count": 1,
  "source": "team"
}
```

### memory://team/statistics

Provides team database statistics including author breakdown.

**Response:**

```json
{
  "configured": true,
  "totalEntries": 42,
  "entriesByType": {
    "project_decision": 15,
    "technical_achievement": 12,
    "learning": 8,
    "bug_fix": 7
  },
  "authors": [
    { "author": "Alice", "count": 20 },
    { "author": "Bob", "count": 15 },
    { "author": "Carol", "count": 7 }
  ],
  "source": "team"
}
```

### memory://flags

Active (unresolved) team flags dashboard. Returns all flags where `auto_context.resolved` is `false`.

**Response:**

```json
{
  "activeFlags": [
    {
      "id": 58,
      "flag_type": "blocker",
      "message": "DB migration blocks deploy",
      "author": "Alice",
      "createdAt": "2026-04-12T17:00:00.000Z"
    }
  ],
  "count": 1
}
```

### memory://flags/vocabulary

Returns the configured flag vocabulary terms.

**Response:**

```json
{
  "vocabulary": ["blocker", "needs_review", "help_requested", "fyi"],
  "source": "default"
}
```

### memory://flags/history

Recently resolved flags with resolution details and average time-to-resolution (7-day window). Requires `TEAM_DB_PATH`.

**Response:**

```json
{
  "resolvedFlags": [
    {
      "id": 55,
      "flag_type": "needs_review",
      "author": "Bob",
      "resolvedAt": "2026-04-14T10:00:00Z",
      "resolution": "Approved in PR #92",
      "resolutionTimeHours": 3.2
    }
  ],
  "count": 1,
  "avgResolutionHours": 3.2
}
```

## 🔍 Cross-Database Search

When `TEAM_DB_PATH` is configured, the standard search tools automatically merge results from both databases:

### search_entries

```javascript
search_entries({ query: "authentication" });
```

Results include a `source` marker on each entry:

```json
{
  "entries": [
    { "id": 42, "content": "...", "source": "personal" },
    { "id": 15, "content": "...", "source": "team", "author": "Alice" }
  ]
}
```

### search_by_date_range

```javascript
search_by_date_range({
  start_date: "2026-01-01",
  end_date: "2026-03-31",
});
```

Team entries are merged into results with `source: "team"` markers.

## 📊 Integration Points

Team data is surfaced in several existing resources:

| Resource            | Team Integration                                                         |
| ------------------- | ------------------------------------------------------------------------ |
| `memory://briefing` | Includes "Team DB" row with team entry count and active flags in the session table |
| `memory://health`   | Includes `teamDatabase` block with `configured`, `entryCount`, `authors` |

## 🎨 Use Cases

### Architecture Decisions

```javascript
team_create_entry({
  content:
    "Decision: Using microservices for the payment system. Rationale: Better scalability, independent deployment.",
  entry_type: "project_decision",
  tags: ["architecture", "microservices", "payments"],
  significance_type: "breakthrough",
});
```

### Implementation Notes

```javascript
team_create_entry({
  content:
    "Completed payment gateway integration. Webhook endpoints at /api/webhooks/stripe, retry with exponential backoff.",
  entry_type: "technical_achievement",
  tags: ["implementation", "payments", "stripe"],
  project_number: 2,
});
```

### Bug Investigation Results

```javascript
team_create_entry({
  content:
    "Root cause: Race condition in concurrent transaction handling. Fixed with database-level locking. See PR #85.",
  entry_type: "bug_fix",
  tags: ["debugging", "payments", "concurrency"],
  pr_number: 85,
});
```

### Session Handoffs

```javascript
// Triggered seamlessly via the `/team-session-summary` prompt
team_create_entry({
  content:
    "Session summary: Integrated payment gateway. Pending: Add tests for webhook retries. Next up: Verify Stripe dashboard events.",
  entry_type: "retrospective",
  tags: ["session-summary", "payments"],
  significance_type: "milestone",
});
```

## 🔒 Security & Privacy

### Separation Model

- **Personal database** (`DB_PATH`) — Your private journal, never shared
- **Team database** (`TEAM_DB_PATH`) — Shared entries with author attribution
- **No cross-contamination** — Tools operate on one database at a time; only search merges results read-only
- **Author transparency** — Every team entry records who created it

### Access Control

- Control access by managing who can read/write the team database file
- In Git-based workflows, use repository permissions
- In Docker, mount the team DB as a shared volume with appropriate permissions
- Never store sensitive personal data in the team database

## 🔍 Troubleshooting

### Team Database Not Configured

**Error:** `"Team database not configured. Set TEAM_DB_PATH environment variable to enable team collaboration."`

**Solution:** Add `TEAM_DB_PATH` to your MCP client configuration pointing to a writable file path. The database file is created automatically on first use.

### Schema Migration

If you encounter `"no such column"` errors after upgrading, the server automatically detects and adds missing columns to existing team databases. Restart the MCP server to trigger migration.

### Author Shows as "unknown"

**Cause:** Neither `TEAM_AUTHOR` env var nor `git config user.name` is set.

**Solution:**

```bash
# Option 1: Set env var
export TEAM_AUTHOR="Your Name"

# Option 2: Configure Git
git config --global user.name "Your Name"
```

## 📚 Related Documentation

- [Tools](Tools) — Complete MCP tools reference
- [Resources](Resources) — All MCP resources
- [Configuration](Configuration) — Environment variables and setup
- [Architecture](Architecture) — System architecture details
- [Home](Home) — Documentation overview

---

**Questions?** See [Troubleshooting](#-troubleshooting) or open an issue on [GitHub](https://github.com/neverinfamous/memory-journal-mcp/issues).
