# Examples & Tutorials

Real-world usage patterns and complete workflows for Memory Journal MCP Server.

---

## Daily Development Workflow

### Morning: Start Your Day

**1. Review yesterday's work:**
```
/prepare-standup days_back:1
```

**2. Check recent context:**
```javascript
get_recent_entries({ limit: 5, is_personal: false })
```

**3. Get project state:**
```
/get-context-bundle
```

### During the Day: Log Your Work

**Log a bug fix:**
```javascript
create_entry({
  content: "Fixed memory leak in connection pool. Root cause: unclosed connections in error handling path. Added proper cleanup in finally blocks.",
  entry_type: "bug_fix",
  tags: ["database", "memory-leak", "bug-fix"],
  is_personal: false
})
```

**Document a technical decision:**
```javascript
create_entry({
  content: "Decided to use lazy loading for ML dependencies instead of optional imports. Rationale: Better UX (instant startup), graceful degradation, no code duplication.",
  entry_type: "development_note",
  tags: ["architecture", "performance", "decision"],
  is_personal: false
})
```

**Celebrate a breakthrough:**
```javascript
create_entry({
  content: "Achieved 10x startup performance improvement! Lazy loading reduced init time from 14s to 2-3s. Users will love this.",
  entry_type: "technical_achievement",
  tags: ["performance", "optimization", "ml"],
  significance_type: "technical_breakthrough",
  is_personal: false
})
```

### End of Day: Reflect and Plan

**Quick reflection:**
```javascript
create_entry({
  content: "Productive day focusing on performance. Learned that import timing matters more than I thought. Will apply this pattern to other modules.",
  entry_type: "personal_reflection",
  tags: ["reflection", "learning", "performance"],
  is_personal: true
})
```

**Check your progress:**
```
/weekly-digest week_offset:0
```

---

## Sprint Workflow

### Sprint Planning

**Document sprint goals:**
```javascript
create_entry({
  content: "Sprint 15 Goals: (1) Implement relationship visualization, (2) Fix database locking issues, (3) Add export functionality. Target: 2 weeks.",
  entry_type: "milestone",
  tags: ["sprint-15", "planning", "goals"],
  is_personal: false
})
```

**Link to previous sprint:**
```javascript
link_entries({
  from_entry_id: 55,  // Current sprint goals
  to_entry_id: 48,    // Previous sprint
  relationship_type: "evolves_from"
})
```

### During Sprint: Track Progress

**Day 1-3: Initial work:**
```javascript
create_entry({
  content: "Started implementing relationship visualization. Researched Mermaid diagram syntax and tested with sample data.",
  entry_type: "development_note",
  tags: ["sprint-15", "visualization", "research"],
  is_personal: false
})
```

**Mid-sprint: Link related work:**
```javascript
create_entry({
  content: "Implemented visualize_relationships tool with depth control and tag filtering. Generates Mermaid diagrams successfully.",
  entry_type: "technical_achievement",
  tags: ["sprint-15", "visualization", "complete"],
  is_personal: false
})

// Link implementation to research
link_entries({
  from_entry_id: 57,
  to_entry_id: 56,
  relationship_type: "implements"
})
```

**Sprint end: Visualize the work:**
```javascript
visualize_relationships({
  tags: ["sprint-15"],
  limit: 30
})
```

### Sprint Retrospective

**Generate retro:**
```
/prepare-retro sprint_start:2025-10-01 sprint_end:2025-10-14
```

**Analyze the period:**
```
/analyze-period start_date:2025-10-01 end_date:2025-10-14
```

---

## Feature Development Lifecycle

### 1. Feature Request/Planning

```javascript
create_entry({
  content: "Feature Request: Add visual relationship mapping to help users understand how their entries connect. Should support different relationship types and depth control.",
  entry_type: "development_note",
  tags: ["feature-request", "visualization", "planning"],
  is_personal: false
})
// Entry #50
```

### 2. Research & Investigation

```javascript
create_entry({
  content: "Researched Mermaid diagram syntax. Supports multiple graph types (flowchart, sequence, etc.). Flowchart with TD (top-down) orientation looks best for our use case.",
  entry_type: "development_note",
  tags: ["visualization", "research", "mermaid"],
  is_personal: false
})
// Entry #51

link_entries({
  from_entry_id: 51,
  to_entry_id: 50,
  relationship_type: "response_to"
})
```

### 3. Implementation

```javascript
create_entry({
  content: "Implemented visualize_relationships tool. Supports entry-centric, tag-based, and recent activity modes. Uses recursive CTE for depth traversal.",
  entry_type: "technical_achievement",
  tags: ["visualization", "implementation", "sql"],
  significance_type: "technical_breakthrough",
  is_personal: false
})
// Entry #52

link_entries({
  from_entry_id: 52,
  to_entry_id: 50,
  relationship_type: "implements"
})
```

### 4. Testing & Refinement

```javascript
create_entry({
  content: "Tested visualization with complex graphs (50+ entries). Works well but needs optimization for large datasets. Added limit parameter.",
  entry_type: "development_note",
  tags: ["visualization", "testing", "optimization"],
  is_personal: false
})
// Entry #53

link_entries({
  from_entry_id: 53,
  to_entry_id: 52,
  relationship_type: "clarifies"
})
```

### 5. Documentation

```javascript
create_entry({
  content: "Created comprehensive visualization guide in wiki. Includes examples, relationship types, and troubleshooting. Added Mermaid diagram samples.",
  entry_type: "enhancement",
  tags: ["visualization", "documentation", "wiki"],
  is_personal: false
})
// Entry #54

link_entries({
  from_entry_id: 54,
  to_entry_id: 52,
  relationship_type: "clarifies"
})
```

### 6. Visualize the Complete Feature

```javascript
visualize_relationships({
  entry_id: 50,
  depth: 3
})
```

**Result:** See the entire feature development timeline from request to documentation!

---

## Knowledge Management

### Building a Knowledge Base

**Capture learning:**
```javascript
create_entry({
  content: "Learned that Python imports execute code at import time. This explains why heavy ML imports slow startup. Solution: lazy imports with importlib.",
  entry_type: "personal_reflection",
  tags: ["learning", "python", "imports", "performance"],
  is_personal: true
})
```

**Document patterns:**
```javascript
create_entry({
  content: "Pattern: Lazy Loading with Importlib\n\n1. Check module availability without importing\n2. Import only on first use\n3. Cache imported module globally\n4. Handle import errors gracefully",
  entry_type: "development_note",
  tags: ["pattern", "python", "performance", "best-practice"],
  is_personal: false
})
```

**Connect related concepts:**
```javascript
link_entries({
  from_entry_id: 60,  // Pattern entry
  to_entry_id: 59,    // Learning entry
  relationship_type: "evolves_from"
})
```

### Finding Related Knowledge

**Search semantically:**
```javascript
semantic_search({
  query: "improving application startup performance",
  limit: 5
})
```

**Find related to a specific entry:**
```
/find-related entry_id:59
```

**Visualize knowledge connections:**
```javascript
visualize_relationships({
  tags: ["learning", "pattern"],
  limit: 20
})
```

---

## Performance Review Preparation

### Quarterly Review

**1. Get statistics:**
```javascript
get_statistics({
  start_date: "2025-07-01",
  end_date: "2025-09-30",
  group_by: "month"
})
```

**2. Track milestones:**
```
/goal-tracker
```

**3. Analyze period:**
```
/analyze-period start_date:2025-07-01 end_date:2025-09-30
```

**4. Export for review:**
```javascript
export_entries({
  format: "markdown",
  start_date: "2025-07-01",
  end_date: "2025-09-30",
  tags: ["milestone", "technical-breakthrough"]
})
```

**5. Visualize major achievements:**
```javascript
visualize_relationships({
  tags: ["milestone", "breakthrough"],
  limit: 30
})
```

---

## Team Collaboration

### Sharing Context

**Prepare context bundle:**
```
/get-context-bundle
```

**Export recent work:**
```javascript
export_entries({
  format: "markdown",
  start_date: "2025-10-01",
  tags: ["sprint-15"],
  entry_types: ["technical_achievement", "milestone"]
})
```

**Share knowledge graph:**
```javascript
visualize_relationships({
  tags: ["sprint-15"],
  limit: 25
})
// Copy Mermaid output to team docs
```

### Code Review Preparation

**Document changes:**
```javascript
create_entry({
  content: "PR #123: Implemented lazy loading for ML dependencies. Key changes: (1) Deferred imports, (2) Lazy init on first use, (3) Error handling. Performance: 10x improvement.",
  entry_type: "development_note",
  tags: ["pr-123", "performance", "code-review"],
  is_personal: false
})
```

**Link to related work:**
```javascript
link_entries({
  from_entry_id: 65,  // PR entry
  to_entry_id: 42,    // Original implementation
  relationship_type: "clarifies"
})
```

---

## Debugging & Problem Solving

### Bug Investigation

**1. Log the bug:**
```javascript
create_entry({
  content: "Bug: Database locking errors during concurrent tag updates. Users report intermittent 'database is locked' errors.",
  entry_type: "bug_fix",
  tags: ["bug", "database", "concurrency"],
  is_personal: false
})
// Entry #70
```

**2. Investigation notes:**
```javascript
create_entry({
  content: "Investigation: Found nested database connections in update_entry. auto_create_tags opens new connection while one is already open. WAL mode can't handle this.",
  entry_type: "development_note",
  tags: ["bug", "database", "investigation"],
  is_personal: false
})
// Entry #71

link_entries({
  from_entry_id: 71,
  to_entry_id: 70,
  relationship_type: "clarifies"
})
```

**3. Solution:**
```javascript
create_entry({
  content: "Fix: Modified update_entry to create tags inline using same connection. Removed nested connection. Tested with concurrent updates - no more locks!",
  entry_type: "bug_fix",
  tags: ["bug", "database", "fix", "concurrency"],
  is_personal: false
})
// Entry #72

link_entries({
  from_entry_id: 72,
  to_entry_id: 70,
  relationship_type: "implements"
})
```

**4. Visualize the investigation:**
```javascript
visualize_relationships({
  entry_id: 70,
  depth: 2
})
```

**Result:** See the complete bug journey from report to fix!

---

## Personal Growth Tracking

### Learning Journey

**Document learning:**
```javascript
create_entry({
  content: "Started learning about SQLite WAL mode. Discovered it allows concurrent reads but only one writer. This explains our locking issues!",
  entry_type: "personal_reflection",
  tags: ["learning", "database", "sqlite", "concurrency"],
  is_personal: true
})
```

**Track progress:**
```javascript
create_entry({
  content: "Milestone: Successfully diagnosed and fixed complex concurrency bug. Learned about WAL mode, connection pooling, and thread safety.",
  entry_type: "milestone",
  tags: ["learning", "achievement", "database"],
  significance_type: "identity_development",
  is_personal: true
})
```

**Reflect weekly:**
```
/weekly-digest week_offset:0
```

**Monthly review:**
```
/analyze-period start_date:2025-10-01 end_date:2025-10-31 focus_area:learning
```

---

## Common Patterns

### Pattern 1: Spec → Implementation → Documentation

```javascript
// 1. Specification
create_entry({
  content: "Spec: Lazy loading system...",
  entry_type: "development_note",
  tags: ["spec"]
})
// Entry #100

// 2. Implementation
create_entry({
  content: "Implemented lazy loading...",
  entry_type: "technical_achievement",
  tags: ["implementation"]
})
// Entry #101

link_entries({
  from_entry_id: 101,
  to_entry_id: 100,
  relationship_type: "implements"
})

// 3. Documentation
create_entry({
  content: "Documented lazy loading pattern...",
  entry_type: "enhancement",
  tags: ["documentation"]
})
// Entry #102

link_entries({
  from_entry_id: 102,
  to_entry_id: 101,
  relationship_type: "clarifies"
})

// Visualize the flow
visualize_relationships({ entry_id: 100, depth: 2 })
```

### Pattern 2: Bug → Investigation → Fix → Verification

```javascript
// 1. Bug report
create_entry({
  content: "Bug: Slow startup...",
  entry_type: "bug_fix",
  tags: ["bug"]
})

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

---

## Tips & Tricks

### Effective Tagging

**Good tags:**
```javascript
tags: ["performance", "bug-fix", "api-design"]  ✅
tags: ["sprint-15", "optimization", "ml"]       ✅
```

**Poor tags:**
```javascript
tags: ["fix", "update", "change"]               ❌ Too generic
tags: ["PerformanceOptimization"]               ❌ Use hyphens
tags: ["work", "code", "stuff"]                 ❌ Not descriptive
```

### Link as You Go

Don't wait to link related entries:
```javascript
// Link immediately after creating
create_entry({ ... })  // Returns #105
link_entries({ from_entry_id: 105, to_entry_id: 104, ... })
```

### Use Significance Types

Mark important entries:
```javascript
significance_type: "technical_breakthrough"  // Major win
significance_type: "milestone"               // Project milestone
significance_type: "major_breakthrough"      // Career milestone
```

### Regular Visualization

Check your knowledge graph regularly:
```javascript
// Weekly: See what you've been working on
visualize_relationships({ tags: ["current-sprint"] })

// Monthly: Review project progress
visualize_relationships({ tags: ["project-x"], limit: 50 })
```

---

**Next:** Check out the [Tools Reference](Tools) or [Prompts Guide](Prompts).
