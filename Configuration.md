# Configuration

Configure Memory Journal MCP Server for project context management in AI-assisted development workflows.

---

## MCP Client Configuration

### Cursor IDE

Edit `~/.cursor/mcp.json`:

**npm Installation:**

```json
{
  "mcpServers": {
    "memory-journal-mcp": {
      "command": "memory-journal-mcp"
    }
  }
}
```

**Docker Installation:**

```json
{
  "mcpServers": {
    "memory-journal-mcp": {
      "command": "docker",
      "args": [
        "run",
        "--rm",
        "-i",
        "-v",
        "./data:/app/data",
        "writenotenow/memory-journal-mcp:latest"
      ]
    }
  }
}
```

**From Source:**

```json
{
  "mcpServers": {
    "memory-journal-mcp": {
      "command": "node",
      "args": ["/full/path/to/memory-journal-mcp/dist/cli.js"],
      "cwd": "/full/path/to/memory-journal-mcp",
      "env": {
        "GITHUB_TOKEN": "your_token_here"
      }
    }
  }
}
```

**Note:** The `cwd` parameter is required for proper Git context detection. The server will change to the project root directory on startup.

---

## CLI Options

When running from source or npm, the following command-line options are available:

```bash
memory-journal-mcp [options]
```

| Option                       | Default               | Description                                         |
| ---------------------------- | --------------------- | --------------------------------------------------- |
| `--config <path>`            | (none)                | Path to configuration file (.yaml, .yml, .json) (env: `MEMORY_JOURNAL_CONFIG`) |
| `--dump-config`              | `false`               | Print effective configuration and exit |
| `--transport <type>`         | `stdio`               | Transport type: `stdio` or `http`                   |
| `--port <number>`            | `3000`                | HTTP port (for http transport)                      |
| `--server-host <host>`       | `localhost`           | HTTP bind address (e.g., `0.0.0.0` for containers. Note: Dockerfile already binds to `0.0.0.0` by default via ENV `MCP_HOST=0.0.0.0`)  |
| `--stateless`                | `false`               | Use stateless HTTP mode (no session management)     |
| `--db <path>`                | `./memory_journal.db` | Database path                                       |
| `--tool-filter <filter>`     | (none)                | Tool filter string (e.g., "starter", "core,search") |
| `--default-project <number>` | (none)                | Default GitHub Project number                       |
| `--embedding-model <id>`     | `Xenova/all-MiniLM...`| HuggingFace feature extraction model for semantic search (env: `EMBEDDING_MODEL`) |
| `--auto-rebuild-index`       | `false`               | Rebuild vector index on server startup              |
| `--log-level <level>`        | `info`                | Log level: debug, info, warning, error              |
| `--cors-origin <origins>`    | (blank)               | CORS allowed origins (comma-separated, exact-match only) |
| `--auth-token <token>`       | (none)                | Bearer token for HTTP authentication (env: `MCP_AUTH_TOKEN`) |
| `--default-workspace-id <id>`| `default`             | Default workspace ID for isolating memory journal data (multi-tenancy) (env: `DEFAULT_WORKSPACE_ID`) |

| `--codemode-max-result-size <bytes>` | `102400`      | Max Code Mode result payload in bytes               |
| `--enable-hsts`              | `false`               | Send HSTS header on HTTP responses (env: `MCP_ENABLE_HSTS`)  |
| `--team-db <path>`           | (none)                | Path to team database file (enables team tools)     |
| `--additional-team-dbs <json>` | (none)            | Additional team database mappings as JSON           |
| `--team-default-role <role>` | `denied`              | Default role for unrecognized team authors          |
| `--team-admin <name>`        | (none)                | Bootstrap this author as admin (headless mode)      |
| `--allowed-io-roots <paths>` | (none)                | Comma-separated absolute paths for filesystem jailing (env: `ALLOWED_IO_ROOTS`) |
| `--trust-proxy`              | `false`               | Trust reverse proxy headers e.g. X-Forwarded-For (env: `TRUST_PROXY`) |
| `--public-origin <url>`      | (none)                | Public origin URL for webhooks and OAuth redirects (env: `PUBLIC_ORIGIN`) |
| `--oauth-enabled`            | `false`               | Enable OAuth 2.1 authentication                     |
| `--oauth-issuer <url>`       | (none)                | OAuth issuer URL                                    |
| `--oauth-audience <aud>`     | (none)                | Expected JWT audience claim                         |
| `--oauth-jwks-uri <url>`     | (none)                | JWKS endpoint for token verification                |
| `--oauth-clock-tolerance <s>` | `60`                 | Clock skew tolerance for JWT validation (seconds)   |
| `--oauth-allow-plaintext-loopback` | `false`         | Allow plaintext loopback OAuth issuer (dev only)    |
| `--backup-interval <minutes>` | `0`                  | Automated backup interval, HTTP only (0 = disabled) |
| `--keep-backups <count>`     | `5`                   | Max backups to retain during automated cleanup      |
| `--vacuum-interval <minutes>` | `0`                  | Database optimize interval, HTTP only (0 = disabled) |
| `--rebuild-index-interval <minutes>` | `0`           | Vector index rebuild interval, HTTP only (0 = disabled) |
| `--digest-interval <minutes>` | `0`                  | Analytics digest interval, HTTP only (0 = disabled; recommended: 1440) |
| `--report-interval <minutes>` | `0`                  | Scheduled report generation interval, HTTP only (0 = disabled) (env: `REPORT_INTERVAL`) |
| `--auto-prune-interval <minutes>` | `0`                  | Automated garbage collection interval, HTTP only (0 = disabled) (env: `AUTO_PRUNE_INTERVAL_MINUTES`) |
| `--report-webhook-url <url>` | (none)                | Webhook URL for report delivery (POST) (env: `REPORT_WEBHOOK_URL`)              |
| `--report-webhook-auth <token>` | (none)             | Optional Authorization header for the report webhook (env: `REPORT_WEBHOOK_AUTH`) |
| `--report-content-type <type>` | `slack`             | Webhook payload format: `slack`, `discord`, or `json` (env: `REPORT_CONTENT_TYPE`) |
| `--briefing-entries <n>`     | `3`                   | Journal entries in briefing                         |
| `--briefing-summaries <n>`   | `1`                   | Session summaries in briefing                       |
| `--briefing-include-team`    | `false`               | Include team DB entries in briefing                  |
| `--briefing-milestones <n>`  | `3`                   | Milestones to list in briefing (0 = hide)            |
| `--briefing-issues <n>`      | `0`                   | Issues to list in briefing (0 = count only)          |
| `--briefing-prs <n>`         | `0`                   | PRs to list in briefing (0 = count only)             |
| `--briefing-pr-status`       | `false`               | Show PR status breakdown (open/merged/closed)        |
| `--rules-file <path>`        | (none)                | Path to user rules file for agent awareness          |
| `--skills-dir <path>`        | (none)                | Path to skills directory for agent awareness         |
| `--workflow-summary <text>`  | (none)                | Workflow summary for `memory://workflows` resource   |
| `--briefing-workflows <n>`   | `0`                   | Workflow runs to list in briefing (0 = status only)  |
| `--briefing-workflow-status` | `false`               | Show workflow status breakdown in briefing           |
| `--briefing-copilot`         | `false`               | Aggregate Copilot review state across PRs            |

| `--flag-vocabulary <terms>`  | `blocker,needs_review,help_requested,fyi` | Comma-separated flag vocabulary terms  |
| `--archive-older-than-days <days>` | `0`               | Archive active entries older than N days with importance below threshold (env: `ARCHIVE_OLDER_THAN_DAYS`, 0 = disabled) |
| `--prune-older-than-days <days>` | `0`               | Soft-delete entries older than N days with importance below threshold on startup (env: `PRUNE_OLDER_THAN_DAYS`, 0 = disabled) |
| `--hard-delete-older-than-days <days>` | `0`               | Permanently delete soft-deleted entries that have been dead for N days (env: `HARD_DELETE_OLDER_THAN_DAYS`, 0 = disabled) |

| `--prune-importance-threshold <n>` | `0.15`          | Importance score threshold (0.0–1.0) — entries below this are pruned                            |
| `--prune-dry-run`            | `false`               | Log auto-prune candidates without actually deleting them (env: `PRUNE_DRY_RUN`) |
| `--prune-exclude-tags <tags>` | (none)               | Comma-separated tags to exclude from auto-prune (env: `PRUNE_EXCLUDE_TAGS`) |
| `--codemode-internal-full-access` | `false`          | Bypass tool filter inside Code Mode sandbox (all groups accessible via `mj.*`)                   |
| `--audit-log <path>`         | (none)                | JSONL audit log path, or `stderr` for containers (env: `AUDIT_LOG_PATH`) |
| `--no-audit-redact`          | redact=true           | Disable redaction of tool arguments in audit entries |
| `--audit-reads`              | `false`               | Log read-scoped tool calls in addition to write/admin |
| `--audit-log-max-size <bytes>` | `10485760`          | Max audit log file size in bytes before rotation    |
| `--metrics-export <format>`  | (none)                | Metrics export format (e.g. prometheus) (env: `METRICS_EXPORT`) |
| `--persist-metrics`          | `false`               | Persist metrics to disk across server restarts (env: `PERSIST_METRICS`) |
| `--metrics-path <path>`      | (none)                | Custom path to the metrics JSON file (env: `METRICS_PATH`) |

### Transport Examples

**stdio (default - for MCP clients):**

```bash
memory-journal-mcp
```

**HTTP stateful (for web clients):**

```bash
memory-journal-mcp --transport http --port 3000
```

**HTTP stateful (bind to all interfaces — required for Docker, set by default in Dockerfile):**

```bash
memory-journal-mcp --transport http --port 3000 --server-host 0.0.0.0
```

**HTTP stateless (for serverless):**

```bash
memory-journal-mcp --transport http --port 3000 --stateless
```

---

## Database Configuration

### Database Location

**npm (default):**

- Database: `~/.memory-journal/memory_journal.db`
- Auto-creates on first run

**Docker:**

- Container path: `/app/data/memory_journal.db`
- Host path: `./data/memory_journal.db` (mounted volume)

**Custom Path (Docker):**

```json
{
  "args": [
    "run",
    "--rm",
    "-i",
    "-v",
    "/my/custom/path:/app/data",
    "-e",
    "DB_PATH=/app/data/my_journal.db",
    "writenotenow/memory-journal-mcp:latest"
  ]
}
```

### Database Backup

**Simple backup:**

```bash
# npm installation
cp ~/.memory-journal/memory_journal.db ~/backups/journal-$(date +%Y%m%d).db

# Docker
cp ./data/memory_journal.db ./backups/journal-$(date +%Y%m%d).db
```

**Automated backup:**

```bash
#!/bin/bash
# daily-backup.sh
DATE=$(date +%Y%m%d)
cp ./data/memory_journal.db "./backups/journal-$DATE.db"
# Keep last 30 days
find ./backups -name "journal-*.db" -mtime +30 -delete
```

---

## Performance Configuration

### SQLite Settings

The server automatically configures SQLite for optimal performance:

```sql
-- better-sqlite3 uses native file-based database with WAL mode
PRAGMA journal_mode = WAL;           -- Write-Ahead Logging for concurrent reads
PRAGMA synchronous = NORMAL;         -- Balanced durability/performance
PRAGMA foreign_keys = ON;
PRAGMA busy_timeout = 30000;         -- 30s wait for locks
```

These settings provide:

- **WAL mode** - Concurrent readers with single writer
- **Native file-based** - Direct disk access for reliable persistence
- **Performance** - Large caches and efficient I/O

### Startup Performance

**Optimization:**

- Lazy loading of ML dependencies
- Startup time: 2-3 seconds
- First semantic search: ~5s (loads model)

**Note:** Semantic search is included by default.

---

## Automated Scheduler (HTTP Only)

_Added recently_

Long-running HTTP/SSE server processes can run periodic maintenance jobs automatically. All intervals default to `0` (disabled). Stdio transport ignores these options.

| CLI Flag                             | Default | Description                         |
| ------------------------------------ | ------- | ----------------------------------- |
| `--backup-interval <minutes>`        | `0`     | Automated backup interval (0=off)   |
| `--keep-backups <count>`             | `5`     | Max backups retained during cleanup |
| `--vacuum-interval <minutes>`        | `0`     | `PRAGMA optimize` + flush to disk   |
| `--rebuild-index-interval <minutes>` | `0`     | Full vector index rebuild           |
| `--digest-interval <minutes>`        | `0`     | Proactive analytics computation     |
| `--report-interval <minutes>`        | `0`     | Scheduled report generation (env: `REPORT_INTERVAL`)        |
| `--auto-prune-interval <minutes>`    | `0`     | Scheduled garbage collection (env: `AUTO_PRUNE_INTERVAL_MINUTES`) |

**Example:**

```bash
memory-journal-mcp --transport http --port 3000 \
  --backup-interval 60 --keep-backups 10 \
  --vacuum-interval 360 \
  --rebuild-index-interval 720 \
  --digest-interval 60
```

**Jobs:**

- **Backup** — Exports database to a timestamped file, then prunes old backups (keeping `--keep-backups` most recent)
- **Vacuum** — Runs `PRAGMA optimize` and flushes WAL to disk
- **Rebuild Index** — Full vector search index rebuild from all entries (requires semantic search)
- **Digest Compute** — Triggers proactive computation of the `memory://insights/digest` and `team-collaboration` resources, ensuring fast retrieval without delaying client connections.
- **Report Generation** — Periodically generates a formatted session-style report and delivers it to the configured `REPORT_WEBHOOK_URL` using `REPORT_CONTENT_TYPE` (slack/discord/json).
- **Auto-Prune** — Soft-deletes entries older than threshold that fall below importance threshold.

Scheduler status is reported in the `memory://health` resource under the `scheduler` field. Each job is error-isolated: failures are logged but don't affect other scheduled jobs.

---

## Session Briefing Customization

The `memory://briefing` resource is the primary entry point for AI agents at session start. It is **dynamically assembled** from live project state — not static content. Every aspect of its output can be customized to match your workflow.

### How It Works

When an agent reads `memory://briefing` (or `memory://briefing/{repo}` for a specific repository), the server compiles a compact payload (~350 tokens at default settings) containing:

- Server version, capability statuses, surface area (tools/resources/prompts), and test health
- Recent journal entries and session summaries
- Git status (branch, clean/dirty), exact code-map paths, and unreleased changes
- GitHub state (issues, PRs, active milestones, prioritized gatekeeper CI runs)
- Active workspace paths, local time, and configuration mode
- Active Hush Protocol flags
- Analytics, relationship density metrics, and `memory://metrics/summary` breadcrumbs

### Customization Dimensions



#### 1. Journal Content

Control how many journal entries appear in the briefing.

| Variable | CLI Flag | Default | Description |
|----------|----------|---------|-------------|
| `BRIEFING_IMPORTANCE_THRESHOLD` | (none) | `0.3` | Min importance score for graph context |
| `BRIEFING_ENTRY_COUNT` | `--briefing-entries` | `3` | Recent journal entries (granular actions) |
| `BRIEFING_SUMMARY_COUNT` | `--briefing-summaries` | `1` | Session summaries (strategic context) |
| `BRIEFING_INCLUDE_TEAM` | `--briefing-include-team` | `false` | Include entries from the team database |

> 💡 **Tip:** Journal entries capture frequent, granular actions (bug fixes, implementation steps). Session summaries surface high-level retrospectives designed to pass strategic context across AI sessions. Tune both to keep the briefing focused.

#### 2. GitHub Enrichment

Control how much GitHub state is surfaced in the briefing.

| Variable | CLI Flag | Default | Description |
|----------|----------|---------|-------------|
| `BRIEFING_ISSUE_COUNT` | `--briefing-issues` | `0` | Issues to list with titles (`0` = count only) |
| `BRIEFING_PR_COUNT` | `--briefing-prs` | `0` | PRs to list with titles (`0` = count only) |
| `BRIEFING_PR_STATUS` | `--briefing-pr-status` | `false` | Show open/merged/closed breakdown |
| `BRIEFING_MILESTONE_COUNT` | `--briefing-milestones` | `3` | Milestones to list (`0` = hide entirely) |
| `BRIEFING_WORKFLOW_COUNT` | `--briefing-workflows` | `0` | CI workflow runs to list (`0` = status only) |
| `BRIEFING_WORKFLOW_STATUS` | `--briefing-workflow-status` | `false` | Show workflow status breakdown |
| `BRIEFING_COPILOT_REVIEWS` | `--briefing-copilot` | `false` | Aggregate Copilot review state |


### Context Injections

Surface additional agent context as companion resources alongside the briefing:

| Variable | CLI Flag | Resource | Description |
|----------|----------|----------|-------------|
| `RULES_FILE_PATH` | `--rules-file` | `memory://rules` | User rules file for agent behavioral awareness |
| `SKILLS_DIR_PATH` | `--skills-dir` | `memory://skills` | Skills directory index with names and excerpts |
| `MEMORY_JOURNAL_WORKFLOW_SUMMARY` | `--workflow-summary` | `memory://workflows` | Free-text workflow summary |

### Repo-Scoped Briefings

In multi-repo setups using `PROJECT_REGISTRY`, agents can request a briefing scoped to a specific repository:

```
memory://briefing/{repo}
```

This resolves the repository via `PROJECT_REGISTRY`, runs git commands against that project's path, and returns context specific to that repo (branch, status, GitHub state, etc.).

### Preset Recipes

**Minimal (fast sessions):**

```json
{
  "BRIEFING_ENTRY_COUNT": "1",
  "BRIEFING_SUMMARY_COUNT": "0"
}
```

**Full Context (onboarding agents):**

```json
{
  "BRIEFING_ENTRY_COUNT": "5",
  "BRIEFING_SUMMARY_COUNT": "3",
  "BRIEFING_INCLUDE_TEAM": "true",
  "BRIEFING_ISSUE_COUNT": "5",
  "BRIEFING_PR_COUNT": "3",
  "BRIEFING_PR_STATUS": "true"
}
```

**DevOps-Heavy (CI/CD workflows):**

```json
{
  "BRIEFING_WORKFLOW_COUNT": "5",
  "BRIEFING_WORKFLOW_STATUS": "true",
  "BRIEFING_ISSUE_COUNT": "3",
  "BRIEFING_PR_COUNT": "3",
  "BRIEFING_PR_STATUS": "true"
}
```

---

## Git Integration

### Auto-Context Capture

By default, `create_entry` captures Git context automatically.

**Disable for a single entry:**

```javascript
create_entry({
  content: "Entry without Git context",
  auto_context: false,
});
```

**What's captured:**

- Repository name and path
- Current branch
- Latest commit (hash + message)
- Working directory
- Timestamp

### GitHub Issues

**Enable GitHub issue capture:**

1. Install GitHub CLI:

```bash
# macOS
brew install gh

# Windows
winget install GitHub.cli

# Linux
sudo apt install gh
```

2. Authenticate:

```bash
gh auth login
```

3. Issues now appear in context bundles!

**Disable issue capture:**

- Uninstall `gh` or ensure it's not in PATH
- Context capture continues without issues

---

## Optional Features

### Semantic Search

**Included by default by default!**

Uses @huggingface/transformers (pure JS) instead of Python ML stack.

**Features:**

- Vector similarity search
- Concept-based finding
- ML-powered relevance

**Requirements:**

- First search: ~5s (loads model)
- Subsequent: <1s
- Models cached locally

---

## Environment Variables

### Docker Environment Variables

**Log level:**

```json
{
  "args": [
    "-e", "LOG_LEVEL=debug",
    ...
  ]
}
```

**Custom database path:**

```json
{
  "args": [
    "-e", "DB_PATH=/app/data/custom.db",
    ...
  ]
}
```

**Tool filtering (reduce token usage by up to 90%):**

```json
{
  "args": [
    "-e", "MEMORY_JOURNAL_MCP_TOOL_FILTER=-test,-admin",
    ...
  ]
}
```

**All environment variables:**

- `LOG_LEVEL` - Log level: `debug`, `info`, `warning`, `error` (default: `info`). Also set via `--log-level` CLI flag.
- `MEMORY_JOURNAL_CONFIG` - Path to configuration file (.yaml, .yml, .json). CLI flag `--config` takes precedence.
- `DB_PATH` - Custom database path (default: /app/data/memory_journal.db)
- `DEFAULT_WORKSPACE_ID` - Default workspace for multi-tenant data isolation (default: default)
- `DB_ENCRYPTION_KEY` - Encryption key for SQLCipher encrypted databases (at-rest encryption)
- `MCP_HOST` - HTTP transport bind address (default: localhost). Set to `0.0.0.0` for containers. Also reads `HOST` as fallback.
- `MEMORY_JOURNAL_MCP_TOOL_FILTER` - Comma-separated tool filter rules (see [Tool Filtering](Tool-Filtering))
- `GITHUB_TOKEN` - GitHub Personal Access Token for Projects/Issues/PRs
- `PROJECT_REGISTRY` - JSON object mapping repository names to file paths and project numbers, enabling automated multi-project context loading (e.g., `{"my-repo": {"path": "/app/repo", "project_number": 5}}`)
- `ALLOWED_IO_ROOTS` - **Critical Security Boundary**: Comma-separated absolute paths granting filesystem access to Code Mode and export tools (default: none / fail-closed)
- `DEFAULT_PROJECT_NUMBER` - *(Legacy)* Default GitHub Project number for auto-assignment when creating issues
- `GITHUB_REPO_PATH` - *(Removed — use PROJECT_REGISTRY instead)* Path to a git repository for auto-detecting owner/repo
- `AUTO_REBUILD_INDEX` - Set to `true` to rebuild vector index on server startup (useful when index gets out of sync)
- `CORS_ORIGIN` - CORS allowed origin for HTTP transport (default: blank, strict opt-in). Set to a specific origin in production (e.g., `http://localhost:3000`).
- `MCP_AUTH_TOKEN` - Bearer token for HTTP transport authentication (simple token auth)
- `TEAM_DB_PATH` - Path to team database file (enables team collaboration with dedicated tools and resources)
- `ADDITIONAL_TEAM_DBS` - Additional team database mappings (label -> path) as JSON for cross-team discovery
- `TEAM_AUTHOR` - Override author name for team entries (default: `git config user.name`)
- `TEAM_DEFAULT_ROLE` - Default role for unrecognized team authors (`admin`, `member`, `viewer`, `denied`)
- `TEAM_ADMIN` - Bootstrap this author as admin if team_members table is empty
- `EMBEDDING_MODEL` - HuggingFace Feature Extraction pipeline model used for semantic search embeddings
- `OAUTH_ENABLED` - Set to `true` to enable OAuth 2.1 authentication
- `OAUTH_ISSUER` - OAuth issuer URL for JWT validation
- `OAUTH_AUDIENCE` - Expected JWT audience claim
- `OAUTH_JWKS_URI` - JWKS endpoint for token verification
- `OAUTH_CLOCK_TOLERANCE` - Clock skew tolerance for JWT validation in seconds (default: `60`)
- `BACKUP_INTERVAL` - Automated backup interval in minutes, HTTP only (CLI: `--backup-interval`; default: `0`)
- `KEEP_BACKUPS` - Max backups to retain during automated cleanup (CLI: `--keep-backups`; default: `5`)
- `VACUUM_INTERVAL` - Database optimize interval in minutes, HTTP only (CLI: `--vacuum-interval`; default: `0`)
- `REBUILD_INDEX_INTERVAL` - Vector index rebuild interval in minutes, HTTP only (CLI: `--rebuild-index-interval`; default: `0`)
- `DIGEST_INTERVAL` - Analytics digest interval in minutes, HTTP only (CLI: `--digest-interval`; default: `0`)
- `REPORT_INTERVAL` - Scheduled report generation interval in minutes, HTTP only (CLI: `--report-interval`; default: `0`)
- `AUTO_PRUNE_INTERVAL_MINUTES` - Scheduled auto-prune interval in minutes, HTTP only (CLI: `--auto-prune-interval`; default: `0`)
- `REPORT_WEBHOOK_URL` - Webhook URL for report delivery (POST) (CLI: `--report-webhook-url`)
- `REPORT_WEBHOOK_AUTH` - Optional Authorization header value for the report webhook (CLI: `--report-webhook-auth`)
- `REPORT_CONTENT_TYPE` - Webhook payload format: `slack`, `discord`, or `json` (CLI: `--report-content-type`; default: `slack`)
- `CODE_MODE_MAX_RESULT_SIZE` - Maximum size in bytes across `mj_execute_code` stdout/stderr buffers (default: `102400` / 100KB)
- `BRIEFING_IMPORTANCE_THRESHOLD` - Minimum importance score (0.0-1.0) required for an entry to be included in the briefing graph context (default: `0.3`)
- `BRIEFING_ENTRY_COUNT` - Number of journal entries in briefing (default: `3`)
- `BRIEFING_SUMMARY_COUNT` - Number of session summaries in briefing (default: `1`)
- `BRIEFING_MILESTONE_COUNT` - Number of milestones to list in briefing; `0` = hide (default: `3`)
- `BRIEFING_INCLUDE_TEAM` - Set to `true` to include team DB entries in briefing
- `BRIEFING_ISSUE_COUNT` - Number of issues to list with titles in briefing; `0` = count only (default: `0`)
- `BRIEFING_PR_COUNT` - Number of PRs to list with titles in briefing; `0` = count only (default: `0`)
- `BRIEFING_PR_STATUS` - Set to `true` to show PR status breakdown (open/merged/closed) in briefing
- `RULES_FILE_PATH` - Path to user rules file for agent awareness in briefing (CLI: `--rules-file`)
- `SKILLS_DIR_PATH` - Path to skills directory for agent awareness in briefing (CLI: `--skills-dir`)
- `MEMORY_JOURNAL_WORKFLOW_SUMMARY` - Free-text workflow summary served by `memory://workflows` (CLI: `--workflow-summary`)
- `BRIEFING_WORKFLOW_COUNT` - Number of workflow runs to list in briefing; `0` = status only (default: `0`)
- `BRIEFING_WORKFLOW_STATUS` - Set to `true` to show workflow status breakdown in briefing
- `BRIEFING_COPILOT_REVIEWS` - Set to `true` to aggregate Copilot review state across recent PRs in briefing (CLI: `--briefing-copilot`)

- `PROJECT_LINT_CMD` - Project lint command for GitHub Commander validation gates (default: `npm run lint`)
- `PROJECT_TYPECHECK_CMD` - Project typecheck command (default: `npm run typecheck`; empty = skip)
- `PROJECT_BUILD_CMD` - Project build command (default: `npm run build`; empty = skip)
- `PROJECT_TEST_CMD` - Project test command (default: `npm run test`)
- `PROJECT_E2E_CMD` - Project E2E test command (default: empty = skip)
- `PROJECT_PACKAGE_MANAGER` - Package manager override: `npm`, `yarn`, `pnpm`, `bun` (default: auto-detect from lockfile)
- `PROJECT_HAS_DOCKERFILE` - Enable Docker audit steps (default: auto-detect)
- `COMMANDER_HITL_FILE_THRESHOLD` - Human-in-the-loop checkpoint if changes touch > N files (default: `10`)
- `COMMANDER_SECURITY_TOOLS` - Override security tool auto-detection (comma-separated; default: auto-detect)
- `COMMANDER_BRANCH_PREFIX` - Branch naming prefix for PRs (default: `fix`)
- `AUDIT_LOG_PATH` - Path for the JSONL audit log of write/admin tool calls. Rotates at 10 MB (keeps 5 archives). Omit to disable audit logging.
- `AUDIT_REDACT` - Set to `false` to include tool arguments in telemetry log entries (default: `true`)
- `AUDIT_READS` - Log read-scoped tool calls in addition to write/admin (CLI: `--audit-reads`; default: `false`)
- `AUDIT_LOG_MAX_SIZE` - Maximum audit log file size in bytes before rotation (CLI: `--audit-log-max-size`; default: `10485760`)
- `MCP_METRICS_ENABLED` - Set to `false` to disable in-memory tool call metrics accumulation (default: `true`)
- `METRICS_EXPORT` - Metrics export format (e.g. `prometheus`) (CLI: `--metrics-export`)
- `PERSIST_METRICS` - Set to `true` to persist metrics to disk across server restarts (CLI: `--persist-metrics`; default: `false`)
- `METRICS_PATH` - Custom path to the metrics JSON file (CLI: `--metrics-path`)
- `FLAG_VOCABULARY` - Comma-separated list of allowed flag types for Hush Protocol (default: `blocker,needs_review,help_requested,fyi`). Also set via `--flag-vocabulary` CLI flag.
- `ARCHIVE_OLDER_THAN_DAYS` - Archive active entries older than N days with importance below threshold; `0` = disabled (CLI: `--archive-older-than-days`; default: `0`)
- `PRUNE_OLDER_THAN_DAYS` - Soft-delete entries older than N days with importance below threshold on startup; `0` = disabled (CLI: `--prune-older-than-days`; default: `0`)
- `HARD_DELETE_OLDER_THAN_DAYS` - Permanently delete soft-deleted entries that have been dead for N days; `0` = disabled (CLI: `--hard-delete-older-than-days`; default: `0`)
- `STALENESS_ACTIVE_HOURS` - Hours before an entry is no longer considered 'active' (default: `24`)
- `STALENESS_RECENT_DAYS` - Days before an entry is no longer considered 'recent' (default: `7`)
- `STALENESS_STALE_DAYS` - Days after which an entry is considered 'stale' (default: `30`)
- `PRUNE_IMPORTANCE_THRESHOLD` - Importance score threshold (0.0–1.0) — entries scoring below this are pruned (CLI: `--prune-importance-threshold`; default: `0.15`)
- `PRUNE_DRY_RUN` - Log auto-prune candidates without actually deleting them (CLI: `--prune-dry-run`; default: `false`)
- `PRUNE_EXCLUDE_TAGS` - Comma-separated list of tags to exclude from auto-prune (CLI: `--prune-exclude-tags`)
- `CODEMODE_INTERNAL_FULL_ACCESS` - Bypass tool filter constraints within the Code Mode sandbox (CLI: `--codemode-internal-full-access`; default: `false`)
- `TRUST_PROXY` - Trust proxy headers (e.g. `X-Forwarded-For`) for rate limiting and IP validation (default: `false`)
- `PUBLIC_ORIGIN` - Public origin URL for webhook verification and OAuth redirects (CLI: `--public-origin`)
- `MCP_RATE_LIMIT_MAX` - Max requests per minute per client IP for HTTP transport (default: `100`)
- `MCP_ENABLE_HSTS` - Enable HSTS security header on HTTP responses (CLI: `--enable-hsts`; default: `false`)
- `OAUTH_ALLOW_PLAINTEXT_LOOPBACK` - Allow plaintext loopback OAuth issuer for local development (CLI: `--oauth-allow-plaintext-loopback`; default: `false`)
**Multi-Project Workflows**: For agents to seamlessly support multiple projects, provide **`PROJECT_REGISTRY`**.

#### Dynamic Context Resolution & Auto-Detection

When executing GitHub tools (issues, PRs, context, etc.), the server resolves repository context in this order:

1. **Dynamic Project Routing**: If the agent passes a `repo` string that matches a key in your `PROJECT_REGISTRY`, the server dynamically mounts the physical directory mapped to that project. It executes git commands locally and automatically infers the `owner`.
2. **Explicit Override**: If the agent provides both `owner` and `repo` explicitly, those values override auto-detection for API calls.
3. **Missing Context**: Without `PROJECT_REGISTRY` or explicit parameters, the server blocks execution and returns `{requiresUserInput: true}` to prompt the agent.

---

## Security Configuration

### Data Privacy

**Local-first:**

- All data stored locally in SQLite
- No external API calls
- No telemetry or analytics
- You own your data

**Docker security:**

- Non-root user execution
- Minimal Alpine base
- No privileged access
- Volume-mounted data only

### Input Validation

Built-in security:

- Max entry size: 50KB
- Max tag length: 100 chars
- Parameterized SQL queries
- SQL injection prevention

---

## Advanced Configuration

### Multiple Databases

Run multiple instances with different databases:

**Instance 1 (work):**

```json
{
  "memory-journal-work": {
    "command": "docker",
    "args": [
      "run",
      "--rm",
      "-i",
      "-v",
      "./work-data:/app/data",
      "writenotenow/memory-journal-mcp:latest"
    ]
  }
}
```

**Instance 2 (personal):**

```json
{
  "memory-journal-personal": {
    "command": "docker",
    "args": [
      "run",
      "--rm",
      "-i",
      "-v",
      "./personal-data:/app/data",
      "writenotenow/memory-journal-mcp:latest"
    ]
  }
}
```

### Custom Docker Image

Build with modifications:

```bash
# Clone repo
git clone https://github.com/neverinfamous/memory-journal-mcp.git
cd memory-journal-mcp

# Modify code
# ...

# Build custom image
docker build -t my-memory-journal .

# Use in config
{
  "command": "docker",
  "args": [
    "run", "--rm", "-i",
    "-v", "./data:/app/data",
    "my-memory-journal"
  ]
}
```

### Auto-Prune (Garbage Collection)

The server can automatically soft-delete old, low-importance entries on startup. This helps keep your journal focused by removing trivial entries that have aged out of relevance.

**How it works:**

1. Creates a **safety backup** of the database before any deletions
2. Identifies entries older than the configured threshold (days)
3. Filters to entries with an importance score **below** the configured threshold
4. Soft-deletes matching entries (recoverable via `restore_backup`)
5. Cleans up associated vector index data

**Importance scores** (0.0–1.0) are computed by the analytics engine based on relationship density, tag richness, significance markers, and recency. Higher scores indicate structurally important entries.

**Configuration:**

| Env Var | CLI Flag | Default | Description |
|---------|----------|---------|-------------|
| `ARCHIVE_OLDER_THAN_DAYS` | `--archive-older-than-days` | `0` (disabled) | Archive active entries older than N days with importance below threshold |
| `PRUNE_OLDER_THAN_DAYS` | `--prune-older-than-days` | `0` (disabled) | Minimum age in days before an entry is eligible for soft-deletion |
| `HARD_DELETE_OLDER_THAN_DAYS` | `--hard-delete-older-than-days` | `0` (disabled) | Permanently delete soft-deleted entries that have been dead for N days |
| `PRUNE_IMPORTANCE_THRESHOLD` | `--prune-importance-threshold` | `0.15` | Entries scoring below this are pruned |
| `PRUNE_DRY_RUN` | `--prune-dry-run` | `false` | Log auto-prune candidates without actual deletion |
| `PRUNE_EXCLUDE_TAGS` | `--prune-exclude-tags <tags>` | (none) | Comma-separated tags to exclude from auto-pruning |
| `AUTO_PRUNE_INTERVAL_MINUTES` | `--auto-prune-interval` | `0` (disabled) | Scheduled interval in minutes for running auto-prune (HTTP only) |

**Tuning presets:**

| Preset | Days | Threshold | Behavior |
|--------|------|-----------|----------|
| Conservative | `90` | `0.10` | Only truly trivial entries after 3 months |
| Moderate | `30` | `0.15` | Default threshold, monthly cleanup |
| Aggressive | `14` | `0.30` | Frequent cleanup, keeps only meaningful entries |

> ⚠️ **Safety**: A backup is always created before pruning. Use `restore_backup` to recover if needed. You can also manually trigger this process at any time using the `run_auto_prune` tool, which supports a `dry_run` mode to preview deletions.

---

## Troubleshooting Configuration

### Server Won't Start

**Check MCP config syntax:**

```bash
# Validate JSON (Windows PowerShell)
Get-Content ~/.cursor/mcp.json | ConvertFrom-Json | ConvertTo-Json

# or (cross-platform with Node.js)
node -e "console.log(JSON.parse(require('fs').readFileSync(process.env.HOME + '/.cursor/mcp.json')))"
```

**Check paths:**

```bash
# npm - verify package
npm list -g memory-journal-mcp

# Docker - verify image
docker images | grep memory-journal

# Source - verify path
ls /full/path/to/memory-journal-mcp/dist/cli.js
```

### Database Issues

**Permissions:**

```bash
# Ensure writable
chmod 755 ./data
touch ./data/test.db && rm ./data/test.db
```

**Corruption:**

```bash
# Check integrity
sqlite3 ./data/memory_journal.db "PRAGMA integrity_check;"

# Restore from backup
cp ./backups/journal-20251004.db ./data/memory_journal.db
```

### Performance Issues

**Slow startup:**

- Check you're on latest version (TypeScript version with all optimizations)
- Verify ML dependencies aren't blocking
- Check system resources

**Slow queries:**

- Run ANALYZE: included in maintenance
- Check database size: `ls -lh ./data/memory_journal.db`
- Consider archiving old entries

### Windows-Specific Issues

**Git operations hang or timeout:**

- **Cause:** Git subprocess calls inherit stdin from MCP server's stdio channel
- **Fixed in:** latest version (all subprocess calls use `stdin=DEVNULL`)
- **Symptom:** Context gathering times out, Git commands never complete
- **Solution:** Upgrade to latest version

**GitHub Projects return empty arrays:**

- **Check token scope:** Token must have `read:project` or `project` scope
- **Verify in Cursor MCP config:** `env.GITHUB_TOKEN` is set correctly
- **Test token:** Run `gh api graphql -f query='{ viewer { login } }'` to verify
- **Note:** Old REST API endpoints return HTTP 410 (deprecated)

**Working directory issues:**

- **Symptom:** Git context shows "Not a Git repository"
- **Cause:** MCP server not starting in project directory
- **Solution:** Add `"cwd": "/path/to/project"` to MCP configuration
- **Note:** Server automatically changes to project root on startup

---

## Configuration Templates

### Minimal (Default)

```json
{
  "mcpServers": {
    "memory-journal-mcp": {
      "command": "memory-journal-mcp"
    }
  }
}
```

### Full Features (Docker)

```json
{
  "mcpServers": {
    "memory-journal-mcp": {
      "command": "docker",
      "args": [
        "run",
        "--rm",
        "-i",
        "-v",
        "./memory-journal-data:/app/data",
        "writenotenow/memory-journal-mcp:latest"
      ]
    }
  }
}
```

### Lightweight (Core Only - 90% Token Savings)

```json
{
  "mcpServers": {
    "memory-journal-mcp": {
      "command": "memory-journal-mcp",
      "env": {
        "MEMORY_JOURNAL_MCP_TOOL_FILTER": "-search,-analytics,-relationships,-io,-admin,-test"
      }
    }
  }
}
```

See [Tool Filtering](Tool-Filtering) for all configurations and token savings.

### Development (Source + Debug)

```json
{
  "mcpServers": {
    "memory-journal-dev": {
      "command": "node",
      "args": ["/path/to/memory-journal-mcp/dist/cli.js"],
      "cwd": "/path/to/memory-journal-mcp",
      "env": {
        "LOG_LEVEL": "debug",
        "DB_PATH": "/path/to/test.db",
        "GITHUB_TOKEN": "your_token_here",
        "PROJECT_REGISTRY": "{\"my-repo\":{\"path\":\"/path/to/repo\",\"project_number\":1}}",
        "ALLOWED_IO_ROOTS": "/path/to/repo",
        "AUTO_REBUILD_INDEX": "true"
      }
    }
  }
}
```

---

**Next:** Learn about [Tools](Tools) or check [Installation](Installation).
