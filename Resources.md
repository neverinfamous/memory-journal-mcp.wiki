# Resources Reference

Complete guide to all 58 MCP resources available in Memory Journal (52 core: 33 static + 19 template, plus 6 aliases).

Resources provide read-only access to project context, statistics, visualizations, and server health. AI agents can read these resources to understand the current state of the project.

> [!NOTE]
> **Resource Annotations**: Resources support MCP 2025-03-26 annotations (e.g., `lastModified`, `priority`, `autoRead`). However, not all MCP clients expose these annotations in their responses. Check your client's documentation for annotation support.

---

## Core Resources

### `memory://briefing`

**Session Initialization Context**

A compact, high-value summary of the project state designed to be read by AI agents at the start of every session.

**Contains:**

- Server version and surface area (tool/resource/prompt counts)
- Project name and recent activity summary
- Latest journal entry snapshots
- Latest session summary snapshot (`latestSessionSummary`)
- Active issues and PRs summary
- Local Git tree status (clean, modified, untracked)
- Explicit CI workflow outcomes
- Test health indicators (unit, E2E, coverage from README badges)
- Unreleased change summary (from `UNRELEASED.md`)
- Analytics metrics (repo health, relationship density, and team context)
- **Behavioral Guidance** (condensed)
- Local time (timestamp for chronological grounding)
- Active flags summary (Hush Protocol)
- Links to other key resources

**New Feature:**

- Includes `autoRead: true` and `sessionInit: true` annotations for supported clients.
- Includes `templateResources` listing for discoverability.

**Usage:**

- **AI Agents:** Read this first to ground yourself in the project context. If no specific workspace context is available, this resource safely falls back to the first entry in your `PROJECT_REGISTRY`.
- **Users:** Auto-read via "At session start..." rules.

**Configurable via env vars / CLI flags:**

`BRIEFING_ENTRY_COUNT` (entries shown), `BRIEFING_SUMMARY_COUNT` (session summaries shown), `BRIEFING_INCLUDE_TEAM` (team entries), `BRIEFING_MILESTONE_COUNT` (milestones shown), `BRIEFING_ISSUE_COUNT` / `BRIEFING_PR_COUNT` (list titles), `BRIEFING_PR_STATUS` (open/merged/closed breakdown), `MEMORY_JOURNAL_WORKFLOW_SUMMARY` (workflow summary for `memory://workflows`). See [Configuration](Configuration).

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

### `memory://staleness` / `memory://staleness/{project_number}`

**Staleness Tracking**

Returns a detailed breakdown of entry staleness across all projects, or for a specific project. This helps AI agents identify which projects have not been updated recently.

**Contains:**

- Staleness categories (Active, Recent, Stale, Dead)
- Counts of entries in each category
- Weekly entry velocity trends
- Most recent updates

---

### `memory://significant`

**Significant Milestones**

Returns entries marked with significance types (e.g., `breakthrough`, `milestone`, `release`), sorted by computed importance score.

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

### `memory://insights/digest`

**Proactive Analytics Snapshot**

Returns the latest pre-computed analytics and repository traffic digest. This avoids real-time computation overhead, surfacing data generated silently in the background by the proactive scheduler.

**Contains:**

- Top tags and entry type distributions
- Team collaboration densities
- Traffic statistics
- Snapshot timestamp

---

### `memory://insights/reports`

**Scheduled Reports Status**

Returns the 5 most recent generated report snapshots and their webhook delivery statuses. Generated by the background scheduler when `--report-interval` is configured.

**Contains:**

- Generated report content
- Webhook delivery status (success/failure)
- Delivery attempts and HTTP status codes
- Formats used (slack/discord/json)
- Snapshot timestamps

---

## Agent Awareness Resources

These resources surface configuration-provided context for AI agents. They generally return `{ configured: false }` when the corresponding env var is not set (with the exception of `memory://skills` which can surface shipped skills without configuration).

### `memory://rules`

**User Rules File**

Returns the full content of the file specified by `RULES_FILE_PATH` (CLI: `--rules-file`) as `text/markdown`.

**Use for:**

- AI agents checking active coding standards and project rules.
- Verifying which rules file is in effect for the current session.

**When not configured:** Returns `{ configured: false, message: "..." }`.

---

### `memory://workflows`

**Agent Workflows Summary**

Returns the workflow summary string configured via `MEMORY_JOURNAL_WORKFLOW_SUMMARY` (CLI: `--workflow-summary`). Designed to surface available slash-command workflows (e.g., `/bump-deploy`, `/security-audit`) to AI agents as a quick reference.

**Contains:**

- `configured`: `true` when the env var is set
- `summary`: Free-text workflow summary string

**Example config:**

```
MEMORY_JOURNAL_WORKFLOW_SUMMARY=/bump-deploy: version bump + PR deploy | /security-audit: security scan
```

**When not configured:** Returns `{ configured: false, message: "..." }`.

---

### `memory://skills`

**Agent Skills Index**

Scans the package's shipped skills/ directory and the directory specified by `SKILLS_DIR_PATH` (CLI: `--skills-dir`) for `SKILL.md` files. User skills (via `SKILLS_DIR_PATH`) override shipped skills with the same name.

**Contains:**

- `configured`: `true` when the directory is found
- `count`: Number of skills discovered
- `skills[]`: Array of `{ name, path, excerpt, source }` objects (`source` is `'shipped'` or `'user'`)
- `skillsDir`: Path to user skills directory (if configured)
- `shippedSkillsDir`: Path to shipped skills directory (if found)

**Use for:**

- AI agents discovering what skills are available for the current project.
- Showing agents which specialised skill sets to load.

**When not configured:** Returns `{ configured: false, message: "..." }` only if neither shipped nor user skills are available.

---

## Visualization Resources

### `memory://graph/recent`

**Relationship Graph**

Returns a Mermaid diagram definition visualizing the relationships between recent entries.

**Usage:**

- Visualize how recent work connects.
- See dependencies (implements, clarifies, evolves_from).

### `memory://graph/actions` / `memory://graph/actions/{repo}`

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

### `memory://github/status` / `memory://github/status/{repo}`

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

### `memory://commits/{project_number}/by-issue`

**Commit References by Issue**

Returns GitHub commits parsed and grouped by issue references (e.g., `fixes #N`, `resolves #N`).

**Contains:**

- Commit SHAs and messages
- Parsed issue references
- Associated milestones (if any)

---

### `memory://github/insights` / `memory://github/insights/{repo}`

**Repository Insights Summary**

A compact summary of repository health metrics, designed for minimal token usage (~150 tokens).

**Contains:**

- Stars, forks, watchers count
- 14-day clone and view totals

> [!TIP]
> For detailed traffic data including referrers and popular paths, use the `get_repo_insights` tool with specific `sections`.

---

### `memory://github/rate-limit` / `memory://github/rate-limit/{repo}`

**GitHub API Rate Limit**

Current GitHub API rate limit status, including passive snapshots and explicit limits for core/search/graphql APIs.

**Contains:**

- API core rate limits and reset times
- Search and GraphQL limit snapshots
- Current quota remaining

**Usage:**

- Check available GitHub API tokens before issuing large bulk operations.
- Avoid 403 secondary rate limit errors by monitoring usage passively.

---

### `memory://actions/recent` / `memory://actions/recent/{repo}`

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

### `memory://audit`

**Audit Log Trailer**

Provides a streaming read of the most recent write/admin tool calls. Only available if `AUDIT_LOG_PATH` is configured.

**Contains:**

- Formatted text representation of recent tool invocations.
- `timestamp`, `tool`, `operation`, `user`, and `durationMs`.
- Redacted payloads if `AUDIT_REDACT` is enabled.

---

### `memory://metrics/summary`

**Metrics Summary**

Aggregate tool call metrics since server start.

**Contains:**

- Total calls and error rates
- Running duration averages
- Total estimated input/output tokens

---

### `memory://metrics/tokens`

**Token Breakdown**

Per-tool token usage breakdown.

**Contains:**

- Calls, input tokens, output tokens, and average output tokens for each tool used.

---

### `memory://metrics/resources`

**Resource Access Metrics**

Per-resource access and usage metrics.

**Contains:**

- Calls, error rates, and total token costs per resource accessed.

---

### `memory://metrics/system`

**System Metrics**

Process-level system metrics.

**Contains:**

- Process RAM, Node.js version, uptime seconds, platform.

---

### `memory://metrics/users`

**Users Metrics**

Per-user call counts (populated via OAuth/request metadata).

---

### `memory://metrics/latency`

**Latency Percentiles**

Per-tool latency percentile tracking using a sliding-window sorted-insert algorithm.

**Contains:**

- Per-tool p50, p95, p99 latency percentiles (ms)
- Min/max bounds and sample counts per tool
- Tools sorted by p99 descending (highest tail latency first)

**Usage:**

- Identify tools with high tail latency (p99) that may be degrading agent experience.
- Compare median (p50) vs tail (p99) to detect latency distribution skew.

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

### `memory://insights/team-collaboration`

**Team Collaboration Matrix Sandbox**

Returns the pre-computed team relationship density matrix, surfacing cross-author interactions to help analyze team health without invoking computationally expensive relational queries.

**Contains:**

- `matrix`: Cross-author interaction counts
- `density`: Team inter-connectivity score

---

## Flag Resources

### `memory://flags`

**Active Flags Dashboard**

Returns all unresolved team flags (Hush Protocol). Requires `TEAM_DB_PATH`.

**Contains:**

- `activeFlags[]`: Array of `{ id, flag_type, target_user, link, author, timestamp, preview, tags, projectNumber }` objects
- `count`: Number of active flags

**Usage:**

- Check for blockers or review requests at session start.
- Surfaced automatically in the `memory://briefing` payload.

---

### `memory://flags/vocabulary`

**Flag Vocabulary Reference**

Returns the configured flag vocabulary terms. Static resource.

**Contains:**

- `vocabulary[]`: Array of allowed flag type strings
- `source`: `"default"` or `"custom"` depending on configuration

**Configurable via:**

- CLI: `--flag-vocabulary blocker,needs_review,help_requested,fyi`
- Env: `FLAG_VOCABULARY=blocker,needs_review,help_requested,fyi`

---

### `memory://flags/history`

**Flag Resolution History**

Returns recently resolved flags (last 7 days) with resolution details and average time-to-resolution. Requires `TEAM_DB_PATH`.

**Contains:**

- `resolvedFlags[]`: Array of `{ id, flag_type, target_user, author, timestamp, resolvedAt, resolution, resolutionTimeHours }` objects
- `count`: Number of recently resolved flags
- `avgResolutionHours`: Average resolution time across all flags in the window

**Usage:**

- Track resolution velocity and team responsiveness.
- Review recently closed flags for context.

---

## Help Resources

Dynamic, pull-based references generated at runtime from live tool definitions — always in sync with the server's current configuration.

### `memory://help`

**Tool Group Index**

Lists all registered tool groups with descriptions and tool counts.

**Contains:**

- `totalTools`: Total number of enabled tools
- `groups[]`: Array of `{ group, description, toolCount }` objects

**Usage:**

- Discover server capabilities without reading `tools/list`.
- Filtered by `--tool-filter` — only enabled groups appear.

---

### `memory://help/{group}`

**Per-Group Tool Reference**

Detailed reference for a specific tool group.

**Contains:**

- `group`: Group name
- `tools[]`: Array of `{ name, description, parameters[], annotations }` objects

**Usage:**

- Deep-dive into a group's capabilities.
- Example: `memory://help/github`

---


---

## Template Resources

These resources require parameters in the URI.

### `memory://briefing/{repo}`

**Dynamic Project Briefing**

- A targeted version of the session briefing for a specific registered repository.
- Example: `memory://briefing/my-repo`
- **Fallback**: If the provided `{repo}` string does not match any entry in the `PROJECT_REGISTRY`, this resource will securely fall back to the first registered project natively.

**Usage:**

- Use when explicitly switching contexts in a multi-project setup via `PROJECT_REGISTRY`.
- Bypasses any auto-detection routing logic, ensuring you get the exact CI and issue context for the requested project.

### `memory://projects/{number}/timeline`

**Project Timeline**

- Activity feed for a specific GitHub Project.
- Example: `memory://projects/1/timeline`

### `memory://commits/{project_number}`

**Project Commits**

- Recent commits for a specific GitHub Project.
- Example: `memory://commits/1`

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

### `memory://kanban/{project_number}` / `memory://kanban/{repo}/{project_number}`

**Kanban Board Data**

- JSON representation of a GitHub Project board with columns and items.
- Example: `memory://kanban/5`

### `memory://kanban/{project_number}/diagram` / `memory://kanban/{repo}/{project_number}/diagram`

**Kanban Board Visualization**

- Mermaid diagram of the Kanban board state.
- Example: `memory://kanban/5/diagram`

---

## Milestone Resources

### `memory://github/milestones` / `memory://github/milestones/{repo}`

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

### `memory://milestones/{number}` / `memory://milestones/{repo}/{number}`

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

---

## Alias Resources

To prevent errors when AI agents hallucinate URIs, the server dynamically registers **6 alias resources** that seamlessly map back to their canonical counterparts:

| Alias URI | Mapped Canonical URI | Purpose |
| --- | --- | --- |
| `memory://journal/recent` | `memory://recent` | Safe fallback for recent entries |
| `memory://journal/briefing` | `memory://briefing` | Safe fallback for initial briefings |
| `memory://entries/recent` | `memory://recent` | Safe fallback for recent entries |
| `memory://status` | `memory://health` | Safe fallback for server health checks |
| `memory://server` | `memory://health` | Safe fallback for server health checks |
| `memory://tools` | `memory://help` | Safe fallback for tool group indexes |

