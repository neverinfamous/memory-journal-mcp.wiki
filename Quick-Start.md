# Quick Start Guide

> [!TIP]
> **Value Proposition:** Memory Journal MCP is your AI's persistent memory. It creates a highly structured, machine-actionable chain of context across every session and branch. Stop repeating yourself and give your AI the exact context it needs—automatically and seamlessly.

Get up and running in about 5 minutes.

**✨ Dynamic Context Management**: Server instructions tell the agent when to search and when to write. If the client does not inject them, start with `/load-briefing`.

## 5-Minute Tutorial

### Step 1: Install Your Persistent Memory Engine (Choose One)

**npm (30 seconds):**

```bash
npm install -g memory-journal-mcp
```

**npx (zero install):**

```bash
# Add to MCP config and run directly
npx -y memory-journal-mcp
```

**Docker (1 minute):**

```bash
docker pull writenotenow/memory-journal-mcp:latest
mkdir data
```

### Step 2: Connect Your MCP Client (30 seconds)

Add to `~/.cursor/mcp.json`:

**npm:**

```json
{
  "mcpServers": {
    "memory-journal-mcp": {
      "command": "memory-journal-mcp"
    }
  }
}
```

**Docker:**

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

### Step 3: Activate the Server (10 seconds)

The server will show green/connected, instantly unlocking:

- An expansive, multi-dimensional suite of tools
- A diverse set of prompts
- Numerous resources (including dynamic session briefings, health, team resources, GitHub Actions, Milestones, Insights, Kanban, help, latency percentiles, staleness tracking, agent context, and metrics)

### Step 4: Initialize Instant Session Context

For AI clients that don't auto-inject server instructions (or where injection is truncated), you can use the `load-briefing` prompt to initialize the session:

```
/load-briefing
```

*(Under the hood, when called without arguments and a project registry is configured, this prompt displays an interactive `Available Projects` table and asks which project(s) to load—where the user can append `--show` to their reply to print the loaded briefing table in chat instead of silent ingestion—or accepts an optional `projects` argument such as `"my-app,1"` to read `memory://briefing/{name}` directly, falling back to `memory://briefing` when no project registry is configured.)*

This provides:

- Latest 3 non-commit journal entries and recent session summary with graph link degrees
- Audit-driven **`Assurance`** trust rollup (`0.25` unaudited baseline up to `1.00`, Big Four + `audit_profile` coverage, open Critical blockers, and drifted-file counts; see [Audit-Driven Trust](Audit-Driven-Trust))
- GitHub branch, CI, milestones, and tracking status (when configured and enabled)
- Actionable config alerts (such as `mode: readonly`, missing optional config, or `IO: N roots`, omitted when clean)
- Relationship graph pivots (active threads, 14-day linkage rate, and conditional `Blocked:` / `Decision conflicts:` / `Stale anchors:` / `Dirty touches:` alerts)
- Recent git commits with `History-Impact` velocity and commit→entry cross-links
- Full behavioral guidance lives in `memory://instructions` and server/DB health lives in `memory://health`
- Highly customizable via CLI flags, env vars, and `memory-journal.config.json` (e.g., `--briefing-entries`, `--briefing-commits`, `--briefing-prs`, `--no-briefing-graph`, `--no-briefing-insights`)

**Token-efficient**: ~1k–1.4k tokens at typical settings vs ~7K for full instructions.

> [!TIP]
> **Mid-thread Context**: If you lose track of your workspace or project number during a long session, read `memory://agent-context/{+repo}` instead of the briefing. This provides a hyper-efficient way to reorient yourself without consuming unnecessary tokens.

### Step 5: Capture Your First Milestone Entry (1 minute)

```javascript
create_entry({
  content:
    "Set up Memory Journal for project context management. Now AI can access complete project history across all threads.",
  entry_type: "technical_achievement",
  significance_type: "milestone",
  tags: ["setup", "context-management", "ai-assistant"],
  workspace_id: "my-app",
  project_number: 1,
  is_personal: false,
});
```

**Output:**

```json
{
  "success": true,
  "id": 1,
  "entry": {
    "id": 1,
    "entryType": "technical_achievement",
    "significanceType": "milestone",
    "isPersonal": false,
    "projectNumber": 1,
    "tags": ["setup", "context-management", "ai-assistant"]
  }
}
```

### Step 6: Query Your Knowledge Graph Instantly (30 seconds)

```javascript
search_entries({
  query: "journal setup",
  limit: 5,
});
```

**Output:**

```json
{
  "success": true,
  "searchMode": "fts (auto)",
  "degraded": false,
  "entries": [
    {
      "id": 1,
      "entryType": "technical_achievement",
      "significanceType": "milestone",
      "isPersonal": false,
      "projectNumber": 1,
      "impactScore": 0.0,
      "tags": ["setup", "context-management", "ai-assistant"],
      "content": "Set up Memory Journal for project context management. Now AI can access complete project history across all threads."
    }
  ],
  "count": 1
}
```

---

## Common First Tasks

### Log a Technical Decision (Critical for AI Context)

```javascript
create_entry({
  content:
    "Decided to use Redis for session caching instead of in-memory store. Rationale: Better scalability for multi-instance deployment. Considered memcached but Redis provides persistence we need for disaster recovery.",
  entry_type: "project_decision",
  tags: ["architecture", "caching", "decision"],
  significance_type: "decision",
  workspace_id: "my-app",
  project_number: 1,
});
```

### Build Knowledge Graphs (Connect Related Work)

```javascript
// Document the implementation and link it to the original decision in one go
create_entry({
  content:
    "Implemented Redis session caching with 1-hour TTL and automatic refresh on activity.",
  entry_type: "technical_achievement",
  tags: ["caching", "redis", "implementation"],
  workspace_id: "my-app",
  project_number: 1,
  impact_score: 0.8,
  validation_status: "passed",
  relationships: [
    { targetId: 2, relationType: "implements" } // snake_case target_id / relation_type is also auto-healed
  ]
});
// Now AI can trace: Decision → Implementation → Results
```

### Visualize Your Work

```javascript
// Generate a relationship graph
visualize_relationships({
  entry_id: 2,
  depth: 2,
});
```

**Output:** Mermaid diagram showing connected entries!

### Backup Your Journal

```javascript
// Create a named backup
backup_journal({ name: "before_migration" });
// → { success: true, message: "Backup created successfully", filename: "before_migration.db", path: "before_migration.db", sizeBytes: 524288 }

// List available backups
list_backups();
// → { backups: [...], total: 3 }
```

### Prepare Your Daily Standup

Use the prompt palette (type `/` in Cursor):

```
/prepare-standup
```

**Output:**

```
📋 Daily Standup - October 4, 2025

What I Did Yesterday:
- Fixed memory leak in caching layer
- Added connection pool monitoring

Blockers/Issues:
(None identified)

What's Next:
- Continue monitoring system performance
```

### Check Server Health

Read the health resource:

```
memory://health
```

Returns database stats, backup info, vector index status, and tool filter configuration.

### Get Recent Entries

```javascript
get_recent_entries({ // Filter for project-level entries (create_entry defaults is_personal: true)
  limit: 5,
  is_personal: false,
});
```

---

## Essential Commands

### Creating Entries

```javascript
// Minimal entry (defaults is_personal: true)
create_entry({
  content: "Quick note about the API refactor",
  workspace_id: "my-app",
  project_number: 1,
});

// Full entry with all options
create_entry({
  content: "Detailed technical description...",
  entry_type: "project_decision",
  is_personal: false,
  tags: ["api", "refactor", "breaking-change"],
  workspace_id: "my-app",
  project_number: 1,
  significance_type: "milestone",
  auto_context: JSON.stringify({ branch: "main", commits: ["abc1234"] }), // Captures Git info
  impact_score: 0.9,
  trust_score: 1.0,
  validation_status: "passed",
  relationships: []
});
```

### Searching

```javascript
// Full-text search
search_entries({ query: "API refactor", limit: 10 });

// Semantic search (included by default)
semantic_search({ query: "performance optimization challenges" });

// Date range
search_by_date_range({
  start_date: "2025-10-01",
  end_date: "2025-10-31",
  tags: ["bug-fix"],
});
```

### Managing Entries

```javascript
// Batch create multiple entries
batch_create_entries({
  workspace_id: "my-app",
  entries: [
    { content: "First batched entry", entry_type: "other", workspace_id: "my-app", project_number: 1 },
    { content: "Second batched entry", entry_type: "other", workspace_id: "my-app", project_number: 1 }
  ]
});

// Update an entry
update_entry({
  entry_id: 1,
  content: "Updated content...",
  tags: ["new-tag"], workspace_id: "my-app", project_number: 1,
});

// Batch update multiple entries
batch_update_entries({ workspace_id: "my-app", project_number: 1,
  updates: [
    { entry_id: 1, tags: ["updated"] },
    { entry_id: 2, tags: ["updated"] }
  ]
});

// Soft delete (recoverable)
delete_entry({
  entry_id: 1,
  permanent: false, workspace_id: "my-app", project_number: 1,
});

// Batch soft delete
batch_delete_entries({
  entry_ids: [1, 2],
  permanent: false, workspace_id: "my-app", project_number: 1
});

// Get specific entry with relationships
get_entry_by_id({
  entry_id: 1,
  include_relationships: true,
});
```

### Code Mode

> [!TIP]
> **Value Proposition:** Code Mode runs JavaScript against the journal API in a sandbox. Aliases and structured errors give the agent a way to recover from a bad call.

Code Mode executes arbitrary JavaScript across all tools. It can be secured and tuned using `--codemode-internal-full-access` and `--codemode-max-result-size`. 

The Code Mode sandbox normalizes common parameter aliases (`camelCase` to `snake_case`, positional query strings, and `source`/`script` to `code`) and returns structured `{ success: false, error, code, category, suggestion, recoverable }` error payloads so AI agents can self-heal without crashing the execution flow.

```javascript
// Note: 'source' is now an alias for the 'code' parameter.
// Codemode also includes robust alias fallbacks for new batch tools and parameters to handle common naming hallucinations.
mj_execute_code({
  code: "const res = await mj.search.searchEntries({ query: 'test' }); return res;"
});
```

### Analytics

```javascript
// Get statistics
get_statistics({
  group_by: "week",
});

// List all tags
list_tags();

// Export to Markdown
export_entries({
  format: "markdown",
  start_date: "2025-10-01",
  tags: ["milestone"],
});
```

### Git Mining

```javascript
// Use the comprehensive suite of Git mining tools to extract knowledge from repository history
search_commits({
  query: "architecture",
  maxCount: 10, // (limit is also auto-healed to maxCount)
});
```

---

## Using Workflow Prompts

Access prompts through your MCP client's prompt palette (type `/` in Cursor):

### Period Analysis (Standup, Retro, Weekly Digest)

```
/prepare-standup
```

```
/prepare-retro
```

```
/weekly-digest
```

### Goal Tracking

```
/goal-tracker
```

### Find Related Entries

Use `semantic_search` (passing `entry_id` to find similar entries without re-embedding), `visualize_relationships`, or Code Mode (`mj.search.semanticSearch` / `mj.relationships.visualizeRelationships`) to explore connected entries.

---

## Tips for Success

### Entry Types for AI Context Management

- **`project_decision`** - Technical decisions, architecture choices (MOST IMPORTANT for AI context)
- **`technical_achievement`** - Implementations, breakthroughs
- **`feature_implementation`** - Feature builds, rollouts, improvements
- **`bug_fix`** - Bug resolutions with root cause analysis
- **`research`** - Research, exploration, investigation
- **`learning`** - Learning insights, patterns, documentation
- **`planning`** - Planning sessions, roadmaps, specs
- **`retrospective`** - Sprint and project retrospectives
- **`personal_reflection`** - Personal thoughts and notes (optional)
- *(See **[Schema Reference](Schema#memory_journal)** for the complete list of all supported `entry_type` values, including `maintenance`, `technical_note`, `development_note`, `enhancement`, `code_review`, `meeting_notes`, `standup`, `milestone`, and adversarial planning types.)*

### Tagging Strategy

**Be consistent:**

- Use lowercase
- Use hyphens for multi-word tags
- Create a core set of tags you use regularly

**Good tags:**

- `performance`, `bug-fix`, `api-design`
- `learning`, `documentation`, `testing`
- Project-specific: `memory-journal`, `postgres-mcp`

### Relationship Types

- **`references`** - General connection between entries (inline alias: `relates_to`)
- **`implements`** - Implementation of a spec/plan
- **`clarifies`** - Explanation or elaboration
- **`evolves_from`** - Iteration or improvement (inline alias: `builds_on`)
- **`response_to`** - Reply or follow-up
- **`blocked_by`** - Entry was blocked by another (causal; inline alias: `depends_on`)
- **`resolved`** - Entry resolved/fixed another (causal; inline alias: `resolves`)
- **`caused`** - Entry caused/led to another (causal)

*(Note: Inline `relationships` payloads on `create_entry` automatically normalize all 9 aliases: `resolves` → `resolved`, `relates_to`/`related_to`/`duplicates` → `references`, `depends_on` → `blocked_by`, and `builds_on`/`continues`/`evolves`/`supersedes` → `evolves_from`.)*

### Auto-Context Capture (Critical for AI Context)

Pass `auto_context: JSON.stringify({ branch: "main", commits: ["abc1234"] })` (or a plain object in Code Mode) to explicitly attach Git/GitHub state with an entry:

- **Repository context** - Repo name, path, working directory
- **Branch information** - Current branch (e.g., `feature/redis-caching`)
- **Commit details** - Relevant commit hashes and messages
- **Automatic file anchors (`entry_anchors`)** - Automatically extracts modified file paths from `auto_context.commits` (up to 10 commits and 25 files per entry) to build file-level knowledge anchors
- **GitHub integration** - Linked issues and PR context

**Why this matters:** AI can understand WHEN and WHERE work happened, making context reconstruction much more accurate across fragmented threads.

---

## Next Steps

**Learn More:**

- **[Tools Reference](Tools)** - Complete guide to all tools
- **[Tool Filtering](Tool-Filtering)** - Reduce token usage
- **[Agent Rules](Agent-Rules)** - Copy-pasteable `AGENTS.md` / `GEMINI.md` / `CLAUDE.md` starter ruleset
- **[Prompts Guide](Prompts)** - All workflow prompts
- **[Visualization](Visualization)** - Relationship graphs
- **[Examples](Examples)** - Real-world usage patterns

**Advanced Features:**

- **[Team Collaboration](Team-Collaboration)** - Role-based access control and an extensive suite of team tools
- **[Relationships](Relationships)** - Building knowledge graphs
- **[Semantic Search](Semantic-Search)** - ML-powered search with swappable embeddings
- **[Analytics](Performance)** - Statistics and insights

---

**Questions?** Check the [Examples](Examples) page or open an issue on [GitHub](https://github.com/neverinfamous/memory-journal-mcp/issues).
