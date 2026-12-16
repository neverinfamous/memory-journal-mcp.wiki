# Architecture

> [!TIP]
> **Value Proposition:** Memory Journal MCP Server transforms fragmented AI interactions into a continuous, searchable knowledge graph. It provides persistent project memory across disconnected threads, ensuring context is never lost.

Explore the enterprise-grade architecture powering Memory Journal, designed to provide seamless context retention.

---

## System Overview

Memory Journal is an MCP (Model Context Protocol) server designed to solve the **fragmented AI context problem**. It provides persistent project memory through structured entries, knowledge graph relationships, and intelligent search - enabling AI to access complete development history across disconnected threads.

**Key Components:**

- **MCP Server** - stdio and HTTP/SSE transport for AI client integration
- **TypeScript Modules** - Clean modular architecture with strict type safety
- **SQLite Database** - Persistent storage with FTS5 full-text search (via better-sqlite3)
- **Knowledge Graph** - Entry relationships tracking decision evolution
- **Git/GitHub Integration** - Automatic context capture from version control
- **Semantic Search** - ML-powered similarity via sqlite-vec + @huggingface/transformers

**Architecture Highlight:**

- **Modern TypeScript Architecture** - Complete ground-up rewrite in TypeScript with native SQLite via better-sqlite3
- **Decoupled Workflow Analytics** - Prompts logic for analytics is now fully decoupled from workflow mutations
- **Token Footprint Optimized** - Removed raw git fallback instructions from prompt payloads and added read-only `memory://repo-map/{+repo}` + conditional `code-map.md` discovery for low-token workspace orientation

---

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────┐
│                    MCP Client                            │
│              (Cursor, Claude Desktop, etc.)             │
└─────────────────┬───────────────────────────────────────┘
                  │ stdio (default) or HTTP/SSE
                  │
                  ▼
┌─────────────────────────────────────────────────────────────┐
│              Memory Journal Server                           │
│  ┌────────────────────────────────────────────────────┐     │
│  │    Transport Layer (cli/index.ts / transports/http/)  │     │
│  │  • stdio: StdioServerTransport                     │     │
│  │  • HTTP: NodeStreamableHTTPServerTransport / Handler │     │
│  │  • Legacy SSE: LegacySSEServerTransport            │     │
│  │    - Stateful (default): session management        │     │
│  │    - Stateless (--stateless): no session map       │     │
│  └──────────┬─────────────────────────────────────────┘     │
│             │                                                 │
│  ┌──────────▼──────────────────────────────────────────┐    │
│  │        Handler Layer (handlers/)                     │    │
│  │  ┌─────────┐  ┌─────────┐  ┌──────────────────┐   │    │
│  │  │ Resources│  │  Tools  │  │      Prompts      │   │    │
│  │  │(dynamic) │  │ (suite) │  │    (workflow)     │   │    │
│  │  │          │  │         │  │                   │   │    │
│  │  └─────────┘  └─────────┘  └──────────────────┘   │    │
│  └─────────┬─────────────────────────────────────────┘     │
│            │                                                 │
│  ┌─────────▼───────────┐  ┌─────────────┐  ┌───────────┐  │
│  │ Database Layer     │  │   GitHub    │  │  Vector   │  │
│  │  • sqlite-adapter   │  │ Integration │  │  Search   │  │
│  │  • better-sqlite3  │  │  • API      │  │  Manager  │  │
│  │  • FTS5 search     │  │  • Cache    │  │• sqlite-vec│  │
│  └─────────┬───────────┘  └──────┬──────┘  └─────┬─────┘  │
│            │                      │                │         │
└────────────┼──────────────────────┼────────────────┼─────────┘
             │                      │                │
             │                      │                │
             ▼                      ▼                ▼
    ┌─────────────────┐   ┌────────────────────────┐  ┌──────────────┐
    │SQLite Database  │   │ GitHub API             │  │  ML Models   │
    │ • Native file DB │   │ • Projects v2 (GraphQL)│  │• Transformers│
    │ • FTS5 search    │   │ • REST+Octokit         │  │• sqlite-vec  │
    │ • Relationships │   │ • Kanban               │  │(lazy loaded) │
    └─────────────────┘   └────────────────────────┘  └──────────────┘
```

Stateless mode keeps no session map and rejects Legacy SSE. It still needs a Node process with a local SQLite file.

---

## Modular Architecture

Memory Journal is built on a modern, modular TypeScript architecture:

### Module Organization

```
src/ (TypeScript modules)
├── cli/                                 # CLI implementation
│   ├── index.ts                         # CLI entry point
│   ├── program.ts                       # CLI program definition & Zod validation wrapper
│   ├── program-argv-helpers.ts          # CLI argv normalization, short-flag cluster scanning & help flag helpers
│   ├── option-groups.ts                 # CLI flags and option groups
│   ├── schemas.ts                       # Zod validation schemas for CLI command options
│   ├── default-paths.ts                 # Default DB and team DB path constants
│   ├── dump-config.ts                   # Redacted `--dump-config` diagnostic printer
│   ├── lazy-action.ts                   # Deferred command handler loader
│   ├── register-admin-commands.ts       # Project & admin CLI subcommand registration
│   ├── register-entry-commands.ts       # Entry CLI subcommand registration
│   ├── server-env-keys.ts               # Canonical server environment variable keys
│   ├── server-options-builder.ts        # Server options mapping
│   ├── server-options-groups.ts         # Grouped briefing, auth & team option resolvers
│   ├── server-options-parsers.ts        # Project registry, team DB & IO root parsers
│   ├── server-options-scope.ts          # Startup workspace/project, CORS & JWKS scope resolvers
│   └── commands/                        # Modular CLI command definitions (`admin-repo-map.ts`, `admin.ts`, `analytics.ts`, `audit-trust-env.ts`, `audit-trust-record.ts`, `audit-trust.ts`, `cli-input-reader.ts`, `cli-output.ts`, `db-core.ts`, `db-helper.ts`, `entry-link-helpers.ts`, `entry-payload-helpers.ts`, `entry-payload-parsers.ts`, `entry-payload.ts`, `entry-update-action.ts`, `entry-update-helpers.ts`, `entry.ts`, `exec.ts`, `io-external-helpers.ts`, `io.ts`, `project-config-helper.ts`, `project.ts`, `search.ts`, `serve.ts`, `visualize.ts`)
├── index.ts                             # Module exports
├── version.ts                           # Current package version
├── auth/                                # OAuth 2.1 authentication
│   ├── index.ts                         # Barrel re-export
│   ├── types.ts                         # Auth config & token types
│   ├── auth-context.ts                  # Request-scoped auth context
│   ├── scopes.ts                        # Scope definitions & enforcement
│   ├── scope-map.ts                     # Tool → scope mapping
│   ├── middleware.ts                    # Bearer token extraction
│   ├── token-validator.ts               # JWT/JWKS validation (jose)
│   ├── jwks-custom-fetch.ts             # Pinned HTTPS JWKS fetch (no redirects, 1 MB cap)
│   ├── jwks-ssrf-guard.ts               # SSRF validation & pinned DNS lookup for OAuth/JWKS
│   ├── validation.ts                    # OAuth token validation utilities
│   ├── oauth-resource-server.ts         # RFC 9728 metadata endpoint
│   ├── authorization-server-discovery.ts # RFC 8414 discovery
│   ├── discovery-fetch-helpers.ts       # Discovery HTTPS metadata fetch & Zod validation
│   ├── transport-agnostic.ts            # Auth for stdio/HTTP
│   └── errors.ts                        # Auth-specific error classes
├── codemode/                            # Code Mode sandbox
│   ├── index.ts                         # Barrel re-export
│   ├── types.ts                         # Sandbox types & config
│   ├── api-constants.ts                 # Method registry & aliases
│   ├── constants/                       # Method aliases, examples & positional params (`examples-and-params.ts`, `method-aliases.ts`)
│   ├── normalizers/                     # Parameter normalizers & domain interceptions (`analytics-interceptions.ts`, `backup-interceptions.ts`, `batch-mutation-interceptions.ts`, `domain-tool-interceptions.ts`, `domain-tool-method-sets.ts`, `entry-and-search-interceptions.ts`, `entry-mutation-synthesis.ts`, `execute-code-aliases.ts`, `generic-field-alias-tables.ts`, `generic-field-aliases.ts`, `generic-interceptions-fastpath.ts`, `generic-interceptions.ts`, `github-and-backup-interceptions.ts`, `project-alias-helpers.ts`, `relaxed-json.ts`, `shared-utils.ts`, `staleness-repo-interceptions.ts`)
│   ├── worker/                          # Isolate RPC bridge, prototype hardening, shims & result compactor (`api-proxy-trap.ts`, `execution-rpc-bridge.ts`, `mj-shim-db-domains.ts`, `mj-shim-domains.ts`, `mj-shim-proxy.ts`, `namespace-shims.ts`, `nested-exec-flags.ts`, `nested-exec-payload.ts`, `nested-exec-runner.ts`, `nested-exec-scope.ts`, `nested-exec-snapshot-helpers.ts`, `nested-exec-validation.ts`, `node-shims.ts`, `prewarmed-context.ts`, `prototype-hardening.ts`, `registry-state.ts`, `result-compactor.ts`, `result-proxy-aliases.ts`, `rpc-bridge-intrinsics.ts`, `sandbox-globals.ts`, `sandbox-process-shims.ts`, `script-and-metadata-cache.ts`, `sql-statement-shim.ts`, `worker-api-proxy-core.ts`)
│   ├── api/                             # Unified `mj.*` API bridge factory (`cross-group-aliases.ts`, `git-api.ts`, `group-factory.ts`, `index.ts`, `journal-api-aliases.ts`, `journal-api.ts`, `journal-auto-route-helpers.ts`, `key-normalizer-link-keys.ts`, `key-normalizer-postprocess.ts`, `key-normalizer.ts`, `param-normalizer.ts`, `project-registry-ops.ts`, `sandbox-bindings.ts`, `schema-help.ts`, `types.ts`)
│   ├── auto-return.ts                   # Auto-return logic
│   ├── context-wrapper-heuristics.ts    # Zero-dep unbraced JSON wrapper & container heuristics
│   ├── method-tokens.ts                 # Method name tokenization & canonical lookup
│   ├── package-version.ts               # Package version helper for sandbox metadata
│   ├── param-normalizer.ts              # Global argument normalization & anti-hallucination
│   ├── proxy-helpers.ts                 # Sandbox proxy utilities
│   ├── proxy-namespaces.ts              # Namespace proxy definitions
│   ├── rpc-context.ts                   # AsyncLocalStorage RPC execution overrides
│   ├── sandbox-factory.ts               # Worker sandbox initialization
│   ├── security.ts                      # Static code validation
│   ├── security-stripper.ts             # Single-pass lexical comment/regex/string stripper
│   ├── security-stripper-async.ts       # Async/await lexical stripper helpers
│   ├── security-stripper-continuation.ts # Line-continuation lexical stripper helpers
│   ├── security-stripper-delimiters.ts  # Delimiter & regex-start tracking helpers
│   ├── security-stripper-escapes.ts     # Escape, string, template & comment scanners
│   ├── security-stripper-forof.ts       # `for-await-of` / `for-of` scanner helpers
│   ├── security-stripper-state.ts       # Stripper state machine helpers
│   ├── security-stripper-ternary.ts     # Ternary/brace lexical tracking helpers
│   ├── security-stripper-types.ts       # Stripper AST/token state types
│   ├── serialized-byte-bounds.ts        # Pre-RPC serialized payload byte and depth estimator (5MB / depth-64 cap)
│   ├── shared-context-parsers.ts        # Zero-dep context & byte-size limit parsers
│   ├── sql-clause-validator.ts          # SQL trailing-clause validator for recovery/binding
│   ├── sql-literal-scope.ts             # SQL workspace/project scope injection
│   ├── sql-placeholder-helpers.ts       # SQL placeholder scanning & statement boundaries
│   ├── sql-positional-binder.ts         # Positional SQL placeholder binding & parsing
│   ├── sql-record-bind-helpers.ts       # Column assignment & record-bind helpers
│   ├── type-generator.ts                # TypeScript declaration generator
│   ├── worker-api-proxy.ts              # Worker API proxy
│   ├── worker-result-proxy.ts           # Worker result tracking
│   ├── worker-rpc-handler.ts            # Worker MessagePort RPC dispatch
│   ├── worker-sandbox.ts                # `worker_threads` V8 isolate sandbox
│   ├── worker-sandbox-helpers.ts        # Sandbox dispatch & timeout/size clamping helpers
│   ├── worker-sandbox-pool.ts           # Pre-warmed worker-thread sandbox pool
│   └── worker-script.ts                 # Worker entry point
├── constants/                           # Configuration & constants
│   ├── instructions/                    # Modular instruction segments (`README.md`, `admin.ts`, `analytics.ts`, `backup.ts`, `base.ts`, `codemode.ts`, `core.ts`, `git.ts`, `github.ts`, `gotchas.ts`, `io.ts`, `relationships.ts`, `search.ts`, `team.ts`, `templates.ts`) & `markdown/` (`admin.md`, `analytics.md`, `backup.md`, `codemode-snippet.md`, `codemode.md`, `core.md`, `git.md`, `github.md`, `gotchas.md`, `io.md`, `overview.md`, `relationships.md`, `search.md`, `team.md`, `templates.md`)
│   ├── server-instructions.ts           # `HELP_CONTENT` map + `generateStandardInstructions()` / `generateCodeModeInstructions()` + composable segments
│   └── icons.ts                         # MCP icon constants
├── database/                            # Storage layer
│   ├── adapter-factory.ts               # Database adapter factory
│   ├── workspace-scope.ts               # Workspace scoping & date-range normalization helpers
│   ├── core/                            # Core database interfaces
│   │   ├── DatabaseAdapterProxy.ts      # Adapter scoping & test-DB routing proxy
│   │   ├── audit-runs-interfaces.ts     # `audit_runs` record, query & adapter delegate contracts
│   │   ├── interfaces.ts                # `IDatabaseAdapter` interface (`ENTRY_COLUMNS` in `sqlite-adapter/entries/shared.ts`)
│   │   └── vector-and-admin-interfaces.ts # Vector, insight, graph & backup interface contracts
│   ├── migrations/                      # Version-controlled migrations
│   │   ├── 001-init.ts ... 038-add-audit-runs-model.ts
│   │   ├── legacy-commit-normalization.ts # Legacy commit hash normalization helper
│   │   ├── migration.ts                 # Migration interface contract
│   │   ├── migration-list.ts            # Sequential migration chain array registry
│   │   └── migration-manager.ts         # Transactional runner & self-healing legacy retrofitting
│   └── sqlite-adapter/                  # Native SQLite implementation
│       ├── index.ts                     # `DatabaseAdapter` barrel re-export
│       ├── database-adapter.ts          # `DatabaseAdapter` class
│       ├── adapter-base-delegates.ts    # Base delegate layer (connection, managers, operations, `audit_runs`)
│       ├── adapter-delegates.ts         # Extended delegate layer (entries, relationships, analytics, insights, search)
│       ├── audit-runs.ts                # `STRICT` `audit_runs` ledger CRUD, partitioned top-N per-kind lookup & same-workspace `entry_id` guard
│       ├── native-connection.ts         # `better-sqlite3` connection management
│       ├── connection-pragmas.ts        # SQLite PRAGMA, extension loading & FTS rebuild detection
│       ├── sqlcipher-key.ts             # SQLCipher key resolution & pragma application
│       ├── row-helpers.ts               # Immediate write tx wrapper, row mapping & bucketed `IN` helpers
│       ├── schema-errors.ts             # Missing table/column SQLite error classifiers
│       ├── backup.ts                    # Backup/restore operations
│       ├── backup-helpers.ts            # Backup verification, atomic file ops & cipher helpers
│       ├── backup-schema-guard.ts       # SQLite header, table & trigger validation on restore
│       ├── backup-ddl-validators.ts     # Strict SQLite DDL allowlist validators for backup restore
│       ├── restore-lock.ts              # Maintenance lock coordination during DB restore
│       ├── tags.ts                      # Tag CRUD & batch linking
│       ├── relationships.ts             # Relationship queries & graph facade
│       ├── relationship-mutations.ts    # Atomic idempotent `INSERT OR IGNORE` link & unlink mutations
│       ├── graph-pivots.ts              # 14-day active threads, degrees, linkage & commit-ref SQL queries
│       ├── graph-pivots-anchors.ts      # Shared-anchor peer lookup & ISO recency helpers
│       ├── graph-pivots-commits.ts      # Commit SHA to entry ID correlation queries
│       ├── graph-pivots-conflicts.ts    # 14-day `project_decision` conflict & 1-hop anchor downstream-impact queries
│       ├── graph-pivots-signals.ts      # Conditional briefing signal queries (blockers, stale anchors, dirty-file overlap)
│       ├── neighbor-summaries.ts        # Tenant-isolated 1-hop neighbor summary hydration queries
│       ├── aliases.ts                   # Author alias management
│       ├── members.ts                   # Team member & RBAC operations
│       ├── health-operations.ts         # Database health & statistics operations
│       ├── lifecycle-operations.ts      # Archive, auto-prune & lifecycle operations
│       ├── lifecycle-query-builders.ts  # Lifecycle CTE & importance filter SQL builders
│       ├── maintenance-operations.ts    # Physical SQLite maintenance (integrity/FK, dead tags, FTS5, WAL, VACUUM)
│       ├── insights-operations.ts       # Cross-project & collaboration insights
│       ├── insights/                    # Modular insight query helpers (`connected-graph-bfs.ts`, `cross-project.ts`, `cross-project-graph.ts`, `entry-digest-queries.ts`, `team-collaboration.ts`)
│       ├── vector-operations.ts         # `sqlite-vec` vector table operations
│       ├── repo-map-anchors.ts          # Indexed `entry_anchors` aggregation for `memory://repo-map`
│       └── entries/                     # Entry operations
│           ├── index.ts                 # Entry manager barrel
│           ├── anchors.ts               # File anchor extraction & queries
│           ├── crud.ts                  # CRUD barrel re-export
│           ├── crud-write.ts            # Create and batch-create operations
│           ├── crud-write-helpers.ts    # Entry insert column & scope resolution helpers
│           ├── crud-update.ts           # Update and soft/hard delete & restore operations
│           ├── crud-read.ts             # Get by ID, recent, deleted
│           ├── entry-type-guard.ts      # Adapter-level `entry_type` canonicalization & write guard
│           ├── fuzzy-matcher.ts         # Levenshtein / token-overlap duplicate matching
│           ├── mirror-origins.ts        # Team entry `origin_personal_id` lookup helper
│           ├── revisions.ts             # Entry revision history
│           ├── search/                  # FTS5, trigram, fuzzy, date-range, facet & entity lookup modules (`index.ts`, `query.ts`, `filter-clauses.ts`, `fts-and-hybrid.ts`, `fts-query-builder.ts`, `fts-sanitizer.ts`, `date-and-pagination.ts`, `date-range-filters.ts`, `entity-lookups.ts`, `facets.ts`, `facets-query-helpers.ts`, `cursor.ts`)
│           ├── statistics.ts            # Analytics queries
│           ├── importance.ts            # Significance scoring
│           ├── importance-stats-helpers.ts # Batched relationship & anchor importance stats helpers
│           ├── digest.ts                # Digest generation
│           ├── digest-schema.ts         # Digest snapshot Zod validation schema
│           └── shared.ts                # Shared query helpers
├── filtering/                           # Tool management
│   ├── readonly-filter-cache.ts         # Memoized readonly / post-readonly filter state cache
│   ├── tool-constants.ts                # Canonical `TOOL_GROUPS`, `META_GROUPS`
│   └── tool-filter.ts                   # Tool group filtering, `ALWAYS_ENABLED_TOOLS`, & `getEnabledGroups()`
├── audit/                               # Audit logging & resource
│   ├── index.ts
│   ├── types.ts
│   ├── audit-logger.ts
│   ├── audit-arg-scrubber.ts            # Bounded recursive secret & size scrubbing for audit entries
│   ├── audit-batch-scope.ts             # Batch & Code Mode effective workspace/project scope attribution
│   ├── audit-codemode-scope.ts          # Outer mj_execute_code repo/project alias & container audit scope extraction
│   ├── audit-entry-serializer.ts        # JSONL audit record serialization helpers
│   ├── audit-file-helpers.ts            # Symlink-safe file ops, backward-seek search & rotation helpers
│   ├── audit-filter-helpers.ts          # Pre-compiled JSONL audit search filter matching
│   ├── audit-line-parser.ts             # Safe JSONL audit line parsing helpers
│   ├── audit-prompt-codemode-scope.ts   # MCP prompt dispatch & target/topic audit scope attribution
│   ├── audit-query-helpers.ts           # JSONL audit parsing & workspace/project scope extraction
│   ├── audit-resource.ts                # `memory://audit` resource
│   └── interceptor.ts
├── markdown/                            # Markdown import/export
│   ├── index.ts                         # Barrel re-exports (`FrontmatterData`, `ExportSummary`, `ImportSummary`)
│   ├── exporter.ts
│   ├── converters/                      # External vault converters (`index.ts`, `obsidian.ts`, `notion.ts`, `logseq.ts`, `yaml-parser.ts`, `utils.ts`)
│   ├── frontmatter.ts
│   ├── importer.ts
│   ├── import-file-reader.ts            # Bounded regular-file reading for Markdown imports
│   ├── import-relationships.ts          # Relationship reconstruction on Markdown import
│   ├── importer-author.ts               # Canonical author resolution for Markdown imports
│   ├── importer-batch-helpers.ts        # Batched Markdown import transaction & anchor helpers
│   └── importer-scope.ts                # Workspace/project scoping during Markdown import
├── observability/                       # Metrics & token tracking
│   ├── index.ts
│   ├── interceptor.ts
│   ├── latency-tracker.ts               # Rolling P50/P95/P99 latency percentiles
│   ├── metrics.ts
│   ├── metrics-persistence.ts           # Atomic `0o600` symlink-safe metrics snapshot persistence
│   ├── metrics-server.ts                # Standalone Prometheus `/metrics` HTTP server
│   ├── prometheus-formatter.ts          # Prometheus text exposition formatter
│   └── token-estimator.ts               # Powers `memory://metrics/*` resources
├── github/                              # GitHub API integration
│   ├── commit-references/               # Commit message parser & issue/PR reference resolver (`index.ts`, `parser.ts`, `resolver.ts`, `enricher.ts`)
│   └── github-integration/              # REST + GraphQL + caching
│       ├── index.ts                     # `GitHubIntegration` class
│       ├── types.ts                     # GitHub response types
│       ├── client.ts                    # HTTP client & auth
│       ├── cache-helpers.ts             # Runtime type guards for cached GitHub payloads
│       ├── octokit-runtime.js           # Runtime `@octokit/rest` & `@octokit/graphql` re-exports
│       ├── octokit-runtime.d.ts         # Runtime wrapper type declarations
│       ├── octokit-types.ts             # Narrow structural Octokit types for fast typechecking
│       ├── issues.ts                    # Issue operations
│       ├── pull-requests.ts             # PR operations
│       ├── projects.ts                  # Projects v2 (GraphQL)
│       ├── project-create.ts            # GitHub Projects v2 creation & field setup
│       ├── project-create-queries.ts    # GraphQL mutations/queries for project creation
│       ├── project-id-lookup.ts         # GitHub project node/number lookup helpers
│       ├── kanban-columns.ts            # Kanban column mapping & status field helpers
│       ├── milestones.ts                # Milestone CRUD
│       ├── insights.ts                  # Repo traffic/insights
│       └── repository.ts                # Repo metadata
├── handlers/                            # MCP protocol handlers
│   ├── tools/                           # Comprehensive MCP tools (modularized)
│   │   ├── index.ts                     # Barrel: `getTools()`, `callTool()`
│   │   ├── arg-interceptions.ts         # Pre-validation argument alias & coercion interceptors
│   │   ├── arg-interceptions-icons.ts   # Tool icon & metadata interception helpers
│   │   ├── batch-indexing.ts            # Shared vector batch indexing helpers
│   │   ├── call-guards.ts               # Pre/post tool dispatch bounds, access & registry guards
│   │   ├── dummy-filter-helpers.ts      # Tool-filter checks for autonomous fallback shims
│   │   ├── schemas.ts                   # Shared Zod output schemas barrel
│   │   ├── schemas/                     # Constants, hallucination healers & output schemas (`constants-and-primitives.ts`, `entry-constants.ts`, `hallucination-healer.ts`, `hallucination-healer-anchors.ts`, `hallucination-healer-fast-path.ts`, `hallucination-healer-fields.ts`, `hallucination-healer-metadata.ts`, `hallucination-healer-scope.ts`, `hallucination-healer-search.ts`, `output-schemas.ts`)
│   │   ├── error-fields-mixin.ts        # `ErrorFieldsMixin` stub (re-exports from `utils/errors/error-response-fields.ts`)
│   │   ├── tool-cache-helpers.ts        # Cached tool-map dependency tracking
│   │   ├── write-workspace.ts           # Canonical write workspace/project resolver
│   │   ├── core/                        # Core tools
│   │   │   ├── index.ts                 # Barrel
│   │   │   ├── schemas.ts               # Core Zod input/output schemas
│   │   │   ├── tools.ts                 # Core CRUD & tag tools
│   │   │   ├── create-entry-helpers.ts  # Payload construction, vector indexing & team-share helpers
│   │   │   ├── diagnostic-tools.ts      # Health/test/progress diagnostic tools
│   │   │   ├── entry-anchors.ts         # Pure Git commit anchor extraction helpers
│   │   │   ├── link-suggestions.ts      # Auto-link candidate discovery & scoring
│   │   │   ├── batch-auto-link-helpers.ts # Batched auto-link heuristic helpers
│   │   │   ├── staleness-tools.ts       # `mark_anchors_stale` & anchor staleness tools
│   │   │   ├── dummy-healing.ts         # Dummy-tool healing facade
│   │   │   └── dummy-healing/           # Fallback handlers & ReDoS guards (`index.ts`, `alias-catalog.ts`, `cached-tool-lookup.ts`, `directory-search.ts`, `entry-fallbacks.ts`, `fs-fallbacks.ts`, `fs-view-helpers.ts`, `mcp-fallbacks.ts`, `mcp-prompt-fallbacks.ts`, `regex-safety.ts`)
│   │   ├── search/                      # Search tools
│   │   │   ├── index.ts                 # Barrel
│   │   │   ├── fts.ts                   # FTS5 search
│   │   │   ├── hybrid.ts                # Hybrid RRF search
│   │   │   ├── hybrid-branch.ts         # Hybrid search execution branch
│   │   │   ├── auto.ts                  # Auto search
│   │   │   ├── cross-team.ts            # Cross-team search
│   │   │   ├── cross-team-schemas.ts    # Cross-team search Zod input/output schemas
│   │   │   ├── date-range-search.ts     # Date range search
│   │   │   ├── misc-tools.ts            # Misc search tools
│   │   │   ├── result-enrichment.ts     # Compact mode, universal highlights & 1-hop neighbor hydration
│   │   │   ├── schemas.ts               # Search schemas
│   │   │   ├── search-entries.ts        # Core search logic
│   │   │   ├── semantic-search.ts       # Semantic search
│   │   │   ├── semantic-branch.ts       # Vector search execution branch
│   │   │   ├── semantic-candidate-hydration.ts # Progressive chunked vector candidate hydration
│   │   │   ├── semantic-search-helpers.ts # Decomposed semantic search execution helpers
│   │   │   ├── helpers.ts               # Search helpers
│   │   │   ├── merge-cursors.ts         # Compound cursor merging for cross-DB searches
│   │   │   ├── team-search-access.ts    # Team DB RBAC & scope access checks for search
│   │   │   └── team-search-helpers.ts   # Team search & metadata filtering helpers
│   │   ├── analytics.ts                 # Analytics tools
│   │   ├── relationships.ts             # Relationship tools (`link_entries`, `unlink_entries`, `visualize_relationships`)
│   │   ├── relationship-linking.ts      # Relationship auto-linking & validation helpers
│   │   ├── relationship-normalizers.ts  # Relationship alias & target normalization helpers
│   │   ├── relationship-schemas.ts      # Relationship Zod input/output schemas
│   │   ├── relationship-unlink.ts       # `unlink_entries` handler & live endpoint scope guards
│   │   ├── relationship-unlink-schemas.ts # `unlink_entries` Zod input/output schemas
│   │   ├── io/                          # IO tools (`index.ts`, `schemas.ts`, `tools.ts`, `import-tools.ts`, `io-shared.ts` — `export_entries`, `export_markdown`, `import_markdown`, `import_external`)
│   │   ├── admin/                       # Admin tools (modularized)
│   │   │   ├── index.ts                 # Admin tools barrel
│   │   │   ├── schemas.ts               # Admin Zod schemas barrel
│   │   │   ├── schemas/                 # Modular admin input/output schemas (`batch-preprocessors.ts`, `crud-batch-schemas.ts`, `project-and-ops-schemas.ts`, `project-schemas.ts`)
│   │   │   ├── core-tools.ts            # Entry update, delete, restore
│   │   │   ├── restore-entry-tool.ts    # Entry restore tool & schema
│   │   │   ├── update-scope-helpers.ts  # Scope resolution & cross-workspace move helpers
│   │   │   ├── batch-tools.ts           # Batch create, update, delete
│   │   │   ├── batch-create-helpers.ts  # Batch create scope, anchor & vector helpers
│   │   │   ├── batch-update-helpers.ts  # Batch update scope & vector helpers
│   │   │   ├── batch-vector-helpers.ts  # Batch vector cleanup & project inheritance helpers
│   │   │   ├── vector-tools.ts          # Vector index rebuild/stats/add
│   │   │   ├── misc-tools.ts            # Tag merge & audit log search tools
│   │   │   ├── lifecycle-tools.ts       # Auto-prune & lifecycle management
│   │   │   ├── project-tools.ts         # Project registry management tools
│   │   │   ├── project-registry-merge.ts # Precedence-preserving registry merge, validation & path redaction helpers
│   │   │   ├── project-read-tools.ts    # `list_projects`, `get_project` & registry defaults helpers
│   │   │   ├── update-configuration-preprocess.ts # Per-layer `config` unwrap & alias normalization
│   │   │   └── update_configuration.ts  # Runtime `update_configuration`
│   │   ├── backup.ts                    # Backup tools
│   │   ├── team/                        # Team tools
│   │   │   ├── index.ts                 # Barrel: `getTeamTools()`
│   │   │   ├── schemas.ts               # Team Zod schemas barrel (input + output)
│   │   │   ├── schemas/                 # Modular team input/output schemas (`admin-batch-schemas.ts`, `analytics-vector-schemas.ts`, `collaboration-schemas.ts`, `core-search-output-schemas.ts`, `core-search-schemas.ts`, `io-backup-schemas.ts`, `relationship-schemas.ts`, `search-preprocessors.ts`, `team-search-query-schemas.ts`)
│   │   │   ├── core-tools.ts            # core tools (`team_create_entry`, `team_get_entry_by_id`, `team_get_recent`, `team_list_tags`)
│   │   │   ├── search-tools.ts          # search tools (`team_search`, `team_search_by_date_range`, `team_list_deleted_entries`)
│   │   │   ├── admin-tools/             # Team CRUD, batch & ownership/scope helpers (`index.ts`, `crud.ts`, `batch.ts`, `batch-create-helpers.ts`, `batch-create-hydration.ts`, `batch-delete-helpers.ts`, `batch-prefetch-helpers.ts`, `batch-update-validation.ts`, `create-author-helper.ts`, `merge-tags-tool.ts`, `ownership-helper.ts`, `team-pk-scope-helpers.ts`)
│   │   │   ├── analytics-tools.ts       # analytics tools (`team_get_statistics`, `team_get_cross_project_insights`, `team_get_collaboration_matrix`)
│   │   │   ├── relationship-tools.ts    # relationship tools (`team_link_entries`, `team_unlink_entries`, `team_visualize_relationships`)
│   │   │   ├── relationship-unlink-tools.ts # `team_unlink_entries` handler & directed-edge author ownership guard
│   │   │   ├── relationship-visualize-helpers.ts # `team_visualize_relationships` filtering & typed Mermaid helpers
│   │   │   ├── export-tools.ts          # export tools (`team_export_entries`)
│   │   │   ├── io-tools.ts              # IO tools (`team_export_markdown`, `team_import_markdown`, `team_import_external`)
│   │   │   ├── io-scope-helpers.ts      # Team IO workspace/project scoping & import helpers
│   │   │   ├── backup-tools.ts          # backup tools (`team_backup`, `team_list_backups`)
│   │   │   ├── vector-tools.ts          # vector tools (`team_semantic_search`, `team_get_vector_index_stats`, `team_rebuild_vector_index`, `team_add_to_vector_index`)
│   │   │   ├── vector-helpers.ts        # Decomposed team vector search & indexing helpers
│   │   │   ├── member-tools.ts          # member mgmt tools (add, remove, update_role, list, get)
│   │   │   ├── member-schemas.ts        # Team member Zod input/output schemas
│   │   │   ├── alias-tools.ts           # author alias mgmt tools
│   │   │   ├── alias-schemas.ts         # Author alias Zod input/output schemas
│   │   │   ├── rbac.ts                  # Team Role-Based Access Control logic
│   │   │   ├── rbac-scope-target.ts     # Team RBAC workspace/project target resolution
│   │   │   └── helpers.ts               # Team tool helpers
│   │   ├── codemode/                    # Code Mode tools (modularized)
│   │   │   ├── index.ts                 # Barrel: `getCodeModeTools()`
│   │   │   ├── handler.ts               # `mj_execute_code` handler & sandbox execution
│   │   │   ├── schemas.ts               # Code Mode Zod schemas
│   │   │   ├── singleton-state.ts       # Shared Code Mode singleton state
│   │   │   ├── invocation-store.ts      # AsyncLocalStorage Code Mode invocation state
│   │   │   ├── sandbox-user-context.ts  # Per-execution user/workspace context extraction
│   │   │   ├── session-context.ts       # Code Mode session state tracking
│   │   │   ├── session-context-cwd.ts   # CWD-based session context & project resolution helpers
│   │   │   ├── session-alias-conflicts.ts # Method/scope alias & mutating-tool conflict checks
│   │   │   ├── code-healer.ts           # Autonomous healing suggestions for Code Mode
│   │   │   ├── code-healer-rewrites.ts  # String-guarded module/context rewrite helpers
│   │   │   ├── code-healer-module-rewrites.ts # Module & `require`/ESM rewrite helpers
│   │   │   ├── json-entry-recovery.ts   # JSON entry payload recovery
│   │   │   ├── json-entry-content.ts    # JSON entry content extraction helpers
│   │   │   ├── json-entry-field-scanner.ts # JSON entry field scanning helpers
│   │   │   ├── json-entry-scope.ts      # Nested control flags & scope recovery
│   │   │   ├── json-entry-structured.ts # Structured JSON payload recovery
│   │   │   ├── safe-json-js.ts          # Safe JS-object-literal to JSON parser for recovery
│   │   │   ├── sql-recovery.ts          # SQL hallucination recovery
│   │   │   ├── sql-prepared-recovery.ts # Prepared statement SQL recovery helpers
│   │   │   ├── context-payload-recovery.ts # Context-field payload recovery helpers
│   │   │   ├── natural-language-synthesizer.ts # Natural language instruction healing
│   │   │   ├── payload-byte-bounds.ts   # Pre-validation DAG-safe byte & depth bounds
│   │   │   ├── payload-synthesizer.ts   # Payload synthesis from query/payload/entry
│   │   │   ├── entry-synthesis-flags.ts # Control-flag synthesis helpers for recovered payloads
│   │   │   ├── secure-dispatcher.ts     # Secure RPC method dispatcher
│   │   │   ├── dispatch-scope.ts        # Pre-dispatch parameter scope & GitHub URL enrichment
│   │   │   ├── dispatch-batch-scope.ts  # Batch dispatch scope & post-RBAC side-effect helpers
│   │   │   ├── dispatch-batch-wildcard.ts # Batch wildcard scope resolution helpers
│   │   │   ├── dispatch-github-urls.ts  # GitHub URL auto-enrichment helpers
│   │   │   ├── dispatch-key-normalizer.ts # Dispatch-level key normalization helpers
│   │   │   ├── dispatch-rpc-bounds.ts   # Monotonic nested RPC override scope-bound validation
│   │   │   ├── dispatch-rpc-bounds-helpers.ts # Nested RPC scope-bound helper utilities
│   │   │   └── dispatch-schema-introspection.ts # Zod/JSON Schema introspection for dispatch
│   │   ├── git.ts                       # Git tools (`get_commit_history` .. `record_audit_run`, `get_audit_trust`, `list_audit_runs`)
│   │   ├── audit-trust.ts               # `record_audit_run`, `get_audit_trust` & `list_audit_runs` MCP tool handlers
│   │   ├── audit-trust-ancestry-index.ts # Precomputed Git ancestry index & accumulator interfaces shared by `audit-trust-{scoring,domain-matchers,summary}.ts`
│   │   ├── audit-trust-domain-matchers.ts # Domain touch matchers, rename walkback, prefix coverage & weight helpers
│   │   ├── audit-trust-git.ts           # Single-pass `501`-commit SHA-ancestry scanner, rename tracker & `git ls-tree` new-file guard
│   │   ├── audit-trust-paths.ts         # Big Four / domain audit constants, monotonic outcome guards & POSIX path validators
│   │   ├── audit-trust-schemas.ts       # Audit-trust dual Zod input/output schemas & alias normalizers
│   │   ├── audit-trust-scoring.ts       # Git-anchored & DB-only audit trust scoring engine (`0.25` baseline + `0.55` Big Four + `0.20` `audit_profile`)
│   │   ├── audit-trust-summary.ts       # Per-kind audit freshness & coverage summary builders
│   │   ├── git-commit-helpers.ts        # Git commit history streaming & formatting helpers
│   │   ├── git-schemas.ts               # Git History Zod input/output schemas
│   │   ├── git-staleness-schemas.ts     # `check_entry_staleness` dual schemas & alias conflict guard
│   │   ├── git-staleness.ts             # Anchor staleness resolution & evaluation helpers
│   │   ├── git-staleness-noise.ts       # Non-semantic commit classifier, fail-closed counter & review baseline
│   │   ├── git-staleness-prefetch.ts    # Prefetched Git commit counter & response helpers
│   │   ├── git-workdir.ts               # Git working directory resolution & sanitized env helpers
│   │   ├── git-workdir-async.ts         # Async working-tree path containment & repository resolution helpers
│   │   ├── github.ts                    # Barrel (re-exports from `github/`)
│   │   └── github/                      # GitHub tools
│   │       ├── schemas.ts               # GitHub output schemas
│   │       ├── helpers.ts               # `resolveOwner`, `resolveOwnerRepo`
│   │       ├── fencing-helpers.ts       # GitHub egress fencing & Kanban status sanitization
│   │       ├── repo-scope-helpers.ts    # GitHub URL/path slug parsing & registry scope helpers
│   │       ├── context-tool.ts          # `get_github_context` tool
│   │       ├── read-tools.ts            # read tools
│   │       ├── mutation-tools.ts        # Backward-compat barrel (re-exports kanban + issue tools)
│   │       ├── issue-tools.ts           # issue lifecycle tools barrel (create/close with entry)
│   │       ├── issue-entry-scope.ts     # `(repo, workspace_id, project_number)` mismatch detection
│   │       ├── create-issue-tool.ts     # `create_github_issue_with_entry` handler
│   │       ├── create-issue-project.ts  # Issue → project board attachment helper
│   │       ├── create-project-helper.ts # `create_github_project` handler helper
│   │       ├── close-issue-tool.ts      # `close_github_issue_with_entry` handler
│   │       ├── close-issue-kanban.ts    # Issue close → Kanban sync helper
│   │       ├── kanban-tools.ts          # Kanban tools
│   │       ├── kanban-helpers.ts        # Kanban tool handler helpers
│   │       ├── kanban-milestone-schemas.ts # Kanban & milestone Zod input/output schemas
│   │       ├── milestone-tools.ts       # milestone tools
│   │       ├── insights-tools.ts        # insights tools
│   │       └── copilot-tools.ts         # Copilot reviews tool
│   ├── resources/                       # Multiple MCP resources (modularized)
│   │   ├── index.ts                     # Barrel: `getResources()`, `readResource()`, central registry
│   │   ├── shared.ts                    # Shared resource types, workspace/token helpers & entry rendering
│   │   ├── briefing-config.ts           # `BriefingConfig` type & defaults
│   │   ├── github-repo-resolver.ts      # GitHub repo guard & target repository resolution
│   │   ├── fencing-helpers.ts           # Cell/link escaping, identifier sanitization & list fencing
│   │   ├── uri-and-fencing.ts           # Resource URI decoding, fragment/query parsing & fencing helpers
│   │   ├── core/                        # Core resources
│   │   │   ├── index.ts                 # Core resources barrel
│   │   │   ├── agent-context.ts         # Agent context resource
│   │   │   ├── health.ts                # Health check resource
│   │   │   ├── instructions.ts          # Server instructions resource
│   │   │   ├── metrics-resource.ts      # Metrics resource
│   │   │   ├── utilities.ts             # Recent, significant, rules & workflows resources
│   │   │   ├── utilities-skills.ts      # `memory://skills` resource (`O_NOFOLLOW`, symlink-escape & path redaction)
│   │   │   └── briefing/                # Briefing resource (modularized — 22 files)
│   │   │       ├── index.ts             # Briefing builder
│   │   │       ├── active-thread-selection.ts # Active-thread cross-section dedup, provenance stripping & tier selection
│   │   │       ├── audit-section.ts     # Briefing `Assurance` row (`0`-run SQLite fast-path + 60s LRU cache)
│   │   │       ├── fan-out.ts           # Bounded cold-cache async fan-out gate & section settlement
│   │   │       ├── scope-resolver.ts    # Workspace, project & repo scope resolution
│   │   │       ├── context-section.ts   # Context section
│   │   │       ├── summary-helpers.ts   # Summary formatting, mirror candidate collection & preview dedup
│   │   │       ├── team-and-graph-context.ts # Team context & narrow graph summary builders
│   │   │       ├── preview-helpers.ts   # Entry preview extraction & path redaction helpers
│   │   │       ├── preview-markdown-helpers.ts # Backtick-safe inline Markdown link/bold & frontmatter helpers
│   │   │       ├── graph-pivots-section.ts # Cross-source graph pivots & mixed-preset tool hints
│   │   │       ├── graph-lines.ts       # Graph row formatter (hubs, active threads, 14d linkage)
│   │   │       ├── github-section.ts    # GitHub section
│   │   │       ├── github-section-settle.ts # Bounded async settlement helpers for GitHub briefing data
│   │   │       ├── github-repo-and-kanban.ts # Repo & Kanban board briefing section builders
│   │   │       ├── insights-section.ts  # Insights section
│   │   │       ├── system-section.ts    # System section
│   │   │       ├── system-section-helpers.ts # Git history log parsing, badge-noise filtering & repo indicator probes
│   │   │       ├── user-message.ts      # Briefing Markdown table formatter
│   │   │       ├── user-message-sections.ts # Sub-section formatters for user briefing message
│   │   │       ├── user-message-config-insights.ts # Actionable Config & Insights briefing row builders
│   │   │       └── vector-notice.ts     # Stale v1 vector index upgrade notice & 60s probe cache
│   │   ├── graph.ts                     # Graph resources
│   │   ├── graph-neighborhood.ts        # 14-day graph neighborhood Markdown builder (`memory://graph/{+repo}`)
│   │   ├── github.ts                    # GitHub resources
│   │   ├── github-milestones.ts         # GitHub milestone list & detail resource handlers
│   │   ├── insights.ts                  # Insights resources
│   │   ├── team.ts                      # Team resources
│   │   ├── help.ts                      # Help resources (`memory://help`, `memory://help/{group}`, `memory://help/audit/{lang}`)
│   │   ├── help-schema-params.ts        # Zod schema parameter extraction for `memory://help/{group}`
│   │   ├── tools-catalog.ts             # Tools catalog resource (`memory://tools/available`)
│   │   ├── repo-map/                    # Live repository map resource (`memory://repo-map/{+repo}`)
│   │   │   ├── index.ts                 # Resource handler, target resolver, and query option parser
│   │   │   ├── generator.ts             # Core Markdown generator decoupled from MCP resource/tool-filter wiring
│   │   │   ├── cache.ts                 # Bounded 60s LRU TTL cache for tree scans and per-root static metadata
│   │   │   ├── scanner.ts               # Bounded filesystem scanner, realpath containment, secret exclusion
│   │   │   ├── async-scanner.ts         # Async bounded filesystem scanner for `memory://repo-map`
│   │   │   ├── labels.ts                # `AGENT_README.md` tree labels + header fallback extractor
│   │   │   ├── git-recency.ts           # Single-pass cached git log recency overlay
│   │   │   ├── renderer.ts              # Compact single-fenced Markdown tree renderer
│   │   │   └── types.ts                 # Traversal, cache, and rendering constants/types
│   │   ├── templates.ts                 # Template resources
│   │   ├── templates-kanban.ts          # Kanban board template resource (`memory://kanban/{project_number}`)
│   │   ├── template-helpers.ts          # Template URI parameter & project resolution helpers
│   │   └── staleness.ts                 # Staleness resources
│   └── prompts/                         # Multiple MCP prompts (modularized)
│       ├── index.ts                     # Prompt composition root
│       ├── workflow.ts                  # Workflow & entry management prompts
│       ├── workflow-helpers.ts          # Shared workflow prompt formatting helpers
│       ├── workflow-maintenance-prompts.ts # Maintenance & project-setup workflow prompts
│       ├── workflow-prompt-builders.ts  # Workflow prompt message assembly helpers
│       ├── analytics.ts                 # Analytics & goal-tracker prompts
│       ├── github.ts                    # GitHub project, PR & Commander prompts (barrel)
│       ├── github-commander.ts          # `issue-commander` & `pr-commander` prompts
│       ├── git.ts                       # Git commit & quickcommit prompts
│       ├── adversarial.ts               # Adversarial review & audit prompts
│       ├── adversarial-args.ts          # Shared adversarial audit prompt argument schemas
│       ├── adversarial-audit-factory.ts # Shared adversarial audit prompt builder
│       ├── adversarial-code-quality.ts  # `adversarial-audit-code-quality` prompt definition
│       ├── adversarial-helpers.ts       # Adversarial prompt builders & rubrics
│       ├── adversarial-performance.ts   # `adversarial-audit-performance` prompt definition
│       ├── adversarial-plan-review.ts   # `adversarial-plan-review` prompt definition
│       ├── adversarial-scan-snippets.ts # Shared language-aware adversarial scan snippet builders
│       ├── adversarial-security.ts      # `adversarial-audit-security` prompt definition
│       ├── language-profiles/           # Multi-language adversarial audit profiles (`index.ts`, `types.ts`, `typescript.ts`, `python.ts`, `powershell.ts`, `go.ts`, `rust.ts`)
│       ├── optimizer.ts                 # `optimize-journal` prompt
│       ├── optimizer-snippets.ts        # Reusable SQL/Code Mode snippets for `optimize-journal`
│       ├── cms-supervisor.ts            # `cms-rem-supervisor` (CMS-04) prompt
│       └── load-briefing.ts             # `load-briefing` prompt
├── server/                              # Server infrastructure
│   ├── mcp-server/                      # MCP server setup
│   │   ├── index.ts                     # Barrel re-export
│   │   ├── types.ts                     # `ServerOptions` & `ServerContext` types
│   │   ├── core.ts                      # Server core logic & `McpServer` factory
│   │   ├── core-helpers.ts              # Core server shutdown & HTTP transport config helpers
│   │   ├── initialization.ts            # Lifecycle initialization
│   │   ├── initialization-config.ts     # `ConfigManager`, startup auto-prune & I/O root validation
│   │   ├── initialization-helpers.ts    # Tool filter resolution, auto-prune & initial digest seeding
│   │   ├── server-lifecycle-helpers.ts  # Config hot-reload & graceful shutdown lifecycle helpers
│   │   ├── vector-format-upgrade.ts     # Post-boot v1→v2 vector format upgrade scheduler
│   │   ├── tool-registration.ts         # Tool registration barrel
│   │   └── tool-registration/           # Modular tool registration & interceptors
│   │       ├── index.ts                 # Registration orchestrator
│   │       ├── register-tools.ts        # SDK tool registration & error formatting
│   │       ├── register-tools-helpers.ts # Active briefing/filter config & registration helpers
│   │       ├── schema-relaxation.ts     # Dual-schema `.partial().loose()` / `.loose()` relaxation helpers
│   │       ├── server-instructions-cache.ts # Memoized `readOnlyHint` & instruction generation helpers
│   │       ├── list-interceptor.ts      # Tool listing interceptor & filtering
│   │       ├── call-interceptor.ts      # Tool execution interceptor & healing
│   │       ├── call-interceptor-helpers.ts # Interceptor normalization & scope helpers
│   │       ├── call-arg-normalizer.ts   # Pre-SDK argument normalization & alias coercion
│   │       ├── call-arg-snake.ts        # Snake-case key normalization helpers for call args
│   │       ├── call-unknown-fallback.ts # Unknown-tool fallback dispatch helpers
│   │       ├── create-scope-interceptor.ts # Pre-SDK `create_entry` / `batch_create_entries` scope resolver
│   │       ├── fallback-interceptors.ts # Dummy-healing fallback interceptors
│   │       ├── resource-read-errors.ts  # Shared resource read & subscribe JSON-RPC error mapping
│   │       └── healed-args-marker.ts    # WeakSet markers preventing duplicate healing passes
│   ├── definition-parsers.ts            # Tool/resource/prompt definition normalization helpers
│   ├── resource-query-registration.ts   # Query-parameterized resource registration helpers
│   ├── subscription-manager.ts          # Real-time resource subscriptions
│   ├── auto-prune.ts                    # Importance-based garbage collection on startup
│   └── registration.ts                  # Tool/resource/prompt registration
├── transports/                          # HTTP transport layer
│   └── http/                            # Modularized HTTP transport
│       ├── index.ts                     # Barrel re-export
│       ├── types.ts                     # Config, constants, rate limiting types
│       ├── security.ts                  # CORS, security headers, rate limiting
│       ├── handlers.ts                  # Health, root info, auth middleware
│       └── server/                      # HTTP server implementations
│           ├── index.ts                 # Barrel re-exports
│           ├── context-middleware.ts    # Request-context & principal AsyncLocalStorage middleware
│           ├── event-store.ts           # `BoundedInMemoryEventStore` (FIFO-512 per-session SSE resumability store)
│           ├── http-oauth-setup.ts      # OAuth 2.1 metadata & middleware bootstrap
│           ├── http-transport.ts        # `HttpTransport` class (Express app, security headers, rate limiting, auth)
│           ├── protocol-handlers.ts     # Stateful/stateless Streamable HTTP & Legacy SSE dispatch + sweep timer
│           ├── protocol-route-handlers.ts # Express route registration, `verifySessionOwner` & capacity guards
│           ├── session-creator.ts       # Stateful Streamable HTTP & Legacy SSE session factory
│           └── legacy-sse.ts            # `LegacySSEServerTransport` (MCP 2024-11-05)
├── types/                               # TypeScript definitions (modularized)
│   ├── index.ts                         # Barrel re-exports
│   ├── auto-context.ts                  # `AutoContext` & `SessionCommitContext` Zod schemas/types
│   ├── entities.ts                      # Core entity types
│   ├── error-types.ts                   # Error type interfaces & categories
│   ├── errors.ts                        # Typed error classes
│   ├── es-error-is-error.d.ts           # Ambient declaration for `Error.isError`
│   ├── filtering.ts                     # Tool filtering types
│   ├── github.ts                        # GitHub integration types
│   └── server-and-health.ts             # `ServerConfig`, health & diagnostics types
├── utils/                               # Shared utilities
│   ├── config-manager.ts                # Runtime configuration state manager (3-layer engine)
│   ├── config-manager-deriver.ts        # Pure memoized `deriveEffectiveConfig` selector & zero-egress registry queries
│   ├── config-manager-helpers.ts        # Briefing key map, bounds & reload diff helpers
│   ├── config-manager-layers.ts         # Structural disk-registry parser & initial 3-layer `ConfigState` builder
│   ├── config-manager-persist.ts        # Atomic `config.json` persistence & disk-layer sync
│   ├── config-manager-reducer.ts        # Pure file hot-reload reducer (`reduceFileReload`) over immutable `ConfigState`
│   ├── config-manager-types.ts          # Shared immutable 3-layer types, `BRIEFING_CONFIG_KEY_MAP` & primitive parsers
│   ├── config-manager-update-reducer.ts # Pure `planRuntimeUpdate`, `reduceExternalDiskWrite` & startup scope seeding
│   ├── config-file-safety.ts            # `O_NOFOLLOW` 5 MB regular-file config reader
│   ├── config-resolver.ts               # 4-tier config & `.env`/`secrets.env` discovery
│   ├── dotenv-allowlist.ts              # Fail-closed allowlist for `.env` / `secrets.env` keys
│   ├── registry-config-file.ts          # Registry config file load/persist helpers
│   ├── project-registry-guards.ts       # Project registry path & key security validation
│   ├── audit-profile-guards.ts          # `AUDIT_PROFILE_SLUG_RE`, `parseAuditProfileArray`, `parseAuditMatchersRecord`
│   ├── mcp-logger.ts                    # MCP logging utility
│   ├── issue-logger.ts                  # Autonomous healing telemetry logger
│   ├── workspace-resolver.ts            # Multi-tenant workspace & project context resolver
│   ├── workspace-resolver-pure.ts       # Pure in-memory `resolveProjectContextWithRegistry`
│   ├── workspace-resolver-registry.ts   # `PROJECT_REGISTRY` matching helpers
│   ├── workspace-resolver-session.ts    # Sticky session workspace helpers
│   ├── workspace-registry-match.ts      # Registry matching & public keyword aliases
│   ├── workspace-registry-paths.ts      # Cross-platform registry path containment & normalization
│   ├── write-scope.ts                   # Shared write workspace/project scope enforcement
│   ├── annotations.ts                   # Centralized frozen tool annotation presets (`READ_ONLY`, `WRITE`, `DESTRUCTIVE`, `CODEMODE`, etc.) & `toSDK()`
│   ├── logger.ts                        # General logger
│   ├── maintenance-lock.ts              # Background maintenance lock (`ServerRuntime`)
│   ├── query-helpers.ts                 # Shared query helpers
│   ├── request-context.ts               # Request context storage
│   ├── error-helpers.ts                 # `formatHandlerError()`
│   ├── github-helpers.ts                # GitHub utility functions
│   ├── legacy-commit-narrative.ts       # Legacy commit-narrative detection & `entry_type` canonicalization
│   ├── network-safety.ts                # SSRF / private-CIDR IP & URL safety checks
│   ├── operator-path-safety.ts          # Leaf regular-file & directory containment helpers
│   ├── path-safety.ts                   # UNC, Win32 device & ADS path safety helpers
│   ├── path-safety-async.ts             # Async symlink/containment path safety helpers
│   ├── progress-utils.ts                # Progress notifications
│   ├── resource-annotations.ts          # Resource annotation presets (`HIGH`/`MEDIUM`/`LOW_PRIORITY`, `ASSISTANT_FOCUSED`) & helpers (`withPriority`, `withAutoRead`, `withSessionInit`, `withCacheHints`)
│   ├── safe-positive-int.ts             # Strict canonical decimal positive-integer parser
│   ├── sanitize-value-helpers.ts        # Cross-realm Error/Date inspection & safe `toJSON()` helpers
│   ├── security-utils.ts                # Input validation, redaction & fencing re-export barrel
│   ├── untrusted-fencing.ts             # Per-response 128-bit nonce `<untrusted_remote_content_<32-hex>>` fencing helpers
│   ├── utf8-budget.ts                   # Zero-allocation UTF-8 byte counting & code-point-safe byte truncation
│   ├── team-mirror.ts                   # Personal/team entry mirror indexing & deduplication
│   ├── tool-input-bounds.ts             # Tool input element-count bounds helpers
│   ├── type-guards.ts                   # Zero-dep runtime type guards & null-proto record builders
│   ├── use-test-db-key.ts               # Underscore-padded `use_test_db` control-flag normalizer
│   ├── vector-index-helpers.ts          # Vector index rebuild helpers
│   └── errors/                          # Error-specific utilities
│       ├── error-response-fields.ts     # Formatted error fields (`ErrorFieldsMixin`)
│       └── suggestions.ts               # Error suggestions
├── vendor/                              # Vendored internal tooling & sync manifest
│   ├── VENDOR.json                      # Upstream commit & sync manifest
│   ├── commit/                          # Vendored conventional commit & journal linker CLI (`commit.ts`, `commit-audit-trust.ts`, `commit-changelog-advisory.ts`, `commit-cli-help.ts`, `commit-cli-normalize.ts`, `commit-cli-schema.ts`, `commit-git-paths.ts`, `commit-journal.ts`, `commit-journal-bridge.ts`, `commit-journal-config.ts`, `commit-security.ts`, `commit-stage.ts`, `commit-win-cmd.ts`)
│   ├── lib-agent-exec/                  # Safe command execution proxy & interceptors (149 files incl. `AGENT_README.md`, `agent-exec.ts`, `argv/`, `interceptors/`, `shell-ir/`)
│   └── lib-git-history/                 # Deterministic git log/uncommitted extractor (21 files incl. `AGENT_README.md`, `cli.ts`, `git-runner.ts`, `parser*.ts`, `security-*.ts`, `uncommitted.ts`)
└── vector/                              # ML/semantic search
    └── vector-search-manager/           # `sqlite-vec` + `@huggingface/transformers`
        ├── index.ts                     # Barrel re-export
        ├── manager.ts                   # `VectorSearchManager` class
        ├── VectorSearchManagerProxy.ts  # Vector manager proxy wrapper
        ├── candidate-search.ts          # Candidate scoring, chunked embedding & hydration
        ├── chunk-pooling.ts             # Overlapping chunk splitting & HEAD_CHUNK_WEIGHT=1.5 mean-pooling
        ├── embedding-cache.ts           # Shared query embedding LRU cache & in-flight dedup
        ├── lifecycle-helpers.ts         # Model load serialization & native ONNX disposal
        ├── live-entry-helpers.ts        # Live-entry existence checks, tombstone flushes & validation
        ├── model-cache.ts               # HuggingFace transformers module/cache helpers
        ├── rebuild.ts                   # Vector index rebuild logic
        ├── rebuild-state.ts             # Single-flight background rebuild, progress & cancelable throttle state
        └── types.ts                     # Vector search TypeScript types
```

### Benefits

- **Maintainability**: Modular TypeScript architecture
- **Testability**: Each module can be tested independently
- **Reusability**: Modules can be used outside the MCP context
- **Performance**: No degradation, all async operations maintained
- **Compatibility**: 100% backward compatible with legacy Python databases
- **Type Safety**: True TypeScript strict compliance with zero errors

### Dynamic Server Instructions

The server delivers **behavioral guidance** to AI agents during MCP initialization via `server-instructions.ts`. This enables **Dynamic Context Management** - AI agents automatically know:

**When to Query Project Context:**

- At conversation start: fetch `memory://recent` or use `semantic_search`
- Before making decisions: query related entries for past context
- When user references prior work: search by keywords or date range

**When to Create Entries:**

- Significant implementations (features, refactors, integrations)
- Key decisions (architectural choices, trade-offs, rationale)
- Bug fixes (problem, root cause, solution)
- Progress milestones and user-requested documentation

**Building the Knowledge Graph:**

- Link implementations → specs/requirements
- Link bug fixes → original issue entries
- Link follow-up work → prior entries

**GitHub Integration Workflows:**

- Link entries to Issues/PRs via `issue_number` and `pr_number` parameters
- Document activity: after closing issues → create entry; after merging PRs → create entry with outcomes
- Kanban workflow: `get_kanban_board` → `move_kanban_item` → document completion

This creates a navigable project history that semantic search can traverse.

### Briefing Architecture (Phase 1.1)

The system employs advanced preprocessing to construct the `memory://briefing` resource efficiently:

- **Graph Hubs**: Analyzes relationships to identify top Context Hubs (nodes with the highest degree centrality).
- **Briefing Importance Threshold**: Utilizes a `briefingImportanceThreshold` with batched importance scoring (`getEntriesByIdsWithImportance`) and sentence-boundary preview truncation (`cleanPreview`) to filter out low-signal entries and guarantee that only semantically critical information reaches the briefing prompt.
- **Audit-Driven Assurance (`audit-section.ts`)**: Computes dynamic workspace trust (`0.25` unaudited baseline up to `1.00`, or `0.00` on open Critical findings), Big Four (`N/4 Big4`) and `audit_profile` (`N/M Supp`) coverage, and drifted-file counts using an `O(1)` synchronous SQLite `0`-run fast-path and a fault-isolated 60s LRU SHA-ancestry cache.
- **Health Metrics**: With default graph pivots enabled, calculates the 14-day unlinked rate and recommends `relationships` on create or `link_entries` / `mj.relationships.linkEntries` when >30% of recent entries (≥5 samples) are unlinked; in legacy `--no-briefing-graph` mode, calculates `orphanRatio` and recommends the `optimize-journal` prompt when `orphanRatio > 0.2`.
- **Session Briefing Guardrails**: Surfaces active runtime deprecation warnings (`getDeprecationWarnings()`), a transient one-line `Vector Maintenance` alert while `formatVersionStale && itemCount > 0 && !rebuildInProgress` (Team RBAC + tool-filter aware, disappearing once upgraded to v2), and appends the `Context ingested. Await explicit user instruction before execution.` directive.

## Core Components

### 1. MCP Server Layer

**File:** `src/server/mcp-server/` (`core.ts`, `initialization.ts`, `tool-registration.ts`) + `src/server/registration.ts`

**Responsibilities:**

- Initialize all components
- Wire up dependencies
- Register MCP protocol handlers
- Dispatch requests to handler modules

**Key Setup:**

```typescript
import { McpServer } from "@modelcontextprotocol/server";
import { StdioServerTransport } from "@modelcontextprotocol/server/stdio";

// Create MCP server with capabilities
const server = new McpServer(
  { name: "memory-journal-mcp", version: "<current>" },
  {
    capabilities: {
      logging: {},
      prompts: { listChanged: true },
      tools: { listChanged: true },
      resources: {
        subscribe: options.statelessHttp !== true,
        listChanged: options.statelessHttp !== true,
      },
      experimental: { progress: {} },
    },
    instructions: buildServerInstructions(context, options, prompts, allToolNames, readOnlyHints),
    maxToolInputElements: resolveEffectiveMaxToolInputElements(options.maxToolInputElements),
  },
);

// Attach bundled SEP-2640 skill catalog if loaded
if (context.skillCatalog !== undefined && typeof server.isConnected === "function") {
  context.skillCatalog.attach(server);
}

// Register tool, resource, and prompt handlers (via createServerInstance in register-tools.ts)
// Tools are registered via server.registerTool(...) alongside attachListToolsInterceptor & attachCallToolInterceptor
registerResources(server, resources, handleResourceRead, runtime);
registerPrompts(server, prompts, db, teamDb ?? undefined, runtime, context.github, briefingConfig);

// Start server
const transport = new StdioServerTransport();
await server.connect(transport);
```

**Component Initialization Pattern:**

```typescript
// Initialize managers with lazy loading
let dbAdapter: DatabaseAdapter | null = null;
let vectorManager: VectorSearchManager | null = null;
let githubIntegration: GitHubIntegration | null = null;

export async function initializeDependencies(options: ServerOptions): Promise<ServerContext> {
  const { dbPath, testDbPath } = options;

  // Database adapter (better-sqlite3)
  const primaryDb = await DatabaseAdapterFactory.create(dbPath, options);
  await primaryDb.initialize();
  const db = DatabaseAdapterProxy.create(primaryDb, testDb);


  // Vector search manager (sqlite-vec + transformers)
  const primaryVectorManager = new VectorSearchManager(primaryDb, { modelName: options.embeddingModel });
  const vectorManager = VectorSearchManagerProxy.create(primaryVectorManager, testVectorManager);
  // Note: Embedding model warmed up asynchronously in background at startup (with initialize() guard)

  // GitHub integration
  const github = getGitHubIntegration(githubPath, runtime);
  await github.getRepoInfo(); // Pre-populates repository cache
  return { db, vectorManager, github, runtime, configManager, allowedIoRoots };
}
```

---

### 2. Database Layer

**File:** `src/database/sqlite-adapter/`

**Class:** `DatabaseAdapter`

**Responsibilities:**

- Database initialization & schema setup (using better-sqlite3)
- Connection management & transactions
- Version-controlled schema migrations via `MigrationManager` (001 to 038) with self-healing legacy database retrofitting
- Strict Zod validation across schemas and prompts (limit coercion, opaque cursor pagination, optimistic concurrency)
- Dual-Schema Pattern (`XxxSchema` + `XxxSchemaMcp`) for LLM efficiency
- Strict error handling with `ErrorCategory` union type and `ErrorFieldsMixin` on all outputs
- Tag auto-creation

**Key Methods:**

```typescript
export class DatabaseAdapter extends AdapterDelegates implements IDatabaseAdapter {
  constructor(dbPath: string, config?: ToolHandlerConfig) {
    super(dbPath, config);
    // Initializes NativeConnectionManager, TagsManager, EntriesManager,
    // RelationshipsManager, BackupManager, MembersManager, AliasManager, etc.
  }

  async initialize(): Promise<void> {
    // Delegates to NativeConnectionManager.initialize():
    // - Opens better-sqlite3 file directly (native, not WASM)
    // - Configures PRAGMAs (WAL, synchronous = NORMAL, foreign_keys = ON, trusted_schema = OFF, temp_store = MEMORY, busy_timeout = 5000, cache_size = -64000, plus mmap_size = 268435456 when unencrypted)
    // - Installs a 256-entry LRU prepared statement cache (hits refresh recency; DDL CREATE, ALTER, DROP clears it)
    // - Runs versioned schema migrations via MigrationManager
    return this.connection.initialize();
  }

  createEntry(input: CreateEntryInput): JournalEntry {
    return this.entriesMgr.createEntry(input);
  }

  // No manual save() needed — better-sqlite3 writes to disk automatically
}
```

#### Context Gathering

**Responsibilities:**

- Git repository detection
- GitHub context gathering
- Project context formatting

**Key Functions:**

```typescript
// src/handlers/tools/github/context-tool.ts — get_github_context handler
const resolved = await resolveOwnerRepo(context, input, "would you like the context for");
if ("error" in resolved) {
  if (callerScoped || context.github === undefined || resolved.response["code"] === "VALIDATION_ERROR") {
    return resolved.response;
  }
  targetGithub = context.github;
} else {
  targetGithub = resolved.github;
  target = { owner: resolved.owner, repo: resolved.repo };
}
const ctx = await targetGithub.getRepoContext(undefined, target);
return {
  repoName: ctx.repoName,
  branch: ctx.branch,
  commit: ctx.commit,
  remoteUrl: ctx.remoteUrl,
  issues: ctx.issues,
  pullRequests: ctx.pullRequests,
  issueCount: ctx.issues.length,
  prCount: ctx.pullRequests.length,
};
// Returned directly from the get_github_context tool handler (with untrusted field fencing applied)
```

**Connection Management:**

- Context manager for transactions
- better-sqlite3 native file-based database with WAL mode
- One long-lived better-sqlite3 connection per database. Transactions use that connection.
- Automatic rollback on error

---

### 3. Vector Search Layer

**File:** `src/vector/vector-search-manager/`

**Class:** `VectorSearchManager`

**Responsibilities:**

- Non-blocking background ML model warmup at startup (with on-demand `initialize()` guard)
- Generate anchor-enriched, head-weighted (`HEAD_CHUNK_WEIGHT = 1.5`) chunk-pooled v2 embeddings via `@huggingface/transformers` (`embedding_format_version = '2'`, `formatVersionStale`)
- Single-flight `background: true` rebuilds (`rebuildInProgress`/`rebuildProgress`, fail-closed on `MAINTENANCE_MODE`) and 15s post-boot v1→v2 auto-upgrades (`<= 1,000` entries automatic; opt-in throttled large-corpus upgrades via `--auto-upgrade-vectors` / `AUTO_UPGRADE_VECTORS` / `autoUpgradeVectors`)
- sqlite-vec index management
- Semantic similarity search

**Lazy Loading Pattern:**

`initialize()` loads `@huggingface/transformers` `pipeline` (`feature-extraction`) and keeps `initializationPromise` after success (it is cleared only if initialization fails). Embeddings use the detected model width (384 for the default MiniLM model). `searchVectors` initializes `k = Math.min(Math.max(1, limit * VECTOR_KNN_OVERFETCH), 4096)` (`VECTOR_KNN_OVERFETCH = 4`, `VECTOR_KNN_MAX_K = 4096`), filters out `deleted_at IS NOT NULL` alongside conditional `AND mj.workspace_id = ?` / `AND mj.project_number = ?` clauses when scoped before `LIMIT ?`, and if the initial probe under-fills `targetRows = Math.min(limit, scopedCount)` (`rows.length < targetRows` and `k < effectiveMaxK`), retries via proportional over-fetching `k = Math.min(effectiveMaxK, Math.max(k * 4, Math.ceil(targetRows * (totalVectors / Math.max(1, scopedCount)) * 1.5)))` up to `effectiveMaxK = Math.min(4096, totalVectors)`. Cosine similarity is `1 - (distance² / 2)` (clamped with `Math.max(-1, ...)`), then entries are hydrated with `getEntriesByIds`.

```typescript
const { pipeline } = await import("@huggingface/transformers");
this.pipeline = await pipeline("feature-extraction", this.modelName, { dtype: "fp32" });
// initializationPromise is retained after success

// searchVectors: FROM vec_embeddings v CROSS JOIN memory_journal mj ON v.entry_id = mj.id
//   WHERE v.embedding MATCH ? AND v.k = ? AND mj.deleted_at IS NULL [AND mj.workspace_id = ?] [AND mj.project_number = ?] LIMIT ?
// Initial k = Math.min(Math.max(1, limit * VECTOR_KNN_OVERFETCH), 4096) (VECTOR_KNN_OVERFETCH = 4, VECTOR_KNN_MAX_K = 4096)
// On under-fill, proportional k expansion: k = Math.min(effectiveMaxK, Math.max(k * 4, Math.ceil(targetRows * (totalVectors / Math.max(1, scopedCount)) * 1.5)))
const similarity = Math.max(-1, 1 - (distance * distance) / 2);
const entriesMap = this.db.getEntriesByIds(entryIds);
```

**Performance:**

- Startup: <1 second (embedding model warms up asynchronously in the background without blocking startup)
- First semantic search: <1 second once background warmup completes (~2-5 seconds if invoked before warmup finishes)
- Subsequent searches: <1 second

---

### 4. GitHub Integration Layer

**File:** `src/github/github-integration/`

**Class:** `GitHubIntegration`

**Responsibilities:**

- Token management (GitHub PAT)
- Owner type detection (user vs org)
- URL parsing & validation
- Project context orchestration
- TTL-based caching for GitHub API responses (reduces API calls by 80%+)
- REST + GraphQL API operations (Issues, PRs, Kanban, Milestones, Actions)

**Key Methods:**

```typescript
export class GitHubIntegration {
  private client: GitHubClient;
  private issuesManager: IssuesManager;
  private pullRequestsManager: PullRequestsManager;
  private projectsManager: ProjectsManager;
  private milestonesManager: MilestonesManager;
  private insightsManager: InsightsManager;
  private repositoryManager: RepositoryManager;

  constructor(workingDir = '.', token?: string) {
    this.client = new GitHubClient(workingDir, token);
    this.issuesManager = new IssuesManager(this.client);
    this.pullRequestsManager = new PullRequestsManager(this.client);
    this.projectsManager = new ProjectsManager(this.client);
    this.milestonesManager = new MilestonesManager(this.client);
    this.insightsManager = new InsightsManager(this.client);
    this.repositoryManager = new RepositoryManager(this.client);
  }

  isApiAvailable(): boolean {
    return this.client.isApiAvailable();
  }
}
```

**Cache TTLs (Bounded 1,000-entry / 50MB LRU Cache in `GitHubClient`):**

- **LRU Eviction Bounds**: Capped at `1000` entries or `50MB` total (`10MB` maximum per individual cache entry) in `GitHubClient`
- Default API & Kanban Board cache: 5 minutes (auto-invalidated on mutations)
- Repository traffic & insights: 10 minutes
- Rate-limit status: Tracked passively in real time from `x-ratelimit-*` response headers via Octokit `hook.after('request')`

### 5. Git Integration

Git context capture is handled within `src/github/github-integration/` (`GitHubIntegration` / `RepositoryManager`) via `simple-git`:

```typescript
import { simpleGit, SimpleGit } from 'simple-git';

export async function getRepoContext(): Promise<ProjectContext> {
  try {
    const git: SimpleGit = simpleGit();
    const log = await git.log({ maxCount: 1 });
    // ... retrieve branch, remoteUrl, etc.
    return {
      repoName,
      branch,
      commit: log.latest?.hash ?? null,
    };
  } catch {
    // Graceful failure if not a git repository
  }
}
```

**Benefits:**

- Async I/O via simple-git
- Graceful failure
- Optional (works without Git)
- Cached GitHub API responses

---

## Data Flow

### Creating an Entry

```
User Request
    │
    │
    ▼
MCP Tool Call (create_entry)
    │
    │
    │
    │
    │
    │
    │
    │
    │
    │
    │
    ▼
Resolve Workspace & File Anchors (auto_context / workspaceId)
    │
    ▼
Database Transaction Start (better-sqlite3 atomic tx)
    │
    ▼
Insert Entry into memory_journal
    │
    │
    ▼
Upsert Tags & Link Entry-Tags (tags / entry_tags)
    │
    │
    ▼
Insert File Anchors (entry_anchors) & Commit Transaction
    │
    │
    ▼
Link Relationships (if provided)
    │
    │
    ▼
Async Vector Indexing (Generate embedding at detected width, 384 for default MiniLM -> Store in vec_embeddings)
    │
    │
    ▼
Return Entry ID
```

---

### Semantic Search

```
User Query
    │
    │
    ▼
Check VectorSearchManager
    │
    ├─ Not Initialized ──► Wait for Background Warmup / Initialize if Pending
    │                              │
    └──────────────────────────────┘
    │
    │
    ▼
Generate Query Embedding
    │
    │
    ▼
sqlite-vec Similarity Search
    │
    │
    ▼
Retrieve Top-K Entry IDs
    │
    │
    ▼
Fetch Full Entry Details (SQLite)
    │
    │
    ▼
Return Ranked Results
```

---

### Relationship Visualization

```
User Request (entry_id or tags)
    │
    │
    ▼
Async Database Query
    │
    ├─ Entry-Centric ──► Recursive CTE (depth traversal)
    ├─ Tag-Based ────► Tag lookup + relationships
    └─ Recent ───────► ORDER BY mj.id DESC
    │
    │
    ▼
Build Entry Dictionary
    │
    │
    ▼
Build Relationship List
    │
    │
    ▼
Generate Mermaid Syntax
    │
    ├─ Nodes: Entry ID + Preview + Type
    ├─ Edges: Relationship arrows
    └─ Styles: Personal (blue) vs Project (orange)
    │
    │
    ▼
Return Formatted Diagram
```

---

## Database Design

### Core Tables

**memory_journal:**

```sql
CREATE TABLE memory_journal (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    entry_type TEXT NOT NULL,
    content TEXT NOT NULL,
    timestamp TEXT DEFAULT CURRENT_TIMESTAMP,
    is_personal INTEGER DEFAULT 1,
    significance_type TEXT,
    auto_context TEXT,
    deleted_at TEXT,
    is_archived INTEGER DEFAULT 0,
    version INTEGER NOT NULL DEFAULT 1,
    project_number INTEGER,
    project_owner TEXT,
    issue_number INTEGER,
    issue_url TEXT,
    pr_number INTEGER,
    pr_url TEXT,
    pr_status TEXT,
    workflow_run_id INTEGER,
    workflow_name TEXT,
    workflow_status TEXT,
    workspace_id TEXT DEFAULT 'default',
    trust_score REAL DEFAULT 0.5,
    validation_status TEXT DEFAULT 'none', -- Exactly 'passed', 'none', or 'failed'
    impact_score REAL DEFAULT 0.0,
    session_id TEXT,
    -- Team databases only
    author TEXT,
    origin_personal_id INTEGER
);
```

**tags:**

```sql
CREATE TABLE tags (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT UNIQUE NOT NULL,
    usage_count INTEGER DEFAULT 0
);
```

**entry_tags (junction table):**

```sql
CREATE TABLE entry_tags (
    entry_id INTEGER NOT NULL,
    tag_id INTEGER NOT NULL,
    PRIMARY KEY (entry_id, tag_id),
    FOREIGN KEY (entry_id) REFERENCES memory_journal(id) ON DELETE CASCADE,
    FOREIGN KEY (tag_id) REFERENCES tags(id) ON DELETE CASCADE
);
```

**relationships:**

```sql
CREATE TABLE relationships (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    from_entry_id INTEGER NOT NULL,
    to_entry_id INTEGER NOT NULL,
    relationship_type TEXT NOT NULL,
    description TEXT,
    created_at TEXT DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (from_entry_id) REFERENCES memory_journal(id) ON DELETE CASCADE,
    FOREIGN KEY (to_entry_id) REFERENCES memory_journal(id) ON DELETE CASCADE
);
```

**vec_embeddings (vector storage):**

```sql
-- Active sqlite-vec virtual table for semantic search:
CREATE VIRTUAL TABLE IF NOT EXISTS vec_embeddings USING vec0(
    chunk_size=256,
    entry_id INTEGER PRIMARY KEY,
    embedding float[<dimensions>]
);
-- detected model width; 384 for the default MiniLM model
-- Note: The `embeddings` table in `001-init.ts` is retained only for legacy schema compatibility.
```

### Full-Text Search & Additional Tables

**Additional Core & Team Tables:**

- **`entry_anchors`**: Tracks filesystem path anchors (`entry_id`, `anchor_path`, `anchor_type`, `status`, `last_checked_at`, `reviewed_at`) extracted from entries to detect stale code references.
- **`audit_runs`**: `STRICT` event-sourced audit execution ledger (`workspace_id`, `project_number`, `audit_kind`, `tier`, `scope_paths_json`, `head_sha`, `pass_count`, `outcome`, open severity counts, `fixed_counts_json`, `entry_id`, `audited_at`, `model`) powering Git-anchored dynamic trust scoring.
- **`entry_revisions`**: Stores content history snapshots (`entry_id`, `revision_number`, `content_snapshot`, `changed_at`, `changed_by`), retaining up to 10 revisions per entry.
- **`analytics_snapshots`**: Persists computed digest and analytics snapshots (`snapshot_type`, `created_at`, `data`) across server restarts.
- **`team_members`**: Created on every database. Stores RBAC roles (`author COLLATE NOCASE`, `role` in `'admin' | 'member' | 'viewer'`, `display_name`, `added_by`).
- **`author_aliases`**: Created on every database. Maps alternate author identities (`alias COLLATE NOCASE`, scoped by `workspace_id`) to a `canonical_author`. Only migrations `007` (`memory_journal.author`) and `020` (`memory_journal.origin_personal_id`) are team-conditional (`TEAM_ONLY_MIGRATION_VERSIONS = Set([7, 20])`).
- **`schema_migrations`**: Tracks applied migration versions (`version`, `name`, `applied_at`) managed by `MigrationManager`.
- **`vector_metadata`**: Key-value store (`key`, `value`) storing `model_name`, `dimensions`, and `embedding_format_version` (`'2'`, driving `formatVersionStale`).

**Full-text search (FTS5):**

> [!NOTE]
> The codebase uses SQLite FTS5 for full-text search with BM25 relevance ranking, phrase queries, and prefix matching. Two FTS5 virtual tables (`fts_content` with `porter unicode61` and `fts_trigram` with `tokenize='trigram', detail=none`) are maintained via 5 canonical triggers each that sync with `memory_journal` on insert, update, delete, soft-delete, and restore, powering the deterministic `fts` → `trigram` → `fts_relaxed` → `like` search cascade.

```sql
-- FTS5 virtual tables (managed by schema migrations):
CREATE VIRTUAL TABLE fts_content USING fts5(
  content, content=memory_journal, content_rowid=id, tokenize='porter unicode61'
);
-- Triggers: fts_content_ai, fts_content_au, fts_content_ad, fts_content_soft_delete, fts_content_restore

CREATE VIRTUAL TABLE fts_trigram USING fts5(
  content, content=memory_journal, content_rowid=id, tokenize='trigram', detail=none
);
-- Triggers: fts_trigram_ai, fts_trigram_au, fts_trigram_ad, fts_trigram_soft_delete, fts_trigram_restore
--
-- sanitizeFtsQuery strips FTS control syntax and cascades fts -> trigram -> fts_relaxed -> like (degraded: true).
```

---

## Performance Optimizations

### Token Efficiency

To maximize context windows for LLM clients, the server aggressively optimizes payload serialization:

- **YAML / Key-Value Serialization**: Resource text payloads are flattened into YAML or strict key-value formats rather than verbose JSON to save tokens.
- **Token Estimation**: JSON resource handlers (e.g., `src/handlers/resources/core/utilities.ts`, `health.ts`, `insights.ts`, `team.ts`) delegate to `injectTokenEstimate` (`src/observability/token-estimator.ts`) to embed `_meta.tokenEstimate` using `BYTES_PER_TOKEN_JSON = 2.8` (`Math.ceil(rawBytes / 2.8)`), matching tool call observability (`4.0` prose, `2.8` JSON, `3.2` code).

### SQLite Configuration

```sql
-- better-sqlite3 uses native file-based database
PRAGMA journal_mode = WAL;           -- Write-Ahead Logging for concurrent reads
PRAGMA synchronous = NORMAL;         -- Balanced durability/performance
PRAGMA foreign_keys = ON;
PRAGMA trusted_schema = OFF;         -- Disable potentially unsafe schema constructs
PRAGMA busy_timeout = 5000;          -- 5s wait for locks
PRAGMA temp_store = MEMORY;          -- In-memory temporary tables
PRAGMA cache_size = -64000;          -- ~64MB page cache (+ 256-entry LRU prepared statement cache; hits refresh recency; DDL CREATE, ALTER, DROP clears it)
PRAGMA mmap_size = 268435456;        -- 256MB memory-mapped I/O (when unencrypted)
```

### Indexes

```sql
-- Active entry, workspace, project & entity partial covering indexes (migrations 001–038)
CREATE INDEX idx_memory_journal_deleted ON memory_journal(deleted_at);
CREATE INDEX idx_memory_journal_recent ON memory_journal(deleted_at, timestamp DESC, id DESC);
CREATE INDEX idx_memory_journal_ws_active_recent ON memory_journal(workspace_id, timestamp DESC, id DESC) WHERE deleted_at IS NULL AND is_archived = 0;
CREATE INDEX idx_memory_journal_ws_recent ON memory_journal(workspace_id, timestamp DESC, id DESC) WHERE deleted_at IS NULL;
CREATE INDEX idx_memory_journal_ws_proj_recent ON memory_journal(workspace_id, project_number, timestamp DESC, id DESC) WHERE deleted_at IS NULL;
CREATE INDEX idx_memory_journal_project_recent ON memory_journal(project_number, timestamp DESC, id DESC) WHERE deleted_at IS NULL AND project_number IS NOT NULL;
CREATE INDEX idx_memory_journal_type_timestamp ON memory_journal(entry_type, timestamp DESC, id DESC) WHERE deleted_at IS NULL;
CREATE INDEX idx_memory_journal_session ON memory_journal(session_id, workspace_id, timestamp DESC, id DESC) WHERE deleted_at IS NULL AND session_id IS NOT NULL;
CREATE INDEX idx_memory_journal_workflow ON memory_journal(workflow_run_id, workspace_id, timestamp DESC, id DESC) WHERE deleted_at IS NULL AND workflow_run_id IS NOT NULL;
CREATE INDEX idx_memory_journal_ws_workflow_recent ON memory_journal(workspace_id, timestamp DESC, id DESC) WHERE deleted_at IS NULL AND workflow_run_id IS NOT NULL;
CREATE INDEX idx_memory_journal_ws_significant ON memory_journal(workspace_id, timestamp DESC, id DESC) WHERE deleted_at IS NULL AND significance_type IS NOT NULL;
CREATE INDEX idx_memory_journal_issue_ws_recent ON memory_journal(issue_number, workspace_id, timestamp DESC, id DESC) WHERE deleted_at IS NULL AND issue_number IS NOT NULL;
CREATE INDEX idx_memory_journal_pr_ws_recent ON memory_journal(pr_number, workspace_id, timestamp DESC, id DESC) WHERE deleted_at IS NULL AND pr_number IS NOT NULL;
CREATE INDEX idx_memory_journal_ws_autocontext ON memory_journal(workspace_id, id) WHERE deleted_at IS NULL AND auto_context IS NOT NULL;
CREATE INDEX idx_memory_journal_ws_validation ON memory_journal(workspace_id, validation_status, timestamp DESC, id DESC) WHERE deleted_at IS NULL AND validation_status != 'none';
CREATE INDEX idx_memory_journal_validation_recent ON memory_journal(validation_status, timestamp DESC, id DESC) WHERE deleted_at IS NULL AND validation_status != 'none';
CREATE INDEX idx_memory_journal_workflow_recent ON memory_journal(deleted_at, timestamp DESC, id DESC) WHERE deleted_at IS NULL AND workflow_run_id IS NOT NULL;
CREATE INDEX idx_memory_journal_significant_recent ON memory_journal(deleted_at, timestamp DESC, id DESC) WHERE deleted_at IS NULL AND significance_type IS NOT NULL;
CREATE INDEX idx_memory_journal_ws_deleted ON memory_journal(workspace_id, deleted_at DESC, id DESC) WHERE deleted_at IS NOT NULL;
CREATE INDEX idx_memory_journal_autocontext_id ON memory_journal(deleted_at, id) WHERE deleted_at IS NULL AND auto_context IS NOT NULL;

-- Anchor, revision & analytics snapshot lookups
CREATE INDEX idx_entry_anchors_stale ON entry_anchors(entry_id DESC) WHERE status = 'stale';
CREATE INDEX idx_entry_anchors_path_entry ON entry_anchors(anchor_path, entry_id);
CREATE INDEX idx_entry_anchors_entry_status_path ON entry_anchors(entry_id, status, anchor_path);
CREATE INDEX idx_entry_revisions_entry_id ON entry_revisions(entry_id, revision_number DESC);
CREATE INDEX idx_analytics_snapshots_type_created ON analytics_snapshots(snapshot_type, created_at DESC, id DESC);

-- Tag lookups
CREATE INDEX idx_tags_lower_name ON tags(LOWER(name), id);
CREATE INDEX idx_entry_tags_tag_entry ON entry_tags(tag_id, entry_id);

-- Relationship lookups (Migration 028 + Migration 035 covering & uniqueness indexes)
CREATE UNIQUE INDEX idx_relationships_from_to_type ON relationships(from_entry_id, to_entry_id, relationship_type);
CREATE INDEX idx_relationships_to_from_type ON relationships(to_entry_id, from_entry_id, relationship_type);
CREATE INDEX idx_relationships_created_at ON relationships(created_at DESC, id DESC, from_entry_id, to_entry_id, relationship_type);
CREATE INDEX idx_relationships_blocked_by ON relationships(created_at DESC, id DESC, from_entry_id, to_entry_id) WHERE relationship_type = 'blocked_by';

-- Audit run ledger lookups (Migrations 036 & 037; model provenance column added in Migration 038)
CREATE INDEX idx_audit_runs_ws_kind_at ON audit_runs(workspace_id, audit_kind, audited_at DESC, id DESC);
CREATE INDEX idx_audit_runs_ws_at ON audit_runs(workspace_id, audited_at DESC, id DESC);
CREATE INDEX idx_audit_runs_entry_id ON audit_runs(entry_id) WHERE entry_id IS NOT NULL;

-- Team RBAC, mirror & author alias lookups (team_members and author_aliases exist on every database)
CREATE INDEX idx_team_members_role ON team_members(role);
CREATE INDEX idx_author_aliases_canonical ON author_aliases(canonical_author COLLATE NOCASE);
CREATE INDEX idx_author_aliases_workspace ON author_aliases(workspace_id);
CREATE INDEX idx_memory_journal_origin_personal ON memory_journal(origin_personal_id) WHERE origin_personal_id IS NOT NULL; -- Team DB only (Migration 020)
```

### Lazy Loading

**ML dependencies:**

- Triggered asynchronously in the background during server startup (`void vectorManager.initialize()`)
- Guarded by `initialize()` (`initializationPromise`) so on-demand calls wait safely if warmup is still in progress
- Cached in memory for subsequent semantic and hybrid searches
- Keeps server startup readiness `<1s` while pre-warming embeddings for instant first queries

---

## Concurrency Model

### better-sqlite3 Native Model

- better-sqlite3 operates as a native file-based database
- WAL mode enables concurrent read access
- Single-threaded within Node.js event loop
- Synchronous API eliminates callback complexity

### Transaction Safety

```typescript
// better-sqlite3 uses synchronous atomic transactions via db.transaction() (using .immediate() via runImmediateWriteTx() for top-level writes)
const db = this.db!;
const createEntryTx = db.transaction(() => {
  db.prepare("INSERT INTO memory_journal ...").run(...);
  db.prepare("INSERT OR IGNORE INTO tags ...").run(...);
  db.prepare("INSERT INTO entry_tags ...").run(...);
});
createEntryTx.immediate(); // Acquires BEGIN IMMEDIATE so WAL writers honor busy_timeout; commits or rolls back automatically
```

**Key principle:** Atomic synchronous transactions via `better-sqlite3`'s native `db.transaction()` wrapper (invoking `.immediate()` via `runImmediateWriteTx()` for top-level write transactions so WAL writers honor `busy_timeout`, falling back to nested savepoints via `tx()` when already inside a transaction) with automatic rollback on error.

---

## Error Handling

### Deterministic Structured Responses

Every tool handler validates its inputs and wraps execution in `try/catch`, converting any `MemoryJournalMcpError` (or unexpected error) into a deterministic structured response via `formatHandlerError(err)`. The architecture defines a strict class hierarchy for errors (`MemoryJournalMcpError` subclasses) alongside an `ErrorCategory` taxonomy and `ErrorFieldsMixin` on all tool output schemas.

Agents never see raw JavaScript exceptions, unhandled protocol crashes, or silent failures — every error is returned as a structured payload with actionable recovery guidance:

```typescript
import { ValidationError } from "../types/errors.js";
import { formatHandlerError } from "../utils/error-helpers.js";

export async function handleCreateEntry(args: Record<string, unknown>) {
  try {
    if (!args.content) {
      throw new ValidationError("create_entry failed: 'content' is required");
    }
    // ... business logic ...
  } catch (err) {
    return formatHandlerError(err);
    // Returns: { success: false, error, code, category, suggestion, recoverable }
  }
}
```

**Key guarantees:**

- ✅ Handlers return structured `{ success: false, error, code, category, suggestion, recoverable }` payloads via `formatHandlerError()`—never throwing raw MCP exceptions
- ✅ No silent failures — every code path produces an explicit, schema-validated response
- ✅ Error responses include error codes, categories, and actionable `suggestion` text for autonomous agent recovery
- ✅ GitHub tokens and credentials are automatically scrubbed from error messages

**Why this matters for agents:** AI assistants receive deterministic structured error payloads with explicit `suggestion` and `recoverable` fields that drive autonomous self-healing without terminating the MCP tool execution loop.

### Graceful Degradation

```typescript
// Git integration optional
let gitContext: GitContext | null = null;
try {
  gitContext = await github.getRepoContext();
} catch {
  // Continue without Git - not a fatal error
}

// Semantic search with lazy initialization
try {
  const results = await vectorManager.search(query, limit, 0.25);
  return results;
} catch (error) {
  logger.warning("Semantic search unavailable", { error });
  return { success: false, error: "Semantic search temporarily unavailable" };
}
```

### Input Validation (Zod Schemas)

```typescript
import { z } from 'zod';

const CreateEntrySchema = z.object({
  content: z.string().min(1),
  entry_type: z.enum(['project_decision', 'technical_achievement', ...]).optional(),
  tags: z.array(z.string()).optional(),
});

// Parameterized queries prevent SQL injection
db.prepare('INSERT INTO memory_journal (content) VALUES (?)').run(content);
```

### Output Schema Compatibility

Tools strictly separate input and output validations.

```typescript
const BackupResultOutputSchema = z
  .object({
    success: z.boolean(),
    message: z.string().optional(),
    filename: z.string().optional(), // present on success
    path: z.string().optional(),
    sizeBytes: z.number().optional(), // present on success
    error: z.string().optional(),
  })
  .extend(ErrorFieldsMixin.shape);
```

---

## Deployment Architecture

### npm Deployment

```
npm install -g memory-journal-mcp
    │
    │
    ▼
~/.npm/lib/node_modules/memory-journal-mcp/
    │
    ├── dist/cli.js
    ├── skills/ (memory-journal-mcp, opentelemetry, datadog — served via SEP-2640)
    └── ...
```

### Docker Deployment

```
writenotenow/memory-journal-mcp:latest
    │
    ├── Alpine Linux base (minimal)
    ├── Node.js 24+ (recommend Node.js 26.x LTS)
    ├── All dependencies included
    └── Non-root user execution

Volume Mount: ./data ──► /app/data
```

---

## Modern TypeScript Architecture Details

### What Changed

**Before (legacy Python):**

- Python with sqlite3 and optional FAISS/sentence-transformers
- Native dependencies required compilation on some platforms
- Separate PyPI distribution

**After (modern TypeScript rewrite):**

- Native SQLite via better-sqlite3, zero WASM dependencies
- better-sqlite3 (native SQLite), sqlite-vec (vector search), @huggingface/transformers (embeddings)
- Cross-platform compatibility (Windows, macOS, Linux)
- npm distribution with zero build-time dependencies

### Migration Path

The refactoring is **100% backward compatible**:

- All MCP tool signatures unchanged
- All MCP prompt signatures unchanged
- All MCP resource URIs unchanged
- Existing database files are migrated in place on startup (migrations 001–038; migrations 007 and 020 only on team databases). No separate manual migration step.
- Environment variables unchanged

**No action required** for existing users - simply upgrade and restart!

### Key Architecture Patterns

**1. `McpServer` Tool Registration & Interceptors**

```typescript
// src/server/mcp-server/tool-registration/index.ts & register-tools.ts — server.registerTool() loop + attachListToolsInterceptor / attachCallToolInterceptor
for (const tool of allTools) {
  server.registerTool(tool.name, buildToolRegistrationOptions(tool), async (args: unknown, extra: unknown) => {
    const result = await callTool(tool.name, toolArgs, db, vectorManager, github, customToolHandlerConfig, progressContext, teamDb ?? undefined, teamVectorManager ?? undefined);
    // Broadcasts resource update notifications on mutations and formats structuredContent
    return hasOutputSchema
      ? { content: [{ type: "text", text: textContent }], structuredContent: result as Record<string, unknown> }
      : { content: [{ type: "text", text: textContent }] };
  });
}
attachListToolsInterceptor(requestHandlers, configManager, allToolNames, readOnlyHints, context.runtime.auditLogger);
attachReadScopeListInterceptors(requestHandlers, context.runtime.auditLogger);
attachCallToolInterceptor(requestHandlers, context, options, prompts, allTools, allToolNames, customToolHandlerConfig, readOnlyHints);
```

**2. Modular Tool Definitions (`ToolDefinition` & `ToolRegistration`)**

```typescript
// Each domain module (src/handlers/tools/core/, search/, github/, etc.) exports ToolDefinition[] via get<Group>Tools(context)
// src/handlers/tools/index.ts — getTools() returns cached/filtered ToolRegistration[] and callTool() dispatches via Map.get(name)
export function getTools(
  db: IDatabaseAdapter,
  filterConfig: ToolFilterConfig | null,
  vectorManager?: VectorSearchManager,
  github?: GitHubIntegration,
  config?: ToolHandlerConfig,
  teamDb?: IDatabaseAdapter,
  teamVectorManager?: VectorSearchManager
): ToolRegistration[] {
  ensureToolCache(db, vectorManager, github, config, teamDb, teamVectorManager);
  // Returns filtered ToolRegistration[] (cached per filterConfig/runtime) or full mappedToolsCache
  // ...
}

export async function callTool(
  name: string,
  args: Record<string, unknown>,
  db: IDatabaseAdapter,
  vectorManager?: VectorSearchManager,
  github?: GitHubIntegration,
  config?: ToolHandlerConfig,
  progress?: ProgressContext,
  teamDb?: IDatabaseAdapter,
  teamVectorManager?: VectorSearchManager
): Promise<unknown> {
  ensureToolCache(db, vectorManager, github, config, teamDb, teamVectorManager);
  const mapToUse = config?.runtime?.toolMapCache ?? toolMapCache ?? EMPTY_TOOL_MAP;
  const tool = mapToUse.get(name); // (after pre-healing guards, healing, and optional read_resource rewrite)
  if (!tool) throwToolNotFoundError(name);
  return await tool.handler(args);
}
```

**3. Dependency Injection via `ServerContext` & `DatabaseAdapterProxy`**

```typescript
// src/server/mcp-server/initialization.ts & src/server/mcp-server/types.ts — ServerContext wires db, teamDb, vectorManager, github, and configManager
// Inside setupCoreDatabasesAndAudit(options, runtime):
const primaryDb = await DatabaseAdapterFactory.create(dbPath, options);
await primaryDb.initialize();
const db = DatabaseAdapterProxy.create(primaryDb, testDb);

// Inside initializeDependencies(options): combines setupCoreDatabasesAndAudit(), initializeTeamDatabase() (teamDb), vectorManager, github, and configManager into ServerContext
```

### Benefits Realized

- **Maintainability**: 10x easier to navigate and modify
- **Testability**: Each module can be unit tested
- **Reusability**: Components usable outside MCP context
- **Performance**: No degradation (all async preserved)
- **Security**: Easier to audit and validate
- **Documentation**: Self-documenting structure

---

## Platform & API Technical Improvements

> [!NOTE]
> These improvements were originally implemented in the legacy Python codebase. The modern TypeScript rewrite preserved all fixes using equivalent patterns (`simple-git` instantiated with `{ baseDir }` — setting `windowsHide: true` internally — alongside direct `child_process` helpers passing `windowsHide: true` and isolated `stdio`, plus `cwd` / `baseDir` options for working directory management).

### Windows Platform Fixes

**Subprocess Handling:**

- **Issue**: Git commands hung indefinitely on Windows when MCP server used stdio communication
- **Root Cause**: Subprocess calls inherited stdin from MCP server's stdio channel, causing deadlocks
- **Solution**: Isolated subprocess execution (`simple-git` setting `windowsHide: true` internally with `{ baseDir }`, and direct `child_process` helpers passing `windowsHide: true` and isolated `stdio`)
- **Impact**: All Git operations now work reliably on Windows

**Working Directory Management:**

- **Issue**: Server starting in wrong directory, causing "Not a Git repository" errors
- **Solution**: Working directory set on startup; `cwd` parameter in MCP config recommended
- **Impact**: Reliable Git context detection regardless of startup location

### GitHub Projects v2 Migration

**API Modernization:**

- **Old**: REST API endpoints (`/users/{owner}/projects`)
- **New**: Projects v2 (GraphQL). The server loads one project with `projectV2(number:)` on user, repository, or organization. It does not run `projectsV2(first:)`.
- **Reason**: REST API deprecated (returns HTTP 410 Gone)
- **Token Requirement**: `read:project` or `project` scope

**Query Example:**

```graphql
query ($owner: String!, $number: Int!) {
  user(login: $owner) {
    projectV2(number: $number) {
      id
      number
      title
    }
  }
}
# The same projectV2(number:) selection is used on repository and organization.
```

---

## Architectural Rules (MCP Builder Standards)

**Dual-Schema Pattern:**
Every tool defines two input schemas—a relaxed SDK-facing `*SchemaMcp` input schema (accepting stringified/aliased LLM payloads) and a strict handler-internal `*Schema` input schema—alongside a separate `*OutputSchema` (mixing in `ErrorFieldsMixin`). No `argsSchema` for empty or zero-argument prompts.

**Error Handling:**
All tool handlers catch domain and validation errors (`MemoryJournalMcpError` subclasses) and return deterministic `{ success: false, error, code, category, suggestion, recoverable }` payloads via `formatHandlerError(err)`—never throwing raw MCP protocol exceptions. Every tool output schema mixes in `ErrorFieldsMixin` so error payloads pass strict output validation.

**Limits:**

- `DOCKER_README.md` must not exceed 25,000 UTF-8 bytes.
- `server.json` must use `:latest` for identifier.

---

## Future Architecture Improvements

Planned enhancements:

1. **Connection pooling** - Reuse connections
2. **Cache layer** - Redis for hot data
3. **Incremental embeddings** - Background generation
4. **Plugin system** - Custom search/export plugins
5. **Distributed sync** - Cross-machine replication (multi-project routing via `PROJECT_REGISTRY` and multi-team search via `ADDITIONAL_TEAM_DBS` are already supported)

---

**Next:** Check out [Schema](Schema) or [Performance](Performance) pages.
