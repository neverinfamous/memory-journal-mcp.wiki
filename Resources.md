# Resources Reference

Ground your AI agents instantly with zero-latency, token-optimized `memory://` snapshots of project health, git activity, analytics digests, and runtime tool documentation.

> [!IMPORTANT]
> **Value Proposition:** Resources are the read-only eyes of your AI. They provide instant, token-efficient snapshots of your project's health, statistics, and Git state. By surfacing deep analytical context natively, your AI understands the holistic state of your workspace instantly.

Complete guide to all MCP resources available in Memory Journal.

Resources act as the read-only eyes of your AI. They provide instant, token-efficient snapshots of your project's health, statistics, and Git state, allowing agents to ingest the holistic state of your workspace instantly.

> [!NOTE]
> **Resource Annotations**: Resources support MCP 2025-11-25 annotations (`audience`, `priority`, `lastModified`, `autoRead`, `sessionInit`) and SEP-2549 cacheability hints (`ttlMs`, `cacheScope: 'session' | 'global' | 'none'`). However, not all MCP clients expose these annotations in their responses. Check your client's documentation for annotation support.

---

## Core Resources

### `memory://briefing`

**Session Initialization Context**

A compact, high-value Markdown summary of the project state designed to be read by AI agents at the start of every session. (See **Usage** below for the rendered Markdown table sections `GitHub`, `Tracking`, `Journal`, `Assurance`, `Config`, `Insights`, `Graph`, `Git History`, optional Journal Health, Deprecation, and transient Vector Maintenance alerts, and the closing Directive footer.)

**Contains:**

- Repository name, active branch (with ahead/behind sync indicators when non-zero), CI workflow status (controlled by `BRIEFING_WORKFLOW_COUNT`, `BRIEFING_WORKFLOW_STATUS`), local Git dirty indicator with high-signal anchored-decision overlap (`Dirty (XM, YU) · touches #id`, excluding `commit-narrative`, `maintenance`, and `session-summary` entries), and live navigation pointers (`Map: memory://repo-map/<repo>` when a local repo root is resolved, plus conditional `Code map: <path>` when `test-server/code-map.md`, `docs/code-map.md`, or `code-map.md` exists — 0 tokens when absent) (`GitHub` row)
- Open issues, pull requests, active branch PR status, Copilot review summary, and milestones (`Tracking` row; controlled by `BRIEFING_ISSUE_COUNT`, `BRIEFING_PR_COUNT`, `BRIEFING_PR_STATUS`, `BRIEFING_MILESTONE_COUNT`, `BRIEFING_COPILOT_REVIEWS` / `BRIEFING_COPILOT`)
- Recent personal (prioritizing non-commit-narrative entries when `Git History` is enabled) and optional team journal entry previews, workspace scope, and session summaries (`Journal` row; controlled by `BRIEFING_ENTRY_COUNT`, `BRIEFING_SUMMARY_COUNT`, `BRIEFING_IMPORTANCE_THRESHOLD`, `BRIEFING_INCLUDE_TEAM`)
- Git-anchored audit trust score rollup formatted as `<score> ([🚨 Critical open | baseline | DB-only · ]<core>/4 Big4 · <supp>/<total> Supp[ · <N> drifted file(s)])` with an O(1) SQLite fast-path when no `audit_runs` exist (`Assurance` row)
- Actionable config indicators only: read-only mode (when active), unset team/GitHub warnings when needed, and I/O root count — omitted completely when empty (`Config` row)
- Repository insights (stars/forks/traffic) and analytics digest (`Insights` row; controlled by `BRIEFING_INSIGHTS`; relationship density moves here when `BRIEFING_GRAPH=false`)
- Knowledge graph summary and 14-day pivots: node degrees, density (requires `BRIEFING_INSIGHTS=true`), recency-weighted active threads (with `0.35×` `evolves_from`/`resolved` supersession damping and unfenced `Latest:`/`Summary:` cross-section preview deduplication), unresolved `Blocked:` edges, unresolved `Decision conflicts:` (`#Newer ↔ #Older (<fenced anchor_path>[ +N])`, 14-day un-superseded `project_decision` pairs sharing a `valid`/`pending` anchor without `evolves_from`/`resolved` links), `Stale anchors:` count (high-signal entries created or reviewed via `reviewed_at` in the last 14 days — `project_decision`, significant, or impact ≥ 0.7, excluding `maintenance`, `session-summary`, and auto-anchored `commit-narrative` entries — decisions listed first, preferring IDs not already in `Latest:`, `Summary:`, or `Active threads`; older stale anchors stay in storage and `memory://repo-map`), commit→entry links, and linkage rate (`Graph` row; setting `BRIEFING_GRAPH=false` disables 14-day pivots and restores legacy `Context Hubs`)
- Recent git commits (with commit→entry links) and commit velocity (`History-Impact` trailers when present, else conventional prefixes) (`Git History` row; controlled by `BRIEFING_COMMIT_COUNT`)
- Optional Journal Health alerts (recommending `relationships` / `link_entries` with default graph pivots, or `optimize-journal` in legacy `--no-briefing-graph` mode), Deprecation Alerts, transient one-line `Vector Maintenance` alerts (rendered only while `formatVersionStale && itemCount > 0 && !rebuildInProgress`, Team RBAC + tool-filter/read-only aware, recommending `rebuild_vector_index` / `team_rebuild_vector_index({ workspace_id: '*', background: true })` or CLI `admin rebuild-index [--team] --all-workspaces`, and disappearing permanently once upgraded or while rebuilding), and Closing Directive Footer
- **Zero-Waste Guarantee:** Setting any briefing toggle to `0` or `false` skips both its rendered output and its underlying GitHub API, SQLite, or `git` calls; conditional signals (`Blocked:`, `Decision conflicts:`, `Stale anchors:`, `Dirty touches:`) emit zero tokens and run zero dirty-anchor queries on empty/clean state.

**Advanced Capabilities:**

- Includes `autoRead: true` and `sessionInit: true` annotations for supported clients.
- Supports dynamic `{+repo}` routing (`memory://briefing/{+repo}`) for multi-project setups.
- A repo-scoped read pins the session's active workspace/project scope by default; append `?pin_session=false` (e.g. `memory://briefing/my-repo?pin_session=false`) to preview a secondary repo without pinning.

**Usage:**

- **AI Agents:** Read this when the user triggers the `load-briefing` prompt to ground yourself in the project context. Renders structured Markdown table sections (`GitHub`, `Tracking`, `Journal`, `Assurance`, `Config`, `Insights`, `Graph`, `Git History`), including compact Graph Pivots (entry link degrees, active threads, commit→entry links, and 14d linkage rate), optional Journal Health, Deprecation, and transient Vector Maintenance alerts, and a closing Directive footer. If no specific workspace context is matched in `PROJECT_REGISTRY`, this resource scopes `workspaceId` to the active directory / `DEFAULT_PROJECT_NUMBER` rather than implicitly falling back to the first project in `PROJECT_REGISTRY`.
- **Users:** Auto-read via the `load-briefing` prompt.

**Configurable via env vars / CLI flags:**

`--briefing-entries` (entries shown), `--briefing-commits` (commits shown), `--briefing-summaries` (session summaries shown), `--briefing-include-team` (team entries), `--no-briefing-graph` (`BRIEFING_GRAPH=false` disables graph pivots, enabled by default), `--no-briefing-insights` (`BRIEFING_INSIGHTS=false` hides the Insights row and skips its GitHub repo stats/traffic calls and analytics digest, enabled by default), `--briefing-milestones` (milestones shown), `--briefing-issues` / `--briefing-prs` (list titles), `--briefing-pr-status` (open/merged/closed breakdown), `--briefing-importance-threshold`, `--briefing-workflows`, `--briefing-workflow-status`, `--briefing-copilot`, plus companion resource flags `--rules-file` (`memory://rules`), `--skills-dir` (`memory://skills`), and `--workflow-summary` (`memory://workflows`). See [Configuration](Configuration).

---

### `memory://repo-map` / `memory://repo-map/{+repo}`

**Live Repository Map & Code-Map Discovery** — see the dedicated **[Repo Maps](Repo-Maps)** guide for full architecture, caching, and security details.

A live, read-only, token-budgeted Markdown tree of any local or `PROJECT_REGISTRY`-registered repository—requiring **zero external scripts** and **zero tracked-file edits**. Also available offline from the terminal via `memory-journal-mcp admin repo-map`.

**Contains:**

- Compact bounded directory tree with recursive non-ignored file counts (`(N files)`)
- Single-pass cached Git recency (`sha MM-DD` per file, newest `YYYY-MM-DD` rolled up to parent directories; degrades cleanly on non-git directories)
- Live SQLite `entry_anchors` overlay (`📌 count #id1, #id2` plus stale count) rolled up to ancestor directories, project-scoped on shared workspaces and excluding `invalidated`/`unresolvable` anchors, updated immediately on new journal writes even while the filesystem/git scan is cached (`60s` private LRU cache)
- Two-tier file descriptions: curated `# labels` hydrated from the repository's `AGENT_README.md` (`<!-- BEGIN: REPO_TREE -->`) or `REPO_MAP.md` when present, plus automatic deterministic fallback from file headers (`# H1` Markdown titles, `[INTENT]` / leading JSDoc summaries, and `package.json` `description`)
- Automatic `code-map.md` discovery (`test-server/code-map.md`, `docs/code-map.md`, or `code-map.md`), surfacing `Last updated` and top `##` section headings right in the header (0 tokens when absent)

**Query Parameters:**

| Parameter | Default | Bounds / Values | Description |
| --- | --- | --- | --- |
| `path` | _(repo root)_ | Safe relative subpath | Drill down into a specific subdirectory (e.g. `?path=src/handlers`) |
| `depth` | `2` | `1`–`4` | Directory traversal depth |
| `max_entries` | `120` | `1`–`250` | Maximum rendered tree rows |
| `include_git` | `true` | `true` \| `false` | Toggle single-pass git recency overlay |
| `include_anchors` | `true` | `true` \| `false` | Toggle live SQLite `entry_anchors` overlay |

**Setting Up Your Own Repositories:**

- **Zero-config single repo:** Run `memory-journal-mcp` inside your repository and read `memory://repo-map` (or `memory://repo-map/default`).
- **Multi-repo setups:** Add your repository's local `path` (and optional `project_number`) to `PROJECT_REGISTRY` (via `memory-journal-mcp project create <name> --path /abs/path` or `memory-journal.config.json`) and read `memory://repo-map/<name>`.
- **Optional curated labels & deep architecture map:** Add an `AGENT_README.md` with a `<!-- BEGIN: REPO_TREE -->` fenced tree for curated folder notes, and/or place a `code-map.md` (`test-server/code-map.md`, `docs/code-map.md`, or `code-map.md`) to surface its section index automatically in both `memory://briefing/{+repo}` and `memory://repo-map/{+repo}`.

**Security:** Enforces `fs.promises.realpath()` containment, skips symlinks/junctions, excludes secret files (`.env*` except templates, `secrets.env`, `*.pem`/`*.key`/`*.tfvars`, SSH keys, `.git-credentials`, `.pgpass`, `terraform.tfstate`, `mcp_config*.json` [excluding `mcp_config.{example,sample,template}.json` / `mcp-config-example.json`], `memory-journal.config.json`) and credential directories (`.ssh`, `.aws`, `.gnupg`, `.kube`, `.docker`, `.azure`, `.terraform`), caps walks at `5,000` entries and header reads at `40` files (`1 KB` via `O_NOFOLLOW` + `handle.stat().isFile()`), and wraps the rendered tree in per-response `<untrusted_remote_content_<32-hex>>` fences. Does not mutate sticky session workspace scope (unknown/duplicate query params and `?pin_session` are rejected fail-closed — omit it). **HTTP/stateless transports:** the server's working directory is never scanned — only registry-configured `path` entries resolve (bare `memory://repo-map`, `default`, and unregistered names return "no local path"/"unresolved" guidance); stdio keeps the local-cwd fallback. Alias: `memory://journal/repo-map`.

---

### `memory://instructions`

**Server Behavioral Instructions**

Full behavioral guidance for the AI agent, identical to the initial system prompt instructions. Implements Adaptive Instruction Architecture (no static dump of tools, points to `memory://help` instead). Useful when the agent needs the full, untruncated version of its operating procedures (server instruction injection may be truncated by some clients).

---

### `memory://recent`

**Recent Entries**

Returns the 10 most recent journal entries in reverse chronological order (isolated by active `resourceProjectNumber` when configured).

**Contains:**

- Full text content
- Tags and types
- Timestamps
- Workspace, GitHub/CI metadata, and token estimate (`_meta: { tokenEstimate }`)

---

### `memory://staleness` / `memory://staleness/{project_number}`

**Staleness Tracking**

Returns a detailed breakdown of entry staleness across all projects, or for a specific project. This helps AI agents identify which projects have not been updated recently.

**Contains (`memory://staleness`):**

- `thresholds`: Active (`<=24h`, configured via `STALENESS_ACTIVE_HOURS`), Recent (`<=7d`, configured via `STALENESS_RECENT_DAYS`), Stale (`<=30d`, configured via `STALENESS_STALE_DAYS`), and Inactive (`>30d`) thresholds
- `projects`: Grouped project arrays (`{ active, recent, stale, inactive }`), where each project entry includes `name`, `project_number`, `last_entry_date`, `last_entry_id`, and `last_entry_type` (raw host filesystem `path` is omitted for security)

**Contains (`memory://staleness/{project_number}`):**

- `project_number` and computed `status` (`active`, `recent`, `stale`, or `inactive`)
- `last_5_entries`: Preview of the 5 most recent entries for the project
- `tag_breakdown` and `type_breakdown`: Entry counts by tag and entry type
- `weekly_trend`: `{ new_entries_last_7_days }` velocity metric

---

### `memory://significant`

**Significant Milestones**

Returns entries marked with significance types (e.g., `breakthrough`, `milestone`, `release`), sorted by computed importance score (`entries` returns the top 20 entries ranked by importance score alongside `count` and `_meta.tokenEstimate`, isolated by active `resourceProjectNumber` when configured).

**Contains:**

- Full entry data enriched with numeric `importance` (`0.0-1.0`) and `timestampMs` (`number`) fields
- Sorted by importance (highest first), not by timestamp

**Importance Formula:**

- Significance Type (30%) + Relationship Count (35%) + Causal Relationships (20%) + Recency (15%)

*(Note: While `memory://significant` uses a fast inline query, the canonical importance engine factors `impact_score`, `trust_score`, `validation_status`, and `entry_anchors` into runtime importance.)*

**Usage:**

- Quickly understand major project events and history.
- Prioritize entries by their computed importance.

---


### `memory://insights/digest`

**Proactive Analytics Snapshot**

Returns the latest analytics digest using a 2-tier resolution strategy:

1. Live on-demand computation via `db.computeDigest()`
2. Fallback to the latest persisted snapshot in `analytics_snapshots`

**Contains (`{ success, snapshot, source, computedAt, _meta }` envelope wrapping `DigestSnapshot`, where `source` is `'computed'` in Tier 1 or `'persisted'` with DB `computedAt` in Tier 2 fallback; `snapshot.computedAt` is always present inside `snapshot`):**

- `currentPeriodEntries` and `previousPeriodEntries`
- `activityGrowthPercent`, `currentPeriodSignificant`, `historicalAvgSignificant`, and `significanceMultiplier`
- `currentRelDensity` and `previousRelDensity`
- `staleProjects`
- `topImportanceEntries`

---

## Agent Awareness Resources

These resources surface configuration-provided context for AI agents. Note that `memory://rules`, `memory://workflows`, and `memory://skills` throw a `ProtocolError` when no source is configured or available (`memory://skills` surfaces shipped skills out of the box and only throws `ProtocolError` if neither shipped nor user skills are available).

### `memory://rules`

**User Rules File**

Returns the full content of the file specified by `RULES_FILE_PATH` (CLI: `--rules-file`, config key: `"rulesFile"`) as `text/markdown`.

**Use for:**

- AI agents checking active coding standards and project rules.
- Verifying which rules file is in effect for the current session.

**When not configured:** Throws a `ProtocolError` when neither `RULES_FILE_PATH`, `--rules-file`, nor `"rulesFile"` is configured, or when the file cannot be read.

---

### `memory://workflows`

**Agent Workflows Summary**

Returns the workflow summary string configured via `MEMORY_JOURNAL_WORKFLOW_SUMMARY` (CLI: `--workflow-summary`, config key: `"workflowSummary"`). Designed to surface available slash commands, operational skills, or MCP prompts (e.g., `/bump-deploy`, `/update-deps`, `adversarial-audit-security`) to AI agents as a quick reference.

**Contains:**

- `configured`: `true` when configured via CLI, env var, or config file
- `summary`: Free-text workflow/skill summary string
- `_meta`: `{ tokenEstimate: number }`

**Example config:**

```bash
MEMORY_JOURNAL_WORKFLOW_SUMMARY=/bump-deploy: version bump + PR deploy | /update-deps: dependency + CVE updates
```

**When not configured:** Throws a `ProtocolError` when neither `MEMORY_JOURNAL_WORKFLOW_SUMMARY`, `--workflow-summary`, nor `"workflowSummary"` is configured.

---

### `memory://skills`

**Agent Skills Index**

Scans the package's shipped skills/ directory and the directory specified by `SKILLS_DIR_PATH` (CLI: `--skills-dir`, config key: `"skillsDir"`) for `SKILL.md` files. User skills (via `SKILLS_DIR_PATH` / `"skillsDir"`) override shipped skills with the same name.

**Contains:**

- `configured`: `true` when skills are discovered
- `count`: Number of skills discovered
- `skills[]`: Array of `{ name, excerpt, source }` objects (`source` is `'shipped'` or `'user'`; host paths are stripped for security)
- `_meta`: `{ tokenEstimate }`


**Use for:**

- AI agents discovering what skills are available for the current project.
- Showing agents which specialised skill sets to load.

**When not configured:** Throws a `ProtocolError` if neither shipped nor user skills are available.

---


## GitHub Resources

### `memory://github/status` / `memory://github/status/{+repo}`

**GitHub Status Overview**

A compact summary of the GitHub repository status (supports `{+repo}` for `owner/repo` paths or registry project names).

**Contains:**

- `status` and `failures` (degraded sub-fetch indicators)
- Current branch and commit
- CI Status (passing/failing)
- Open Issues count
- Open PRs count
- `kanbanSummary` (board column counts when linked)
- Open Milestones summary (with completion percentages)
- Fetch status (`'ok' | 'degraded' | 'failed'`), any section failures (`failures?: ('context' | 'kanban')[]`), `repository` (`"owner/repo"`), and `_meta.tokenEstimate`

---

### `memory://commits/{project_number}/by-issue`

**Commit References by Issue**

Extracts commit SHAs from `session-summary` and `commit-narrative` entries' `auto_context` for `project_number`, enriches them via local git into `{ hash, subject, authorName, date }`, and groups them under `issues` alongside live GitHub issue metadata.

**Contains:**

- `projectNumber`: Target GitHub Project number
- `issues`: Array of issue groups (`{ number, title?, state?, milestone?: { number, title }, commits }`), where `title`, `state`, and `milestone` are enriched from live GitHub issue metadata when available, and `commits` contains `{ hash, subject, authorName, date }[]`

- `_meta.tokenEstimate`

---

### `memory://commits/{project_number}/by-pr`

**Commit References by PR**

Extracts commit SHAs from `session-summary` and `commit-narrative` entries' `auto_context` for `project_number`, enriches them via local git into `{ hash, subject, authorName, date }`, and groups them under `pullRequests` alongside live GitHub PR metadata.

**Contains:**

- `projectNumber`: Target GitHub Project number
- `pullRequests`: Array of pull request groups (`{ number, title?, state?, commits }`), where `title` and `state` are enriched from live GitHub PR metadata when available, and `commits` contains `{ hash, subject, authorName, date }[]`

- `_meta.tokenEstimate`

---





### `memory://actions/recent` / `memory://actions/recent/{+repo}`

**Recent Workflow Runs**

JSON data of recent GitHub Actions workflow runs, presented as virtual journal entries. Base `memory://actions/recent` automatically falls back to local database workflow entries (`source: 'database'`) when the GitHub API is offline or unconfigured, whereas explicit `memory://actions/recent/{+repo}` requires a resolvable registered repo and a live GitHub API response.

**Contains:**

- Virtual entry objects (`id: -run.id`, `entryType: 'tool_output'`, `timestamp: run.createdAt`, `isPersonal: false`, `significanceType: null`, `workflowRunId`, `workflowName`, `workflowStatus`) whose `content` summarizes workflow name, status, conclusion, branch (`headBranch`), and workflow URL (`url`) from live GitHub Actions runs (`source: 'github_api'`)
- Automatic fallback on base `memory://actions/recent` to local journal entries linked to `workflowRunId` (`source: 'database'`) when the GitHub API is unavailable (whereas `memory://actions/recent/{+repo}` requires a resolvable registered repo and live GitHub API response), plus `count` and `_meta.tokenEstimate`

> [!NOTE]
> **Virtual Entry IDs**: Entries from this resource have negative IDs (e.g., `-21033653780`), which is the workflow run ID negated. This distinguishes live API data from persisted journal entries. These virtual entries are not stored in the database.

---

## Health & System

### `memory://health`

**Server Health Checks**

Diagnostic information about the server instance.

**Contains:**

- Database size and location
- Vector search index status (`available`, `itemCount`, `modelName`, `isReady`, `formatVersionStale`, `rebuildInProgress`, and optional `rebuildProgress: { inProgress, processed, total, indexed, failed, startedAt }`)
- Backup count and location
- Audit logger health (`droppedCount`, `status: 'ok' | 'degraded' | 'unknown'`), metrics summary (`totalCalls`, `totalErrors`, `totalOutputTokens`, `upSince`), and top-level `_meta.tokenEstimate`
- Tool filter configuration
- `teamDatabase`: Team database status (`configured` boolean plus team DB health stats and `teamDatabase.vectorIndex` mirroring the personal `vectorIndex` health shape when configured)

---

### `memory://audit`

**Audit Log Trailer**

Provides a streaming read of the most recent tool invocations from the JSONL audit log.

**Contains:**

- **When `AUDIT_LOG_PATH` is unconfigured:** Returns a YAML hint explaining how to enable audit logging (`--audit-log` or `AUDIT_LOG_PATH`).
- **When configured:** Returns `text/plain` YAML containing:
  - `audit_log`, `entries_shown`, and `as_of` header metadata
  - `session_summary`: `{ total_tokens, total_duration_ms, error_count, dropped_count, redact_mode }`
  - A YAML sequence of the last 50 entries: `{ timestamp, tool, scope, category, duration_ms, success, error, token_estimate, args }` (with `args` omitted when `AUDIT_REDACT` is enabled)

See [Audit Trail](Audit-Trail) for schema details, `?workspace_id=`/`?project_number=` filtering, and `search_audit_log`. For the separate SQLite `audit_runs` code/doc assurance ledger (`record_audit_run`, `get_audit_trust`, `list_audit_runs`, and `memory://briefing` `Assurance`), see [Audit-Driven Trust](Audit-Driven-Trust).

---

### `memory://metrics/summary`

**Metrics Summary**

Aggregate tool call metrics since server start.

**Contains:**

- Total calls and error rates
- Running duration averages
- Total estimated input/output tokens

See [Observability](Observability) for the full Prometheus `/metrics` reference and integration guides.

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

- Per-resource URI `read_count` and `error_count` breakdown.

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

These resources require `TEAM_DB_PATH` to be configured. When team collaboration is not configured, `memory://team/recent`, `memory://team/statistics`, and `memory://insights/team-collaboration` all throw an MCP `ProtocolError` with `ProtocolErrorCode.ResourceNotFound` (`-32002`).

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
- `entriesByPeriod`, `decisionDensity`, `relationshipComplexity` (`totalRelationships`, `avgPerEntry` average edges per active entry, and `[0, 1]` linkage `density` share of active entries with ≥ 1 relationship), `activityTrend`, `causalMetrics`, `authors` (`{ author, count }[]`), `source: 'team'`, and `_meta.tokenEstimate` (matching `getStatistics('week')`)

**Usage:**

- Monitor team participation and activity patterns.
- Track the distribution of work across team members.

---

### `memory://insights/team-collaboration`

**Team Collaboration Matrix Sandbox**

Returns the pre-computed team relationship density matrix, surfacing cross-author interactions to help analyze team health without invoking computationally expensive relational queries.

**Contains:**

- `success`: `true`
- `matrix`: `{ totalAuthors, totalEntries, authorActivity, crossAuthorLinks, impactFactor }` mapping total author/entry counts, author entry/relationship metrics, and cross-author collaboration links
- `_meta`: `{ tokenEstimate }`


**Example Response:**

```json
{
  "success": true,
  "matrix": {
    "totalAuthors": 3,
    "totalEntries": 42,
    "authorActivity": [],
    "crossAuthorLinks": [],
    "impactFactor": []
  },
  "_meta": {
    "tokenEstimate": 45
  }
}
```


---



## Help Resources

Dynamic, pull-based references generated at runtime from live tool definitions — always in sync with the server's current configuration.

### `memory://help`

**Tool Group Index**

Lists all registered tool groups with descriptions and tool counts.

**Contains:**

- `totalTools`: Total number of tools across exposed groups under the active tool filter
- `totalGroups`: Number of exposed tool groups
- `groups[]`: Array of `{ name, description, toolCount, readOnly, tools, helpUri }` objects
- `staticTopics`: Supported static help topic slugs (`['gotchas', 'templates']`)
- `auditProfiles`: Supported concrete adversarial audit language slugs (`['typescript', 'python', 'powershell', 'go', 'rust']`)
- `auditHelpUri`: Template URI for language-specific audit checklists (`'memory://help/audit/{lang}'`)
- `hint`: Usage hint for drilling into `memory://help/{group}`, static topics (`gotchas`, `templates`), or `memory://help/audit/{lang}`
- `_meta.tokenEstimate`: Estimated token footprint of the payload

**Usage:**

- Discover server capabilities without reading `tools/list` (query parameters are rejected fail-closed across all `memory://help*` URIs).
- Filtered by `--tool-filter` — when `codemodeInternalFullAccess` is `true` (via `--codemode-internal-full-access` / `CODEMODE_INTERNAL_FULL_ACCESS=true`), `memory://help` exposes all tool groups so agents can discover the full `mj.*` sandbox API.

---

### `memory://help/{group}`

**Per-Group Tool Reference & Static Topics**

Detailed reference for a specific tool group, static help topic (`memory://help/gotchas`, `memory://help/templates`), or the multi-language audit overview (`memory://help/audit`).

**Contains:**

- **MIME Type:** `application/json` for tool groups (`{ group, description, toolCount, tools, helpContent?, _meta }`) and `memory://help/audit` (`{ topic: 'audit', description, languages[], hint, _meta }`); `text/markdown` for static-only topics (`gotchas`, `templates`), which return the Markdown string as the resource body.
- `description`, `toolCount`
- `tools[]`: Array of `{ name, title, description, parameters: [{ name, type, required, description? }], annotations: { readOnly, destructive, idempotent, openWorld, sensitive }, hasOutputSchema }` objects

**Usage:**

- Deep-dive into a group's capabilities, read field-notes (`memory://help/gotchas`), or inspect available audit language profiles (`memory://help/audit`). Query parameters are rejected fail-closed.
- Examples: `memory://help/github`, `memory://help/codemode`, `memory://help/io`, `memory://help/git`, `memory://help/gotchas`, `memory://help/templates`, `memory://help/audit`

---

### `memory://help/audit/{lang}`

**Language-Specific Adversarial Audit Checklists**

Returns a `text/markdown` checklist of `COMPLEXITY_OK`, Code Quality, Performance, Security, and Shift-Left graduation gates tailored to a specific programming language or shell runtime.

**Supported Languages & Aliases:**

- `typescript` (aliases: `ts`, `js`, `javascript`)
- `python` (aliases: `py`)
- `powershell` (aliases: `ps1`, `pwsh`)
- `go` (aliases: `golang`)
- `rust` (aliases: `rs`)

**Usage:**

- Read directly when auditing non-TypeScript or polyglot repositories alongside `adversarial-plan-review` / `adversarial-audit-{code-quality,security,performance}` (`language` parameter). Query parameters and unknown languages fail closed with `ProtocolError(InvalidParams)`.

---

### `memory://tools/available`

**Tools Catalog**

Returns a `text/markdown` catalog of all tools across all groups showing their `✅ enabled` or `❌ disabled` status under the active tool filter, along with `update_configuration` quick-reference examples for dynamically enabling or disabling groups at runtime.

**Usage:**

- Inspect the complete catalog of enabled and disabled tools in a single resource read.

---

## Template Resources

These resources require parameters in the URI.

### `memory://briefing/{+repo}`

**Dynamic Project Briefing**

- A targeted version of the session briefing for a specific registered repository (or `owner/repo`).
- Example: `memory://briefing/my-repo`
- **Fallback & Validation**: Wildcard `{+repo}` (`*`) is rejected with `InvalidParams`. When `PROJECT_REGISTRY` is configured and `{+repo}` does not match any registered project key, numeric project ID, or `defaultWorkspaceId`, the briefing fails closed with an unresolved-repository prompt guiding `list_projects` (`mj.admin.listProjects`) or `memory://briefing/default` rather than falling back to another project. When no registry is configured, `{+repo}` scopes `workspaceId` directly. Append `?pin_session=false` to preview a secondary repo without changing sticky session state.

**Usage:**

- Use when explicitly switching contexts in a multi-project setup via `PROJECT_REGISTRY`.
- Bypasses any auto-detection routing logic, ensuring you get the exact CI and issue context for the requested project.

### `memory://agent-context/{+repo}` / `memory://agent-id/{+repo}`

**Agent Context**

- Lightweight context (`text/yaml` MIME type) for mid-thread agent reorientation. Returns YAML fields (`Project`, `Project Number`, `Workspace ID`, `Instructions`, plus `Session Entries` link targets with graph degrees when `?session_id=<conversation-id>` is passed). Append `?pin_session=false` to inspect a secondary repo without changing sticky session state; wildcard `*` is rejected with `InvalidParams`.
- Example: `memory://agent-context/my-repo` or `memory://agent-context/my-repo?session_id=<conversation-id>&pin_session=false`

**Usage:**

- Use to reorient yourself on project identifiers and recent session entry IDs without pulling the full `memory://briefing` payload to save tokens.

### `memory://graph` / `memory://graph/{+repo}`

**14-Day Graph Neighborhood**

- Compact `text/markdown` snapshot of the repository's recent knowledge graph (defaults `?days=14&limit=15`, max 90 days / 100 edges): `## Nodes` (`#id`, `entryType`, `↔degree`, date, short label; previews fenced once as a block), `## Edges` (rendered with header summary `N edges (prioritized, newest first)`, driven by a workspace-scoped `UNION` over covering `idx_relationships_from_to_type` / `idx_relationships_to_from_type` so busy sibling workspaces never starve quieter workspaces, and ranked **Tier 0** open causal `blocked_by`/`caused` → **Tier 1** non-dual-narrative `resolved`/structural → **Tier 2** dual-`commit-narrative`, then newest first as `#from -type-> #to`), and `## Unlinked (Nd)` entry IDs.
- Example: `memory://graph/my-repo?days=14&limit=40` (unknown/duplicate query params and wildcard `*` fail closed with `InvalidParams`)

**Usage:**

- Read when jumping between git/journal/graph context or identifying recent orphan entries to link without pulling full entry bodies.

### `memory://projects/{number}/timeline`

**Project Timeline**

- Activity feed for a specific GitHub Project.
- Example: `memory://projects/1/timeline`

### `memory://commits/{project_number}`

**Project Commits**

- Recent commits for a specific GitHub Project (extracted from `session-summary` and `commit-narrative` entries' `auto_context`, returning `{ projectNumber, commits, metadata, enrichedCommits, count, _meta }`).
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

- Combined view of live Pull Request metadata and linked journal entries (`{ prNumber, prMetadata, entries, count, timelineNote, hint?, _meta: { tokenEstimate } }`).
- Example: `memory://prs/123/timeline`

**Response Fields:**

- `prMetadata`: Live PR metadata from GitHub API including title, state, draft status, mergedAt, closedAt, author, headBranch, and baseBranch.
- `timelineNote`: Human-readable PR status (e.g., "PR #67 is merged (merged)").
- `entries`: Journal entries linked to this PR.

### `memory://kanban/{project_number}` / `memory://kanban/{+repo}/{project_number}`

**Kanban Board Data**

- JSON representation of a GitHub Project board with columns and items.
- Example: `memory://kanban/5`



---

## Milestone Resources

### `memory://github/milestones` / `memory://github/milestones/{+repo}`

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

### `memory://milestones/{number}` / `memory://milestones/{+repo}/{number}`

**Milestone Detail**

- Full details for a specific milestone.
- Example: `memory://milestones/1`

**Contains:**

- `milestone`: Complete milestone metadata object (with `completionPercentage`, `openIssues`, and `closedIssues` nested inside the `milestone` object), alongside top-level `repository`, `hint`, and `_meta.tokenEstimate`
- `hint` (guidance to fetch issues for this milestone via `get_github_issues`)

**Usage:**

- Deep-dive into a specific milestone's progress.
- See which issues are blocking milestone completion.

---

## Alias Resources

To prevent errors when AI agents hallucinate URIs, the server dynamically registers **several alias resources** that seamlessly map back to their canonical counterparts. Note that all alias resources explicitly use the custom `memory://` scheme, strictly avoiding standard HTTP syntax for local orchestration:

| Alias URI | Mapped Canonical URI | Purpose |
| --- | --- | --- |
| `memory://journal/recent` | `memory://recent` | Safe fallback for recent entries |
| `memory://journal/briefing` | `memory://briefing` | Safe fallback for initial briefings |
| `memory://journal/repo-map` | `memory://repo-map` | Safe fallback for live repository maps |
| `memory://journal/graph` | `memory://graph` | Safe fallback for recent relationship neighborhoods |
| `memory://journal/agent-id` | `memory://agent-context` | Safe fallback for active-scope agent context |
| `memory://journal/agent-context` | `memory://agent-context` | Safe fallback for active-scope agent context |
| `memory://entries/recent` | `memory://recent` | Safe fallback for recent entries |
| `memory://status` | `memory://health` | Safe fallback for server health checks |
| `memory://server` | `memory://health` | Safe fallback for server health checks |
| `memory://tools` | `memory://help` | Safe fallback for tool group indexes |
| `memory://agent-id` | `memory://agent-context` | Safe fallback for active-scope agent context (resolves via active session/server workspace without pinning `'default'`; avoid bare URI in multi-repo setups and prefer `memory://agent-context/{+repo}`) |
| `memory://agent-id/{+repo}` | `memory://agent-context/{+repo}` | Dynamic repo-scoped fallback for `memory://agent-context/{+repo}` |
| `memory://agent-context` | `memory://agent-context` | Lightweight active-scope agent context (use `memory://agent-context/default` only to explicitly pin `'default'` scope) |

---

## Resource Subscriptions

Memory Journal supports MCP resource subscriptions (`resources/subscribe` and `resources/unsubscribe`) in **stateful** sessions (`stdio` and stateful HTTP). In `--stateless` HTTP mode, `resources.subscribe` and `resources.listChanged` capabilities are disabled and subscription requests fail closed with `ProtocolError(InvalidRequest)`.

### Validation & Capacity Bounds

- **URI validation (`validateResourceSubscription`)**: Rejects URIs exceeding `8,192` bytes, path traversal segments, unknown/duplicate query parameters (including fail-closed `?pin_session` on `memory://repo-map` and any query/fragment parameters on `memory://help*`), and unauthorized OAuth or Team RBAC targets before registering a subscription.
- **Bounded tracking (`SubscriptionManager`)**: Enforces `MAX_SUBSCRIPTIONS_PER_SESSION = 100`, `MAX_TRACKED_SESSIONS = 1,000`, and `MAX_TRACKED_URIS = 1,000` (returning `InvalidRequest` when limits are exceeded).

### Mutation Fan-Out & Coalescing

- **Microtask coalescing**: Rapid back-to-back mutations to the same URI within a single tick are coalesced into a single `notifications/resources/updated` notification.
- **O(1) alias & prefix-family matching**: Subscribing to canonical aliases (e.g., `memory://journal/recent`, `memory://status`, `memory://tools`) or prefix-family roots (`memory://briefing`, `memory://graph`, `memory://staleness`) automatically receives notifications when derived concrete resources (such as `memory://briefing/{+repo}` or `memory://graph/{+repo}`) are updated by mutating tools.

