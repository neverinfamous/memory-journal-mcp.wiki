# Relationship Visualization - Show AI How Work Connects

> [!IMPORTANT]
> **Value Proposition:** Transform complex project histories into intuitive, visual knowledge graphs. Empower AI agents and users to instantly grasp intricate relationships, causal networks, and architectural evolution at a glance.

Unlock a new dimension of context. Visual knowledge graphs empower AI agents not just to read history, but to instantly *see* the structural dependencies of your entire project ecosystem, accelerating onboarding and deeply contextualizing architectural decisions.

---

## Overview

The visualization feature creates **visual knowledge graphs** showing how your work connects. These diagrams help AI understand:

- **Decision chains** - How architectural choices led to implementations
- **Evolution paths** - How features evolved from initial design to final form
- **Dependency networks** - What work depends on what other work
- **Context relationships** - How different project areas relate

**Why Visualization Matters for AI Context:**

When AI can **see** the relationships between entries (not just read them), it gains deeper understanding of:

- **Causality** - What decision led to what implementation
- **Sequence** - What order work happened in
- **Scope** - How much of the project a decision affects

**Diagrams render in:** GitHub, Obsidian, Markdown viewers, MCP clients with Mermaid support

---

## The `visualize_relationships` Tool

Generate relationship graphs with flexible filtering and depth control.

### Basic Usage

**Visualize a specific entry:**

```javascript
visualize_relationships({
  entry_id: 55,
  depth: 2,
});
```

**Output (`VisualizationOutputSchema`):**

```json
{
  "entry_count": 5,
  "relationship_count": 4,
  "root_entry": 55,
  "depth": 2,
  "mermaid": "```mermaid\ngraph TD\n    E50[\"#50: Race test alpha<br/>personal_reflection\"]\n    E51[\"#51: Race test beta<br/>personal_reflection\"]\n    E55[\"#55: Implementing visualization<br/>feature_implementati\"]\n    E56[\"#56: Testing the new tool<br/>research\"]\n    E57[\"#57: Documentation improvements<br/>learning\"]\n\n    E50 -->|references| E51\n    E56 ==>|implements| E55\n    E57 -.->|clarifies| E55\n    E55 -->|evolves_from| E50\n\n    style E50 fill:#FFF3E0\n    style E51 fill:#FFF3E0\n    style E55 fill:#FFF3E0\n    style E56 fill:#FFF3E0\n    style E57 fill:#FFF3E0\n```",
  "nodes": [
    {
      "id": 55,
      "label": "Node 55",
      "group": "feature_implementation",
      "metadata": {
        "content": "Implementing visualization...",
        "is_personal": false
      }
    }
  ],
  "edges": [
    { "from": 50, "to": 51, "type": "references" },
    { "from": 56, "to": 55, "type": "implements" },
    { "from": 57, "to": 55, "type": "clarifies" },
    { "from": 55, "to": 50, "type": "evolves_from" }
  ]
}
```

### Parameters

- `entry_id` (optional, integer): Root entry for visualization (alias: `id`)
- `tags` (optional, array): Filter entries by tags (aliases: `q`, `text`, `message`, `description`)
- `relationship_type` (optional, string): Filter by relationship type (aliases: `type`, `rel` → `relationship_type`)
- `depth` (optional, integer): Relationship traversal depth 1-3 (default: 2; alias: `path`)
- `limit` (optional, integer): Max entries to include (default: 20, max: 500; alias: `keep`)
- `include_content` (optional, boolean): Include full entry content in `nodes[].metadata.content` (default: `false`; when `false`, content is compacted to a 120-character preview)
- `format` (optional, string): Output shape (`'mermaid' | 'edges' | 'both'`, default: `'both'`)
- `source` (optional, string): `'personal'` (default) or `'team'`
- `project_number` (optional, integer): Resolves workspace scope and filters by GitHub Project number across all three modes (Mode 1 `entry_id` seed, traversal hops, and result selection; Mode 2 `tags` and peer endpoints when `relationship_type` is set; Mode 3 recent linked entries and peer endpoints), as well as `source: 'team'` delegation
- `workspace_id` (optional, string): Scopes graph queries across all three modes (Mode 1 `entry_id` seed, traversal hops, and result selection; Mode 2 `tags` and peer endpoints when `relationship_type` is set; Mode 3 recent linked entries and peer endpoints) and `source: 'team'` delegation (`'*'` disables workspace filtering on personal queries)

---

## Visualization Modes

### Mode 1: Entry-Centric Graph

Visualize a specific entry and all connected entries.

```javascript
visualize_relationships({
  entry_id: 42,
  depth: 2
})
```

**Use Cases:**

- See how an idea evolved
- Find related work for context
- Understand dependencies
- Trace implementation history

**How It Works:**

- Starts at the specified entry (validating workspace ownership of the root `entry_id` when `workspace_id` or `project_number` is supplied)
- Traverses relationships up to `depth` hops using an $O(V + E)$ single-visit batched frontier BFS (`src/database/sqlite-adapter/insights/connected-graph-bfs.ts`) over covering `idx_relationships_from_to_type` and `idx_relationships_to_from_type` indexes
- Applies optional `tags` filtering post-BFS so 2-hop tagged entries remain reachable across untagged 1-hop bridge nodes (and exits early at hop boundaries once `visited.size >= limit` when `tags` is omitted)
- Shows all relationships between included entries

**Depth Examples:**

- `depth: 1` - Only directly connected entries
- `depth: 2` - Entries within 2 hops (friends of friends)
- `depth: 3` - Extended network (3 hops out)

> [!TIP]
> **Team Relationship Visualization (`team_visualize_relationships`):** For shared team databases, `team_visualize_relationships` accepts `entry_id`, `tag` (single tag string), `relationship_type` (pre-hop & edge filter, supporting all 9 legacy value aliases), `depth` (`1`–`5`, default: `2`), `limit` (`1`–`500`, values `> 500` clamp to `500`, defaulting to `20` on `entry_id`, `50` on `tag`, and `20` recent), `include_content` (default: `true`; pass `false` for compact `#<id>` labels), `format` (`'mermaid' | 'edges' | 'both'`, default: `'both'`), `workspace_id` (`'*'` rejected), and `project_number` (required for cross-tenant isolation—pass explicitly or resolve via registered `workspace_id` / `DEFAULT_PROJECT_NUMBER`; fails closed with `VALIDATION_ERROR` if unresolved). It does not color nodes, and returns a raw `graph LR` Mermaid string (without markdown code fences), lowercase `e<id>["#<id>: <content preview>"]` nodes, and typed relationship arrows (`==>`, `-.->`, `--x`, `<-->`, `-->` via `TEAM_MERMAID_REL_SYMBOLS`) in `{ success, mermaid?, nodeCount, edgeCount, nodes?, edges? }`. For terminal workflows, you can also run `memory-journal-mcp visualize [--out <path>] [--team]` from the CLI.

---

### Mode 2: Tag-Based Graph

Visualize all entries with specific tags and their relationships.

```javascript
visualize_relationships({
  tags: ["visualization", "relationships"],
  limit: 20,
});
```

**Use Cases:**

- See all work on a feature
- Visualize project components
- Track tagged initiatives
- Review sprint work

**How It Works:**

- Finds all entries with ANY of the specified tags
- Includes up to `limit` matched entries
- Renders relationships where both `from_entry_id` and `to_entry_id` are within the matched entry set

---

### Mode 3: Recent Activity Graph

Visualize recent entries that have relationships (no parameters).

```javascript
visualize_relationships();
```

**Use Cases:**

- Quick overview of recent work
- See current project structure
- Identify active areas
- Default exploration

**How It Works:**

- Gets `limit` (default: 20) most recent entries that have relationships
- Ordered by entry ID descending (`ORDER BY mj.id DESC`, newest entries first)
- Renders relationships where both `from_entry_id` and `to_entry_id` are within those matched entries

---

## Relationship Types & Arrows

The visualization uses different arrow styles for different relationship types:

| Type           | Arrow  | Meaning             | Example                    |
| -------------- | ------ | ------------------- | -------------------------- |
| `references`   | `-->`  | General connection  | Blog post → research notes |
| `implements`   | `==>`  | Implementation      | Code → specification       |
| `clarifies`    | `-.->` | Explanation         | Docs → complex feature     |
| `evolves_from` | `-->`  | Iteration           | V2 → V1                    |
| `response_to`  | `<-->` | Reply               | Answer → question          |
| `blocked_by`   | `--x`  | Blocked by (causal) | Fix → blocker              |
| `resolved`     | `==>`  | Resolved (causal)   | Fix → bug                  |
| `caused`       | `-.->` | Caused (causal)     | Root cause → consequence   |

### Visual Examples

**References (solid arrow):**

```mermaid
graph LR
    A["Blog Post"] --> B["Research"]
```

**Implements (thick arrow):**

```mermaid
graph LR
    A["Implementation"] ==> B["Specification"]
```

**Clarifies (dotted arrow):**

```mermaid
graph LR
    A["Documentation"] -.-> B["Feature"]
```

**Evolves From (solid arrow with label):**

```mermaid
graph LR
    A["Version 2"] -->|evolves_from| B["Version 1"]
```

---

## Node Styling

Personal `visualize_relationships` color-codes entries. `team_visualize_relationships` does not color nodes.

**Personal Entries (Blue):**

- Fill color: `#E3F2FD` (light blue)
- Examples: reflections, learning notes, personal thoughts

**Project Entries (Orange):**

- Fill color: `#FFF3E0` (light orange)
- Examples: technical work, milestones, development notes

**Node Content:**

- Entry ID number
- First 40 characters of content
- Entry type

Example node:

```
#42: Implemented lazy loading for ML…
technical_achievemen
```

---

## Complete Example Workflow

### 1. Create and Link Entries (All at once!)

```javascript
// Create a feature spec
create_entry({
  content:
    "Specification for lazy loading ML dependencies to improve startup time from 14s to <3s",
  entry_type: "planning",
  tags: ["performance", "ml", "optimization"],
  is_personal: false,
  workspace_id: "my-app",
  project_number: 1,
  impact_score: 0.6,
  trust_score: 0.9,
  validation_status: "passed",
});
// Returns: Entry #40

// Implement the feature and link it to the spec
create_entry({
  content:
    "Implemented lazy loading for ML dependencies. Achieved 2-3s startup time!",
  entry_type: "technical_achievement",
  tags: ["performance", "ml", "optimization"],
  significance_type: "breakthrough",
  is_personal: false,
  workspace_id: "my-app",
  project_number: 1,
  impact_score: 0.8,
  trust_score: 1.0,
  validation_status: "passed",
  relationships: [
    { targetId: 40, relationType: "implements" }
  ]
});
// Returns: Entry #42

// Add documentation and link it to the implementation
create_entry({
  content:
    "Documented the lazy loading pattern and added usage examples to the README",
  entry_type: "other",
  tags: ["documentation", "optimization"],
  is_personal: false,
  workspace_id: "my-app",
  project_number: 1,
  impact_score: 0.3,
  trust_score: 1.0,
  validation_status: "passed",
  relationships: [
    { targetId: 42, relationType: "clarifies" }
  ]
});
// Returns: Entry #43
```

### 2. Visualize the Knowledge Graph

```javascript
visualize_relationships({
  entry_id: 42,
  depth: 2,
});
```

**Result:**

```mermaid
graph TD
    E40["#40: Specification for lazy loading ML…<br/>planning"]
    E42["#42: Implemented lazy loading for ML…<br/>technical_achievemen"]
    E43["#43: Documented the lazy loading pattern and…<br/>other"]

    E42 ==>|implements| E40
    E43 -.->|clarifies| E42

    style E40 fill:#FFF3E0
    style E42 fill:#FFF3E0
    style E43 fill:#FFF3E0
```

---

## Advanced Use Cases

### Sprint Retrospective Visualization

```javascript
// Visualize all sprint work
visualize_relationships({
  tags: ["sprint-15", "performance"],
  limit: 30,
});
```

### Feature Evolution Timeline

```javascript
// See how a feature evolved
visualize_relationships({
  entry_id: 1, // Original feature request
  depth: 3, // See full evolution chain
});
```

### Project Architecture Map

```javascript
// Visualize project components
visualize_relationships({
  tags: ["architecture", "core-feature"],
  limit: 50,
});
```

### Bug Investigation Graph

```javascript
// Trace bug from report to fix
visualize_relationships({
  entry_id: 87, // Bug report entry
  depth: 2, // See investigation and fix
});
```

---

## Tips & Best Practices

### Creating Good Visualizations

**1. Use Meaningful Relationships**

- Link related entries as you create them
- Use specific relationship types (not just `references`)
- Add descriptions to complex relationships

**2. Consistent Tagging**

- Use consistent tags for related work
- Tag by project, feature, or sprint
- Makes tag-based visualization powerful

**3. Appropriate Depth**

- `depth: 1` - Direct connections only
- `depth: 2` - Good balance (default)
- `depth: 3` - Comprehensive but can be large

**4. Limit Size**

- Default limit: 20 entries (good for most cases)
- Increase for comprehensive project views
- Decrease for focused feature views

**5. Data Limits**
See [Schema](Schema) for all size and length constraints.

### Performance Considerations

**Graph Generation Speed:**

- Entry-centric: Fast ($O(V + E)$ single-visit batched frontier BFS over covering relationship indexes)
- Tag-based: Fast (indexed tag lookup)
- Recent: Fast (sorted by entry ID descending, `ORDER BY mj.id DESC`)

**Rendering:**

- Mermaid rendering happens client-side
- Large graphs (50+ nodes) may be slow to render
- Consider splitting into multiple focused graphs

---

## CLI Visualization & Graph Metrics in Resources

### CLI Graph Export (`memory-journal-mcp visualize`)

You can generate and export a fenced Mermaid relationship diagram (`depth: 3`, `limit: 200`, printed to `stdout` when `--out` is omitted) directly from the command line using `memory-journal-mcp visualize [--out <path>] [--team]`. Unlike the MCP `team_visualize_relationships` tool (which returns a raw `graph LR` string without markdown code fences and lowercase `e<id>` nodes with typed relationship arrows), the CLI `memory-journal-mcp visualize --team` command runs the full `db.visualizeRelationships({ depth: 3, limit: 200 })` (`graph TD`, entry-type color styling) engine against the team database:

```bash
memory-journal-mcp visualize --out ./graph.md
memory-journal-mcp visualize --team --out ./team-graph.md
```

### Related Resources & Graph Hub Metrics

- **`memory://briefing` (`memory://briefing/{+repo}`):** Includes 14-day graph pivot metrics (or legacy orphan ratio alerts recommending `optimize-journal` when `--no-briefing-graph` is set and >20% of active entries have 0 relationships (orphans)).
- **`memory://graph` (`memory://graph/{+repo}`):** Compact relationship neighborhood graph resource (`?days=1-90&limit=1-100`) linked directly from `memory://briefing`.
- **`memory://actions/recent` (`memory://actions/recent/{+repo}`):** Provides recent GitHub Actions workflow runs and linked CI failure entries.
- **`memory://kanban/{project_number}` (`memory://kanban/{+repo}/{project_number}`):** Provides structured JSON board state for GitHub Projects v2 Kanban boards.

---

## Viewing Mermaid Diagrams

### GitHub

Mermaid renders automatically in:

- README files
- Wiki pages
- Issues and PRs
- Gists

Just paste the Mermaid code block!

### Obsidian

Obsidian has built-in Mermaid support:

1. Paste the Mermaid code block
2. Switch to preview mode
3. Diagram renders automatically

### Cursor/Claude

Copy the Mermaid output and ask:

```
"Can you render this Mermaid diagram?"
```

### Online Viewers

- [Mermaid Live Editor](https://mermaid.live/)
- [Mermaid Chart](https://www.mermaidchart.com/)

---

## Integration Examples

### Export for Documentation

```javascript
// Generate graph for project README
visualize_relationships({
  tags: ["core-feature"],
  limit: 15,
});

// Copy Mermaid output to README.md
```

### Sprint Demo Preparation

```javascript
// Show sprint work visually
visualize_relationships({
  tags: ["sprint-15"],
  limit: 20,
});

// Present the graph in retrospective
```

### Onboarding New Team Members

```javascript
// Show project structure
visualize_relationships({
  tags: ["architecture", "getting-started"],
  limit: 25,
});

// Include in onboarding docs
```

---

## Troubleshooting

### Empty Graph

**Problem:** No relationships shown.
**Solution:**

- Create entries first
- Link entries using the `relationships` array when creating them or via the `link_entries` (`mj.relationships.linkEntries`) tool (and prune erroneous edges via `unlink_entries` / `mj.relationships.unlinkEntries`)
- Check entries aren't deleted

### Too Many Nodes

**Problem:** Graph is overwhelming.
**Solution:**

- Reduce `depth` parameter
- Lower `limit` parameter
- Use more specific tags
- Focus on specific entry

### Missing Relationships

**Problem:** Expected relationships not shown.
**Solution:**

- Verify relationships exist (`get_entry_by_id`)
- Check entry IDs are correct
- Ensure entries aren't deleted

### Won't Render

**Problem:** Mermaid syntax error.
**Solution:**

- Copy exact output from tool
- Check for special characters in content
- Try in Mermaid Live Editor first

---

**Next:** Explore [Examples](Examples) or learn about [Entry Relationships](Relationships).
