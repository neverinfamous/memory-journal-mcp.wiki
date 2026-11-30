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
├── cli/                            # CLI implementation
│   ├── index.ts                   # CLI entry point
│   ├── option-groups.ts           # CLI flags and option groups
│   ├── program.ts                 # CLI program definition
│   ├── server-options-builder.ts  # Server options mapping
│   └── commands/                  # Modular CLI command definitions
├── index.ts                        # Module exports
├── version.ts                      # Current package version
├── auth/                           # OAuth 2.1 authentication
│   ├── index.ts                   # Barrel re-export
│   ├── types.ts                   # Auth config & token types
│   ├── auth-context.ts            # Request-scoped auth context
│   ├── scopes.ts                  # Scope definitions & enforcement
│   ├── scope-map.ts               # Tool → scope mapping
│   ├── middleware.ts              # Bearer token extraction
│   ├── token-validator.ts         # JWT/JWKS validation (jose)
│   ├── validation.ts              # OAuth token validation utilities
│   ├── oauth-resource-server.ts   # RFC 9728 metadata endpoint
│   ├── authorization-server-discovery.ts  # RFC 8414 discovery
│   ├── transport-agnostic.ts      # Auth for stdio/HTTP
│   └── errors.ts                  # Auth-specific error classes
├── codemode/                       # Code Mode sandbox
│   ├── index.ts                   # Barrel re-export
│   ├── types.ts                   # Sandbox types & config
│   ├── api-constants.ts           # Method registry & aliases
│   ├── constants/                 # Method aliases, examples & positional params
│   ├── normalizers/               # Parameter normalizers & domain interceptions
│   ├── worker/                    # Prototype hardening, node shims, result compactor
│   ├── api/                       # API building logic
│   ├── worker-api-proxy.ts        # Worker API proxy
│   ├── worker-result-proxy.ts     # Worker result tracking
│   ├── auto-return.ts             # Auto-return logic
│   ├── security.ts                # Static code validation
│   ├── type-generator.ts          # TypeScript declaration generator
│   ├── sandbox-factory.ts         # Worker sandbox initialization
│   ├── param-normalizer.ts        # Global argument normalization & anti-hallucination
│   ├── worker-sandbox.ts          # worker_threads V8 isolate sandbox & pre-warmed pool (prod)
│   └── worker-script.ts           # Worker entry point
├── constants/                      # Configuration & constants
│   ├── instructions/              # Modular instruction segments & markdown fragments
│   ├── server-instructions.ts     # HELP_CONTENT map + generateStandardInstructions() / generateCodeModeInstructions() + composable segments
│   └── icons.ts                   # MCP icon constants
├── database/                       # Storage layer
│   ├── adapter-factory.ts         # Database adapter factory
│   ├── core/                      # Core database interfaces (`interfaces.ts`)
│   │   └── interfaces.ts         # DatabaseAdapter interface (`ENTRY_COLUMNS` in `sqlite-adapter/entries/shared.ts`)
│   ├── migrations/                # Version-controlled migrations
│   │   ├── 001-init.ts ... 028-add-briefing-signal-indexes.ts
│   │   ├── migration.ts          # Migration interface contract
│   │   ├── migration-list.ts     # Sequential migration chain array registry
│   │   └── migration-manager.ts  # Transactional runner & self-healing legacy retrofitting
│   └── sqlite-adapter/            # Native SQLite implementation
│       ├── index.ts               # DatabaseAdapter barrel re-export
│       ├── database-adapter.ts    # DatabaseAdapter class
│       ├── adapter-delegates.ts   # Base delegate layer (connection, managers, operations)
│       ├── native-connection.ts   # better-sqlite3 connection mgmt
│       ├── backup.ts              # Backup/restore operations
│       ├── tags.ts                # Tag CRUD & batch linking
│       ├── relationships.ts       # Relationship queries
│       ├── aliases.ts             # Author alias management
│       ├── members.ts             # Team member & RBAC operations
│       ├── health-operations.ts   # Database health & statistics operations
│       ├── lifecycle-operations.ts # Archive, auto-prune & lifecycle operations
│       ├── insights-operations.ts # Cross-project & collaboration insights
│       ├── insights/              # Modular insight query helpers (entry-digest-queries, cross-project, team-collaboration)
│       ├── vector-operations.ts   # sqlite-vec vector table operations
│       ├── repo-map-anchors.ts    # Indexed entry_anchors aggregation for memory://repo-map
│       └── entries/               # Entry operations
│           ├── index.ts           # Entry manager barrel
│           ├── anchors.ts         # File anchor extraction & queries
│           ├── crud.ts            # CRUD barrel re-export
│           ├── crud-write.ts      # Create and soft/hard delete operations
│           ├── crud-update.ts     # Update operations
│           ├── crud-read.ts       # Get by ID, recent, deleted
│           ├── fuzzy-matcher.ts   # Levenshtein / token-overlap duplicate matching
│           ├── revisions.ts       # Entry revision history
│           ├── search/            # FTS5, fuzzy, date-range, and entity lookup modules (index, query, fts-and-hybrid, date-and-pagination, entity-lookups, cursor, fts-sanitizer)
│           ├── statistics.ts      # Analytics queries
│           ├── importance.ts      # Significance scoring
│           ├── digest.ts          # Digest generation
│           └── shared.ts          # Shared query helpers
├── filtering/                      # Tool management
│   ├── readonly-filter-cache.ts   # Memoized readonly / post-readonly filter state cache
│   ├── tool-constants.ts          # Canonical TOOL_GROUPS, META_GROUPS
│   └── tool-filter.ts             # Tool group filtering, ALWAYS_ENABLED_TOOLS, & getEnabledGroups()
├── audit/                          # Audit logging & resource
│   ├── index.ts
│   ├── types.ts
│   ├── audit-logger.ts
│   ├── audit-resource.ts           # memory://audit resource
│   └── interceptor.ts
├── markdown/                       # Markdown import/export
│   ├── index.ts                    # Barrel re-exports (`FrontmatterData`, `ExportSummary`, `ImportSummary`)
│   ├── exporter.ts
│   ├── converters/                 # External vault converters (index, obsidian, notion, logseq, yaml-parser, utils)
│   ├── frontmatter.ts
│   └── importer.ts
├── observability/                  # Metrics & token tracking
│   ├── index.ts
│   ├── interceptor.ts
│   ├── latency-tracker.ts          # Rolling P50/P95/P99 latency percentiles
│   ├── metrics.ts
│   ├── metrics-server.ts           # Standalone Prometheus /metrics HTTP server
│   ├── prometheus-formatter.ts     # Prometheus text exposition formatter
│   └── token-estimator.ts          # Powers memory://metrics/* resources
├── github/                         # GitHub API integration
│   └── github-integration/        # REST + GraphQL + caching
│       ├── index.ts               # GitHubIntegration class
│       ├── types.ts               # GitHub response types
│       ├── client.ts              # HTTP client & auth
│       ├── issues.ts              # Issue operations
│       ├── pull-requests.ts       # PR operations
│       ├── projects.ts            # Projects v2 (GraphQL)
│       ├── milestones.ts          # Milestone CRUD
│       ├── insights.ts            # Repo traffic/insights
│       └── repository.ts          # Repo metadata
├── handlers/                       # MCP protocol handlers
│   ├── tools/                     # comprehensive MCP tools (modularized)
│   │   ├── index.ts              # Barrel: getTools(), callTool()
│   │   ├── arg-interceptions.ts  # Pre-validation argument alias & coercion interceptors
│   │   ├── schemas.ts            # Shared Zod output schemas
│   │   ├── schemas/              # Constants, hallucination healer, and output schemas
│   │   ├── error-fields-mixin.ts  # ErrorFieldsMixin stub (re-exports from utils/errors/error-response-fields.ts)
│   │   ├── core/                 # core tools
│   │   ├── search/               # search tools
│   │   │   ├── index.ts          # Barrel
│   │   │   ├── fts.ts            # FTS5 search
│   │   │   ├── hybrid.ts         # Hybrid search
│   │   │   ├── auto.ts           # Auto search
│   │   │   ├── cross-team.ts     # Cross-team search
│   │   │   ├── date-range-search.ts # Date range search
│   │   │   ├── misc-tools.ts     # Misc search tools
│   │   │   ├── schemas.ts        # Search schemas
│   │   │   ├── search-entries.ts # Core search logic
│   │   │   ├── semantic-search.ts # Semantic search
│   │   │   └── helpers.ts        # Search helpers
│   │   ├── analytics.ts          # analytics tools
│   │   ├── relationships.ts      # relationship tools
│   │   ├── io/                   # IO tools (export_entries, export_markdown, import_markdown, import_external)
│   │   ├── admin/                # Admin tools (modularized)
│   │   │   ├── index.ts          # Admin tools barrel
│   │   │   ├── schemas.ts        # Admin Zod schemas barrel
│   │   │   ├── schemas/          # Modular admin input/output schemas
│   │   │   ├── core-tools.ts     # Entry update, delete, restore
│   │   │   ├── restore-entry-tool.ts # Entry restore tool & schema
│   │   │   ├── batch-tools.ts    # Batch create, update, delete
│   │   │   ├── vector-tools.ts   # Vector index rebuild/stats/add
│   │   │   ├── misc-tools.ts     # Tag merge & audit log search tools
│   │   │   ├── lifecycle-tools.ts # Auto-prune & lifecycle management
│   │   │   ├── project-tools.ts  # Project registry management tools
│   │   │   └── update_configuration.ts # Runtime update_configuration
│   │   ├── backup.ts             # backup tools
│   │   ├── team/                 # team tools
│   │   │   ├── index.ts          # Barrel: getTeamTools()
│   │   │   ├── schemas.ts        # Team Zod schemas barrel (input + output)
│   │   │   ├── schemas/          # Modular team input/output schemas
│   │   │   ├── core-tools.ts     # core tools (create, get_by_id, get_recent, list_tags)
│   │   │   ├── search-tools.ts   # search tools (search, search_by_date_range, list_deleted)
│   │   │   ├── admin-tools/      # admin tools (index, crud, batch)
│   │   │   ├── analytics-tools.ts # analytics tools (get_statistics, get_cross_project_insights, get_collaboration_matrix)
│   │   │   ├── relationship-tools.ts # relationship tools (link, visualize)
│   │   │   ├── export-tools.ts   # export tools (export_entries)
│   │   │   ├── io-tools.ts       # IO tools (export_markdown, import_markdown, team_import_external)
│   │   │   ├── backup-tools.ts   # backup tools (backup, list_backups)
│   │   │   ├── vector-tools.ts   # vector tools (semantic_search, stats, rebuild, add)
│   │   │   ├── member-tools.ts   # member mgmt tools (add, remove, update_role, list, get)
│   │   │   ├── alias-tools.ts    # author alias mgmt tools
│   │   │   ├── rbac.ts           # Team Role-Based Access Control logic
│   │   │   └── helpers.ts        # Team tool helpers
│   │   ├── codemode/             # Code Mode tools (modularized)
│   │   │   ├── index.ts          # Barrel: getCodeModeTools()
│   │   │   ├── handler.ts        # mj_execute_code handler & sandbox execution
│   │   │   ├── schemas.ts        # Code Mode Zod schemas
│   │   │   ├── singleton-state.ts # Shared Code Mode singleton state
│   │   │   ├── code-healer.ts    # Autonomous healing suggestions for Code Mode
│   │   │   ├── json-entry-recovery.ts # JSON entry payload recovery
│   │   │   ├── sql-recovery.ts   # SQL hallucination recovery
│   │   │   ├── payload-synthesizer.ts # Payload synthesis from query/payload/entry
│   │   │   └── secure-dispatcher.ts # Secure RPC method dispatcher
│   │   ├── git.ts                # git tools
│   │   ├── github.ts             # Barrel (re-exports from github/)
│   │   └── github/               # GitHub tools
│   │       ├── schemas.ts        # GitHub output schemas
│   │       ├── helpers.ts        # resolveOwner, resolveOwnerRepo
│   │       ├── context-tool.ts   # get_github_context tool
│   │       ├── read-tools.ts     # read tools
│   │       ├── mutation-tools.ts # Backward-compat barrel (re-exports kanban + issue tools)
│   │       ├── issue-tools.ts   # issue lifecycle tools (create/close with entry)
│   │       ├── kanban-tools.ts   # Kanban tools
│   │       ├── milestone-tools.ts # milestone tools
│   │       ├── insights-tools.ts # insights tools
│   │       └── copilot-tools.ts  # Copilot reviews tool
│   ├── resources/                 # multiple MCP resources (modularized)
│   │   ├── index.ts              # Barrel: getResources(), readResource(), central registry
│   │   ├── shared.ts             # Shared resource types, BriefingConfig defaults & GitHub repo guard
│   │   ├── core/                 # Core resources
│   │   │   ├── index.ts         # Core resources
│   │   │   ├── agent-context.ts # Agent context resource
│   │   │   ├── health.ts        # Health check resource
│   │   │   ├── instructions.ts  # Server instructions resource
│   │   │   ├── metrics-resource.ts # Metrics resource
│   │   │   ├── utilities.ts     # Recent, significant, rules, workflows & skills resources
│   │   │   └── briefing/        # Briefing resource (modularized)
│   │   │       ├── index.ts     # Briefing builder
│   │   │       ├── context-section.ts   # Context section
│   │   │       ├── github-section.ts    # GitHub section
│   │   │       ├── insights-section.ts  # Insights section
│   │   │       ├── system-section.ts    # System section
│   │   │       └── user-message.ts      # Briefing Markdown table formatter
│   │   ├── graph.ts              # graph resources
│   │   ├── github.ts             # GitHub resources
│   │   ├── insights.ts           # insights resources
│   │   ├── team.ts               # team resources
│   │   ├── help.ts               # help resources (memory://help, memory://help/{group})
│   │   ├── tools-catalog.ts      # tools catalog resource (memory://tools/available)
│   │   ├── repo-map/             # live repository map resource (memory://repo-map/{+repo})
│   │   │   ├── index.ts          # Resource handler, target resolver, and 60s LRU scan cache
│   │   │   ├── scanner.ts        # Bounded filesystem scanner, realpath containment, secret exclusion
│   │   │   ├── labels.ts         # AGENT_README.md tree labels + header fallback extractor
│   │   │   ├── git-recency.ts    # Single-pass cached git log recency overlay
│   │   │   ├── renderer.ts       # Compact single-fenced Markdown tree renderer
│   │   │   └── types.ts          # Traversal, cache, and rendering constants/types
│   │   ├── templates.ts          # template resources
│   │   └── staleness.ts          # staleness resources
│   └── prompts/                   # multiple MCP prompts (modularized)
│       ├── index.ts              # Prompt composition root
│       ├── workflow.ts           # workflow & entry management prompts
│       ├── analytics.ts          # analytics & goal-tracker prompts
│       ├── github.ts             # GitHub project, PR & Commander prompts (barrel)
│       ├── github-commander.ts   # issue-commander & pr-commander prompts
│       ├── git.ts                # Git commit & quickcommit prompts
│       ├── adversarial.ts        # adversarial review & audit prompts
│       ├── adversarial-helpers.ts # adversarial prompt builders & rubrics
│       ├── optimizer.ts          # optimize-journal prompt
│       ├── cms-supervisor.ts     # cms-rem-supervisor (CMS-04) prompt
│       └── load-briefing.ts      # load-briefing prompt
├── server/                         # Server infrastructure
│   ├── mcp-server/                # MCP server setup
│   │   ├── core.ts                # Server core logic
│   │   ├── initialization.ts      # Lifecycle initialization
│   │   ├── tool-registration.ts   # Tool registration barrel
│   │   └── tool-registration/     # Modular tool registration & interceptors
│   │       ├── index.ts           # Registration orchestrator
│   │       ├── register-tools.ts  # SDK tool registration & error formatting
│   │       ├── list-interceptor.ts # Tool listing interceptor & filtering
│   │       └── call-interceptor.ts # Tool execution interceptor & healing
│   ├── subscription-manager.ts    # Real-time resource subscriptions
│   ├── auto-prune.ts              # Importance-based garbage collection on startup
│   └── registration.ts            # Tool/resource/prompt registration
├── transports/                     # HTTP transport layer
│   └── http/                      # Modularized HTTP transport
│       ├── index.ts               # Barrel re-export
│       ├── types.ts               # Config, constants, rate limiting types
│       ├── security.ts            # CORS, security headers, rate limiting
│       ├── handlers.ts            # Health, root info, auth middleware
│       └── server/                # HTTP server implementations
│           ├── index.ts           # Barrel re-exports
│           ├── context-middleware.ts # Request-context & principal AsyncLocalStorage middleware
│           ├── http-oauth-setup.ts # OAuth 2.1 metadata & middleware bootstrap
│           ├── http-transport.ts  # HttpTransport class (Express app, security headers, rate limiting, auth)
│           ├── protocol-handlers.ts # Stateful/stateless Streamable HTTP & Legacy SSE dispatch + sweep timer
│           ├── protocol-route-handlers.ts # Express route registration, verifySessionOwner & capacity guards
│           ├── session-creator.ts # Stateful Streamable HTTP & Legacy SSE session factory
│           └── legacy-sse.ts      # LegacySSEServerTransport (MCP 2024-11-05)
├── types/                          # TypeScript definitions (modularized)
│   ├── index.ts                   # Barrel re-exports
│   ├── entities.ts                # Core entity types
│   ├── error-types.ts             # Error type interfaces & categories
│   ├── errors.ts                  # Typed error classes
│   ├── filtering.ts               # Tool filtering types
│   └── github.ts                  # GitHub integration types
├── utils/                          # Shared utilities
│   ├── config-manager.ts          # Runtime configuration state manager
│   ├── config-resolver.ts         # 4-tier config & .env/secrets.env discovery
│   ├── mcp-logger.ts              # MCP logging utility
│   ├── issue-logger.ts            # Autonomous healing telemetry logger
│   ├── workspace-resolver.ts      # Multi-tenant workspace & project context resolver
│   ├── logger.ts                  # General logger
│   ├── maintenance-lock.ts        # Background maintenance lock
│   ├── query-helpers.ts           # Shared query helpers
│   ├── request-context.ts         # Request context storage
│   ├── error-helpers.ts           # formatHandlerError()
│   ├── github-helpers.ts          # GitHub utility functions
│   ├── progress-utils.ts          # Progress notifications
│   ├── resource-annotations.ts   # Resource annotation presets (HIGH/MEDIUM/LOW_PRIORITY, ASSISTANT_FOCUSED)
│   ├── security-utils.ts          # Input validation & sanitization
│   ├── vector-index-helpers.ts    # Vector index rebuild helpers
│   └── errors/                    # Error-specific utilities
│       ├── error-response-fields.ts # Formatted error fields
│       └── suggestions.ts         # Error suggestions
├── vendor/                         # Vendored internal packages (lib-agent-exec, lib-git-history)
└── vector/                         # ML/semantic search
    └── vector-search-manager/     # sqlite-vec + transformers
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
- **Health Metrics**: With default graph pivots enabled, calculates the 14-day unlinked rate and recommends `relationships` on create or `link_entries` / `mj.relationships.linkEntries` when >30% of recent entries (≥5 samples) are unlinked; in legacy `--no-briefing-graph` mode, calculates `orphanRatio` and recommends the `optimize-journal` prompt when `orphanRatio > 0.2`.
- **Session Briefing Guardrails**: Surfaces active runtime deprecation warnings (`getDeprecationWarnings()`) and appends the `Context ingested. Await explicit user instruction before execution.` directive.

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
- Version-controlled schema migrations via `MigrationManager` (001 to 028) with self-healing legacy database retrofitting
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
- Generate embeddings via @huggingface/transformers
- sqlite-vec index management
- Semantic similarity search

**Lazy Loading Pattern:**

`initialize()` loads `@huggingface/transformers` `pipeline` (`feature-extraction`) and keeps `initializationPromise` after success (it is cleared only if initialization fails). Embeddings use the detected model width (384 for the default MiniLM model). `searchVectors` oversamples with `k = limit * 4` and drops rows where `deleted_at IS NOT NULL` before `LIMIT`. Cosine similarity is `1 - (distance² / 2)`, then entries are hydrated with `getEntriesByIds`.

```typescript
const { pipeline } = await import("@huggingface/transformers");
this.pipeline = await pipeline("feature-extraction", this.modelName, { dtype: "fp32" });
// initializationPromise is retained after success

// searchVectors: FROM vec_embeddings v CROSS JOIN memory_journal mj ON v.entry_id = mj.id WHERE v.embedding MATCH ? AND v.k = ? AND mj.deleted_at IS NULL LIMIT ?
// k is bound to limit * 4; LIMIT is the caller's limit
const similarity = 1 - (distance * distance) / 2;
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

- **`entry_anchors`**: Tracks filesystem path anchors (`entry_id`, `anchor_path`, `anchor_type`, `status`, `last_checked_at`) extracted from entries to detect stale code references.
- **`entry_revisions`**: Stores content history snapshots (`entry_id`, `revision_number`, `content_snapshot`, `changed_at`, `changed_by`), retaining up to 10 revisions per entry.
- **`analytics_snapshots`**: Persists computed digest and analytics snapshots (`snapshot_type`, `created_at`, `data`) across server restarts.
- **`team_members`**: Created on every database. Stores RBAC roles (`author COLLATE NOCASE`, `role` in `'admin' | 'member' | 'viewer'`, `display_name`, `added_by`).
- **`author_aliases`**: Created on every database. Maps alternate author identities (`alias COLLATE NOCASE`, scoped by `workspace_id`) to a `canonical_author`. Only migrations `007` (`memory_journal.author`) and `020` (`memory_journal.origin_personal_id`) are team-conditional (`TEAM_ONLY_MIGRATION_VERSIONS = Set([7, 20])`).
- **`schema_migrations`**: Tracks applied migration versions (`version`, `name`, `applied_at`) managed by `MigrationManager`.
- **`vector_metadata`**: Key-value store (`key`, `value`) tracking vector index metadata and incremental rebuild state.

**Full-text search (FTS5):**

> [!NOTE]
> The codebase uses SQLite FTS5 for full-text search with BM25 relevance ranking, phrase queries, and prefix matching. An FTS5 virtual table (`fts_content`) is maintained via triggers that sync with the `memory_journal` table on insert, update, delete, soft-delete, and restore.

```sql
-- FTS5 virtual table (managed by schema migrations):
CREATE VIRTUAL TABLE fts_content USING fts5(
  content, content=memory_journal, content_rowid=id, tokenize='porter unicode61'
);
-- Triggers: fts_content_ai, fts_content_au, fts_content_ad, fts_content_soft_delete, fts_content_restore
--
-- sanitizeFtsQuery strips FTS control syntax and runs MATCH.
-- LIKE (degraded: true) is the fallback on empty sanitized input, page-1 zero-hit MATCH queries with LIKE substring matches, or MATCH syntax errors.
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
-- Active entry, workspace, project & entity partial covering indexes (migrations 001–028)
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

-- Anchor, revision & analytics snapshot lookups
CREATE INDEX idx_entry_anchors_entry_id ON entry_anchors(entry_id);
CREATE INDEX idx_entry_anchors_anchor_path ON entry_anchors(anchor_path);
CREATE INDEX idx_entry_anchors_stale ON entry_anchors(entry_id DESC) WHERE status = 'stale';
CREATE INDEX idx_entry_revisions_entry_id ON entry_revisions(entry_id, revision_number DESC);
CREATE INDEX idx_analytics_snapshots_type_created ON analytics_snapshots(snapshot_type, created_at DESC, id DESC);

-- Tag lookups
CREATE INDEX idx_tags_lower_name ON tags(LOWER(name), id);
CREATE INDEX idx_entry_tags_tag_entry ON entry_tags(tag_id, entry_id);

-- Relationship lookups
CREATE INDEX idx_relationships_from ON relationships(from_entry_id);
CREATE INDEX idx_relationships_to ON relationships(to_entry_id);
CREATE INDEX idx_relationships_created_at ON relationships(created_at DESC, id DESC, from_entry_id, to_entry_id);
CREATE INDEX idx_relationships_blocked_by ON relationships(created_at DESC, id DESC, from_entry_id, to_entry_id) WHERE relationship_type = 'blocked_by';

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
- Existing database files are migrated in place on startup (migrations 001–028; migrations 007 and 020 only on team databases). No separate manual migration step.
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
attachListToolsInterceptor(requestHandlers, configManager, allToolNames);
attachCallToolInterceptor(requestHandlers, context, options, prompts, allTools, allToolNames, customToolHandlerConfig);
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

- `DOCKER_README.md` must not exceed 25,000 characters.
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
