# Advanced GitHub Projects Integration

**Last Updated:** October 26, 2025  
**Version:** v1.2.0

## Overview

Advanced GitHub Projects features include analytics, status tracking, and intelligent caching - enabling AI to understand cross-project patterns and productivity trends.

**Why This Matters for AI Context:** When working on multiple projects simultaneously, AI needs to understand not just individual project state, but how your time and attention is distributed across projects. These advanced analytics provide this meta-context.

## ✨ Key Features

### 1. Cross-Project Insights

Analyze patterns across all tracked GitHub Projects in your journal.

**Tool:** `get_cross_project_insights`

**Parameters:**

- `start_date` (optional): Start date filter (YYYY-MM-DD)
- `end_date` (optional): End date filter (YYYY-MM-DD)
- `min_entries` (optional): Minimum entries to include project (default: 3)

**Returns:**

- Active projects ranked by entry count
- Time distribution percentages
- Most productive day per project
- Top tags per project
- Inactive projects (>7 days since last entry)

**Example:**

```javascript
get_cross_project_insights({
  start_date: "2025-10-01",
  end_date: "2025-10-31",
  min_entries: 3,
});
```

### 2. Project Breakdown in Statistics

Enhanced `get_statistics` tool with project-level analytics.

**New Parameter:**

- `project_breakdown` (boolean): Include per-project statistics (default: false)

**Additional Data:**

- Entries per project
- Active days per project

**Enhanced Analytics (v4.3.0):**

- `decisionDensity`: Significant entries per period
- `relationshipComplexity`: Avg relationships per entry
- `activityTrend`: Period-over-period growth %
- `causalMetrics`: blocked_by / resolved / caused counts

**Example:**

```javascript
get_statistics({
  start_date: "2025-10-01",
  end_date: "2025-10-31",
  group_by: "week",
  project_breakdown: true,
});
```

### 3. Project Status Summary (Prompt)

Generate comprehensive status reports for specific GitHub Projects.

**Prompt:** `project-status-summary`

**Parameters:**

- `project_number` (required): GitHub Project number
- `time_period` (optional): "week", "sprint", or "month" (default: "week")
- `include_items` (optional): Include GitHub Project items (default: "true")

**Output Includes:**

- Project overview (name, description, status, URL)
- Journal activity statistics
- Recent journal entries (up to 10)
- Project items grouped by status
- Key insights (avg entries/day, completion rate)

**Example:**

```
project-status-summary({
  project_number: 1,
  time_period: "sprint",
  include_items: true
})
```

### 4. Milestone Tracking (Prompt)

Track GitHub milestones with velocity analysis.

**Prompt:** `project-milestone-tracker`

**Parameters:**

- `project_number` (required): GitHub Project number
- `milestone_name` (optional): Filter by specific milestone

**Output Includes:**

- GitHub milestone details (progress, due dates)
- Journal entry count and date range
- Velocity chart (last 12 weeks)
- Average entries per week
- Timeline resource suggestion

**Example:**

```
project-milestone-tracker({
  project_number: 1,
  milestone_name: "v1.2.0"
})
```

### 5. Project Timeline Resource

Live activity feed combining journal entries and GitHub Project events.

**Resource URI:** `memory://projects/{identifier}/timeline`

**Discovering Resources:** Call `ListMcpResources()` to discover available resources. Cursor prefixes server names with `user-` (e.g., `user-memory-journal-mcp`).

**Three access formats:**

```javascript
// After listing resources and getting exact server identifier:
memory://projects/1/timeline                    // By project number
memory://projects/memory-journal-mcp/timeline   // By project name (current name from GitHub)
memory://projects/neverinfamous/user/1/timeline // By owner/type/number
```

**Note:** Project names are looked up from the current GitHub context. Old journal entries may contain historical project names in their stored context, but the resource always uses the current project name.

**Returns:**

- Chronological Markdown timeline
- Last 30 days of activity
- Journal entries with timestamps
- GitHub Project item updates
- Grouped by date with event type indicators

## 🚀 Smart Caching System

Advanced GitHub Projects integration includes intelligent caching to reduce GitHub API calls by 80%+.

### Cache TTLs

- **Project metadata**: 1 hour (3600 seconds)
- **Project items**: 15 minutes (900 seconds)
- **Milestones**: 1 hour (3600 seconds)

### Cache Storage

Cached data is stored in the `github_project_cache` SQLite table with automatic expiration cleanup.

### Cache Keys

- `project_details:{username}:{project_number}`
- `milestones:{owner}:{repo}`
- `project_items_full:{username}:{project_number}:{limit}`

## 📊 Use Cases

### Weekly Project Review

```javascript
// Get cross-project insights
get_cross_project_insights({
  start_date: "2025-10-20",
  end_date: "2025-10-27",
  min_entries: 2,
});

// Deep dive into active project
project -
  status -
  summary({
    project_number: 1,
    time_period: "week",
    include_items: true,
  });
```

### Sprint Retrospective

```javascript
// Analyze sprint velocity
project -
  milestone -
  tracker({
    project_number: 1,
    milestone_name: "Sprint 23",
  });

// Review project statistics
get_statistics({
  start_date: "2025-10-14",
  end_date: "2025-10-27",
  group_by: "week",
  project_breakdown: true,
});
```

### Quarterly Review

```javascript
// Quarter-long insights
get_cross_project_insights({
  start_date: "2025-07-01",
  end_date: "2025-09-30",
  min_entries: 5
})

// Access project timelines (by number or name)
memory://projects/1/timeline
memory://projects/memory-journal-mcp/timeline
```

## 🔧 Configuration

### GitHub Token Setup

For full advanced projects functionality, set the `GITHUB_TOKEN` environment variable:

```bash
# Linux/macOS
export GITHUB_TOKEN="your_github_personal_access_token"

# Windows PowerShell
$env:GITHUB_TOKEN="your_github_personal_access_token"
```

**Required Scopes:**

- `repo` - Repository access
- `project` - GitHub Projects access

### Fallback Options

- Works with GitHub CLI (`gh`) if token not available
- Graceful degradation without token (limited features)

## 📈 Performance

### API Call Reduction

- **Before caching**: ~10-15 API calls per status summary
- **After caching**: ~2-3 API calls per status summary
- **Cache hit rate**: Typically 75-85% in active use

### Startup Time

- No impact on startup (lazy loading)
- Caching infrastructure adds <50ms to first query

## 🔗 Related Documentation

- [GitHub Projects Integration](GitHub-Projects-Integration.md)
- [Tools Reference](Tools.md)
- [Prompts Guide](Prompts.md)
- [Architecture](Architecture.md)

## 📝 Changelog

### v1.2.0 (October 26, 2025)

- ✅ Added `get_cross_project_insights` tool
- ✅ Enhanced `get_statistics` with `project_breakdown`
- ✅ Added `project-status-summary` prompt
- ✅ Added `project-milestone-tracker` prompt
- ✅ Added `memory://projects/{number}/timeline` resource
- ✅ Implemented smart caching system
- ✅ Database schema update (cache table)
- ✅ Fully backward compatible
