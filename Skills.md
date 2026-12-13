# Agent Skills

Empower AI agents with deterministic operating procedures, anti-hallucination guardrails, and dynamic workflow orchestration through bundled SEP-2640 agent skills and native MCP prompts.

> [!IMPORTANT]
> **Value Proposition:** Supercharge agent behavior with native MCP Prompts and bundled agent skills. Embedding workflow instructions directly into prompts and shipping the core `memory-journal-mcp` skill ensures structured, highly reproducible, and precise agent execution.

## 1. Workflow Skills Evolved into Native MCP Prompts

> [!NOTE]
> Workflow skills (like PR reviews, issue triage, and adversarial audits) have evolved into zero-configuration native MCP Prompts, offering a deeply integrated experience. Seamlessly orchestrate complex workflows directly through our precision-engineered prompt interfaces. See the [Prompts Guide](Prompts) for the complete reference.

## 2. Bundled `memory-journal-mcp` Agent Skill & `memory://skills`

In addition to workflow prompts, the server natively bundles the `memory-journal-mcp` agent skill in `skills/memory-journal-mcp/SKILL.md` (alongside the `datadog` and `opentelemetry` observability skills described below).

### Core Capability Areas (`SKILL.md`)

The bundled `memory-journal-mcp` skill reinforces the following core capability areas for AI agents:

1. **Accessing Detailed Server Instructions** — Dynamic capability discovery via `memory://help` (tool group index), `memory://help/gotchas` (critical field notes and usage patterns), `memory://help/templates` (workflow and session summary templates), `memory://help/{group}` (per-group parameter references), and `memory://help/audit` / `memory://help/audit/{lang}` (language-specific adversarial audit gates for `typescript`, `python`, `powershell`, `go`, and `rust`).
2. **Core Agent Directives** — Session initialization rules (`memory://briefing/{+repo}` including `Assurance` audit-trust rollups without unsolicited task execution; `?pin_session=false` for secondary previews), mandatory context integrity fields (`workspace_id`, `session_id`, `project_number`, `impact_score`, `getAuditTrust`-grounded `trust_score` with a `0.25` unaudited baseline, `validation_status`, and canonical `relationships`), audit ledger recording & inspection via `mj.git.{recordAuditRun,getAuditTrust,listAuditRuns}` (see [Audit-Driven Trust](Audit-Driven-Trust)), lightweight mid-task context recovery via `memory://agent-context/{+repo}` (append `?session_id=<conversation-id>` after context compaction; avoid bare `memory://agent-id` in multi-repo workspaces), stateless repository tree discovery via `memory://repo-map/{+repo}` (omit `pin_session`), and 14-day neighborhood scanning via `memory://graph/{+repo}`.
3. **Commit Integration & Entry Creation** — Standardized commit journaling (`commit-narrative` tag, `auto_context` with non-empty `commits` array, required `--impact`, and `memory-journal-mcp commit` auto-computed `--confidence` grounded in `audit_runs` + staged SHA-ancestry freshness).
4. **Session Summary Guardrails** — Strict structural enforcement for `"session-summary"` (`entry_type: "retrospective"`) entries requiring the exact 4 top-level sections (`## Accomplished`, `## Unfinished / Blocked`, `## Context for Next Session`, and `## Commits`), and requiring a non-empty `commits` array whenever `auto_context` is provided.
5. **Tool Execution & Lifecycle Rules** — Prioritizing MCP Code Mode (`mj_execute_code`) for token efficiency and using `update_configuration` for zero-restart runtime hot-reloading of tool filters (`tool_filter`) and briefing settings.

### Discovery & Customization

- **SEP-2640 & Resource Discovery:** The bundled skills are served via SEP-2640 (`skills/list`, `skills/get`, `skill://<name>/SKILL.md`) and indexed automatically via the `memory://skills` resource (with `source: 'shipped'`).

### Bundled Observability Skills (`datadog` & `opentelemetry`)

- **`datadog`:** Datadog guidance centered on the dashboards, OpenMetrics Autodiscovery, and log configs shipped with this project (`examples/observability/`, `test-server/infrastructure/`), plus the upstream MIT-licensed [`datadog-labs/agent-skills`](https://github.com/datadog-labs/agent-skills) `dd-*` sub-skills (`dd-pup`, `dd-monitors`, `dd-logs`, `dd-apm`, `dd-audit`, `dd-docs`, and more) and `agent-observability/*` sub-skills (`agent-observability-eval-bootstrap`, `agent-observability-eval-pipeline`, `agent-observability-experiment-analyzer`, `agent-observability-experiment-py-bootstrap`, `agent-observability-session-classify`, `agent-observability-trace-rca`) served as nested SEP-2640 skills (`skill://datadog/dd-pup/SKILL.md`, `skill://datadog/agent-observability/agent-observability-trace-rca/SKILL.md`). Sub-skill `name`/`description` frontmatter was adjusted only to satisfy SEP-2640 discovery rules.
- **`opentelemetry`:** OTLP, `gen_ai.*` semantic conventions, cumulative-monotonic-sum invariants, Prometheus `/metrics` hygiene, and the server's metrics/audit telemetry.
- `memory://skills` lists the three top-level skills; `skills/list` also exposes the nested `datadog/dd-*` and `datadog/agent-observability/*` skills.
- **Custom User Skills:** You can also point the server to a custom skills directory using `--skills-dir` or `SKILLS_DIR_PATH`. Top-level subdirectories containing `<name>/SKILL.md` are indexed in `memory://skills` alongside the three shipped skills (with `source: 'user'`, overriding shipped skills of the same name; custom directories do not alter SEP-2640 `skills/list` / `skills/get`).
- **Security:** When reading `memory://skills`, host filesystem paths are stripped from the response (`{ configured: true, count, skills: [{ name, excerpt, source }], _meta: { tokenEstimate } }`). See [Resources](Resources) for details.
