# Relationship Visualization - Show AI How Work Connects

Generate Mermaid diagrams to visualize knowledge graphs, enabling AI to see how decisions, implementations, and results connect across your project history.

**New in v1.1.3!** 🎨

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

**Output:**

````
🔗 Relationship Graph

**Entries:** 5
**Relationships:** 4
**Root Entry:** #55
**Depth:** 2

```mermaid
graph TD
    E50["#50: Race test alpha<br/>personal_reflection"]
    E51["#51: Race test beta<br/>personal_reflection"]
    E55["#55: Implementing visualization<br/>development_note"]
    E56["#56: Testing the new tool<br/>technical_note"]
    E57["#57: Documentation improvements<br/>enhancement"]

    E50 -->|references| E51
    E56 ==>|implements| E55
    E57 -.->|clarifies| E55
    E55 -->>|evolves_from| E50

    style E50 fill:#FFF3E0
    style E51 fill:#FFF3E0
    style E55 fill:#FFF3E0
    style E56 fill:#FFF3E0
    style E57 fill:#FFF3E0
````

**Legend:**

- Blue nodes: Personal entries
- Orange nodes: Project entries
- `-->` references | `==>` implements/resolved | `-.->` clarifies/caused | `-->>` evolves_from | `--x` blocked_by

````

### Parameters

- `entry_id` (optional, integer): Root entry for visualization
- `tags` (optional, array): Filter entries by tags
- `depth` (optional, integer): Relationship traversal depth 1-3 (default: 2)
- `limit` (optional, integer): Max entries to include (default: 20)

---

## Visualization Modes

### Mode 1: Entry-Centric Graph

Visualize a specific entry and all connected entries.

```javascript
visualize_relationships({
  entry_id: 42,
  depth: 2
})
````

**Use Cases:**

- See how an idea evolved
- Find related work for context
- Understand dependencies
- Trace implementation history

**How It Works:**

- Starts at the specified entry
- Traverses relationships up to `depth` hops
- Includes entries `depth` connections away
- Shows all relationships between included entries

**Depth Examples:**

- `depth: 1` - Only directly connected entries
- `depth: 2` - Entries within 2 hops (friends of friends)
- `depth: 3` - Extended network (3 hops out)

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
- Includes up to `limit` entries
- Shows relationships between tagged entries only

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

- Gets 20 most recent entries with relationships
- Ordered by timestamp (newest first)
- Shows all relationships between these entries

---

## The `memory://graph/recent` Resource

Access a live relationship graph as an MCP resource.

### Discovering Resources

**Discovering Resources:** Call `ListMcpResources()` to discover available resources. Cursor prefixes server names with `user-`:

```javascript
// List all resources (discovers actual server name)
ListMcpResources();

// Fetch using Cursor's prefixed server name
FetchMcpResource({
  server: "user-memory-journal-mcp",
  uri: "memory://graph/recent",
});
```

### Usage

```javascript
// Access the resource URI
memory://graph/recent
```

**Output:** Mermaid diagram of 20 most recent entries with relationships.

**Use Cases:**

- Quick visual overview
- Dashboard display
- Embed in prompts
- Always-updated graph

**Benefits:**

- No parameters needed
- Always shows latest work
- Auto-refreshes when accessed
- Perfect for dashboards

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
    A["Version 2"] -->|evolves from| B["Version 1"]
```

---

## Node Styling

Entries are color-coded in the visualization:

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
#42: Implemented lazy loading for ML de...
technical_achievement
```

---

## Complete Example Workflow

### 1. Create Related Entries

```javascript
// Create a feature spec
create_entry({
  content:
    "Specification for lazy loading ML dependencies to improve startup time from 14s to <3s",
  entry_type: "development_note",
  tags: ["performance", "ml", "optimization"],
  is_personal: false,
});
// Returns: Entry #40

// Implement the feature
create_entry({
  content:
    "Implemented lazy loading for ML dependencies. Achieved 2-3s startup time!",
  entry_type: "technical_achievement",
  tags: ["performance", "ml", "optimization"],
  significance_type: "technical_breakthrough",
  is_personal: false,
});
// Returns: Entry #42

// Add documentation
create_entry({
  content:
    "Documented the lazy loading pattern and added usage examples to the README",
  entry_type: "enhancement",
  tags: ["documentation", "optimization"],
  is_personal: false,
});
// Returns: Entry #43
```

### 2. Link the Entries

```javascript
// Link implementation to spec
link_entries({
  from_entry_id: 42,
  to_entry_id: 40,
  relationship_type: "implements",
});

// Link documentation to implementation
link_entries({
  from_entry_id: 43,
  to_entry_id: 42,
  relationship_type: "clarifies",
});
```

### 3. Visualize the Knowledge Graph

```javascript
visualize_relationships({
  entry_id: 42,
  depth: 2,
});
```

**Result:**

```mermaid
graph TD
    E40["#40: Specification for lazy loading ML...<br/>development_note"]
    E42["#42: Implemented lazy loading for ML d...<br/>technical_achievement"]
    E43["#43: Documented the lazy loading patte...<br/>enhancement"]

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

### Performance Considerations

**Graph Generation Speed:**

- Entry-centric: Fast (recursive CTE query)
- Tag-based: Fast (indexed tag lookup)
- Recent: Fast (sorted by timestamp)

**Rendering:**

- Mermaid rendering happens client-side
- Large graphs (50+ nodes) may be slow to render
- Consider splitting into multiple focused graphs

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
- Link entries with `link_entries`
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

## The `memory://graph/actions` Resource

**Added in v2.1.0!** Generate a Mermaid diagram showing your CI/CD narrative - the flow from commits through workflow runs, failures, investigation entries, fix commits, and deployments.

### What It Shows

The Actions Visual Graph creates a narrative flow visualization:

```
Commit → Workflow Run → Failure → Investigation Entry → Fix Commit → Success → Deployment
```

**Node Types:**

- **Commits** (hexagon) - Git commits that triggered workflows
- **Pull Requests** (stadium) - PRs associated with workflow runs
- **Workflow Runs** (rectangle) - GitHub Actions runs with status icons (✅/❌/🔄)
- **Failed Jobs** (parallelogram) - Individual failed jobs within runs
- **Journal Entries** (rectangle) - Investigation/debugging entries linked to workflows
- **Deployments** (stadium) - Successful deployment workflow runs

### Usage

**Discovering the Resource:**

```javascript
// List resources to discover server name
ListMcpResources();

// Fetch the actions graph
FetchMcpResource({
  server: "user-memory-journal-mcp",
  uri: "memory://graph/actions",
});
```

### Query Parameters

Filter the graph with optional query parameters:

```javascript
// Filter by branch
memory://graph/actions?branch=main

// Filter by workflow name
memory://graph/actions?workflow=CI

// Limit number of runs (default: 15)
memory://graph/actions?limit=20

// Combine filters
memory://graph/actions?branch=main&workflow=CI&limit=10
```

### Example Output

```mermaid
graph LR
    %% Actions Visual Graph - CI/CD Narrative

    %% Commits
    C_abc1234{{abc1234<br/>main}}
    C_def5678{{def5678<br/>feature}}

    %% Pull Requests
    PR_42(["PR #42: Add new feature"])

    %% Workflow Runs
    WR_1["✅ CI - Build"]
    WR_2["❌ CI - Build"]
    WR_3["✅ Deploy"]

    %% Failed Jobs
    J_100[/"test job<br/>Step: Run tests"/]

    %% Investigation Entries
    E_55["📝 #55: Investigating test failure<br/>debug_session"]

    %% Deployments
    D_3(["🚀 Deploy"])

    %% Connections
    C_abc1234 --> WR_2
    C_def5678 --> WR_1
    PR_42 --> WR_2
    WR_2 -->|failure| J_100
    J_100 -.->|investigates| E_55
    E_55 ==>|fixes| C_def5678
    WR_1 -->|deploys| D_3

    %% Styling
    style C_abc1234 fill:#E8F5E9
    style C_def5678 fill:#E8F5E9
    style PR_42 fill:#E1BEE7
    style WR_1 fill:#C8E6C9
    style WR_2 fill:#FFCDD2
    style WR_3 fill:#C8E6C9
    style J_100 fill:#EF9A9A
    style E_55 fill:#BBDEFB
    style D_3 fill:#B2DFDB
```

### Edge Types

| Edge         | Symbol | Meaning                         |
| ------------ | ------ | ------------------------------- | --- | ---------------------------------- |
| triggers     | `-->`  | Commit/PR triggers workflow run |
| failure      | `-->   | failure                         | `   | Workflow run has failed job        |
| investigates | `-.->  | investigates                    | `   | Entry investigates failure         |
| fixes        | `==>   | fixes                           | `   | Entry leads to fix commit          |
| deploys      | `-->   | deploys                         | `   | Successful run triggers deployment |

### Color Legend

| Node Type       | Color                 | Description             |
| --------------- | --------------------- | ----------------------- |
| Commits         | Light green (#E8F5E9) | Git commits             |
| Successful runs | Green (#C8E6C9)       | Completed with success  |
| Failed runs     | Red (#FFCDD2)         | Completed with failure  |
| Pending runs    | Yellow (#FFF9C4)      | In progress/queued      |
| Failed jobs     | Dark red (#EF9A9A)    | Individual job failures |
| Journal entries | Blue (#BBDEFB)        | Investigation entries   |
| Deployments     | Teal (#B2DFDB)        | Deploy/release runs     |
| Pull Requests   | Purple (#E1BEE7)      | Associated PRs          |

### Use Cases

**CI/CD Debugging:**

```javascript
// See why CI failed on a branch
FetchMcpResource({
  server: "user-memory-journal-mcp",
  uri: "memory://graph/actions?branch=feature-x",
});
```

**Deployment Tracking:**

```javascript
// Track deployment workflow history
FetchMcpResource({
  server: "user-memory-journal-mcp",
  uri: "memory://graph/actions?workflow=Deploy",
});
```

**Incident Investigation:**

- Visualize failure patterns
- See investigation entries linked to failures
- Trace fix commits that resolved issues

---

## Future Enhancements

Planned improvements to visualization:

- **Interactive graphs** - Click nodes to explore
- **Timeline view** - Chronological relationship view
- **Cluster visualization** - Group by tags or projects
- **Export formats** - SVG, PNG, PDF
- **Custom styling** - User-defined colors and shapes
- **Filter controls** - Interactive filtering

---

**Next:** Explore [Examples](Examples) or learn about [Entry Relationships](Relationships).
