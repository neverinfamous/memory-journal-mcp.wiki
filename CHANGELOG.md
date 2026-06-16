# Wiki Changelog

## 2026-06-15: Exhaustive Wiki Documentation Audit

### General
- Conducted an exhaustive audit of the `memory-journal-mcp.wiki` repository.
- Systematically removed over 20 hardcoded version numbers (e.g. `v3.0.0`, `v2.1.0`, `v4.5.0`) from 24 files to prevent the documentation from becoming stale. Replaced them with version-agnostic phrasing such as "Recently added" or "Included by default".
- Verified that all tool counts accurately reflect 100 tools across 10 groups, and prompt/resource counts are fully accurate.

### _Sidebar
- Added missing `Copilot-Integration` link to the AI Integration section.

## 2026-06-13: Tool Count and Filter Math Correction

### Tool-Filtering
- Fixed stale tool count in `core` group tools enumeration (updated from 7 to 8 tools).
- Recalculated and corrected token savings and percentage math in Token Efficiency section for `No Admin`, `No GitHub`, `Focused`, `Minimal Search`, and `Core Only`.
- Updated preset filter counts (`starter`: 15, `essential`: 9, `readonly`: 23).

### Tools
- Synchronized `-github`, `-github,-analytics`, `starter`, `essential`, and `readonly` filter subset counts with the correct current tool registry totals.

## 2026-06-13: Architecture Module Tree Sync

### Architecture
- Fixed the module directory tree to accurately reflect the latest v8.0 refactoring.
- Updated the structure for `cli/`, `codemode/api/`, `handlers/tools/`, `server/mcp-server/`, and `vector/vector-search-manager/` modules.


## 2026-06-10: Execution Enhancements & Optimistic Concurrency Sync

### Code-Mode
- Documented the `hasMore` convenience boolean injected during pagination results.
- Documented the `auto_version: true` automatic injection in update tools for optimistic concurrency control.
- Highlighted the `context` parameter for large strings to avoid template escaping bugs.
- Noted the URI-aware `readResource` error handler inside the sandbox.

### Tools
- Added `expected_version` parameter documentation to `update_entry`, `team_update_entry`, `batch_update_entries`, and `team_batch_update_entries` to support optimistic concurrency control.
- Added `version` field to the output documentation of update operations.

### Skills
- Added the `mj-mcp-heal` skill (codebase healing for anti-hallucination guardrails and server optimization; renamed from `mj-mcp-optimize`) to the Native Agent Skills list.

## 2026-06-10: Exhaustive Documentation Parity Audit (Tools & Resources)

### Tools
- Removed duplicate team author alias tools from `Tools.md` to correctly reflect the 44 team tools documented.

### Resources & Prompts
- Verified exact parity of the 57 resources listed in `Resources.md` against source of truth.
- Verified exact parity of the 19 workflow prompts listed in `Prompts.md` against source of truth.
## 2026-06-10: Doc-Audit Wiki Parity Sync

### Configuration
- Corrected documentation of `MCP_CORS_ORIGIN` to properly reflect the canonical environment variable `CORS_ORIGIN` in `Configuration.md` and `HTTP-Transport.md`.

### Tools & Architecture
- Corrected team tool counts from 43 to 44 across `Architecture.md`, `Tools.md`, and `Team-Collaboration.md` following the introduction of `team_import_external`.

### Code Mode & Filtering
- Fixed stale tool counts in `Code-Mode.md` (updated from 88 to 99 tools).
- Fixed stale token math and `admin` group count in `Tool-Filtering.md` to accurately reflect the 11 admin tools and 99 total tools.

## 2026-06-10: Exhaustive Documentation Parity Audit

### Resources
- Synchronized documentation to reflect the final resource count of 57 (51 core: 33 static + 18 template, plus 6 aliases) across all references (Home, Resources, Quick-Start, Installation, Architecture).
- Added multi-project `{repo}` URI template variations for `memory://graph/actions`, `memory://actions/recent`, `memory://github/rate-limit`, `memory://kanban/{project_number}`, and `memory://kanban/{project_number}/diagram` to `Resources.md`.

### Configuration
- Added missing `(env: PRUNE_OLDER_THAN_DAYS)` tag to the `--prune-older-than-days` flag.
- Added missing `ARCHIVE_OLDER_THAN_DAYS` and `HARD_DELETE_OLDER_THAN_DAYS` env vars and flags to the Auto-Prune Configuration table.

## 2026-06-10: Rate Limit Resource Documentation Sync

### Resources
- Updated total resource count from 55 to 56 (50 core: 33 static + 17 template, plus 6 aliases).
- Added missing `memory://github/rate-limit` to documented resource listings.

## 2026-06-09: Exhaustive Documentation Audit Parity

### Overview
- Executed comprehensive doc-audit workflow against `memory-journal-mcp.wiki` to align 32 files with the latest server state (v8.0.1+).

### Capabilities
- Updated total resource count from 54 to 55 (49 core: 32 static + 17 template, plus 6 aliases).
- Added missing `memory://metrics/resources` to documented resource listings.
- Verified and synced tool count to 99 tools across 10 groups.
- Verified missing team IO tools and flag tools were properly documented across all pages.


## 2026-06-09: Tool Count & External Import Parity Sync

### Configuration
- Added documentation for `ADDITIONAL_TEAM_DBS` environment variable mapping support and `--additional-team-dbs` CLI flag.

### Tools & Tool Filtering
- Synchronized tool count references from 97 to 99 across Home, Architecture, Installation, Tool-Filtering, Tools, Quick-Start, and Code-Mode following the addition of the `import_external` and `team_import_external` tools.
- Added documentation for `import_external` and `team_import_external` to the Tools Reference.
- Updated `io` and `team` group tool counts in Tool-Filtering.md.
- Updated `TEAM_DB_PATH` and resource counts in DOCKER_README.md, Home, and Installation.

## 2026-06-09: Scheduled Reports Documentation Sync

### Configuration
- Added documentation for `--report-interval`, `--report-webhook-url`, `--report-webhook-auth`, and `--report-content-type` CLI flags and their corresponding environment variables.
- Updated the Automated Scheduler section to include Report Generation.

### Resources
- Updated resource count from 53 → 54 (48 core: 31 static + 17 template, plus 6 aliases) across Resources introduction.
- Added `memory://insights/reports` resource documentation.

## 2026-06-09: Encryption Key Documentation Sync

### Configuration
- Synchronized `DB_ENCRYPTION_KEY` documentation across `Configuration.md` environment variables reference table and core configuration templates.

## 2026-06-08: Runtime Configuration Tool Count Sync

### Documentation Parity
- Synchronized tool count references from 96 to 97 across Home, Architecture, Installation, Tool-Filtering, Tools, Quick-Start, and Code-Mode following the addition of the `update_configuration` tool.
- Added `update_configuration` tool parameter definitions and examples to Tools Reference.

## 2026-06-07: Auto-Prune and Metrics Doc-Audit Sync

### Configuration
- Added documentation for `--prune-dry-run` and `--prune-exclude-tags` CLI flags and their corresponding `PRUNE_DRY_RUN` and `PRUNE_EXCLUDE_TAGS` environment variables.
- Added documentation for `--persist-metrics` and `--metrics-path` CLI flags and their corresponding `PERSIST_METRICS` and `METRICS_PATH` environment variables.
- Updated the Auto-Prune (Garbage Collection) section to explain dry runs and tag exclusions.

## 2026-06-07: Tool Count Audit Sync

### Documentation Parity
- Synchronized tool count references from 95 to 96 across Home, Architecture, Installation, Tool-Filtering, Tools, Quick-Start, and Code-Mode following the addition of the `search_audit_log` tool.

## 2026-06-06: Latency Percentiles Resource Sync

### Resources
- Updated resource count from 52 → 53 (47 core: 30 static + 17 template, plus 6 aliases) across Resources introduction.
- Added `memory://metrics/latency` resource documentation (per-tool p50/p95/p99 percentiles, min/max, sample counts).

## 2026-06-06: Tool Count Correction Audit

### Documentation Parity
- Reverted tool count claims across all documentation from 100 to 95. The addition of the 5 new alias tools brought the total from 90 to 95, not 100.
- Synchronized tool count references in Home, Architecture, Installation, Tool-Filtering, Tools, Quick-Start, and Code-Mode.

## 2026-06-03: Search Parameters Documentation Sync

### Tools
- Added missing documentation for `include_facets`, `include_highlights`, `fts_weight`, and `semantic_weight` parameters to `search_entries` and `team_search` in the Tools Reference.

## 2026-06-01: Documentation Audit Sync (History & Recovery Tools)

### Tools
- Added missing documentation for `get_entry_history` to the Core CRUD Tools section.

## 2026-06-01: Database Migrations Sync

### Schema
- Replaced outdated `version 1.1.3` inline migrations text with a comprehensive guide to the new versioned schema migrations framework (001-007) and its self-healing backward-compatibility strategy in Schema Reference.

### Architecture
- Added `migrations/` module layout to the directory tree and updated the database adapter responsibilities to include versioned schema migrations (001-007) in Architecture Reference.

## 2026-06-01: Performance Indexes Sync

### Schema
- Added three performance-optimizing indexes (`idx_memory_journal_active_timestamp`, `idx_memory_journal_active_recent`, and `idx_memory_journal_type_timestamp`) to the `memory_journal` table schema documentation.

## 2026-06-01: Documentation Audit and Parity Sync

### Resources
- Updated resource count from 46 → 52 (46 core: 29 static + 17 template, plus 6 aliases) across Home, Installation, Quick-Start, and Resources references.
- Added a new "Alias Resources" section to the Resources Reference documentation describing the 6 URIs mapped back to canonical equivalents.

### Configuration & Rules
- Updated behaviors in Home, Installation, and Configuration to document the new `project_number` fallback resolution (tool inputs, workspace project registry, and `DEFAULT_PROJECT_NUMBER` server settings).

## 2026-06-01: Soft-Delete Recovery and Archiving Sync

### Tools
- Added documentation for `restore_entry`, `list_deleted_entries`, `team_restore_entry`, and `team_list_deleted_entries` under Core CRUD, Search, and Admin groups.
- Updated tool count from 79 → 84 across all references.
- Updated `search` group count from 4 → 5 tools.
- Updated `admin` group count from 8 → 9 tools.
- Updated `team` group count from 31 → 33 tools.

### Schema
- Added `is_archived` column to the `memory_journal` table schema documentation.
- Added `entry_revisions` table schema documentation for persistent version history tracking.
- Marked the "Versions table" under Schema Evolution Future Additions as implemented in v8.0.1.

### Code-Mode
- Updated API Groups table and aliases to include `restoreEntry`, `listDeletedEntries`, and their team variants.
- Updated tool count references from 80 → 84.

## 2026-06-01: Pagination and Metrics Documentation Sync

### Tools
- Added documentation for `cursor` parameter and `next_cursor` output to `search_entries`, `search_by_date_range`, `get_recent_entries`, `team_get_recent`, `team_search`, and `team_search_by_date_range` endpoints.

### Performance
- Corrected stale tool count metrics from 67 → 79 in Token Efficiency and Tool Dispatch Cache sections.

## 2026-06-01: Batch Operations Documentation Sync

### Tools
- Added documentation for `batch_create_entries`, `batch_update_entries`, and `batch_delete_entries` (and team equivalents) under the Admin sections.
- Updated tool count from 73 → 79 across all references.
- Updated `admin` group count from 5 → 8 tools.
- Updated `team` group count from 28 → 31 tools.

### Code-Mode / Architecture / Home
- Updated tool count references from 73 → 79.

## 2026-05-31: Security and Code Mode Consistency Audit

### Code-Mode
- Updated static validation rules count to accurately reflect 18 static regex rules.
- Expanded the static validation rules table to enumerate all 18 rules individually, splitting previously grouped rows (`global.*` / `globalThis.*` and `http.*` / `https.*`).

### Security
- Updated the **Supported Versions** table to correctly state `Node.js 26.x (LTS)` and `node:26-alpine`, synchronizing with recent Dockerfile upgrades.
- (Repository `SECURITY.md` was also synced to match these Node.js version updates).

## 2026-05-31: Exhaustive Documentation Parity Audit Completion

### Code-Mode
- Corrected method canonical names in the examples table (`getVectorIndexStats`, `teamPassFlag`, `teamResolveFlag`) to match their actual implementation in `api-constants.ts`.

### Schema
- Updated FTS5 virtual table documentation to use the correct table name `fts_content` (instead of `memory_journal_fts`) and detailed its content-sync triggers.
- Documented the `analytics_snapshots` table which persists digest and analytics data.
- Updated `embeddings` table documentation to mark it as legacy, noting active embeddings use the sqlite-vec `vec0` virtual table.
- Added the `author` column to the `memory_journal` schema for Team databases.

### Tools
- Added missing Team Collaboration tools: `team_export_markdown`, `team_import_markdown`.
- Added missing Team Flag tools: `team_list_flags`, `team_update_flag`, `team_get_flag_analytics`.
- Renamed flag tools to match MCP naming conventions: `pass_team_flag` -> `team_pass_flag` and `resolve_team_flag` -> `team_resolve_flag`.
- Updated the Quick Reference table to include the missing team tools and reflect the corrected flag tool names.

## 2026-05-31: Wiki Documentation Parity Sync (Tools & Architecture)

### Tools
- Synchronized `create_entry` parameter definitions (`project_number` optional, added `project_owner`, `share_with_team`, deprecated `auto_context`).
- Synchronized `search_entries` parameters (added `mode`, `tags`, `entry_type`, `start_date`, `end_date`, `include_team`).
- Synchronized `search_by_date_range` parameters (added `limit`, `include_team`).
- Synchronized `semantic_search` parameters (`query` optional, added `entry_id`, `tags`, `entry_type`, `start_date`, `end_date`, `hint_on_empty`, `include_team`).

### Architecture
- Corrected team tool count discrepancy from 25 to 28 in the directory tree.

### Visualization
- Removed "Future Enhancements" section as these items are now formally tracked in the central assessment roadmap.

## 2026-05-31: Wiki Documentation Audit and Parity Sync

### Schema
- Synchronized `ENTRY_TYPES` enumeration with source schemas, adding 10 missing types (e.g., `technical_note`, `development_note`, `flag`, `adversarial_review`, `copilot_validation`).

### Code-Mode
- Added "Discovery & Introspection" section.
- Documented runtime `.schema()` introspection for dynamic parameter discovery.
- Documented dynamic TypeScript definition injection (`.d.ts`) for IDE agent type safety.

### _Sidebar
- Corrected casing of `CHANGELOG` link to exactly match the target file name.

## 2026-05-31: Deprecated Help Resources and Audit Sync

### Architecture
- Removed references to deprecated static help files (`codemode.md`, `gotchas.md`, `server-access.md`) from module directory tree
- Updated help resource count from 3 to 2

### Home
- Removed `gotchas` from the resources guide capability list

### Installation
- Removed `memory://help/gotchas` from the static resources enumeration

### Quick-Start
- Updated total resource count from 38 to 47 to match the current capability set
- Removed `gotchas` from the resources list

### Resources
- Removed the deprecated `memory://help/gotchas` resource documentation section
## 2026-05-30: Hush Protocol Flag Extension Tools

### Team-Collaboration
- Added `team_list_flags`, `team_update_flag`, `team_get_flag_analytics` tool documentation with parameter tables and response examples
- Updated tool count from 25 → 28, sub-category count from 9 → 10, flag sub-category from 2 → 5
- Updated resource count from 4 → 5
- Added `memory://flags/history` resource documentation

### Hush-Protocol
- Added three new tool sections (`team_list_flags`, `team_update_flag`, `team_get_flag_analytics`)
- Updated toolset description from "two operations" to "five tools"
- Added `memory://flags/history` resource section
- Updated Code Mode API listing with full lifecycle methods

### Tools
- Updated tool count from 70 → 73 in header and Code Mode reference

### Code-Mode
- Updated tool count from 70 → 73 across all references
- Added `teamListFlags`, `teamUpdateFlag`, `teamGetFlagAnalytics` to `mj.team` API table
- Added `listFlags()`, `updateFlag()`, `flagAnalytics()` method aliases

### Tool-Filtering
- Updated tool count from 70 → 73 across all references and token savings calculations
- Updated team group from 25 → 28 tools with new tool names
- Updated `full` preset from 70 → 73

### Resources
- Updated resource count from 46 → 47
- Added `memory://flags/history` resource documentation

### Home
- Updated tool count from 70 → 73, resource count from 46 → 47, team tools from 25 → 28

### Architecture
- Updated tool count from 70 → 73 in architecture diagram and module tree
- Updated team tools from 25 → 28 and flag tools from 2 → 5
- Added `flag-extension-tools.ts` to module directory tree

### Installation
- Updated tool count from 70 → 73, resource count from 46 → 47 (28 → 29 static)
- Added `memory://flags/history` to static resource list
- Added `team_list_flags`, `team_update_flag`, `team_get_flag_analytics` to tool enumeration

### Quick-Start
- Updated tool count from 70 → 73, resource count from 37 → 38 (24 → 25 static)

## 2026-05-30: Project Number Schema Enforcement Documentation

### Tools
- Updated `create_entry` documentation to explicitly list `project_number` as a required parameter.
- Updated `team_pass_flag` parameter list to correctly identify `project_number` as strictly required rather than optional.

### Hush-Protocol
- Corrected the `team_pass_flag` parameter documentation, marking `project_number` as strictly required to bind flags to a specific GitHub project context.

## 2026-05-30: Wiki Documentation Audit and Remediation

### Resources
- Updated the total resource count from 38 to 46 in the introduction to accurately reflect the 46 available resources (28 static + 18 template) documented throughout the file.

### Tools
- Added missing IO Markdown tools (`export_markdown`, `import_markdown`) to the body under "Analytics & Export Tools" and to the quick reference table.
- Corrected the Team Collaboration tools intro paragraph to specify "25 tools" instead of "20 tools".

## 2026-05-30: Session Briefing Documentation Enhancements

### Configuration
- Updated the "Customizing the Session Briefing" section to reflect the latest ambient context additions: workspace paths, prioritized gatekeeper CI runs, exact code-map availability paths, capability statuses, and `memory://metrics/summary` breadcrumbs.
- Note: Main repository `README.md` and `DOCKER_README.md` were also synchronized to include these unreleased capabilities.

## 2026-05-27: Doc-Audit Verification Pass

- Executed complete doc-audit workflow against memory-journal-mcp and memory-journal-mcp.wiki.
- Verified file size constraints (DOCKER_README.md) and configuration consistency (OAUTH_CLOCK_TOLERANCE).
- No wiki files required modification during this pass.

## 2026-05-27: Prompt Documentation Corrections

### Prompts
- Fixed `flag-dashboard` documentation to include the optional `flag_type` argument (was incorrectly listed as no arguments)
- Updated Quick Reference table to show `flag_type` for `flag-dashboard`

### Architecture
- Added missing `adversarial.ts` module to the prompts directory tree (contains `adversarial-plan-review`)
- Prompt module breakdown now correctly sums to 19 (11 workflow + 6 GitHub + 1 adversarial + 1 team)

## 2026-05-26: Flag Dashboard Prompt & Hush Protocol Enhancements

### Prompts
- Added `flag-dashboard` prompt documentation with severity grouping, staleness detection, sample output, and requirements
- Added `flag-dashboard` to Quick Reference table
- Updated prompt count from 18 → 19 across all pages (header, Installation, Quick-Start)

### Hush-Protocol
- Added **Triage Dashboard** section documenting the `/flag-dashboard` prompt for guided flag prioritization
- Added **Standup & Retro Integration** section documenting automatic flag signal injection into `prepare-standup` and `prepare-retro`

### Installation
- Fixed stale "17 workflow prompts" reference in AntiGravity IDE section → 19

### Quick-Start
- Fixed stale "17 workflow prompts" reference in Next Steps → 19

## 2026-05-25: Source Schema & Validation Alignment

### Tools
- Synchronized `ENTRY_TYPES` enumeration to explicitly list all 24 schema types (including `milestone`, `technical_note`, `plan_draft`, etc.)
- Added missing `source` field documentation to the `create_entry` tool parameter list
- Documented `searchMode` and `degraded` fallback flags in the `get_recent_entries` output details

### Code-Mode
- Corrected the static validation documentation to accurately state 16 block rules instead of 18

## 2026-05-25: Upgraded Session Briefing Documentation

### Resources
- Synchronized documentation to reflect the final resource count of 46 (28 static + 18 template) across all references
- Rewrote the `memory://briefing` capability summary to holistically describe its new adaptive contextual features (live CI health, Git status, path routing, unreleased changes)

### Architecture
- Corrected the listed analytics tool count in the team module directory tree from 2 to 3 to accurately reflect `team_get_collaboration_matrix`.

### Quick-Start
- Updated briefing contents list and token estimate (~300 → ~350 tokens)

## 2026-05-24: Tool Count Correction

### Tool-Filtering
- Corrected the listed tool count for the `readonly` group from 18 to 17 tools to reflect the actual group composition.

## 2026-05-23: Doc-Audit Completeness Pass

### Configuration
- Added 13 missing CLI flags to the flags table: scheduler intervals (`--backup-interval`, `--keep-backups`, `--vacuum-interval`, `--rebuild-index-interval`, `--digest-interval`), audit logging (`--audit-log`, `--no-audit-redact`, `--audit-reads`, `--audit-log-max-size`), security (`--allowed-io-roots`, `--trust-proxy`, `--public-origin`, `--oauth-allow-plaintext-loopback`)
- Added 6 missing environment variables to the env vars list: `ALLOWED_IO_ROOTS`, `PUBLIC_ORIGIN`, `OAUTH_ALLOW_PLAINTEXT_LOOPBACK`, `MCP_HOST`, `MCP_RATE_LIMIT_MAX`, `MCP_ENABLE_HSTS`
- Added Auto-Prune (Garbage Collection) section under Advanced Configuration with importance score explanation, tuning presets, and safety notes

## 2026-05-23: Feature Documentation Parity

### Configuration
- Added `--prune-older-than-days`, `--prune-importance-threshold`, `--codemode-internal-full-access` CLI flags
- Added `PRUNE_OLDER_THAN_DAYS`, `PRUNE_IMPORTANCE_THRESHOLD`, `CODEMODE_INTERNAL_FULL_ACCESS` environment variables

### Code-Mode
- Added "Internal Full Access" section documenting `CODEMODE_INTERNAL_FULL_ACCESS` for bypassing tool filter inside sandbox

### Architecture
- Added `auto-prune.ts` to server module directory listing
- Replaced stale monolithic `server-instructions.md` with modular `server-instructions/` directory layout (7 source files + README)

## 2026-05-23: Documentation Parity Sync

- Initialized standard wiki changelog to separate wiki documentation updates from the main codebase repository updates.
