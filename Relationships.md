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
    { target_id: 40, relation_type: "implements" }
  ]
});
```

**With description:**

```javascript
create_entry({
  content: "Docs for lazy loading",
  relationships: [
    { 
      target_id: 42, 
      relation_type: "clarifies",
      description: "Adds detailed documentation for the lazy loading implementation" 
    }
  ]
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
update_entry({
  entry_id: 101, // Blog post
  relationships: [
    { target_id: 98, relation_type: "references" } // Research notes
  ]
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
update_entry({
  entry_id: 42, // Implementation
  relationships: [
    { target_id: 40, relation_type: "implements" } // Specification
  ]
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
update_entry({
  entry_id: 43, // Documentation
  relationships: [
    { target_id: 42, relation_type: "clarifies" } // Implementation
  ]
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
update_entry({
  entry_id: 55, // Version 2
  relationships: [
    { target_id: 42, relation_type: "evolves_from" } // Version 1
  ]
});
```

**Arrow in visualization:** `-->>`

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
update_entry({
  entry_id: 67, // Answer
  relationships: [
    { target_id: 66, relation_type: "response_to" } // Question
  ]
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
update_entry({
  entry_id: 75, // Fix entry
  relationships: [
    { target_id: 70, relation_type: "blocked_by", description: "Database migration blocked deployment" } // Blocker entry
  ]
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
update_entry({
  entry_id: 80, // Resolution entry
  relationships: [
    { target_id: 75, relation_type: "resolved", description: "Connection pool fix resolved the timeout bug" } // Bug/issue entry
  ]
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
update_entry({
  entry_id: 85, // Root cause
  relationships: [
    { target_id: 90, relation_type: "caused", description: "Memory leak in cache layer caused OOM crash" } // Consequence
  ]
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

```
**Entry #42** (technical_achievement)
...

**Relationships:**
  → implements: Entry #40 (Specification...)
  ← clarifies: Entry #43 (Documentation...)
  ← evolves_from: Entry #55 (Version 2...)
```

**Symbols:**

- `→` - Outgoing (from this entry to another)
- `←` - Incoming (from another to this entry)

---

### Visual Graphs

Generate Mermaid diagrams showing relationships:

```javascript
visualize_relationships({
  entry_id: 42,
  depth: 2,
});
```

See **[Visualization](Visualization)** page for complete guide.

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

update_entry({
  entry_id: 101,
  relationships: [
    { target_id: 100, relation_type: "implements" }
  ]
});

// 3. Document the implementation
create_entry({
  content: "Documented lazy loading pattern...",
  entry_type: "other",
  tags: ["documentation"],
});
// Entry #102

update_entry({
  entry_id: 102,
  relationships: [
    { target_id: 101, relation_type: "clarifies" }
  ]
});
```

**Visualization:**

```mermaid
graph TD
    E100["#100: Spec"] --> E101["#101: Implementation"]
    E101 --> E102["#102: Documentation"]

    E101 ==>|implements| E100
    E102 -.->|clarifies| E101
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

update_entry({
  entry_id: 103,
  relationships: [
    { target_id: 110, relation_type: "evolves_from" }
  ]
});

// 3. Production
create_entry({ content: "Production-ready lazy loading..." });
// Entry #112

update_entry({
  entry_id: 112,
  relationships: [
    { target_id: 103, relation_type: "evolves_from" }
  ]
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

update_entry({
  entry_id: 121,
  relationships: [
    { target_id: 120, relation_type: "clarifies" }
  ]
});

// 3. Fix
create_entry({ content: "Fix: Single connection transactions..." });
// Entry #122

update_entry({
  entry_id: 122,
  relationships: [
    { target_id: 120, relation_type: "implements" }
  ]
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

update_entry({
  entry_id: 131,
  relationships: [
    { target_id: 130, relation_type: "response_to" }
  ]
});

// 3. Solution
create_entry({ content: "Solution: Use lazy imports..." });
// Entry #132

update_entry({
  entry_id: 132,
  relationships: [
    { target_id: 130, relation_type: "response_to" }
  ]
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

### Tag-Based Relationship Discovery

Find all relationships for a specific project:

```javascript
visualize_relationships({
  tags: ["project-x"],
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

## Finding Related Entries

### Related Entries Search

Discover entries related to a specific entry using `semantic_search`:

```
semantic_search({ query: "database concurrency" })
```

**Output:**

- Directly linked entries (via relationships)
- Semantically similar entries (via content)
- Entries with shared tags

See **[Prompts Guide](Prompts)** for details.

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
update_entry({
  entry_id: found_entry_id,
  relationships: [
    { target_id: original_entry_id, relation_type: "references" }
  ]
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
// Right after creating an entry
create_entry({ ... })  // Returns #155
update_entry({
  entry_id: 155,
  relationships: [
    { target_id: 154, relation_type: "implements" }
  ]
})
```

### Document Complex Relationships

Use the description parameter:

```javascript
update_entry({
  entry_id: 42,
  relationships: [
    { target_id: 40, relation_type: "implements", description: "Implements the lazy loading specification with additional error handling and graceful degradation" }
  ]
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

- `idx_relationships_from` on `from_entry_id`
- `idx_relationships_to` on `to_entry_id`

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
- **Max Content Length:** 50,000 characters per entry.
- **Max Tag Size:** 100 characters per tag (up to 50 tags per entry).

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

**Next:** Learn about [Visualization](Visualization) or explore [Examples](Examples).
