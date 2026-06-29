# Prompts Guide

> [!TIP]
> **Value Proposition:** Memory Journal provides persistent, searchable project memory, eliminating AI context amnesia. By maintaining a continuous knowledge graph of your development history, it ensures every AI conversation is fully informed, saving time and preventing repeated work.

Complete guide to the 29 interactive workflow prompts available in Memory Journal.

These prompts enable AI to access your complete project context across fragmented threads. They have been optimized to heavily rely on dynamic `memory://` resources rather than injecting thousands of tokens directly, saving you massive token costs.

Prompts are accessed through your MCP client's prompt palette (type `/` in Cursor).

---

## Core Workflows

### 1. `prepare-standup`
**PRIMARY USE:** Prepare a daily standup summary (Yesterday, Today, Blockers).
**Arguments:** None

### 2. `prepare-retro`
**PRIMARY USE:** Prepare a sprint retrospective summary.
**Arguments:** None

### 3. `weekly-digest`
**PRIMARY USE:** Prepare a comprehensive weekly digest of all activities.
**Arguments:** None

### 4. `goal-tracker`
**PRIMARY USE:** Track progress on goals and milestones from significant journal entries.
**Arguments:** None

### 5. `optimize-journal`
**PRIMARY USE:** Bootstraps an interactive session to clean up orphans, deduplicate entries, and optimize the vector index.
**Arguments:** None

---

## Entry Management & Session Handoff

### 6. `create-entry`
**PRIMARY USE:** Create a structured mid-thread journal entry without interrupting context flow.
**Arguments:** None

### 7. `update-entry`
**PRIMARY USE:** Safely update an existing mid-thread entry or session summary.
**Arguments:** None

### 8. `session-summary`
**PRIMARY USE:** Create a perfectly-formatted session summary entry capturing accomplishments, blockers, context, and a required **Commits** section. Mandates passing `auto_context` payload, validation, and heuristic scoring (trust/impact) metrics.
**Arguments:** None

### 9. `create-team-entry`
**PRIMARY USE:** Create a structured mid-thread team journal entry.
**Arguments:** None

### 10. `update-team-entry`
**PRIMARY USE:** Safely update an existing team entry or team session summary.
**Arguments:** None

### 11. `team-session-summary`
**PRIMARY USE:** Create a formatted team session summary entry.
**Arguments:** None

---

## GitHub Commander Workflows

### 12. `issue-commander`
**PRIMARY USE:** Project status, issue triage, and milestone tracking. Leverages `memory://projects/{project_number}` resources.
**Arguments:**
- `project_number` (required): GitHub Project number
- `workflow_type` (optional): `triage | milestone | roadmap` (default: triage)

### 13. `project-status-summary`
**PRIMARY USE:** Quick overview of the current status of a GitHub project.
**Arguments:**
- `project_number` (required): GitHub Project number

### 14. `project-milestone-tracker`
**PRIMARY USE:** Detailed tracking of milestones for a GitHub project.
**Arguments:**
- `project_number` (required): GitHub Project number

### 15. `pr-commander`
**PRIMARY USE:** Comprehensive context for pull requests (summaries, review prep, retrospectives).
**Arguments:**
- `pr_number` (required): Pull request number
- `workflow_type` (optional): `summary | review | deps | changelog` (default: summary)

### 16. `pr-summary`
**PRIMARY USE:** Generate a concise summary for a specific PR.
**Arguments:**
- `pr_number` (required): Pull request number

### 17. `code-review-prep`
**PRIMARY USE:** Prepare context and diffs for an upcoming code review.
**Arguments:**
- `pr_number` (required): Pull request number

### 18. `pr-retrospective`
**PRIMARY USE:** Generate a retrospective summary after a PR is merged or closed.
**Arguments:**
- `pr_number` (required): Pull request number

### 19. `actions-failure-digest`
**PRIMARY USE:** Analyze CI/CD failures from recent workflow entries, providing patterns and remediation steps.
**Arguments:** None

---

## Git Operations

### 20. `commit`
**PRIMARY USE:** High-integrity procedure for committing code changes. Runs quality gates and records context automatically.
**Arguments:** None

### 21. `quick-commit`
**PRIMARY USE:** Fast procedure for trivial changes bypassing validation gates.
**Arguments:** None

---

## Adversarial & Auditing Workflows

### 22. `adversarial-plan-review`
**PRIMARY USE:** Bootstrap an adversarial planning workflow with structured review dimensions, scoring rubric, and prior plan context.
**Arguments:**
- `topic` (required): The feature, change, or system being planned
- `depth` (optional): `light | standard | deep` (default: standard)

### 23. `adversarial-audit-code-quality`
**PRIMARY USE:** Perform an exhaustive code quality audit focusing on maintainability and SOLID principles.
**Arguments:**
- `target` (optional): File, folder, or component to audit

### 24. `adversarial-audit-security`
**PRIMARY USE:** Perform an adversarial security audit focusing on injection vectors and boundaries.
**Arguments:**
- `target` (optional): File, folder, or component to audit

### 25. `adversarial-audit-performance`
**PRIMARY USE:** Perform an algorithmic complexity and allocation audit on the target.
**Arguments:**
- `target` (optional): File, folder, or component to audit

### 26. `adversarial-audit-seo`
**PRIMARY USE:** Evaluate documentation or markup for SEO structure, drift, and limits.
**Arguments:**
- `target` (optional): File, folder, or component to audit

### 27. `adversarial-audit-skill`
**PRIMARY USE:** Review existing agent skills against current capabilities.
**Arguments:**
- `target` (optional): Skill name or path

### 28. `adversarial-audit-workflow`
**PRIMARY USE:** Review multi-agent or complex workflows for logic gaps.
**Arguments:**
- `target` (optional): Workflow name or path

### 29. `mcp-heal`
**PRIMARY USE:** Heal MCP server state or connection issues.
**Arguments:** None
