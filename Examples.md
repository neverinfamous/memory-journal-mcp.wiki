# Examples & Tutorials

> [!IMPORTANT]
> **Value Proposition:** Transforms ephemeral AI conversations into a persistent, compounding knowledge base, streamlining development and reducing repetitive context-setting.

Explore powerful, real-world usage patterns that demonstrate how Memory Journal elevates AI-assisted development workflows to new levels of productivity.

## Runnable Infrastructure & Configuration Templates

If you want copy-paste deployment stacks alongside these usage prompts, see the repository's [`examples/`](https://github.com/neverinfamous/memory-journal-mcp/tree/main/examples) directory:

- **[`examples/observability/`](https://github.com/neverinfamous/memory-journal-mcp/tree/main/examples/observability)** — Self-hosted Prometheus, Grafana, Loki, Grafana Alloy, and Datadog OpenMetrics Autodiscovery v2 monitoring stack with pre-built dashboards.
- **[`examples/oauth-keycloak/`](https://github.com/neverinfamous/memory-journal-mcp/tree/main/examples/oauth-keycloak)** — Local Keycloak 26.8.2 OAuth 2.1 Compose stack with imported `mcp` realm (`read`, `write`, `team`, `audit`, `admin`, `full`), Audience Mapper, and `curl` verification flow.
- **[`examples/configs/`](https://github.com/neverinfamous/memory-journal-mcp/tree/main/examples/configs)** — Annotated multi-repo YAML configuration (`memory-journal.config.yaml`) and precedence/hot-reload reference.

---

## AI-Assisted Development Workflow

### Thread Context Problem

**Without Memory Journal:**

- Thread 1: Design API structure
- Thread 2 (next day): AI has no memory of yesterday's design decisions
- Thread 3 (next week): AI suggests approaches you already rejected
- Result: Repeated explanations, lost context, inefficient development

**With Memory Journal:**

- Thread 1: Design API → logged in Memory Journal
- Thread 2: AI queries journal → "Based on your Oct 15 design decision..."
- Thread 3: AI finds related entries → shows complete evolution of the implementation
- Result: Context continuity, informed suggestions, efficient iteration

---

## ⚡ Advanced Agent Workflows

Modern AI agents can perform advanced operations using `memory-journal-mcp` natively:

**1. Semantic Memory Retrieval:**
```
"Why did the team decide to migrate from Postgres to SQLite last month? Check the architectural decisions in the journal."
```

**2. Team Collaboration Discovery:**
```
"Who has been working on the authentication module recently? What does the team collaboration density look like?"
```

**3. GitHub Commander Integration:**
```
"Run the `issue-commander` workflow on the top priority ticket in our Kanban board and document the fix."
```

**4. Semantic Commit Workflows:**
```
Prompt: /mcp:memory-journal-mcp:commit validation=lint
```

**5. Cross-Project Context:**
```
"Check the kanban board for 'repo2', find the blocking issue, and link it to the recent CI failure in 'repo1'."
```

**6. Batch Operations (Data Migration & Bulking):**
```
"Extract all the architecture decision records from the /docs folder and use batch_create_entries to ingest them into the journal with the appropriate tags."
```

---

## Daily Development Workflow

### Morning: Resume Context (After Thread Breaks)

**1. Provide AI with yesterday's context:**
```
Use the prepare-standup prompt to show me what I worked on yesterday
```

AI now has: Your recent work, decisions made, blockers encountered

**2. Get full project state for AI:**

```
Read memory://briefing (or use the load-briefing prompt) to ingest workspace context
```

AI receives: Git branch, recent commits, open issues, project state

**3. Query specific past decisions:**

```javascript
search_entries({
  query: "authentication decision",
  tags: ["architecture"],
});
```

AI can reference: Why you chose JWT, what you considered, implementation status

### During the Day: Capture Context for Future AI Threads

**Document architectural decisions (CRITICAL for AI context):**

> [!NOTE]
> **Best Practices for `create_entry`:**
>
> - **Auto-Resolution:** The examples below assume `DEFAULT_PROJECT_NUMBER` (or `PROJECT_REGISTRY` / `DEFAULT_WORKSPACE_ID`) is configured so `workspace_id` and `project_number` auto-resolve. If running without a default project configured, include `workspace_id` and `project_number` explicitly in `create_entry` calls.
> - **Heuristic & Audit-Driven Scoring:** Always include `impact_score` (`0.0–1.0`), `trust_score` (`0.0–1.0`; `0.25` unaudited baseline, scaling toward `1.0` as Big Four + `audit_profile` runs converge via `record_audit_run` / `get_audit_trust`, or `0.0` on failed validation / open Critical findings), and `validation_status` (`"passed" | "none" | "failed"`) to ensure high-signal context ranking.
> - **Session Summaries:** When tagging an entry with `"session-summary"`, `CreateEntrySchema` requires all 4 Markdown headers: `## Accomplished`, `## Unfinished / Blocked`, `## Context for Next Session`, and `## Commits`.

```javascript
create_entry({ content:
    "Architecture Decision: Using PostgreSQL for primary datastore instead of MongoDB. Reasoning: Need ACID guarantees for financial transactions, strong typing helps prevent bugs. Considered MongoDB for flexibility but transaction support is immature. Performance testing shows PostgreSQL handles our 10k TPS requirement with room to grow.",
  entry_type: "project_decision",
  tags: ["architecture", "database", "decision", "postgresql"],
  significance_type: "decision",
  is_personal: false,
  workspace_id: "memory-journal-mcp",
  project_number: 1,
  auto_context: JSON.stringify({ commits: ["abc1234"] }),
  impact_score: 0.5,
  trust_score: 1.0,
  validation_status: "passed"
});
```

**Why this matters:** Any future AI thread can query this decision, understand the rationale, and make informed suggestions.

**Log implementation progress:**

```javascript
create_entry({ content:
    "Implemented PostgreSQL connection pooling with pgBouncer. Configuration: pool_size=20, max_overflow=10, timeout=30s. Load testing shows linear scaling to 50k connections.",
  entry_type: "technical_achievement",
  tags: ["postgresql", "implementation", "performance"],
  is_personal: false,
  workspace_id: "memory-journal-mcp",
  project_number: 1,
  auto_context: JSON.stringify({ commits: ["abc1234"] }),
  impact_score: 0.5,
  trust_score: 1.0,
  validation_status: "passed"
});
```

**Capture what didn't work (prevents AI from suggesting failed approaches):**

```javascript
create_entry({ content:
    "Attempted MongoDB with multi-document transactions but hit performance issues at scale. Transaction overhead added 200ms latency - unacceptable for our use case. Rolled back to PostgreSQL approach.",
  entry_type: "learning",
  tags: ["mongodb", "failed-approach", "performance"],
  is_personal: false,
  workspace_id: "memory-journal-mcp",
  project_number: 1,
  auto_context: JSON.stringify({ commits: ["abc1234"] }),
  impact_score: 0.5,
  trust_score: 1.0,
  validation_status: "passed"
});
```

**Why this matters:** AI won't waste time suggesting MongoDB when it can see you already tried and rejected it.

### End of Day: Reflect and Plan

**Quick reflection:**

```javascript
create_entry({ content:
    "Productive day focusing on performance. Learned that import timing matters more than I thought. Will apply this pattern to other modules.",
  entry_type: "personal_reflection",
  tags: ["reflection", "learning", "performance"],
  is_personal: true,
  workspace_id: "memory-journal-mcp",
  project_number: 1,
  impact_score: 0.5,
  trust_score: 1.0,
  validation_status: "passed"
});
```

**Check your progress:**

```
Use the weekly-digest prompt
```

---

## Sprint Workflow

### Sprint Planning

**Document sprint goals:**

```javascript
create_entry({
  content:
    "Sprint 15 Goals: (1) Implement relationship visualization, (2) Fix database locking issues, (3) Add export functionality. Target: 2 weeks.",
  entry_type: "planning",
  significance_type: "milestone",
  tags: ["sprint-15", "planning", "goals"],
  is_personal: false,
  workspace_id: "memory-journal-mcp",
  project_number: 1,
  auto_context: JSON.stringify({ commits: ["abc1234"] }),
  impact_score: 0.5,
  trust_score: 1.0,
  validation_status: "passed",
  relationships: [
    { targetId: 48, relationType: "evolves_from" }
  ]
});
```

### During Sprint: Track Progress

**Day 1-3: Initial work:**

```javascript
create_entry({ content:
    "Started implementing relationship visualization. Researched Mermaid diagram syntax and tested with sample data.",
  entry_type: "research",
  tags: ["sprint-15", "visualization", "research"],
  is_personal: false,
  workspace_id: "memory-journal-mcp",
  project_number: 1,
  auto_context: JSON.stringify({ commits: ["abc1234"] }),
  impact_score: 0.5,
  trust_score: 1.0,
  validation_status: "passed"
});
```

**Mid-sprint: Link related work:**

```javascript
create_entry({ content:
    "Implemented visualize_relationships tool with depth control and tag filtering. Generates Mermaid diagrams successfully.",
  entry_type: "technical_achievement",
  tags: ["sprint-15", "visualization", "complete"],
  is_personal: false,
  workspace_id: "memory-journal-mcp",
  project_number: 1,
  auto_context: JSON.stringify({ commits: ["abc1234"] }),
  impact_score: 0.5,
  trust_score: 1.0,
  validation_status: "passed"
});


```

**Sprint end: Visualize the work:**

```javascript
visualize_relationships({
  tags: ["sprint-15"],
  limit: 30,
});
```

### Sprint Retrospective

**Generate retro:**

```
Use the prepare-retro prompt
```

> [!TIP]
> When logging a sprint or session `retrospective` tagged with `"session-summary"`, include the 4 required headers (`## Accomplished`, `## Unfinished / Blocked`, `## Context for Next Session`, `## Commits`) and `"commits"` in `auto_context` (or use `"sprint-retro"` on short examples):
> ```javascript
> create_entry({
>   content: "## Accomplished\n- Shipped relationship visualization\n\n## Unfinished / Blocked\n- None\n\n## Context for Next Session\n- Start export refactor\n\n## Commits\n- `abc1234`",
>   entry_type: "retrospective",
>   tags: ["session-summary", "sprint-15"],
>   workspace_id: "memory-journal-mcp",
>   project_number: 1,
>   auto_context: JSON.stringify({ type: "session-commits", commits: ["abc1234"], branch: "main" }),
>   impact_score: 0.5,
>   trust_score: 1.0,
>   validation_status: "passed"
> });
> ```

**Analyze the period:**

```javascript
search_by_date_range({
  start_date: "2025-10-01",
  end_date: "2025-10-14"
});
```

---

## Feature Development Lifecycle

### 1. Feature Request/Planning

```javascript
create_entry({ content:
    "Feature Request: Add visual relationship mapping to help users understand how their entries connect. Should support different relationship types and depth control.",
  entry_type: "planning",
  tags: ["feature-request", "visualization", "planning"],
  is_personal: false,
  workspace_id: "memory-journal-mcp",
  project_number: 1,
  auto_context: JSON.stringify({ commits: ["abc1234"] }),
  impact_score: 0.5,
  trust_score: 1.0,
  validation_status: "passed"
});
// Entry #50
```

### 2. Research & Investigation

```javascript
create_entry({ content:
    "Researched Mermaid diagram syntax. Supports multiple graph types (flowchart, sequence, etc.). Flowchart with TD (top-down) orientation looks best for our use case.",
  entry_type: "research",
  tags: ["visualization", "research", "mermaid"],
  is_personal: false,
  workspace_id: "memory-journal-mcp",
  project_number: 1,
  auto_context: JSON.stringify({ commits: ["abc1234"] }),
  impact_score: 0.5,
  trust_score: 1.0,
  validation_status: "passed",
  relationships: [
    { targetId: 50, relationType: "response_to" }
  ]
});
// Entry #51
```

### 3. Implementation

```javascript
create_entry({ content:
    "Implemented visualize_relationships tool. Supports entry-centric, tag-based, and recent activity modes. Uses recursive CTE for depth traversal.",
  entry_type: "technical_achievement",
  tags: ["visualization", "implementation", "sql"],
  significance_type: "breakthrough",
  is_personal: false,
  workspace_id: "memory-journal-mcp",
  project_number: 1,
  auto_context: JSON.stringify({ commits: ["abc1234"] }),
  impact_score: 0.5,
  trust_score: 1.0,
  validation_status: "passed",
  relationships: [
    { targetId: 50, relationType: "implements" }
  ]
});
// Entry #52
```

### 4. Testing & Refinement

```javascript
create_entry({ content:
    "Tested visualization with complex graphs (50+ entries). Works well but needs optimization for large datasets. Added limit parameter.",
  entry_type: "research",
  tags: ["visualization", "testing", "optimization"],
  is_personal: false,
  workspace_id: "memory-journal-mcp",
  project_number: 1,
  auto_context: JSON.stringify({ commits: ["abc1234"] }),
  impact_score: 0.5,
  trust_score: 1.0,
  validation_status: "passed",
  relationships: [
    { targetId: 52, relationType: "clarifies" }
  ]
});
// Entry #53
```

### 5. Documentation

```javascript
create_entry({ content:
    "Created comprehensive visualization guide in wiki. Includes examples, relationship types, and troubleshooting. Added Mermaid diagram samples.",
  entry_type: "other",
  tags: ["visualization", "documentation", "wiki"],
  is_personal: false,
  workspace_id: "memory-journal-mcp",
  project_number: 1,
  auto_context: JSON.stringify({ commits: ["abc1234"] }),
  impact_score: 0.5,
  trust_score: 1.0,
  validation_status: "passed",
  relationships: [
    { targetId: 52, relationType: "clarifies" }
  ]
});
// Entry #54
```

### 6. Visualize the Complete Feature

```javascript
visualize_relationships({
  entry_id: 50,
  depth: 3,
});
```

**Result:** See the entire feature development timeline from request to documentation!

---

## Knowledge Management

### Building a Knowledge Base

**Capture learning:**

```javascript
create_entry({ content:
    "Learned that module imports execute code at import time. This explains why heavy ML imports slow startup. Solution: lazy imports with dynamic import().",
  entry_type: "personal_reflection",
  tags: ["learning", "typescript", "imports", "performance"],
  is_personal: true,
  workspace_id: "memory-journal-mcp",
  project_number: 1,
  impact_score: 0.5,
  trust_score: 1.0,
  validation_status: "passed"
});
```

**Document patterns:**

```javascript
create_entry({ content:
    "Pattern: Lazy Loading with Dynamic Import\n\n1. Check module availability without importing\n2. Import only on first use\n3. Cache imported module globally\n4. Handle import errors gracefully",
  entry_type: "learning",
  tags: ["pattern", "typescript", "performance", "best-practice"],
  is_personal: false,
  workspace_id: "memory-journal-mcp",
  project_number: 1,
  auto_context: JSON.stringify({ commits: ["abc1234"] }),
  impact_score: 0.5,
  trust_score: 1.0,
  validation_status: "passed"
});
```



### Finding Related Knowledge

**Search semantically:**

```javascript
semantic_search({
  query: "improving application startup performance",
  limit: 5,
});
```

**Find related to a specific entry:**

```javascript
semantic_search({ entry_id: 50, limit: 5 });
```

**Visualize knowledge connections:**

```javascript
visualize_relationships({
  tags: ["learning", "pattern"],
  limit: 20,
});
```

---

## Performance Review Preparation

### Quarterly Review

**1. Get statistics:**

```javascript
get_statistics({
  start_date: "2025-07-01",
  end_date: "2025-09-30",
  group_by: "month",
});
```

**2. Track milestones:**

```
Use the goal-tracker prompt
```

**3. Analyze period:**

```javascript
search_by_date_range({
  start_date: "2025-07-01",
  end_date: "2025-09-30",
  sort_by: "importance"
});
```

**4. Export for review:**

```javascript
export_entries({
  format: "markdown",
  start_date: "2025-07-01",
  end_date: "2025-09-30",
  tags: ["milestone", "technical-breakthrough"],
});
```

**5. Visualize major achievements:**

```javascript
visualize_relationships({
  tags: ["milestone", "breakthrough"],
  limit: 30,
});
```

---

## Sharing Context

**Prepare context bundle:**

Instead of calling tools directly, use the built-in workflow prompts:

```
Use the load-briefing prompt (or read memory://briefing)
```

**Export recent work:**

```javascript
export_entries({
  format: "markdown",
  start_date: "2025-10-01",
  tags: ["sprint-15"],
  entry_types: ["technical_achievement"],
});
```

**Share knowledge graph:**

```javascript
visualize_relationships({
  tags: ["sprint-15"],
  limit: 25,
});
// Copy Mermaid output to team docs
```

### Code Review Preparation

**Document changes:**

```javascript
create_entry({ content:
    "PR #123: Implemented lazy loading for ML dependencies. Key changes: (1) Deferred imports, (2) Lazy init on first use, (3) Error handling. Performance: 10x improvement.",
  entry_type: "code_review",
  tags: ["pr-123", "performance", "code-review"],
  is_personal: false,
  workspace_id: "memory-journal-mcp",
  project_number: 1,
  auto_context: JSON.stringify({ commits: ["abc1234"] }),
  impact_score: 0.5,
  trust_score: 1.0,
  validation_status: "passed",
  relationships: [
    { targetId: 42, relationType: "clarifies" }
  ]
});
```

---

## Debugging & Problem Solving

### Bug Investigation

**1. Log the bug:**

```javascript
create_entry({ content:
    "Bug: Database locking errors during concurrent tag updates. Users report intermittent 'database is locked' errors.",
  entry_type: "bug_fix",
  tags: ["bug", "database", "concurrency"],
  is_personal: false,
  workspace_id: "memory-journal-mcp",
  project_number: 1,
  auto_context: JSON.stringify({ commits: ["abc1234"] }),
  impact_score: 0.5,
  trust_score: 1.0,
  validation_status: "passed"
});
// Entry #70
```

**2. Investigation notes:**

```javascript
create_entry({ content:
    "Investigation: Found nested database connections in update_entry. auto_create_tags opens new connection while one is already open. Concurrent access causes locking errors.",
  entry_type: "research",
  tags: ["bug", "database", "investigation"],
  is_personal: false,
  workspace_id: "memory-journal-mcp",
  project_number: 1,
  auto_context: JSON.stringify({ commits: ["abc1234"] }),
  impact_score: 0.5,
  trust_score: 1.0,
  validation_status: "passed",
  relationships: [
    { targetId: 70, relationType: "clarifies" }
  ]
});
// Entry #71
```

**3. Solution:**

```javascript
create_entry({ content:
    "Fix: Modified update_entry to create tags inline using same connection. Removed nested connection. Tested with concurrent updates - no more locks!",
  entry_type: "bug_fix",
  tags: ["bug", "database", "fix", "concurrency"],
  is_personal: false,
  workspace_id: "memory-journal-mcp",
  project_number: 1,
  auto_context: JSON.stringify({ commits: ["abc1234"] }),
  impact_score: 0.5,
  trust_score: 1.0,
  validation_status: "passed",
  relationships: [
    { targetId: 70, relationType: "implements" }
  ]
});
// Entry #72
```

**4. Visualize the investigation:**

```javascript
visualize_relationships({
  entry_id: 70,
  depth: 2,
});
```

**Result:** See the complete bug journey from report to fix!

---

## Personal Growth Tracking

### Learning Journey

**Document learning:**

```javascript
create_entry({ content:
    "Started learning about SQLite concurrency. Discovered that managing database connections is critical for avoiding locking issues!",
  entry_type: "personal_reflection",
  tags: ["learning", "database", "sqlite", "concurrency"],
  is_personal: true,
  workspace_id: "memory-journal-mcp",
  project_number: 1,
  impact_score: 0.5,
  trust_score: 1.0,
  validation_status: "passed"
});
```

**Track progress:**

```javascript
create_entry({ content:
    "Milestone: Successfully diagnosed and fixed complex concurrency bug. Learned about connection management, transaction isolation, and thread safety.",
  entry_type: "technical_achievement",
  tags: ["learning", "achievement", "database"],
  significance_type: "lesson_learned",
  is_personal: true,
  workspace_id: "memory-journal-mcp",
  project_number: 1,
  impact_score: 0.5,
  trust_score: 1.0,
  validation_status: "passed"
});
```

**Reflect weekly:**

```
Use the weekly-digest prompt
```

**Monthly review:**

```javascript
get_statistics({
  start_date: "2025-10-01",
  end_date: "2025-10-31",
  group_by: "week"
});
```

---

## Common Patterns

### Pattern 1: Spec → Implementation → Documentation

```javascript
// 1. Specification
create_entry({ content: "Spec: Lazy loading system...",
  entry_type: "planning",
  tags: ["spec"],
  workspace_id: "memory-journal-mcp",
  project_number: 1,
  auto_context: JSON.stringify({ commits: ["abc1234"] }),
  impact_score: 0.5,
  trust_score: 1.0,
  validation_status: "passed"
});
// Entry #100

// 2. Implementation
create_entry({ content: "Implemented lazy loading...",
  entry_type: "technical_achievement",
  tags: ["implementation"],
  workspace_id: "memory-journal-mcp",
  project_number: 1,
  auto_context: JSON.stringify({ commits: ["abc1234"] }),
  impact_score: 0.5,
  trust_score: 1.0,
  validation_status: "passed"
});
// Entry #101

// (Link created via relationships array in Entry #101 payload)

// 3. Documentation
create_entry({ content: "Documented lazy loading pattern...",
  entry_type: "other",
  tags: ["documentation"],
  workspace_id: "memory-journal-mcp",
  project_number: 1,
  auto_context: JSON.stringify({ commits: ["abc1234"] }),
  impact_score: 0.5,
  trust_score: 1.0,
  validation_status: "passed"
});
// Entry #102

// (Link created via relationships array in Entry #102 payload)

// Visualize the flow
visualize_relationships({ entry_id: 100, depth: 2 });
```

### Pattern 2: Bug → Investigation → Fix → Verification

```javascript
// 1. Bug report
create_entry({ content: "Bug: Slow startup...",
  entry_type: "bug_fix",
  tags: ["bug"],
  workspace_id: "memory-journal-mcp",
  project_number: 1,
  auto_context: JSON.stringify({ commits: ["abc1234"] }),
  impact_score: 0.5,
  trust_score: 1.0,
  validation_status: "passed"
});

// 2. Investigation (link with response_to)
// 3. Fix (link with implements)
// 4. Verification (link with clarifies)
```

### Pattern 3: Research → Prototype → Production

```javascript
// Research → Prototype (evolves_from)
// Prototype → Production (evolves_from)
// Documentation → Production (clarifies)
```

### Pattern 4: Batch Data Ingestion

```javascript
// Bulk import historical decisions using batch_create_entries
// (Supports full CMS quality telemetry [impact_score, trust_score, validation_status],
// auto_context, relationships, and code anchors on each batch item)
batch_create_entries({
  workspace_id: "memory-journal-mcp",
  project_number: 1,
  entries: [
    {
      content: "Decision 1: Use TypeScript for all new microservices.",
      entry_type: "project_decision",
      tags: ["typescript", "architecture"],
      is_personal: false,
      workspace_id: "memory-journal-mcp",
      project_number: 1,
      impact_score: 0.5,
      trust_score: 1.0,
      validation_status: "passed",
      relationships: [{ targetId: 10, relationType: "evolves_from" }]
    },
    {
      content: "Decision 2: Adopt memory-journal-mcp for context persistence.",
      entry_type: "project_decision",
      tags: ["mcp", "tooling"],
      is_personal: false,
      workspace_id: "memory-journal-mcp",
      project_number: 1,
      impact_score: 0.5,
      trust_score: 1.0,
      validation_status: "passed",
      relationships: [{ targetId: 10, relationType: "evolves_from" }]
    }
  ]
});
// Returns: { success: true, count: 2, entries: [...], indexStatuses: [...] }
```

---

## CI/CD Integration

### Linking Entries to Workflow Runs

Track CI pipeline issues and fixes by linking entries to GitHub Actions workflow runs:

```javascript
// Document CI fix
create_entry({ content:
    "Fixed flaky test - was timing-dependent. Added retry logic and mocked external API calls.",
  entry_type: "bug_fix",
  tags: ["ci", "testing", "flaky-tests"],
  workflow_run_id: 12345678,
  workflow_name: "CI Tests",
  workflow_status: "completed",
  workspace_id: "memory-journal-mcp",
  project_number: 1,
  auto_context: JSON.stringify({ commits: ["abc1234"] }),
  impact_score: 0.5,
  trust_score: 1.0,
  validation_status: "passed"
});
```

### CI Status in Context

Reading `memory://briefing` (or running the `load-briefing` prompt) returns a compact `text/markdown` session briefing table:

```markdown
| Context | Details |
| :--- | :--- |
| **GitHub** | **owner/repo**<br>main<br>✅ [CI](https://github.com/owner/repo/actions/runs/123) |
| **Tracking** | Issues: 2 open<br>PRs: 1 open<br>MS: v1.0 (75%) |
| **Journal** | 50 entries · Team: 12<br>Latest: #50 (bug_fix): Fixed flaky test - was timing-dependent... |
| **Assurance** | 0.86 (4/4 Big4 · 1/1 Supp · 2 drifted files) |
| **Graph** | 64 relationships · 🔗 density 1.28 · Unlinked (14d): 0/12<br>Active threads (14d): #140 (project_decision) Architecture Decision (+4)<br>Causal: resolved: 12<br>Expand: `visualize_relationships` · Neighborhood: `memory://graph/repo` |
| **Git History** | Velocity (10): 2 high · 8 low<br>Recent: abc12345 fix: resolve timing-dependent test →#50 |

> **Directive:** Context ingested. Await explicit user instruction before execution.
```

Reading the `memory://github/status` resource returns structured JSON with live CI status for the current branch:

```json
{
  "status": "ok",
  "repository": "owner/repo",
  "branch": "main",
  "commit": "abc1234",
  "ci": {
    "status": "passing",
    "latestRun": {
      "name": "CI",
      "conclusion": "success",
      "headSha": "abc1234"
    }
  },
  "issues": { "openCount": 2, "items": [] },
  "pullRequests": { "openCount": 1, "items": [] },
  "kanbanSummary": {
    "Todo": 3,
    "In Progress": 1,
    "Done": 18
  },
  "milestones": { "openCount": 1, "items": [] },
  "_meta": { "tokenEstimate": 180 }
}
```

> [!NOTE]
> Each journal entry's `auto_context` JSON can also capture a concise workflow summary (e.g., `"workflowSummary": "CI Tests: success"`).

### Finding Entries by Workflow Run

```javascript
// Find all entries related to a specific CI run
search_entries({
  workflow_run_id: 12345678,
  limit: 10,
});
```

> [!TIP]
> **Composite GitHub Issue + Entry Tools:** When opening or closing a GitHub issue alongside a journal entry, use `create_github_issue_with_entry` or `close_github_issue_with_entry` to perform both the GitHub API action and linked journal entry creation in a single tool call.

### GitHub Actions Resources

**Get CI status for current repository:**

```
// MCP Resource
memory://actions/recent
```

**Get CI status for a specific registered repository:**

```
// Target a specific registered repository via {repo}
memory://actions/recent/memory-journal-mcp
```

**Response (`memory://actions/recent` JSON):**

```json
{
  "entries": [
    {
      "id": 108,
      "entryType": "bug_fix",
      "content": "Fixed flaky test - was timing-dependent...",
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

## Kanban Board Workflow

### Create a Project Board (Optional)

```javascript
create_github_project({
  title: "Q3 Feature Board",
  template_project_number: 5,
});
```

### View Your Project Board

**Get board overview:**

```javascript
get_kanban_board({ project_number: 5 });
```

**Or use the resource:**

```
memory://kanban/5
```

### Move Items Through Workflow

**Move an item to "In Progress":**

```javascript
move_kanban_item({
  project_number: 5,
  item_id: "PVTI_lADOA...",
  target_status: "In Progress",
});
```

**Complete an item:**

```javascript
move_kanban_item({
  project_number: 5,
  item_id: "PVTI_lADOA...",
  target_status: "Done",
});
```



### Combine with Journal Entries

**Document work on a Kanban item:**

```javascript
create_entry({ content:
    "Completed Kanban item: Implement backup tools. Added backup_journal, list_backups, restore_backup with safety features.",
  entry_type: "technical_achievement",
  tags: ["kanban", "backup", "complete"],
  is_personal: false,
  workspace_id: "memory-journal-mcp",
  project_number: 1,
  auto_context: JSON.stringify({ commits: ["abc1234"] }),
  impact_score: 0.5,
  trust_score: 1.0,
  validation_status: "passed"
});

// Then move the item to Done
move_kanban_item({
  project_number: 5,
  item_id: "PVTI_...",
  target_status: "Done",
});
```

---

## Tips & Tricks

### Effective Tagging

**Good tags:**

```javascript
tags: ["performance", "bug-fix", "api-design"]  // ✅
tags: ["sprint-15", "optimization", "ml"]       // ✅
```

**Poor tags:**

```javascript
tags: ["fix", "update", "change"]               // ❌ Too generic
tags: ["PerformanceOptimization"]               // ❌ Use hyphens
tags: ["work", "code", "stuff"]                 // ❌ Not descriptive
```

### Link as You Go

Don't wait to link related entries:

```javascript
// Use the relationships array to link immediately during creation
create_entry({ 
  content: "...",
  workspace_id: "memory-journal-mcp",
  project_number: 1,
  relationships: [{ targetId: 104, relationType: "implements" }]
});
```

### Use Significance Types

Mark important entries:

```javascript
significance_type: "breakthrough"; // Technical or conceptual breakthrough
significance_type: "milestone"; // Project milestone
significance_type: "architecture"; // Architecture decision
significance_type: "decision"; // Key project or design decision
significance_type: "lesson_learned"; // Important takeaway or retrospective insight
significance_type: "blocker_resolved"; // Unblocked a critical path or dependency
significance_type: "release"; // Version or deployment release
significance_type: "security"; // Security hardening or vulnerability fix
```

### Regular Visualization

Check your knowledge graph regularly:

```javascript
// Weekly: See what you've been working on
visualize_relationships({ tags: ["current-sprint"] });

// Monthly: Review project progress
visualize_relationships({ tags: ["project-x"], limit: 50 });
```

### Audit-Driven Trust & Auto-Computed Commit Confidence

Record completed adversarial/domain audits in Code Mode and omit manual `--confidence` on `memory-journal-mcp commit` so `History-Confidence:` and `--journal` `trust_score` auto-resolve from staged file freshness (see [Audit-Driven Trust](Audit-Driven-Trust)):

```javascript
// 1. Inside mj_execute_code ({ workspace_id: "my-repo", project_number: 1 })
await mj.git.recordAuditRun({
  audit_kind: "code-quality",
  scope_paths: ["src/handlers"],
  head_sha: "abc1234",
  pass_count: 2,
  outcome: "converged",
  open_counts: { critical: 0, high: 0, moderate: 0, low: 0 },
  fixed_counts: { moderate: 2, low: 1 }
});

const trust = await mj.git.getAuditTrust({ paths: ["src/handlers/auth.ts"] });
return trust;
```

```bash
# 2. Commit staged files (omit --confidence so staged SHA-ancestry trust auto-computes)
memory-journal-mcp commit \
  --msg "fix(auth): harden token audience validation" \
  --impact 0.7 \
  --validation passed \
  --history "Enforced strict audience check after 2-pass quality audit." \
  --journal \
  --add src/handlers/auth.ts
```

---

**Next:** Check out the [Tools Reference](Tools) or [Prompts Guide](Prompts).
