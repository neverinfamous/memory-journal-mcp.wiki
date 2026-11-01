# Prompts Guide

> [!TIP]
> **Value Proposition:** Memory Journal's workflow prompts surgically retrieve exact project context without flooding your AI's token limits, letting you drive complex operations—from PR reviews to architectural audits—with perfect historical awareness.

The definitive guide to the expansive suite of interactive workflow prompts available in Memory Journal, designed to surgically inject context and supercharge your AI operations.

These prompts enable AI to access your complete project context across fragmented threads. They have been optimized to heavily rely on dynamic `memory://` resources rather than injecting thousands of tokens directly, saving you massive token costs.

Prompts are accessed through your MCP client's prompt palette (type `/` in Cursor).

---

## Core Workflows

### `prepare-standup`
**PRIMARY USE:** Prepare a daily standup summary (Yesterday, Today, Blockers).
**Arguments:** None

### `prepare-retro`
**PRIMARY USE:** Prepare a sprint retrospective summary.
**Arguments:** None

### `weekly-digest`
**PRIMARY USE:** Prepare a comprehensive weekly digest of all activities.
**Arguments:** None

### `goal-tracker`
**PRIMARY USE:** Track progress on goals and milestones from significant journal entries.
**Arguments:** None

### `load-briefing`
**PRIMARY USE:** Triggers the AI to load the `memory://briefing` resource and provide a structured project summary at the start of a session.
**Arguments:**
- `projects` (optional): Optional comma-separated project names or registry project numbers

### `optimize-journal`
**PRIMARY USE:** Bootstraps an interactive session to clean up orphans, deduplicate entries, and optimize the vector index.
**Arguments:**
- `lookback` (optional): Entries lookback count (`1`–`2000`, default: `10`)
- `limit` (optional): Alias for `lookback` (`1`–`2000`, default: `10`)
- `project` (optional): Filter by project number or name
 (`"true"` / `"false"`, default: `"false"`)
 (`"interactive"` | `"auto"`, default: `"interactive"`)
 (`"1"`–`"7"` or `"all"`, default: `"all"`)
 (`"1"`–`"7"` or `"all"`, default: `"all"`)
- `project` (optional): Filter by project number or name




### `project-setup`
**PRIMARY USE:** Guide for initializing and registering a new project in the memory-journal-mcp global registry.
**Arguments:** None

---

## Entry Management & Session Handoff

### `create-entry`
**PRIMARY USE:** Create a structured mid-thread journal entry without interrupting context flow.
**Arguments:** None

### `update-entry`
**PRIMARY USE:** Safely update an existing mid-thread entry or session summary.
**Arguments:** None

### `session-summary`
### `session-summary`
**PRIMARY USE:** Create a perfectly-formatted session summary entry (`entry_type: "retrospective"`) structured around `## Accomplished`, `## Unfinished / Blocked`, and `## Context for Next Session` headers (plus `## Commits`, which is enforced by the direct `create_entry` MCP tool schema and auto-healed in Code Mode when `auto_context.commits` is supplied). Mandates passing `auto_context` payload, validation, and heuristic scoring (confidence/impact) metrics.
**Arguments:** None

### `create-team-entry`
**PRIMARY USE:** Create a structured mid-thread team journal entry.
**Arguments:** None

### `update-team-entry`
**PRIMARY USE:** Safely update an existing team entry or team session summary.
**Arguments:** None

### `team-session-summary`
**PRIMARY USE:** Create a formatted team session summary entry.
**Arguments:** None

---

## GitHub Commander Workflows

### `issue-commander`
**PRIMARY USE:** Project status, issue triage, and milestone tracking. Leverages `memory://projects/{project_number}/timeline` resources.
**Arguments:**
- `project_number` (optional): GitHub Project number
- `workflow_type` (optional): `triage | milestone | roadmap` (default: triage)

### `project-status-summary`
**PRIMARY USE:** Quick overview of the current status of a GitHub project.
**Arguments:**
- `project_number` (required): GitHub Project number

### `project-milestone-tracker`
**PRIMARY USE:** Detailed tracking of milestones for a GitHub project.
**Arguments:**
- `project_number` (required): GitHub Project number

### `pr-commander`
**PRIMARY USE:** Comprehensive context for pull requests (summaries, review prep, retrospectives).
**Arguments:**
- `pr_number` (optional): Pull request number
- `workflow_type` (optional): `summary | review | deps | changelog` (default: summary)

### `pr-summary`
**PRIMARY USE:** Generate a concise summary for a specific PR.
**Arguments:**
- `pr_number` (required): Pull request number

### `code-review-prep`
**PRIMARY USE:** Prepare context and diffs for an upcoming code review.
**Arguments:**
- `pr_number` (required): Pull request number

### `pr-retrospective`
**PRIMARY USE:** Generate a retrospective summary after a PR is merged or closed.
**Arguments:**
- `pr_number` (required): Pull request number

### `actions-failure-digest`
**PRIMARY USE:** Analyze CI/CD failures from recent workflow entries, providing patterns and remediation steps.
**Arguments:** None

---

## Git Operations

### `commit`
**PRIMARY USE:** High-integrity procedure for committing code changes. Runs quality gates and records context automatically.
**Arguments:** validation (lint | none | full)

### `quickcommit`
**PRIMARY USE:** Quick commit workflow for configuration, documentation, Markdown, and text files. Skips validation gates and commits directly.
**Arguments:** None

### `adversarial-plan-review`
**PRIMARY USE:** Bootstrap an adversarial planning workflow with structured review dimensions, scoring rubric, and prior plan context.
**Arguments:**
- `topic` (optional): The feature, change, or system being planned
- `depth` (optional): `light | standard | deep` (default: standard)
- `copilot` (optional): `"true"` | `"false"` (default: `"true"`) — toggle Stage 2.5 GitHub Copilot CLI validation

> [!NOTE]
> All `adversarial-*` audit prompts below also accept `copilot` (`"true"` | `"false"`, default `"true"`), orchestrate parallel `research` subagents for deep codebase decomposition, and enforce **Mandatory Deep Gates** (`0` issues permitted; automatic re-audit loop when issues are discovered).

### `adversarial-audit-code-quality`
**PRIMARY USE:** Perform an exhaustive code quality audit focusing on maintainability and SOLID principles.
**Arguments:**
- `target` (optional): File, folder, or component to audit

### `adversarial-audit-security`
**PRIMARY USE:** Perform an adversarial security audit focusing on injection vectors and boundaries.
**Arguments:**
- `target` (optional): File, folder, or component to audit

### `adversarial-audit-performance`
**PRIMARY USE:** Perform an algorithmic complexity and allocation audit on the target.
**Arguments:**
- `target` (optional): File, folder, or component to audit

### `adversarial-audit-seo`
**PRIMARY USE:** Evaluate documentation or markup for SEO structure, drift, and limits.
**Arguments:**
- `target` (optional): File, folder, or component to audit

### `adversarial-audit-skill`
**PRIMARY USE:** Review existing agent skills against current capabilities.
**Arguments:**
- `target` (optional): Skill name or path

### `adversarial-audit-workflow`
**PRIMARY USE:** Review multi-agent or complex workflows for logic gaps.
**Arguments:**
- `target` (optional): Workflow name or path

### `mcp-heal`
### `mcp-heal`
**PRIMARY USE:** Guide for modifying MCP codebase to proactively prevent, mitigate, and heal LLM hallucinations.
**Arguments:** None

### `cms-rem-supervisor`
**PRIMARY USE:** Autonomous REM cycle supervisor (CMS-03) that analyzes dense knowledge clusters, cross-workspace patterns, and invalidated anchors to synthesize architectural meta-entries (`entry_type: "research"`, `significance_type: "architecture"`, tagged `rem-synthesis`).
**Arguments:**
- `workspace_id` (optional): Target workspace ID (or `"*"` for cross-workspace synthesis)
- `project_number` (optional): Target project number
**Arguments:** None
