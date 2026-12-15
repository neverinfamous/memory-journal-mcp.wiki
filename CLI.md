# CLI Reference

> [!TIP]
> **Value Proposition:** The Memory Journal CLI empowers developers to seamlessly manage, administer, and troubleshoot their project's memory directly from the terminal, bypassing the need for an AI agent to perform routine database operations.

The Memory Journal CLI provides complete administrative control for managing and configuring your environment:

```bash
memory-journal-mcp [command] [options]
```

If no command is provided, it defaults to `serve` (starts the MCP server). Passing `--help --json` outputs a machine-readable JSON CLI manifest of all commands, options, arguments, and AI usage instructions. The CLI also automatically normalizes `snake_case` long flags (e.g., `--project_number`, `--expected_version`) to `kebab-case` (`--project-number`, `--expected-version`).

## Server Options

| Option                       | Default               | Description                                         |
| ---------------------------- | --------------------- | --------------------------------------------------- |
| `--config <path>`            | (none)                | Path to configuration file (.yaml, .yml, .json) (env: `MEMORY_JOURNAL_CONFIG`) |
| `--dump-config`              | `false`               | Print effective configuration and exit |
| `--transport <type>`         | `stdio`               | Transport type: `stdio` or `http` (env: `TRANSPORT`) |
| `--stdio`                    | `false`               | Shortcut for `--transport stdio`                    |
| `--http`                     | `false`               | Shortcut for `--transport http`                     |
| `--port <number>`            | `3000`                | HTTP port (for http transport) (env: `PORT`)        |
| `--server-host <host>`       | `localhost`           | HTTP bind address (env: `MCP_HOST` or `HOST`)  |
| `--stateless`                | `false`               | Use stateless HTTP mode (no session management) (env: `STATELESS`) |
| `--db <path>`, `--database <path>` | `./memory_journal.db` | Database path (env: `DB_PATH`)                |
| `--tool-filter <filter>`     | (none)                | Tool filter string (e.g., "starter", "codemode", "core,search") (env: `MEMORY_JOURNAL_MCP_TOOL_FILTER` / config: `toolFilter`) |
| `--default-project <number>` | (none)                | Default GitHub Project number (env: `DEFAULT_PROJECT_NUMBER`) |
| `--embedding-model <id>`     | `Xenova/all-MiniLM-L6-v2` | HuggingFace feature extraction model for semantic search (env: `EMBEDDING_MODEL`) |
| `--auto-rebuild-index`       | `false`               | Rebuild missing vectors on server startup without forcing full v1→v2 re-embeds (env: `AUTO_REBUILD_INDEX`) |
| `--auto-upgrade-vectors`     | `false`               | Automatically upgrade stale v1 vectors to v2 in the background (throttled, 15s post-boot) even on large (>1,000 entry) databases; small corpora (<=1,000 entries) auto-upgrade 15s post-boot (env: `AUTO_UPGRADE_VECTORS` / config: `autoUpgradeVectors`) |
| `--log-level <level>`        | `info`                | Log level: `debug`, `info`, `warning`, `error` (env: `LOG_LEVEL`) |
| `--instruction-level <level>` | `detailed`           | Server instruction verbosity: `essential`, `detailed`, or `full` (env: `INSTRUCTION_LEVEL`) |
| `--cors-origin <origins>`    | (blank)               | CORS allowed origins (comma-separated, exact-match only) (env: `CORS_ORIGIN` or `MCP_CORS_ORIGIN`) |
| `--auth-token <token>`       | (none)                | Bearer token for HTTP authentication (env: `MCP_AUTH_TOKEN`) |
| `--default-workspace-id <id>`| `(unset)`             | When unset, entry resolution uses workspace id `default` (env: `DEFAULT_WORKSPACE_ID`) |
| `--codemode-max-result-size <bytes>` | `102400`      | Max Code Mode result payload in bytes (env: `CODE_MODE_MAX_RESULT_SIZE`) |
| `--enable-hsts`              | `false`               | Send HSTS header on HTTP responses (env: `MCP_ENABLE_HSTS`)  |
| `--team-db <path>`, `--team-database <path>` | (none) | Path to team database file (enables team tools) (env: `TEAM_DB_PATH`) |
| `--additional-team-dbs <json>` | (none)            | Additional team database mappings as JSON (env: `ADDITIONAL_TEAM_DBS`) |
| `--team-default-role <role>` | `denied`              | Default role for unrecognized team authors (env: `TEAM_DEFAULT_ROLE`) |
| `--team-admin <name>`        | (none)                | Bootstrap this author as admin (headless mode) (env: `TEAM_ADMIN`) |
| `--allowed-io-roots <paths>` | (none)                | Comma-separated absolute paths for filesystem jailing (env: `ALLOWED_IO_ROOTS`) |
| `--trust-proxy`              | `false`               | Trust reverse proxy headers e.g. X-Forwarded-For (env: `TRUST_PROXY`) |
| `--public-origin <url>`      | (none)                | Public HTTP server origin for RFC 9728 OAuth Protected Resource Metadata and Host allowlisting (env: `PUBLIC_ORIGIN`) |
| `--oauth-enabled`            | `false`               | Enable OAuth 2.1 authentication (env: `OAUTH_ENABLED`) |
| `--auth-scopes <scopes>`     | `read`                | Valid scopes for static Bearer token authentication (env: `MCP_AUTH_SCOPES`, defaults to `read`) |
| `--oauth-issuer <url>`       | (none)                | OAuth issuer URL (env: `OAUTH_ISSUER`) |
| `--oauth-audience <aud>`     | (none)                | Expected JWT audience claim (env: `OAUTH_AUDIENCE`) |
| `--oauth-jwks-uri <url>`     | (none)                | JWKS endpoint for token verification (env: `OAUTH_JWKS_URI`) |
| `--oauth-clock-tolerance <s>` | `60`                 | Clock skew tolerance for JWT validation (seconds) (env: `OAUTH_CLOCK_TOLERANCE`) |
| `--oauth-allow-plaintext-loopback` | `false`         | Allow plaintext loopback OAuth issuer (dev only) (env: `OAUTH_ALLOW_PLAINTEXT_LOOPBACK`) |
| `--briefing-importance-threshold <threshold>` | `0.3` | Min importance score (0.0 to 1.0; `0` = disable filtering) for an entry to be included in briefing (env: `BRIEFING_IMPORTANCE_THRESHOLD`) |
| `--briefing-entries <n>`     | `3`                   | Journal entries in briefing (`0` = hide) (env: `BRIEFING_ENTRY_COUNT`) |
| `--briefing-commits <n>`     | `3`                   | Number of commits to include in the briefing context (`0` = hide) (env: `BRIEFING_COMMIT_COUNT`) |
| `--briefing-summaries <n>`   | `1`                   | Session summaries in briefing (`0` = hide) (env: `BRIEFING_SUMMARY_COUNT`) |
| `--briefing-include-team` / `--no-briefing-include-team`    | `false`               | Include (or force-exclude, overriding env/config) team DB entries in briefing (env: `BRIEFING_INCLUDE_TEAM`) |
| `--briefing-milestones <n>`  | `3`                   | Milestones to list in briefing (0 = hide) (env: `BRIEFING_MILESTONE_COUNT`) |
| `--briefing-issues <n>`      | `0`                   | Issues to list in briefing (0 = hide) (env: `BRIEFING_ISSUE_COUNT`) |
| `--briefing-prs <n>`         | `0`                   | PRs to list in briefing (0 = hide unless `BRIEFING_PR_STATUS=true`; legacy alias: `--briefing-pr-count <n>`, `--briefing-prs` wins when both are set) (env: `BRIEFING_PR_COUNT`) |
| `--briefing-pr-status` / `--no-briefing-pr-status`       | `false`               | Show (or force-hide) PR status breakdown (open/merged/closed) (env: `BRIEFING_PR_STATUS`) |
| `--rules-file <path>`        | (none)                | Path to user rules file served by `memory://rules` (env: `RULES_FILE_PATH`) |
| `--skills-dir <path>`        | (none)                | Path to user skills directory served by `memory://skills` (env: `SKILLS_DIR_PATH`) |
| `--workflow-summary <text>`  | (none)                | Workflow summary for `memory://workflows` resource (env: `MEMORY_JOURNAL_WORKFLOW_SUMMARY`) |
| `--briefing-workflows <n>`   | `0`                   | Workflow runs to list in briefing (0 = hide) (env: `BRIEFING_WORKFLOW_COUNT`) |
| `--briefing-workflow-status` / `--no-briefing-workflow-status` | `false`               | Show (or force-hide) workflow status breakdown in briefing (env: `BRIEFING_WORKFLOW_STATUS`) |
| `--briefing-copilot` / `--no-briefing-copilot`         | `false`               | Aggregate (or force-hide) Copilot review state across PRs (env: `BRIEFING_COPILOT_REVIEWS`, alias `BRIEFING_COPILOT`; `BRIEFING_COPILOT_REVIEWS` wins) |
| `--briefing-graph` / `--no-briefing-graph` | `true`   | Enable or disable relationship graph pivots & 14-day linkage hints in briefing (env: `BRIEFING_GRAPH`) |
| `--briefing-insights` / `--no-briefing-insights` | `true` | Enable or hide the briefing Insights row (and Graph `🔗 density` metric) and its GitHub repo stats/traffic calls and analytics digest (env: `BRIEFING_INSIGHTS`) |
| `--archive-older-than-days <days>` | `0`               | Archive active entries older than N days with importance below threshold (env: `ARCHIVE_OLDER_THAN_DAYS`, 0 = disabled) |
| `--prune-older-than-days <days>` | `0`               | Soft-delete entries older than N days with importance below threshold on startup (env: `PRUNE_OLDER_THAN_DAYS`, 0 = disabled) |
| `--hard-delete-older-than-days <days>` | `0`               | Permanently delete soft-deleted entries that have been dead for N days (env: `HARD_DELETE_OLDER_THAN_DAYS`, 0 = disabled) |
| `--prune-importance-threshold <n>` | `0.15`          | Importance score threshold (0.0–1.0) — entries below this are pruned (env: `PRUNE_IMPORTANCE_THRESHOLD`) |
| `--prune-dry-run`            | `false`               | Log auto-prune candidates without actually deleting them (env: `PRUNE_DRY_RUN`) |
| `--prune-exclude-tags <tags>` | (none)               | Comma-separated tags to exclude from auto-prune (env: `PRUNE_EXCLUDE_TAGS`; recommended: `architecture,important,keep,never-prune,reference,agent-friction,agent-friction-deferred` so open/deferred friction survives short retention windows) |
| `--codemode-internal-full-access` | `false`          | Bypass tool filter inside Code Mode sandbox (all groups accessible via `mj.*`) (env: `CODEMODE_INTERNAL_FULL_ACCESS`) |
| `--audit-log <path>`         | (none)                | JSONL audit log path, or `stderr` for containers (env: `AUDIT_LOG_PATH`, fallback: `MEMORY_JOURNAL_AUDIT_LOG`) |
| `--audit-redact` / `--no-audit-redact` | `redact=true` | Enable or disable redaction of tool arguments in audit entries (env: `AUDIT_REDACT`) |
| `--audit-reads`              | `false`               | Log read-scoped tool calls in addition to write/admin (env: `AUDIT_READS`) |
| `--audit-log-max-size <bytes>` | `10485760`          | Max audit log file size in bytes before rotation (env: `AUDIT_LOG_MAX_SIZE`) |
| `--agent-healing` / `--no-agent-healing` | `healing=true` | Enable or disable autonomous MCP tool and parameter healing/interception (env: `MCP_AGENT_HEALING`) |
| `--max-tool-input-elements <count>` | `25000`        | Maximum number of array/object elements allowed in tool input arguments (`0` = disabled, env: `MAX_TOOL_INPUT_ELEMENTS`) |
| `--metrics-export <format>`  | (none)                | Metrics export format (e.g. prometheus) (env: `METRICS_EXPORT`) |
| `--metrics-port <port>`      | `9465` (when `--metrics-export prometheus` is active; host via `MJ_METRICS_HOST`, default `127.0.0.1`) | Dedicated port for exposing Prometheus `/metrics` endpoint (env: `MJ_METRICS_PORT`). Fail-closed: skips starting standalone server with a warning when OAuth 2.1 is enabled without a static `--auth-token` / `MCP_AUTH_TOKEN`, and throws a `FATAL` error aborting startup (`process.exit(1)`) when bound to a non-loopback `MJ_METRICS_HOST` without an auth token. |
| `--persist-metrics`          | `false`               | Persist metrics to disk across server restarts (env: `PERSIST_METRICS`) |
| `--metrics-path <path>`      | (none)                | Custom path to the metrics JSON file (env: `METRICS_PATH`) |
| `--json`                     | `false`               | With `--help`, print the command tree as JSON. Per-command `--json` is registered separately on the subcommands that support it. |

### Transport Examples

**stdio (default - for MCP clients):**

```bash
memory-journal-mcp
```

**HTTP stateful (for web clients):**

```bash
memory-journal-mcp --transport http --port 3000 --allowed-io-roots /path/to/allowed/dir
```

**HTTP stateful (bind to all interfaces — required for Docker, set by default in Dockerfile):**

```bash
memory-journal-mcp --transport http --port 3000 --server-host 0.0.0.0 --allowed-io-roots /path/to/allowed/dir --auth-token <token>
```

**HTTP stateless (no-session HTTP):**

```bash
memory-journal-mcp --transport http --port 3000 --stateless --allowed-io-roots /path/to/allowed/dir
```

---

## Subcommands

In addition to starting the server, the CLI provides several subcommands for local administration and scripting. Agent-optimized CLI commands include `search`, `visualize`, `analytics`, `io`, and `admin`.

> [!NOTE]
> **Shared Subcommand Options & Output Streams:** Database-backed subcommands (`exec`, `admin` except `admin audit`, `search`, `session`, `analytics`, `io`, `entry`, `visualize`) inherit the Core, Database, and `--json` / `--no-json` output option groups (`--db` / `--database <path>`, `--team-db` / `--team-database <path>`, `--additional-team-dbs <json>`, `--team-default-role <role>`, `--team-admin <author>`, `--config <path>`, `--dump-config`, `--log-level <level>`, `--max-tool-input-elements <n>`, `--agent-healing` / `--no-agent-healing`, and `--instruction-level <level>`; `exec`, `admin prune`, `admin rebuild-index`, `admin repo-map`, `search`, `session`, `analytics`, `io`, and `visualize` also inherit `--workspace <id>` / `--default-project <number>` / `--default-workspace-id <string>` scoping, and `exec` additionally inherits Vector, Code Mode, and Audit options; `admin audit` inherits Core, Audit, and `--json` / `--no-json` options). All `project` subcommands (`list`, `create`, `update`, `delete`) inherit Core (`--config`, `--log-level`, `--dump-config`, `--max-tool-input-elements`, `--agent-healing` / `--no-agent-healing`, `--instruction-level`) and `--json` / `--no-json` (with `project create` also inheriting Database options). In addition, human-readable mutation confirmations across `admin` (`backup`, `restore`, `vacuum`, `prune`), `entry` (`create`, `update`), and `visualize --out` emit to `stderr` so `stdout` stays pipe-safe for `--json` (`exec`, `search`, `session`, `analytics`, `io`, `admin audit`, and `admin rebuild-index` emit JSON by default unless `--no-json` is passed).
>
> **Native File Flags for JSON:** All CLI subcommands that accept JSON strings (like `--rel` or `--auto-context`) also provide native file flags (e.g., `--rel-file`, `--auto-context-file`, `--metadata`). This eliminates shell quoting friction when agents execute commands.

### Exec

Execute a Code Mode JavaScript file locally without starting a server. This reads the JavaScript file at `<file>` and executes it in the isolated Code Mode VM sandbox via `mj_execute_code` against the local SQLite journal (forcing `codemodeEnabled: true` and bypassing test database path overrides). Emits JSON to `stdout` by default unless `--no-json` is passed (which outputs a one-line plain-text summary instead).

```bash
memory-journal-mcp exec <file> [options]
```

### Admin

Database administration utilities. These are powerful commands, so verify the target database before executing. All database-backed `admin` subcommands accept `--db <path>`, `--config <path>`, and `--json` (`admin audit` reads the audit log file via `--audit-log <path>` and accepts `--config <path>` and `--json`).

```bash
# Export the database to a timestamped backup file (optionally specify --dest <path>)
memory-journal-mcp admin backup [--dest <path>] [--db <path>] [--config <path>] [--json]

# Restore the database from a backup file (Overwrites the current DB!)
memory-journal-mcp admin restore <file> [--db <path>] [--config <path>] [--json]

# Optimize database query planner and flush WAL
memory-journal-mcp admin vacuum [--db <path>] [--config <path>] [--json]

# Run autonomous database pruning
memory-journal-mcp admin prune [--dry-run] [--prune-dry-run] [--exclude-tags <tags>] [--prune-exclude-tags <tags>] [--archive-older-than-days <days>] [--prune-older-than-days <days>] [--hard-delete-older-than-days <days>] [--importance-threshold <n>] [--prune-importance-threshold <n>] [--workspace <id>] [--all-workspaces] [--db <path>] [--config <path>] [--json]

# Search operational telemetry audit logs (reads --audit-log <path>, AUDIT_LOG_PATH, or MEMORY_JOURNAL_AUDIT_LOG; --limit defaults to 100 and emits JSON by default unless --no-json is passed)
memory-journal-mcp admin audit [--audit-log <path>] [--no-audit-redact] [--audit-reads] [--audit-log-max-size <bytes>] [--limit <number>] [--tool <string>] [--user <string>] [--category <string>] [--status <success|error>] [--config <path>] [--json] [--no-json]

# Rebuild semantic search vector index (outputs JSON by default; pass --no-json for plain-text summary)
# Pass --all-workspaces (with --team for Team DB) for unscoped all-workspace / v1->v2 format upgrades; bare --workspace "*" without --all-workspaces and conflicting --all-workspaces + --workspace/--default-project are refused fail-closed.
memory-journal-mcp admin rebuild-index [--team] [--workspace <id>] [--all-workspaces] [--db <path>] [--config <path>] [--json] [--no-json]

# Render a live repository map (mirrors memory://repo-map/{+repo} with git recency, anchors, labels, and code-map discovery; see Repo Maps wiki)
memory-journal-mcp admin repo-map [--repo <name>] [--path <subpath>] [--depth <1-4>] [--max-entries <1-250>] [--git|--no-git] [--anchors|--no-anchors] [--workspace <id>] [--db <path>] [--config <path>] [--json]
```

> See the dedicated **[Repo Maps](Repo-Maps)** guide for query parameters, zero-script setup, curated `AGENT_README.md` labels, and security boundaries.

### Search

Search journal entries, returning results in JSON format optimized for agents. Pass the search query positionally (`<query>`) or via `-q` / `--query <string>` (aliases: `--term <string>`, `--keyword <string>`), and `--limit` defaults to `50`. In the CLI, `--mode auto` (default) runs FTS5 search with fuzzy matching and typo auto-correction enabled, `--mode fts` runs exact FTS5 search, `--mode semantic` runs vector similarity search, and `--mode hybrid` combines vector similarity with FTS5 via `hybridSearch()`.

```bash
memory-journal-mcp search [query] [-q|--query|--term|--keyword <string>] [--mode <auto|fts|semantic|hybrid>] [--limit <number>] [--team] [--db <path>] [--config <path>] [--json]
```

### Session

Search or list journal entries associated with sessions, returning results in JSON format optimized for agents. By default it searches for `"session summary"`, or searches for `"session <args...>"` when positional arguments are supplied.

```bash
memory-journal-mcp session [args...] [-q, --query <string>] [--term <string>] [--keyword <string>] [--mode <mode>] [--limit <number>] [--team] [--workspace <id>] [--db <path>] [--config <path>] [--json]
```

### IO

Import and export database entries. All `io` subcommands emit JSON results to `stdout` by default (pass `--no-json` for a plain-text summary), and `--dir <path>` is required for `io export-markdown`, `io import-markdown`, and `io import-external`.

```bash
# Export database entries to a JSON file
memory-journal-mcp io export-json [--dest <path>] [--db <path>] [--config <path>] [--json]

# Export entries to a directory of markdown files (--dir <path> is required)
memory-journal-mcp io export-markdown --dir <path> [--db <path>] [--config <path>] [--json]

# Import entries from a directory of markdown files
memory-journal-mcp io import-markdown --dir <path> [--db <path>] [--config <path>] [--json]

# Import entries from external knowledge bases (Notion/Obsidian/Logseq)
memory-journal-mcp io import-external --dir <path> --format <notion|obsidian|logseq> [-l, --limit <number>] [--workspace <id>] [--db <path>] [--config <path>] [--json]
```

### Commit

Stage explicit paths, enforce scratch/sensitive/conflict safety guards and `History-*` trailers, and optionally record a linked Memory Journal entry via the bundled commit wrapper.

```bash
memory-journal-mcp commit \
  --msg "type(scope): summary" \
  --impact <0.0-1.0> \
  [--confidence <0.0-1.0>] \
  [--validation <passed|none|failed>] \
  --add <path> [--add <path2>] | --add-file <path> \
  [--no-history | --history "<summary>" | --history-file <path>] \
  [--journal] [--journal-project <number>] [--session-id <id>] \
  [--tags <tag>] [--relate <id[:type]>] [--significance <type>] \
  [--category <cat>] [--cwd <path>] [--no-auto-link] [--dry-run-links]
```

> [!NOTE]
> `--msg` (or first positional argument) and `--impact` are **required**. `--validation` (`passed` | `none` | `failed`) defaults to `passed`, and `--confidence` (`0.0–1.0`) is optional: when omitted, `commit` auto-computes audit-driven dynamic trust across staged files pre-trailer (in-process on Node.js or via bounded `node dist/cli/commands/audit-trust.js --stdin-json` subprocess under Bun, applying `+1` pending semantic edit decay on modified files, `0.25` baseline/new-file fallback, and `0.00` when `--validation failed`) so `History-Confidence:` and `--journal` `trust:` match identically. Pass `--no-history` on trivial commits or `--history` / `--history-file` for a narrative. When `--journal` is set, `workspace_id` and `project_number` auto-resolve in precedence order (`PROJECT_REGISTRY`, `MEMORY_JOURNAL_CONFIG`, `./memory-journal.config.{yaml,yml,json}`, `~/.gemini/config/memory-journal.config.{json,yaml}`, `~/.memory-journal/config.json`). Tag recurring tooling/CLI/hook/skill/rule/MCP friction via `--journal --tags agent-friction` (or `entry create --tags agent-friction`) to feed optional daily `CMS-11` triage. Link same-workspace fixes via `--journal --relate <id>:resolved`; for cross-workspace or host-config fixes (since `linkEntries` requires same-workspace/same-project endpoints), log a brief resolution note in the friction entry's own `(workspace_id, project_number)`. Run `memory-journal-mcp commit --help` for the full option list.

### Visualize

Generate a Mermaid relationship graph from journal entries.

```bash
memory-journal-mcp visualize [--out <path>] [--team] [--workspace <id>] [--db <path>] [--config <path>] [--json]
```

### Analytics

Database analytics and cross-project insights. Both `analytics stats` and `analytics insights` emit formatted JSON to `stdout` by default (pass `--no-json` for a plain-text summary).

```bash
# Get basic database statistics (JSON by default; pass --no-json for plain-text summary)
memory-journal-mcp analytics stats [--team] [--db <path>] [--config <path>] [--json] [--no-json]

# Get cross-project insights (JSON by default; pass --no-json for plain-text summary)
memory-journal-mcp analytics insights [--team] [--db <path>] [--config <path>] [--json] [--no-json]
```

### Project

Manage projects in the memory-journal-mcp global registry. All `project` subcommands (`list`, `create`, `update`, `delete`) support `--config <path>` (or `MEMORY_JOURNAL_CONFIG`) and `--json`; omitting `--number` on `project create` skips automated database initialization (`initialized: false`; pass `--number <n>` to create an initialization entry).

```bash
# Register a new project in the global registry (pass --number <n> to create an initialization entry; omitting it skips DB init)
memory-journal-mcp project create <name> --path <absolute_path> [--number <github_project_number>] [--db <path>] [--team-db <path>] [--config <path>] [--log-level <level>] [--dump-config] [--skip-init] [--json]

# Update an existing project in the registry
memory-journal-mcp project update <name> [--path <absolute_path>] [--number <github_project_number>] [--rename <new_name>] [--config <path>] [--json]

# Remove a project from the registry (`delete` or `remove`)
memory-journal-mcp project delete <name> [--config <path>] [--json]
memory-journal-mcp project remove <name> [--config <path>] [--json]

# List all registered projects
memory-journal-mcp project list [--config <path>] [--json]
```

> [!NOTE]
> Per-project `audit_profile` (`1..32` supplementary/domain audit slugs, default `["doc-audit"]`) and optional `audit_matchers` (`Record<string, string[]>` scoping supplementary/domain slugs to repo-relative path prefixes) are configured via `memory-journal.config.{json,yaml}` (`projectRegistry.<name>.audit_profile` / `audit_matchers`) or MCP `register_project` / `update_project`, and both are preserved automatically when running `memory-journal-mcp project update`. See [Audit-Driven Trust](Audit-Driven-Trust).

### Entry

Manage journal entries directly from the command line without needing an MCP client connection. Content can be supplied via `--file` / `--content-file`, `-c` / `--content`, positional `[content...]`, `stdin` piping, or interactive TTY mode when invoked in a terminal without content flags.

```bash
# Create a new journal entry (positional [args...] are joined as inline content)
memory-journal-mcp entry create [args...] [-f|--file|--content-file <markdown_file>] [--metadata <json_file>] [--auto-link|--no-auto-link] [--dry-run-links] [--json]

# Update an existing journal entry (--expected-version is required for optimistic concurrency control)
memory-journal-mcp entry update --id <number> --expected-version <number> [content] [-f|--file|--content-file <markdown_file>] [--metadata <json_file>] [--target-workspace <id>] [--json]
```

> [!NOTE]
> **Metadata Precedence (`CLI flags > --metadata > YAML frontmatter`):** The `entry create` and `entry update` commands support parsing YAML frontmatter embedded in the markdown file (`-f` / `--file` / `--content-file`) as well as JSON metadata via `--metadata <path>`. Explicit CLI flags take highest priority, overriding `--metadata <path>`, which in turn overrides YAML frontmatter uniformly across all fields including `relationships` (`--rel-file > --rel/--relationships > --metadata > YAML frontmatter`).

**Common Entry Flags:**

- `-f, --file, --content-file <path>`: Load markdown content from a file (recommended over `-c` for long content)
- `-c, --content <string>` (aliases: `--body`, and `-d, --description` on `entry update` only): Raw markdown content string (or pass positional `[args...]` on `create` / `[content]` on `update` / pipe via `stdin`)
- `--expected-version <number>`: **(Required for `update`)** Expected entry version for optimistic concurrency control
- `--id <number>`: **(Required for `update`)** ID of the entry to update
- `--title <title>` (aliases: `-s, --summary` on `entry create` only): Prepend an H1 to content
- `-t, --type <type>` (alias: `--category`): Entry type
- `--significance, --significance-type <type>`: Significance type (e.g. `decision`, `milestone`, `architecture`)
- `--tags <tags>` (alias: `--tag`): Comma-separated tags
- `-p, --project, --project-number <number>`: Project number (accepted on `entry create` and `entry update`). `--metadata` and YAML frontmatter still apply when the flag is omitted.
- `-w, --workspace, --workspace-id <id>`: Workspace ID (`entry create` and `entry update`)
- `--target-workspace <id>`: Explicit destination workspace ID when reassigning an existing entry (`entry update`)
- `--auto-link` / `--no-auto-link` / `--dry-run-links`: Enable/disable heuristic linking or preview candidates (`entry create`, supported identically across personal and `--team` runs and prioritizing non-`commit-narrative` shared-anchor peers)
- `--session, --session-id <id>`: Session ID
- `--trust, --trust-score <number>` (alias: `--confidence`): Trust score (0.0 to 1.0)
- `--impact, --impact-score <number>`: Impact score (0.0 to 1.0)
- `--validation-status <status>` (alias: `--validation`): Validation status (`passed|none|failed`)
- `--related-to <ids>`: Comma-separated entry IDs to relate to
- `--rel, --relationships <json>`: JSON string of relationships (normalizing all 9 legacy relationship aliases — `relates_to`/`related_to`/`duplicates` → `references`, `depends_on` → `blocked_by`, `builds_on`/`continues`/`evolves`/`supersedes` → `evolves_from`, `resolves` → `resolved` — identically across `--rel`, `--rel-file`, `--metadata`, and YAML frontmatter)
- `--auto-context <json>`: JSON string for auto context
- `--metadata <path>`: Load unified metadata JSON from a file (overrides YAML frontmatter; explicit CLI flags take precedence over `--metadata`, including `--rel-file` and `--rel`)
- `--rel-file <path>`: Load relationships JSON from a file
- `--auto-context-file <path>`: Load auto context JSON from a file
- `--team`: Route to team database
- `--json`: Format output as structured JSON

### Standalone Audit-Trust Probe & External Recorder (`dist/cli/commands/audit-trust.js`)

For low-latency pre-trailer trust evaluation from non-Node runtimes (such as Bun `commit.ts`, which cannot load native `better-sqlite3-multiple-ciphers` bindings directly), `memory-journal-mcp` compiles a lightweight standalone entrypoint (`dist/cli/commands/audit-trust.js`, isolated from ONNX/Commander/MCP SDK startup overhead). It exposes both `resolveStagedAuditTrustInProcess(...)` for Node `import()` callers and a `--stdin-json` CLI mode (`node dist/cli/commands/audit-trust.js --stdin-json`) returning `{ trustScore, baselineScore, criticalBlocker, mode }` (`mode: 'git' | 'fast_baseline' | 'fallback'`) over `stdout`. It also exposes a `--record-stdin-json` CLI mode (`node dist/cli/commands/audit-trust.js --record-stdin-json`, implemented in `src/cli/commands/audit-trust-record.ts`) so external audit adapters can persist validated `audit_runs` records in `< 100ms` with identical validation parity to MCP `record_audit_run`.

