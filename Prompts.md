# Prompts Guide

Complete guide to all 15 interactive workflow prompts available in Memory Journal.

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
  "ci_status": "passing",
  "github_workflow_runs": [
    {
      "id": 12345678,
      "name": "CI Tests",
      "status": "completed",
      "conclusion": "success"
    }
  ],
  "cwd": "C:\\Users\\chris\\Desktop\\memory-journal-mcp",
  "timestamp": "2025-10-04T16:45:30.123456"
}
```

**Note:** `ci_status` and `github_workflow_runs` are added in an upcoming release.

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
  vectra vector similarity search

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

## GitHub Projects Prompts

### `project-status-summary`

Generate comprehensive status summary for a GitHub Project with journal activity and GitHub data.

**Arguments:**

- `project_name` (optional): Filter by repository name
- `time_period` (optional, default: `sprint`): Time period (week, sprint, month)
- `include_items` (optional, default: `true`): Include GitHub Project items

**When to Use:**

- Sprint planning
- Project status updates
- Stakeholder reporting
- Team coordination

**Example Usage:**

```
/project-status-summary project_name:memory-journal-mcp time_period:sprint
```

**Sample Output:**

```
📊 Project Status Summary: memory-journal-mcp
Period: Current Sprint (Oct 15-29, 2025)

**Project Overview:**
- Total Items: 12
- Completed: 7 (58%)
- In Progress: 3
- Todo: 2

**Journal Activity:**
- Total Entries: 15
- Technical Achievements: 4
- Milestones: 2
- Active Days: 10/14

**Key Insights:**
✅ Performance optimization completed ahead of schedule
✅ Strong testing coverage maintained
⚠️ Documentation needs update for new features
🎯 On track for sprint goals
```

---

### `project-milestone-tracker`

Track milestone progress with velocity charts and journal activity summary.

**Arguments:**

- `project_name` (optional): Filter by repository name
- `milestone_name` (optional): Filter by milestone name

**When to Use:**

- Milestone planning
- Progress tracking
- Velocity analysis
- Retrospectives

**Example Usage:**

```
/project-milestone-tracker project_name:memory-journal-mcp milestone_name:v2.0.0
```

**Sample Output:**

```
🎯 Milestone Tracker: v2.0.0

**Progress:**
- Completed: 23/30 items (77%)
- Open: 5 items
- Closed: 2 items (won't fix)

**Velocity:**
Week 1: ████████░░ 8 items
Week 2: ██████████ 10 items
Week 3: ██████░░░░ 6 items
Current: On pace for completion

**Journal Activity:**
- Related Entries: 42
- Technical Achievements: 8
- Blockers Resolved: 3

**Estimated Completion:** Oct 30, 2025
```

---

## Pull Request Workflow Prompts

### `pr-summary`

Generate comprehensive summary of journal activity for a specific Pull Request.

**Arguments:**

- `pr_number` (required): Pull request number
- `include_commits` (optional, default: `false`): Include commit details

**When to Use:**

- PR review preparation
- Documenting PR work
- Team handoffs
- Status updates

**Example Usage:**

```
/pr-summary pr_number:21 include_commits:true
```

**Sample Output:**

```
📋 PR #21 Summary: GitHub Issues & Pull Requests Integration

**PR Overview:**
- Status: Open
- Author: neverinfamous
- Created: October 28, 2025
- Changed Files: 12
- Additions: +1,234 / Deletions: -56

**Journal Activity:**
- Total Entries: 18
- Development Notes: 10
- Technical Achievements: 3
- Blockers Resolved: 2
- Time Span: 5 days

**Key Developments:**
✅ Core API integration completed
✅ Schema migration implemented
✅ New prompts and resources added
✅ Security vulnerabilities fixed

**Linked Issues:**
- Issue #19: Add GitHub Issues support
- Issue #20: Add PR tracking

**Stats:**
- Entries per day: 3.6
- Active development days: 5
- Peak activity: Oct 28
```

---

### `code-review-prep`

Prepare for code review by gathering PR context, linked issues, and related journal entries.

**Arguments:**

- `pr_number` (required): Pull request number
- `author` (optional): PR author username

**When to Use:**

- Before reviewing PRs
- Understanding PR context
- Preparing review questions
- Catching up on work

**Example Usage:**

```
/code-review-prep pr_number:21
```

**Sample Output:**

```
🔍 Code Review Preparation: PR #21

**PR Context:**
Title: GitHub Issues & Pull Requests Integration
Author: neverinfamous
Branch: phase3-issues-prs-integration → main

**What This PR Does:**
Adds full GitHub Issues and Pull Requests integration to Memory Journal:
- Auto-fetch issues and PRs from GitHub API
- Link journal entries to issues and PRs
- 3 new workflow prompts for PR workflows
- 3 new resources for issue/PR data
- Smart caching (15min issues, 5min PRs)

**Linked Issues & Context:**
Issue #19: Add GitHub Issues support
- Requested: Auto-link entries to issues
- Requested: Issue timeline resources

Issue #20: Add PR tracking
- Requested: PR workflow prompts
- Requested: Code review assistance

**Related Journal Entries (18 total):**

Oct 28, 3:45 PM - Technical Achievement
✅ Fixed CodeQL security vulnerabilities in URL parsing

Oct 28, 2:30 PM - Development Note
Implemented code-review-prep prompt with full context gathering

Oct 28, 11:15 AM - Development Note
Added new resources for issue/PR entries and timelines

**Key Discussion Points:**
1. API caching strategy (15min vs 5min TTLs)
2. Security fixes for URL parsing
3. Database schema migration approach
4. New prompt UX and naming

**Review Checklist:**
□ API error handling
□ Database migration safety
□ Cache TTL appropriateness
□ Security fixes verified
□ Documentation completeness
```

---

### `pr-retrospective`

Analyze completed PR for learnings, metrics, and insights from journal entries.

**Arguments:**

- `pr_number` (required): Completed PR number
- `include_metrics` (optional, default: `true`): Include time metrics

**When to Use:**

- After PR merge
- Team retrospectives
- Process improvement
- Knowledge capture

**Example Usage:**

```
/pr-retrospective pr_number:21 include_metrics:true
```

**Sample Output:**

```
🔄 PR Retrospective: PR #21

**PR Details:**
Title: GitHub Issues & Pull Requests Integration
Status: Merged ✅
Duration: 6 days (Oct 23 - Oct 28)
Merged by: neverinfamous

**Metrics:**
- Time to first review: 4 hours
- Time to merge: 6 days
- Journal entries: 18
- Files changed: 12 (+1,234 / -56)
- Commits: 15

**What Went Well:**
✅ Modular architecture made integration straightforward
✅ Comprehensive testing caught issues early
✅ Security scanning prevented vulnerabilities
✅ Good documentation from journal entries

**Challenges Encountered:**
⚠️ CodeQL found URL parsing vulnerabilities (fixed)
⚠️ Type checking errors in optional handling
⚠️ CI workflow had redundant testing

**Key Learnings:**
💡 Always use anchored regex for URL validation
💡 Explicit null checks prevent type errors
💡 Smoke tests before full CI save time
💡 Journal entries provided excellent PR context

**Impact:**
- Added 3 new workflow prompts
- Added 3 new MCP resources
- Enhanced GitHub integration significantly
- Fixed 2 security vulnerabilities

**Action Items for Future PRs:**
1. Run security scanning earlier in development
2. Add type checking to pre-commit hooks
3. Review CI workflows for efficiency
4. Continue journaling development process

**Journal Entry Highlights:**
- 18 entries over 6 days
- 3 technical achievements
- 2 security fixes documented
- Strong development narrative
```

---

## GitHub Actions Prompts

### `actions-failure-digest`

**NEW in v2.1.0:** Generate comprehensive analysis of recent GitHub Actions failures with root cause analysis and actionable next steps.

**Arguments:**

- `branch` (optional): Filter failures to a specific branch
- `workflow_name` (optional): Filter by workflow name
- `pr_number` (optional): Filter by associated Pull Request number
- `days_back` (optional, default: `7`): How many days back to look for failures
- `limit` (optional, default: `5`): Maximum number of failures to analyze

**When to Use:**

- **Debugging CI/CD failures** - Get comprehensive context on why builds are failing
- **Identifying recurring issues** - Find patterns across similar failures
- **Preparing fix strategies** - Get AI-assisted root cause analysis
- **Team coordination** - Share failure context with team members

**Example Usage:**

```
/actions-failure-digest days_back:7 limit:5
```

```
/actions-failure-digest branch:main workflow_name:CI
```

```
/actions-failure-digest pr_number:42
```

**Sample Output:**

```
# 🚨 GitHub Actions Failure Digest for owner/repo

Analyzing 3 recent failure(s) from the last 7 days.

## ❌ Failing Jobs Summary

### 1. Workflow: [CI Tests (main - a1b2c3d)](https://github.com/...)
   - **Run ID**: 12345678
   - **Triggered**: 2025-11-25 14:30
   - **Event**: push
   - **Actor**: neverinfamous
   - **Failed Jobs**:
     - [Build](https://github.com/...)
       - **Failed Steps**:
         - Run tests (Status: completed, Conclusion: failure)

## 🔗 Linked Journal Entries

- **Entry #123** (development_note) - 2025-11-25
  Content: Working on fixing the authentication module...
  Commit: a1b2c3d
  PR: #42

## 📝 Recent Code/PR Changes

**Repository**: memory-journal-mcp
**Branch**: main
**Latest Commit**: a1b2c3d
**Associated PR**: [Fix authentication timeout](https://github.com/...)
  - Author: neverinfamous
  - Changes: +45 -12 lines across 3 files

## 🔍 Previous Similar Failures

*Found similar past journal entries that might indicate recurring issues:*
- **Entry #98** (Similarity: 0.72): Fixed similar auth timeout in login module...
- **Entry #85** (Similarity: 0.65): Authentication service refactor notes...

## 💡 Possible Root Causes

- Recurring failure in workflow 'CI Tests'.
- Specific steps failing: Step 'Run tests' failed in job 'Build'.
- Recent changes in commit a1b2c3d might be a factor.
- Associated with PR #42.

## ➡️ Next Steps

1. **Review detailed workflow logs**: Access the full logs for the failed runs to pinpoint exact error messages and stack traces.
   - [CI Tests Run #789](https://github.com/...)
2. **Examine recent code changes**: Compare the failing commit with the last successful commit on the branch.
3. **Consult linked journal entries**: Review entries related to the affected code or PRs for context on recent development decisions or known issues.
4. **Communicate with PR author/reviewers**: Discuss the failure with the team involved in PR #42.
5. **Reproduce locally**: Attempt to reproduce the failure in a local development environment.
6. **Implement targeted fixes**: Based on the investigation, develop and test a fix.
7. **Monitor subsequent runs**: Ensure the fix resolves the issue and no new regressions are introduced.
```

**Requirements:**

- GitHub repository with Actions enabled
- `GITHUB_TOKEN` environment variable or GitHub CLI (`gh`) authentication
- Semantic search enabled for "Previous Similar Failures" feature (optional but recommended)

**How It Works:**

1. Fetches recent failed workflow runs from GitHub API
2. Gets job-level details including failed steps
3. Links to journal entries via commit SHA and PR numbers
4. Uses semantic search to find similar past failures
5. Generates AI-assisted root cause analysis
6. Provides actionable next steps

---

### `confirm-briefing`

Acknowledge session context received from `memory://briefing` to inform the user.

**Arguments:** None

**When to Use:**

- At the start of a new AI session after reading `memory://briefing`
- To quickly verify what context the AI has loaded

**Example Usage:**

```
/confirm-briefing
```

**Sample Output:**

```
Generate a briefing acknowledgment for the user with this context:

**Session Context Received:**
- **Journal**: 54 total entries
- **Latest Entries**:
  - #42 (technical_achievement) Implemented lazy loading...
  - #41 (development_note) Testing the new relationship...

**My Behaviors:**
- Create entries for: implementations, decisions, bug fixes, milestones
- Search before: major decisions, referencing prior work
- Link entries: implementation→spec, bugfix→issue

Please confirm this context to the user in a concise, friendly format.
```

---

## Quick Reference

| Prompt                      | Purpose                | Arguments                                          | Output                    |
| --------------------------- | ---------------------- | -------------------------------------------------- | ------------------------- |
| `get-context-bundle`        | Project context JSON   | include_git                                        | JSON context              |
| `get-recent-entries`        | Recent entries         | count, personal_only                               | Formatted list            |
| `find-related`              | Related entries        | entry_id, threshold                                | Related entries           |
| `analyze-period`            | Period analysis        | start_date, end_date, focus_area                   | Insights                  |
| `prepare-standup`           | Daily standup          | days_back                                          | Standup format            |
| `prepare-retro`             | Sprint retro           | sprint_start, sprint_end                           | Retrospective             |
| `weekly-digest`             | Weekly summary         | week_offset                                        | Day-by-day                |
| `goal-tracker`              | Milestone tracking     | project_name, goal_type                            | Progress report           |
| `project-status-summary`    | Project status         | project_name, time_period                          | Status report             |
| `project-milestone-tracker` | Milestone progress     | project_name, milestone_name                       | Progress chart            |
| `pr-summary`                | PR activity            | pr_number, include_commits                         | PR summary                |
| `code-review-prep`          | Review prep            | pr_number, author                                  | Review guide              |
| `pr-retrospective`          | PR analysis            | pr_number, include_metrics                         | Retrospective             |
| `actions-failure-digest`    | CI/CD failure analysis | branch, workflow_name, pr_number, days_back, limit | Failure digest            |
| `confirm-briefing`          | Session acknowledgment | _(none)_                                           | Formatted context summary |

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
- Verify server version (v2.1.0+)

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
