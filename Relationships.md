# Entry Relationships - Building Knowledge Graphs for AI Context

> [!IMPORTANT]
> **Value Proposition:** Transform flat notes into a traverseable knowledge graph. By explicitly linking decisions, implementations, and bug fixes, you give AI the ability to trace the complete causal chain of your architecture—enabling deeply contextual answers and preventing repeated mistakes.

Build a knowledge graph by linking project entries with typed relationships, enabling AI to understand how your work connects and evolves.

---

## Overview

Entry relationships are **critical for AI context management**. By linking related entries (design → implementation → testing), you create a knowledge graph that AI can traverse to understand:

- **Decision chains** - Why you made certain choices and their outcomes
- **Implementation history** - How features evolved from concept to production
- **Failed approaches** - What you tried that didn't work (prevents repeated mistakes)
- **Dependencies** - How different parts of your project connect

**Without relationships:** AI sees isolated entries with no connection between design decisions and implementations.

**With relationships:** AI traces complete context chains: "Design decision" → "Implementation" → "Bug fix" → "Optimization"

---

## Creating Relationships

### Creating Relationships via `create_entry`

You can link entries directly when you create them using the `relationships` array.

**Basic Usage:**

```javascript
create_entry({
  content: "Implemented the new feature",
  entry_type: "technical_achievement",
  relationships: [
    { targetId: 40, relationType: "implements" }
  ]
});
```

### Linking Existing Entries via `link_entries`

To link entries that already exist, use the `link_entries` tool (which also supports an optional `description`). Writes execute inside an `.immediate()` transaction via `INSERT OR IGNORE` against `UNIQUE INDEX idx_relationships_from_to_type`: duplicate links return `{ success: true, duplicate: true, relationship, message: "Relationship already exists" }` atomically without redundant disk flushes or team subscription broadcasts.

**Parameters:**

- `from_entry_id` (required): Source entry ID
- `to_entry_id` (required): Target entry ID
- `relationship_type` (optional, default: `'references'`): Type of relationship (`'references'`, `'implements'`, `'clarifies'`, `'evolves_from'`, `'response_to'`, `'blocked_by'`, `'resolved'`, `'caused'`).
  - **Alias Normalization:** All 9 core legacy relationship type **value** aliases normalize identically across `link_entries`, `unlink_entries`, `team_link_entries`, `team_unlink_entries`, `visualize_relationships`, `team_visualize_relationships`, `create_entry` / `team_create_entry` / batch `relationships` arrays (plus top-level relationship healing), and CLI `entry create`:
    - `'relates_to'`, `'related_to'`, `'duplicates'` → `'references'`
    - `'depends_on'` → `'blocked_by'`
    - `'builds_on'`, `'continues'`, `'evolves'`, `'supersedes'` → `'evolves_from'`
    - `'resolves'` → `'resolved'`
    - Additionally, `create_entry`, `team_create_entry`, and batch `relationships` arrays normalize 4 extra synonyms: `'follows_up'` → `'evolves_from'` and `'documents'`, `'explains'`, `'summarizes'` → `'clarifies'`.
  - **Parameter Key Aliases:** Both `create_entry` and `team_create_entry` (and batch creation tools) normalize inline `relationships` item keys (`target_id`, `to_entry_id`, `toEntryId`, `id` → `targetId` and `relation_type`, `relationship_type`, `relationshipType`, `type` → `relationType`). On `link_entries`, `unlink_entries`, `team_link_entries`, and `team_unlink_entries`, direct MCP tools normalize `from` / `from_id` / `source_id` → `from_entry_id`, `to` / `to_id` / `target_id` → `to_entry_id`, `type` / `rel` → `relationship_type`, and (on link tools) `message` / `text` → `description`; Code Mode (`mj.relationships.*` / `mj.team.*`) additionally normalizes `source` → `from_entry_id`, `target` / `dest` → `to_entry_id`, and `notes` → `description`. Both link and unlink tools require a concrete `workspace_id` or `project_number` and reject wildcard `workspace_id: '*'` fail-closed.
- `description` (optional): Description explaining the relationship
- `project_number` (`integer`, optional): Project number for cross-checking entry ownership
- `workspace_id` (`string`, optional): Concrete workspace identifier for multi-tenant isolation (`'*'` rejected)

```javascript
link_entries({
  from_entry_id: 43,
  to_entry_id: 42,
  relationship_type: "clarifies",
  description: "Adds detailed documentation for the lazy loading implementation"
});
```

### Removing Relationships via `unlink_entries` & `team_unlink_entries`

To remove erroneous or superseded edges without deleting the underlying journal entries, use `unlink_entries` (personal DB, OAuth `write` scope) or `team_unlink_entries` (Team DB, OAuth `team` scope):

- `from_entry_id` (required): Source entry ID (`from`, `from_id`, `source_id` aliases accepted on direct MCP tools, plus `source` in Code Mode; self-loops where `from_entry_id === to_entry_id` fail with `VALIDATION_ERROR`)
- `to_entry_id` (required): Target entry ID (`to`, `to_id`, `target_id` aliases accepted on direct MCP tools, plus `target` / `dest` in Code Mode)
- `relationship_type` (optional): Specific canonical relationship type (or any of the 9 core value aliases above) to delete; **omit `relationship_type` to delete all directed edges from `from_entry_id` to `to_entry_id`**
- `workspace_id` / `project_number`: Concrete tenant scope (`workspace_id: '*'` is rejected; both endpoints must exist as active non-deleted entries in the resolved workspace/project)
- **Idempotency & Team Ownership:** Returns `{ success: true, deleted: boolean, deleted_count: number, message }` — calling unlink on an already-removed edge succeeds idempotently with `deleted: false, deleted_count: 0` (and suppresses team subscription notifications when `deleted_count === 0`). On `team_unlink_entries`, `'viewer'` callers fail with `AUTHORIZATION_FAILED`, `'member'` callers may unlink directed edges originating from entries they authored (`from_entry_id`, returning `PERMISSION_DENIED` on another member's entry), and `'admin'` callers may unlink any edge in the workspace/project.

```javascript
// Remove a single typed edge
unlink_entries({
  from_entry_id: 43,
  to_entry_id: 42,
  relationship_type: "clarifies",
  workspace_id: "my-repo",
  project_number: 1
});

// Omit relationship_type to remove all directed edges 43 -> 42
unlink_entries({
  from_entry_id: 43,
  to_entry_id: 42,
  workspace_id: "my-repo",
  project_number: 1
});
```

---

## Relationship Types

### `references`

**General connection between entries.**

**Use when:**

- Entries are related but no specific relationship
- Mentioning related work
- Cross-referencing topics

**Example:**

```javascript
// Blog post references research notes
link_entries({
  from_entry_id: 101, // Blog post
  to_entry_id: 98, // Research notes
  relationship_type: "references"
});
```

**Arrow in visualization:** `-->`

---

### `implements`

**Implementation of a specification, plan, or design.**

**CRITICAL for AI context:** This relationship type connects architectural decisions to their implementations, enabling AI to understand both the "why" and the "how".

**Use when:**

- Code implements a design decision
- Feature implements a specification
- Solution implements an architectural plan

**Example:**

```javascript
// Implementation links to specification
link_entries({
  from_entry_id: 42, // Implementation
  to_entry_id: 40, // Specification
  relationship_type: "implements"
});
```

**Arrow in visualization:** `==>`

---

### `clarifies`

**Explanation or elaboration of another entry.**

**Use when:**

- Documentation explains code
- Follow-up adds details
- Explanation of complex topic

**Example:**

```javascript
// Documentation clarifies implementation
link_entries({
  from_entry_id: 43, // Documentation
  to_entry_id: 42, // Implementation
  relationship_type: "clarifies"
});
```

**Arrow in visualization:** `-.->` (dotted)

---

### `evolves_from`

**Iteration or improvement of previous work.**

**Use when:**

- V2 evolved from V1
- Improved implementation
- Refined approach

**Example:**

```javascript
// New version evolved from previous
link_entries({
  from_entry_id: 55, // Version 2
  to_entry_id: 42, // Version 1
  relationship_type: "evolves_from"
});
```

**Arrow in visualization:** `-->`

---

### `response_to`

**Reply or follow-up to another entry.**

**Use when:**

- Answer to a question
- Follow-up to discussion
- Response to feedback

**Example:**

```javascript
// Answer to question
link_entries({
  from_entry_id: 67, // Answer
  to_entry_id: 66, // Question
  relationship_type: "response_to"
});
```

**Arrow in visualization:** `<-->`

---

### `blocked_by`

**Entry was blocked by another (causal).**

**Use when:**

- Development was blocked by a dependency
- Issue prevented progress
- Documenting blockers and their resolutions

**Example:**

```javascript
// Fix was blocked by infrastructure issue
link_entries({
  from_entry_id: 75, // Fix entry
  to_entry_id: 70, // Blocker entry
  relationship_type: "blocked_by",
  description: "Database migration blocked deployment"
});
```

**Arrow in visualization:** `--x`

---

### `resolved`

**Entry resolved or fixed an issue (causal).**

**Use when:**

- Fix resolved a bug
- Solution resolved a blocker
- Implementation resolved an issue

**Example:**

```javascript
// Fix resolved the blocker
link_entries({
  from_entry_id: 80, // Resolution entry
  to_entry_id: 75, // Bug/issue entry
  relationship_type: "resolved",
  description: "Connection pool fix resolved the timeout bug"
});
```

**Arrow in visualization:** `==>`

---

### `caused`

**Entry caused or led to another outcome (causal).**

**Use when:**

- Root cause led to an issue
- Change caused a side effect
- Documenting cause-and-effect chains

**Example:**

```javascript
// Memory leak caused the crash
link_entries({
  from_entry_id: 85, // Root cause
  to_entry_id: 90, // Consequence
  relationship_type: "caused",
  description: "Memory leak in cache layer caused OOM crash"
});
```

**Arrow in visualization:** `-.->`

---

## Viewing Relationships

### In Entry Details

Use `get_entry_by_id` with `include_relationships: true`:

```javascript
get_entry_by_id({
  entry_id: 42,
  include_relationships: true,
});
```

**Output:**

```json
{
  "success": true,
  "entry": {
    "id": 42,
    "entryType": "technical_achievement",
    "content": "Implemented lazy loading...",
    "timestamp": "2025-10-04T16:45:30.000Z",
    "isPersonal": false
  },
  "relationships": [
    {
      "id": 1,
      "fromEntryId": 42,
      "toEntryId": 40,
      "relationshipType": "implements",
      "description": null,
      "createdAt": "2025-10-04T16:45:30.000Z"
    }
  ],
  "anchors": [
    {
      "id": 7,
      "entryId": 42,
      "anchorPath": "src/loader.ts",
      "anchorType": "file",
      "status": "valid",
      "lastCheckedAt": null,
      "reviewedAt": null
    }
  ],
  "importance": 0.72,
  "importanceBreakdown": {
    "significance": 0.24,
    "relationships": 0.15,
    "causal": 0.1,
    "recency": 0.15,
    "trustModifier": 1.12
  }
}
```

---

### Visual Graphs

Generate Mermaid diagrams showing relationships:

**Parameters:**

- `entry_id` (optional): Root entry ID for subgraph traversal (alias: `id`)
- `tags` (optional): Filter entries by tags (aliases: `q`, `text`, `message`, `description`)
- `depth` (optional): Traversal depth (`1`–`3`, default: `2`; alias: `path`)
- `limit` (optional): Maximum nodes in graph (default: `20`, max: `500`; alias: `keep`)
- `relationship_type` (optional): Filter edges to a specific relationship type (aliases: `type`, `rel`)
- `include_content` (optional): Include full entry content in `nodes[].metadata.content` (default: `false`; when `false`, content is compacted to a 120-character preview)
- `format` (optional): Output format (`'mermaid' | 'edges' | 'both'`, default: `'both'`)
- `source` (optional): `'personal'` (default) or `'team'`
- `project_number` (optional): Passed to `resolveWorkspaceId()` alongside `workspace_id` (and `alignedProjectFilter()`) to scope all three graph modes—Mode 1 (`entry_id` seed, traversal hops, and result selection), Mode 2 (`tags` and peer endpoints when `relationship_type` is set), and Mode 3 (recent linked entries and peer endpoints)—as well as `source: 'team'` delegation
- `workspace_id` (optional): Scopes all three graph modes (Mode 1 `entry_id` seed, traversal hops, and result selection; Mode 2 `tags` and peer endpoints when `relationship_type` is set; Mode 3 recent linked entries and peer endpoints) and `source: 'team'` delegation (`'*'` disables workspace filtering on personal queries)

**Team Parameters (`team_visualize_relationships`):**

- `entry_id` (optional): Center entry ID for subgraph traversal
- `tag` (optional, singular `string`): Filter entries by a single tag
- `relationship_type` (optional): Filter traversal hops and rendered edges to a specific canonical relationship type (aliases `type`, `rel`, plus all 9 core legacy value aliases)
- `depth` (optional): Traversal depth (`1`–`5`, default: `2`)
- `limit` (optional): Maximum entries to include (`1`–`500`; values `> 500` are clamped to `500`. Defaults when omitted: `20` for `entry_id`, `50` for `tag`, `20` for recent entries)
- `include_content` (optional): Include a 40-character first-line content preview in node labels when `true` (default: `true`; pass `false` for compact `#<id>` labels)
- `format` (optional): `'mermaid' | 'edges' | 'both'` (default: `'both'`; `'mermaid'` omits `nodes`/`edges`, `'edges'` omits `mermaid`)
- `project_number` (required*): Numeric GitHub Project ID for cross-tenant isolation (pass explicitly or resolve via registered `workspace_id` / `DEFAULT_PROJECT_NUMBER`; fails closed with `VALIDATION_ERROR` if unresolved)
- `workspace_id` (optional): Concrete workspace isolation identifier (`'*'` rejected)

*(Note: Personal `visualize_relationships` traverses `entry_id` subgraphs via a single-visit batched frontier BFS (`connected-graph-bfs.ts`), applying `tags` post-BFS so 2-hop tagged entries remain reachable across untagged 1-hop bridge nodes. On `team_visualize_relationships`, Mermaid diagrams render `graph LR` using typed relationship arrows (`==>` for `implements`/`resolved`, `-.->` for `clarifies`/`caused`, `--x` for `blocked_by`, `<-->` for `response_to`, `-->` for `references`/`evolves_from`). In `get_statistics` / `team_get_statistics`, `relationshipComplexity.avgPerEntry` measures average edges per active entry (`totalRelationships / totalEntries`), whereas `relationshipComplexity.density` (`[0, 1]`) measures the share of active entries participating in at least one relationship.)*

```javascript
visualize_relationships({
  entry_id: 42,
  depth: 2,
  relationship_type: "implements",
  project_number: 14,
  workspace_id: "default",
});
```

See **[Visualization](Visualization)** page for complete guide. *(Note: In `importanceBreakdown`, `significance` uses `max(impactScore, significanceType ? 0.5 : 0.0)`, weighted at 30%.)*

---

## Relationship Patterns

### Pattern 1: Spec → Implementation → Documentation

**The standard development flow:**

```javascript
// 1. Create specification
create_entry({
  content: "Spec: Lazy loading system...",
  entry_type: "planning",
  tags: ["spec", "planning"],
});
// Entry #100

// 2. Implement the spec
create_entry({
  content: "Implemented lazy loading...",
  entry_type: "technical_achievement",
  tags: ["implementation"],
});
// Entry #101

link_entries({
  from_entry_id: 101,
  to_entry_id: 100,
  relationship_type: "implements"
});

// 3. Document the implementation
create_entry({
  content: "Documented lazy loading pattern...",
  entry_type: "other",
  tags: ["documentation"],
});
// Entry #102

link_entries({
  from_entry_id: 102,
  to_entry_id: 101,
  relationship_type: "clarifies"
});
```

**Visualization:**

```mermaid
graph TD
    E101["#101: Implementation"] ==>|implements| E100["#100: Spec"]
    E102["#102: Documentation"] -.->|clarifies| E101
```

---

### Pattern 2: Research → Prototype → Production

**Iterative development:**

```javascript
// 1. Research
create_entry({ content: "Researched lazy loading..." });
// Entry #110

// 2. Prototype
create_entry({ content: "Prototyped lazy import system..." });
// Entry #103

link_entries({
  from_entry_id: 103,
  to_entry_id: 110,
  relationship_type: "evolves_from"
});

// 3. Production
create_entry({ content: "Production-ready lazy loading..." });
// Entry #112

link_entries({
  from_entry_id: 112,
  to_entry_id: 103,
  relationship_type: "evolves_from"
});
```

**Shows evolution:** Research → Prototype → Production

---

### Pattern 3: Bug → Investigation → Fix

**Debugging workflow:**

```javascript
// 1. Bug report
create_entry({ content: "Bug: Database locking..." });
// Entry #120

// 2. Investigation
create_entry({ content: "Investigation: Found nested connections..." });
// Entry #121

link_entries({
  from_entry_id: 121,
  to_entry_id: 120,
  relationship_type: "clarifies"
});

// 3. Fix
create_entry({ content: "Fix: Single connection transactions..." });
// Entry #122

link_entries({
  from_entry_id: 122,
  to_entry_id: 120,
  relationship_type: "implements"
});
```

**Tracks bug resolution:** Report → Investigation → Fix

---

### Pattern 4: Question → Answer

**Knowledge base building:**

```javascript
// 1. Question
create_entry({ content: "How do module imports affect startup time?" });
// Entry #130

// 2. Research
create_entry({ content: "Research findings: Imports execute code..." });
// Entry #131

link_entries({
  from_entry_id: 131,
  to_entry_id: 130,
  relationship_type: "response_to"
});

// 3. Solution
create_entry({ content: "Solution: Use lazy imports..." });
// Entry #132

link_entries({
  from_entry_id: 132,
  to_entry_id: 130,
  relationship_type: "response_to"
});
```

---

## Advanced Relationship Usage

### Multi-Level Relationships

Build complex knowledge graphs with multiple levels:

```javascript
// Sprint goal → Feature spec → Implementation → Tests → Docs
// Each linked with appropriate relationship types
```

**Visualize with depth:**

```javascript
visualize_relationships({
  entry_id: 150, // Sprint goal
  depth: 3, // See full chain
});
```

---

### Tag-Based & Scoped Relationship Discovery

Find all relationships for a specific tag or relationship type (`workspace_id` and `project_number` resolve the active workspace and scope all three graph modes—Mode 1 `entry_id` seed + traversal hops, Mode 2 `tags`, and Mode 3 recent linked entries, including peer endpoints—as well as `source: 'team'` delegation):

```javascript
visualize_relationships({
  tags: ["project-x"],
  relationship_type: "implements",
  project_number: 14,
  workspace_id: "default",
  limit: 50,
});
```

---

### Temporal Relationships

Track how work evolved over time:

```javascript
// Link chronological entries showing evolution
// V1 → V2 → V3 using evolves_from
```

**Query pattern:**

```javascript
search_by_date_range({
  start_date: "2025-10-01",
  end_date: "2025-10-31",
  tags: ["feature-x"],
});

// Then visualize to see evolution
visualize_relationships({
  tags: ["feature-x"],
});
```

---

## Discovering Related Entries

### Related Entries Workflow (`semantic_search` + `link_entries`)

Discover entries semantically related to a specific existing entry using `semantic_search({ entry_id })` and link them with `link_entries`:

```javascript
// 1. Discover semantically related entries by ID
const related = await mj.search.semanticSearch({ entry_id: 42, limit: 5 });

// 2. Link relevant matches
await mj.relationships.linkEntries({
  from_entry_id: 42,
  to_entry_id: related.entries[0].id,
  relationship_type: "references",
});
```

**Output:**

- Semantically similar entries based on Entry #42's embedding

See **[Semantic Search](Semantic-Search)** for details.

---

### Semantic Similarity

Use `semantic_search` to find conceptually related entries:

```javascript
semantic_search({
  query: "performance optimization techniques",
  limit: 5,
});
```

Then link related entries manually:

```javascript
link_entries({
  from_entry_id: found_entry_id,
  to_entry_id: original_entry_id,
  relationship_type: "references"
});
```

---

## Relationship Best Practices

### When to Create Relationships

**DO link entries when:**

- ✅ One implements another
- ✅ One clarifies/explains another
- ✅ One evolved from another
- ✅ Entries are part of same project/feature
- ✅ Clear dependency exists

**DON'T over-link:**

- ❌ Every entry to every other entry
- ❌ Unrelated entries just because they share tags
- ❌ Relationships that don't add meaning

### Choosing Relationship Types

**Use specific types:**

- ✅ `implements` for spec → code
- ✅ `clarifies` for docs → feature
- ✅ `evolves_from` for iterations

**Not generic types:**

- ❌ Everything as `references`
- ❌ Wrong relationship type

### Link as You Go

Create relationships immediately:

```javascript
// Right after creating an entry (or inline via create_entry({ relationships: [...] }))
create_entry({ ... })  // Returns #155
link_entries({
  from_entry_id: 155,
  to_entry_id: 154,
  relationship_type: "implements"
})
```

### Document Complex Relationships

Use the description parameter:

```javascript
link_entries({
  from_entry_id: 42,
  to_entry_id: 40,
  relationship_type: "implements",
  description: "Implements the lazy loading specification with additional error handling and graceful degradation"
});
```

---

## Database Schema

Relationships are stored in the `relationships` table:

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

**Indexes:**

- `idx_relationships_from_to_type` (`UNIQUE` covering index) on `(from_entry_id, to_entry_id, relationship_type)`
- `idx_relationships_to_from_type` (covering index) on `(to_entry_id, from_entry_id, relationship_type)`
- `idx_relationships_created_at` (5-column covering index) on `(created_at DESC, id DESC, from_entry_id, to_entry_id, relationship_type)`
- `idx_relationships_blocked_by` (partial covering index) on `(created_at DESC, id DESC, from_entry_id, to_entry_id) WHERE relationship_type = 'blocked_by'`

**Cascading deletes:**

- Deleting an entry automatically deletes its relationships

---

## Relationship Limits

**No hard limits:**

- Create as many relationships as needed
- Entry can have unlimited incoming/outgoing relationships
- Visualization tools handle large graphs (though rendering may be slow)

**Practical limits:**

- Visualization optimal: 20-30 entries
- Can visualize up to 50+ entries
- Beyond 50: Split into focused graphs

**Data limits:**
See [Schema](Schema) for all entry content, tag, and relationship size constraints.

---

## Troubleshooting

### Can't Create Relationship

**Check:**

- Both entries exist: `get_entry_by_id`
- Entry IDs are correct
- Entries aren't deleted
- Not linking entry to itself

### Relationship Not Showing

**Check:**

- Use `include_relationships: true` in `get_entry_by_id`
- Entries aren't soft-deleted
- Relationship was created successfully

### Too Many Relationships in Graph

**Solution:**

- Reduce depth parameter
- Use tag filtering
- Focus on specific entry
- Create multiple focused graphs

---

## Examples

See **[Examples](Examples)** page for complete workflows using relationships.

**Key examples:**

- Feature Development Lifecycle
- Bug Investigation
- Knowledge Base Building
- Sprint Work Visualization

---

**Related Resources:** `memory://graph` (`memory://graph/{+repo}`), `memory://actions/recent` (`memory://actions/recent/{+repo}`), and `memory://insights/digest`.

**Next:** Learn about [Visualization](Visualization) or explore [Examples](Examples).
