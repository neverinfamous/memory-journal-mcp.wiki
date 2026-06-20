# Prompts Guide

Complete guide to the 17 interactive workflow prompts available in Memory Journal.

These prompts enable AI to access your complete project context across fragmented threads. They have been optimized to heavily rely on dynamic `memory://` resources rather than injecting thousands of tokens directly, saving you massive token costs.

Prompts are accessed through your MCP client's prompt palette (type `/` in Cursor).

---

## Core Workflows

### 1. `time-period-analysis`
**PRIMARY USE:** Analyze journal entries over a specific time period. Replaces legacy standup, retro, and weekly digest prompts with a single unified, token-efficient interface.
**Arguments:**
- `period_type` (required): `standup | weekly | retro | custom`
- `start_date` (optional): Start date (YYYY-MM-DD)
- `end_date` (optional): End date (YYYY-MM-DD)

### 2. `goal-tracker`
**PRIMARY USE:** Track progress on goals and milestones from significant journal entries.
**Arguments:** None

### 3. `session-summary`
**PRIMARY USE:** Create a perfectly-formatted session summary entry capturing accomplishments, blockers, context, and commits.
**Arguments:**
- `target` (optional): `personal | team` (default: personal)

### 4. `flag-dashboard`
**PRIMARY USE:** Triage active team flags with priority assessment and resolution guidance.
**Arguments:**
- `flag_type` (optional): Filter to a specific flag type (e.g., `blocker`, `needs_review`).

### 5. `optimize-journal`
**PRIMARY USE:** Bootstraps an interactive session to clean up orphans, deduplicate entries, and optimize the vector index.
**Arguments:** None

---

## GitHub Commander Workflows

### 6. `issue-commander`
**PRIMARY USE:** Project status, issue triage, and milestone tracking. Leverages `memory://projects/{project_number}` resources.
**Arguments:**
- `project_number` (required): GitHub Project number
- `workflow_type` (optional): `triage | milestone | roadmap` (default: triage)

### 7. `pr-commander`
**PRIMARY USE:** Comprehensive context for pull requests (summaries, review prep, retrospectives).
**Arguments:**
- `pr_number` (required): Pull request number
- `workflow_type` (optional): `summary | review | deps | changelog` (default: summary)

### 8. `actions-failure-digest`
**PRIMARY USE:** Analyze CI/CD failures from recent workflow entries, providing patterns and remediation steps.
**Arguments:** None

---

## Git Operations

### 9. `commit`
**PRIMARY USE:** High-integrity procedure for committing code changes. Runs quality gates and records context automatically.
**Arguments:** None

### 10. `quick-commit`
**PRIMARY USE:** Fast procedure for trivial changes bypassing validation gates.
**Arguments:** None

---

## Adversarial & Auditing Workflows

### 11. `adversarial-plan-review`
**PRIMARY USE:** Bootstrap an adversarial planning workflow with structured review dimensions, scoring rubric, and prior plan context.
**Arguments:**
- `topic` (required): The feature, change, or system being planned
- `depth` (optional): `light | standard | deep` (default: standard)

### 12. `audit-code-quality`
**PRIMARY USE:** Perform an exhaustive code quality audit focusing on maintainability and SOLID principles.
**Arguments:**
- `target` (optional): File, folder, or component to audit

### 13. `audit-security`
**PRIMARY USE:** Perform an adversarial security audit focusing on injection vectors and boundaries.
**Arguments:**
- `target` (optional): File, folder, or component to audit

### 14. `audit-performance`
**PRIMARY USE:** Perform an algorithmic complexity and allocation audit on the target.
**Arguments:**
- `target` (optional): File, folder, or component to audit

### 15. `audit-seo-docs`
**PRIMARY USE:** Evaluate documentation or markup for SEO structure, drift, and limits.
**Arguments:**
- `target` (optional): File, folder, or component to audit

### 16. `audit-skill`
**PRIMARY USE:** Review existing agent skills against current capabilities.
**Arguments:**
- `target` (optional): Skill name or path

### 17. `audit-workflow`
**PRIMARY USE:** Review multi-agent or complex workflows for logic gaps.
**Arguments:**
- `target` (optional): Workflow name or path
