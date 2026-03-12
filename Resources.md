# Resources Reference

Complete guide to all 22 MCP resources available in Memory Journal.

Resources provide read-only access to project context, statistics, visualizations, and server health. AI agents can read these resources to understand the current state of the project.

> [!NOTE]
> **Resource Annotations**: Resources support MCP 2025-11-25 annotations (e.g., `lastModified`, `priority`, `autoRead`). However, not all MCP clients expose these annotations in their responses. Check your client's documentation for annotation support.

---

## Core Resources

### `memory://briefing`

**Session Initialization Context**

A compact, high-value summary of the project state designed to be read by AI agents at the start of every session.

**Contains:**

- Project name and recent activity summary
- Latest journal entry snapshots
- Active issues and PRs summary
- **Behavioral Guidance** (condensed)
- Links to other key resources

**New in v4.0.0:**

- Includes `autoRead: true` and `sessionInit: true` annotations for supported clients.
- Includes `templateResources` listing for discoverability.

**Usage:**

- **AI Agents:** Read this first to ground yourself in the project context.
- **Users:** Auto-read via "At session start..." rules.

**Configurable via env vars / CLI flags:**

`BRIEFING_ENTRY_COUNT` (entries shown), `BRIEFING_INCLUDE_TEAM` (team entries), `BRIEFING_ISSUE_COUNT` / `BRIEFING_PR_COUNT` (list titles), `BRIEFING_PR_STATUS` (open/merged/closed breakdown). See [Configuration](Configuration).

---

### `memory://instructions`

**Server Behavioral Instructions**

Full behavioral guidance for the AI agent, identical to the initial system prompt instructions. Useful when the agent needs the full, untruncated version of its operating procedures (server instruction injection may be truncated by some clients).

---

### `memory://recent`

**Recent Entries**

Returns the 10 most recent journal entries in reverse chronological order.

**Contains:**

- Full text content
- Tags and types
- Timestamps
- Relationship links

---

### `memory://significant`

**Significant Milestones**

Returns entries marked with significance types (e.g., `technical_breakthrough`, `milestone`, `release`), sorted by computed importance score.

**Contains:**

- Full entry data with `importance` field (0.0-1.0)
- Sorted by importance (highest first), not by timestamp

**Importance Formula:**

- Significance Type (30%) + Relationship Count (35%) + Causal Relationships (20%) + Recency (15%)

**Usage:**

- Quickly understand major project events and history.
- Prioritize entries by their computed importance.

---

### `memory://tags`

**Tag Usage Statistics**

Returns a list of all tags used in the journal, sorted by usage count.

**Contains:**

- `id`: Tag database ID
- `name`: Tag name
- `count`: Number of entries using this tag

> [!NOTE]
> **Schema Difference**: The `list_tags` tool returns only `name` and `count` fields (optimized for filtering/display), while this resource includes `id` for reference/management use cases.

**Usage:**

- Discover available topics and themes.
- Ensure consistent tagging by seeing what exists.

---

### `memory://statistics`

**Journal Statistics**

Comprehensive metrics about the journal.

**Contains:**

- Total entry counts
- Breakdown by entry type
- Breakdown by tag
- Activity by week/month

---

## Visualization Resources

### `memory://graph/recent`

**Relationship Graph**

Returns a Mermaid diagram definition visualizing the relationships between recent entries.

**Usage:**

- Visualize how recent work connects.
- See dependencies (implements, clarifies, evolves_from).

### `memory://graph/actions`

**CI/CD Narrative Graph**

Returns a Mermaid diagram visualizing the "narrative" of recent CI/CD activity.

**Nodes:**

- Commits
- Workflow Runs (Success/Fail)
- Journal Entries
- Deployments

**Usage:**

- Understand the story behind recent build failures or deployments.
- Visualise the loop: Code -> Build -> Fail -> Fix -> Success.

---

## GitHub Resources

### `memory://github/status`

**GitHub Status Overview**

A compact summary of the GitHub repository status.

**Contains:**

- Current branch and commit
- CI Status (passing/failing)
- Open Issues count
- Open PRs count
- Open Milestones summary (with completion percentages)
- Link to repo

---

### `memory://github/insights`

**Repository Insights Summary**

A compact summary of repository health metrics, designed for minimal token usage (~150 tokens).

**Contains:**

- Stars, forks, watchers count
- 14-day clone and view totals

> [!TIP]
> For detailed traffic data including referrers and popular paths, use the `get_repo_insights` tool with specific `sections`.

---

### `memory://actions/recent`

**Recent Workflow Runs**

JSON data of recent GitHub Actions workflow runs, presented as virtual journal entries.

**Contains:**

- Run IDs, names, status, conclusions
- Triggering commits/PRs
- Links to logs

> [!NOTE]
> **Virtual Entry IDs**: Entries from this resource have negative IDs (e.g., `-21033653780`), which is the workflow run ID negated. This distinguishes live API data from persisted journal entries. These virtual entries are not stored in the database.

---

## Health & System

### `memory://health`

**Server Health Checks**

Diagnostic information about the server instance.

**Contains:**

- Database size and location
- Vector search index status
- Backup count and location
- Uptime and version info

---

## Team Resources

These resources are available when `TEAM_DB_PATH` is configured. If team collaboration is not configured, they return structured error messages.

### `memory://team/recent`

**Recent Team Entries**

Returns the 10 most recent team entries, enriched with author information.

**Contains:**

- Full entry content with author attribution
- Tags, types, and timestamps
- `source: "team"` marker

**Usage:**

- Review recent team activity and decisions.
- See who has been contributing and what they've been working on.

---

### `memory://team/statistics`

**Team Database Statistics**

Provides team database statistics including author breakdown.

**Contains:**

- `configured`: Whether team DB is active
- `totalEntries`: Total team entry count
- `entriesByType`: Breakdown by entry type
- `authors`: Author list with entry counts

**Usage:**

- Monitor team participation and activity patterns.
- Track the distribution of work across team members.

---

## Template Resources

These resources require parameters in the URI.

### `memory://projects/{number}/timeline`

**Project Timeline**

- Activity feed for a specific GitHub Project.
- Example: `memory://projects/1/timeline`

### `memory://issues/{issue_number}/entries`

**Issue Entries**

- Journal entries linked to a specific GitHub Issue.
- Example: `memory://issues/42/entries`

### `memory://prs/{pr_number}/entries`

**PR Entries**

- Journal entries linked to a specific Pull Request.
- Example: `memory://prs/123/entries`

### `memory://prs/{pr_number}/timeline`

**PR Timeline**

- Combined timeline of PR events (commits, comments) and linked journal entries.
- Example: `memory://prs/123/timeline`

**Response Fields:**

- `prMetadata`: Live PR metadata from GitHub API including title, state, draft status, mergedAt, closedAt, author, headBranch, and baseBranch.
- `timelineNote`: Human-readable PR status (e.g., "PR #67 is merged (merged)").
- `entries`: Journal entries linked to this PR.

### `memory://kanban/{project_number}`

**Kanban Board Data**

- JSON representation of a GitHub Project board with columns and items.
- Example: `memory://kanban/5`

### `memory://kanban/{project_number}/diagram`

**Kanban Board Visualization**

- Mermaid diagram of the Kanban board state.
- Example: `memory://kanban/5/diagram`

---

## Milestone Resources

### `memory://github/milestones`

**Open Milestones**

Returns a list of open GitHub milestones with completion tracking.

**Contains:**

- Milestone number, title, description
- Open and closed issue counts
- Completion percentage
- Due date (if set)
- URL link

**Usage:**

- Track progress toward release targets.
- Identify milestones approaching their due dates.
- Get a quick overview of project planning status.

---

### `memory://milestones/{number}`

**Milestone Detail**

- Full details for a specific milestone including linked issues.
- Example: `memory://milestones/1`

**Contains:**

- Complete milestone metadata
- Completion percentage
- List of associated open and closed issues

**Usage:**

- Deep-dive into a specific milestone's progress.
- See which issues are blocking milestone completion.
