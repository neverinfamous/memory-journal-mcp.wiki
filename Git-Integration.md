# Git Integration - Critical for AI Context Continuity

> [!TIP]
> **Value Proposition:** Memory Journal's deep Git integration anchors abstract AI conversations to tangible codebase reality. By embedding repository state, active branches, and commit histories into journal entries, AI agents gain immediate temporal and spatial awareness of your development lifecycle.

Seamlessly capture Git and GitHub context with every entry, empowering AI to instantly grasp the rich temporal and spatial history of your enterprise workflows.

---

## Overview

Memory Journal links Git/GitHub state to journal entries and exposes live repository inspection via `get_github_context`, `memory://briefing/{+repo}`, `memory://repo-map/{+repo}` (single-pass cached `git log` recency overlaid with live `entry_anchors` and `code-map.md` discovery), and `memory://agent-context/{+repo}`, providing **critical context** for AI to understand:

- **Which repository** and **branch** work was done in
- **What commit** was current at the time
- **What issues** were being addressed
- **Where** in the codebase you were working

**Why This Matters for AI:**

Without Git context, AI sees entries as isolated notes with no connection to your actual codebase state. With Git context, AI understands:

- **"This decision was made on the feature/auth branch"** (context about what you were building)
- **"This was right after commit abc123"** (temporal sequencing of work)
- **"This relates to GitHub issue #45"** (connects to broader project goals)

This transforms disconnected notes into a **spatiotemporal knowledge graph** of your development work.

---

## Explicit Context Capture

Modern versions of Memory Journal use **explicit context passing** by the AI agent. Agents must proactively supply context parameters when creating an entry.

### Required & Optional Parameters

```javascript
create_entry({
  content: "Fixed memory leak in connection pool",
  entry_type: "bug_fix",
  tags: ["database", "memory-leak"],
  project_number: 14,
  issue_number: 42, // Links to GitHub Issue #42
  pr_number: 43,    // Links to PR #43
  auto_context: JSON.stringify({ commits: ["abc1234"] }),
  impact_score: 0.5,
  trust_score: 1.0,
  validation_status: "passed"
});
```

**Captured context fields:**

- `project_number` - Links entry to a specific dynamically registered repository
- `issue_number` / `pr_number` - Links entry to GitHub issues or pull requests
- `workflow_run_id` - Links entry to a specific CI/CD workflow run
- `auto_context` - A JSON string tracking session commits (or an object when passed via Code Mode `mj.core.createEntry`)

---

## Git Information Captured

### Repository Details

**Repository name:**

```bash
git rev-parse --show-toplevel
```

**Output example:** `memory-journal-mcp`

**Use cases:**

- Identify which project entry belongs to
- Group entries by project
- Track multi-repo work

---

### Branch Information

**Current branch:**

```bash
git rev-parse --abbrev-ref HEAD
```

**Output example:** `main`, `feature/visualization`, `bugfix/locking`

**Use cases:**

- Track work by feature branch
- Correlate entries with PRs
- Sprint planning

---

### Commit Information

**Latest commit:**

```bash
git log -1 --format=%H,%s
```

**Output example:**

```
5ee4651ab3d, Add relationship visualization feature
```

**Use cases:**

- Link entries to specific commits
- Track code changes over time
- Find entry context in git history

---

### Commit References Parsing

Memory Journal actively parses commit messages to automatically extract and resolve issue references, bridging the gap between your code history and project management.

**Supported Formats:**

- `#N` (e.g., `#42`)
- `fixes #N`, `closes #N`, `resolves #N`
- `GH-N` (e.g., `GH-42`)
- `owner/repo#N` (e.g., `neverinfamous/memory-journal-mcp#42`)

When a commit contains these references, the `memory://commits/{project_number}/by-issue` resource aggregates them, allowing AI agents to instantly see which commits resolved which issues, along with any associated milestones.

---

## Git Tools Reference (`-G git`)

Memory Journal includes a dedicated `git` tool group (`src/handlers/tools/git.ts` and `src/handlers/tools/audit-trust.ts`) with deterministic Git history, commit intelligence, and audit-trust tools:

### 1. `get_commit_history`

Retrieve structured commit history with Conventional Commit parsing and trailer extraction (`Impact`, `Confidence`, `Trust`, `Validation`; `techDebtAudit` filters on those parsed trailers).

- **Parameters:**
  - `ref` (`string`, optional, default: `"HEAD"`): Git reference or range (e.g., `"HEAD~10..HEAD"`, `"main"`)
  - `path` (`string`, optional): Filter commits touching a specific file or directory path
  - `maxCount` (`number`, optional, default: `50`): Maximum number of commits to return
  - `since` (`string`, optional): Return commits after a specific date (`YYYY-MM-DD` or ISO timestamp)
  - `sortBy` (`'date' | 'impact'`, optional, default: `'date'`): Sort chronologically or by parsed `Impact` trailer score
  - `scope` (`string`, optional): Filter by Conventional Commit scope (e.g., `"auth"`, `"db"`)
  - `techDebtAudit` (`boolean`, optional): Filter for high-impact commits (>= 0.5) with low confidence/trust (`meta.trust ?? meta.confidence < 0.8`) or `validation === 'failed'`
  - `summary` (`boolean`, optional): Return compact summaries without commit bodies
  - `uncommitted` (`boolean`, optional): Include uncommitted working-tree status and diffstats (staged, unstaged, untracked) in `uncommitted`; omits commit history (`commits: []`) only when no history filters (`ref`, `maxCount`/`max_count`/`limit`, `since`, `sortBy`, `scope`, `techDebtAudit: true`) are provided
  - `repo` / `repo_name` / `workspace_id` / `workspaceId` / `project_number` / `cwd` (optional): Target a registered repository or explicit working directory

### 2. `search_commits`

Search commit messages and metadata across repository history.

- **Parameters:**
  - `query` (`string`, required): Substring or pattern to match in commit messages
  - `maxCount` (`number`, optional, default: `50`): Maximum number of matching commits
  - `sortBy` (`'date' | 'impact'`, optional, default: `'date'`): Sort order
  - `scope` (`string`, optional): Filter by Conventional Commit scope
  - `techDebtAudit` (`boolean`, optional): Filter for high-impact commits (>= 0.5) with low confidence/trust (`meta.trust ?? meta.confidence < 0.8`) or `validation === 'failed'`
  - `summary` (`boolean`, optional): Skip per-file diffstat computation for fast commit search queries
  - `repo` / `repo_name` / `workspace_id` / `workspaceId` / `project_number` / `cwd` (optional): Target a registered repository or explicit working directory

### 3. `get_release_info`

Inspect tag and release boundaries in the repository, returning `{ success: true, commits }` for the latest 10 commits at `ref`.

- **Parameters:**
  - `ref` (`string`, optional, default: `'HEAD'`): Specific tag or git ref to inspect
  - `repo` / `repo_name` / `workspace_id` / `workspaceId` / `project_number` / `cwd` (optional): Target a registered repository or explicit working directory

### 4. `get_unreleased_commits`

Return up to `maxCount` commits (default: `100`, max: `5000`) since the latest reachable Git tag (`git describe --tags --abbrev=0`) for changelog and release preparation (`{ success: true, changelog: { latestTag, commits, truncated } }`). When no Git tags exist in the repository, falls back to returning `latestTag: null` and up to `maxCount` recent commits.

- **Parameters:** Optional `{ maxCount, summary, repo, repo_name, workspace_id, workspaceId, project_number, cwd }` (all optional; `{}` uses defaults)

### 5. `analyze_commit_patterns`

Compute aggregate statistics over recent commit history, returning `{ success: true, analysis: { totalCommits, byType, byAuthor, breakingCount, totalInsertions, totalDeletions, totalImpact, byCategory } }`.

- **Parameters:**
  - `maxCount` / `max_count` / `limit` (`number`, optional, default: `50`): Number of recent commits to analyze
  - `repo` / `repo_name` / `workspace_id` / `workspaceId` / `project_number` / `cwd` (optional): Target a registered repository or explicit working directory

### 6. `check_entry_staleness`

Cross-reference a journal entry's review baseline (`max(entry timestamp, reviewed_at)` from Migration 034, where `reviewed_at` is stamped whenever an anchor transitions to `'valid'` including via `mark_anchors_stale`) and code anchors (`entry_anchors`, populated from explicit `anchors` or automatically extracted via `git show --name-only` for up to 25 unique file paths across up to 10 commit SHAs in `auto_context.commits`) against up to `500` subsequent Git commits (fail-closed `SEMANTIC_COMMIT_SCAN_CAP = 500` using `%cI` committer timestamps, ignoring non-semantic `docs`, `style`, and `chore(docs|badges)` commits and reverting `'stale'` back to `'valid'` when 0 semantic commits remain) to evaluate and persist anchor state transitions (`'pending'`, `'valid'`, `'stale'`, `'invalidated'`, `'unresolvable'`), returning `results: [{ anchorId, path, oldStatus, newStatus, commitsSince, isDeleted }]` (plus optional `impacted_entries: [{ entry_id, relationship_type, source_entry_id }]` capped at `10` when `include_downstream_impact: true`).

- **Parameters:**
  - `entry_id` / `entryId` (`number`, optional): Journal entry ID to evaluate (when omitted, scans anchored live non-archived entries in the workspace, prioritizing persisted `'stale'` and high-signal entries)
  - `workspace_id` / `workspaceId` (`string`, optional): Workspace identifier for multi-tenant isolation (default `agentHealing` heals matching/unset `repo`/`repo_name`/`repoName`/`repository` names, registered paths, and `owner/repo` slugs into `workspace_id`)
  - `project_number` / `projectNumber` (`number`, optional): Project number for workspace ID resolution when querying entries
  - `limit` (`number`, optional, `1`–`50`): Maximum anchored entries to scan when `entry_id` is omitted (defaults to `20` single-workspace / `8` multi-workspace; capped at `20` per workspace on wildcard `'*'` scans)
  - `include_invalidated` (`boolean`, optional, default: `false`): Canonical MCP parameter to include anchors already marked `'invalidated'` when re-checking staleness (`includeInvalidated` is also accepted by `CheckEntryStalenessParseSchema` for Code Mode / internal callers)
  - `include_downstream_impact` (`boolean`, optional, default: `false`): When `true` (`includeDownstreamImpact` alias also accepted; conflicting boolean values fail closed with `VALIDATION_ERROR`), attaches up to `10` active 1-hop downstream dependents (`impacted_entries: [{ entry_id, relationship_type, source_entry_id }]`) for entries carrying `stale`, `invalidated`, or `unresolvable` anchors
  - `session_id` (`string`, optional): Restrict staleness checks to entries recorded under a specific conversation session ID (must be passed explicitly; not auto-inherited from top-level `mj_execute_code` `session_id`)

### 7. `record_audit_run`

Persist a verified audit run in `audit_runs` (`write` OAuth scope; excluded under `readonly` / `-write` via `MUTATING_NON_EXEMPT_TOOLS`).

- **Parameters:** *(Direct MCP `.strict()` schemas require canonical `snake_case` or `camelCase` keys; short aliases `kind`, `scope`, `sha`, `commit`, and `passes` are Code Mode / internal normalizer aliases only.)*
  - `workspace_id` / `workspaceId` (`string`, required): Explicit registered workspace key in `projectRegistry` (rejects blank, `'*'`, or `'default'`)
  - `project_number` / `projectNumber` (`number`, required): Positive integer matching the registered project number
  - `audit_kind` / `auditKind` (`string`, required; Code Mode/internal alias: `kind`): Canonical slug (`/^[a-z][a-z0-9-]{1,63}$/`, e.g. `'code-quality'`, `'comments'`, `'performance'`, `'security'`, `'doc-audit'`)
  - `tier` (`'core' | 'supplementary' | 'domain'`, optional): Auto-inferred when omitted (`'core'` for the Big Four; `'supplementary'` or `'domain'` otherwise)
  - `scope_paths` / `scopePaths` (`string[]`, optional, default: `['*']`; Code Mode/internal alias: `scope`): Repo-relative POSIX paths covered by the run (up to `250` paths; rejects `..`, leading `/`, backslashes, drive letters, UNC prefixes, ADS colons, and control chars)
  - `head_sha` / `headSha` (`string`, required; Code Mode/internal aliases: `sha`, `commit`): `7`–`40` hex Git commit SHA audited by the run (verified and canonicalized to 40-char SHA via `git rev-parse --verify <sha>^{commit}` when a local repo path exists)
  - `pass_count` / `passCount` (`number`, required, `1`–`100`; Code Mode/internal alias: `passes`): Completed sequential audit passes
  - `outcome` (`'converged' | 'passed' | 'findings_open'`, required): Monotonic outcome (`converged` requires `pass_count >= 2` and `0` open findings; `passed` requires `pass_count >= 1` and `0` open findings; `findings_open` requires `>= 1` open finding)
  - `open_counts` / `openCounts` & `fixed_counts` / `fixedCounts` (`{ critical?, high?, moderate?, low? }`, optional): Finding counts (`fixed_counts` is telemetry-only and never penalized)
  - `entry_id` / `entryId` (`number`, optional): Active same-workspace journal entry ID (verified inside the `.immediate()` write transaction, returning an actionable same-workspace suggestion on mismatch)
  - `audited_at` / `auditedAt` (`string`, optional): ISO-8601 UTC timestamp (defaults to current time)
  - `model` (`string`, optional): Free-form model provenance (`1..128` printable single-line chars, e.g. `"<model>"` or `"<model> (<effort>)"`, Migration `038`) — pure auditability metadata with zero impact on deterministic trust scoring

### 8. `get_audit_trust`

Compute workspace-level or file-scoped (`paths`) audit-driven dynamic trust (`0.00–1.00`): `0.25` baseline + `0.55` Big Four (`0.1375` each across `code-quality`, `comments`, `performance`, `security`) + `0.20` supplementary/domain `audit_profile` (default `['doc-audit']`), with `0.00` hard cap on any open Critical finding. Uses a single-pass `501`-commit SHA-ancestry scan (`100% → 75% → 50% → 25% → 0%` across `0..4+` semantic commits since `head_sha`), backwards rename tracking, `git --no-optional-locks ls-tree -r --name-only -z <head_sha>` brand-new file guards, top-16 per-kind covering-run layering (so scoped runs never erase full-repo `['*']` baselines), and domain-path decay isolation (including per-project `audit_matchers` path-prefix scoping; e.g., `doc-audit` decays only on Markdown/wiki edits). Surfaces `by_audit_kind.*.latest_model` provenance across both `git` and `db_only` modes (falling back to `mode: 'db_only'` when no local Git working directory is available or over `networkTransport`).

- **Parameters:** Optional `{ workspace_id, workspaceId, project_number, projectNumber, paths }` (Code Mode/internal aliases: `repo`, `repo_name`; direct MCP `.strict()` schemas reject those short aliases; `workspace_id: '*'` is rejected fail-closed; `paths` accepts `1`–`500` repo-relative POSIX paths and enables `file_scores`).

### 9. `list_audit_runs`

List recorded `audit_runs` rows in reverse chronological order (`audited_at DESC, id DESC`) with total count and pagination.

- **Parameters:** Optional `{ workspace_id, workspaceId, project_number, projectNumber, audit_kind, auditKind, tier, outcome, model, limit, offset }` (Code Mode/internal aliases: `repo`, `repo_name`, `kind`; direct MCP `.strict()` schemas reject those short aliases; `workspace_id: '*'` lists runs across all workspaces; `limit` `1`–`500`, default `50`; `offset >= 0`, default `0`).

---

## GitHub Integration

### GitHub Management Capabilities

Memory Journal provides a **hybrid approach** to GitHub management, combining MCP server tools with agent-native `gh` CLI capabilities:

| Capability              | MCP Server                                                                       | Agent (gh CLI)                   |
| ----------------------- | -------------------------------------------------------------------------------- | -------------------------------- |
| **List issues/PRs**     | ✅ `get_github_issues`, `get_github_prs`                                         | ✅ `gh issue list`, `gh pr list` |
| **Get details**         | ✅ `get_github_issue`, `get_github_pr`                                           | ✅ `gh issue view`, `gh pr view` |
| **Repository context**  | ✅ `get_github_context`, `get_repo_insights`, `get_copilot_reviews`              | ✅ `gh repo view`                |
| **Kanban boards**       | ✅ `get_kanban_board`, `move_kanban_item`, `add_kanban_item`, `delete_kanban_item` | Limited                          |
| **Create issue**        | ✅ `create_github_issue_with_entry`                                              | ✅ `gh issue create`             |
| **Close issue**         | ✅ `close_github_issue_with_entry`                                               | ✅ `gh issue close`              |
| **Reopen/Update issue** | ❌                                                                               | ✅ `gh issue reopen/edit`        |
| **Comment on issue**    | ❌                                                                               | ✅ `gh issue comment`            |
| **Create PR**           | ❌                                                                               | ✅ `gh pr create`                |
| **Merge/close PR**      | ❌                                                                               | ✅ `gh pr merge/close`           |
| **Milestones**          | ✅ `get_github_milestones`, `get/create/update/delete_github_milestone`          | ✅ `gh api`                      |
| **Releases**            | ❌                                                                               | ✅ `gh release create`           |
| **Project management**  | ✅ `create_github_project` (create & link v2 board)                              | ✅ `gh project` (edit/delete)   |

#### Why This Design?

The MCP server focuses on **value-added features** that integrate journal entries with GitHub:

1. **Kanban Integration** - View and move items on GitHub Project boards with journal linking
2. **Milestone Tracking** - Full CRUD for milestones with completion percentages and progress tracking
3. **Timeline Resources** - `memory://issues/{n}/entries`, `memory://prs/{n}/timeline`
4. **Context Linking** - Journal entries automatically linked to issues, PRs, workflow runs
5. **Relationship Visualization** - Mermaid diagrams for entry relationship graphs (`visualize_relationships`, `team_visualize_relationships`), plus structured Kanban and CI/CD tracking resources (`memory://kanban/{project_number}`, `memory://actions/recent`)

Issue create and close are MCP tools (`create_github_issue_with_entry`, `close_github_issue_with_entry`) that also write journal entries. Pull request create, merge, and close, and issue reopen or comment, are `gh` CLI operations.

#### Example: Full Issue Lifecycle with Journal Linking

```bash
# 1. Create issue AND link to journal + project + milestone (all in one)
create_github_issue_with_entry({
  title: "Add OAuth support",
  body: "Description...",
  tags: ["oauth", "security"],
  project_number: 5,       // Optional if repo is dynamically registered or DEFAULT_PROJECT_NUMBER is set
  milestone_number: 2      // Optional: assign to milestone
})

# 2. Agent links work to journal (with quality telemetry scores)
create_entry({
  content: "Scoped OAuth support requirements for issue #42",
  entry_type: "planning",
  issue_number: 42,
  tags: ["oauth", "security"],
  impact_score: 0.5,
  trust_score: 1.0,
  validation_status: "passed"
})

# 2b. Agent logs implementation progress in journal
create_entry({
  content: "Started implementing OAuth support...",
  entry_type: "feature_implementation",
  issue_number: 42,
  tags: ["oauth", "security"],
  impact_score: 0.5,
  trust_score: 1.0,
  validation_status: "passed"
});

# 3. Move item on Kanban board via MCP
move_kanban_item({ project_number: 5, item_id: "PVTI_...", target_status: "In Progress" })

# 4. Work continues, more journal entries...

# 5. Close issue via gh CLI
gh issue close 42 --comment "Implemented in #43"

# 6. Document resolution in journal
create_entry({
  content: "OAuth implementation complete - shipped in PR #43",
  entry_type: "feature_implementation",
  significance_type: "milestone",
  issue_number: 42,
  pr_number: 43,
  impact_score: 0.5,
  trust_score: 1.0,
  validation_status: "passed"
});
```

This workflow ensures complete audit trail with minimal friction - each tool does what it does best.

### GitHub API (`@octokit/rest` + `@octokit/graphql`) & `simple-git`

The MCP server uses `@octokit/rest` and `@octokit/graphql` authenticated via `GITHUB_TOKEN` (requiring `repo` and `project` / `read:project` scopes) alongside `simple-git` for local repository inspection, with a bounded LRU cache (5-minute TTL for API queries, 10-minute TTL for repository traffic/insights, and 30-second TTL for rate-limit status).

Agents can also use the `gh` CLI directly in terminal workflows alongside the server's `GITHUB_TOKEN`-authenticated Octokit REST/GraphQL tools.

**Installation:**

```bash
# macOS
brew install gh

# Windows
winget install GitHub.cli

# Linux
sudo apt install gh
```

**Authentication:**

```bash
gh auth login
```

**Captured data (`get_github_context`):**

- `repoName`, `branch`, `commit`, and `remoteUrl` (`remoteUrl` is inline-fenced, and non-canonical `repoName`/`branch`/`commit` values are fenced via `fenceNonCanonicalRefOrKey`)
- `issues`: flat array of up to 10 `{ number, title, url, state, milestone: { number, title } | null }` objects (with remote `title` and `milestone.title` wrapped in per-response 128-bit nonce `<untrusted_remote_content_<32-hex>>` tags, falling back to `<untrusted_remote_content>` outside an MCP request context)
- `pullRequests`: flat array of up to 10 `{ number, title, url, state, headRef? }` objects (with remote `title` and `headRef` wrapped in per-response 128-bit nonce `<untrusted_remote_content_<32-hex>>` tags, falling back to `<untrusted_remote_content>` outside an MCP request context)
- `issueCount` and `prCount` (returns empty arrays and `0` counts if GitHub API inspection is unavailable)

---

### `get_github_context` Output (`{ repoName, branch, commit, remoteUrl, issues, pullRequests, issueCount, prCount }`)

```json
{
  "repoName": "memory-journal-mcp",
  "branch": "main",
  "commit": "5ee4651ab3d",
  "remoteUrl": "https://github.com/neverinfamous/memory-journal-mcp.git",
  "issues": [
    {
      "number": 15,
      "title": "Add visual relationship mapping",
      "url": "https://github.com/neverinfamous/memory-journal-mcp/issues/15",
      "state": "OPEN"
    },
    {
      "number": 14,
      "title": "Database locking under concurrent updates",
      "url": "https://github.com/neverinfamous/memory-journal-mcp/issues/14",
      "state": "OPEN"
    }
  ],
  "pullRequests": [
    {
      "number": 21,
      "title": "GitHub Issues & Pull Requests Integration",
      "url": "https://github.com/neverinfamous/memory-journal-mcp/pull/21",
      "state": "OPEN"
    }
  ],
  "issueCount": 2,
  "prCount": 1
}
```

**Issues Section in `memory://github/status`:**

```json
{
  "issues": {
    "openCount": 2,
    "items": [
      {
        "number": 15,
        "title": "Add visual relationship mapping"
      },
      {
        "number": 14,
        "title": "Database locking under concurrent updates"
      }
    ]
  }
}
```

---

## GitHub Pull Requests

### Explicit PR Linking & Live Inspection

Memory Journal links journal entries to Pull Requests via explicit parameters on `create_entry` and exposes live PR state via `get_github_prs`, `get_github_pr`, `get_github_context`, and `memory://github/status` (`pullRequests: { openCount, items }`).

**Explicit PR linking on `create_entry`:**

- Pass `pr_number`, `pr_url`, and `pr_status` (`'draft' | 'open' | 'merged' | 'closed'`) (on `create_entry`, only `issue_url` is auto-resolved locally from `projectRegistry` / git remote + `GITHUB_HOST`; pass `pr_url` explicitly)
- Query PR-linked entries via `search_entries({ pr_number: 456, pr_status: "open" })` or `memory://prs/{n}/timeline`

```javascript
create_entry({
  content: "Implemented code review feedback - refactored auth service",
  entry_type: "code_review",
  tags: ["code-review", "refactoring", "auth"],
  pr_number: 456, // Link to PR #456
  pr_url: "https://github.com/owner/repo/pull/456", // Optional explicit PR URL
  pr_status: "open",
  impact_score: 0.5,
  trust_score: 1.0,
  validation_status: "passed"
});
```

**Inspected PR data (`get_github_pr` / `memory://github/status`):**

- PR number, title, and URL
- PR `state` (`'OPEN' | 'CLOSED' | 'MERGED'`) and `draft` (`boolean`) on `get_github_pr`
- Author and lifecycle timestamps (`createdAt`, `updatedAt`, `mergedAt`, `closedAt`), plus Copilot review summaries via `get_copilot_reviews`
- Open PR count and summary items (`pullRequests: { openCount, items }`)

**PR Section in `memory://github/status`:**

```json
{
  "pullRequests": {
    "openCount": 1,
    "items": [
      {
        "number": 21,
        "title": "GitHub Issues & Pull Requests Integration",
        "state": "OPEN"
      }
    ]
  }
}
```

**Smart Caching (Bounded 1,000-entry / 50MB LRU Cache):**

- Issues, PRs, Milestones, Workflow runs, and Kanban boards: 5 minute TTL (auto-invalidated on mutations)
- Repository traffic & insights: 10 minute TTL
- Rate-limit status: 30 second TTL

---

## GitHub Actions

### Workflow Linking & CI Status in `memory://github/status`

Memory Journal links journal entries to GitHub Actions runs via explicit parameters (`workflow_run_id`, `workflow_name`, `workflow_status`) and reports live branch CI status in `memory://github/status` (`ci: { status, latestRun }`), `memory://actions/recent`, and `memory://briefing`.

**Live CI inspection (`memory://github/status`):**

- Fetches recent workflow runs for the repository
- Computes overall CI status (`passing`, `failing`, `pending`, `cancelled`, `unknown`)
- Surfaces `latestRun` metadata in `ci: { status, latestRun }`

**Explicit workflow linking on `create_entry`:**

```javascript
create_entry({
  content: "Fixed flaky test - mocked external API calls",
  entry_type: "bug_fix",
  tags: ["testing", "ci", "flaky-tests"],
  workflow_run_id: 12345678,
  workflow_name: "CI Tests",
  workflow_status: "completed",
  impact_score: 0.5,
  trust_score: 1.0,
  validation_status: "passed"
});
```

**Captured workflow data:**

- Run ID (`workflow_run_id`)
- Workflow name (`workflow_name`)
- Workflow status (`workflow_status`: `'queued' | 'in_progress' | 'completed'`)
- Conclusion (`success`, `failure`, `cancelled`, etc. in live CI status)
- Commit SHA, branch, and run URL

**CI Status in `memory://github/status`:**

```json
{
  "ci": {
    "status": "passing",
    "latestRun": {
      "name": "CI Tests",
      "conclusion": "success",
      "headSha": "abc1234"
    }
  }
}
```

**CI Status Values:**

- `passing` - Latest completed workflow run succeeded (`conclusion === 'success'`)
- `failing` - Latest completed workflow run failed (`conclusion === 'failure'`)
- `pending` - No completed run is available and at least one run is still queued or in progress. If any completed run exists, status follows that run's conclusion.
- `cancelled` - Latest completed workflow run was cancelled (`conclusion === 'cancelled'`)
- `unknown` - Unable to determine status (no runs, API unavailable, or another conclusion such as `neutral`, `skipped`, or `timed_out`)

---

## GitHub Actions Resources

### Overview

MCP resources `memory://actions/recent` and `memory://actions/recent/{+repo}` expose recent CI/CD workflow-linked journal entries and GitHub Actions activity as first-class queryable data, enabling AI to inspect CI health directly.

### `memory://actions/recent` & `memory://actions/recent/{+repo}`

**Returns:** The latest workflow runs from the GitHub API when a token is available. It falls back to local workflow-linked journal entries only for the unscoped URI (`memory://actions/recent`). The `{repo}` form (`memory://actions/recent/{+repo}`) errors instead of falling back.

**Example Request:**

```
memory://actions/recent
memory://actions/recent/memory-journal-mcp
```

**Example Response:**

```json
{
  "entries": [
    {
      "id": 108,
      "entryType": "bug_fix",
      "content": "Fixed flaky test - mocked external API calls",
      "timestamp": "2026-03-05T10:00:00Z",
      "workflowRunId": 12345678,
      "workflowName": "CI Tests",
      "workflowStatus": "completed"
    }
  ],
  "count": 1,
  "source": "database",
  "_meta": {
    "tokenEstimate": 150
  }
}
```

---

## Context Bundle & Agent Context

### `memory://agent-context/{+repo}` (alias: `memory://agent-id` / `memory://agent-id/{+repo}`)

**Returns:** Lightweight context for mid-thread agent reorientation as YAML. Append `?session_id=<id>` after context compaction to list up to 10 recent session entries with link degrees, or `?pin_session=false` to inspect another repo without changing sticky session scope.

**Why Use This?**
During long threads, agents may lose their `project_number` or workspace details. Querying `memory://briefing` uses too many tokens. `memory://agent-context/{+repo}` is a low-token alternative that returns only the essential routing parameters.

**Output:**
```yaml
Project: memory-journal-mcp
Project Number: 14
Workspace ID: custom-workspace-id
Instructions: Use your Conversation ID as the session_id for all tool calls.
```

**Use cases:**

- Quick reorientation mid-session
- Retrieve your current `project_number` and `workspace_id`
- Remind yourself of the active session rules

---

### `memory://briefing`

Get comprehensive project context as compact Markdown (`text/markdown`, via `memory://briefing` or `memory://briefing/{+repo}`), or structured JSON via `memory://github/status` / `get_github_context`.

**Usage:**

Read the `memory://briefing` resource from your MCP client, or invoke it programmatically.

**Output (`memory://briefing` Markdown table):**

```markdown
| Context | Details |
|---------|---------|
| **GitHub** | **neverinfamous/memory-journal-mcp**<br>main<br>✅ [CI Tests](https://github.com/neverinfamous/memory-journal-mcp/actions/runs/123) |
| **Tracking** | Issues: 2 open<br>PRs: 1 open<br>MS: v1.0 (75%) |
| **Journal** | 128 entries · Team: 42<br>Latest: #128 (technical_achievement): Implemented check_entry_staleness... |
| **Assurance** | 0.86 (4/4 Big4 · 1/1 Supp · 3 drifted files) |
| **Git History** | Velocity (10): 2 high · 8 low<br>Recent: a1187e82 feat: add staleness check →#128 |

> **Directive:** Context ingested. Await explicit user instruction before execution.
```

**Structured JSON (`memory://github/status`):**

```json
{
  "status": "ok",
  "repository": "neverinfamous/memory-journal-mcp",
  "branch": "main",
  "commit": "a1187e8",
  "ci": {
    "status": "passing",
    "latestRun": {
      "name": "CI Tests",
      "conclusion": "success",
      "headSha": "a1187e8"
    }
  },
  "issues": {
    "openCount": 2,
    "items": [
      { "number": 42, "title": "Add OAuth support" }
    ]
  },
  "pullRequests": {
    "openCount": 1,
    "items": [
      { "number": 43, "title": "feat: OAuth integration", "state": "OPEN" }
    ]
  },
  "kanbanSummary": {
    "Todo": 3,
    "In Progress": 1,
    "Done": 18
  },
  "milestones": {
    "openCount": 1,
    "items": [
      {
        "number": 1,
        "title": "v1.0",
        "state": "open",
        "dueOn": "2026-04-01T00:00:00Z",
        "openIssues": 2,
        "closedIssues": 8,
        "completionPercentage": 80
      }
    ]
  },
  "_meta": {
    "tokenEstimate": 180
  }
}
```

> [!NOTE]
> **`get_github_context` vs `memory://github/status`:** When calling the `get_github_context` tool directly (accepting `{ owner?, repo?, workspace_id?, project_number? }`), it returns `{ repoName, branch, commit, remoteUrl, issues, pullRequests, issueCount, prCount }` (plus optional `degraded` / `warning` fields on partial fetch failures), whereas `memory://github/status` additionally aggregates `ci`, `kanbanSummary`, and `milestones` (and includes `failures` only when `status` is `"degraded"` or `"failed"`).

**Use cases:**

- Provide context to AI assistant
- Start new chat with project state
- Debugging with environment details

---

## GitHub & CI Workflow Prompts

| Prompt | Description |
| :--- | :--- |
| **`commit`** | Guided validation + atomic commit workflow via `memory-journal-mcp commit` (with optional `--journal` entry & `auto_context`). |
| **`quickcommit`** | Fast-path commit workflow (`--validation none`) for docs, config, Markdown, or pre-verified changes. |
| **`pr-summary`** | Generate a comprehensive pull request description from journal entries and Git history. |
| **`code-review-prep`** | Prepare context, linked journal decisions, and verification notes ahead of code review. |
| **`pr-retrospective`** | Summarize lessons learned, review feedback, and architectural outcomes after a PR merges. |
| **`actions-failure-digest`** | Analyze recent CI/CD failures from GitHub Actions (`memory://actions/recent` / `memory://github/status`) and correlate with journal history. |
| **`issue-commander`** | Orchestrate GitHub issue triage, investigation, and resolution with journal entry linking (`create_github_issue_with_entry`, `close_github_issue_with_entry`). |
| **`pr-commander`** | Manage pull request review, Copilot review triage (`get_copilot_reviews`), CI checks, and journal timeline documentation (`memory://prs/{n}/timeline`). |
| **`project-status-summary`** | Generate an executive status report for a GitHub Project (`project_number`). |
| **`project-milestone-tracker`** | Track milestone completion progress and blockers across a GitHub Project (`project_number`). |

---

## Execution

### Git Inspection vs Entry Creation

Live Git and GitHub inspection is performed by `get_github_context`, `memory://briefing/{+repo}`, and `memory://agent-context/{+repo}`. `create_entry` does not snapshot the repo on its own. If `auto_context.commits` contains valid SHAs and no explicit `anchors` were passed, it runs `git show --name-only` (up to 10 commits, 25 files) to fill `entry_anchors` (`auto_context` may be a JSON string, or an object in Code Mode):

```typescript
// Live inspection in GitHubIntegration (used by get_github_context & briefing resources)
async function getRepoContext(repoPath?: string): Promise<ProjectContext> {
  // Inspects repository name, current branch, commit hash/message, and remote URL
}
```

**Benefits:**

- `create_entry` does not snapshot the repo on its own. `git show --name-only` runs only to fill `entry_anchors` from valid `auto_context.commits` when no explicit `anchors` were passed
- Graceful fallback when not in a Git repo
- Fast on-demand inspection via `get_github_context` and briefing resources

---

## Error Handling

### Graceful Degradation

**Not in Git repository:**

If `get_github_context` or `memory://briefing` is invoked outside a Git repository, Git fields gracefully degrade to `null` or empty values without throwing unhandled errors.

**`gh` CLI / `GITHUB_TOKEN` not configured:**

If GitHub authentication is unavailable, issue and PR lists degrade gracefully while local journal operations continue uninterrupted.

---

## Performance Considerations

### Git Inspection Timing (`get_github_context` / `memory://briefing`)

| Operation                | Typical Time |
| ------------------------ | ------------ |
| `git rev-parse` (repo)   | 5-10ms       |
| `git rev-parse` (branch) | 5-10ms       |
| `git log -1` (commit)    | 10-20ms      |
| GitHub API / `gh` calls  | 100-500ms    |
| **Total local git (uncached)** | **20-40ms** |
| **Total with GitHub API (uncached)** | **120-540ms** |

**Impact on entry creation:**

- `create_entry` does not snapshot the repo on its own. If `auto_context.commits` contains valid SHAs and no explicit `anchors` were passed, it runs `git show --name-only` (up to 10 commits, 25 files) to fill `entry_anchors`
- `auto_context` is passed explicitly as a JSON string (or object in Code Mode)

---

### Optimization Tips

**1. Omit `auto_context` for personal entries:**

```javascript
create_entry({
  content: "Personal thought...",
  is_personal: true,
  // omit auto_context,
  impact_score: 0.5,
  trust_score: 1.0,
  validation_status: "passed"
});
```

**2. Batch entry creation:**

- Use `batch_create_entries` when recording multiple entries at once

**3. Omit `issue_number` to skip local `issue_url` resolution:**

```javascript
create_entry({
  content: "Test entry",
  // Omitting issue_number skips local issue_url resolution from projectRegistry / git remote + GITHUB_HOST
});
```

---

## Use Cases

### Feature Development

**Track work by branch:**

```javascript
create_entry({
  content: "Implemented relationship visualization with Mermaid diagrams",
  entry_type: "technical_achievement",
  tags: ["visualization", "mermaid", "feature"],
  auto_context: JSON.stringify({ commits: ["a3b5c7d"] }),
  impact_score: 0.5,
  trust_score: 1.0,
  validation_status: "passed"
});
// auto_context.commits auto-populates entry_anchors (up to 25 modified file paths via git show --name-only)
```

**Later, filter entries by repository/workspace or search content:**

```javascript
search_entries({ query: "visualization", workspace_id: "memory-journal-mcp" });
```

---

### Bug Tracking

**Link entries to commits:**

```javascript
create_entry({
  content: "Fixed database locking by using single connection transactions",
  entry_type: "bug_fix",
  tags: ["database", "concurrency", "fix"],
  auto_context: JSON.stringify({ commits: ["a3b5c7d"] }),
  impact_score: 0.5,
  trust_score: 1.0,
  validation_status: "passed"
});
// Populates entry_anchors from commit a3b5c7d (up to 25 modified file paths via git show --name-only)
```

**Later, find the code change:**

```bash
git show a3b5c7d
```

---

### Sprint Retrospectives

**Generate context bundle:**

Read the `memory://briefing` MCP resource from your client.

**Shows:**

- What branch you were on during sprint
- What commits were made
- What issues were addressed
- Working directory

---

## Troubleshooting

### Git Context Not Captured

**Check:**

- Are you in a Git repository?
- Is Git installed and in PATH?
- Do you have read access to `.git` directory?

**Test:**

```bash
git rev-parse --show-toplevel
```

**Fix:**

- Initialize Git: `git init`
- Install Git if missing
- Check file permissions

---

### GitHub Issues Not Showing

**Check:**

- Is `GITHUB_TOKEN` configured with `repo` and `project` / `read:project` scopes (or `gh` CLI authenticated for manual terminal usage)?
- Are you authenticated?
- Does repo have issues enabled?

**Test:**

```bash
gh issue list
```

**Fix:**

```bash
# Configure GITHUB_TOKEN for the MCP server (with repo and project/read:project scopes)
export GITHUB_TOKEN="your_token_here"  # Linux/macOS
$env:GITHUB_TOKEN="your_token_here"  # Windows PowerShell

# Optional: authenticate standalone terminal `gh` CLI (does not authenticate the MCP server)
gh auth login
```

---

### GitHub Pull Requests Not Showing

**Check:**

- Is `GITHUB_TOKEN` environment variable set?
- Does repo have PRs enabled?
- Are you on a branch with an open PR?

**Test:**

```bash
# Check token
echo $GITHUB_TOKEN  # Linux/macOS
echo $env:GITHUB_TOKEN  # Windows PowerShell

# List PRs via CLI
gh pr list
```

**Fix:**

```bash
# Set GITHUB_TOKEN
export GITHUB_TOKEN="your_token_here"  # Linux/macOS
$env:GITHUB_TOKEN="your_token_here"  # Windows PowerShell

# Optional: authenticate standalone terminal `gh` CLI (MCP server uses GITHUB_TOKEN only)
gh auth login
```

**Token Scopes Required:**

- `repo` - Access repositories, issues, PRs, milestones, and workflow runs (`project` / `read:project` for GitHub Projects v2 Kanban boards)
- `read:org` - Read organization data (optional, for org repos)

---

### Slow Git Operations

**Symptoms:**

- `get_github_context` or `memory://briefing` takes >1 second
- Context inspection feels sluggish

**Solutions:**

- Omit `issue_number` (or supply `issue_url` explicitly) on `create_entry` to skip local git remote inspection via `resolveIssueUrl` (note: `issue_url` resolution is local via `projectRegistry` / git remote + `GITHUB_HOST`, with no external GitHub API calls)
- Reduce briefing counts (`--briefing-issues 0`, `--briefing-prs 0`, `--briefing-workflows 0`)
- Check Git repository size (large repos are slower to inspect)
- Verify `GITHUB_TOKEN` is set for `@octokit/rest` and `@octokit/graphql` (backed by a 5-minute API / 10-minute traffic LRU cache) and `simple-git` local repository inspection

---

## Security & Privacy

### What's NOT Captured

- File contents
- Uncommitted changes
- Credentials
- Remote repository data
- Other users' information

### What IS Captured

- Repository metadata (name, path)
- Branch name
- Commit hash + message (already public if pushed)
- Working directory path
- GitHub issue metadata (already public)
- GitHub PR metadata (already public - title, status, author)

### Data Storage

All Git context stored locally in SQLite:

```sql
auto_context TEXT  -- JSON string in memory_journal table
```

**No external transmission:** Everything stays on your machine.

### Transport & Lock Safety

- **HTTP `networkTransport` CWD suppression:** Over HTTP transports (`networkTransport === true`), ambient `process.cwd()` fallback is suppressed across Git helpers; local Git probes run only for explicitly registered `projectRegistry` repository paths (and `get_audit_trust` falls back to `mode: 'db_only'` when no registered path exists).
- **Read-only `--no-optional-locks` probes:** Read-only briefing, repo-map, and audit-trust Git commands pass `--no-optional-locks` before the subcommand so concurrent inspection never contends on `.git/index.lock`.

---

## Advanced Usage

### Custom Context Parsing

The `auto_context` column stores caller-supplied structured metadata (such as linked commit SHAs passed by `memory-journal-mcp commit --journal` / `commit.ts` or an agent) as a JSON string, or `null` if omitted when creating the entry:

```javascript
// Get entry with caller-supplied auto_context
const { entry } = await get_entry_by_id({ entry_id: 42 });

// entry.autoContext is returned as a raw JSON string (or null if omitted):
// '{"commits":["abc1234"],"branch":"feature/visualization"}'
const parsed = entry.autoContext ? JSON.parse(entry.autoContext) : null;
```

**Parse for analysis:**

- Correlate entries with commit SHAs recorded by `memory-journal-mcp commit --journal` / `commit.ts`
- Filter or group entries by caller-supplied metadata
- Track session commits over time

---

### Context-Based Search

Search for entries from specific branches:

```javascript
search_entries({ query: "visualization", workspace_id: "memory-journal-mcp" });
```

Search for entries from specific repos:

```javascript
search_entries({ query: "visualization", workspace_id: "memory-journal-mcp" });
// Note: workspace_id filters by repository/workspace; auto_context.commits populates entry_anchors (up to 25 modified files via git show --name-only)
```

---

## Best Practices

**1. Enable for project work:**

```javascript
create_entry({
  content: "...",
  is_personal: false,
  auto_context: JSON.stringify({ commits: ["abc1234"] }),
  impact_score: 0.5,
  trust_score: 1.0,
  validation_status: "passed"
});
```

**2. Disable for personal thoughts:**

```javascript
create_entry({
  content: "...",
  is_personal: true,
  impact_score: 0.5,
  trust_score: 1.0,
  validation_status: "passed"
});
```

**3. Use context bundles for AI:**

Use the `load-briefing` MCP prompt (or read `memory://briefing/{+repo}`).

Then share with AI for better context.

**4. Link entries to commits:**
Include commit hashes in entry content when relevant. For `agent-friction` entries, link same-workspace fixes directly via `memory-journal-mcp commit --journal --relate <id>:resolved`; for cross-workspace or host-config fixes (since `linkEntries` enforces same-workspace and same-project endpoints), log a brief resolution note in the friction entry's own `(workspace_id, project_number)` (see [CLI](CLI#commit) and [Automations](Automations)).

---

**Next:** Explore [Semantic Search](Semantic-Search) or [Examples](Examples).
