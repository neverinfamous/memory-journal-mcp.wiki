# Prompts Guide

Complete guide to the 8 interactive workflow prompts available in Memory Journal.

These prompts enable AI to access your complete project context across fragmented threads. They have been optimized to heavily rely on dynamic `memory://` resources rather than injecting thousands of tokens directly, saving you massive token costs.

Prompts are accessed through your MCP client's prompt palette (type `/` in Cursor).

---

## 1. `time-period-analysis`

**PRIMARY USE:** Analyze journal entries over a specific time period. Replaces legacy standup, retro, and weekly digest prompts with a single unified, token-efficient interface.

**Arguments:**
- `period_type` (required): `standup | weekly | retro | custom`
- `start_date` (optional): Start date (YYYY-MM-DD)
- `end_date` (optional): End date (YYYY-MM-DD)

**When to Use:**
- Daily standup preparation (`period_type: standup`)
- Weekly digests (`period_type: weekly`)
- Sprint retrospectives (`period_type: retro`)

---

## 2. `goal-tracker`

**PRIMARY USE:** Track progress on goals and milestones from significant journal entries.

**Arguments:** None

**When to Use:**
- Performance reviews
- Celebrating wins
- Evaluating milestone trajectories

---

## 3. `session-summary`

**PRIMARY USE:** Create a perfectly-formatted session summary entry capturing accomplishments, blockers, context, and commits.

**Arguments:**
- `target` (optional): `personal | team` (default: personal)

**When to Use:**
- At the end of a deep-work session
- Handing off context to the next day or a teammate
- Summarizing a pairing session (using `target: team`)

---

## 4. `pr-workflow`

**PRIMARY USE:** Comprehensive context for pull requests (summaries, review prep, retrospectives). By leveraging `memory://prs/{pr_number}` resources, this prompt avoids injecting unbounded json context.

**Arguments:**
- `pr_number` (required): Pull request number
- `workflow_type` (optional): `summary | review | retro` (default: summary)

**When to Use:**
- Before reviewing a PR (`workflow_type: review`)
- Summarizing your PR for a description (`workflow_type: summary`)
- Post-merge retrospectives (`workflow_type: retro`)

---

## 5. `project-workflow`

**PRIMARY USE:** Project status and milestone tracking. Leverages `memory://projects/{project_number}` resources.

**Arguments:**
- `project_number` (required): GitHub Project number
- `workflow_type` (optional): `status | milestone` (default: status)

**When to Use:**
- Generating stakeholder status reports
- Sprint planning and velocity tracking

---

## 6. `actions-failure-digest`

**PRIMARY USE:** Analyze CI/CD failures from recent workflow entries, providing patterns and remediation steps.

**Arguments:** None

**When to Use:**
- Debugging pipeline failures
- Identifying flaky tests or recurring CI bottlenecks

---

## 7. `adversarial-plan-review`

**PRIMARY USE:** Bootstrap an adversarial planning workflow with structured review dimensions, scoring rubric, and prior plan context from the journal.

**Arguments:**
- `topic` (required): The feature, change, or system being planned
- `depth` (optional): `light | standard | deep` (default: standard)

**When to Use:**
- Major architecture changes
- Security-critical implementations
- Refining a complex design doc

---

## 8. `flag-dashboard`

**PRIMARY USE:** Triage active team flags with priority assessment and resolution guidance.

**Arguments:**
- `flag_type` (optional): Filter to a specific flag type (e.g., `blocker`, `needs_review`).

**When to Use:**
- Starting the day to unblock teammates
- Reviewing open requests
