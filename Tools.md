# Tools Reference

Complete guide to all 99 MCP tools available in Memory Journal.

These tools enable you to build and query a persistent knowledge graph of your project work, providing AI with context continuity across fragmented threads.

> [!TIP]
> **Code Mode** (`mj_execute_code`) provides access to all 99 tools through a single sandboxed JavaScript execution, reducing token usage by up to 90%. See **[Code Mode](Code-Mode)** for details.

> **🧠 Dynamic Context Management:** The server includes built-in behavioral guidance that teaches AI agents when to query your project history and when to create entries. AI agents automatically receive guidance on using these tools effectively during MCP initialization.

---

## Core CRUD Tools

### `create_entry`

Create a new project context entry with automatic Git/GitHub state capture.

**Primary Use:** Document technical decisions, implementations, and project progress so future AI threads have complete context.

**Parameters:**

- `content` (required, string): Entry content (max 50KB)
- `project_number` (optional, integer): Associate with a GitHub Project number
- `project_owner` (optional, string): GitHub project owner
- `entry_type` (optional, string): Type of entry (default: `personal_reflection`)
- `is_personal` (optional, boolean): Personal vs project entry (default: `true`)
- `tags` (optional, array): List of tag names
- `significance_type` (optional, string): Mark as significant
- `auto_context` (optional, boolean): Capture Git context (deprecated, ignored)
- `share_with_team` (optional, boolean): Share entry to team database

- `issue_number` (optional, integer): Link to GitHub Issue number - **v2.0.0**
- `issue_url` (optional, string): GitHub Issue URL - **v2.0.0**
- `pr_number` (optional, integer): Link to Pull Request number - **v2.0.0**
- `pr_url` (optional, string): Pull Request URL - **v2.0.0**
- `pr_status` (optional, string): PR status (draft/open/merged/closed) - **v2.0.0**
- `workflow_run_id` (optional, integer): GitHub Actions workflow run ID - **v2.1.0**
- `workflow_name` (optional, string): Workflow name - **v2.1.0**
- `workflow_status` (optional, string): Workflow status (`queued`, `in_progress`, `completed`) - **v2.1.0**

**Example (Documenting a Technical Decision):**

```javascript
create_entry({
  content:
    "Architecture Decision: Switched to event-driven architecture for order processing. Rationale: Need to decouple services for independent scaling. Considered microservices but overhead too high for current team size. Using RabbitMQ for message queue with 3-retry policy.",
  entry_type: "project_decision",
  is_personal: false,
  tags: ["architecture", "event-driven", "decision", "rabbitmq"],
  significance_type: "decision",
  auto_context: true, // Captures current Git branch, commit, repo state
});
```

**Why this example:** Future AI threads can query this decision, understand why you chose event-driven architecture, what you considered, and the implementation details.

**Output:**

```
✅ Created journal entry #42
Type: technical_achievement
Personal: False
Tags: performance, optimization, ml
```

**GitHub Issues & Pull Requests (v2.0.0):**

Link entries to GitHub Issues and Pull Requests:

```javascript
create_entry({
  content: "Fixed authentication bug - users can now reset passwords via email",
  entry_type: "bug_fix",
  tags: ["auth", "bug-fix", "security"],
  issue_number: 123, // Auto-detected from branch name if not specified
  pr_number: 456, // Auto-detected from current PR if not specified
});
```

**Output with issue/PR linking:**

```
✅ Created journal entry #44
Type: bug_fix
Personal: false
Tags: auth, bug-fix, security
🔗 Linked to Issue #123
🔗 Linked to PR #456
```

**Auto-detection:** If your branch is named `feature/issue-123-auth-fix` or you're on a PR branch, issue and PR numbers are automatically detected and linked!

**GitHub Actions Workflow Runs (v2.1.0):**

Link entries to GitHub Actions workflow runs:

```javascript
create_entry({
  content: "CI pipeline fixed - tests now passing after dependency update",
  entry_type: "bug_fix",
  tags: ["ci", "dependencies", "testing"],
  workflow_run_id: 12345678,
  workflow_name: "CI Tests",
  workflow_status: "completed",
});
```

**Output with workflow linking:**

```
✅ Created journal entry #46
Type: bug_fix
Personal: false
Tags: ci, dependencies, testing
🔗 Linked to Workflow Run #12345678 (CI Tests) [completed]
```

**CI Status in Context:** When you create an entry, the context bundle automatically includes the current CI status (`passing`, `failing`, `pending`, `unknown`) computed from recent workflow runs.

**Entry Types:**

- `personal_reflection` - Personal thoughts and reflections
- `project_decision` - Architectural and team decisions
- `technical_achievement` - Technical wins and breakthroughs
- `bug_fix` - Bug fixes and resolutions
- `feature_implementation` - Feature builds and rollouts
- `code_review` - Code review notes
- `meeting_notes` - Meeting summaries
- `learning` - Learning and research insights
- `research` - Research and exploration
- `planning` - Planning sessions and roadmaps
- `retrospective` - Sprint and project retrospectives
- `standup` - Daily standup notes
- `technical_note` - Technical notes
- `development_note` - Development notes
- `enhancement` - Enhancements and improvements
- `milestone` - Milestones
- `system_integration_test` - System integration testing
- `test_entry` - Test entry
- `plan_draft` - Plan draft
- `adversarial_review` - Adversarial review
- `plan_refinement` - Plan refinement
- `copilot_validation` - Copilot validation
- `other` - Miscellaneous
- `flag` - Team communication flag (Hush Protocol)

**Significance Types:**

- `milestone` - Important project milestone
- `breakthrough` - Significant technical or conceptual breakthrough
- `decision` - Technology or process decision
- `architecture` - Architecture decisions, pattern adoptions, structural changes
- `lesson_learned` - Key insight or lesson
- `blocker_resolved` - Blocker removed
- `release` - Version release
- `security` - Security audit completions, vulnerability remediations

---

### `search_audit_log`

Search the server audit log for write/admin tool invocations. *(Admin group — disabled when `admin` group is filtered out)*

**Parameters:**

- `query` (optional, string): Search terms
- `start_date` (optional, string): Filter by start date (YYYY-MM-DD)
- `end_date` (optional, string): Filter by end date (YYYY-MM-DD)
- `user` (optional, string): Filter by user
- `tool` (optional, string): Filter by tool name
- `operation` (optional, string): Filter by operation type
- `limit` (optional, integer): Max results (default: 50)
- `status` (optional, string): Filter by status (success/error)

**Example:**

```javascript
search_audit_log({
  tool: "create_entry",
  limit: 10
});
```

---

### `update_configuration`

Dynamically update the running server configuration (e.g., briefing depth, token limits) without restarting. *(Admin group — disabled when `admin` group is filtered out)*

**Parameters:**

- `updates` (required, object): A key-value map of configuration changes (e.g. `{"BRIEFING_ENTRY_COUNT": "10"}`)

**Example:**

```javascript
update_configuration({
  updates: {
    "BRIEFING_ENTRY_COUNT": "10",
    "INSTRUCTION_LEVEL": "full"
  }
});
```

**Output:**

```
✅ Configuration updated successfully. 2 values changed.
```

---

### `update_entry`

Update an existing journal entry. *(Admin group — disabled when `admin` group is filtered out)*

**Parameters:**

- `entry_id` (required, integer): ID of entry to update
- `content` (optional, string): New content
- `entry_type` (optional, string): New entry type
- `tags` (optional, array): Replace tags (not additive)
- `is_personal` (optional, boolean): Update personal flag
- `significance_type` (optional, string|null): Update significance marker (pass `null` to clear)
- `project_number` (optional, integer|null): Update linked GitHub Project number
- `project_owner` (optional, string|null): Update GitHub project owner
- `issue_number` (optional, integer|null): Update linked GitHub Issue
- `issue_url` (optional, string|null): Update GitHub Issue URL
- `pr_number` (optional, integer|null): Update linked Pull Request
- `pr_url` (optional, string|null): Update PR URL
- `pr_status` (optional, string|null): Update PR status (draft/open/merged/closed)
- `workflow_run_id` (optional, integer|null): Update GitHub Actions workflow run ID
- `workflow_name` (optional, string|null): Update workflow name
- `workflow_status` (optional, string|null): Update workflow status (queued/in_progress/completed)

> **Null Clearing:** Pass `null` for any metadata field to clear its value in the database. Omitting a field leaves it unchanged.

**Example:**

```javascript
update_entry({
  entry_id: 42,
  content:
    "Updated: Lazy loading improved startup from 14s to 2-3s consistently",
  tags: ["performance", "optimization", "ml", "verified"],
  project_number: 5,
  significance_type: "milestone",
});
```

**Output:**

```
✅ Updated entry #42
Updated fields: content, tags, project_number, significance_type
```

---

### `delete_entry`

Delete a journal entry (soft or permanent). *(Admin group — disabled when `admin` group is filtered out)*

**Parameters:**

- `entry_id` (required, integer): ID of entry to delete
- `permanent` (optional, boolean): Permanent deletion (default: `false`)

**Example:**

```javascript
// Soft delete (recoverable)
delete_entry({
  entry_id: 42,
  permanent: false,
});

// Permanent delete
delete_entry({
  entry_id: 42,
  permanent: true,
});
```

**Output:**

```
✅ Entry #42 soft deleted
```

**Note:** Soft-deleted entries are excluded from searches but remain in the database with a `deleted_at` timestamp.

---

### `restore_entry`

Restore a soft-deleted journal entry. *(Admin group — disabled when `admin` group is filtered out)*

**Parameters:**

- `entry_id` (required, integer): ID of entry to restore

**Example:**

```javascript
restore_entry({ entry_id: 42 });
```

**Output:**

```
✅ Successfully restored entry #42
```

---

### `batch_create_entries`

Bulk create multiple entries in a single transaction (max 50 per batch). Integrates with the vector store via an optional `auto_index` parameter. *(Admin group)*

**Parameters:**
- `entries` (required, array): Array of entry objects to create
- `auto_index` (optional, boolean): Automatically rebuild vector index for these entries (default: `true`)

---

### `team_batch_create_entries`

Bulk create multiple team entries in a single transaction (max 50 per batch). Integrates with the vector store via an optional `auto_index` parameter. *(Team group)*

**Parameters:**
- `entries` (required, array): Array of entry objects to create
- `auto_index` (optional, boolean): Automatically rebuild vector index for these entries (default: `true`)

---

### `batch_update_entries`

Bulk update multiple existing entries in a single transaction (max 50 per batch). *(Admin group)*

**Parameters:**
- `updates` (required, array): Array of update objects (each requires `entry_id`)
- `auto_index` (optional, boolean): Automatically update vector index for modified entries (default: `true`)

---

### `team_batch_update_entries`

Bulk update multiple existing team entries in a single transaction (max 50 per batch). *(Team group)*

**Parameters:**
- `updates` (required, array): Array of update objects (each requires `entry_id`)
- `auto_index` (optional, boolean): Automatically update vector index for modified entries (default: `true`)

---

### `batch_delete_entries`

Bulk delete multiple existing entries in a single transaction (max 50 per batch). *(Admin group)*

**Parameters:**
- `entry_ids` (required, array): Array of entry IDs to delete
- `permanent` (optional, boolean): Permanent deletion (default: `false`)

---

### `team_batch_delete_entries`

Bulk delete multiple existing team entries in a single transaction (max 50 per batch). *(Team group)*

**Parameters:**
- `entry_ids` (required, array): Array of entry IDs to delete
- `permanent` (optional, boolean): Permanent deletion (default: `false`)

---

### `get_entry_by_id`

Retrieve a specific journal entry with full details.

**Parameters:**

- `entry_id` (required, integer): ID of entry to retrieve
- `include_relationships` (optional, boolean): Include related entries (default: `true`)

**Example:**

```javascript
get_entry_by_id({
  entry_id: 42,
  include_relationships: true,
});
```

**Output:**

```
**Entry #42** (technical_achievement)
Timestamp: 2025-10-04 16:45:30
Personal: False

**Content:**
Implemented lazy loading for ML dependencies...

**Tags:** performance, optimization, ml

**Relationships:**
  → implements: Entry #40 (Feature spec...)
  ← clarifies: Entry #43 (Documentation...)
```

**Importance Score (NEW):**

The response includes a computed `importance` score (0.0-1.0):

```json
{
  "entry": { ... },
  "importance": 0.65,
  "relationships": [ ... ]
}
```

| Factor               | Weight | Calculation                   |
| -------------------- | ------ | ----------------------------- |
| Significance Type    | 30%    | 1.0 if `significanceType` set |
| Relationship Count   | 35%    | min(relCount / 5, 1.0)        |
| Causal Relationships | 20%    | min(causalCount / 3, 1.0)     |
| Recency              | 15%    | max(0, 1 - days/90)           |


---

### `get_entry_history`

Get the revision history of a specific journal entry (capped at 10 revisions).

**Parameters:**

- `entry_id` (required, integer): ID of entry to retrieve history for

**Example:**

```javascript
get_entry_history({
  entry_id: 42
});
```

**Output:**

```
Found 3 revisions for Entry #42:

Revision 3 (Current):
Updated: Lazy loading improved startup from 14s to 2-3s consistently
Saved At: 2025-10-04 16:45:30

Revision 2:
Updated: Implemented lazy loading for ML dependencies
Saved At: 2025-10-04 15:20:10

Revision 1:
Initial: Researching lazy loading
Saved At: 2025-10-03 10:15:00
```

---

## Search & Discovery Tools

### `cross_team_search`

Search across the primary team database and all additional team databases configured via `ADDITIONAL_TEAM_DBS`.

**Parameters:**

- `query` (optional, string): Search terms
- `limit` (optional, integer): Max results (default: 10)

**Example:**

```javascript
cross_team_search({
  query: "architecture decision",
  limit: 5
});
```

---

### `search_entries`

Full-text search with FTS5 ranking and result highlighting.

**Parameters:**

- `query` (optional, string): Search terms
- `mode` (optional, string): Search strategy (`auto`, `fts`, `semantic`, `hybrid`)
- `limit` (optional, integer): Max results (default: 10)
- `is_personal` (optional, boolean): Filter by personal vs project
- `project_number` (optional, integer): Filter by GitHub Project number
- `issue_number` (optional, integer): Filter by GitHub Issue - **v2.0.0**
- `pr_number` (optional, integer): Filter by Pull Request - **v2.0.0**
- `pr_status` (optional, string): Filter by PR status (draft/open/merged/closed) - **v2.0.0**
- `workflow_run_id` (optional, integer): Filter by GitHub Actions workflow run - **v2.1.0**
- `tags` (optional, array): Filter by tags
- `entry_type` (optional, string): Filter by entry type
- `start_date` (optional, string): Filter by start date (YYYY-MM-DD)
- `end_date` (optional, string): Filter by end date (YYYY-MM-DD)
- `include_team` (optional, boolean): Include team entries in search results (default: `true`)
- `sort_by` (optional, string): Sort order — `"timestamp"` (default) or `"importance"`. When `"importance"`, entries include a computed `importanceScore` (0.0–1.0)
- `include_facets` (optional, boolean): Include facet distributions (tags, entry types) for the search results (default: `false`)
- `include_highlights` (optional, boolean): Include snippets with matched terms highlighted for FTS5 (default: `false`)
- `fts_weight` (optional, number): Weight multiplier for FTS5 results in hybrid search (default: 1.0)
- `semantic_weight` (optional, number): Weight multiplier for semantic results in hybrid search (default: 1.0)

**Example:**

```javascript
search_entries({
  query: "performance optimization lazy loading",
  limit: 5,
  is_personal: false,
});
```

**Example (Filter by Issue/PR - v2.0.0):**

```javascript
// Find all entries for Issue #123
search_entries({
  issue_number: 123,
  limit: 10,
});

// Find all entries for PR #456
search_entries({
  pr_number: 456,
  limit: 10,
});

// Find entries for merged PRs
search_entries({
  pr_status: "merged",
  limit: 20,
});
```

**Output:**

```
Found 3 entries:

#42 (technical_achievement) - 2025-10-04 16:45:30
Personal: False
Snippet: Implemented **lazy** **loading** for ML dependencies - **performance** improved...

#38 (research) - 2025-10-03 14:20:15
Personal: False
Snippet: Researching **lazy** initialization patterns for **performance** **optimization**...
```

**Output Details:**
The response schema returns `entries` and includes a `next_cursor` if there are more results available.

**Features:**

- SQLite FTS5 full-text search with BM25 ranking
- Automatic query term highlighting
- Rank-ordered results
- Stop word filtering
- Phrase queries and prefix matching (via FTS5)
- Fallback to LIKE for queries with special characters

---

### `search_by_date_range`

Search entries within a specific date range.

**Parameters:**

- `start_date` (required, string): Start date (YYYY-MM-DD)
- `end_date` (required, string): End date (YYYY-MM-DD)
- `limit` (optional, integer): Max results (default: 500)
- `is_personal` (optional, boolean): Filter by personal vs project
- `entry_type` (optional, string): Filter by entry type
- `tags` (optional, array): Filter by tags
- `project_number` (optional, integer): Filter by GitHub Project number
- `issue_number` (optional, integer): Filter by GitHub Issue - **v2.0.0**
- `pr_number` (optional, integer): Filter by Pull Request - **v2.0.0**
- `workflow_run_id` (optional, integer): Filter by GitHub Actions workflow run - **v2.1.0**
- `include_team` (optional, boolean): Include team entries in search results (default: `true`)
- `sort_by` (optional, string): Sort order — `"timestamp"` (default) or `"importance"`. When `"importance"`, entries include a computed `importanceScore` (0.0–1.0)
- `cursor` (optional, string): Cursor for pagination.

**Example:**

```javascript
search_by_date_range({
  start_date: "2025-10-01",
  end_date: "2025-10-31",
  tags: ["performance", "optimization"],
  is_personal: false,
});
```

**Output:**

```
📅 Found 5 entries between 2025-10-01 and 2025-10-31:

**Entry #42** (technical_achievement) - 2025-10-04 16:45:30
Implemented lazy loading for ML dependencies...
```

**Output Details:**
The response schema returns `entries` and includes a `next_cursor` if there are more results available.

---

### `semantic_search`

Vector similarity search using ML embeddings.

**Parameters:**

- `query` (optional, string): Search query
- `entry_id` (optional, integer): Find entries related to this entry ID (skips re-embedding)
- `limit` (optional, integer): Max results (default: 10)
- `similarity_threshold` (optional, float): Min score 0.0-1.0 (default: 0.25)
- `is_personal` (optional, boolean): Filter by personal vs project
- `tags` (optional, array): Filter results by tags
- `entry_type` (optional, string): Filter results by entry type
- `start_date` (optional, string): Filter results from this date (YYYY-MM-DD)
- `end_date` (optional, string): Filter results until this date (YYYY-MM-DD)
- `hint_on_empty` (optional, boolean): Include hint when no results found (default: `true`)
- `include_team` (optional, boolean): Include team entries in search results (default: `true`)

**Example:**

```javascript
semantic_search({
  query: "improving application startup time and reducing initial load delays",
  limit: 3,
  similarity_threshold: 0.4,
});
```

**Output:**

```
🔍 Semantic Search Results for: 'improving application startup time...'
Found 3 semantically similar entries:

**Entry #42** (similarity: 0.687)
Type: technical_achievement | Personal: False | 2025-10-04 16:45:30
Content: Implemented lazy loading for ML dependencies...

**Entry #38** (similarity: 0.521)
Type: research | Personal: False | 2025-10-03 14:20:15
Content: Researching lazy initialization patterns...
```

**Note:** Semantic search is included by default in v3.0.0 using @huggingface/transformers.

**Model:** `all-MiniLM-L6-v2` (384-dimensional embeddings)

---

### `get_vector_index_stats`

Get statistics about the semantic search vector index, including entry counts and status.

**Parameters:** None

---

### `get_recent_entries`

Retrieve most recent journal entries.

**Parameters:**

- `limit` (optional, integer): Number of entries (default: 5, max: 500)
- `is_personal` (optional, boolean): Filter by personal vs project
- `sort_by` (optional, string): Sort order — `"timestamp"` (default) or `"importance"`. When `"importance"`, entries include a computed `importanceScore` (0.0–1.0)
- `cursor` (optional, string): Cursor for pagination.

**Output Details:**
The response schema returns `entries` along with a `next_cursor` for pagination. It also includes `searchMode` and `degraded` boolean flags to indicate if a fallback query execution method was used due to infrastructure issues.

**Example:**

```javascript
get_recent_entries({
  limit: 3,
  is_personal: false,
});
```

---

### `list_deleted_entries`

List recently soft-deleted entries that can be restored.

**Parameters:**

- `limit` (optional, integer): Max results (default: 50)
- `project_number` (optional, integer): Filter by project number
- `cursor` (optional, string): Keyset pagination cursor

**Example:**

```javascript
list_deleted_entries({ limit: 10 });
```

**Output:**

```
🗑️ Found 2 soft-deleted entries:

#45 (feature_implementation) - 2025-10-04 18:20:15
Content: Temporary feature branch testing...
Deleted at: 2025-10-04 18:25:00
```

---

## Relationship & Organization Tools

### `link_entries`

Create a typed relationship between two entries.

**Parameters:**

- `from_entry_id` (required, integer): Source entry ID
- `to_entry_id` (required, integer): Target entry ID
- `relationship_type` (optional, string): Type of relationship (default: `references`)
- `description` (optional, string): Description of the relationship

**Relationship Types:**

- `references` - General connection
- `implements` - Implementation of a spec/plan
- `clarifies` - Explanation or elaboration
- `evolves_from` - Iteration or improvement
- `response_to` - Reply or follow-up
- `blocked_by` - Entry was blocked by another (causal)
- `resolved` - Entry resolved/fixed another (causal)
- `caused` - Entry caused/led to another (causal)

**Example:**

```javascript
link_entries({
  from_entry_id: 42,
  to_entry_id: 40,
  relationship_type: "implements",
  description: "Implements the lazy loading optimization described in entry 40",
});
```

**Output:**

```
✅ Created relationship: Entry #42 -implements-> Entry #40
```

---

### `list_tags`

Show all tags with usage statistics.

**Example:**

```javascript
list_tags();
```

**Output:**

```
Available tags (89):

• performance - used 15 times
• optimization - used 12 times
• ml - used 8 times
• bug-fix - used 7 times
...
```

---

## Analytics & Export Tools

### `get_statistics`

Get comprehensive journal analytics with enhanced metrics.

**Parameters:**

- `start_date` (optional, string): Start date (YYYY-MM-DD)
- `end_date` (optional, string): End date (YYYY-MM-DD)
- `group_by` (optional, string): Group by period (`day`, `week`, `month`, default: `week`)
- `project_breakdown` (optional, boolean): Include per-project breakdown (default: `false`)

**Example:**

```javascript
get_statistics({
  group_by: "week",
});
```

**Output:**

```
📊 Journal Statistics

**Total Entries:** 54
**Personal:** 18 | **Project:** 36

**Entries by Type:**
  • technical_achievement: 12
  • project_decision: 15
  • planning: 8
  ...

**Top Tags:**
  • performance: 15
  • optimization: 12
  • ml: 8
  ...

**Significant Entries:**
  • breakthrough: 5
  • milestone: 8
  ...

**Activity by Week:**
  • 2025-W39: 12 entries
  • 2025-W40: 18 entries
  ...
```

**Enhanced Analytics (NEW):**

The output also includes these structured metrics:

| Metric                   | Description                                                 |
| ------------------------ | ----------------------------------------------------------- |
| `decisionDensity`        | Significant entries (with `significanceType`) per period    |
| `relationshipComplexity` | Total relationships and avg per entry                       |
| `activityTrend`          | Period-over-period growth percentage                        |
| `causalMetrics`          | Counts for `blocked_by`, `resolved`, `caused` relationships |

**Example JSON Output:**

```json
{
  "decisionDensity": [{ "period": "2025-W40", "significantCount": 8 }],
  "relationshipComplexity": { "totalRelationships": 25, "avgPerEntry": 0.46 },
  "activityTrend": {
    "currentPeriod": "2025-W40",
    "previousPeriod": "2025-W39",
    "growthPercent": 50
  },
  "causalMetrics": { "blocked_by": 3, "resolved": 5, "caused": 2 }
}
```

---

### `get_cross_project_insights`

Analyze patterns across all GitHub Projects tracked in journal entries.

**Parameters:**

- `start_date` (optional, string): Start date (YYYY-MM-DD)
- `end_date` (optional, string): End date (YYYY-MM-DD)
- `min_entries` (optional, integer): Minimum entries to include a project (default: 3)

**Example:**

```javascript
get_cross_project_insights({ min_entries: 5 });
```

---

### `export_entries`

Export journal entries to JSON or Markdown.

**Parameters:**

- `format` (optional, string): Export format (`json` or `markdown`, default: `json`)
- `start_date` (optional, string): Start date (YYYY-MM-DD)
- `end_date` (optional, string): End date (YYYY-MM-DD)
- `tags` (optional, array): Filter by tags
- `entry_types` (optional, array): Filter by entry types
- `limit` (optional, integer): Maximum entries to export (default: 100)

**Example:**

```javascript
export_entries({
  format: "markdown",
  start_date: "2025-10-01",
  end_date: "2025-10-31",
  tags: ["milestone", "technical-achievement"],
});
```

**Output (Markdown):**

```markdown
# Memory Journal Export

Export Date: 2025-10-04
Entries: 8

## Entry #42 - 2025-10-04 16:45:30

**Type:** technical_achievement  
**Personal:** False  
**Tags:** performance, optimization, ml

Implemented lazy loading for ML dependencies...

---
```

**Output (JSON):**

```json
[
  {
    "id": 42,
    "entry_type": "technical_achievement",
    "content": "Implemented lazy loading...",
    "timestamp": "2025-10-04 16:45:30",
    "tags": ["performance", "optimization", "ml"]
  }
]
```

---

### `export_markdown`

Export journal entries as individual `.md` files with YAML frontmatter.

**Parameters:**

- `output_dir` (required, string): Directory path to write `.md` files into
- `start_date` (optional, string): Start date filter (YYYY-MM-DD)
- `end_date` (optional, string): End date filter (YYYY-MM-DD)
- `tags` (optional, array): Filter by tags
- `entry_types` (optional, array): Filter by entry types
- `limit` (optional, integer): Maximum entries to export (default: 100)

**Example:**

```javascript
export_markdown({
  output_dir: "/path/to/vault/journal",
  start_date: "2026-01-01"
});
```

---

### `import_markdown`

Import `.md` files with YAML frontmatter back into the journal.

**Parameters:**

- `input_dir` (required, string): Directory containing `.md` files to import
- `dry_run` (optional, boolean): Preview what would be imported without writing (default: `false`)
- `overwrite` (optional, boolean): Update existing entries matched by `mj_id` (default: `false`)

**Example:**

```javascript
import_markdown({
  input_dir: "/path/to/vault/journal",
  dry_run: true
});
```

---

### `import_external`

Import text from external files directly into the journal.

**Parameters:**

- `absolute_path` (required, string): Absolute path to the file to import
- `entry_type` (optional, string): Type of entry to create
- `tags` (optional, array): Tags to apply to the imported entry
- `significance` (optional, integer): Significance score (1-5)
- `project_number` (optional, integer): GitHub Project number

**Example:**

```javascript
import_external({
  absolute_path: "/path/to/notes.txt",
  tags: ["external-notes"],
  significance: 3
});
```

---

### `visualize_relationships`

Generate a Mermaid diagram visualization of entry relationships.

**Parameters:**

- `entry_id` (optional, integer): Root entry for visualization
- `tags` (optional, array): Filter entries by tags
- `depth` (optional, integer): Relationship traversal depth 1-3 (default: 2)
- `limit` (optional, integer): Max entries to include (default: 20)

**Example:**

```javascript
visualize_relationships({
  entry_id: 42,
  depth: 2,
});
```

**Output:**

````
🔗 Relationship Graph

**Entries:** 5
**Relationships:** 4
**Root Entry:** #42
**Depth:** 2

```mermaid
graph TD
    E40["#40: Performance optimization spec<br/>research"]
    E42["#42: Lazy loading implementation<br/>technical_achievement"]
    E43["#43: Documentation update<br/>feature_implementation"]

    E42 -->>|implements| E40
    E43 -.->|clarifies| E42

    style E40 fill:#FFF3E0
    style E42 fill:#FFF3E0
    style E43 fill:#FFF3E0
````

**Legend:**

- Blue nodes: Personal entries
- Orange nodes: Project entries
- `-->` references | `==>` implements/resolved | `-.->` clarifies/caused | `-->>` evolves_from | `--x` blocked_by

````

See **[Visualization](Visualization)** page for more details.

---

## Backup & Restore Tools (NEW in v3.0.0)

### `backup_journal`

Create a timestamped backup of your journal database.

**Parameters:**
- `name` (optional, string): Custom backup name (default: auto-generated timestamp)

**Example:**
```javascript
backup_journal({ name: "before_migration" })
````

**Output:**

```javascript
{
  success: true,
  filename: "before_migration.db",
  sizeBytes: 524288,
  backupsDirectory: "~/.memory-journal/backups"
}
```

---

### `list_backups`

List all available backup files with metadata.

**Example:**

```javascript
list_backups();
```

**Output:**

```javascript
{
  backups: [
    { filename: "before_migration.db", createdAt: "2025-12-28T10:30:00Z", sizeBytes: 524288 },
    { filename: "auto_2025-12-27_15-00.db", createdAt: "2025-12-27T15:00:00Z", sizeBytes: 512000 }
  ],
  total: 2,
  backupsDirectory: "~/.memory-journal/backups"
}
```

---

### `restore_backup`

Restore your journal from a backup file.

**Parameters:**

- `filename` (required, string): Backup file to restore from
- `confirm` (optional, boolean): Must be `true` to confirm (safety check); omitting returns a structured error

**Safety Features:**

- Auto-creates a safety backup before restore
- Validates backup file integrity
- Returns entry count comparison

> [!WARNING]
> Restoring a backup reverts all changes made after the backup was created:
>
> - **Tag merges** - Previously merged tags will reappear as separate tags
> - **New entries** - Entries created after backup will be lost
> - **Relationships** - Links created after backup will be removed

**Example:**

```javascript
restore_backup({
  filename: "before_migration.db",
  confirm: true,
});
```

**Output:**

```javascript
{
  success: true,
  safetyBackup: "pre_restore_2025-12-28_11-00.db",
  previousEntryCount: 50,
  newEntryCount: 42,
  revertedChanges: {
    tagMerges: "Previously merged tags will reappear as separate tags.",
    newEntries: "8 entries created after backup will be lost.",
    relationships: "Links created after backup will be removed."
  }
}
```

---

### `cleanup_backups`

Delete old backup files, keeping only the most recent N.

**Parameters:**

- `keep_count` (optional, number): Number of most recent backups to keep (default: 5, min: 1)

**Example:**

```javascript
cleanup_backups({ keep_count: 5 });
```

**Output:**

```javascript
{
  success: true,
  deleted: ["backup_2026-01-15.db", "backup_2026-01-14.db"],
  deletedCount: 2,
  keptCount: 5,
  message: "Deleted 2 old backup(s), kept 5"
}
```

---

## Admin Tools

### `merge_tags`

Merge one tag into another to consolidate similar tags (e.g., merge "phase-2" into "phase2").

**Parameters:**

- `source_tag` (required, string): Tag to merge from (will be deleted)
- `target_tag` (required, string): Tag to merge into (created if not exists)

**Example:**

```javascript
merge_tags({
  source_tag: "phase-2",
  target_tag: "phase2",
});
```

**Output:**

```javascript
{
  success: true,
  sourceTag: "phase-2",
  targetTag: "phase2",
  entriesUpdated: 4,
  sourceDeleted: true,
  message: "Merged \"phase-2\" into \"phase2\". Updated 4 entries."
}
```

---

### `rebuild_vector_index`

Rebuild the semantic search vector index from all existing journal entries. This can be useful after restoring a backup or if the index gets out of sync.

**Parameters:** None

---

### `add_to_vector_index`

Add a specific journal entry to the semantic search vector index. Usually handled automatically when entries are created.

**Parameters:**

- `entry_id` (required, integer): ID of the entry to index

---

## GitHub Query & Context Tools

These tools allow your AI agent to query GitHub directly, rather than relying exclusively on the CLI.

### `get_github_issues`

List open or closed issues from a GitHub repository.

**Parameters:**

- `owner` (optional, string): Repository owner (leave empty to auto-detect from git)
- `repo` (optional, string): Repository name (leave empty to auto-detect from git)
- `state` (optional, string): Issue state (`open`, `closed`, `all`, default: `open`)
- `limit` (optional, integer): Maximum issues to return (default: 20, max: 500)

---

### `get_github_issue`

Get detailed information about a specific GitHub issue.

**Parameters:**

- `issue_number` (required, integer): The issue number
- `owner` (optional, string): Repository owner (leave empty to auto-detect from git)
- `repo` (optional, string): Repository name (leave empty to auto-detect from git)
- `truncate_body` (optional, integer, default: 800): Truncate body at N chars; set to 0 for full body
- `include_comments` (optional, boolean, default: false): Include issue comments in the response

**Response Metadata (`_meta` when `truncate_body` is active):**

- `bodyTruncated` (boolean): `true` if the issue body was truncated
- `bodyFullLength` (integer): Total character length of the original unfiltered body

---

### `get_github_prs`

List open or closed pull requests from a GitHub repository.

**Parameters:**

- `owner` (optional, string): Repository owner (leave empty to auto-detect from git)
- `repo` (optional, string): Repository name (leave empty to auto-detect from git)
- `state` (optional, string): PR state (`open`, `closed`, `all`, default: `open`)
- `limit` (optional, integer): Maximum PRs to return (default: 20, max: 500)

---

### `get_github_pr`

Get detailed information about a specific GitHub pull request.

**Parameters:**

- `pr_number` (required, integer): The pull request number
- `owner` (optional, string): Repository owner (leave empty to auto-detect from git)
- `repo` (optional, string): Repository name (leave empty to auto-detect from git)
- `truncate_body` (optional, integer, default: 800): Truncate PR body at N chars; set to 0 for full body

**Response Metadata (`_meta` when `truncate_body` is active):**

- `bodyTruncated` (boolean): `true` if the PR body was truncated
- `bodyFullLength` (integer): Total character length of the original unfiltered body

---

### `get_github_context`

Get the current repository context including branch, commit, and a count of open issues and PRs.

**Parameters:**

- `owner` (optional, string): Repository owner - leave empty to auto-detect
- `repo` (optional, string): Repository name - leave empty to auto-detect

**Multi-Project Routing:** Passing `repo` (if it exists in your `PROJECT_REGISTRY`) will dynamically mount the corresponding local physical directory and execute `git` commands from that location.

---

## GitHub Projects v2 Kanban Tools (NEW in v3.0.0+)

These tools enable viewing and managing GitHub Projects v2 as Kanban boards directly from AI agents.

### `get_kanban_board`

View a GitHub Project v2 as a Kanban board with items grouped by Status columns.

**Parameters:**

- `project_number` (optional, integer): GitHub Project number — auto-resolved from `PROJECT_REGISTRY` if repo is registered, otherwise required.
- `repo` (optional, string): Repository name — used to look up the project number from the registry.
- `owner` (optional, string): Repository owner - leave empty to auto-detect from git
- `summary_only` (optional, boolean): Return column counts without item details
- `item_limit` (optional, integer, default: 25, max: 100): Max items per column; set to 0 for summary-only behavior

**Example:**

```javascript
get_kanban_board({ project_number: 5 });
```

**Output:**

```javascript
{
  projectId: "PVT_...",
  projectNumber: 5,
  projectTitle: "memory-journal-mcp Development",
  statusFieldId: "PVTSSF_...",
  statusOptions: [
    { id: "...", name: "Backlog", color: "GRAY" },
    { id: "...", name: "Ready", color: "BLUE" },
    { id: "...", name: "In progress", color: "YELLOW" },
    { id: "...", name: "Done", color: "GREEN" }
  ],
  columns: [
    {
      status: "In progress",
      statusOptionId: "...",
      itemCount: 1,
      truncated: false,
      items: [
        { id: "PVTI_...", title: "Implement Kanban support", type: "ISSUE", number: 42 }
      ]
    }
  ],
  totalItems: 15,
  summaryOnly: false
}
```

**Key Features:**

- **Multi-level discovery**: Searches user → repository → organization projects automatically
- **Auto-detect owner**: Extracts owner from git remote URL
- **Status grouping**: Items automatically grouped by Status field

---

### `move_kanban_item`

Move a project item to a different Status column.

**Parameters:**

- `project_number` (optional, integer): GitHub Project number — auto-resolved from `PROJECT_REGISTRY` if repo is registered, otherwise required.
- `repo` (optional, string): Repository name — used to look up the project number from the registry.
- `item_id` (required, string): Project item node ID (from `get_kanban_board`)
- `target_status` (required, string): Target status name (e.g., "Done", "In Progress")
- `owner` (optional, string): Repository owner - leave empty to auto-detect

**Example:**

```javascript
move_kanban_item({
  project_number: 5,
  item_id: "PVTI_lADOA...",
  target_status: "Done",
});
```

**Output:**

```javascript
{
  success: true,
  itemId: "PVTI_lADOA...",
  newStatus: "Done",
  projectNumber: 5,
  message: "Item moved to \"Done\""
}
```

**Error Handling:**

- Returns available statuses if target status not found
- Returns clear error if project not found

---

### `add_kanban_item`

Add an issue or pull request to a GitHub Project Kanban board.

**Parameters:**

- `project_number` (optional, integer): GitHub Project number — auto-resolved from `PROJECT_REGISTRY` if repo is registered, otherwise required.
- `repo` (optional, string): Repository name — used to look up the project number from the registry.
- `content_id` (required, string): Global Node ID of the Issue or PR (e.g. `PR_kwDO...` or `I_kwDO...`).
- `owner` (optional, string): Repository owner - leave empty to auto-detect

**Example:**

```javascript
add_kanban_item({
  project_number: 5,
  content_id: "I_kwDOCJFEGs4...",
});
```

**Output:**

```javascript
{
  success: true,
  itemId: "PVTI_lADOA...",
  projectNumber: 5,
  message: "Successfully added item"
}
```

---

### `delete_kanban_item`

Delete an item from a GitHub Project Kanban board.

**Parameters:**

- `project_number` (optional, integer): GitHub Project number — auto-resolved from `PROJECT_REGISTRY` if repo is registered, otherwise required.
- `repo` (optional, string): Repository name — used to look up the project number from the registry.
- `item_id` (required, string): Project item node ID (from `get_kanban_board`)
- `owner` (optional, string): Repository owner - leave empty to auto-detect

**Example:**

```javascript
delete_kanban_item({
  project_number: 5,
  item_id: "PVTI_lADOA...",
});
```

**Output:**

```javascript
{
  success: true,
  itemId: "PVTI_lADOA...",
  projectNumber: 5,
  message: "Successfully deleted item"
}
```

---

## GitHub Issue Lifecycle Tools (v4.1.0+)

These tools combine GitHub API operations with automatic journal entry creation, providing a complete audit trail.

### `create_github_issue_with_entry`

Create a GitHub issue AND automatically create a linked journal entry documenting the issue creation.

**Parameters:**

- `title` (required, string): Issue title
- `body` (optional, string): Issue body/description
- `labels` (optional, array): Labels to apply
- `assignees` (optional, array): Users to assign
- `milestone_number` (optional, integer): Milestone number to assign this issue to - **NEW in v4.2.0**
- `project_number` (optional, integer): Project to add issue to (auto-resolves from `PROJECT_REGISTRY` based on repo, then falls back to `DEFAULT_PROJECT_NUMBER`)
- `initial_status` (optional, string): Initial status column (e.g., "Backlog", "Ready")
- `owner` (optional, string): Repository owner - leave empty to auto-detect
- `repo` (optional, string): Repository name - leave empty to auto-detect
- `entry_content` (optional, string): Custom journal content (defaults to auto-generated summary)
- `tags` (optional, array): Journal entry tags

**Example:**

```javascript
create_github_issue_with_entry({
  title: "Add OAuth support",
  body: "Implement OAuth 2.0 for third-party integrations",
  labels: ["enhancement", "security"],
  tags: ["oauth", "feature-request"],
});
```

**Output:**

```javascript
{
  issue: { number: 42, html_url: "https://github.com/..." },
  entry: { id: 123, content: "Created GitHub Issue #42: Add OAuth support..." }
}
```

**Benefits:**

- Single command creates both issue and documentation
- Auto-links entry to issue via `issue_number` parameter
- Captures issue context at creation time

---

### `close_github_issue_with_entry`

Close a GitHub issue AND create a journal entry documenting the resolution.

**Parameters:**

- `issue_number` (required, integer): Issue number to close
- `comment` (optional, string): Comment to add to the issue before closing
- `resolution_notes` (optional, string): Notes about how the issue was resolved
- `owner` (optional, string): Repository owner - leave empty to auto-detect
- `repo` (optional, string): Repository name - leave empty to auto-detect
- `tags` (optional, array): Journal entry tags
- `move_to_done` (optional, boolean): Move Kanban item to "Done" column when closing (default: `false`) - **NEW in v4.1.0**
- `project_number` (optional, integer): GitHub Project number (auto-resolves from `PROJECT_REGISTRY` based on repo; required if `move_to_done` is true, or uses `DEFAULT_PROJECT_NUMBER`) - **NEW in v4.1.0**

**Example:**

```javascript
close_github_issue_with_entry({
  issue_number: 42,
  comment: "Implemented in PR #45",
  resolution_notes: "Added OAuth 2.0 with PKCE flow for enhanced security",
  tags: ["oauth", "completed"],
  move_to_done: true,
  project_number: 5,
});
```

**Output:**

```javascript
{
  issue: { number: 42, state: "closed", html_url: "https://github.com/..." },
  entry: {
    id: 156,
    content: "Closed GitHub Issue #42: Add OAuth support...",
    significance_type: "issue_resolution"
  },
  kanban: {
    success: true,
    itemId: "PVTI_...",
    newStatus: "Done",
    message: "Item moved to \"Done\""
  }
}
```

**Benefits:**

- Atomic operation: close + document in one call
- Resolution notes preserved in journal for future reference
- Entry marked with significance for analytics
- Optionally moves Kanban item to Done column automatically

---

### `get_github_milestones`

List GitHub milestones for the repository with completion tracking.

**Parameters:**

- `state` (optional, string): Filter by state (`open`, `closed`, `all`, default: `open`)
- `limit` (optional, integer): Maximum milestones to return (default: 20)
- `owner` (optional, string): Repository owner - leave empty to auto-detect
- `repo` (optional, string): Repository name - leave empty to auto-detect

**Example:**

```javascript
get_github_milestones({
  state: "open",
});
```

**Output:**

```javascript
{
  milestones: [
    {
      number: 1,
      title: "v2.0.0 Release",
      description: "Major release with milestone support",
      state: "open",
      open_issues: 3,
      closed_issues: 7,
      due_on: "2026-03-15T00:00:00Z",
      html_url: "https://github.com/owner/repo/milestone/1",
      completion_percentage: 70
    }
  ],
  total: 1
}
```

---

### `get_github_milestone`

Get details for a specific milestone by number.

**Parameters:**

- `milestone_number` (required, integer): Milestone number
- `owner` (optional, string): Repository owner - leave empty to auto-detect
- `repo` (optional, string): Repository name - leave empty to auto-detect

**Example:**

```javascript
get_github_milestone({
  milestone_number: 1,
});
```

**Output:**

```javascript
{
  milestone: {
    number: 1,
    title: "v2.0.0 Release",
    description: "Major release with milestone support",
    state: "open",
    open_issues: 3,
    closed_issues: 7,
    due_on: "2026-03-15T00:00:00Z",
    html_url: "https://github.com/owner/repo/milestone/1",
    completion_percentage: 70
  }
}
```

---

### `create_github_milestone`

Create a new GitHub milestone.

**Parameters:**

- `title` (required, string): Milestone title
- `description` (optional, string): Milestone description
- `due_on` (optional, string): Due date in YYYY-MM-DD format (e.g., `2026-03-15`)
- `owner` (optional, string): Repository owner - leave empty to auto-detect
- `repo` (optional, string): Repository name - leave empty to auto-detect

**Example:**

```javascript
create_github_milestone({
  title: "v3.0.0",
  description: "Major release with GitHub Milestones support",
  due_on: "2026-04-01",
});
```

**Output:**

```javascript
{
  success: true,
  milestone: {
    number: 2,
    title: "v3.0.0",
    html_url: "https://github.com/owner/repo/milestone/2"
  },
  message: "Created milestone #2: v3.0.0"
}
```

---

### `update_github_milestone`

Update an existing GitHub milestone.

**Parameters:**

- `milestone_number` (required, integer): Milestone number to update
- `title` (optional, string): New title
- `description` (optional, string): New description
- `state` (optional, string): New state (`open` or `closed`)
- `due_on` (optional, string): New due date in YYYY-MM-DD format
- `owner` (optional, string): Repository owner - leave empty to auto-detect
- `repo` (optional, string): Repository name - leave empty to auto-detect

**Example:**

```javascript
update_github_milestone({
  milestone_number: 1,
  state: "closed",
  description: "Released! All issues resolved.",
});
```

**Output:**

```javascript
{
  success: true,
  milestone: {
    number: 1,
    title: "v2.0.0 Release",
    state: "closed",
    html_url: "https://github.com/owner/repo/milestone/1"
  },
  message: "Updated milestone #1: v2.0.0 Release"
}
```

---

### `delete_github_milestone`

Delete a GitHub milestone.

**Parameters:**

- `milestone_number` (required, integer): Milestone number to delete
- `confirm` (required, boolean): Must be `true` to confirm deletion
- `owner` (optional, string): Repository owner - leave empty to auto-detect
- `repo` (optional, string): Repository name - leave empty to auto-detect

> [!WARNING]
> Deleting a milestone removes it permanently and unassigns all issues from it. Issues themselves are NOT deleted.

**Example:**

```javascript
delete_github_milestone({
  milestone_number: 2,
  confirm: true,
});
```

**Output:**

```javascript
{
  success: true,
  message: "Deleted milestone #2"
}
```

---

### `get_repo_insights`

Get repository health metrics and traffic analytics with token-efficient section selection.

**Parameters:**

- `sections` (optional, string): Data section to return (default: `stars`)
  - `stars` — Stars, forks, watchers, open issues (~50 tokens)
  - `traffic` — 14-day clone/view aggregates with daily averages (~100 tokens)
  - `referrers` — Top 5 referral sources (~100 tokens)
  - `paths` — Top 5 popular content pages (~100 tokens)
  - `all` — Full payload with all sections (~350 tokens)
- `owner` (optional, string): Repository owner — leave empty to auto-detect
- `repo` (optional, string): Repository name — leave empty to auto-detect

> [!TIP]
> Start with the default `stars` section (~50 tokens). Only request `all` when you need the complete picture.

> [!NOTE]
> The `traffic`, `referrers`, and `paths` sections require push access to the repository. If unavailable, a hint is returned instead of an error.

**Example (Default — stars):**

```javascript
get_repo_insights();
```

**Output:**

```javascript
{
  stars: 42,
  forks: 8,
  watchers: 42,
  openIssues: 3
}
```

**Example (Traffic):**

```javascript
get_repo_insights({ sections: "traffic" });
```

**Output:**

```javascript
{
  clones14d: { total: 642, unique: 189, dailyAvg: 45.9 },
  views14d: { total: 235, unique: 87, dailyAvg: 16.8 }
}
```

**Example (All sections):**

```javascript
get_repo_insights({ sections: "all" });
```

**Output:**

```javascript
{
  stars: 42,
  forks: 8,
  watchers: 42,
  openIssues: 3,
  size: 1297,
  defaultBranch: "main",
  clones14d: { total: 642, unique: 189, dailyAvg: 45.9 },
  views14d: { total: 235, unique: 87, dailyAvg: 16.8 },
  topReferrers: [
    { source: "Google", count: 72, uniques: 45 },
    { source: "github.com", count: 58, uniques: 32 }
  ],
  popularPaths: [
    { path: "/neverinfamous/memory-journal-mcp", title: "repo root", count: 118, uniques: 43 }
  ]
}
```

**Caching:** Results are cached for 10 minutes to minimize GitHub API usage.

---

### `get_copilot_reviews`

Get GitHub Copilot's code review findings for a pull request — review state, file-level comments with file paths and line numbers.

**Parameters:**

- `pr_number` (required, integer): Pull request number
- `owner` (optional, string): Repository owner — leave empty to auto-detect
- `repo` (optional, string): Repository name — leave empty to auto-detect

**Example:**

```javascript
get_copilot_reviews({ pr_number: 42 });
```

**Output:**

```javascript
{
  prNumber: 42,
  state: "changes_requested",
  commentCount: 2,
  comments: [
    { body: "Consider adding null check here", path: "src/utils.ts", line: 15 },
    { body: "Missing error handling for async call", path: "src/api.ts", line: 42 }
  ]
}
```

> [!TIP]
> Create journal entries tagged `copilot-finding` when you discover recurring patterns in Copilot's reviews. This enables pre-emptive checking on future work.

---

## Team Collaboration Tools

These 44 tools operate on a separate team database configured via `TEAM_DB_PATH`. If team collaboration is not configured, they return structured errors.

See **[Team Collaboration](Team-Collaboration)** for full details including configuration, use cases, and cross-database search.

### Core

#### `team_create_entry`

Create an entry in the team database with author attribution.

**Parameters:** `content` (required), `author`, `entry_type`, `tags`, `significance_type`, `issue_number`, `pr_number`, `project_number`

---

#### `team_get_recent`

Retrieve recent entries from the team database.

**Parameters:** `limit` (default: 10), `cursor` (optional). Returns `next_cursor` in output.

---

#### `team_get_entry_by_id`

Retrieve a specific team entry with relationships and importance scoring.

**Parameters:** `entry_id` (required), `include_relationships` (default: true)

---

#### `team_list_tags`

List all tags in the team database with usage counts.

**Parameters:** None

---

### Search

#### `team_search`

Search team entries by text, tags, or both.

**Parameters:** `query`, `tags`, `limit` (default: 10), `sort_by` (timestamp or importance), `cursor` (optional), `include_facets`, `include_highlights`, `fts_weight`, `semantic_weight`. Returns `next_cursor` in output.

---

#### `team_search_by_date_range`

Search team entries within a date range.

**Parameters:** `start_date` (required), `end_date` (required), `entry_type`, `tags`, `limit` (default: 50), `cursor` (optional). Returns `next_cursor` in output.

---

#### `team_list_deleted_entries`

List recently soft-deleted team entries that can be restored.

**Parameters:** `limit` (default: 50), `project_number`, `cursor` (optional). Returns `next_cursor` in output.

---

### Admin

#### `team_update_entry`

Update an existing team entry.

**Parameters:** `entry_id` (required), `content`, `entry_type`, `tags`, `significance_type`, `project_number`, `project_owner`, `issue_number`, `issue_url`, `pr_number`, `pr_url`, `pr_status`, `workflow_run_id`, `workflow_name`, `workflow_status`. Nullable fields accept `null` to clear.

---

#### `team_delete_entry`

Soft-delete a team entry (marks as deleted, preservable).

**Parameters:** `entry_id` (required)

---

#### `team_restore_entry`

Restore a soft-deleted team entry.

**Parameters:** `entry_id` (required)

---

#### `team_merge_tags`

Merge a source tag into a target tag across team entries.

**Parameters:** `source_tag` (required), `target_tag` (required)

---

### Analytics

#### `team_get_statistics`

Get team database statistics including author breakdown.

**Parameters:** `group_by` (`day`/`week`/`month`, default: `week`)

---

### Relationships

#### `team_link_entries`

Create a typed relationship between two team entries.

**Parameters:** `from_entry_id` (required), `to_entry_id` (required), `relationship_type` (default: `references`), `description`

---

#### `team_visualize_relationships`

Generate a Mermaid diagram of team entry relationships.

**Parameters:** `entry_id`, `tag`, `depth` (1–5, default: 2)

---

### Export

#### `team_export_entries`

Export team entries to JSON or Markdown.

**Parameters:** `format` (`json`/`markdown`), `start_date`, `end_date`, `entry_type`, `tags`, `limit` (default: 100)

---

#### `team_export_markdown`

Export team journal to a structured directory of Markdown files.

**Parameters:** `output_dir`, `start_date`, `end_date`, `tags`, `entry_types`, `limit`

---

#### `team_import_markdown`

Import team entries from a structured directory of Markdown files.

**Parameters:** `input_dir`, `dry_run`, `overwrite`

---

#### `team_import_external`

Import text from external files directly into the team journal.

**Parameters:**

- `absolute_path` (required, string): Absolute path to the file to import
- `entry_type` (optional, string): Type of entry to create
- `tags` (optional, array): Tags to apply to the imported entry
- `significance` (optional, integer): Significance score (1-5)
- `project_number` (optional, integer): GitHub Project number

**Example:**

```javascript
team_import_external({
  absolute_path: "/path/to/team-notes.txt",
  tags: ["team-external"],
  significance: 4
});
```

---

### Backup

#### `team_backup`

Create a timestamped backup of the team database.

**Parameters:** `name` (optional custom name)

---

#### `team_list_backups`

List all available team database backup files.

**Parameters:** None

---

### Vector Search

#### `team_semantic_search`

Search team entries using ML-powered semantic similarity.

**Parameters:**

- `query` (required, string): Search query
- `limit` (optional, integer): Max results (default: 10)
- `similarity_threshold` (optional, float): Min similarity 0.0–1.0 (default: 0.25)
- `is_personal` (optional, boolean): Filter by personal vs project

**Example:**

```javascript
team_semantic_search({
  query: "authentication architecture decisions",
  limit: 5,
  similarity_threshold: 0.4,
});
```

---

#### `team_get_vector_index_stats`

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

---

#### `team_rebuild_vector_index`

Rebuild the team's semantic search vector index from all entries.

**Parameters:** None

**Response:**

```json
{
  "success": true,
  "entriesIndexed": 42
}
```

---

#### `team_add_to_vector_index`

Add or re-index a specific team entry in the vector index.

**Parameters:**

- `entry_id` (required, integer): ID of team entry to index

**Response:**

```json
{
  "success": true,
  "entryId": 15
}
```

---

### Analytics

#### `team_get_cross_project_insights`

Analyze patterns across GitHub Projects tracked in the team database.

**Parameters:**

- `start_date` (optional, string): Start date (YYYY-MM-DD)
- `end_date` (optional, string): End date (YYYY-MM-DD)
- `min_entries` (optional, integer): Minimum entries to include a project (default: 3)

**Example:**

```javascript
team_get_cross_project_insights({
  start_date: "2026-01-01",
  end_date: "2026-03-31",
  min_entries: 1,
});
```

---

#### `team_get_collaboration_matrix`

Evaluate team health and interactions by generating a matrix of cross-author interactions based on relationship data.

**Parameters:**

- `start_date` (optional, string): Start date (YYYY-MM-DD)
- `end_date` (optional, string): End date (YYYY-MM-DD)

**Example:**

```javascript
team_get_collaboration_matrix({
  start_date: "2026-01-01",
  end_date: "2026-03-31"
});
```

---

---

#### `team_pass_flag`

Create a machine-actionable flag in the team database. Flags replace communication noise with structured, searchable signals (Hush Protocol).

**Parameters:**

- `flag_type` (required, string): Type of flag (e.g., `blocker`, `needs_review`, `help_requested`, `fyi`). Defined by vocabulary.
- `message` (required, string): Details about the flag.
- `target_user` (optional, string): GitHub username of the person this flag is directed at (with or without @).
- `link` (optional, string): Relevant URL (e.g., PR link, issue link).
- `project_number` (required, integer): Associate with a GitHub project.
- `issue_number` (optional, integer): Associate with a GitHub issue.

**Example:**

```javascript
team_pass_flag({
  flag_type: "needs_review",
  message: "I finished the implementation, can you take a look?",
  target_user: "neverinfamous",
  link: "https://github.com/neverinfamous/memory-journal-mcp/pull/42",
});
```

---

#### `team_resolve_flag`

Mark a team flag as resolved with an optional resolution comment. Idempotent — resolving an already-resolved flag returns success with the existing state.

**Parameters:**

- `flag_id` (required, integer): The ID of the flag entry to resolve.
- `resolution` (optional, string): Explanation of how the flag was resolved.

**Example:**

```javascript
team_resolve_flag({
  flag_id: 1234,
  resolution: "Reviewed and approved.",
});
```

---

#### `team_list_flags`

List and filter flags with structured metadata. Filter by status, flag_type, target_user, or author.

**Parameters:** `status` (`active`/`resolved`/`all`), `flag_type`, `target_user`, `author`, `sort_by` (`priority`/`timestamp`)

---

#### `team_update_flag`

Update a flag's metadata without resolving it. Escalate severity, reassign target_user, edit message, add link, or reopen.

**Parameters:** `flag_id`, `flag_type`, `message`, `target_user`, `link`, `status`

---

#### `team_get_flag_analytics`

Aggregate flag analytics: resolution velocity, type distribution, per-user workload, and period-over-period trend comparison.

**Parameters:** `group_by` (`day`/`week`/`month`)

---

### Members

#### `team_add_member`

Add a new member to the team with a specified role (viewer, member, admin). Admins only.

**Parameters:** `author` (required), `role` (required)

---

#### `team_remove_member`

Remove a member from the team. Admins only.

**Parameters:** `author` (required)

---

#### `team_update_member_role`

Update the role of an existing team member. Admins only.

**Parameters:** `author` (required), `role` (required)

---

#### `team_list_members`

List all team members and their roles.

**Parameters:** None

---

#### `team_get_member`

Get details for a specific team member and their role.

**Parameters:** `author` (required)

---

#### `team_add_author_alias`

Map a raw author name to a canonical identity. Requires admin role. Used to consolidate attribution for team analytics when one person uses multiple usernames.

**Parameters:** `alias` (required), `canonical_author` (required)

---

#### `team_remove_author_alias`

Remove an author alias mapping. Requires admin role.

**Parameters:** `alias` (required)

---

#### `team_list_author_aliases`

List all registered author aliases. Requires admin role.

**Parameters:** `canonical_author` (optional)

---

#### `team_resolve_author`

Resolve a raw author name to its canonical identity using registered aliases. Requires admin role.

**Parameters:** `author` (required)

---

#### `team_consolidate_authors`

Retroactively rewrite all past entries matching an author's aliases to the canonical author name. Requires admin role. This operation modifies database entries.

**Parameters:** `canonical_author` (required)

---

#### `team_add_author_alias`

Map a raw author name to a canonical identity. Requires admin role. Used to consolidate attribution for team analytics when one person uses multiple usernames.

**Parameters:**

- `alias` (required, string): Raw author name or email (e.g., `chris`)
- `canonical_author` (required, string): The canonical identity to map this alias to

---

#### `team_remove_author_alias`

Remove an author alias mapping. Requires admin role.

**Parameters:**

- `alias` (required, string): The raw author name or email to remove

---

#### `team_list_author_aliases`

List all registered author aliases. Requires admin role.

**Parameters:**

- `canonical_author` (optional, string): Filter the list to aliases for this canonical author

---

#### `team_resolve_author`

Resolve a raw author name to its canonical identity using registered aliases. Requires admin role.

**Parameters:**

- `author` (required, string): The raw author name to resolve

---

#### `team_consolidate_authors`

Retroactively rewrite all past entries matching an author's aliases to the canonical author name. Requires admin role. This operation modifies database entries.

**Parameters:**

- `canonical_author` (required, string): The canonical author identity to consolidate entries for

---

## Real-Time Subscriptions

Memory Journal supports real-time updates for its team resources via the standard MCP `resources/subscribe` and `resources/unsubscribe` endpoints.

Clients that support subscriptions (like Cursor and Claude Desktop) will automatically receive notifications whenever the following resources change across the team:

- `memory://team/recent`
- `memory://flags`
- `memory://briefing` (including `memory://briefing/{repo_name}`)

This enables seamless collaboration, ensuring you're instantly notified when teammates raise blockers, add entries, or update project flags without needing to manually refresh.

## Diagnostic Tools

### `test_simple`

Basic connectivity test.

**Example:**

```javascript
test_simple({ message: "Hello!" });
```

**Output:**

```
✅ Simple test successful! Message: Hello!
```

---

### `create_entry_minimal`

Minimal entry creation for debugging (no Git operations).

**Parameters:**

- `content` (required, string): Entry content

**Example:**

```javascript
create_entry_minimal({
  content: "Quick test entry",
});
```

**Output:**

```
✅ Minimal entry created #55
```

---

## Quick Reference

| Tool                             | Purpose                  | Common Use                        |
| -------------------------------- | ------------------------ | --------------------------------- |
| `create_entry`                   | Create entries           | Log work, achievements, notes     |
| `update_entry`                   | Edit entries             | Fix mistakes, add details         |
| `delete_entry`                   | Remove entries           | Clean up, soft delete             |
| `restore_entry`                  | Restore entries          | Recover soft-deleted entries      |
| `get_entry_by_id`                | Get specific entry       | Review entry + relationships      |
| `search_entries`                 | Full-text search         | Find by keywords                  |
| `cross_team_search`              | Cross-team search        | Search all team databases         |
| `search_by_date_range`           | Date filtering           | Sprint reviews, monthly summaries |
| `list_deleted_entries`           | List soft-deleted        | Find deleted entries to restore   |
| `semantic_search`                | Concept search           | Find similar ideas                |
| `get_recent_entries`             | Recent activity          | Quick review                      |
| `link_entries`                   | Create relationships     | Build knowledge graph             |
| `list_tags`                      | Show all tags            | Tag management                    |
| `get_statistics`                 | Analytics                | Track progress                    |
| `get_cross_project_insights`     | Cross-project analytics  | Multi-project patterns            |
| `export_entries`                 | Data export              | Backups, reports                  |
| `export_markdown`                | Export to markdown       | Export as individual `.md` files  |
| `import_markdown`                | Import from markdown     | Import `.md` files into journal   |
| `import_external`                | Import external file     | Import absolute file into journal |
| `visualize_relationships`        | Visual graphs            | See connections                   |
| `merge_tags`                     | Consolidate tags         | Tag cleanup                       |
| `search_audit_log`               | Audit log search         | Review tool invocations           |
| `rebuild_vector_index`           | Rebuild embeddings       | Index maintenance                 |
| `add_to_vector_index`            | Add to embeddings        | Index new entries                 |
| `get_vector_index_stats`         | Index statistics         | Monitor vector index              |
| `backup_journal`                 | Create backup            | Data protection                   |
| `list_backups`                   | List backups             | See available backups             |
| `restore_backup`                 | Restore backup           | Recovery                          |
| `cleanup_backups`                | Delete old backups       | Storage management                |
| `get_kanban_board`               | View Kanban board        | GitHub Projects v2                |
| `move_kanban_item`               | Move Kanban item         | Change item status                |
| `add_kanban_item`                | Add Kanban item          | Add Issue/PR to board             |
| `delete_kanban_item`             | Delete Kanban item       | Remove item from board            |
| `get_github_context`             | GitHub context           | Repo/branch/CI status             |
| `get_github_issues`              | List issues              | Issue tracking                    |
| `get_github_issue`               | Issue details            | Single issue lookup               |
| `get_github_prs`                 | List pull requests       | PR tracking                       |
| `get_github_pr`                  | PR details               | Single PR lookup                  |
| `create_github_issue_with_entry` | Issue + entry            | Create issue with journal         |
| `close_github_issue_with_entry`  | Close + entry            | Close issue with journal          |
| `get_github_milestones`          | List milestones          | Milestone tracking                |
| `get_github_milestone`           | Milestone details        | Single milestone                  |
| `create_github_milestone`        | Create milestone         | Milestone CRUD                    |
| `update_github_milestone`        | Update milestone         | Edit/close milestone              |
| `delete_github_milestone`        | Delete milestone         | Remove milestone                  |
| `get_repo_insights`              | Repo traffic & analytics | Stars, clones, views, referrers   |
| `get_copilot_reviews`            | Copilot code review      | Review state, file-level comments |
| `team_create_entry`              | Team entry creation      | Shared team entries with author   |
| `team_get_recent`                | Recent team entries      | Browse team activity              |
| `team_search`                    | Search team entries      | Find team decisions & work        |
| `team_get_entry_by_id`           | Team entry detail        | View entry + relationships        |
| `team_list_tags`                 | Team tag list            | Browse team tags                  |
| `team_search_by_date_range`      | Team date search         | Sprint-scoped team queries        |
| `team_list_deleted_entries`      | List deleted team entries | Find deleted team entries         |
| `team_update_entry`              | Update team entry        | Edit team content                 |
| `team_delete_entry`              | Delete team entry        | Remove team entry                 |
| `team_restore_entry`             | Restore team entries     | Recover soft-deleted team entries |
| `team_merge_tags`                | Merge team tags          | Consolidate team tags             |
| `team_get_statistics`            | Team analytics           | Author breakdown & activity       |
| `team_link_entries`              | Link team entries        | Build team knowledge graph        |
| `team_visualize_relationships`   | Team relationship graph  | Mermaid diagrams for team         |
| `team_export_entries`            | Export team data         | JSON/Markdown team export         |
| `team_export_markdown`           | Team MD export           | Export as individual `.md` files  |
| `team_import_markdown`           | Team MD import           | Import `.md` files into team DB   |
| `team_import_external`           | Team external import     | Import absolute file into team DB |
| `team_backup`                    | Backup team DB           | Team data protection              |
| `team_list_backups`              | List team backups        | View team backup files            |
| `team_semantic_search`           | Team semantic search     | ML-powered team entry similarity  |
| `team_get_vector_index_stats`    | Team vector stats        | Vector index health & counts      |
| `team_rebuild_vector_index`      | Rebuild team index       | Re-index all team entries         |
| `team_add_to_vector_index`       | Add team to index        | Index individual team entry       |
| `team_get_cross_project_insights`| Team project insights    | Cross-project analytics           |
| `team_get_collaboration_matrix`  | Team activity matrix     | Evaluate team health interactions |
| `team_pass_flag`                 | Pass team flag           | Signal blockers, reviews, FYIs    |
| `team_resolve_flag`              | Resolve team flag        | Mark flag as resolved             |
| `team_list_flags`                | List team flags          | Filter and sort team flags        |
| `team_update_flag`               | Update team flag         | Reassign or escalate flags        |
| `team_get_flag_analytics`        | Team flag analytics      | Velocity and workload metrics     |
| `team_add_member`                | Add team member          | Assign RBAC roles                 |
| `team_remove_member`             | Remove team member       | Revoke team access                |
| `team_update_member_role`        | Update member role       | Escalate to admin                 |
| `team_list_members`              | List team members        | View all roles                    |
| `team_get_member`                | Get member details       | View specific member role         |
| `team_add_author_alias`          | Add author alias         | Consolidate identities            |
| `team_remove_author_alias`       | Remove author alias      | Delete alias mapping              |
| `team_list_author_aliases`       | List author aliases      | View all aliases                  |
| `team_resolve_author`            | Resolve author name      | Check canonical mapping           |
| `team_consolidate_authors`       | Consolidate team authors | Rewrite past entries to canonical |
| `test_simple`                    | Test connection          | Debugging                         |
| `create_entry_minimal`           | Quick entry              | Testing, minimal overhead         |

---

**Next:** Learn about [Workflow Prompts](Prompts) or explore [Visualization](Visualization).
