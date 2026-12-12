# Code Mode

> [!TIP]
> **Value Proposition:** Code Mode collapses complex, multi-step agent interactions into a single, highly secure Javascript sandbox execution. This reduces token overhead by up to 90%, enabling AI agents to reason faster and orchestrate complex tasks without hitting context limits.

**Code Mode** (`mj_execute_code`) is a highly optimized approach that provides access to a comprehensive suite of tools through a single JavaScript sandbox, eliminating significant token overhead of multi-step tool calls. It dramatically reduces token usage (up to 90%) and is included by default in all presets.

Instead of spending thousands of tokens on back-and-forth tool calls, AI agents use a single execution to reason faster. Code executes in a **worker_threads sandbox** with multiple layers of security. All `mj.*` API calls execute against the journal within the sandbox, providing:

- **V8 code generation restrictions** — `eval()` and `Function()` construction from strings disabled at the V8 engine level via `codeGeneration: { strings: false, wasm: false }`
- **Frozen prototypes** — all built-in prototypes (Object, Function, Array, Error, etc.) frozen inside the vm context to prevent dynamic constructor chain escapes
- **Static code validation** — strict regex rules blocking `require()`, `process`, `eval()`, `Reflect.*`, `Symbol.*`, `new Proxy()`, and real host filesystem/network access (only a deterministic `path` shim and read-only virtual `fs` backed by `context.content` are exposed)
- **Proxy constructor nullified** — `Proxy: undefined` in the sandbox prevents meta-object protocol abuse
- **RPC allowlist & bounds** — host-side validation prevents workers from invoking unauthorized API methods while enforcing a 32 concurrent in-flight RPC call limit and 5MB / depth-64 serialized argument bounds (`serialized-byte-bounds.ts`)
- **Rate limiting** — 60 executions per minute per client
- **Hard timeouts** — configurable execution limit (default 30s)
- **Egress boundary enforcement** — result serialization aborted mid-flight when exceeding configurable limit (default 100KB)
- **Full API access** — multiple tool groups are available via `mj.*` (e.g., `mj.core.createEntry()`, `mj.search.searchEntries()`, `mj.github.getGithubIssues()`)

---

## When to Use

Prefer Code Mode when a task requires:

- **3+ sequential tool calls** — batch them into one execution
- **Conditional branching** — make decisions based on query results
- **Data transformation** — process and aggregate across multiple entries
- **Complex orchestrations** — loops, error handling, and multi-step workflows

---

## Basic Usage

Code Mode is included in all tool filtering presets by default. To use it, call `mj_execute_code` with your JavaScript code:

```javascript
// Example: Find recent entries and create a summary
const recent = await mj.core.getRecentEntries({ limit: 10 });

const summary = recent.entries.map((e) => ({
  id: e.id,
  type: e.entryType,
  tags: e.tags,
  snippet: e.content.substring(0, 100),
}));

return { count: summary.length, entries: summary };
```

> [!TIP]
> **GitHub Context & Session Scoping (Multi-Workspace):** If you are running with `PROJECT_REGISTRY`, you can bind a specific repo as the default context for all GitHub/Kanban calls in execution, eliminating the need to pass `repo` and `owner` to individual methods. Top-level `session_id` tags created entries and telemetry (inheriting into missing/blank `batchCreateEntries` / `teamBatchCreateEntries` items), and is excluded from automatic inner injection on `searchEntries`, `teamSearch`, `crossTeamSearch`, `checkEntryStaleness`, `recordAuditRun`, `getAuditTrust`, `listAuditRuns`, `updateEntry`, and `teamUpdateEntry` (and stripped from `batchUpdateEntries` / `teamBatchUpdateEntries` envelopes) unless explicitly passed on the inner call:
> ```javascript
> mj_execute_code({ code: "...", repo: "memory-journal-mcp" })
> ```

---

## Available API

Inside Code Mode, every tool is accessible through the `mj` API using the pattern `mj.{group}.{method}()`. Tools are also exposed as **bare globals** directly in the execution context (e.g., `createEntry()`) alongside legacy object aliases (`journal`, `db`, `memory`, `sqlite`, `postgres`, `mysql`).

### API Groups

| Group              | Methods                                                                                        | Example                                                     |
| ------------------ | ---------------------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| `mj.core`          | `createEntry`, `getEntryById`, `getRecentEntries`, `getEntryHistory`, `listTags`, `testSimple`, `testErrorHandling`, `triggerProgress`, `markAnchorsStale`, `readResource`*, `memoryReadResource`* (*anti-hallucination fallback interceptors*; `mj.loadBriefing` is available as a top-level shim) | `mj.core.createEntry({ content: "..." })`                   |
| `mj.search`        | `searchEntries`, `searchByDateRange`, `semanticSearch`, `getVectorIndexStats`, `listDeletedEntries`, `crossTeamSearch` | `mj.search.searchEntries({ query: "performance" })`         |
| `mj.analytics`     | `getStatistics`, `getCrossProjectInsights`                                                     | `mj.analytics.getStatistics()`                              |
| `mj.relationships` | `linkEntries`, `unlinkEntries`, `visualizeRelationships`                                       | `mj.relationships.linkEntries({ from_entry_id: 1, to_entry_id: 2, relationship_type: "implements" })` |
| `mj.io`            | `exportEntries`, `exportMarkdown`, `importMarkdown`, `importExternal`                                                    | `mj.io.exportEntries({ format: "json" })`               |
| `mj.export`        | Object group namespace alias for `mj.io.*` (`mj.export.exportEntries(...)`; calling `mj.export(...)` directly fails with `VALIDATION_ERROR`). Use `mj.exportEntries(...)` / `exportEntries(...)` as the callable top-level alias for `mj.io.exportEntries()` | `mj.export.exportEntries({ format: "json" })` |
| `mj.admin`         | `updateConfiguration`† (*requires `--codemode-internal-full-access`*), `updateEntry`, `deleteEntry`, `restoreEntry`, `rebuildVectorIndex`, `addToVectorIndex`, `mergeTags`, `batchCreateEntries`, `batchUpdateEntries`, `batchDeleteEntries`, `searchAuditLog`, `runAutoPrune`, `optimizeDatabase`, `registerProject`, `updateProject`, `deleteProject`, `getProject`, `listProjects` | `mj.admin.updateEntry({ entry_id: 1, content: "..." })`    |
| `mj.github`        | `getGithubIssues`, `getGithubPrs`, `getGithubIssue`, `getGithubPr`, `getGithubContext`, `getKanbanBoard`, `moveKanbanItem`, `addKanbanItem`, `deleteKanbanItem`, `createGithubProject`, `getGithubMilestones`, `getGithubMilestone`, `createGithubMilestone`, `updateGithubMilestone`, `deleteGithubMilestone`, `getRepoInsights`, `createGithubIssueWithEntry`, `closeGithubIssueWithEntry`, `getCopilotReviews` | `mj.github.getGithubIssues({ state: "open" })` |
| `mj.git`           | `getCommitHistory`, `searchCommits`, `getReleaseInfo`, `getUnreleasedCommits`, `analyzeCommitPatterns`, `checkEntryStaleness`, `recordAuditRun`, `getAuditTrust`, `listAuditRuns` | `mj.git.getAuditTrust({ workspace_id: "my-repo" })`        |
| `mj.backup`        | `backupJournal`, `listBackups`, `restoreBackup`, `cleanupBackups`                              | `mj.backup.listBackups()`                                   |
| `mj.team`          | `teamCreateEntry`, `teamGetRecent`, `teamSearch`, `teamGetEntryById`, `teamListTags`, `teamSearchByDateRange`, `teamUpdateEntry`, `teamDeleteEntry`, `teamRestoreEntry`, `teamListDeletedEntries`, `teamMergeTags`, `teamBatchCreateEntries`, `teamBatchUpdateEntries`, `teamBatchDeleteEntries`, `teamGetStatistics`, `teamLinkEntries`, `teamUnlinkEntries`, `teamVisualizeRelationships`, `teamExportEntries`, `teamExportMarkdown`, `teamImportMarkdown`, `teamImportExternal`, `teamBackup`, `teamListBackups`, `teamSemanticSearch`, `teamGetVectorIndexStats`, `teamRebuildVectorIndex`, `teamAddToVectorIndex`, `teamGetCrossProjectInsights`, `teamGetCollaborationMatrix`, `teamAddMember`, `teamRemoveMember`, `teamUpdateMemberRole`, `teamListMembers`, `teamGetMember`, `teamAddAuthorAlias`, `teamRemoveAuthorAlias`, `teamListAuthorAliases`, `teamResolveAuthor`, `teamConsolidateAuthors` | `mj.team.teamCreateEntry({ content: "Update" })`           |

**Virtual Helper Namespaces:** In addition to the primary tool groups above, the sandbox exposes four categories of helper namespaces: tool-routing namespaces (`mj.entries` → `mj.core.*`, `mj.search.*`, and `mj.admin.*` entry operations; `mj.projects` → `mj.admin.*_project` plus `.insights()` via `mj.analytics.getCrossProjectInsights`; `mj.tags` → `mj.core.listTags` and `mj.admin.mergeTags`), root self-aliases (`mj.journal` and `mj.memory` → `mj`), local schema/diagnostic shims (`mj.schema` for local table/schema help; `mj.system` for local `ping`/`version` diagnostics and `mj.analytics.getStatistics` stats; `mj.adapters` for a static registered adapter list), and the read-only `mj.context` payload accessor (exposing the `context` input passed to `mj_execute_code`, `session_id`, `workspace_id`, and `project_number`).

### Naming Convention

Tool names map to API methods by converting snake_case to camelCase and stripping the group prefix where applicable:

```
create_entry         →  mj.core.createEntry()
search_entries       →  mj.search.searchEntries()
get_github_issues    →  mj.github.getGithubIssues()
team_create_entry    →  mj.team.teamCreateEntry()
backup_journal       →  mj.backup.backupJournal()
```

### Method Aliases

Common operations have shorter aliases for convenience:

```javascript
// Core
mj.core.create("My note");    // mj.core.createEntry()
mj.core.get(1);               // mj.core.getEntryById()
mj.core.recent(5);            // mj.core.getRecentEntries()
mj.core.getRecent(5);         // mj.core.getRecentEntries()
mj.core.quick("Quick note");  // mj.core.createEntry() (aliases: quick, createEntryMinimal)
mj.core.tags();               // mj.core.listTags()

// Search
mj.search.find("query");      // mj.search.searchEntries()
mj.search.similar("query");   // mj.search.semanticSearch()
mj.search.byDate("2026-03-01", "2026-03-11"); // mj.search.searchByDateRange()

// Analytics
mj.analytics.stats();         // mj.analytics.getStatistics()
mj.analytics.insights();      // mj.analytics.getCrossProjectInsights()

// Relationships
mj.relationships.link(1, 2, "implements"); // mj.relationships.linkEntries()
mj.relationships.unlink(1, 2, "implements"); // mj.relationships.unlinkEntries() (Also: removeLink, deleteLink; top-level unlinkEntries/unlink_entries; blocked in readonly: true)
mj.relationships.graph(1);    // mj.relationships.visualizeRelationships() (auto-routes missing personal IDs to Team DB, forwarding relationship_type/include_content/format)

// Admin
mj.admin.update(1, { content: "new content" }); // mj.admin.updateEntry()
mj.admin.delete(1);           // mj.admin.deleteEntry()
mj.admin.restore(1);          // mj.admin.restoreEntry()
mj.admin.rebuild();           // mj.admin.rebuildVectorIndex()
mj.admin.addVector(1);        // mj.admin.addToVectorIndex()
mj.admin.mergeTags("old", "new"); // mj.admin.mergeTags()
mj.admin.batchCreate([{ content: "A" }]); // mj.admin.batchCreateEntries() (Also: bulkCreate, createEntries)
mj.admin.batchUpdate([{ entry_id: 1, content: "B" }]); // mj.admin.batchUpdateEntries() (Also: bulkUpdate, updateEntries)
mj.admin.batchDelete([1]);    // mj.admin.batchDeleteEntries() (Also: bulkDelete, deleteEntries)
mj.admin.config({ tool_filter: "full" }); // mj.admin.updateConfiguration() (requires --codemode-internal-full-access)
mj.admin.auditLog("delete_entry"); // mj.admin.searchAuditLog()
mj.admin.runAutoPrune({ dry_run: true }); // mj.admin.runAutoPrune() (Also: prune, autoPrune)
mj.admin.optimize({ target: "both", vacuum: "auto" }); // mj.admin.optimizeDatabase() (Also: vacuum)
mj.admin.registerProject({ name: "my-project", absolute_path: "/path/to/repo" }); // mj.admin.registerProject()
mj.admin.updateProject({ name: "my-project", project_number: 2 }); // mj.admin.updateProject()
mj.admin.deleteProject({ name: "my-project" }); // mj.admin.deleteProject()
mj.admin.getProject({ name: "my-project" }); // mj.admin.getProject()
mj.admin.listProjects(); // mj.admin.listProjects()

// GitHub
mj.github.issues();           // mj.github.getGithubIssues()
mj.github.prs();              // mj.github.getGithubPrs()
mj.github.kanban(1);          // mj.github.getKanbanBoard()
mj.github.createProject({ title: "Q3 Roadmap" }); // mj.github.createGithubProject() (Also: createKanbanBoard)
mj.github.milestones();       // mj.github.getGithubMilestones()
mj.github.repoInsights();     // mj.github.getRepoInsights()
mj.github.copilotReviews(1);  // mj.github.getCopilotReviews()

// Git
mj.git.history();             // mj.git.getCommitHistory() (Also: log, commits)
mj.git.search("fix");         // mj.git.searchCommits() (Also: find)
mj.git.release();             // mj.git.getReleaseInfo()
mj.git.unreleased();          // mj.git.getUnreleasedCommits()
mj.git.analyze(10);           // mj.git.analyzeCommitPatterns()
mj.git.staleness();           // mj.git.checkEntryStaleness() (Also: checkStaleness)
mj.git.auditTrust();          // mj.git.getAuditTrust() (Also: trust)
mj.git.auditRuns();           // mj.git.listAuditRuns()
mj.git.recordAudit({ ... });  // mj.git.recordAuditRun()

// Backup
mj.backup.save();             // mj.backup.backupJournal()
mj.backup.list();             // mj.backup.listBackups()
mj.backup.restore("backup.db", true); // mj.backup.restoreBackup()
mj.backup.cleanup(5);         // mj.backup.cleanupBackups()


// IO & Export
mj.io.dump("json");           // mj.io.exportEntries()
mj.io.md("/path/to/export");  // mj.io.exportMarkdown()
mj.io.importMd("/path/to/md");// mj.io.importMarkdown()
mj.io.importNotion({ source_dir: "/path", source_format: "notion", project_number: 1 });   // direct method alias for mj.io.importExternal()
mj.io.importObsidian({ source_dir: "/path", source_format: "obsidian", project_number: 1 }); // direct method alias for mj.io.importExternal()
mj.export.exportEntries("json"); // Group namespace alias for mj.io.exportEntries() (calling mj.export(...) directly fails with VALIDATION_ERROR)
mj.exportEntries("json");        // Callable top-level alias (or bare exportEntries("json")) for mj.io.exportEntries()

// Team
mj.team.create("Update");     // mj.team.teamCreateEntry()
mj.team.find("release");      // mj.team.teamSearch()
mj.team.get(1);               // mj.team.teamGetEntryById()
mj.team.tags();               // mj.team.teamListTags()
mj.team.byDate("2026-01-01", "2026-03-31"); // mj.team.teamSearchByDateRange()
mj.team.update(1, { content: "new content" }); // mj.team.teamUpdateEntry()
mj.team.delete(1);            // mj.team.teamDeleteEntry()
mj.team.restore(1);           // mj.team.teamRestoreEntry()
mj.team.mergeTags("old", "new"); // mj.team.teamMergeTags()
mj.team.batchCreate([{ content: "A" }]); // mj.team.teamBatchCreateEntries() (Also: bulkCreate, createEntries)
mj.team.batchUpdate([{ entry_id: 1, content: "B" }]); // mj.team.teamBatchUpdateEntries() (Also: bulkUpdate, updateEntries)
mj.team.batchDelete([1]);     // mj.team.teamBatchDeleteEntries() (Also: bulkDelete, deleteEntries)
mj.team.stats();              // mj.team.teamGetStatistics()
mj.team.link(1, 2, "references"); // mj.team.teamLinkEntries()
mj.team.unlink(1, 2, "references"); // mj.team.teamUnlinkEntries() (Also: unlinkEntries, removeLink, deleteLink; blocked in readonly: true)
mj.team.graph(1);             // mj.team.teamVisualizeRelationships()
mj.team.export("json");       // mj.team.teamExportEntries()
mj.team.backup();             // mj.team.teamBackup()
mj.team.listBackups();        // mj.team.teamListBackups()
mj.team.semanticSearch("query"); // mj.team.teamSemanticSearch()
mj.team.vectorStats();        // mj.team.teamGetVectorIndexStats()
mj.team.rebuildIndex();       // mj.team.teamRebuildVectorIndex()
mj.team.addToIndex(1);        // mj.team.teamAddToVectorIndex()
mj.team.insights();           // mj.team.teamGetCrossProjectInsights()
mj.team.collaborationMatrix(); // mj.team.teamGetCollaborationMatrix()
mj.team.addMember("alice", "member"); // mj.team.teamAddMember()
mj.team.removeMember("alice");  // mj.team.teamRemoveMember()
mj.team.updateMemberRole("alice", "admin"); // mj.team.teamUpdateMemberRole()
mj.team.listMembers();          // mj.team.teamListMembers()
mj.team.getMember("alice");     // mj.team.teamGetMember()
await mj.team.addAlias({ alias: "alice.smith@example.com", canonical_author: "alice" }); // mj.team.teamAddAuthorAlias()
await mj.team.removeAlias("alice.smith@example.com"); // mj.team.teamRemoveAuthorAlias()
const aliases = await mj.team.listAliases(); // mj.team.teamListAuthorAliases()
const resolved = await mj.team.resolveAuthor("alice.smith@example.com"); // mj.team.teamResolveAuthor()
await mj.team.consolidateAuthors({ canonical_author: "alice" }); // mj.team.teamConsolidateAuthors()
```

### Bare Globals & Legacy Aliases

For maximum brevity, tools can be called directly as bare globals without any prefix:

```javascript
// Bare global calls (no prefix required)
createEntry("My note");
const entries = await find("query");
const stats = await getStatistics();

// Legacy aliases are also supported and map exactly to `mj`
journal.core.createEntry("My note");
db.search.searchEntries("query");
memory.analytics.getStatistics();
```

### Positional Arguments

Methods support positional arguments for the most common parameter:

```javascript
// These are equivalent:
mj.core.createEntry({ content: "My note" });
mj.core.createEntry("My note");

// Multi-positional:
mj.search.searchByDateRange("2026-03-01", "2026-03-11");
// → { start_date: "2026-03-01", end_date: "2026-03-11" }

mj.relationships.linkEntries(1, 2, "implements");
// → { from_entry_id: 1, to_entry_id: 2, relationship_type: "implements" }

mj.relationships.unlinkEntries(1, 2, "implements"); // or unlinkEntries(1, 2) to remove all directed edges 1 -> 2
// → { from_entry_id: 1, to_entry_id: 2, relationship_type: "implements" }
```

### Parameter Aliases

To gracefully handle common parameter hallucinations without failing the execution, Code Mode includes built-in fallbacks for standard parameter names. If an agent supplies the alias instead of the canonical name, the system auto-corrects it behind the scenes:

- `query` ← `search`, `q`
- `output_dir` ← `path`, `file`, `filepath`, `dir`, `folder`, `target`, `source` (plus `target_dir` on `exportMarkdown`)
- `source_dir` ← `path`, `file`, `filepath`, `dir`, `folder`, `target` (plus `source` and `target_dir` on `importMarkdown`, `target_dir` on `importExternal`, and `filename` when `project_number`, `tags`, or `dry_run` is also present; on `importExternal`, `source`/`format` map to `source_format`)
- `keep_count` ← `keep`
- `target_user` ← `user`, `assignee`
- `workspace_id` ← `workspace`, `workspaceId`, `repo_name` (plus `repo` / `repository` on entry/search schemas; `team`, `shareWithTeam`, and `share_team` map to `share_with_team` across both Code Mode and direct MCP entry creation, `repo_name` maps to `repo` on Git/GitHub tools, and `project` maps to `project_number` when numeric or resolves registered project names to `workspace_id` and `project_number`)
- `include_relationships` ← `include_relations`, `includeRelations`, `includeRelationships`

### Discovery & Introspection

Use `mj.help()` (or alias `mj.describe()`) to list all available groups and methods (`.describe()` is an alias for `.help()` at root `mj.describe()`, group `mj.<group>.describe()`, and method `mj.<group>.<method>.describe()` levels):

```javascript
const api = await mj.help(); // Returns { groups: string[], totalMethods: number, usage: string }
const coreApi = await mj.core.help(); // Returns: { group: string, methods: string[] } (note: `examples` is only on host-side `JournalApi` instances)
```

**Runtime `.schema()` Introspection:**
Tools expose their expected parameters as TypeScript string definitions at runtime. You can dynamically inspect what arguments a method expects without relying on static documentation:

```javascript
const schema = await mj.core.createEntry.schema();
// Returns something like: "{ entry_type?: string, content?: string, tags?: string[], workspace_id: string, ... }"
const entrySchema = await mj.schema.help();
// Static summary (`entrySchema`, `tables`, `methods`). Does not walk `CreateEntrySchemaMcp`.
// Use `mj.core.createEntry.schema()` for that method's parameter string.
```

### Runtime Type Signature Generation

To help agents inspect tool signatures at runtime without preloading all schemas upfront, `src/codemode/type-generator.ts` (`getZodTypeString`) converts Zod input schemas for tools enabled by `--tool-filter` into compact TypeScript parameter signature strings returned by `await mj.<group>.<method>.schema()`. This exposes exact per-method parameter types on demand rather than generating or injecting standalone `.d.ts` files into an IDE.

### Context Parameter for Large Strings

When passing very large strings (e.g., massive log dumps or source files) or structured payloads, use the `context` parameter in `mj_execute_code` instead of injecting them directly into your JavaScript string literal. This avoids template escaping bugs, syntax errors, and V8 string length limits. `mj_execute_code` (`ExecuteCodeSchemaMcp`) also supports `query`, `payload`, and `entry` optional synthesis/query parameters, alongside `project_number`, `workspace_id`, `repo` (alias: `repo_name`), `session_id`, `readonly`, `dry_run`, `auto_version`, `use_test_db`, `timeout` (alias: `timeout_ms`), and `max_result_size` (aliases: `maxResultSize`, `max_result_size_kb`, `max_result_size_bytes`; up to 50MB per call). `context` accepts a string, object, array, or auto-parsed JSON string (prefer `JSON.stringify(...)` for nested arrays of objects to avoid MCP client null coercion).

```javascript
// Access the provided context string via the `context` global variable
const result = await mj.core.createEntry({ content: context });
return result;
```

### Execution Enhancements

Code Mode provides several built-in quality-of-life enhancements for agents:

- **Async Utilities:** Built-in `sleep(ms)` and `setTimeout` allow agents to implement polling or delay logic directly inside the sandbox.
- **Auto-Serialization:** The `auto_context` parameter now accepts plain objects and automatically serializes them to JSON strings, preventing errors when agents pass objects directly to creation tools.
- **Pagination Convenience:** When returning paginated list results that contain a `next_cursor`, the execution pipeline automatically injects a `hasMore` boolean into the result object, making it trivial for agents to determine if they should fetch another page.
- **Scoped `session_id` Non-Injection on Search, Staleness, Audit-Trust & Updates:** Passing top-level `session_id` to `mj_execute_code` tags newly created entries and telemetry (and inherits into `batchCreateEntries` / `teamBatchCreateEntries` items with missing/blank `session_id`), but is intentionally **not** auto-injected into `mj.search.searchEntries`, `mj.team.teamSearch`, `mj.search.crossTeamSearch`, `mj.git.checkEntryStaleness`, `mj.git.recordAuditRun`, `mj.git.getAuditTrust`, `mj.git.listAuditRuns`, `mj.admin.updateEntry`, or `mj.team.teamUpdateEntry` — and is stripped from `batchUpdateEntries` / `teamBatchUpdateEntries` envelopes — so historical search recall, staleness/audit queries, and entry ownership are never silently overwritten (pass `session_id` explicitly in inner arguments when you want to filter or reassign a specific session).
- **Optimistic Concurrency:** With `auto_version: true` (default), the sandbox automatically resolves optional `expected_version` for single-entry update and delete tools (`update_entry`, `delete_entry`, `team_update_entry`, `team_delete_entry`), whereas batch updates (`batch_update_entries`, `team_batch_update_entries`) do not receive per-item auto-version injection. This prevents agents from accidentally failing single-entry updates or deletes due to strict version requirements while keeping the database safe from silent overwrites.
- **URI-Aware Resource Guidance:** Inside the Worker Sandbox, top-level `mj.readResource(...)` and `mj.core.readResource(...)` / `mj.core.memoryReadResource(...)` do not return live resource data or invoke `read_resource`; they resolve to `{ success: false, code: 'VALIDATION_ERROR', ... }` (citing `memory://briefing` only as an unsupported example in the base message) with URI-aware `Try:` suggestions for `memory://recent`, `memory://statistics`, `memory://tags`, `memory://significant`, `memory://insights`, `memory://agent-context`, and `memory://agent-id`.
- **Autonomous Healing:** API schemas, normalizers, static validators, and sandbox proxies emit `🛠️ AUTONOMOUS HEALING:` hints for missing context, schema violations, unawaited Promises, and invalid array operations on wrapped results, while failed API responses are formatted by the result proxy with `[CODE]` error prefixes and actionable recovery suggestions.

---

## Security Constraints

Code Mode enforces strict security:

### Blocked Operations

Code Mode enforces **pre-validation rate limiting, 50KB byte caps, a single-pass lexical comment/string scanner** (which strips comments and non-sensitive string literals while preserving `${...}` template expressions and sensitive keys), and **comprehensive static validation rules** before execution:

| Pattern | Purpose |
| --- | --- |
| `require()` | No module imports |
| `import()` / `import ... from` / `import { ... }` / `import *` | No dynamic or static ES module imports |
| `process.*` | No process access |
| `global.*` | No global scope access |
| `globalThis.*` | No globalThis scope access |
| `eval()` | No dynamic code execution |
| `Function()` | No Function constructor |
| `__proto__` | No prototype pollution |
| `constructor.constructor` | No constructor chaining |
| `['constructor']` | No bracket-notation constructor access |
| `Reflect` | No Reflect API access or destructuring (`Reflect.*` or bare `Reflect`) |
| `Object.getPrototypeOf` / `setPrototypeOf` / `defineProperty` / `defineProperties` | No prototype or property descriptor manipulation |
| `getPrototypeOf` / `setPrototypeOf` / `defineProperty` / `defineProperties` / `__defineGetter__` / `__defineSetter__` / `__lookupGetter__` / `__lookupSetter__` | No bare or destructured prototype/descriptor helpers |
| `Symbol.*` | No Symbol access (hasInstance, toPrimitive, etc.) |
| `new Proxy()` | No Proxy construction |
| `with (...)` | No sloppy-mode scope injection |
| `child_process` | No child processes |
| `fs.*` | No real host filesystem (a deterministic `path` shim and read-only virtual `fs` backed by `context.content` are exposed with writes throwing `VALIDATION_ERROR`; indirect I/O via `mj.io.*` is controlled by `ALLOWED_IO_ROOTS`) |
| `net.*` | No networking |
| `http.*` | No HTTP |
| `https.*` | No HTTPS |

> [!NOTE]
> These static rules are **defense-in-depth** — the V8 engine-level `codeGeneration` restrictions and frozen prototypes provide the primary containment. The regex rules catch patterns before code enters the sandbox.

### Rate Limiting

- **60 executions/minute** per client & **32 concurrent in-flight RPC calls** (chunk `Promise.all` batches to `<= 16` concurrent calls) / **5MB (depth-64) serialized RPC argument cap** (`serialized-byte-bounds.ts`)
- Code validation enforced before execution
- Result size limit (default: 100 KB / 102400 bytes) — configurable via `CODE_MODE_MAX_RESULT_SIZE` env var or `--codemode-max-result-size` (bytes) CLI flag. If your Code Mode scripts return large datasets, increase this limit.

---

## Technical Architecture

Code Mode uses a **pre-warmed `worker_threads` sandbox pool** (`WorkerSandboxPool`) with per-execution `MessageChannel` RPC-bridge isolation:

```
Main Thread (WorkerSandboxPool)      Persistent Worker (node:vm context)
───────────────────────────────      ───────────────────────────────────
mj_execute_code handler              new Worker(getWorkerScriptPath(),
  │                                    { workerData: {}, env: {}, resourceLimits })
  ├─ Security validation               │ (15s lifecycle sweep: age/idle/rewarm)
  ├─ Build API bindings & schemaList   │
  ├─ Create MessageChannel()           │
  ├─ postMessage(EXECUTE, [workerPort])├─ Receive EXECUTE + rpcPort
  │                                    ├─ Build frozen mj.* proxy from methodList
  │                                    ├─ vm.createContext (frozen prototypes,
  │                                    │    Proxy: undefined, codeGen disabled)
  ├─ hostPort.on('message')  ◄──RPC──  ├─ Execute: (async () => { code })()
  │    └─ validate against allowlist   │    └─ rpcPort.postMessage(RpcRequest)
  │    └─ dispatch tool handler        │    └─ await RpcResponse
  │    └─ hostPort.postMessage(result) │
  │                                    ├─ Egress check + compactOversizedResult()
  │                                    ├─ rpcPort.close() (worker stays in pool)
  └─ worker.on('message') ◄──RESULT──  └─ parentPort.postMessage({ type: 'RESULT' })
```

### Key Implementation Details

- **Pre-warmed worker pool (`WorkerSandboxPool`)**: Maintains persistent worker threads (`new Worker(getWorkerScriptPath(), { workerData: {}, env: {}, resourceLimits })`) with 15s lifecycle sweeps for age-based recycling (`maxWorkerAgeMs`), idle eviction (`idleTimeoutMs`), and automatic pool re-warming to `minInstances`
- **Per-execution `MessageChannel`**: Each `WorkerSandbox.execute()` call creates a fresh `new MessageChannel()` (`{ port1: hostPort, port2: workerPort }`) and sends `{ type: 'EXECUTE', id, code, methodList, schemaList, timeoutMs, maxResultSize, rpcPort: workerPort, contextObj, readonlyMode }` with `[workerPort]` in the transfer list
- **Two message channels & pool reuse**: `hostPort.on('message')` handles RPC requests for the active execution with `Object.hasOwn()` prototype-safe allowlist checks, request-shape validation, and a 32-call concurrency / 5MB (depth-64) serialized-argument cap (`serialized-byte-bounds.ts`); upon completion, the worker closes `rpcPort` and sends `{ type: 'RESULT', id, result }` via `parentPort.postMessage(...)` while staying alive in the pool for subsequent calls
- **Sandbox context & cross-realm constructor lockdown**: `vm.createContext` inside the worker runs with `codeGeneration: { strings: false, wasm: false }` to disable `eval()`/`Function()` at the V8 engine level, `Proxy: undefined` to prevent meta-object protocol abuse, `Object.freeze()` on all built-in prototypes and `mj.*` API namespaces, and neutered `.constructor` descriptors across `Function`, `AsyncFunction`, `GeneratorFunction`, and `AsyncGeneratorFunction` prototypes in both the inner `vm` realm and outer worker realm (plus an inert, frozen `process.exit` stub that can never terminate the worker or host server)
- **Resource limits**: `maxOldGenerationSizeMb` (128MB default), `maxYoungGenerationSizeMb` (`max(8, memoryLimitMb/8)`), and hard timeout enforcement that terminates hung workers and triggers pool replenishment
- **Egress boundary & auto-compaction**: Streaming `JSON.stringify` replacer aborts serialization mid-flight when byte count exceeds `CODE_MODE_MAX_RESULT_SIZE` (default 100KB) and runs `compactOversizedResult()` to automatically compact large object/array collections instead of failing outright

> [!WARNING]
> Do NOT use `microtaskMode: 'afterEvaluate'` on `vm.createContext` — it prevents async function Promises from resolving, causing the worker to hang indefinitely.

---

## Massive Token Savings

Code Mode replaces multiple sequential tool calls with a single execution:

| Approach         | Tool Calls  | Typical Tokens |
| ---------------- | ----------- | -------------- |
| Individual tools | 5-10+ calls | ~5,000-15,000  |
| Code Mode        | 1 call      | ~500-1,500     |

> [!TIP]
> **Maximize Token Savings:** Instruct your AI agent to prefer Code Mode over individual tool calls:
>
> _"When using memory-journal-mcp, prefer `mj_execute_code` (Code Mode) for multi-step journal operations to minimize token usage."_
>
> For maximum savings, use `--tool-filter codemode` to run with Code Mode as your only tool. See the section below for configuration.

### Client Instruction Delivery

> [!NOTE]
> **Antigravity Users:** Server instructions are automatically sent to MCP clients during initialization. If your MCP client does not surface server instructions automatically (such as Antigravity), agents can read the `memory://instructions` or `memory://help` resources at runtime, or you can manually provide the contents of [`server-instructions.ts`](https://github.com/neverinfamous/memory-journal-mcp/blob/main/src/constants/server-instructions.ts) in your prompt or user rules.

---

## Included by Default

Code Mode (`codemode` group) is **automatically included in all tool filtering presets**. You never need to add it manually — it's available in `starter`, `essential`, `full`, `readonly`, and every other shortcut.

### Internal Full Access

When running via CLI `serve`, the `--codemode-internal-full-access` flag defaults to `false` (meaning Code Mode respects your `--tool-filter` setting — e.g., with `--tool-filter starter`, only `core`, `search`, and `codemode` tools are callable unless internal full access is enabled; `update_configuration` / `mj.admin.config` is also blocked inside Code Mode unless `--codemode-internal-full-access` is enabled — otherwise invoke the top-level `update_configuration` MCP tool directly). The resolved value is `false` unless `--codemode-internal-full-access`, `CODEMODE_INTERNAL_FULL_ACCESS`, or `codemodeInternalFullAccess` is true.

Set `CODEMODE_INTERNAL_FULL_ACCESS=true` (CLI: `--codemode-internal-full-access`, or `"codemodeInternalFullAccess": true` in `memory-journal.config.json`) to allow the sandbox to call all tool groups via `mj.*` regardless of the active `--tool-filter` (`MEMORY_JOURNAL_MCP_TOOL_FILTER` / `"toolFilter"`). This is ideal when exposing only `mj_execute_code` (`--tool-filter codemode`) for maximum token savings while retaining full `mj.*` API access:

```json
{
  "mcpServers": {
    "memory-journal-mcp": {
      "command": "memory-journal-mcp",
      "args": ["--tool-filter", "codemode"],
      "env": {
        "CODEMODE_INTERNAL_FULL_ACCESS": "true"
      }
    }
  }
}
```

> [!NOTE]
> This does **not** weaken the sandbox security model — all static validation, frozen prototypes, rate limiting, and egress controls remain active. It only controls which tool groups the RPC bridge will dispatch to.

---

## ⚡ Code Mode Only (Maximum Token Savings)

Run with **only Code Mode enabled** — a single tool (plus `update_configuration`) that provides access to the entire suite of tools through the `mj.*` API:

```json
{
  "mcpServers": {
    "memory-journal-mcp": {
      "command": "memory-journal-mcp",
      "args": ["--tool-filter", "codemode", "--codemode-internal-full-access"]
    }
  }
}
```

This exposes just `mj_execute_code` (alongside `update_configuration` for runtime adjustments). The agent writes JavaScript against the typed `mj.*` SDK — composing operations across multiple tool groups and returning exactly the data it needs — in one execution. This mirrors the [Code Mode pattern](https://blog.cloudflare.com/code-mode-mcp/) pioneered by Cloudflare for their entire API: fixed token cost regardless of how many capabilities exist.

---

## Using Individual Tool Calls Alongside Code Mode

`mj_execute_code` (alongside `update_configuration`) is in `ALWAYS_ENABLED_TOOLS` and cannot be removed via `--tool-filter` (even with `-codemode`). To expose individual tool groups alongside Code Mode, choose a preset such as `starter`, `essential`, or `full`:

```json
{
  "args": ["--tool-filter", "starter"]
}
```

---

## Example: Multi-Step Analysis

```javascript
// Analyze journal activity and create a summary entry
const stats = await mj.analytics.getStatistics({ group_by: "week" });
const recent = await mj.core.getRecentEntries({ limit: 20 });

const typeBreakdown = {};
for (const entry of recent.entries) {
  typeBreakdown[entry.entryType] = (typeBreakdown[entry.entryType] || 0) + 1;
}

const topTags = recent.entries
  .flatMap((e) => e.tags || [])
  .reduce((acc, tag) => {
    acc[tag] = (acc[tag] || 0) + 1;
    return acc;
  }, {});

return {
  totalEntries: stats.totalEntries,
  recentActivity: typeBreakdown,
  topTags: Object.entries(topTags)
    .sort(([, a], [, b]) => b - a)
    .slice(0, 5),
};
```

---

## Example: GitHub Integration

```javascript
// Get open issues and check for linked journal entries
const issues = await mj.github.getGithubIssues({ state: "open" });
const results = [];

for (const issue of issues.issues.slice(0, 5)) {
  const entries = await mj.search.searchEntries({
    query: `issue #${issue.number}`,
    limit: 3,
  });
  results.push({
    issue: `#${issue.number}: ${issue.title}`,
    linkedEntries: entries.entries.length,
  });
}

return {
  openIssues: issues.issues.length,
  coverage: results,
};
```

---

## See Also

- **[Tool-Filtering](Tool-Filtering)** — Presets and custom tool filtering
- **[Tools](Tools)** — Complete tool reference
- **[Quick-Start](Quick-Start)** — Installation and first steps
