# Prompts Guide

Orchestrate complex development lifecycles, automated quality gates, and multi-pass adversarial audits with zero-config MCP workflow prompts powered by live project memory.

> [!TIP]
> **Value Proposition:** Memory Journal's workflow prompts surgically retrieve exact project context without flooding your AI's token limits, letting you drive complex operations—from PR reviews to architectural audits—with perfect historical awareness.

The definitive guide to the expansive suite of interactive workflow prompts available in Memory Journal, designed to surgically inject context and supercharge your AI operations.

These prompts enable AI to access your complete project context across fragmented threads. They have been optimized to heavily rely on dynamic `memory://` resources rather than injecting thousands of tokens directly, saving you massive token costs.

Prompts are accessed through your MCP client's prompt palette (type `/` in Cursor).

---

## Core Workflows

> [!NOTE]
> Digest-aware analytics prompts (`prepare-standup`, `prepare-retro`, and `weekly-digest`) automatically inject `[Analytics Context]` (activity growth trend, significance spikes, and stale project alerts) when a persisted analytics snapshot is available.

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
**PRIMARY USE:** Guided database pruning, graph verification, episodic-to-semantic compaction (`CMS-02` NREM Consolidation), and multi-agent audit workflow.
**Arguments:**
- `lookback` (optional): Number of recent entries to inspect for unverified status (`1`–`2000`, default: `10`)
- `limit` (optional): Entry processing cap (`0` = unlimited across all time, or `1`–`50000`, default: `500` or `0` in `full`/`autoRun` mode)
- `project` (optional): Target project name or number (omit to optimize all projects globally)
- `autoRun` (optional): `"true"` | `"false"` (default: `"false"`) — execute all phases including Multi-Agent Domain Audit without interactive stopping
- `mode` (optional): `"quick"` | `"targeted"` | `"full"` (default: `"quick"`)
- `targetDimension` (optional): `"unassigned"` | `"relationships"` | `"scores"` | `"tags"` | `"all"` (default: `"all"`)

### `project-setup`
**PRIMARY USE:** Guide for initializing and registering a new project in the memory-journal-mcp global registry.
**Arguments:** None

---

## Entry Management & Session Handoff

### `create-entry`
**PRIMARY USE:** Create a structured mid-thread journal entry without interrupting context flow.
**Arguments:** None

### `update-entry`
**PRIMARY USE:** Safely update an existing mid-thread entry or session summary. The server pre-fetches the latest entry as the default target (if the user did not specify an ID in chat) and embeds its ID, version, type, tags, and content directly into the prompt payload so no extra `get_entry_by_id` call is needed.
**Arguments:** None

### `session-summary`
**PRIMARY USE:** Create a perfectly-formatted session summary entry (`entry_type: "retrospective"`) structured around `## Accomplished`, `## Unfinished / Blocked`, `## Context for Next Session`, and `## Commits` headers (enforced by `CreateEntrySchema` and `TeamCreateEntrySchema`; in Code Mode (`mj_execute_code`), `healSessionSummaryContent` normalizes synonym headers such as `## Accomplishments` -> `## Accomplished`, `## Blockers` -> `## Unfinished / Blocked`, and `## Next Steps` -> `## Context for Next Session`, deduplicates repeated headers, and auto-appends `- None` placeholders for missing headers, whereas direct MCP calls to `create_entry` / `team_create_entry` auto-heal `entry_type: "session-summary"` -> `"retrospective"` + tag `"session-summary"` and strictly validate the 4 required headers). When `auto_context` is supplied, its `commits` array must be non-empty; also mandates validation and heuristic scoring (confidence/impact) metrics.
**Arguments:** None

### `create-team-entry`
**PRIMARY USE:** Create a structured mid-thread team journal entry.
**Arguments:** None

### `update-team-entry`
**PRIMARY USE:** Safely update an existing team entry or team session summary. The server pre-fetches the latest team entry as the default target (if the user did not specify an ID in chat) and embeds its ID, version, type, tags, and content directly into the prompt payload so no extra `get_entry_by_id` / `team_get_entry_by_id` call is needed.
**Arguments:** None

### `team-session-summary`
**PRIMARY USE:** Create a formatted team session summary entry.
**Arguments:** None

---

## GitHub Commander Workflows

### `issue-commander`
**PRIMARY USE:** Project status, issue triage, and milestone tracking. Leverages `memory://projects/{project_number}/timeline` resources.
**Arguments:**
- `project_number` (optional): GitHub Project number (when omitted, renders `{project_number}` placeholders instructing the agent to infer from the user's request or ask)
- `workflow_type` (optional): `triage | milestone | roadmap` (default: triage)
*(Note: Optional parameters are accepted dynamically by the prompt handler while MCP registration omits required `argsSchema` for zero-config invocation.)*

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
- `pr_number` (optional): Pull request number (when omitted, renders `{pr_number}` placeholders instructing the agent to infer from the user's request or ask)
- `workflow_type` (optional): `summary | review | deps | changelog` (default: summary)
*(Note: Optional parameters are accepted dynamically by the prompt handler while MCP registration omits required `argsSchema` for zero-config invocation.)*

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
**Arguments:**
- `validation` (optional): Validation level (`lint | none | full`, default: `lint`)

### `quickcommit`
**PRIMARY USE:** Quick commit workflow for configuration, documentation, Markdown, and text files. Skips validation gates and commits directly.
**Arguments:** None

---

## Adversarial Review & Audit Workflows

### `adversarial-plan-review`
**PRIMARY USE:** Bootstrap an adversarial planning workflow with structured review dimensions, scoring rubric, and prior plan context.
**Arguments:**
- `topic` (optional): The feature, change, or system being planned
- `depth` (optional): `light | standard | deep` (default: standard)
- `copilot` (optional): `"true"` | `"false"` (default: `"false"`) — opt-in Stage 2.5 GitHub Copilot CLI validation

> [!NOTE]
> All `adversarial-*` audit prompts below accept `copilot` (`"true"` | `"false"`, default `"false"` — opt-in Copilot CLI external validation) and enforce a HITL verification gate before any changes are applied. Additionally, `adversarial-audit-code-quality`, `adversarial-audit-security`, `adversarial-audit-performance`, and `adversarial-audit-skill` orchestrate parallel `research` subagents for deep decomposition, while the code-quality, security, and performance audits enforce domain-specific **Mandatory Deep Gates** (AST/type-safety, OWASP/CWE taint analysis, and algorithmic/I/O profiling) before the HITL approval gate.

### `adversarial-audit-code-quality`
**PRIMARY USE:** Multi-pass adversarial code quality audit (linting, technical debt, consistency).
**Arguments:**
- `target` (optional): File, folder, or component to audit
- `copilot` (optional): Enable GitHub Copilot CLI secondary validation (`"true"` or `"false"`)

### `adversarial-audit-security`
**PRIMARY USE:** Multi-pass adversarial security audit (threat modeling, attack surfaces).
**Arguments:**
- `target` (optional): File, folder, or component to audit
- `copilot` (optional): Enable GitHub Copilot CLI secondary validation (`"true"` or `"false"`)

### `adversarial-audit-performance`
**PRIMARY USE:** Multi-pass adversarial performance audit (profiling, stress-testing).
**Arguments:**
- `target` (optional): File, folder, or component to audit
- `copilot` (optional): Enable GitHub Copilot CLI secondary validation (`"true"` or `"false"`)

### `adversarial-audit-seo`
**PRIMARY USE:** Adversarial SEO audit (technical, semantic HTML, ARIA, structured data, Core Web Vitals).
**Arguments:**
- `target` (optional): File, folder, or component to audit
- `copilot` (optional): Enable GitHub Copilot CLI secondary validation (`"true"` or `"false"`)

### `adversarial-audit-skill`
**PRIMARY USE:** Multi-pass adversarial skill audit (research, evaluate triggers, stress-test).
**Arguments:**
- `target` (optional): Skill name or path
- `copilot` (optional): Enable GitHub Copilot CLI secondary validation (`"true"` or `"false"`)

### `adversarial-audit-workflow`
**PRIMARY USE:** Multi-pass adversarial workflow audit (clarity, safety gates, loop prevention).
**Arguments:**
- `target` (optional): Workflow name or path
- `copilot` (optional): Enable GitHub Copilot CLI secondary validation (`"true"` or `"false"`)

---

## Autonomous Healing & Supervision

### `mcp-heal`
**PRIMARY USE:** Guide for modifying MCP codebase to proactively prevent, mitigate, and heal LLM hallucinations.
**Arguments:** None

### `cms-rem-supervisor`
**PRIMARY USE:** REM Meta-Cognitive Supervisor & Self-Adaptation workflow (`CMS-04`). Audits recent NREM consolidation (`CMS-02`) mutations and soft-deletions, mines cross-run telemetry and unresolved blockers, and enforces the Dirty-Tree Conditional Single-Pass Validation Gate.
**Arguments:**
- `lookbackHours` (optional): Hours to look back for CMS-02 maintenance entries and soft-deleted entries (`1`–`168`, default: `24`)
- `autoRestore` (optional): `"true"` | `"false"` (default: `"true"`) — automatically restore any high-significance entry erroneously soft-deleted
