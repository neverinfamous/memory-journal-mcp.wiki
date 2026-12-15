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
**PRIMARY USE:** Guided database pruning, graph verification, episodic-to-semantic compaction (`CMS-02` NREM Consolidation), and multi-agent audit workflow. In `mode: "full"` / `autoRun: "true"` (`limit: 0`), executes unattended closed-loop, self-improving NREM maintenance across `workspace_id: "*"` (batches `<= 30` with `auto_index: false` for metadata/archive updates, `semantic-summary` >14d compaction, concrete-scope `linkEntries`/`unlinkEntries`, global `mergeTags`, per-project Team DB parity (`teamLinkEntries`/`teamUnlinkEntries`), and physical SQLite maintenance via `optimizeDatabase`).
**Arguments:**

- `lookback` (optional): Number of recent entries to inspect for unverified status (`1`–`2000`, default: `10`)
- `limit` (optional): Entry processing cap (`0` = unlimited across all time, or `1`–`50000`, default: `500` or `0` in `full`/`autoRun` mode)
- `project` (optional): Target project name or number (omit to optimize all projects globally)
- `autoRun` (optional): `"true"` | `"false"` (default: `"false"`) — execute all phases including Multi-Agent Domain Audit without interactive stopping
- `mode` (optional): `"quick"` | `"targeted"` | `"full"` (default: `"quick"`)
- `targetDimension` (optional): `"unassigned"` | `"relationships"` | `"scores"` | `"tags"` | `"legacy-commits"` | `"all"` (default: `"all"`) — under `"scores"` / `"all"`, **Trust Calibration** preserves live `0.25–1.00` `trust_score` values computed by `commit` or `mj.git.getAuditTrust`, zeroes `validation_status: 'failed'` entries where `trust_score !== 0`, backfills missing or out-of-range scores via `mj.git.getAuditTrust`, and never inflates unaudited `0.25–0.89` commit narratives to `0.90–1.00` (see [Audit-Driven Trust](Audit-Driven-Trust))

### `project-setup`
**PRIMARY USE:** Guide for initializing and registering a new project in the memory-journal-mcp global registry.
**Arguments:** None

---

## Entry Management & Session Handoff

### `create-entry`
**PRIMARY USE:** Create a structured mid-thread journal entry without interrupting context flow.
**Arguments:**

- `workspace_id` (optional): Target workspace ID (rejects `*`)
- `project_number` (optional): Target GitHub project number

### `update-entry`
**PRIMARY USE:** Safely update an existing mid-thread entry or session summary. The server pre-fetches the latest entry as the default target (if the user did not specify an ID in chat) and embeds its ID, version, type, tags, and content directly into the prompt payload so no extra `get_entry_by_id` call is needed.
**Arguments:**

- `workspace_id` (optional): Target workspace ID (rejects `*`)
- `project_number` (optional): Target GitHub project number

### `session-summary`
**PRIMARY USE:** Create a perfectly-formatted session summary entry (`entry_type: "retrospective"`) structured around `## Accomplished`, `## Unfinished / Blocked`, `## Context for Next Session`, and `## Commits` headers (enforced by `CreateEntrySchema` and `TeamCreateEntrySchema`; with default agent healing enabled (`MCP_AGENT_HEALING !== 'false'`), both Code Mode (`mj_execute_code`) and direct MCP calls to `create_entry` / `team_create_entry` run `applyArgInterceptions`: `synthesizeEntryMutationFields` (`ENTRY_TYPE_ALIASES`) rewrites `entry_type: "session-summary"` -> `"retrospective"`, and `applyBatchAndMutationInterceptions` invokes `healSessionSummaryContent` whenever `"session-summary"` is in `tags` or `entry_type === "retrospective"`—normalizing synonym headers such as `## Accomplishments` -> `## Accomplished`, `## Blockers` -> `## Unfinished / Blocked`, and `## Next Steps` -> `## Context for Next Session`, deduplicating repeated headers, and appending missing headers (`## Accomplished` → `- `, `## Unfinished / Blocked` → `- None`, `## Context for Next Session` → `- `, `## Commits` → `- None`) even on heading-free prose. In Code Mode (`mj_execute_code`), worker-side `invokeRpc` runs `applyArgInterceptions` first before sending the RPC to the host (rewriting `entry_type: "session-summary"` -> `"retrospective"` and calling `healSessionSummaryContent` with `normalizeSynonyms: true` and `usePeriodOnNone: false` whenever `"session-summary"` is in `tags` or `entry_type === "retrospective"`); next, host-side `normalizeParams` runs (converting camelCase keys, mapping `ENTRY_TYPE_ALIASES` including `entry_type: "session-summary"` -> `"retrospective"`, auto-adding `entry_type: "retrospective"` and `tags: ["session-summary"]` when both `## Accomplished` and `## Unfinished / Blocked` headers are present, and running `healSessionSummaryContent` with `normalizeSynonyms: false` and `usePeriodOnNone: true` when `tags` includes `"session-summary"`—filling still-missing canonical headers with `- None.` if worker-side `applyArgInterceptions` did not already trigger), before the secure Code Mode dispatcher (`createContextualSecureDispatcher` -> `normalizeDispatchParams` -> `invokeToolWithGuards`) invokes `tool.handler` directly (bypassing host-side `callTool` and a second `applyArgInterceptions`) and runs strict Zod validation (`CreateEntrySchema` / `TeamCreateEntrySchema` -> `healAgentHallucinations` -> `healSessionSummaryPayload`). Callers invoking direct MCP tools without `tags` should pass `tags: ["session-summary"]` explicitly (`applyArgInterceptions` does not synthesize `tags` from `entry_type: "retrospective"` or headers, whereas direct `CreateEntrySchema`/`TeamCreateEntrySchema` parsing bypassing `applyArgInterceptions` adds `"session-summary"` via `entry_type: "session-summary"` aliasing and restricts `healSessionSummaryContent(..., { normalizeSynonyms: true, usePeriodOnNone: true })` to payloads containing a Markdown heading matching `/^#+\s+/m`; `MCP_AGENT_HEALING=false` strictly rejects non-canonical or heading-free payloads). When `auto_context` is supplied, its `commits` array must be non-empty; also mandates `validation_status`, `impact_score`, and audit-driven `trust_score` assurance grounding (`0.25` unaudited baseline via `get_audit_trust`, `0.00` on failed validation or open Critical findings; see [Audit-Driven Trust](Audit-Driven-Trust)).
**Arguments:**

- `workspace_id` (optional): Target workspace ID (rejects `*`)
- `project_number` (optional): Target GitHub project number

### `create-team-entry`
**PRIMARY USE:** Create a structured mid-thread team journal entry.
**Arguments:**

- `workspace_id` (optional): Target workspace ID (rejects `*`)
- `project_number` (optional): Target GitHub project number

### `update-team-entry`
**PRIMARY USE:** Safely update an existing team entry or team session summary. The server pre-fetches the latest team entry as the default target (if the user did not specify an ID in chat) and embeds its ID, version, type, tags, and content directly into the prompt payload so no extra `get_entry_by_id` / `team_get_entry_by_id` call is needed.
**Arguments:**

- `workspace_id` (optional): Target workspace ID (rejects `*`)
- `project_number` (optional): Target GitHub project number

### `team-session-summary`
**PRIMARY USE:** Create a formatted team session summary entry.
**Arguments:**

- `workspace_id` (optional): Target workspace ID (rejects `*`)
- `project_number` (optional): Target GitHub project number

---

## GitHub Commander Workflows

### `issue-commander`
**PRIMARY USE:** Project status, issue triage, and milestone tracking. Leverages `memory://projects/{number}/timeline` resources.
**Arguments:**

- `project_number` (optional): GitHub Project number
- `workflow_type` (optional): Workflow mode (`triage | milestone`, default: `triage`)

### `project-status-summary`
**PRIMARY USE:** Quick overview of the current status of a GitHub project.
**Arguments:**

- `project_number` (optional): GitHub Project number

### `project-milestone-tracker`
**PRIMARY USE:** Detailed tracking of milestones for a GitHub project.
**Arguments:**

- `project_number` (optional): GitHub Project number

### `pr-commander`
**PRIMARY USE:** Comprehensive context for pull requests (summaries, review prep, retrospectives).
**Arguments:**

- `pr_number` (optional): Pull request number
- `workflow_type` (optional): Workflow mode (`summary | review | dependencies`, default: `summary`)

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
**PRIMARY USE:** Guided high-integrity procedure for committing code changes via `memory-journal-mcp commit` (or `git commit` fallback). Directs validation gates (`lint` / `full` / `none`), required `--impact` and optional auto-computed `--confidence` / `--validation` scoring trailers (grounded in `audit_runs` + staged SHA-ancestry freshness with `0.25` unaudited baseline), and optional `--journal` entry creation.
**Arguments:**

- `validation` (optional): Validation level (`lint | none | full`, default: `lint`)

### `quickcommit`
**PRIMARY USE:** Fast-path commit workflow (`--validation none`, `--no-history` for trivial edits) for configuration, documentation, Markdown, and text files via `memory-journal-mcp commit`.
**Arguments:** None

---

## Adversarial Review & Audit Workflows

### `adversarial-plan-review`
**PRIMARY USE:** Bootstrap an adversarial planning workflow with Shift-Left Design Gates (schema, SQLite, security, watch-list boundaries), scoring rubric, and prior plan context.
**Arguments:**

- `topic` (optional): The feature, change, or system being planned
- `depth` (optional): `light | standard | deep` (default: standard)
- `language` (optional): `auto | typescript | python | powershell | go | rust | polyglot` (aliases `ts`/`js`, `py`, `ps1`/`pwsh`, `golang`, `rs`; default `auto`) — injects language-specific audit gates matching `memory://help/audit/{lang}`
- `copilot` (optional): `"true"` | `"false"` (default: `"false"`) — opt-in Phase 4 external GitHub Copilot CLI validation
- `workspace_id` (optional): Target workspace ID for prior review context
- `project_number` (optional): Target GitHub project number for prior review context

> [!NOTE]
> All `adversarial-*` audit prompts below accept `copilot` (`"true"` | `"false"`, default `"false"` — opt-in Copilot CLI external validation), apply **Shift-Left Audit-to-Prevention Graduation** (`AP*`/`SP*` and ESLint/hook/test graduation) across 5 concrete language profiles (`typescript`, `python`, `powershell`, `go`, `rust`) plus `auto`/`polyglot` paired with `memory://help/audit/{lang}`, and enforce a HITL verification gate before any changes are applied. `adversarial-audit-code-quality`, `adversarial-audit-security`, and `adversarial-audit-performance` orchestrate parallel read-only subagents for deep decomposition (partitioned by subsystem, trust boundary, or architectural domain), enforce domain-specific **Mandatory Deep Gates** (Mandatory Deep-Quality Detectors, Mandatory Deep-Security Gates, and Mandatory Deep-Performance Gates) before the HITL approval gate, and close by instructing agents to omit manual `--confidence` on `memory-journal-mcp commit` when validation passes and record the completed audit via `mj.git.recordAuditRun` (`audit_kind`, `scope_paths`, `head_sha`, `pass_count`, `outcome`, `open_counts`, `fixed_counts`, `entry_id?`, `model?`) whenever a registered `(workspace_id, project_number)` pair exists (see [Audit-Driven Trust](Audit-Driven-Trust)). Meanwhile, `adversarial-audit-seo` and `adversarial-audit-skill` spawn read-only subagents for large targets or research phases, and `adversarial-build-skill` runs a single independent read-only subagent review via `adversarial-audit-skill`.

### `adversarial-audit-code-quality`
**PRIMARY USE:** Multi-pass adversarial code quality audit (linting, technical debt, consistency).
**Arguments:**

- `target` (optional): File, folder, or component to audit
- `language` (optional): `auto | typescript | python | powershell | go | rust | polyglot` (aliases `ts`/`js`, `py`, `ps1`/`pwsh`, `golang`, `rs`; default `auto`) — injects language-specific audit gates matching `memory://help/audit/{lang}`
- `copilot` (optional): Enable GitHub Copilot CLI secondary validation (`"true"` or `"false"`)
- `workspace_id` (optional): Target workspace ID for prior audit context
- `project_number` (optional): Target GitHub project number for prior audit context

### `adversarial-audit-security`
**PRIMARY USE:** Multi-pass adversarial security audit (threat modeling, attack surfaces).
**Arguments:**

- `target` (optional): File, folder, or component to audit
- `language` (optional): `auto | typescript | python | powershell | go | rust | polyglot` (aliases `ts`/`js`, `py`, `ps1`/`pwsh`, `golang`, `rs`; default `auto`) — injects language-specific audit gates matching `memory://help/audit/{lang}`
- `copilot` (optional): Enable GitHub Copilot CLI secondary validation (`"true"` or `"false"`)
- `workspace_id` (optional): Target workspace ID for prior audit context
- `project_number` (optional): Target GitHub project number for prior audit context

### `adversarial-audit-performance`
**PRIMARY USE:** Multi-pass adversarial performance audit (profiling, stress-testing).
**Arguments:**

- `target` (optional): File, folder, or component to audit
- `language` (optional): `auto | typescript | python | powershell | go | rust | polyglot` (aliases `ts`/`js`, `py`, `ps1`/`pwsh`, `golang`, `rs`; default `auto`) — injects language-specific audit gates matching `memory://help/audit/{lang}`
- `copilot` (optional): Enable GitHub Copilot CLI secondary validation (`"true"` or `"false"`)
- `workspace_id` (optional): Target workspace ID for prior audit context
- `project_number` (optional): Target GitHub project number for prior audit context

### `adversarial-audit-seo`
**PRIMARY USE:** Adversarial SEO audit (technical, semantic HTML, ARIA, structured data, Core Web Vitals).
**Arguments:**

- `target` (optional): File, folder, or component to audit
- `copilot` (optional): Enable GitHub Copilot CLI secondary validation (`"true"` or `"false"`)
- `workspace_id` (optional): Target workspace ID for prior audit context
- `project_number` (optional): Target GitHub project number for prior audit context

### `adversarial-audit-skill`
**PRIMARY USE:** Multi-pass adversarial skill audit (research, evaluate triggers, stress-test).
**Arguments:**

- `target` (optional): Skill name or path
- `copilot` (optional): Enable GitHub Copilot CLI secondary validation (`"true"` or `"false"`)
- `workspace_id` (optional): Target workspace ID for prior audit context
- `project_number` (optional): Target GitHub project number for prior audit context

### `adversarial-build-skill`
**PRIMARY USE:** Author, refine, and trigger-tune an agent skill (2026 `agentskills.io` frontmatter, progressive disclosure, negative triggers, trigger evals, and validation). Companion to `adversarial-audit-skill`.
**Arguments:**

- `target` (optional): Existing skill path to refine, or the name and purpose of a new skill
- `copilot` (optional): Enable GitHub Copilot CLI secondary validation (`"true"` or `"false"`)
- `workspace_id` (optional): Target workspace ID for prior skill-build context
- `project_number` (optional): Target GitHub project number for prior skill-build context

---

## Autonomous Healing & Supervision

> [!TIP]
> See the **[Automations Guide](Automations)** to configure `optimize-journal` (`CMS-02`) and `cms-rem-supervisor` (`CMS-04`) as unattended nightly background tasks in Antigravity, Cursor, or CLI cron jobs.

### `cms-rem-supervisor`
**PRIMARY USE:** Closed-loop, self-improving REM Meta-Cognitive Supervisor workflow (`CMS-04`). Audits recent NREM consolidation (`CMS-02`) mutations and soft-deletions, mines cross-run telemetry and unresolved blockers, proactively implements bug/prompt/tool/schema/instruction/doc improvements noticed during the run, and enforces the Targeted Code-vs-Docs Single-Pass Validation Gate.
**Arguments:**

- `lookbackHours` (optional): Hours to look back for CMS-02 maintenance entries and soft-deleted entries (`1`–`168`, default: `24`)
- `autoRestore` (optional): `"true"` | `"false"` (default: `"true"`) — automatically restore any high-significance entry erroneously soft-deleted
