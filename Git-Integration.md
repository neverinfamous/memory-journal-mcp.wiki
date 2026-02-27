# Git Integration - Critical for AI Context Continuity

Auto-capture Git and GitHub context with every entry, enabling AI to understand the temporal and spatial context of your work.

---

## Overview

Memory Journal automatically captures Git/GitHub state when creating entries, providing **critical context** for AI to understand:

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

## Auto-Context Capture

### Enabled by Default

```javascript
create_entry({
  content: "Fixed memory leak in connection pool",
  entry_type: "bug_fix",
  tags: ["database", "memory-leak"],
  // auto_context: true (default)
});
```

**Captured automatically:**

```json
{
  "repo_name": "memory-journal-mcp",
  "repo_path": "C:\\Users\\chris\\Desktop\\memory-journal-mcp",
  "branch": "main",
  "last_commit": {
    "hash": "5ee4651",
    "message": "Add relationship visualization feature"
  },
  "cwd": "C:\\Users\\chris\\Desktop\\memory-journal-mcp",
  "timestamp": "2025-10-04T16:45:30.123456"
}
```

---

## Disabling Auto-Context

### For Single Entry

```javascript
create_entry({
  content: "Personal reflection...",
  auto_context: false, // Skip Git operations
});
```

### When to Disable

- Personal entries outside projects
- Performance-critical operations
- Not in a Git repository
- Git commands are slow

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

## GitHub Integration

### GitHub Management Capabilities

Memory Journal provides a **hybrid approach** to GitHub management, combining MCP server tools with agent-native `gh` CLI capabilities:

| Capability              | MCP Server                                     | Agent (gh CLI)                   |
| ----------------------- | ---------------------------------------------- | -------------------------------- |
| **List issues/PRs**     | ✅ `get_github_issues`, `get_github_prs`       | ✅ `gh issue list`, `gh pr list` |
| **Get details**         | ✅ `get_github_issue`, `get_github_pr`         | ✅ `gh issue view`, `gh pr view` |
| **Repository context**  | ✅ `get_github_context`                        | ✅ `gh repo view`                |
| **Kanban boards**       | ✅ `get_kanban_board`, `move_kanban_item`      | Limited                          |
| **Create issue**        | ✅ `create_github_issue_with_entry` **NEW**    | ✅ `gh issue create`             |
| **Close issue**         | ✅ `close_github_issue_with_entry` **NEW**     | ✅ `gh issue close`              |
| **Reopen/Update issue** | ❌                                             | ✅ `gh issue reopen/edit`        |
| **Comment on issue**    | ❌                                             | ✅ `gh issue comment`            |
| **Create PR**           | ❌                                             | ✅ `gh pr create`                |
| **Merge/close PR**      | ❌                                             | ✅ `gh pr merge/close`           |
| **Milestones**          | ✅ `get/create/update/delete_github_milestone` | ✅ `gh api`                      |
| **Releases**            | ❌                                             | ✅ `gh release create`           |
| **Project management**  | ❌                                             | ✅ `gh project`                  |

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
  project_number: 5,       // Optional if DEFAULT_PROJECT_NUMBER is set
  milestone_number: 2      // Optional: assign to milestone
})

# 2. Agent links work to journal
create_entry({
  content: "Started implementing OAuth support...",
  entry_type: "development_note",
  issue_number: 42,
  tags: ["oauth", "security"]
})

# 3. Move item on Kanban board via MCP
move_kanban_item({ project_number: 5, item_id: "PVTI_...", target_status: "In Progress" })

# 4. Work continues, more journal entries...

# 5. Close issue via gh CLI
gh issue close 42 --comment "Implemented in #43"

# 6. Document resolution in journal
create_entry({
  content: "OAuth implementation complete - shipped in PR #43",
  entry_type: "milestone",
  issue_number: 42,
  pr_number: 43
})
```

This workflow ensures complete audit trail with minimal friction - each tool does what it does best.

### GitHub CLI (`gh`)

Memory Journal can capture GitHub issues if `gh` CLI is installed.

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
  "github_issues": {
    "count": 2,
    "recent_issues": [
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

## GitHub Pull Requests (v2.0.0)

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
  entry_type: "development_note",
  tags: ["code-review", "refactoring", "auth"],
  pr_number: 456, // Link to PR #456
  pr_status: "open",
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
  "current_pr": {
    "number": 21,
    "title": "GitHub Issues & Pull Requests Integration",
    "state": "OPEN",
    "author": "neverinfamous",
    "created_at": "2025-10-28T10:30:00Z",
    "draft": false
  },
  "github_pull_requests": {
    "count": 3,
    "recent_prs": [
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

- `feature/pr-123` → Links to PR #123
- Any branch with open PR → Auto-detects and links

**Smart Caching:**

- Issues: 15 minute TTL
- PRs: 5 minute TTL
- Workflow runs: 5 minute TTL
- Reduces API calls by 80%+

---

## GitHub Actions (v2.1.0)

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
  "ci_status": "passing",
  "github_workflow_runs": [
    {
      "id": 12345678,
      "name": "CI Tests",
      "head_branch": "main",
      "head_sha": "abc123",
      "status": "completed",
      "conclusion": "success",
      "event": "push",
      "run_number": 42,
      "html_url": "https://github.com/owner/repo/actions/runs/12345678"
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

## GitHub Actions Resources (v2.1.0)

### Overview

Five new MCP resources expose GitHub Actions as first-class queryable data, enabling AI to "see" CI health directly.

### `memory://graph/actions`

**Returns:** Mermaid diagram visualizing the CI/CD narrative flow.

**Purpose:** Generate a visual graph showing how commits, workflow runs, failures, journal entries, and deployments connect in a narrative:

```
Commit → Workflow Run → Failure → Investigation Entry → Fix Commit → Success → Deployment
```

**Query Parameters:**

- `branch` - Filter by branch name
- `workflow` - Filter by workflow name
- `limit` - Max workflow runs to consider (default: 15)

**Example Request:**

```
memory://graph/actions?branch=main&limit=10
```

**Node Types:**

- **Commits** (hexagon) - Git commits that triggered workflows
- **Pull Requests** (stadium) - PRs associated with runs
- **Workflow Runs** (rectangle) - With status icons (✅/❌/🔄)
- **Failed Jobs** (parallelogram) - Individual failed jobs
- **Journal Entries** (rectangle) - Investigation/debugging entries
- **Deployments** (stadium) - Successful deployment runs

**Edge Types:**

- `-->` triggers (commit → run, run → deployment)
- `-->|failure|` run has failed job
- `-.->|investigates|` entry investigates failure
- `==>|fixes|` entry leads to fix commit

**Color Coding:**

- Commits: Light green (#E8F5E9)
- Successful runs: Green (#C8E6C9)
- Failed runs: Red (#FFCDD2)
- Pending runs: Yellow (#FFF9C4)
- Failed jobs: Dark red (#EF9A9A)
- Journal entries: Blue (#BBDEFB)
- Deployments: Teal (#B2DFDB)
- Pull Requests: Purple (#E1BEE7)

See [Visualization Wiki](Visualization#the-memorygraphactions-resource) for complete documentation.

### `memory://actions/recent`

**Returns:** JSON with recent workflow runs and CI status.

**Query Parameters:**

- `branch` - Filter by branch name
- `workflow` - Filter by workflow name (case-insensitive)
- `commit` - Filter by commit SHA
- `pr` - Filter by PR number
- `limit` - Max results (default: 10)

**Example Request:**

```
memory://actions/recent?branch=main&workflow=CI&limit=5
```

**Example Response:**

```json
{
  "repository": "owner/repo",
  "ci_status": "passing",
  "run_count": 5,
  "runs": [
    {
      "id": 12345678,
      "name": "CI",
      "status": "completed",
      "conclusion": "success",
      "head_branch": "main",
      "head_sha": "abc1234",
      "event": "push",
      "created_at": "2025-11-26T10:00:00Z",
      "html_url": "https://github.com/owner/repo/actions/runs/12345678"
    }
  ],
  "related_journal_entries": []
}
```

### `memory://actions/workflows/{workflow_name}/timeline`

**Returns:** Markdown timeline blending workflow runs, journal entries, and PR events for a specific workflow.

**Example:** `memory://actions/workflows/CI/timeline`

**Output:**

```markdown
# Workflow Timeline: CI

**Repository:** owner/repo  
**CI Status:** passing  
_15 events_

---

## 2025-11-26

### ✅ Workflow Run - 10:00

**Status:** completed (success)  
**Branch:** main  
**Commit:** abc1234  
**Trigger:** push

### 📝 Journal Entry #42 - 09:45

**Type:** development_note  
Fixed flaky test in CI pipeline...
```

### `memory://actions/branches/{branch}/timeline`

**Returns:** Markdown timeline for a specific branch including workflow runs, journal entries, and PR lifecycle events.

**Example:** `memory://actions/branches/main/timeline`

**Includes:**

- Workflow runs filtered by branch
- Journal entries with matching branch in project_context
- PR events (created, merged, closed) if branch has associated PR

### `memory://actions/commits/{sha}/timeline`

**Returns:** Markdown timeline for a specific commit SHA.

**Example:** `memory://actions/commits/abc1234def5678/timeline`

**Includes:**

- Workflow runs for the specific commit
- Journal entries referencing the commit

**Note:** Requires full commit SHA (short SHAs may not return results from GitHub API).

---

## Context Bundle Prompt

### `get-context-bundle`

Get comprehensive project context as JSON.

**Usage:**

```
/get-context-bundle include_git:true
```

**Output:**

```json
{
  "repo_name": "memory-journal-mcp",
  "repo_path": "C:\\Users\\chris\\Desktop\\memory-journal-mcp",
  "branch": "phase3-issues-prs-integration",
  "last_commit": {
    "hash": "a1187e8",
    "message": "Update README and DOCKER_README with v2.0.0 GitHub Issues & PRs"
  },
  "github_issues": {
    "count": 2,
    "recent_issues": [...]
  },
  "current_pr": {
    "number": 21,
    "title": "GitHub Issues & Pull Requests Integration",
    "state": "OPEN",
    "author": "neverinfamous"
  },
  "github_pull_requests": {
    "count": 3,
    "recent_prs": [...]
  },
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

### Git Command Execution

Git operations run synchronously via `child_process` to capture context:

```typescript
import { execSync } from "child_process";

function getGitContext(): GitContext | null {
  try {
    const repoName = execSync("git rev-parse --show-toplevel", {
      encoding: "utf-8",
      stdio: ["pipe", "pipe", "pipe"],
    }).trim();

    const branch = execSync("git rev-parse --abbrev-ref HEAD", {
      encoding: "utf-8",
      stdio: ["pipe", "pipe", "pipe"],
    }).trim();

    return { repoName, branch };
  } catch {
    return null; // Not in a Git repository
  }
}
```

**Benefits:**

- Simple and reliable
- Graceful failure when not in a Git repo
- Fast execution (Git commands complete in milliseconds)

---

## Error Handling

### Graceful Degradation

**Not in Git repository:**

```typescript
try {
  const gitContext = getGitContext();
} catch {
  // Continue without Git context
  const gitContext = null;
}
```

**`gh` CLI not installed:**

```typescript
try {
  const issues = execSync("gh issue list --json number,title,state", {
    encoding: "utf-8",
  });
} catch {
  // Continue without GitHub issues
  const issues = null;
}
```

**Result:** Entry still created, just without Git context.

---

## Performance Considerations

### Git Command Timing

| Command                  | Typical Time |
| ------------------------ | ------------ |
| `git rev-parse` (repo)   | 5-10ms       |
| `git rev-parse` (branch) | 5-10ms       |
| `git log -1` (commit)    | 10-20ms      |
| `gh issue list`          | 100-500ms    |
| **Total**                | **50-100ms** |

**Impact on entry creation:**

- Without auto_context: 5-10ms
- With auto_context: 50-100ms

---

### Optimization Tips

**1. Disable for personal entries:**

```javascript
create_entry({
  content: "Personal thought...",
  is_personal: true,
  auto_context: false, // Skip Git
});
```

**2. Batch entry creation:**

- Git context is per-entry
- Consider creating fewer, more detailed entries

**3. Use `create_entry_minimal` for testing:**

```javascript
create_entry_minimal({
  content: "Test entry",
  // No Git operations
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
  auto_context: true,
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
  auto_context: true,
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

```
/get-context-bundle
```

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

### GitHub Pull Requests Not Showing (v2.0.0)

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

- Entry creation takes >1 second
- UI feels sluggish

**Solutions:**

- Disable auto_context: `auto_context: false`
- Use `create_entry_minimal` for testing
- Check Git repository size (large repos are slower)
- Disable `gh` issue capture (slowest operation)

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
  auto_context: true, // Project work
});
```

**2. Disable for personal thoughts:**

```javascript
create_entry({
  content: "...",
  is_personal: true,
  auto_context: false, // Personal reflection
});
```

**3. Use context bundles for AI:**

```
/get-context-bundle
```

Then share with AI for better context.

**4. Link entries to commits:**
Include commit hashes in entry content when relevant.

---

**Next:** Explore [Semantic Search](Semantic-Search) or [Examples](Examples).
