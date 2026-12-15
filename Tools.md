# Tool Reference

Memory Journal MCP organizes its comprehensive toolset into modular functional groups across project memory, semantic vector search, GitHub workflows, and multi-agent team collaboration.

> [!IMPORTANT]
> **Value Proposition:** Equip AI agents with a comprehensive, specialized toolkit to seamlessly execute workflows, orchestrate collaborative team contexts, and navigate complex knowledge graphs with precision.

Explore the definitive reference for the Memory Journal toolkit. Systematically organized into distinct domains—from high-speed CRUD operations to ML-powered semantic search and multi-agent team synchronization—every tool is strictly validated and designed for maximal agent autonomy.

> **Tool shortcuts** (`starter`, `essential`, `readonly`, `full`, `codemode`) provide curated subsets for common use cases.
>
> Use [Tool Filtering](#-tool-filtering) to select the groups you need. See [Code Mode](#-recommended-code-mode-maximum-token-savings) for the `mj.*` API that exposes every tool below through sandboxed JavaScript.
>
> **Validation Note:** All `115` tools across `11` groups (`114` tools with structured `outputSchema` plus dynamic-return `mj_execute_code`) strictly enforce standard **Zod validation** for safe parsing using a dual-schema validation pattern separating relaxed SDK-facing `inputSchema` definitions from strict handler-internal input validation. FTS config validations, limit coercion, opaque cursor pagination, and optimistic concurrency controls are used globally. All tools also accept an optional `use_test_db` boolean parameter for isolated test database routing. All tool handlers catch errors and return structured `{ success: false, error, code, category, suggestion, recoverable }` payloads via `formatHandlerError()`—never throwing raw MCP protocol exceptions.

---

## codemode

Sandboxed JavaScript execution that exposes all tool groups through the `mj.*` API.

| Tool              | Description                                                                                                                                                                                                                                                                                                                                                                                                                       |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `mj_execute_code` | Execute JavaScript in a sandboxed environment with access to all journal tools via the `mj.*` API, plus global functions like `sleep()` and `setTimeout()`. Enables multi-step workflows in a single call, so the client does not resend every tool schema. API groups: `mj.core.*`, `mj.search.*`, `mj.analytics.*`, `mj.relationships.*`, `mj.io.*` (top-level method alias: `mj.exportEntries()` -> `mj.io.exportEntries()`, legacy group alias `mj.export.*`), `mj.admin.*`, `mj.github.*`, `mj.git.*`, `mj.backup.*`, `mj.team.*`. Use `mj.help()` for method listing. Returns the last expression value. Key parameters: `code` (aliases: `script`, `source`, `js`, `javascript`, etc.), `query` (search-query shorthand), `context`, `readonly`, `dry_run`, `auto_version`, `timeout`, `max_result_size`, `workspace_id`, `project_number`, `repo`, and `session_id`. Includes built-in alias fallbacks for common tool (e.g. new batch tools) and parameter hallucinations. Aliases: `query` (search, q), `output_dir` (`path`, `filepath`, `target_dir`, `dir` on `export_markdown`), `source_dir` (`path`, `filepath`, `target_dir`, `dir` on `import_markdown` and `import_external`), `keep_count` (keep), `target_user` (user, assignee), `workspace_id` (`workspace`, `workspaceId`, `repo`, `repository`, `repo_name`; note that `team`, `shareWithTeam`, and `share_team` map to `share_with_team` across both Code Mode and direct MCP entry-creation calls, numeric `project` maps to `project_number`, and registered project-name `project` strings resolve `workspace_id` and `project_number`). |

---

## core

Entry lifecycle — create, retrieve, tags, and test.

| Tool                   | Description                                                                        |
| ---------------------- | ---------------------------------------------------------------------------------- |
| `create_entry`         | Create a new journal entry with context and tags (supports `workspace_id`, `trust_score`, `impact_score`, `session_id`, `validation_status`, `anchors`, `relationships`, `auto_link: true` for deterministic same-session/shared-anchor linking, `suggested_links` when `relationships` is omitted, and `share_with_team`). |
| `get_entry_by_id`      | Get a specific journal entry by ID with full details, relationships, and persisted `anchors` (`source: "team"` queries Team DB; supports `compact` / `max_content_chars`). |
| `get_recent_entries`   | Get recent journal entries. Supports `sort_by` (timestamp or importance), `workspace_id`, `exclude_tags`, `compact`/`max_content_chars`/`max_content_bytes`, and cursor pagination. |
| `get_entry_history`    | Get the revision history of a specific journal entry (capped at 10 revisions).     |
| `test_simple`          | Simple test tool that just returns a message. Accepts optional `message` (or `msg`, default `"Hello"`). |
| `test_error_handling`  | Test tool for validating error handler responses.                                  |
| `trigger_progress`     | Test tool to trigger an MCP progress notification sequence.                        |
| `list_tags`            | List all available tags (optional `limit` 1–5000, `workspace_id`, `project_number`). |
| `mark_anchors_stale`   | Update the status of multiple code anchors (`updates: [{ id, status }]` where status is `pending`, `valid`, `stale`, `invalidated`, or `unresolvable`; setting `status: "valid"` stamps `entry_anchors.reviewed_at` as the baseline for future staleness checks, and actual `status: "invalidated"` transitions return up to 10 active 1-hop `impacted_entries: [{ entry_id, relationship_type, source_entry_id }]`). |

> [!NOTE]
> **Agent-Healing Alias Tools (`core`):** The `core` group also includes built-in agent-healing alias tools (`read_resource`, `mj_read_resource`, `memory_read_resource`, `load-briefing`, and `mj_session_summary`) alongside dynamic dummy-healing alias interceptors that seamlessly intercept and fulfill common agent tool-vs-resource/prompt hallucinations.

---

## search

Full-text, date-range, and semantic/vector search.

| Tool                     | Description                                                                                                                                                                                              |
| ------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `search_entries`         | Search journal entries. Use `mode` (`auto`, `fts`, `semantic`, `hybrid`) to control strategy. Cascades `fts` → `trigram` → `fts_relaxed` → `like` (`matchStrategy`). Supports `workspace_id`, structural filters (`anchor_path`, `exclude_invalidated_anchors`, `min_trust_score`, `validation_status`, `session_id`), `compact`/`max_content_chars`/`max_content_bytes`, `include_neighbors`, `sort_by`, cursor pagination, `include_facets`, universal `include_highlights`, hybrid weights, `fuzzy_match`, and `auto_correct`. |
| `search_by_date_range`   | Search journal entries within a date range with optional filters including `workspace_id`, `sort_by` (timestamp or importance), `compact`/`max_content_chars`/`max_content_bytes`, and cursor pagination.                                                                                                |
| `semantic_search`        | Perform semantic/vector search on journal entries using chunk-pooled, anchor-enriched AI embeddings. Optional `workspace_id` filter supported. |
| `get_vector_index_stats` | Get statistics about the semantic search vector index (`available`, `itemCount`, `modelName`, `dimensions`, `isReady`, `formatVersionStale`, `rebuildInProgress`, `rebuildProgress`). |
| `list_deleted_entries`   | List recently soft-deleted entries that can be restored.                                                                                                                                                 |
| `cross_team_search`      | Search across multiple configured team databases simultaneously (supports structural filters, `compact`, `max_content_chars`, `max_content_bytes`, `include_neighbors`, `matchStrategy`). Returns results with `team_db` labels. Read-only and degrades gracefully. |

---

## analytics

Statistics, cross-project insights, and analytics.

| Tool                         | Description                                                                 |
| ---------------------------- | --------------------------------------------------------------------------- |
| `get_statistics`             | Get journal statistics and analytics (`group_by`: `'day' \| 'week' \| 'month'`; `entriesByType` is always included; `project_breakdown: true` auto-spans `workspace_id: '*'`). |
| `get_cross_project_insights` | Analyze patterns across all GitHub Projects tracked in journal entries.     |

---

## relationships

Link/unlink entries and visualize knowledge graphs (`3` tools).

| Tool                      | Description                                                      |
| ------------------------- | ---------------------------------------------------------------- |
| `link_entries`            | Create an idempotent typed relationship between two journal entries (`write` scope; rejects `workspace_id: '*'`). |
| `unlink_entries`          | Remove a specific typed relationship (or all directed edges when `relationship_type` is omitted) between two journal entries (`write` scope; idempotent `deleted: false, deleted_count: 0`, excluded under `readonly` / `-write`, rejects `workspace_id: '*'`). |
| `visualize_relationships` | Generate a Mermaid/edges visualization of entry relationships (`include_content: false` default, `format`, `source: "team"`). |

---

## io

Export and import journal data in multiple formats, including Markdown roundtripping.

| Tool              | Description                                                                |
| ----------------- | -------------------------------------------------------------------------- |
| `export_entries`  | Export journal entries to JSON or Markdown format. Accepts optional `limit`, `project_number`, and `workspace_id`. |
| `export_markdown` | Export the entire journal to a structured directory of Markdown files. Accepts optional `limit`, `project_number`, and `workspace_id`. |
| `import_markdown` | Import a structured directory of Markdown files into the journal database. Accepts optional `limit`, `project_number`, and `workspace_id`. |
| `import_external` | Import knowledge management exports (Notion, Obsidian, Logseq) into the journal. Normalizes wikilinks, YAML frontmatter, and block hierarchies. Accepts optional `limit`, `project_number`, and `workspace_id`. |

---

## admin

Entry mutations, vector index management, tag maintenance, pruning, and audit log search.

| Tool                   | Description                                                                                                                                                            |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `update_configuration` | Dynamically update the running server configuration (`tool_filter`, briefing depth/toggles, and default workspace/project) without restarting. |
| `update_entry`         | Update an existing journal entry (content, type, tags, anchors, optional `auto_index` default `true` — pass `false` to skip vector re-indexing on tag/metadata-only edits, and project/GitHub/CI/quality metadata fields including trust, impact, significance, project, issue, PR, and workflow). Pass `expected_version` for optimistic locking. Pass `null` to clear a field. Supports `workspace_id` for scoping and `target_workspace_id` to migrate an entry to another workspace. |
| `delete_entry`         | Delete a journal entry (soft delete by default, or hard delete via `permanent: true`). Supports `workspace_id` for scoping and `expected_version` for optimistic locking.                                                                                                                   |
| `restore_entry`        | Restore a soft-deleted journal entry. Supports `workspace_id` for scoping.                                                                                                                                  |
| `merge_tags`           | Merge one tag into another to consolidate similar tags (e.g., merge "phase-2" into "phase2"). The source tag is deleted after merge.                                   |
| `rebuild_vector_index` | Rebuild the semantic search vector index from all existing entries. Accepts optional `workspace_id`, `project_number`, and `background: true` (starts single-flight async host rebuild immediately to avoid Code Mode's 30s timeout; fails closed on `MAINTENANCE_MODE` and returns `started`, `alreadyRunning`, `totalEntries`, `rebuildInProgress`, `rebuildProgress`). |
| `add_to_vector_index`  | Add a specific entry to the semantic search vector index. Accepts optional `project_number` for agent compatibility.                                                                                                              |
| `batch_create_entries` | Create multiple journal entries at once (Max 50). Takes `{ entries: [...] }` where each item requires `content` (plus top-level or per-item `project_number`, auto-resolved from a registered `workspace_id` or `DEFAULT_PROJECT_NUMBER` when configured). When agent healing is enabled (default), bare arrays (and `{ items: [...] }`) are automatically wrapped on both direct MCP calls and Code Mode (fails only with `--no-agent-healing` / `MCP_AGENT_HEALING=false` or if an MCP client rejects non-object arguments before sending). Agent directives recommend populating `impact_score`, `trust_score`, `validation_status`, and `relationships: [{ targetId, relationType }]` per entry. |
| `batch_update_entries` | Update multiple existing journal entries in a single transaction. Takes `{ updates: [...] }` (max 50). Supports per-item `anchors` replacement with vector re-indexing and optional per-item `auto_index` override (default `true`; pass `false` to skip vector re-indexing on tag/metadata-only edits). Pass `expected_version` per item. `project_number` is optional. When agent healing is enabled (default), bare arrays are automatically wrapped on both direct MCP calls and Code Mode (fails only with `--no-agent-healing` / `MCP_AGENT_HEALING=false` or if an MCP client rejects non-object arguments before sending). |
| `batch_delete_entries` | Delete multiple existing journal entries in a single transaction. Takes `{ entry_ids: number[] }` (max 50). When agent healing is enabled (default), bare arrays are automatically wrapped on both direct MCP calls and Code Mode (fails only with `--no-agent-healing` / `MCP_AGENT_HEALING=false` or if an MCP client rejects non-object arguments before sending). Supports `workspace_id` for scoping. |
| `run_auto_prune`       | Manually trigger the auto-pruning garbage collection process across `target` (`'personal' \| 'team' \| 'both'`). Supports `dry_run` mode to preview deletions without applying them; concurrent live calls on the same adapter return fail-fast `CONFLICT` (`alreadyInProgress: true`; `dry_run: true` skips the guard). |
| `optimize_database`    | Run physical SQLite integrity/foreign-key checks, prune dead zero-usage tags, clean stale vectors, compact FTS5 indexes, refresh query planner stats, checkpoint WAL, and conditionally `VACUUM` with automatic post-`VACUUM` WAL truncation (`target`: `'personal' \| 'team' \| 'both'`, `vacuum`: `'auto' \| 'always' \| 'never'`, `freelist_threshold`, `dry_run`). |
| `search_audit_log`     | Search operational telemetry audit logs by tool name, user, date range, status, or category. Returns the most recent matches up to the limit.                          |
| `register_project`     | Register a new project in the global registry (supports optional `audit_profile?: string[]` of `1..32` lowercase slugs matching `/^[a-z][a-z0-9-]{1,63}$/`, default `["doc-audit"]`, and optional `audit_matchers?: Record<string, string[]>`; see [Audit-Driven Trust](Audit-Driven-Trust)). This is required before the agent can switch context to this repository. |
| `update_project`       | Update the details (path, number, name, optional `audit_profile?: string[]` of `1..32` lowercase slugs matching `/^[a-z][a-z0-9-]{1,63}$/`, or optional `audit_matchers?: Record<string, string[]> \| null`, both preserved automatically when omitted; pass `audit_matchers: null` to clear custom matchers) of an existing project in the registry. |
| `delete_project`       | Remove a project from the global registry.                                                                                                                             |
| `get_project`          | Get details of a specific registered project (including optional `audit_profile?: string[]` and `audit_matchers?: Record<string, string[]>`).                                                                            |
| `list_projects`        | List all registered projects (including each project's optional `audit_profile?: string[]` and `audit_matchers?: Record<string, string[]>`).                                                                             |

---

## github

GitHub integration — Issues, PRs, context, Kanban boards, Milestones, Insights, issue lifecycle, and Copilot Reviews.

| Tool                             | Description                                                                                                                               |
| -------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `get_github_issues`              | List issues from a GitHub repository. Leave `owner`/`repo` empty to auto-detect from the current git repository.                          |
| `get_github_prs`                 | List pull requests from a GitHub repository. Leave `owner`/`repo` empty to auto-detect from the current git repository.                   |
| `get_github_issue`               | Get detailed information about a specific GitHub issue. Leave `owner`/`repo` empty to auto-detect from the current git repository.        |
| `get_github_pr`                  | Get detailed information about a specific GitHub pull request. Leave `owner`/`repo` empty to auto-detect from the current git repository. |
| `get_github_context`             | Get current repository context including branch, open issues, and open PRs. Only counts OPEN items (closed items excluded).               |
| `get_kanban_board`               | View a GitHub Project v2 as a Kanban board with items grouped by Status column. Returns all columns with their items.                     |
| `move_kanban_item`               | Move a Kanban item to a different status column. Requires the project board to have a Status field.                                       |
| `add_kanban_item`                | Attach an existing GitHub issue to a GitHub Project v2 Kanban board as an item.                                                           |
| `delete_kanban_item`             | Remove an item from a GitHub Project v2 Kanban board without deleting the underlying issue.                                               |
| `create_github_project`          | Create a new GitHub Project v2 (Kanban board) under a user or organization, optionally copying a template project (`template_project_number`) and linking to a repository. |
| `create_github_issue_with_entry` | Create a GitHub issue AND automatically create a linked journal entry documenting the issue creation.                                     |
| `close_github_issue_with_entry`  | Close a GitHub issue AND create a journal entry documenting the resolution.                                                               |
| `get_github_milestones`          | List GitHub milestones for the repository with completion percentages and due dates.                                                      |
| `get_github_milestone`           | Get detailed information about a specific GitHub milestone including progress and linked issue counts.                                    |
| `create_github_milestone`        | Create a new GitHub milestone for tracking progress toward a project goal.                                                                |
| `update_github_milestone`        | Update a GitHub milestone (title, description, due date, or state). Use state "closed" to close a completed milestone.                    |
| `delete_github_milestone`        | Permanently delete a GitHub milestone. Issues assigned to the milestone will be un-assigned but not deleted.                              |
| `get_repo_insights`              | Get repository insights: stars, forks, traffic (clones/views), referrers, and popular paths. Use "sections" to control token usage.       |
| `get_copilot_reviews`            | Get Copilot's code review findings for a pull request. Returns review state and file-level comments with paths and line numbers.          |

---

## git

Git integration — Commit history, search, release tracking, anchor staleness, and [Audit-Driven Trust](Audit-Driven-Trust) (`9` tools).

| Tool                      | Description                                                                 |
| ------------------------- | --------------------------------------------------------------------------- |
| `get_commit_history`      | Get recent commit history with file changes and stats (or pass `uncommitted: true` for working-tree status/diffstat). |
| `search_commits`          | Search commit messages for specific patterns (`git log --grep`).            |
| `get_release_info`        | Get information about the latest release and changes since then.            |
| `get_unreleased_commits`  | List all commits since the last tagged release.                             |
| `analyze_commit_patterns` | Analyze commit history to find frequently modified files and authors.       |
| `record_audit_run`        | Record a verified audit execution (`audit_runs`) for an explicit registered `(workspace_id, project_number)` pair (`write` scope; blocked in `readonly`/`-write`), enforcing monotonic outcome/finding rules, SHA verification, repo-relative POSIX `scope_paths`, optional `model` provenance (`"<model>"` or `"<model> (<effort>)"`), and active same-workspace `entry_id` ownership (returning an actionable same-workspace suggestion on mismatch) inside an `.immediate()` transaction. |
| `get_audit_trust`         | Compute workspace or file-scoped (`paths`) audit-driven trust (`0.00–1.00`: `0.25` baseline + `0.55` Big Four `code-quality`/`comments`/`performance`/`security` + `0.20` `audit_profile`; open Critical forces `0.00`) with `501`-commit SHA-ancestry decay, backwards rename tracking, `git ls-tree` brand-new file guards, domain-path decay isolation (including per-project `audit_matchers`), per-kind `by_audit_kind.*.latest_model` provenance, and `mode: "db_only"` fallback. |
| `list_audit_runs`         | List recorded audit runs for a workspace (or `workspace_id: '*'` across all workspaces) with optional `project_number`, `audit_kind`, `tier` (`'core' \| 'supplementary' \| 'domain'`), `outcome`, `model`, `limit` (`1`–`500`, default `50`), and `offset` filtering. |
| `check_entry_staleness`   | Check if journal entries might be stale based on git commits since `max(entry timestamp, reviewed_at)` (`500`-commit fail-closed `%cI` scan, ignoring `docs`, `style`, and `chore(docs\|badges)` commits and reverting `stale` anchors back to `valid` when no semantic commits remain). Accepts optional `entry_id` (`entryId`), `workspace_id` (heals matching/unset `repo` names, paths, and `owner/repo` slugs), `project_number`, `limit` (`1`–`50`, default `20` single-workspace / `8` multi-workspace, capped `20` on wildcard `'*'`), `include_invalidated` (default `false`), `include_downstream_impact` (`includeDownstreamImpact`, default `false`, returning up to 10 active 1-hop `impacted_entries`), and explicit `session_id` (not auto-inherited from top-level `mj_execute_code`). |

---

## backup

Database backup, restore, and retention management.

| Tool              | Description                                                                                                                              |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `backup_journal`  | Create a timestamped backup of the journal database. Backups are stored in the `backups/` directory.                                     |
| `list_backups`    | List all available backup files with their sizes and creation dates.                                                                     |
| `restore_backup`  | Restore the journal database from a backup file. WARNING: This replaces all current data. An automatic backup is created before restore. |
| `cleanup_backups` | Delete old backup files, keeping only the most recent N backups. Use `list_backups` to preview before cleanup.                           |

---

## team

Team collaboration with a separate shared database. Requires `TEAM_DB_PATH`.

### Core

| Tool                   | Description                                                                                     |
| ---------------------- | ----------------------------------------------------------------------------------------------- |
| `team_create_entry`    | Create an entry in the team database for sharing with collaborators (supports `workspace_id`, `author`, `anchors`, `auto_link`, `significance_type`, `auto_context`, `relationships`, `trust_score`, `impact_score`, `session_id`, `validation_status`, and GitHub/CI linkage fields). |
| `team_get_entry_by_id` | Get a specific team entry by ID with full details including persisted code/file `anchors`, relationships, importance score, and optional `session_id` (silent team fallback parity). |
| `team_get_recent`      | Get recent entries from the team database. Supports `sort_by` (`timestamp`, `importance`, or `blended`), `exclude_tags`, and cursor pagination.        |
| `team_list_tags`       | List all tags used in the team database with usage counts (optional `limit` 1–5000, `workspace_id`, `project_number`). |

### Search

| Tool                        | Description                                                                                            |
| --------------------------- | ------------------------------------------------------------------------------------------------------ |
| `team_search`               | Search team entries using FTS5 + trigram/relaxed cascade (`matchStrategy`) or structural filters (`anchor_path`, `exclude_invalidated_anchors`, `min_trust_score`, `validation_status`, `session_id`, `compact`, `max_content_chars`, `max_content_bytes`, `include_neighbors`). Requires `project_number` (auto-resolved from a registered `workspace_id` or `DEFAULT_PROJECT_NUMBER`; passing explicit `workspace_id: 'default'` or `'*'` disables `DEFAULT_PROJECT_NUMBER` inheritance and requires an explicit `project_number`). Supports `sort_by` (`timestamp`, `importance`, or `blended`), cursor pagination, `include_archived`, `fuzzy_match`, and `auto_correct`. |
| `team_search_by_date_range` | Search team entries within a date range with optional filters, `sort_by` (`timestamp`, `importance`, or `blended`), and cursor pagination. Requires `project_number` (auto-resolved from a registered `workspace_id` or `DEFAULT_PROJECT_NUMBER`; passing explicit `workspace_id: 'default'` or `'*'` disables `DEFAULT_PROJECT_NUMBER` inheritance and requires an explicit `project_number`). |
| `team_list_deleted_entries` | List recently soft-deleted team entries that can be restored. Requires `TEAM_DB_PATH` and a resolved `project_number` (`workspace_id: '*'` is rejected fail-closed). |

### Admin

| Tool                | Description                                                                                                                                               |
| ------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `team_update_entry` | Update a team entry (content, type, tags, anchors, optional `auto_index` default `true` — pass `false` to skip vector re-indexing on tag/metadata-only edits, and project/GitHub/CI/quality metadata fields including trust, impact, significance, project, issue, PR, and workflow). Pass `expected_version` for optimistic locking. Pass `null` to clear a field. Requires entry author or admin role. |
| `team_delete_entry` | Soft-delete a team entry (marks as deleted, preservable). Requires `project_number` (auto-resolved from a registered `workspace_id`, `DEFAULT_PROJECT_NUMBER`, or the existing entry's `project_number`, unless `workspace_id: 'default'` is passed). Pass `expected_version` for optimistic locking. Requires entry author or admin role.                                                                                                 |
| `team_restore_entry`| Restore a soft-deleted team entry. Requires `project_number` (auto-resolved from a registered `workspace_id`, `DEFAULT_PROJECT_NUMBER`, or the existing entry's `project_number`, unless `workspace_id: 'default'` is passed) and TEAM_DB_PATH.                                                                                                 |
| `team_merge_tags`   | Merge a source tag into a target tag in the team database. Admins only.                                                                                                |
| `team_batch_create_entries` | Create multiple team journal entries at once (Max 50). Takes `{ entries: [...] }` where each item requires `content` (plus top-level or per-item `project_number`, auto-resolved from a registered `workspace_id` when configured). When agent healing is enabled (default), bare arrays (and `{ items: [...] }`) are automatically wrapped on both direct MCP calls and Code Mode (fails only with `--no-agent-healing` / `MCP_AGENT_HEALING=false` or if an MCP client rejects non-object arguments before sending). Agent directives recommend populating `impact_score`, `trust_score`, `validation_status`, and `relationships: [{ targetId, relationType }]` per entry. |
| `team_batch_update_entries` | Update multiple existing team journal entries in a single transaction (Max 50; supports `content`, `entry_type`, `tags`, `anchors`, optional per-item `auto_index` override default `true`, and project/GitHub/CI/quality metadata). Requires `project_number` (auto-resolved from a registered `workspace_id`, `DEFAULT_PROJECT_NUMBER`, or the existing entry's `project_number`, unless `workspace_id: 'default'` is passed). Pass `expected_version` per entry for optimistic locking. Non-admins can only update their own entries. |
| `team_batch_delete_entries` | Delete multiple existing team journal entries in a single transaction (Max 50). Requires `project_number` (auto-resolved from a registered `workspace_id` or `DEFAULT_PROJECT_NUMBER`, unless `workspace_id: 'default'` is passed). Non-admins can only soft-delete their own entries (`permanent: true` requires admin). |

### Analytics

| Tool                              | Description                                                                                                 |
| --------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `team_get_statistics`             | Get statistics for the team database including entry counts, types, period/activity breakdowns, and contributor breakdown.    |
| `team_get_cross_project_insights` | Analyze patterns across all GitHub Projects tracked in team entries. Requires TEAM_DB_PATH.                 |
| `team_get_collaboration_matrix`   | Generate a structural matrix mapping author activity and cross-collaboration impact. Requires TEAM_DB_PATH. |

### Relationships

| Tool                           | Description                                                            |
| ------------------------------ | ---------------------------------------------------------------------- |
| `team_link_entries`            | Create an idempotent typed relationship between two team entries (`team` scope; rejects `workspace_id: '*'`). |
| `team_unlink_entries`          | Remove a specific typed relationship (or all directed edges when `relationship_type` is omitted) between two team entries (`team` scope; directed-edge author RBAC on `from_entry_id`, idempotent `0`-match return, excluded under `readonly` / `-write`). |
| `team_visualize_relationships` | Generate a Mermaid (`graph LR` with typed arrows) and/or edges diagram of team entry relationships (`relationship_type`, `include_content`, `format`, default `limit: 20` on `entry_id`). |

### IO

| Tool                   | Description                                                                                     |
| ---------------------- | ----------------------------------------------------------------------------------------------- |
| `team_export_entries`  | Export team entries in JSON or Markdown format with optional date range, type, and tag filters. |
| `team_export_markdown` | Export team journal to a structured directory of Markdown files. Requires `project_number` (auto-resolved from a registered `workspace_id`, matching `output_dir`, or `DEFAULT_PROJECT_NUMBER`, unless `workspace_id: 'default'` is passed). Admins only. |
| `team_import_markdown` | Import team entries from a structured directory of Markdown files. Requires `project_number` (auto-resolved from a registered `workspace_id`, matching `source_dir`, or `DEFAULT_PROJECT_NUMBER`, unless `workspace_id: 'default'` is passed). |
| `team_import_external` | Import knowledge management exports (Notion, Obsidian, Logseq) into the team journal. Requires `project_number` (auto-resolved from a registered `workspace_id`, matching `source_dir`, or `DEFAULT_PROJECT_NUMBER`, unless `workspace_id: 'default'` is passed). |

### Backup

| Tool                | Description                                            |
| ------------------- | ------------------------------------------------------ |
| `team_backup`       | Create a timestamped backup of the team database. Admins only.      |
| `team_list_backups` | List all available backup files for the team database. |

### Vector

| Tool                          | Description                                                                                               |
| ----------------------------- | --------------------------------------------------------------------------------------------------------- |
| `team_semantic_search`        | Perform semantic/vector search on team entries using AI embeddings (requires `TEAM_DB_PATH` and `project_number`, auto-resolved from a registered `workspace_id` or `DEFAULT_PROJECT_NUMBER`; passing explicit `workspace_id: 'default'` or `'*'` disables `DEFAULT_PROJECT_NUMBER` inheritance and requires an explicit `project_number`). |
| `team_get_vector_index_stats` | Get statistics about the team vector search index (`available`, `itemCount`, `modelName`, `dimensions`, `isReady`, `formatVersionStale`, `rebuildInProgress`, `rebuildProgress`). Requires TEAM_DB_PATH. |
| `team_rebuild_vector_index`   | Rebuild the team semantic search vector index from all existing team entries (supports single-flight `background: true` for non-blocking host upgrades; fails closed on `MAINTENANCE_MODE` and returns `started`, `alreadyRunning`, `totalEntries`, `rebuildInProgress`, `rebuildProgress`). Requires TEAM_DB_PATH. Admins only. |
| `team_add_to_vector_index`    | Add a specific team entry to the semantic search vector index. Requires TEAM_DB_PATH.                     |

### Members

| Tool                        | Description                                                                                                                                               |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `team_add_member`           | Add a new member to the team with a specified role (viewer, member, admin). Admins only.                                                                  |
| `team_remove_member`        | Remove a member from the team. Admins only.                                                                                                               |
| `team_update_member_role`   | Update the role of an existing team member. Admins only.                                                                                                  |
| `team_list_members`         | List all team members and their roles.                                                                                                                    |
| `team_get_member`           | Get details about a specific team member by their author name.                                                                                            |

### Aliases

| Tool                       | Description                                                                                                                                               |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `team_add_author_alias`    | Map an alternate author name (alias) to a canonical author identity in the team database. Admins only.                                                    |
| `team_remove_author_alias` | Remove an existing author alias mapping. Admins only.                                                                                                     |
| `team_list_author_aliases` | List all author aliases and their canonical mappings. Admins only.                                                                                                     |
| `team_resolve_author`      | Resolve a given author name to its canonical identity based on existing aliases. Returns the original name if no alias exists. Admins only.                            |
| `team_consolidate_authors` | Retroactively update existing team entries and relationships to use the canonical author name for a given alias or canonical target. Admins only.         |

---

## ⚙️ Tool Filtering

Control which tools are exposed via `MEMORY_JOURNAL_MCP_TOOL_FILTER` (CLI: `--tool-filter`, or `"toolFilter"` in `memory-journal.config.{yaml,yml,json}`):

| Filter               | Use Case                 |
| -------------------- | ------------------------ |
| `full`               | All tools (default)      |
| `codemode`           | Code Mode only (`mj_execute_code` + `update_configuration`) — minimal tool context |
| `starter`            | Core + search + codemode |
| `essential`          | Minimal footprint        |
| `readonly`           | Expose `core`, `search`, `analytics`, `relationships`, `io`, `git`, and `codemode`, then drop tools whose `readOnlyHint` is not `true` from registration, `tools/list`, and `tools/call`. `update_configuration` and `mj_execute_code` stay registered. Code Mode also limits `mj.*` dispatch to `readOnlyHint: true`. |
| `-github`            | Exclude a group          |
| `-github,-analytics` | Exclude multiple groups  |
| `-write`             | Disable all mutating tools and activate the same read-only visibility gate as `readonly` (`+write` or `write` restores mutating tools and clears the gate) |

**Filter Syntax:** `shortcut` or `group` or `tool_name` (whitelist mode) · `-group` (disable group) · `-tool` (disable tool) · `+tool` (re-enable after group disable) · `-write` / `+write` (disable/re-enable the mutating-tools meta-set; `-write` activates the read-only gate)

**Custom Selection:** List individual tool names to create your own whitelist: `--tool-filter "create_entry,search_entries,semantic_search"`

**Groups:** `core`, `search`, `analytics`, `relationships`, `io` (legacy alias: `export`), `admin`, `github`, `git`, `backup`, `team`, `codemode`

---

## 🌟 Recommended: Code Mode (Maximum Token Savings)

Code Mode (`mj_execute_code`) dramatically reduces token usage (70–90%) and is included by default in all presets.

Code executes in a hardened **`worker_threads` + `vm.createContext` sandbox** (managed by a pre-warmed worker pool) with:

- **V8 engine restrictions & frozen prototypes** — `codeGeneration: { strings: false, wasm: false }`, `Proxy: undefined`, and `Object.freeze()` on all built-in prototypes and `mj.*` API namespaces
- **Static code validation** — blocked patterns include `require()`, `import()`, `process`, `eval()`, `Reflect.*`, `Symbol.*`, `new Proxy()`, `__proto__`, `constructor.constructor`, and filesystem/network access (50KB max code size)
- **RPC allowlist** — host-side validation restricts workers to authorized `mj.*` methods
- **Rate limiting & hard timeouts** — 60 executions per minute per client and configurable execution timeout (default 30s)
- **Egress boundary with auto-compaction** — result payloads are capped at 100KB by default (configurable via `CODE_MODE_MAX_RESULT_SIZE` or `--codemode-max-result-size`) with automatic collection compaction (`compactOversizedResult`)
- **Full API access & autonomous healing** — all tool groups available via `mj.*` with built-in tool, parameter, and syntax recovery
