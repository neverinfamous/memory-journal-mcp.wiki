# Git Integration - Critical for AI Context Continuity

> [!TIP]
> **Value Proposition:** Memory Journal's deep Git integration anchors abstract AI conversations to tangible codebase reality. By embedding repository state, active branches, and commit histories into journal entries, AI agents gain immediate temporal and spatial awareness of your development lifecycle.

Seamlessly capture Git and GitHub context with every entry, empowering AI to instantly grasp the rich temporal and spatial history of your enterprise workflows.

---

## Overview

Memory Journal links Git/GitHub state to journal entries and exposes live repository inspection via `get_github_context`, `memory://briefing/{repo}`, and `memory://agent-context/{repo}`, providing **critical context** for AI to understand:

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
- `owner/repo#N` (e.g., `neverinfamous/adamic#42`)

When a commit contains these references, the `memory://commits/{project_number}/by-issue` resource aggregates them, allowing AI agents to instantly see which commits resolved which issues, along with any associated milestones.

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
| **Milestones**          | ✅ `get/create/update/delete_github_milestone`                                   | ✅ `gh api`                      |
| **Releases**            | ❌                                                                               | ✅ `gh release create`           |
| **Project management**  | ❌                                                                               | ✅ `gh project`                  |

#### Why This Design?

The MCP server focuses on **value-added features** that integrate journal entries with GitHub:

1. **Kanban Integration** - View and move items on GitHub Project boards with journal linking
2. **Milestone Tracking** - Full CRUD for milestones with completion percentages and progress tracking
3. **Timeline Resources** - `memory://issues/{n}/entries`, `memory://prs/{n}/timeline`
4. **Context Linking** - Journal entries automatically linked to issues, PRs, workflow runs
5. **Visualization** - Mermaid diagrams for Kanban and CI/CD workflows

Standard GitHub mutations (create/close/merge) are handled by **gh CLI**, which agents can invoke directly via `run_command`. This avoids duplicating functionality and keeps the MCP server focused on its unique value proposition.

#### Example: Full Issue Lifecycle with Journal Linking

```bash
# 1. Create issue AND link to journal + project + milestone (all in one)
create_github_issue_with_entry({
  title: "Add OAuth support",
  body: "Description...",
  tags: ["oauth", "security"],
  project_number: 5,       // Optional if repo is dynamically registered or DEFAULT_PROJECT_NUMBER is set
  milestone_number: 2,     // Optional: assign to milestone
  impact_score: 0.5,
  trust_score: 1.0,
  validation_status: "passed"
})

# 2. Agent links work to journal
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

### GitHub CLI (`gh`)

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

**Captured data:**

- Issue numbers
- Issue titles
- Issue states (OPEN/CLOSED)
- Recent issues only (limit 5)

---

### GitHub Context Example

```json
{
  "githubIssues": {
    "count": 2,
    "recentIssues": [
      {
        "number": 15,
        "title": "Add visual relationship mapping",
        "state": "CLOSED"
      },
      {
        "number": 14,
        "title": "Database locking under concurrent updates",
        "state": "CLOSED"
      }
    ]
  }
}
```

---

## GitHub Pull Requests

### Auto-Detection & Linking

Memory Journal automatically captures Pull Request context and allows linking entries to PRs.

**Auto-detection:**

- Detects current PR from your branch
- Captures PR title, status, and metadata
- Shows recent open PRs in context

**Manual linking:**

```javascript
create_entry({
  content: "Implemented code review feedback - refactored auth service",
  entry_type: "code_review",
  tags: ["code-review", "refactoring", "auth"],
  pr_number: 456, // Link to PR #456
  pr_status: "open",
  impact_score: 0.5,
  trust_score: 1.0,
  validation_status: "passed"
});
```

**Captured PR data:**

- PR number
- PR title
- PR state (draft/open/merged/closed)
- Linked issues
- Author, reviewers
- Creation date
- File changes

**PR Context Example:**

```json
{
  "currentPr": {
    "number": 21,
    "title": "GitHub Issues & Pull Requests Integration",
    "state": "OPEN",
    "author": "neverinfamous",
    "createdAt": "2025-10-28T10:30:00Z",
    "draft": false
  },
  "githubPullRequests": {
    "count": 3,
    "recentPrs": [
      {
        "number": 21,
        "title": "GitHub Issues & Pull Requests Integration",
        "state": "OPEN"
      },
      {
        "number": 20,
        "title": "Add semantic search optimization",
        "state": "MERGED"
      }
    ]
  }
}
```

**Branch Name Auto-Detection:**

If your branch is associated with a PR, it's automatically detected:

- Any branch with an open PR is matched against active PRs via the GitHub API
- Any branch with open PR → Auto-detects and links

**Smart Caching (Bounded 1,000-entry / 50MB LRU Cache):**

- Issues, PRs, Milestones, Workflow runs, and Kanban boards: 5 minute TTL (auto-invalidated on mutations)
- Repository traffic & insights: 10 minute TTL
- Rate-limit status: 30 second TTL

- Issues: 15 minute TTL
- PRs: 5 minute TTL
- Workflow runs: 5 minute TTL
- Reduces API calls by 80%+

---

## GitHub Actions

### CI Status in Context Bundle

Memory Journal automatically captures GitHub Actions workflow run status and includes it in the context bundle.

**Auto-detection:**

- Fetches recent workflow runs for current branch
- Computes overall CI status (`passing`, `failing`, `pending`, `unknown`)
- Includes last 5 workflow runs in context

**Manual linking:**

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

- Run ID
- Workflow name
- Status (queued, in_progress, completed)
- Conclusion (success, failure, cancelled, etc.)
- Trigger event (push, pull_request, workflow_dispatch)
- Commit SHA and branch
- URLs to logs and details

**CI Status Context Example:**

```json
{
  "ciStatus": "passing",
  "githubWorkflowRuns": [
    {
      "id": 12345678,
      "name": "CI Tests",
      "headBranch": "main",
      "headSha": "abc123",
      "status": "completed",
      "conclusion": "success",
      "event": "push",
      "runNumber": 42,
      "htmlUrl": "https://github.com/owner/repo/actions/runs/12345678"
    }
  ]
}
```

**CI Status Values:**

- `passing` - All recent workflow runs succeeded
- `failing` - At least one recent workflow run failed
- `pending` - Workflow runs are in progress or queued
- `cancelled` - Latest workflow was cancelled
- `unknown` - No recent workflow runs found

---

## GitHub Actions Resources

### Overview

MCP resources `memory://actions/recent` and `memory://actions/recent/{+repo}` expose recent CI/CD workflow-linked journal entries and GitHub Actions activity as first-class queryable data, enabling AI to inspect CI health directly.

### `memory://actions/recent` & `memory://actions/recent/{+repo}`

**Returns:** JSON with recent workflow-linked entries and CI metadata.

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

### `memory://agent-context/{repo}` (alias: `memory://agent-id` / `memory://agent-id/{repo}`)

**Returns:** Lightweight context for mid-thread agent reorientation as YAML.

**Why Use This?**
During long threads, agents may lose their `project_number` or workspace details. Querying `memory://briefing` uses too many tokens. `memory://agent-context/{repo}` is a low-token alternative that returns only the essential routing parameters.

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

Get comprehensive project context as compact Markdown (`text/markdown`, via `memory://briefing` or `memory://briefing/{repo}`), or structured JSON via `memory://github/status` / `get_github_context`.

**Usage:**

Read the `memory://briefing` resource from your MCP client, or invoke it programmatically.

**Output:**

```json
{
  "repoName": "memory-journal-mcp",
  "repoPath": "C:\\Users\\chris\\Desktop\\memory-journal-mcp",
  "branch": "phase3-issues-prs-integration",
  "lastCommit": {
    "hash": "a1187e8",
    "message": "Update README and DOCKER_README with GitHub Issues & PRs"
  },
  "githubIssues": {
    "count": 2,
    "recentIssues": [...]
  },
  "currentPr": {
    "number": 21,
    "title": "GitHub Issues & Pull Requests Integration",
    "state": "OPEN",
    "author": "neverinfamous"
  },
  "githubPullRequests": {
    "count": 3,
    "recentPrs": [...]
  },
  "milestones": [],
  "workflowRuns": [],
  "entries": [],
  "summaries": [],
  "cwd": "C:\\Users\\chris\\Desktop\\memory-journal-mcp",
  "timestamp": "2025-10-28T16:45:30.123456"
}
```

**Use cases:**

- Provide context to AI assistant
- Start new chat with project state
- Debugging with environment details

---

## Execution

### Git Inspection vs Entry Creation

Live Git and GitHub inspection is performed by `get_github_context`, `memory://briefing/{repo}`, and `memory://agent-context/{repo}` (whereas `create_entry` does not spawn `git` subprocesses directly, instead accepting `auto_context` as a JSON string—or an object in Code Mode):

```typescript
// Live inspection in GitHubIntegration (used by get_github_context & briefing resources)
async function getRepoContext(repoPath?: string): Promise<ProjectContext> {
  // Inspects repository name, current branch, commit hash/message, and remote URL
}
```

**Benefits:**

- Entry creation remains sub-10ms without blocking on shell subprocesses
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
| **Total (uncached)**     | **50-100ms** |

**Impact on entry creation:**

- `create_entry` does not spawn `git` subprocesses (~5-10ms execution)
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

**3. Omit issue/PR URL resolution for fast test entries:**

```javascript
create_entry({
  content: "Test entry",
  // Omitting issue_number / pr_number skips external GitHub URL resolution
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
// Captures: branch = "feature/visualization"
```

**Later, find all entries from that branch:**

```javascript
search_entries({ query: "feature/visualization" });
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
// Captures: commit = "a3b5c7d, Fix database locking issues"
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

- Is `gh` CLI installed?
- Are you authenticated?
- Does repo have issues enabled?

**Test:**

```bash
gh issue list
```

**Fix:**

```bash
# Install gh CLI
brew install gh  # macOS
winget install GitHub.cli  # Windows

# Authenticate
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

# Or authenticate with gh CLI (fallback)
gh auth login
```

**Token Scopes Required:**

- `repo` - Access repositories
- `read:org` - Read organization data (optional, for org repos)

---

### Slow Git Operations

**Symptoms:**

- `get_github_context` or `memory://briefing` takes >1 second
- Context inspection feels sluggish

**Solutions:**

- Omit `issue_number` / `pr_number` on `create_entry` when offline to skip URL resolution
- Reduce briefing counts (`--briefing-issues 0`, `--briefing-prs 0`, `--briefing-workflows 0`)
- Check Git repository size (large repos are slower to inspect)
- Verify `GITHUB_TOKEN` is set to avoid slower `gh` CLI fallbacks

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

---

## Advanced Usage

### Custom Context Parsing

The `auto_context` field contains JSON:

```javascript
// Get entry with context
get_entry_by_id({ entry_id: 42 })

// auto_context field:
{
  "repo_name": "...",
  "branch": "...",
  "last_commit": { ... },
  ...
}
```

**Parse for analysis:**

- Group entries by repository
- Filter by branch
- Track commits over time

---

### Context-Based Search

Search for entries from specific branches:

```javascript
search_entries({ query: "feature/visualization" });
```

Search for entries from specific repos:

```javascript
search_entries({ query: "memory-journal-mcp" });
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

Use the `load-briefing` MCP prompt (or read `memory://briefing/{repo}`).

Then share with AI for better context.

**4. Link entries to commits:**
Include commit hashes in entry content when relevant.

---

**Next:** Explore [Semantic Search](Semantic-Search) or [Examples](Examples).
