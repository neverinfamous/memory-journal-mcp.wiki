# Prompts Guide

Complete guide to the 21 interactive workflow prompts available in Memory Journal.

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

### 5. `session-summary`
**PRIMARY USE:** Create a perfectly-formatted session summary entry capturing accomplishments, blockers, context, and commits. Mandates passing validation and heuristic scoring (trust/impact) metrics.
**Arguments:**
- `target` (optional): `personal | team` (default: personal)
- `validation_status` (required): Must be exactly 'passed', 'none', or 'failed'

### 6. `flag-dashboard`
**PRIMARY USE:** Triage active team flags with priority assessment and resolution guidance.
**Arguments:**
- `flag_type` (optional): Filter to a specific flag type (e.g., `blocker`, `needs_review`).

### 7. `optimize-journal`
**PRIMARY USE:** Bootstraps an interactive session to clean up orphans, deduplicate entries, and optimize the vector index.
**Arguments:** None

---

## GitHub Commander Workflows

### 8. `issue-commander`
**PRIMARY USE:** Project status, issue triage, and milestone tracking. Leverages `memory://projects/{project_number}` resources.
**Arguments:**
- `project_number` (required): GitHub Project number
- `workflow_type` (optional): `triage | milestone | roadmap` (default: triage)

### 9. `pr-commander`
**PRIMARY USE:** Comprehensive context for pull requests (summaries, review prep, retrospectives).
**Arguments:**
- `pr_number` (required): Pull request number
- `workflow_type` (optional): `summary | review | deps | changelog` (default: summary)

### 10. `actions-failure-digest`
**PRIMARY USE:** Analyze CI/CD failures from recent workflow entries, providing patterns and remediation steps.
**Arguments:** None

---

## Git Operations

### 11. `commit`
**PRIMARY USE:** High-integrity procedure for committing code changes. Runs quality gates and records context automatically.
**Arguments:** None

### 12. `quick-commit`
**PRIMARY USE:** Fast procedure for trivial changes bypassing validation gates.
**Arguments:** None

---

## Adversarial & Auditing Workflows

### 13. `adversarial-plan-review`
**PRIMARY USE:** Bootstrap an adversarial planning workflow with structured review dimensions, scoring rubric, and prior plan context.
**Arguments:**
- `topic` (required): The feature, change, or system being planned
- `depth` (optional): `light | standard | deep` (default: standard)

### 14. `adversarial-audit-code-quality`
**PRIMARY USE:** Perform an exhaustive code quality audit focusing on maintainability and SOLID principles.
**Arguments:**
- `target` (optional): File, folder, or component to audit

### 15. `adversarial-audit-security`
**PRIMARY USE:** Perform an adversarial security audit focusing on injection vectors and boundaries.
**Arguments:**
- `target` (optional): File, folder, or component to audit

### 16. `adversarial-audit-performance`
**PRIMARY USE:** Perform an algorithmic complexity and allocation audit on the target.
**Arguments:**
- `target` (optional): File, folder, or component to audit

### 17. `adversarial-audit-seo`
**PRIMARY USE:** Evaluate documentation or markup for SEO structure, drift, and limits.
**Arguments:**
- `target` (optional): File, folder, or component to audit

### 18. `adversarial-audit-skill`
**PRIMARY USE:** Review existing agent skills against current capabilities.
**Arguments:**
- `target` (optional): Skill name or path

### 19. `adversarial-audit-workflow`
**PRIMARY USE:** Review multi-agent or complex workflows for logic gaps.
**Arguments:**
- `target` (optional): Workflow name or path

### 20. `mcp-heal`
**PRIMARY USE:** Heal MCP server state or connection issues.
**Arguments:** None

### 21. `verify-work`
**PRIMARY USE:** Verify the completeness and accuracy of work performed.
**Arguments:** None
