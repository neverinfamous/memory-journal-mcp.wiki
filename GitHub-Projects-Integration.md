# GitHub Projects Integration Guide

> [!TIP]
> **Value Proposition:** By deeply integrating with GitHub Projects, Memory Journal elevates AI context from code-level minutiae to strategic business goals. AI agents can seamlessly orchestrate Kanban boards, triage cross-repository issues, and track milestone velocity directly from the context window.

## Overview

Elevate your AI's understanding with seamless GitHub Projects integration. Go beyond individual repository state and bring high-level business goals directly into the context window. This enables AI to understand:

- **What projects** you're working on across multiple repositories
- **What project items** (issues, PRs) are currently active
- **Project milestones** and sprint goals
- **Team coordination** through organization-level projects

**Why This Matters for AI:** GitHub Projects represent high-level work organization. By connecting journal entries to projects, AI understands not just _what code_ you're writing, but _what business goals_ you're working toward.

## Features

### 🔍 **Project Registry Resolution (`resolveProjectContext`)**

Memory Journal resolves repository and project routing via the Project Registry (`resolveProjectContext`):

- Dynamically registered projects map repository names (`repoName`), paths, and `project_number` values automatically
- When creating entries or querying GitHub tools, passing `project_number` (or `repo`) routes directly to the registered repository and GitHub Project v2 board
- Backward compatible — all project fields on journal entries (`project_number`, `project_owner`) are optional and nullable

### 📋 **Kanban Summary in `memory://github/status`**

The `memory://github/status` resource includes a live `kanbanSummary` alongside repository, issue, PR, and CI status:

- Column-level item counts (`kanbanSummary`) for instant sprint triage
- Full board items, status columns, and item IDs via `get_kanban_board` or `memory://kanban/{n}`
- Direct linking between journal entries, issues, PRs, and project boards

### 🔗 **Entry-Project Linking**

Associate journal entries with specific GitHub Projects and repository items:

- **Explicit linking** - Specify `project_number`, `issue_number`, or `pr_number` on `create_entry`
- **Registry-backed resolution** - `resolveProjectContext` resolves repository owner/name from `project_number`
- **Backward compatible** - All project fields are optional and nullable

### 🔎 **Project-Based Search**

Filter journal entries by project:

- `search_entries` - Full-text search with project filtering
- `search_by_date_range` - Date range queries with project filter
- `semantic_search` - Semantic vector search with `project_number` parameter
- `get_entry_by_id` - Retrieve entries with full project information

### 📋 **Kanban Board Integration**

View and manage GitHub Projects v2 as Kanban boards:

- **`create_github_project`** - Create a new GitHub Project v2 (Kanban board) from scratch or copy a template Board layout (`template_project_number`)
- **`get_kanban_board`** - View project items grouped by Status columns
- **`move_kanban_item`** - Move items between Status columns
- **`add_kanban_item`** - Add a new item to the Kanban board
- **`delete_kanban_item`** - Remove an item from the Kanban board
- **`memory://kanban/{n}`** (and `memory://kanban/{+repo}/{n}`) - Access Kanban data as MCP resource (cached for 5 minutes with automatic invalidation on item mutations; strips item `body` fields for token efficiency)

### ⚡ **Additional Capabilities**

- **GitHub Actions Integration** - Workflow run tracking and CI status
- **GraphQL API** - Native integration for all Projects v2 operations
- **Auto-Healed Parameter Aliases** - `create_github_issue_with_entry`'s input schema normalizes `journal_content` -> `entry_content`, while the Code Mode / arg-interception pipeline (`applyGithubAndBackupInterceptions` & `convertKeysToSnakeCase`) converts camelCase keys to snake_case and normalizes `repo_name` / `repoName` / `repository` -> `repo` (plus `owner/repo` slug splitting), `text` / `message` / `description` -> `body` (on `create_github_issue_with_entry`), `name` / `text` / `message` -> `title`, `short_description` -> `description`, and `template_project` / `template` -> `template_project_number` (on `create_github_project`), `text` / `message` -> `title` (on milestone creates/updates), `text` / `message` -> `comment` and `description` -> `resolution_notes` (on `close_github_issue_with_entry`), `keep` -> `state` (on `get_github_issues`, `get_github_prs`, `get_github_milestones`), `keep` / `path` -> `project_number` (on `get_kanban_board`), `keep` -> `item_id` and `path` -> `target_status` (on `move_kanban_item`), `keep` -> `issue_number` (on `add_kanban_item`), `keep` -> `item_id` (on `delete_kanban_item`), `keep` -> `milestone_number` (on singular milestone tools), `issue` / `issue_id` -> `issue_number`, `pr` / `pr_id` / `pull_number` / `pull_request_id` -> `pr_number`, `milestone_id` -> `milestone_number`, and `mode: "summary" | "full"` -> `summary_only: true | false`

## Configuration

### Authentication

GitHub Projects integration supports multiple authentication methods:

#### Option 1: GitHub Personal Access Token (Recommended)

Set the `GITHUB_TOKEN` environment variable:

**Linux/macOS:**

```bash
export GITHUB_TOKEN="ghp_your_token_here"
# Projects can be dynamically registered via the `memory-journal-mcp project create` CLI command or the Code Mode `mj.admin.registerProject` method, which auto-routes issues and Kanban boards.
```

**Windows PowerShell:**

```powershell
$env:GITHUB_TOKEN="ghp_your_token_here"
```

**Windows Command Prompt:**

```cmd
set GITHUB_TOKEN=ghp_your_token_here
```

**Required Scopes:**

- `repo` - Access to repositories
- `read:project` or `project` - Access to GitHub Projects v2 (GraphQL API)

**Create a Token:**

1. Go to GitHub Settings → Developer settings → Personal access tokens → Tokens (classic)
2. Click "Generate new token (classic)"
3. Select scopes: `repo` and `project` (includes `read:project`)
4. Generate and copy the token
5. Set as environment variable

**Important:** GitHub Projects v2 uses GraphQL API. The old REST API endpoints have been deprecated (return HTTP 410). Ensure your token has `read:project` or `project` scope.

#### Option 2: GitHub CLI Fallback

For manual terminal workflows outside the MCP server (which uses `@octokit/graphql` authenticated via `GITHUB_TOKEN`), agents can also use the GitHub CLI (`gh`):

```bash
# Authenticate with gh CLI
gh auth login

# Verify authentication
gh auth status
```

#### Option 3: No Authentication (Graceful Degradation)

Without `GITHUB_TOKEN`, journal tools still work. GitHub project, issue, and Kanban calls return errors, and `memory://github/status` reports `degraded` or `failed`.

## Usage

### Creating Entries with Project Links

#### Automatic Project Detection

When `project_number` is omitted on `create_entry`, the server automatically resolves `project_number` from `workspace_id` / `projectRegistry`, CWD matching in `projectRegistry`, sticky session context, or an owned `DEFAULT_PROJECT_NUMBER` — write paths never infer scope from prose content or tags (whereas `auto_context.commits` auto-populates `entry_anchors` with up to 25 modified file paths across up to 10 commit SHAs via `git show --name-only`):
 
 ```javascript
 create_entry({
   content:
     "Completed initial implementation of GitHub Projects integration",
   entry_type: "technical_achievement",
   tags: ["github-projects", "integration"],
   impact_score: 0.8,
   trust_score: 0.9,
   validation_status: "passed",
   relationships: [{ targetId: 10, relationType: "implements" }],
   workspace_id: "memory-journal-mcp",
   project_number: 1, // Explicitly provide project number
   auto_context: JSON.stringify({ commits: ["abc1234"] }) // Provide session commits
 });
 ```
 
 **Result:** Entry explicitly linked to the GitHub Project #1.

#### Manual Project Linking

Explicitly specify project information:

```javascript
create_entry({
  content: "Working on issue #42 in memory-journal-mcp project",
  entry_type: "bug_fix",
  tags: ["bug-fix"],
  impact_score: 0.5,
  trust_score: 0.6,
  validation_status: "passed",
  project_number: 1,
});
```

#### Quick Entry with Project

> [!NOTE]
> To link a quick entry to a project, pass `project_number` to `create_entry`:

```javascript
create_entry({
  content: "Quick note about project progress",
  project_number: 1,
});
```

### Searching by Project

#### Full-Text Search with Project Filter

```javascript
search_entries({
  query: "authentication",
  project_number: 1,
  limit: 10,
});
```

#### Date Range with Project Filter

```javascript
search_by_date_range({
  start_date: "2025-10-01",
  end_date: "2025-10-31",
  project_number: 1,
  tags: ["milestone"],
});
```

#### Retrieve Entry with Project Info

```javascript
get_entry_by_id({
  entry_id: 42,
  include_relationships: true,
});
```

**Response includes:**

```json
{
  "entry": {
    "id": 42,
    "content": "...",
    "projectNumber": 1,
    "projectOwner": "neverinfamous"
  },
  "relationships": [],
  "importance": 0.72,
  "importanceBreakdown": {
    "significance": 0.24,
    "relationships": 0,
    "causal": 0,
    "recency": 0.15,
    "trustModifier": 1.8
  }
}
```

## Context Bundle Structure

When requested via `get_github_context` (which inspects your active or dynamically registered repository), the response returns live repository, issue, and pull request context:
 
 ```json
 {
   "repoName": "memory-journal-mcp",
   "branch": "main",
   "commit": "abc12345",
   "remoteUrl": "https://github.com/neverinfamous/memory-journal-mcp.git",
   "issues": [],
   "pullRequests": [],
   "issueCount": 0,
   "prCount": 0
 }
 ```

## Database Schema

GitHub Projects integration adds new columns to the `memory_journal` table:

```sql
-- GitHub Projects integration
project_number INTEGER,        -- GitHub Project number
project_owner TEXT,            -- GitHub Project owner (user or org)
```

**Indexes:**

```sql
CREATE INDEX idx_memory_journal_ws_proj_recent ON memory_journal(workspace_id, project_number, timestamp DESC, id DESC) WHERE deleted_at IS NULL;
CREATE INDEX idx_memory_journal_project_recent ON memory_journal(project_number, timestamp DESC, id DESC) WHERE deleted_at IS NULL AND project_number IS NOT NULL;
```

**Migration:**

- Automatic migration on server startup
- Backward compatible with existing databases
- All fields are nullable (no breaking changes)

## API Integration

### GitHub GraphQL API (Projects v2)

Memory Journal uses the **GitHub GraphQL API** for all Projects v2 operations. The legacy REST API v3 endpoints for GitHub Projects have been deprecated by GitHub (return HTTP 410).

**Authentication:**

```json
{
  "Accept": "application/vnd.github+json",
  "Authorization": "Bearer YOUR_TOKEN"
}
```

**Required Token Scopes:**

- `repo` - Repository access
- `read:project` or `project` - GitHub Projects v2 access

> [!NOTE]
> All GitHub Projects v2 queries use `@octokit/graphql` directly inside the MCP server, while repository/issue/PR/milestone/workflow queries use `@octokit/rest` and local repository inspection uses `simple-git` (backed by a 5-minute API / 10-minute traffic LRU cache). See [GitHub's Projects v2 API documentation](https://docs.github.com/en/issues/planning-and-tracking-with-projects/automating-your-project/using-the-api-to-manage-projects) for details.

### GitHub & Project Workflow Prompts

- **`project-status-summary`**: Generate a comprehensive status report for a GitHub Project (`project_number`).
- **`project-milestone-tracker`**: Track milestone progress, completion percentages, and remaining work (`project_number`).
- **`actions-failure-digest`**: Analyze recent GitHub Actions CI failures and correlate with journal history.
- **`issue-commander`**: Triage, investigate, and resolve GitHub issues with automatic journal linking.
- **`pr-commander`**: Orchestrate pull request reviews, Copilot review triage, and PR timeline logging.

## Error Handling

### Timeout Protection

All `memory://github/status` context and Kanban queries use a 10-second `AbortController` timeout (`status: "ok" | "degraded" | "failed"`, `failures: ["context" | "kanban"]`). Timeouts prevent blocking and ensure fast, predictable response times.

### Rate Limiting

Memory Journal respects GitHub API rate limits:

- **Authenticated**: 5,000 requests/hour
- **Unauthenticated**: 60 requests/hour

### Graceful Degradation

If GitHub Projects features fail:

1. Error is logged to `stderr`
2. Context includes error message
3. Entry creation continues normally
4. No data loss or corruption

**Example error in context:**

```json
{
  "status": "degraded", "failures": ["kanban"]
}
```

## Troubleshooting

### No Projects Detected

**Symptom:** Context doesn't include GitHub Projects information

**Possible causes:**

1. Not in a Git repository
2. Remote URL doesn't point to GitHub
3. User has no GitHub Projects
4. Authentication failed

**Solutions:**

```bash
# Verify Git remote
git remote -v

# Check authentication
gh auth status

# Verify GITHUB_TOKEN
echo $GITHUB_TOKEN  # Linux/macOS
echo $env:GITHUB_TOKEN  # Windows PowerShell
```

### API Rate Limiting

**Symptom:** `memory://github/status` returns `status: "degraded"` with entries in the `failures` array (e.g., `failures: ["kanban"]`), or tool calls report rate-limit exhaustion.

**Solutions:**

1. Use Personal Access Token (higher rate limit)
2. Wait for rate limit reset
3. Reduce frequency of operations

### Permission Errors

**Symptom:** API returns 403 or 404 errors

**Solutions:**

1. Verify token has `repo` and `project` scopes
2. Check if projects are public/private
3. Ensure correct repository owner

### Slow Performance

**Symptom:** Entry creation takes longer than expected

**Solutions:**

1. GitHub API calls timeout after 15 seconds (`@octokit/rest` / `@octokit/graphql`), and `memory://github/status` queries timeout after 10 seconds (no indefinite waiting)
2. Omit `issue_number` (or pass `issue_url` explicitly) to skip local `issue_url` resolution from `projectRegistry` / git remote + `GITHUB_HOST` (which uses local git metadata, not external GitHub API calls)
3. Use `batch_create_entries` when creating multiple entries at once

## Best Practices

### 1. Use Auto-Context for Development Work

Pass explicit `workspace_id` and `project_number` (or rely on `projectRegistry`, CWD matching, sticky session context, or an owned `DEFAULT_PROJECT_NUMBER`—write paths never infer scope from prose or tags), and supply `auto_context.commits` to auto-populate `entry_anchors` (up to 25 modified file paths via `git show --name-only`):

```javascript
create_entry({
  content: "Implemented feature X",
  entry_type: "feature_implementation",
  tags: ["feature-x"],
  impact_score: 0.6,
  trust_score: 0.8,
  validation_status: "passed",
  auto_context: JSON.stringify({ commits: ["abc1234"] }), // Provide session commits
});
```

### 2. Manual Linking for Specific Items

Explicitly link entries to specific project items:

```javascript
create_entry({
  content: "Closed issue #42",
  tags: ["bug-fix"],
  issue_number: 42,
  impact_score: 0.5,
  trust_score: 1.0,
  validation_status: "passed",
  project_number: 1,
});
```

### 3. Project-Based Retrospectives

Filter entries by project for sprint retrospectives:

```javascript
search_by_date_range({
  start_date: "2025-10-01",
  end_date: "2025-10-31",
  project_number: 1,
});
```

### 4. Organize Multi-Project Work

Use project filtering to track work across multiple projects:

```javascript
// Project 1 entries
search_entries({ project_number: 1, limit: 5 });

// Project 2 entries
search_entries({ project_number: 2, limit: 5 });
```

### 5. Graceful Degradation

Don't rely on GitHub Projects features exclusively:

- Use tags for backup categorization
- Include project names in content
- Leverage entry_type for classification

## Security Considerations

### Token Storage

**✅ DO:**

- Store token in environment variable
- Use `.env` files (add to `.gitignore`)
- Rotate tokens regularly
- Use minimum required scopes

**❌ DON'T:**

- Hard-code tokens in code
- Commit tokens to repositories
- Share tokens between users
- Use tokens with excessive permissions

### Token Scopes

Minimum required scopes for GitHub Projects integration:

- `repo` - Repository access (read-only sufficient for status/issue queries; write access required for creating issues via `create_github_issue_with_entry`, closing issues via `close_github_issue_with_entry`, or managing milestones via `create_github_milestone`, `update_github_milestone`, and `delete_github_milestone`)
- `read:project` / `project` - Project access (`read:project` is sufficient for viewing Kanban boards and project items; full `project` scope is required for creating projects via `create_github_project` or mutating board items via `move_kanban_item`, `add_kanban_item`, and `delete_kanban_item`)

### Network Security

- All API calls use HTTPS
- Timeout protection prevents hanging connections
- No sensitive data in API requests
- Error messages sanitized
- Over HTTP transports (`networkTransport === true`), ambient `process.cwd()` fallback is suppressed across GitHub helpers (`skipLocalGit: true`, `detectedOwner: null`) so local Git remote/branch discovery never leaks the server host working directory

## Kanban Board Usage

GitHub Projects v2 can be accessed as Kanban boards using dedicated tools and resources.

### Create a GitHub Project (Kanban Board)

**Parameters (`create_github_project`):**

- `title` (`string`, required): Title of the new GitHub Project v2
- `description` (`string`, optional): Short project description (max 1000 chars)
- `public` (`boolean`, optional, default `false`): Whether the project is publicly visible
- `link_repo` (`boolean`, optional, default `true` when repository resolves): Link the new project to the resolved repository
- `template_project_number` (`number`, optional): Existing GitHub Project number owned by the same owner to copy via `copyProjectV2` (preserves Board view layout and custom `Status` columns; omit to create a blank project with default `Todo` / `In Progress` / `Done` options)
- `owner` / `repo` / `workspace_id` / `project_number` (optional): Target owner/repo scope selectors

```javascript
// Create a new repository-linked board by copying an existing template board
create_github_project({
  title: "v3.1 Release Board",
  description: "Tracking v3.1 milestones and PRs",
  template_project_number: 5,
});

// Chain with register_project using the returned projectNumber:
// register_project({ name: "my-repo", absolute_path: "/path/to/repo", project_number: 12 })
```

### View a Kanban Board

**Parameters (`get_kanban_board`):**

- `project_number` (`number`, optional): GitHub Project v2 number (auto-resolved via Project Registry or `DEFAULT_PROJECT_NUMBER` if omitted)
- `repo` (`string`, optional): Repository name or owner/repo for project resolution
- `owner` (`string`, optional): GitHub user or organization owner
- `summary_only` (`boolean`, optional, default: `false`): When `true`, returns only column names and item counts without individual item arrays (ideal for low-token triage)
- `item_limit` (`number`, optional, default: `25`, max: `100`): Maximum number of items returned per column; sets `truncated: true` on any column whose total items exceed `item_limit`

**Using the Tool:**

```javascript
// Standard board view (up to 25 items per column by default)
get_kanban_board({ project_number: 5 });

// Compact summary (returns summaryOnly: true, columns with itemCount and empty items[], plus itemDirectory of { id, title, status })
get_kanban_board({
  project_number: 5,
  summary_only: true,
});

// Full board view with custom per-column limit
get_kanban_board({
  project_number: 5,
  summary_only: false,
  item_limit: 50,
});
```

**Using the Resource:**

```
memory://kanban/5
memory://kanban/memory-journal-mcp/5
```

### Move, Add, or Delete Items on the Board

Kanban board queries are cached in a bounded LRU cache (5-minute TTL, fetching up to 100 items per board from GraphQL and slicing per column via `item_limit` with a per-column `truncated: true` indicator) and automatically invalidated whenever items are moved, added, or deleted (`move_kanban_item`, `add_kanban_item`, `delete_kanban_item`):

```javascript
// Move an item to "Done" (in Code Mode, camelCase itemId/targetStatus convert to snake_case, and keep -> item_id, path -> target_status)
move_kanban_item({
  project_number: 5,
  item_id: "PVTI_lADOA...", // From get_kanban_board response
  target_status: "Done", // Use add_kanban_item({ project_number: 5, issue_number: 123 }) or delete_kanban_item({ project_number: 5, item_id: "PVTI_lADOA..." }) to add/remove items
});
```

### Token Scope Requirements

Kanban tools use the `read:project` or `project` scope (matching [Token Scopes](#token-scopes)):

- `read:project` - Sufficient for viewing Kanban boards and project items
- `project` - Required for creating projects via `create_github_project` or mutating board items via `move_kanban_item`, `add_kanban_item`, and `delete_kanban_item`

### Multi-Level Project Discovery

The Kanban tools automatically search for projects at multiple levels:

1. **User-level projects** - Personal projects
2. **Repository-level projects** - Projects linked to a specific repo
3. **Organization-level projects** - Organization-wide projects

This ensures the tool finds your project regardless of how it's configured.

## Advanced Features

See [Git Integration](Git-Integration) for issue, pull request, and Actions workflows.

## Future Roadmap

- **Advanced Filtering** - Filter by project status, priority, assignee
- **Bidirectional Sync** - Update project items from journal entries
- **Project Webhooks** - Real-time updates from GitHub
- **Custom Fields** - Support for project custom fields
- **Smart Recommendations** - Suggest project links based on content
- **Multi-Repository** - Track work across multiple repos in same project

## Related Documentation

- [Git Integration](Git-Integration) - Git repository context
- [Configuration](Configuration) - Automatic context system
- [Tools Reference](Tools) - Complete tool documentation
- [Search](Search) - Search and filtering capabilities
- [Architecture](Architecture) - System architecture overview

## References

- [GitHub Projects v2 GraphQL API Documentation](https://docs.github.com/en/issues/planning-and-tracking-with-projects/automating-your-project/using-the-api-to-manage-projects)
- [GitHub Personal Access Tokens](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens)
- [GitHub CLI Authentication](https://cli.github.com/manual/gh_auth_login)
- [Issue #15 - GitHub Projects Integration](https://github.com/neverinfamous/memory-journal-mcp/issues/15)
