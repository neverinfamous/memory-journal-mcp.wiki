# Team Collaboration

> [!TIP]
> **Value Proposition:** Empower your team with a secure, isolated shared journal. Enforce robust role-based access control, precisely attribute decisions, and synchronize collective memory seamlessly without mixing personal knowledge.

## Overview

Memory Journal supports team collaboration through a **dedicated team database** with separate tools, resources, and author attribution. Team entries live in their own SQLite database, completely independent from your personal journal.

### Key Concepts

- **Separate database** — Team entries are stored in a dedicated file configured via `TEAM_DB_PATH`
- **Workspace isolation** — Like personal journals, team entries are scoped to specific projects. You must bootstrap a workspace (via `memory-journal-mcp project create` or `mj.admin.registerProject`) before collaborating to ensure proper context routing.
- **Author attribution** — Every team entry records who created it
- **Dedicated tools** — `team` (core, search, analytics, relationships, io, backup, admin, and vector tools) for team operations
- **Team resources** — Read-only resources for browsing team data
- **Real-Time Subscriptions** — `resources/subscribe` notifies clients on team data changes
- **Cross-DB search** — When `TEAM_DB_PATH` is set and `include_team` is `true` (default), `search_entries` (across `fts`, `semantic`, `hybrid`, and `auto` modes, querying `teamVectorManager` with FTS fallback when team embeddings are unavailable) and `search_by_date_range` merge team hits.

## 🔧 Configuration

### Environment Variables

| Variable | CLI Flag | Description | Default |
| -------- | -------- | ----------- | ------- |
| `TEAM_DB_PATH` | `--team-db` | Path to the team database file (absolute path recommended for MCP clients) | _(none — team disabled)_ |
| `ADDITIONAL_TEAM_DBS` | `--additional-team-dbs` | JSON object mapping team labels to database file paths (e.g., `'{"Platform":"/data/platform.db"}'`) for cross-team search discovery | _(none)_ |
| `TEAM_AUTHOR` | _(env only)_ | Explicit author name for unauthenticated team operations (when OAuth is active, authenticated JWT claims resolve `sub` → `subject` → verified `email` (`email_verified === true`) → `client_id` → `'unknown'` without falling back to `TEAM_AUTHOR` or OS username; preserves original case) | `'unknown'` (rejected by team writes/RBAC unless `TEAM_AUTHOR` or OAuth is active) |
| `TEAM_DEFAULT_ROLE` | `--team-default-role` | Default role for unrecognized members once RBAC is initialized | `denied` |
| `TEAM_ADMIN` | `--team-admin` | Bootstrap admin author name | _(none)_ |

> [!WARNING]
> **Security Warning:** Because `TEAM_DB_PATH` is accessed by multiple users or processes, it must be placed on a secure shared volume with strict access controls to prevent unauthorized data access or modification.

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
        "TEAM_DEFAULT_ROLE": "viewer",
        "TEAM_ADMIN": "Alice",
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
  - TEAM_DEFAULT_ROLE=viewer
  - TEAM_ADMIN=Alice
volumes:
  - ./data:/data
```

> [!NOTE]
> If `TEAM_DB_PATH` is not set, all team tools and resources return structured errors indicating team collaboration is disabled. No other functionality is affected.

## 🛡️ Role-Based Access Control (RBAC)

Memory Journal implements RBAC for team databases to enforce secure collaboration:

- **Admin**: Full access (`requiresAdminScope: true`). Can create/update/delete any member's entries, manage team members and roles (`team_add_member`, `team_remove_member`, `team_update_member_role`), manage author alias tools (`team_add_author_alias`, `team_remove_author_alias`, `team_list_author_aliases`, `team_resolve_author`, `team_consolidate_authors`), and perform administrative operations (`team_merge_tags`, `team_backup`, `team_rebuild_vector_index`, `team_export_markdown`).
- **Member**: Can create entries (`team_create_entry`, `team_batch_create_entries`), update (`team_update_entry`, `team_batch_update_entries`) or soft-delete (`team_delete_entry`, `team_batch_delete_entries`) their own entries, restore (`team_restore_entry`) soft-deleted entries, link entries (`team_link_entries`), unlink directed edges originating from entries they authored (`team_unlink_entries` via `checkSingleTeamOwnership` on `from_entry_id`; returns `PERMISSION_DENIED` on another member's `from_entry_id`), index entries (`team_add_to_vector_index`), import Markdown/external records (`team_import_markdown`, `team_import_external`), and read all entries. Cannot delete or update other members' entries, unlink edges originating from other members' entries, permanently delete entries, or run admin-only tools (`team_add_member`, `team_remove_member`, `team_update_member_role`, `team_merge_tags`, `team_backup`, `team_rebuild_vector_index`, `team_export_markdown`, or the `team_*_author*` alias tools).
- **Viewer**: Read-only access (`readOnlyHint: true`, including `team_export_entries` and `team_list_deleted_entries`). Cannot create, update, link/unlink (`AUTHORIZATION_FAILED`), or delete entries.

**Bootstrapping Admins**: Use the `TEAM_ADMIN` environment variable to define the initial administrator. For example, `TEAM_ADMIN="Alice"`.

**Fail-Closed Default Role**: Once `team_members` has at least one registered member, unrecognized users receive the role defined in `TEAM_DEFAULT_ROLE` (defaults to `denied`, enforcing fail-closed access control unless explicitly configured otherwise).

## 🔔 Real-Time Subscriptions

Memory Journal supports real-time updates for its team resources via the standard MCP `resources/subscribe` and `resources/unsubscribe` endpoints.

Clients that support subscriptions (like Cursor and Claude Desktop) will automatically receive notifications via `triggerTeamNotifications` and the MCP tool registration wrapper (`register-tools-helpers.ts`) whenever team mutations (`team_create_entry`, `team_update_entry`, `team_delete_entry`, `team_batch_create_entries`, `team_batch_update_entries`, `team_batch_delete_entries`, `team_restore_entry`, `team_merge_tags`, `team_link_entries` [when `!duplicate`], `team_unlink_entries` [when `deleted_count > 0`], `team_import_markdown`, `team_import_external`, `team_add_member`, `team_remove_member`, `team_update_member_role`, `team_add_author_alias`, `team_remove_author_alias`, `team_consolidate_authors`, `team_backup`, `team_rebuild_vector_index`, `team_add_to_vector_index`) update the following resources:

- `memory://team/recent`
- `memory://team/statistics`
- `memory://insights/team-collaboration`
- `memory://briefing`

This enables seamless collaboration, ensuring you're instantly notified when teammates add or update shared entries, without needing to manually refresh.

## Team Tools

> [!NOTE]
> Equip your AI workforce with a comprehensive suite of `team_*` tools—mirroring the power of the core journal while automatically enforcing Role-Based Access Control (RBAC) and strict author attribution. All `team_*` tools support workspace isolation, structured error reporting, and role checks. From bulk data processing to semantic vector searches, your agents have everything they need to synchronize collective intelligence.
>
> **Validation Note:** All schemas strictly enforce standard **Zod validation** for safe parsing using a dual-schema input pattern separating relaxed SDK-facing `*SchemaMcp` input schemas (accepting stringified/aliased values from LLMs) and strict handler-internal `*Schema` input schemas, alongside separate `*OutputSchema` definitions. FTS config validations, limit coercion, opaque cursor pagination, and optimistic concurrency controls are used globally. Handlers catch errors and return structured `{ success: false, error, code, category, suggestion, recoverable }` responses via `formatHandlerError()`.

### Core

#### team_create_entry

Create an entry in the team database with author attribution and automatic vector indexing (`autoIndexEntry`).

**Parameters:**

| Parameter           | Type     | Required | Description                                      |
| ------------------- | -------- | -------- | ------------------------------------------------ |
| `content`           | string   | ✅       | Entry content (1–50,000 chars)                   |
| `workspace_id`      | string   | ❌       | Workspace ID for data isolation (defaults to `'default'` if unresolved) |
| `author`            | string   | ❌       | Override author (default: auto-detected)         |
| `entry_type`        | string   | ❌       | Entry type (default: `personal_reflection`)   |
| `tags`              | string[] | ❌       | Tags to attach (when `tags` includes `"session-summary"`, `TeamCreateEntrySchema` requires the 4 session-summary markdown headers: `## Accomplished`, `## Unfinished / Blocked`, `## Context for Next Session`, `## Commits`, and rejects content containing duplicate session-summary headers) |
| `significance_type` | string   | ❌       | Significance marker                              |
| `project_owner`     | string   | ❌       | Link to GitHub project owner                     |
| `issue_number`      | number   | ❌       | Link to GitHub issue (auto-populates `issueUrl`) |
| `issue_url`         | string   | ❌       | Full URL to GitHub issue                         |
| `pr_number`         | number   | ❌       | Link to GitHub PR                                |
| `pr_url`            | string   | ❌       | Full URL to GitHub PR                            |
| `pr_status`         | string   | ❌       | PR status: draft/open/merged/closed              |
| `project_number`    | number   | ✅*      | Link to GitHub Project (must resolve to a valid project—either passed explicitly, resolved via `workspace_id` in `PROJECT_REGISTRY` / `projectRegistry`, or configured via `DEFAULT_PROJECT_NUMBER`—otherwise `team_create_entry` returns a `VALIDATION_ERROR`; never inferred from prose or tags) |
| `workflow_run_id`   | number   | ❌       | Link to GitHub Actions workflow run              |
| `workflow_name`     | string   | ❌       | GitHub Actions workflow name                     |
| `workflow_status`   | string   | ❌       | Workflow status: queued/in_progress/completed    |
| `auto_context`      | string   | ❌       | JSON string of Git/GitHub context (when `tags` includes `"commit-narrative"`, or `"session-summary"` with `auto_context` provided, `auto_context` must contain a non-empty `commits` array) |
| `trust_score`       | number   | ❌       | Trust/veracity score (0.0–1.0)                   |
| `validation_status` | string   | ❌       | Code verification state (passed, none, failed)     |
| `impact_score`      | number   | ❌       | Blast radius multiplier (0.0–1.0)                |
| `session_id`        | string   | ❌       | Current conversational context Session ID        |
| `relationships`     | object[] | ❌       | Array of `{targetId, relationType}` (snake_case `target_id`/`relation_type` is also auto-healed, along with all 9 legacy relationship type aliases: `relates_to`/`related_to`/`duplicates` -> `references`, `depends_on` -> `blocked_by`, `builds_on`/`continues`/`evolves`/`supersedes` -> `evolves_from`, and `resolves` -> `resolved`; do not manually call `team_link_entries`) |
| `anchors`           | object[] | ❌       | Optional array of file/symbol anchors (`{ anchor_path, anchor_type, status? }`) attached to the created entry |
| `auto_link`         | boolean  | ❌       | Automatically create up to 2 deterministic same-session/shared-anchor links (prioritizing non-`commit-narrative` shared-anchor peers; also supported on CLI `entry create --team --auto-link`) when `true` (default: `false`) |

**Author Resolution (`resolveAuthenticatedAuthor()` / `getCallerIdentity()` & `resolveAuthor()`):**

1. Authenticated OAuth JWT claim (`resolveAuthenticatedAuthor()` and `getCallerIdentity()` resolve `sub` -> `subject` -> verified `email` (`email_verified === true`) -> `client_id` -> `'unknown'`, trimmed, case preserved, with no fallback to `TEAM_AUTHOR` or OS user when OAuth is active)
2. `TEAM_AUTHOR` environment variable (unauthenticated mode only via `resolveExplicitTeamAuthor()`, trimmed, case preserved)
3. Legacy unauthenticated fallback: `resolveAuthor()` falls back to lowercase OS `USERNAME` or `USER` only when unauthenticated and `TEAM_AUTHOR` is unset; `resolveAuthenticatedAuthor()` and `getCallerIdentity()` do not fall back to OS user
4. `"unknown"` (fallback — rejected by `team_create_entry` with `PERMISSION_DENIED`)

> [!IMPORTANT]
> When OAuth is active, authenticated identity claims (`sub` -> `subject` -> verified `email` where `email_verified === true` -> `client_id` -> `'unknown'`; `preferred_username` and `name` are not trusted and there is no fallback to `TEAM_AUTHOR` or OS username) govern RBAC role resolution and author binding, and `team_create_entry` strictly binds authorship to the authenticated token principal — any mismatched explicit `author` override is always rejected under OAuth with `PERMISSION_DENIED`. In unauthenticated mode, mismatched explicit `author` overrides are rejected only for non-admin callers when Team RBAC is active (admins with active RBAC, and callers when RBAC is inactive, may override `author`). Furthermore, if author resolution falls back to `'unknown'`, `team_create_entry` rejects the request with `PERMISSION_DENIED`.

**Example:**

```javascript
team_create_entry({
  content:
    "Decision: Switched to event-driven architecture for order processing.",
  entry_type: "project_decision",
  tags: ["architecture", "decisions"],
  project_number: 1,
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
    "entryType": "project_decision",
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

| Parameter          | Type    | Required | Description                                                                                      |
| ------------------ | ------- | -------- | ------------------------------------------------------------------------------------------------ |
| `project_number`   | number  | ✅*      | Filter by GitHub Project (required for tenant isolation—pass explicitly or resolve via registered `workspace_id` / `DEFAULT_PROJECT_NUMBER`; fails closed with `VALIDATION_ERROR` if unresolved) |
| `limit`            | number  | ❌       | Max entries to return (default: 10)                                                              |
| `sort_by`          | string  | ❌       | `"timestamp"` (default), `"importance"`, or `"blended"` (returned entries always include `importanceScore`) |
| `cursor`           | string  | ❌       | Pagination cursor                                                                                |
| `offset`           | number  | ❌       | Zero-based pagination offset (default: `0`; used when `cursor` is omitted)                       |
| `workspace_id`     | string  | ❌       | Filter by Workspace ID                                                                           |
| `include_archived` | boolean | ❌       | Include archived entries (default: `false`)                                                      |
| `exclude_tags`     | string[] | ❌      | Exclude entries carrying any of these tags                                                       |

**Example:**

```javascript
team_get_recent({ project_number: 1, limit: 5 });
```

**Response:**

```json
{
  "entries": [
    {
      "id": 15,
      "content": "Decision: Switched to event-driven architecture...",
      "entryType": "project_decision",
      "timestamp": "2026-03-05T19:00:00.000Z",
      "tags": ["architecture"],
      "author": "Alice",
      "importanceScore": 0.45
    }
  ],
  "count": 1

}
```

#### team_get_entry_by_id

Retrieve a specific team entry with relationships, importance scoring (`importance: { score, breakdown: { significance, relationships, causal, recency, trustModifier } }`), and persisted `anchors`.

**Parameters:**

| Parameter                | Type    | Required | Description                                  |
| ------------------------ | ------- | -------- | -------------------------------------------- |
| `entry_id`               | number  | ✅       | ID of the team entry                         |
| `include_relationships`  | boolean | ❌       | Include linked entries (default: `true`)     |
| `project_number`         | number  | ✅*      | Required GitHub Project number for cross-tenant isolation (pass explicitly or resolve via registered `workspace_id` / `DEFAULT_PROJECT_NUMBER`; fails closed with `VALIDATION_ERROR` if unresolved) |
| `workspace_id`           | string  | ❌       | Filter by Workspace ID                       |
| `session_id`             | string  | ❌       | Session ID for silent team fallback parity   |

**Example:**

```javascript
team_get_entry_by_id({ entry_id: 15, project_number: 1 });
```

#### team_list_tags

List all tags used in the team database with usage counts.

**Parameters:** Optional `project_number` (`number`, positive integer; required when `projectRegistry` is active or `workspace_id` is `'*'`), `workspace_id` (`string`, max 255 chars), and `limit` (`number`, integer `1`–`5000`, ordered by usage count descending). Enforces strict schema (`z.object({ project_number, workspace_id, limit }).strict()`).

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

### Search

#### team_search

Search team entries by text, tags, or both.

**Parameters:**

| Parameter | Type     | Required | Description               |
| --------- | -------- | -------- | ------------------------- |
| `query`   | string   | ❌       | Full-text search query    |
| `tags`    | string[] | ❌       | Filter by tags            |
| `limit`   | number   | ❌       | Max results (default: 10) |
| `sort_by` | string   | ❌       | `"timestamp"` (default), `"importance"`, or `"blended"` |
| `project_number`| number | ✅*     | Filter by GitHub Project (resolved via `resolveTeamProjectNumber` from explicit value, registered `workspace_id`, or `DEFAULT_PROJECT_NUMBER`; fails closed with `VALIDATION_ERROR` if unresolved) |
| `workspace_id` | string | ❌   | Filter by workspace ID    |
| `anchor_path` | string | ❌    | Filter by relative code anchor file, directory prefix, `file#symbol`, or `file:line`/`file:Lstart-Lend` |
| `exclude_invalidated_anchors` | boolean | ❌ | Exclude entries having any `invalidated` anchor (default: `false`) |
| `min_trust_score` | number | ❌ | Minimum `trust_score` (`0.0–1.0`, unset defaults to `0.5`; note that unaudited `commit` entries carry `trust_score = 0.25` and are excluded by the default `0.5` threshold) |
| `validation_status` | string | ❌ | Filter by `validation_status` (`'passed'`, `'none'`, or `'failed'`) |
| `session_id` | string | ❌     | Filter by originating agent `session_id` |
| `compact` | boolean | ❌       | Strip null metadata fields and truncate content for token efficiency (default: `false`, defaults `max_content_chars` to `300`) |
| `max_content_chars` | integer | ❌ | Maximum content characters per entry (`50–50000`) |
| `max_content_bytes` | integer | ❌ | Code-point-safe maximum UTF-8 content bytes per entry (`50–150000`, alias `maxContentBytes`) |
| `include_neighbors` | boolean | ❌ | Attach up to 5 project-scoped 1-hop causal neighbors per entry (default: `false`) |
| `include_archived` | boolean | ❌ | Include archived entries (default: `false`) |
| `exclude_tags` | string[] | ❌ | Exclude entries carrying any of these tags |
| `entry_type`   | string   | ❌ | Filter results by entry type |
| `cursor`  | string   | ❌       | Pagination cursor (persists resolved `matchStrategy` across pages) |
| `fuzzy_match` | boolean | ❌    | Enable typo tolerance     |
| `auto_correct` | boolean | ❌   | Auto-correct query terms  |

> [!NOTE]
> `team_search` uses FTS5 full-text search with automatic `fts` → `trigram` → `fts_relaxed` → `like` cascade (`matchStrategy` returned in responses; optional `fuzzy_match` and `auto_correct`). Unlike `search_entries`, `team_search` does not accept `mode`, `include_facets`, `include_highlights`, `fts_weight`, or `semantic_weight`; use `team_semantic_search` for vector similarity search on the team database.
>
> A resolved `project_number` (via `resolveTeamProjectNumber` from explicit `project_number`, registered `workspace_id`, or `DEFAULT_PROJECT_NUMBER`) is required on `team_search` to prevent cross-tenant data leakage. If neither `query` nor `tags` is provided, `team_search` falls back to returning recent entries for the resolved `project_number`.



**Examples:**

```javascript
// Text search
team_search({ query: "authentication", project_number: 1 });

// Tag filter
team_search({ tags: ["architecture", "security"], project_number: 1 });

// Combined
team_search({ query: "JWT", tags: ["authentication"], project_number: 1, limit: 5 });
```

#### team_search_by_date_range

Search team entries within a date range with optional filters.

**Parameters:**

| Parameter    | Type     | Required | Description                    |
| ------------ | -------- | -------- | ------------------------------ |
| `start_date` | string   | ✅       | Start date (YYYY-MM-DD). Both dates are required. There is no sentinel default. |
| `end_date`   | string   | ✅       | End date (YYYY-MM-DD). Both dates are required. There is no sentinel default. |
| `entry_type` | string   | ❌       | Filter by entry type           |
| `tags`       | string[] | ❌       | Filter by tags                 |
| `limit`      | number   | ❌       | Max results (default: 50)      |
| `sort_by`    | string   | ❌       | `"timestamp"` (default), `"importance"`, or `"blended"` |
| `project_number`| number| ✅*      | GitHub Project number (resolved via `resolveTeamProjectNumber` from explicit value, registered `workspace_id`, or `DEFAULT_PROJECT_NUMBER`; fails closed with `VALIDATION_ERROR` if unresolved) |
| `cursor`     | string   | ❌       | Pagination cursor              |
| `workspace_id` | string | ❌       | Filter by workspace ID         |
| `include_archived` | boolean | ❌  | Include archived entries (default: `false`) |
| `exclude_tags` | string[] | ❌     | Exclude entries carrying any of these tags  |

**Example:**

```javascript
team_search_by_date_range({
  start_date: "2026-03-01",
  end_date: "2026-03-31",
  project_number: 1,
  tags: ["architecture"],
});
```

#### team_list_deleted_entries

List all recently soft-deleted team entries that can be restored.

**Parameters:**

| Parameter        | Type   | Required | Description                                     |
| ---------------- | ------ | -------- | ----------------------------------------------- |
| `project_number` | number | ✅*      | Required GitHub Project number for cross-tenant isolation (pass explicitly or resolve via registered `workspace_id` / `DEFAULT_PROJECT_NUMBER`; fails closed with `VALIDATION_ERROR` if unresolved) |
| `limit`          | number | ❌       | Max results (default: 50)                       |
| `offset`         | number | ❌       | Pagination offset (default: 0)                  |
| `workspace_id`   | string | ❌       | Filter by workspace ID (`workspace_id: '*'` is rejected fail-closed) |

### Admin

#### team_batch_create_entries

Create multiple team journal entries at once (Max 50 per batch). Ideal for data imports or bulk processing.

> [!NOTE]
> Each entry in the array requires `content` (and `workspace_id`, which auto-resolves from the active workspace or top-level `workspace_id`), while `project_number` (inherited from the top-level `project_number` if omitted per entry), `tags`, `entry_type`, `author`, `session_id`, `anchors`, `auto_link`, `relationships`, `auto_context`, quality telemetry (`impact_score`, `trust_score`, `validation_status`), and GitHub metadata (`project_owner`, `issue_number`, `issue_url`, `pr_number`, `pr_url`, `pr_status`, `workflow_run_id`, `workflow_name`, `workflow_status`) are supported directly on each batch entry.

**Parameters:**

| Parameter      | Type     | Required | Description                                             |
| -------------- | -------- | -------- | ------------------------------------------------------- |
| `entries`      | object[] | ✅       | Array of entry objects to create                        |
| `auto_index`   | boolean  | ❌       | Auto-index in vector search (default: `true`)           |
| `workspace_id` | string   | ❌       | Filter by workspace ID                                  |
| `project_number`| number  | ✅*      | GitHub Project number (resolved at root/item level or via registered `workspace_id`; fails closed if unresolved) |

#### team_batch_update_entries

Update multiple existing team journal entries in a single transaction (Max 50 per batch).

> [!NOTE]
> `project_number` resolves via `resolveTeamMutationProjectNumber` (explicit root/item value, registered `workspace_id` / `DEFAULT_PROJECT_NUMBER`, or each entry's existing `projectNumber` when omitted). Pass `expected_version` for optimistic locking. Each update item supports `content`, `entry_type`, `tags`, `anchors` (replaces code anchors and triggers vector re-indexing), optional per-item `auto_index` override (default `true`; pass `false` to skip vector re-indexing), `significance_type`, `is_archived`, `auto_context`, `session_id`, quality telemetry (`impact_score`, `trust_score`, `validation_status`), and GitHub/CI metadata.

**Parameters:**

| Parameter      | Type     | Required | Description                                             |
| -------------- | -------- | -------- | ------------------------------------------------------- |
| `updates`      | object[] | ✅       | Array of update objects (each requires `entry_id`; supports per-item `auto_index` override) |
| `auto_index`   | boolean  | ❌       | Default auto-index in vector search for items without an explicit per-item `auto_index` (default: `true`) |
| `workspace_id` | string   | ❌       | Filter by workspace ID                                  |
| `project_number`| number  | ✅*      | GitHub Project number (resolved via `resolveTeamMutationProjectNumber` from explicit root/item value, registered `workspace_id` / `DEFAULT_PROJECT_NUMBER`, or existing `projectNumber` when omitted; fails closed if unresolved) |

#### team_batch_delete_entries

Delete multiple existing team journal entries in a single transaction (Max 50 per batch).

> [!NOTE]
> Requires a resolved `project_number` (via `resolveTeamProjectNumber` from explicit `project_number`, registered `workspace_id`, or `DEFAULT_PROJECT_NUMBER`).

**Parameters:**

| Parameter      | Type     | Required | Description                                             |
| -------------- | -------- | -------- | ------------------------------------------------------- |
| `entry_ids`    | number[] | ✅       | Array of entry IDs to delete (Members can soft-delete their own entries; Admins can delete any member's entries) |
| `permanent`    | boolean  | ❌       | Permanently delete (default: `false` for soft-delete; `permanent: true` requires `admin` role) |
| `workspace_id` | string   | ❌       | Filter by workspace ID                                  |
| `project_number`| number  | ✅*      | GitHub Project number (resolved via `resolveTeamProjectNumber` from explicit value, registered `workspace_id`, or `DEFAULT_PROJECT_NUMBER`; fails closed if unresolved) |

#### team_restore_entry

Restore a soft-deleted team entry. Allowed for both `member` and `admin` roles.

**Parameters:**

| Parameter        | Type   | Required | Description                                             |
| ---------------- | ------ | -------- | ------------------------------------------------------- |
| `entry_id`       | number | ✅       | ID of team entry to restore                             |
| `project_number` | number | ✅*      | GitHub Project ID to enforce cross-tenant isolation (resolved via `resolveTeamMutationProjectNumber` from explicit value, registered `workspace_id` / `DEFAULT_PROJECT_NUMBER`, or existing `projectNumber` when omitted; fails closed if unresolved) |
| `workspace_id`   | string | ❌       | Filter by workspace ID                                  |

#### team_update_entry

Update an existing team entry.

**Parameters:**

| Parameter          | Type     | Required | Description                                          |
| ------------------ | -------- | -------- | ---------------------------------------------------- |
| `entry_id`         | number   | ✅       | ID of entry to update                                |
| `content`          | string   | ❌       | New content (a `.refine()` guard rejects partial session-summary overwrites where content starts with `## Context for Next Session`, `## Unfinished / Blocked`, or `## Commits` unless `## Accomplished` is also present) |
| `entry_type`       | string   | ❌       | New entry type                                       |
| `tags`             | string[] | ❌       | Replace tags (not additive)                          |
| `anchors`          | object[] | ❌       | Replace code anchors and trigger vector re-indexing  |
| `auto_index`       | boolean  | ❌       | Auto-index in vector search (default: `true`; pass `false` to skip vector re-indexing on tag/metadata-only edits) |
| `significance_type`| string   | ❌       | Update significance marker (nullable to clear)       |
| `project_number`   | number   | ✅*      | GitHub Project ID to enforce cross-tenant isolation (resolved via `resolveTeamMutationProjectNumber` from explicit value, registered `workspace_id` / `DEFAULT_PROJECT_NUMBER`, or the entry's existing `projectNumber` when omitted) |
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
| `session_id`       | string   | ❌       | Session ID for conversational context                |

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

Soft-delete a team entry (marks as deleted, preservable). Members can soft-delete their own entries; Admins can soft-delete any member's entries.

**Parameters:**

| Parameter          | Type   | Required | Description                                                          |
| ------------------ | ------ | -------- | -------------------------------------------------------------------- |
| `entry_id`         | number | ✅       | ID of entry to delete                                                |
| `project_number`   | number | ✅*      | GitHub Project ID to enforce cross-tenant isolation (resolved via `resolveTeamMutationProjectNumber` from explicit value, registered `workspace_id` / `DEFAULT_PROJECT_NUMBER`, or existing `projectNumber` when omitted; fails closed if unresolved) |
| `expected_version` | number | ❌       | Expected entry version for optimistic concurrency safety             |
| `workspace_id`     | string | ❌       | Filter by workspace ID                                               |

#### team_merge_tags

Merge a source tag into a target tag across team entries in the scoped `(workspace_id, project_number)` workspace/project (`requiresAdminScope: true`).

**Parameters:**

| Parameter    | Type   | Required | Description                    |
| ------------ | ------ | -------- | ------------------------------ |
| `source_tag` | string | ✅       | Tag to merge from (deleted)    |
| `target_tag` | string | ✅       | Tag to merge into (kept)       |
| `workspace_id` | string | ❌   | Workspace scope (rejects `'*'` with `ValidationError`; merges tags scoped to `(workspace_id, project_number)`) |
| `project_number` | number | ✅* | Required GitHub Project number for tenant isolation (pass explicitly or resolve via registered `workspace_id` / `DEFAULT_PROJECT_NUMBER`; fails closed if unresolved) |

**Response:**

```json
{
  "success": true,
  "message": "Merged tag \"arch\" into \"architecture\". Updated 5 entries.",
  "entriesUpdated": 5,
  "sourceDeleted": true
}
```

### Identity & Aliases

Tools for managing author identities and consolidating attributions. All `team_*_author*` alias tools (`team_add_author_alias`, `team_remove_author_alias`, `team_list_author_aliases`, `team_resolve_author`, `team_consolidate_authors`) require the `admin` role (`requiresAdminScope: true`). All five tools thread `workspace_id` into workspace-scoped SQLite alias operations, and `team_add_author_alias`, `team_remove_author_alias`, `team_resolve_author`, and `team_consolidate_authors` reject `workspace_id: "*"` with `ValidationError`.

#### team_add_author_alias

Map a raw author name to a canonical identity. Enforces canonical member collision protection: rejects an `alias` that collides with a different registered member's canonical `author` in `team_members` (preventing identity hijacking).

**Parameters:**

| Parameter          | Type   | Required | Description                                          |
| ------------------ | ------ | -------- | ---------------------------------------------------- |
| `alias`            | string | ✅       | The raw author name to map                           |
| `canonical_author` | string | ✅       | The canonical author identity                        |
| `workspace_id`     | string | ❌       | Optional workspace ID for scoping (rejects `"*"`)    |
| `project_number`   | number | ❌       | Optional GitHub Project number for scoping           |

#### team_remove_author_alias

Remove an author alias mapping.

**Parameters:**

| Parameter      | Type   | Required | Description                          |
| -------------- | ------ | -------- | ------------------------------------ |
| `alias`        | string | ✅       | The alias mapping to remove          |
| `workspace_id`   | string | ❌       | Optional workspace ID for scoping (rejects `"*"`) |
| `project_number` | number | ❌       | Optional GitHub Project number for scoping        |

#### team_list_author_aliases

List all registered author aliases.

**Parameters:**

| Parameter          | Type   | Required | Description                                |
| ------------------ | ------ | -------- | ------------------------------------------ |
| `canonical_author` | string | ❌       | Optional canonical author to filter by     |
| `workspace_id`     | string | ❌       | Optional workspace ID for scoping          |
| `project_number`   | number | ❌       | Optional GitHub Project number for scoping |

#### team_resolve_author

Resolve a raw author name to its canonical identity using registered aliases. Returns `{ original_author, canonical_author, is_aliased }`.

**Parameters:**

| Parameter      | Type   | Required | Description                        |
| -------------- | ------ | -------- | ---------------------------------- |
| `author`       | string | ✅       | The raw author name to resolve     |
| `workspace_id`   | string | ❌       | Optional workspace ID for scoping (rejects `"*"`) |
| `project_number` | number | ❌       | Optional GitHub Project number for scoping        |

#### team_consolidate_authors

Retroactively rewrite all past entries matching an author's aliases to the canonical author name (`requiresAdminScope: true`). Returns `{ success: true, updated_count, canonical_author }`.

**Parameters:**

| Parameter          | Type   | Required | Description                        |
| ------------------ | ------ | -------- | ---------------------------------- |
| `canonical_author` | string | ✅       | The canonical author name          |
| `workspace_id`     | string | ❌       | Optional workspace ID for scoping (rejects `"*"`) |
| `project_number`   | number | ❌       | Optional GitHub Project number for scoping        |

### Analytics

#### team_get_statistics

Get team database statistics including entry counts, type breakdown, period/activity breakdowns, and author activity.

**Parameters:**

| Parameter      | Type   | Required | Description                                               |
| -------------- | ------ | -------- | --------------------------------------------------------- |
| `group_by`     | string | ❌       | Group by period: `day`, `week`, `month` (default: `week`) |
| `workspace_id` | string | ❌       | Filter by workspace ID                                    |
| `project_number` | number | ✅*     | GitHub Project number (required when `projectRegistry` is active or `workspace_id` is `'*'`; fails closed if unresolved) |
| `session_id`   | string | ❌       | Session ID for silent team fallback parity                |

**Response:**

```json
{
  "success": true,
  "totalEntries": 42,
  "entriesByType": { "project_decision": 15, "technical_achievement": 12 },
  "entriesByPeriod": [
    { "period": "2026-W20", "count": 12 }
  ],
  "decisionDensity": [
    { "period": "2026-W20", "significantCount": 5 }
  ],
  "relationshipComplexity": {
    "totalRelationships": 18,
    "avgPerEntry": 0.43,
    "density": 0.3571
  },
  "activityTrend": {
    "currentPeriod": "2026-W20",
    "previousPeriod": "2026-W19",
    "growthPercent": 20
  },
  "causalMetrics": { "blocked_by": 1, "resolved": 4, "caused": 2 },
  "relationshipBreakdown": { "references": 10, "implements": 8 },
  "authors": [
    { "author": "Alice", "count": 20 },
    { "author": "Bob", "count": 15 }
  ]
}
```

#### team_get_cross_project_insights

Analyze patterns across GitHub Projects tracked in the team database.

**Parameters:**

| Parameter      | Type    | Required | Description                                               |
| -------------- | ------- | -------- | --------------------------------------------------------- |
| `start_date`   | string  | ❌       | Start date (YYYY-MM-DD)                                   |
| `end_date`     | string  | ❌       | End date (YYYY-MM-DD)                                     |
| `min_entries`  | integer | ❌       | Minimum entries to include a project (default: 3)         |
| `limit`        | integer | ❌       | Max projects to return (default: 100, max: 500)           |
| `workspace_id` | string  | ❌       | Filter by workspace ID                                    |
| `project_number` | integer | ✅*    | GitHub Project number (required when `projectRegistry` is active or `workspace_id` is `'*'`; fails closed if unresolved) |
| `session_id`   | string  | ❌       | Session ID for silent team fallback parity                |

**Example:**

```javascript
team_get_cross_project_insights({
  start_date: "2026-01-01",
  end_date: "2026-03-31",
  min_entries: 1,
  limit: 100,
});
```

**Response:**

```json
{
  "success": true,
  "project_count": 3,
  "total_entries": 28,
  "projects": [
    {
      "project_number": 2,
      "entry_count": 15,
      "first_entry": "2026-01-05",
      "last_entry": "2026-03-18",
      "active_days": 10,
      "top_tags": [{ "name": "architecture", "count": 8 }]
    }
  ],
  "inactive_projects": [
    {
      "project_number": 4,
      "last_entry_date": "2026-01-10"
    }
  ],
  "inactiveThresholdDays": 7,
  "time_distribution": [
    {
      "project_number": 2,
      "percentage": "53.6"
    }
  ]
}
```

#### team_get_collaboration_matrix

Evaluate team health and interactions by generating a matrix of cross-author interactions based on relationship data. Accepts `period` (`week`, `month`, `quarter`, default: `month`), `limit` (default: `20`, max: `100`), `workspace_id`, and `project_number` (strictly scoped to `(workspace_id, project_number)`).

**Parameters:**

| Parameter      | Type    | Required | Description                                                        |
| -------------- | ------- | -------- | ------------------------------------------------------------------ |
| `period`       | string  | ❌       | Time granularity: `week`, `month`, `quarter` (default: `month`)    |
| `limit`        | integer | ❌       | Max authors to include (default: 20, max: 100)                     |
| `workspace_id` | string  | ❌       | Filter by workspace ID                                             |
| `project_number` | integer | ✅*    | GitHub Project number (required when `projectRegistry` is active or `workspace_id` is `'*'`; fails closed if unresolved) |
| `session_id`   | string  | ❌       | Session ID for silent team fallback parity                |

**Example:**

```javascript
team_get_collaboration_matrix({
  period: "month",
  limit: 20,
});
```

**Response:**

```json
{
  "success": true,
  "totalAuthors": 2,
  "totalEntries": 35,
  "authorActivity": [
    { "author": "Alice", "period": "2026-03", "entryCount": 20 },
    { "author": "Bob", "period": "2026-03", "entryCount": 15 }
  ],
  "crossAuthorLinks": [
    { "fromAuthor": "Alice", "toAuthor": "Bob", "linkCount": 2 }
  ],
  "impactFactor": [
    { "author": "Bob", "inboundLinks": 2 },
    { "author": "Alice", "inboundLinks": 1 }
  ]
}
```

### Vector Search

#### team_semantic_search

Search team entries using ML-powered semantic similarity.

**Parameters:**

| Parameter              | Type    | Required | Description                                       |
| ---------------------- | ------- | -------- | ------------------------------------------------- |
| `query`                | string  | ❌       | Search query (required if entry_id not provided)  |
| `entry_id`             | integer | ❌       | Find entries related to this ID                   |
| `limit`                | integer | ❌       | Max results (default: 10)                         |
| `similarity_threshold` | float   | ❌       | Min similarity 0.0–1.0 (default: 0.25)            |
| `project_number`       | integer | ✅*      | REQUIRED (pass explicitly or resolve via registered `workspace_id` / `DEFAULT_PROJECT_NUMBER`; fails closed with `VALIDATION_ERROR` when unresolved). |
| `workspace_id`         | string  | ❌       | Filter by workspace ID                            |
| `tags`                 | string[]| ❌       | Filter results by tags                            |
| `exclude_tags`         | string[]| ❌       | Exclude entries carrying any of these tags        |
| `entry_type`           | string  | ❌       | Filter results by entry type                      |
| `start_date`           | string  | ❌       | Start date filter (YYYY-MM-DD)                    |
| `end_date`             | string  | ❌       | End date filter (YYYY-MM-DD)                      |
| `hint_on_empty`        | boolean | ❌       | Include hint when no results found (default: `true`) |
| `issue_number`         | integer | ❌       | Filter results by GitHub issue number             |
| `pr_number`            | integer | ❌       | Filter results by GitHub PR number                |
| `workflow_run_id`      | integer | ❌       | Filter results by GitHub Actions workflow run ID  |
| `include_archived`     | boolean | ❌       | Include archived entries (default: `false`)       |
| `session_id`           | string  | ❌       | Session ID for silent team fallback parity        |

**Example:**

```javascript
team_semantic_search({
  query: "authentication architecture decisions",
  project_number: 1,
  limit: 5,
  similarity_threshold: 0.4,
});
```

**Response:**

```json
{
  "success": true,
  "query": "authentication architecture decisions",
  "entries": [
    {
      "id": 15,
      "content": "Decision: Switched to event-driven architecture...",
      "entryType": "project_decision",
      "timestamp": "2026-03-05T19:00:00.000Z",
      "tags": ["architecture"],
      "author": "Alice",
      "importanceScore": 0.45,
      "similarity": 0.69
    }
  ],
  "count": 1

}
```

#### team_get_vector_index_stats

Get statistics about the team vector index including entry counts, model information, `isReady`, `formatVersionStale`, `rebuildInProgress`, and optional `rebuildProgress` (`{ inProgress, processed, total, indexed, failed, startedAt }`), plus `scopeNote` when any scope parameter is passed.

**Parameters:** Optional `workspace_id` (`string`, max 255), `project_number` (positive integer), and `session_id` (`string`, max 255). Enforces strict schema (`TeamGetVectorIndexStatsSchema`).

**Response:**

```json
{
  "available": true,
  "itemCount": 42,
  "modelName": "Xenova/all-MiniLM-L6-v2",
  "dimensions": 384,
  "isReady": true,
  "formatVersionStale": false,
  "rebuildInProgress": false,
  "success": true
}
```

#### team_rebuild_vector_index

Rebuild the team's semantic search vector index from all entries (`requiresAdminScope: true`).

**Parameters:** Optional `workspace_id` (`string`, max 255; scopes rebuild unless `'*'`), `project_number` (positive integer), `session_id` (`string`, max 255), and `background` (`boolean`, optional). Enforces strict schema. When `background: true`, runs a single-flight async host rebuild, fails closed on `MAINTENANCE_MODE`, and returns `{ success: true, started, alreadyRunning, totalEntries, entriesIndexed, rebuildInProgress: true, rebuildProgress? }` immediately (monitor via `team_get_vector_index_stats` or `memory://health`).

**Response:**

```json
{
  "success": true,
  "entriesIndexed": 42
}
```

#### team_add_to_vector_index

Add or re-index a specific team entry in the vector index (requires `member` or `admin` role).

**Parameters:**

| Parameter        | Type    | Required | Description                     |
| ---------------- | ------- | -------- | ------------------------------- |
| `entry_id`       | integer | ✅       | ID of team entry to index       |
| `project_number` | integer | ✅*      | GitHub Project number (resolved via `resolveTeamMutationProjectNumber` from explicit value, registered `workspace_id` / `DEFAULT_PROJECT_NUMBER`, or existing `projectNumber` when omitted; fails closed if unresolved) |
| `workspace_id`   | string  | ❌       | Filter by workspace ID          |
| `session_id`     | string  | ❌       | Session ID for silent team fallback parity |

**Response:**

```json
{
  "success": true,
  "entryId": 15
}
```

### Relationships

#### team_link_entries

Create a typed relationship between two team entries. Duplicate links are handled idempotently, returning `{ success: true, duplicate: true, relationship, message: "Relationship already exists" }`.

**Parameters:**

| Parameter           | Type   | Required | Description                                         |
| ------------------- | ------ | -------- | --------------------------------------------------- |
| `from_entry_id`     | number | ✅       | Source entry ID (MCP wire aliases: `from`, `from_id`, `source_id`) |
| `to_entry_id`       | number | ✅       | Target entry ID (MCP wire aliases: `to`, `to_id`, `target_id`) |
| `relationship_type` | string | ❌       | Type: `evolves_from`, `references`, `implements`, `clarifies`, `response_to`, `blocked_by`, `resolved`, `caused` (default: `references`; MCP wire aliases: `type`, `rel`; 9 value aliases auto-healed: `relates_to`/`related_to`/`duplicates` -> `references`, `depends_on` -> `blocked_by`, `builds_on`/`continues`/`evolves`/`supersedes` -> `evolves_from`, `resolves` -> `resolved`) |
| `description`       | string | ❌       | Description of the relationship (MCP wire aliases: `message`, `text`) |
| `project_number`    | number | ✅*      | Required GitHub Project number for cross-tenant isolation (resolved via explicit value, registered `workspace_id` / `DEFAULT_PROJECT_NUMBER`, or `fromEntry.projectNumber`; fails closed with `VALIDATION_ERROR` if unresolved and rejects cross-project links even when omitted) |
| `workspace_id`      | string | ❌       | Filter by workspace ID                              |
| `session_id`        | string | ❌       | Session ID for silent team fallback parity          |

#### team_unlink_entries

Remove one typed directed relationship (or all directed edges when `relationship_type` is omitted) between two team entries. Requires at least `'member'` RBAC (`'viewer'` fails with `AUTHORIZATION_FAILED`), enforces directed-edge author ownership (`checkSingleTeamOwnership` on `from_entry_id`: `'member'` can unlink edges originating from entries they authored, returning `PERMISSION_DENIED` on another member's entry; `'admin'` can unlink any edge in the workspace/project), and returns idempotent `{ success: true, deleted: false, deleted_count: 0, ... }` when no matching edge exists.

**Parameters:**

| Parameter           | Type   | Required | Description                                         |
| ------------------- | ------ | -------- | --------------------------------------------------- |
| `from_entry_id`     | number | ✅       | Source entry ID (MCP wire aliases: `from`, `from_id`, `source_id`; self-loops rejected) |
| `to_entry_id`       | number | ✅       | Target entry ID (MCP wire aliases: `to`, `to_id`, `target_id`) |
| `relationship_type` | string | ❌       | Specific canonical relationship type (or any of the 9 value aliases above) to remove; omit to remove all directed edges `from_entry_id -> to_entry_id` |
| `project_number`    | number | ✅*      | Required GitHub Project number verified against both active endpoints |
| `workspace_id`      | string | ❌       | Concrete workspace ID (`'*'` rejected) |
| `session_id`        | string | ❌       | Session ID for silent team fallback parity |

#### team_visualize_relationships

Generate a Mermaid diagram of team entry relationships.

**Parameters:**

| Parameter      | Type   | Required | Description                      |
| -------------- | ------ | -------- | -------------------------------- |
| `entry_id`     | number | ❌       | Root entry for visualization     |
| `tag`          | string | ❌       | Filter entries by a single tag   |
| `relationship_type` | string | ❌  | Filter traversal hops and rendered edges to a specific canonical relationship type (aliases `type`, `rel`, plus all 9 legacy value aliases) |
| `depth`        | number | ❌       | Traversal depth 1–5 (default: 2) |
| `limit`          | number | ❌       | Max entries to include (1–500; values `> 500` clamp to 500; omitted defaults: `20` for `entry_id`, 50 for `tag`, 20 recent) |
| `include_content` | boolean | ❌     | Include 40-char first-line entry content previews in node labels (default: `true`; pass `false` for compact `#id` labels) |
| `format`         | string | ❌       | `'mermaid' \| 'edges' \| 'both'` (default: `'both'`; `'mermaid'` omits `nodes`/`edges`, `'edges'` omits `mermaid`) |
| `project_number` | number | ✅*      | Required GitHub Project number for cross-tenant isolation (pass explicitly or resolve via registered `workspace_id` / `DEFAULT_PROJECT_NUMBER`; fails closed with `VALIDATION_ERROR` if unresolved) |
| `workspace_id`   | string | ❌       | Filter by workspace ID                                                                                                        |

**Response:**

```json
{
  "success": true,
  "mermaid": "graph LR\n  e15[\"#15: Decision: Switched to event-driven...\"]\n  e12[\"#12: Spec: Order processing...\"]\n  e15 ==>|implements| e12\n",
  "nodeCount": 2,
  "edgeCount": 1,
  "nodes": [
    { "id": 15, "label": "Decision: Switched to event-driven..." },
    { "id": 12, "label": "Spec: Order processing..." }
  ],
  "edges": [
    { "from": 15, "to": 12, "type": "implements" }
  ]
}
```

### IO

#### team_export_entries

Export team entries to JSON or Markdown. Returns `{ success: true, format, data, count, truncated }` (where `data` is always a string—containing `JSON.stringify(entries)` when `format: "json"` or the formatted Markdown string when `format: "markdown"`—and `truncated` indicates whether the 5MB payload cap was reached).

**Parameters:**

| Parameter    | Type     | Required | Description                                  |
| ------------ | -------- | -------- | -------------------------------------------- |
| `format`     | string   | ❌       | `json` or `markdown` (default: `json`)       |
| `start_date` | string   | ❌       | Start date (YYYY-MM-DD)                      |
| `end_date`   | string   | ❌       | End date (YYYY-MM-DD)                        |
| `entry_type` | string   | ❌       | Filter by entry type                         |
| `tags`       | string[] | ❌       | Filter by tags                               |
| `limit`      | number   | ❌       | Max entries (default: 100, max: 5000)        |
| `project_number` | number | ✅*    | Required GitHub Project number (pass explicitly or resolve via registered `workspace_id` / `DEFAULT_PROJECT_NUMBER`; fails closed if unresolved) |
| `workspace_id` | string | ❌       | Filter by workspace ID                       |

**Example:**

```javascript
team_export_entries({
  format: "markdown",
  start_date: "2026-03-01",
  end_date: "2026-03-31",
  tags: ["architecture"],
});
```

#### team_export_markdown

Export team journal to a structured directory of Markdown files.

**Parameters:**

| Parameter        | Type     | Required | Description                                          |
| ---------------- | -------- | -------- | ---------------------------------------------------- |
| `output_dir`     | string   | ✅       | Target directory for .md files                       |
| `project_number` | number   | ✅*      | GitHub Project number (resolved via `resolveTeamProjectNumber` from explicit value, registered `workspace_id` / `output_dir` path, or `DEFAULT_PROJECT_NUMBER`; fails closed if unresolved) |
| `start_date`     | string   | ❌       | Start date filter (YYYY-MM-DD)                       |
| `end_date`       | string   | ❌       | End date filter (YYYY-MM-DD)                         |
| `tags`           | string[] | ❌       | Filter by tags                                       |
| `limit`          | number   | ❌       | Max entries to export (default: 100, max: 500)       |
| `workspace_id`   | string   | ❌       | Filter by workspace ID                               |

#### team_import_markdown

Import team entries from a structured directory of Markdown files.

**Parameters:**

| Parameter        | Type     | Required | Description                                          |
| ---------------- | -------- | -------- | ---------------------------------------------------- |
| `source_dir`     | string   | ✅       | Directory containing .md files to import             |
| `project_number` | number   | ✅*      | GitHub Project number (resolved via `resolveTeamProjectNumber` from explicit value, registered `workspace_id` / `source_dir` path, or `DEFAULT_PROJECT_NUMBER`; fails closed if unresolved) |
| `dry_run`        | boolean  | ❌       | Parse and validate without writing (default: false)  |
| `limit`          | number   | ❌       | Max files to process (default: 100, max: 500)        |
| `workspace_id`   | string   | ❌       | Filter by workspace ID                               |

#### team_import_external

Import knowledge management exports (Notion, Obsidian, Logseq) into the team journal.

**Parameters:**

| Parameter            | Type     | Required | Description                                          |
| -------------------- | -------- | -------- | ---------------------------------------------------- |
| `source_dir`         | string   | ✅       | Directory containing files to import                 |
| `source_format`      | string   | ✅       | Source format (notion, obsidian, logseq)             |
| `project_number`     | number   | ✅*      | GitHub Project number (resolved via `resolveTeamProjectNumber` from explicit value, registered `workspace_id` / `source_dir` path, or `DEFAULT_PROJECT_NUMBER`; fails closed if unresolved) |
| `dry_run`            | boolean  | ❌       | Parse and validate without writing (default: false)  |
| `limit`              | number   | ❌       | Max files to process (default: 100, max: 500)        |
| `default_entry_type` | string   | ❌       | Default entry type to use for imported files         |
| `workspace_id`       | string   | ❌       | Filter by workspace ID                               |

### Backup

#### team_backup

Create a timestamped backup of the team database (`requiresAdminScope: true`).

**Parameters:**

| Parameter      | Type   | Required | Description                                  |
| -------------- | ------ | -------- | -------------------------------------------- |
| `name`         | string | ❌       | Custom backup name (default: auto-timestamp) |
| `workspace_id`   | string | ❌       | Ignored (database-wide backup)               |
| `project_number` | number | ❌       | Ignored (database-wide backup)               |

**Response:**

```json
{
  "success": true,
  "message": "Team database backup created successfully",
  "filename": "team-backup-2026-03-20.db",
  "path": "team-backup-2026-03-20.db",
  "sizeBytes": 524288,
  "scopeNote": "Database-wide team backup"
}
```

#### team_list_backups

List all available team database backup files.

**Parameters:** Optional `project_number` (positive integer) and `workspace_id` (`string`, max 255). Enforces strict schema (`TeamListBackupsSchema`).

**Response:**

```json
{
  "success": true,
  "backups": [
    {
      "filename": "team-backup-2026-03-20.db",
      "path": "team-backup-2026-03-20.db",
      "sizeBytes": 524288,
      "createdAt": "2026-03-20T10:30:00Z"
    }
  ],
  "total": 1,
  "backupsDirectory": "backups-team"
}
```

### Members

Tools for managing team members and Role-Based Access Control (RBAC). Team membership is global and has no `workspace_id` column: passing `workspace_id` is explicitly rejected with `ValidationError` on `team_add_member`, `team_remove_member`, `team_update_member_role`, and `team_get_member`, and `team_list_members` accepts no parameters (`z.object({}).strict()`). Enforces 3 RBAC safety invariants: (1) empty-table bootstrap (when `TEAM_ADMIN` / `--team-admin` is configured and `team_members` is empty, server/CLI startup automatically inserts that author as `admin`; when `team_members` is empty, `team_add_member` permits bootstrapping any caller only if the first added member has `role: "admin"`), (2) admin self-removal block (`team_remove_member` blocks administrators from removing themselves by author match), and (3) last-admin demotion protection (`team_update_member_role` blocks demoting the last remaining `admin`).

#### team_add_member

Add a new member to the team with a specified role. Requires admin privileges.

**Parameters:**

| Parameter      | Type   | Required | Description                                  |
| -------------- | ------ | -------- | -------------------------------------------- |
| `author`       | string | ✅       | The author name to add                       |
| `role`         | string | ✅       | Role: `viewer`, `member`, `admin`            |
| `display_name` | string | ❌       | Optional display name for the team member    |

#### team_remove_member

Remove a member from the team. Requires admin privileges.

**Parameters:**

| Parameter      | Type   | Required | Description                                  |
| -------------- | ------ | -------- | -------------------------------------------- |
| `author`       | string | ✅       | The author name to remove                    |

#### team_update_member_role

Update the role of an existing team member. Requires admin privileges.

**Parameters:**

| Parameter      | Type   | Required | Description                                  |
| -------------- | ------ | -------- | -------------------------------------------- |
| `author`       | string | ✅       | The author name to update                    |
| `role`         | string | ✅       | New role: `viewer`, `member`, `admin`        |

#### team_list_members

List all team members and their roles.

**Parameters:** `None` (`z.object({}).strict()`)

#### team_get_member

Get details about a specific team member by their author name.

**Parameters:**

| Parameter      | Type   | Required | Description                                  |
| -------------- | ------ | -------- | -------------------------------------------- |
| `author`       | string | ✅       | The author name to retrieve                  |



## 📡 Resources

### memory://team/recent

Returns the 10 most recent team entries, enriched with sanitized author information and per-response 128-bit nonce `<untrusted_remote_content_<32-hex>>` prompt-injection delimiters around `content` (with static `<untrusted_remote_content>` fallback outside an MCP request context).

**Response:**

```json
{
  "entries": [
    {
      "id": 15,
      "content": "<untrusted_remote_content_a1b2c3d4e5f60718293a4b5c6d7e8f90>\n...\n</untrusted_remote_content_a1b2c3d4e5f60718293a4b5c6d7e8f90>",
      "entryType": "project_decision",
      "timestamp": "2026-03-05T19:00:00.000Z",
      "tags": ["architecture"],
      "author": "Alice",
      "importanceScore": 0.45
    }
  ],
  "count": 10,
  "source": "team",
  "_meta": {
    "tokenEstimate": 42
  }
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
  "source": "team",
  "_meta": {
    "tokenEstimate": 24
  }
}
```



## 🔍 Cross-Database Search

When `TEAM_DB_PATH` is set and `include_team` is `true` (default), `search_entries` (across `fts`, `semantic`, `hybrid`, and `auto` modes, querying `teamVectorManager` with FTS fallback when team embeddings are unavailable) and `search_by_date_range` merge team hits.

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

### cross_team_search

When `ADDITIONAL_TEAM_DBS` (`--additional-team-dbs`) is configured alongside `TEAM_DB_PATH`, use `cross_team_search` (registered in the `search` tool group and exposed in Code Mode as `mj.search.crossTeamSearch`; requires `query` of `1–250` characters, and requires `project_number` bound to the workspace — failing closed with `ValidationError` when unresolved) to run a federated search across all configured team databases simultaneously:

```javascript
cross_team_search({
  query: "authentication",
  tags: ["security"],
  entry_type: "project_decision",
  start_date: "2026-01-01",
  end_date: "2026-03-31",
  exclude_tags: ["commit-narrative"], // Optional tags to exclude
  team_dbs: ["primary", "Platform"], // Optional subset of configured team DB labels
  sort_by: "importance",             // "timestamp" (default) or "importance"
  include_archived: false,           // Default: false
  fuzzy_match: false,                // Optional (default: false)
  anchor_path: "src/auth/",          // Optional file/dir/symbol/line anchor filter
  exclude_invalidated_anchors: true, // Optional: exclude entries with invalidated anchors
  min_trust_score: 0.7,              // Optional minimum trust_score (0.0-1.0)
  validation_status: "passed",       // Optional: "passed" | "none" | "failed"
  session_id: "session-uuid",        // Optional session UUID filter
  compact: true,                     // Optional compact payload mode
  max_content_chars: 400,            // Optional content truncation cap
  max_content_bytes: 1024,           // Optional code-point-safe UTF-8 byte cap (50-150000)
  include_neighbors: true,           // Optional 1-hop neighbor summaries
  limit: 20,                         // Default: 20, max: 500
  project_number: 1,                 // Required (positive integer, fail-closed if unresolved)
  workspace_id: "memory-journal-mcp"
});
```

Each returned entry includes a `team_db` field (`"primary"` for `TEAM_DB_PATH`, or the configured label from `ADDITIONAL_TEAM_DBS`), along with `count`, `searched_dbs`, `matchStrategy`, `degraded`, optional `suggestions` when results are sparse, and optional `errors` when a configured database could not be queried.

## 📊 Integration Points

Team data is surfaced in several existing resources:

| Resource            | Team Integration                                                         |
| ------------------- | ------------------------------------------------------------------------ |
| `memory://briefing` | Includes `Team: N` count and previews inside the `Journal` row (`team: no (TEAM_DB_PATH unset)` inside `Config` when team briefing is enabled without `TEAM_DB_PATH`), plus a transient one-line `Vector Maintenance` alert while the team index has `formatVersionStale && itemCount > 0 && !rebuildInProgress` (gated by Team RBAC + tool filter, disappearing once upgraded) |
| `memory://health`   | Includes `teamDatabase` block with `{ configured: true, database: { path, sizeBytes, entryCount, deletedEntryCount, relationshipCount, tagCount }, backups: { directory, count, lastBackup }, vectorIndex: { available, itemCount, modelName, isReady, formatVersionStale, rebuildInProgress, rebuildProgress? } \| null }` (redacted to `{ configured: true }` when the caller lacks team health detail visibility, or `{ configured: false }` when `TEAM_DB_PATH` is unset) |

## 🎨 Use Cases

### Architecture Decisions

```javascript
team_create_entry({
  content:
    "Decision: Using microservices for the payment system. Rationale: Better scalability, independent deployment.",
  entry_type: "project_decision",
  tags: ["architecture", "microservices", "payments"],
  significance_type: "breakthrough",
  project_number: 2,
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
  project_number: 2,
  pr_number: 85,
});
```

### Session Handoffs

```javascript
// Triggered seamlessly via the `/team-session-summary` prompt
team_create_entry({
  content:
    "## Accomplished\n- Integrated payment gateway\n\n## Unfinished / Blocked\n- Add tests for webhook retries\n\n## Context for Next Session\n- Verify Stripe dashboard events\n\n## Commits\n- `a1b2c3d`",
  entry_type: "retrospective",
  tags: ["session-summary", "payments"],
  significance_type: "milestone",
  project_number: 2,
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

**Cause:** `resolveAuthenticatedAuthor()` / `getCallerIdentity()` could not find an authenticated OAuth identity claim (`sub`, `subject`, verified `email`, or `client_id`) or (when unauthenticated) `TEAM_AUTHOR`.

**Solution:**

```bash
# Option 1: Set TEAM_AUTHOR env var (recommended)
export TEAM_AUTHOR="Your Name"

# Option 2: Authenticate with OAuth (sub / subject / verified email [email_verified: true] / client_id)
```

## 📚 Related Documentation

- [Tools](Tools) — Complete MCP tools reference
- [Resources](Resources) — All MCP resources
- [Configuration](Configuration) — Environment variables and setup
- [Architecture](Architecture) — System architecture details
- [Home](Home) — Documentation overview

---

**Questions?** See [Troubleshooting](#-troubleshooting) or open an issue on [GitHub](https://github.com/neverinfamous/memory-journal-mcp/issues).
