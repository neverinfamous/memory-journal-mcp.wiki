# Prompts Guide

Complete guide to all 10 interactive workflow prompts available in Memory Journal v2.0.0.

These prompts enable AI to access your complete project context across fragmented threads. Use them to provide AI with historical decisions, current state, and accumulated knowledge.

Prompts are accessed through your MCP client's prompt palette (type `/` in Cursor).

---

## Project Context Prompts

### `get-context-bundle`

**PRIMARY USE FOR AI THREADS:** Load complete project state into AI's context at the start of any new conversation.

Get current project context as structured JSON including Git state, recent commits, open issues, and working directory.

**Arguments:**
- `include_git` (optional, default: `true`): Include Git repository information

**When to Use (CRITICAL for AI context continuity):**
- **Starting ANY new AI thread** about the project (gives AI full current state)
- **Resuming work** after a break (AI sees what branch you're on, recent commits)
- **Context handoffs** between team members (share complete project snapshot)
- **Debugging sessions** (AI has full environment details)

**Example Usage:**
```
/get-context-bundle include_git:true
```

**Sample Output:**
```json
{
  "repo_name": "memory-journal-mcp",
  "repo_path": "C:\\Users\\chris\\Desktop\\memory-journal-mcp",
  "branch": "main",
  "last_commit": {
    "hash": "5ee4651",
    "message": "Add relationship visualization feature"
  },
  "github_issues": {
    "count": 2,
    "recent_issues": [
      {
        "number": 15,
        "title": "Add visual relationship mapping",
        "state": "CLOSED"
      }
    ]
  },
  "cwd": "C:\\Users\\chris\\Desktop\\memory-journal-mcp",
  "timestamp": "2025-10-04T16:45:30.123456"
}
```

**Requirements:**
- Git repository (optional)
- GitHub CLI (`gh`) for issue data (optional)

---

## Entry Retrieval Prompts

### `get-recent-entries`

**PRIMARY USE FOR AI THREADS:** Show AI what you've been working on recently, providing immediate context for new conversations.

Get formatted display of recent project entries with full content, tags, and metadata.

**Arguments:**
- `count` (optional, default: `5`): Number of entries to retrieve
- `personal_only` (optional, default: `false`): Only show personal entries

**When to Use (Essential for thread continuity):**
- **Starting new AI threads** (AI sees your recent work immediately)
- **Daily context loading** (give AI yesterday's + today's work)
- **Status updates** (show AI what's been accomplished)
- **Resume after breaks** (AI learns what happened while you were away)

**Example Usage:**
```
/get-recent-entries count:10 personal_only:false
```

**Sample Output:**
```
📝 Recent Journal Entries (Last 10)

**Entry #42** - October 4, 2025 4:45 PM
Type: technical_achievement | Tags: performance, optimization, ml

Implemented lazy loading for ML dependencies - startup time improved from 14s to 2-3s!

---

**Entry #41** - October 4, 2025 2:30 PM
Type: development_note | Tags: testing, visualization

Testing the new relationship visualization feature with multiple relationship types.

---
```

---

### `find-related`

Find entries related to a specific entry using semantic similarity and shared tags.

**Arguments:**
- `entry_id` (required): Entry ID to find related entries for
- `similarity_threshold` (optional, default: `0.3`): Minimum similarity score (0.0-1.0)

**When to Use:**
- Discovering connected work
- Finding context for an entry
- Building on previous work
- Exploring knowledge graph

**Example Usage:**
```
/find-related entry_id:42 similarity_threshold:0.4
```

**Sample Output:**
```
🔗 Related Entries for #42

**Directly Linked:**

Entry #40 (development_note)
Relationship: implements
Performance optimization specification...

Entry #43 (enhancement)
Relationship: clarifies  
Documentation for lazy loading pattern...

**Similar Entries (by content & tags):**

Entry #38 (similarity: 0.687)
Researching lazy initialization patterns...

Entry #35 (similarity: 0.521)
ML model loading optimization strategies...
```

---

## Analysis & Review Prompts

### `analyze-period`

Analyze journal entries over a specific time period for insights, patterns, and achievements.

**Arguments:**
- `start_date` (required): Start date (YYYY-MM-DD)
- `end_date` (required): End date (YYYY-MM-DD)
- `focus_area` (optional): Focus area (e.g., 'technical', 'personal', 'productivity')

**When to Use:**
- Sprint reviews
- Monthly/quarterly analysis
- Performance reviews
- Project retrospectives
- Identifying patterns

**Example Usage:**
```
/analyze-period start_date:2025-10-01 end_date:2025-10-31 focus_area:performance
```

**Sample Output:**
```
📊 Period Analysis: October 1-31, 2025
Focus: performance

**Summary:**
- Total Entries: 23
- Technical Achievements: 5
- Milestones: 2
- Average per week: 5.75 entries

**Key Themes:**
• Performance optimization (8 entries)
• Code quality improvements (5 entries)
• Testing and validation (4 entries)

**Major Achievements:**
✅ Oct 4: Lazy loading implementation (10x startup improvement)
✅ Oct 12: Database query optimization (50% faster)
✅ Oct 20: Caching layer redesign complete

**Pattern Insights:**
- High activity mid-month (Oct 10-20)
- Focus shifted from planning to implementation
- Performance work clustered around sprint 2

**Recommendations:**
- Document lazy loading pattern for team
- Share performance gains in sprint demo
- Consider similar optimizations in other modules
```

---

### `prepare-standup`

Prepare daily standup summary from recent technical journal entries.

**Arguments:**
- `days_back` (optional, default: `1`): Number of days to look back

**When to Use:**
- Before daily standup meetings
- Preparing status updates
- Quick summary of recent work

**Example Usage:**
```
/prepare-standup days_back:1
```

**Sample Output:**
```
📋 Daily Standup - October 4, 2025

**What I Did Yesterday:**
✅ Implemented lazy loading for ML dependencies
  - Reduced startup time from 14s to 2-3s
  - Added lazy import checks
  - Updated documentation

✅ Fixed database locking issues
  - Implemented single-connection transactions
  - Added thread-safe tag creation

**Blockers/Issues:**
❌ None identified

**What's Next:**
🎯 Test lazy loading with full ML workloads
🎯 Update Docker image with performance improvements
🎯 Write blog post about optimization techniques
```

---

### `prepare-retro`

Prepare sprint retrospective with achievements, learnings, and areas for improvement.

**Arguments:**
- `sprint_start` (required): Sprint start date (YYYY-MM-DD)
- `sprint_end` (required): Sprint end date (YYYY-MM-DD)

**When to Use:**
- Sprint retrospectives
- Project postmortems
- Team retrospective prep
- Reflection on completed work

**Example Usage:**
```
/prepare-retro sprint_start:2025-10-01 sprint_end:2025-10-14
```

**Sample Output:**
```
🔄 Sprint Retrospective: October 1-14, 2025

**Sprint Summary:**
- Duration: 14 days
- Total Entries: 18
- Milestones Achieved: 3
- Technical Breakthroughs: 2

**✨ What Went Well:**
• Achieved 10x startup performance improvement
• Relationship visualization feature completed ahead of schedule
• Zero database locking issues after fix
• Strong collaboration on testing

**🤔 What Could Be Improved:**
• Initial debugging took longer than expected
• Could have documented race conditions earlier
• Testing coverage could be more comprehensive

**💡 Key Learnings:**
• Lazy loading significantly improves perceived performance
• Thread-safe design prevents subtle bugs
• Visual tools (Mermaid) help users understand complex features

**🎯 Action Items:**
1. Document lazy loading pattern for future features
2. Add performance benchmarking to CI/CD
3. Create testing guide for relationship features
4. Share optimization techniques with team

**🏆 Team Highlights:**
• Entry #42: Lazy loading breakthrough
• Entry #47: Relationship visualization complete
• Entry #50: Zero-lock transaction design
```

---

### `weekly-digest`

Generate formatted summary of journal entries for a specific week.

**Arguments:**
- `week_offset` (optional, default: `0`): Week offset (0 = current week, -1 = last week, etc.)

**When to Use:**
- Weekly reviews
- Status reports
- Personal reflection
- Team updates

**Example Usage:**
```
/weekly-digest week_offset:0
```

**Sample Output:**
```
📅 Weekly Digest: Week of September 30 - October 6, 2025

**Monday, September 30**
No entries

**Tuesday, October 1**
• [Project] Development note: Started research on lazy loading patterns
• [Project] Technical note: Analyzed startup performance bottlenecks

**Wednesday, October 2**
• [Project] Development note: Prototyped lazy import system
• [Personal] Reflection: Learning about Python import mechanics

**Thursday, October 3**
• [Project] Development note: Implemented lazy loading for ML dependencies
• [Project] Enhancement: Added error handling for missing dependencies

**Friday, October 4**
• [Project] Technical Achievement: 10x startup improvement with lazy loading!
• [Project] Milestone: Relationship visualization feature complete
• [Project] Development note: Updated documentation and examples

**Saturday & Sunday**
Weekend - no entries

**Week Summary:**
- Total Entries: 8
- Personal: 1 | Project: 7
- Key Achievement: Performance optimization
- Tags: performance (5), optimization (4), ml (3)
```

---

### `goal-tracker`

Track progress on goals and milestones from journal entries.

**Arguments:**
- `project_name` (optional): Filter by specific project name
- `goal_type` (optional): Type of goal (milestone, technical_breakthrough, etc.)

**When to Use:**
- Performance reviews
- Goal progress tracking
- Celebrating wins
- Project status updates

**Example Usage:**
```
/goal-tracker project_name:memory-journal
```

**Sample Output:**
```
🎯 Goal & Milestone Tracker

**Project:** memory-journal

**October 2025**
- ✅ Oct 4: Lazy loading implementation (technical_breakthrough)
  Reduced startup time from 14s to 2-3s
  
- ✅ Oct 4: Relationship visualization (milestone)
  Complete Mermaid diagram generation with depth control

**September 2025**
- ✅ Sep 20: Version 1.0 release (major_milestone)
  Full feature set with Git integration
  
- ✅ Sep 15: Semantic search implementation (technical_breakthrough)
  FAISS vector similarity search

**Overall Progress:**
- Technical Breakthroughs: 5
- Major Milestones: 3
- Project Completions: 1
- Average: 2.7 milestones per month

**Recent Trends:**
📈 High achievement rate in October
💪 Strong focus on performance optimization
🎨 New visualization capabilities added
```

---

## Quick Reference

| Prompt | Purpose | Arguments | Output |
|--------|---------|-----------|--------|
| `get-context-bundle` | Project context JSON | include_git | JSON context |
| `get-recent-entries` | Recent entries | count, personal_only | Formatted list |
| `find-related` | Related entries | entry_id, threshold | Related entries |
| `analyze-period` | Period analysis | start_date, end_date, focus_area | Insights |
| `prepare-standup` | Daily standup | days_back | Standup format |
| `prepare-retro` | Sprint retro | sprint_start, sprint_end | Retrospective |
| `weekly-digest` | Weekly summary | week_offset | Day-by-day |
| `goal-tracker` | Milestone tracking | project_name, goal_type | Progress report |

---

## Tips for Using Prompts

### Best Practices

**Daily Workflow:**
1. Morning: `/prepare-standup` to review yesterday
2. Throughout day: Create entries with `create_entry`
3. End of day: `/get-recent-entries` for quick review
4. Friday: `/weekly-digest` for weekly reflection

**Sprint Workflow:**
1. Sprint start: `/get-context-bundle` for project state
2. Daily: `/prepare-standup` for standups
3. Mid-sprint: `/analyze-period` for progress check
4. Sprint end: `/prepare-retro` for retrospective

**Personal Growth:**
1. Weekly: `/weekly-digest` for reflection
2. Monthly: `/analyze-period` with personal_only filter
3. Quarterly: `/goal-tracker` for milestone review

### Troubleshooting

**Prompts not appearing?**
- Restart your MCP client
- Check server is connected
- Verify server version (v1.2.2+)

**No data in prompt output?**
- Create some journal entries first
- Check date ranges are correct
- Verify tags/filters match your entries

**GitHub issues not showing?**
- Install GitHub CLI: `gh auth login`
- Set `include_git:true` (default)
- Check repo has issues enabled

---

**Next:** Learn about [Visualization](Visualization) or explore [Examples](Examples).

