# 📝 Session Lifecycle (Briefings & Summaries)

> [!TIP]
> **Value Proposition:** Session briefings and structured retrospectives give the next session a written handoff of what finished, what is blocked, and which commits were involved.

---

## ✨ Why The Session Lifecycle Matters

Session briefings and structured retrospectives give the next session a written handoff of what finished, what is blocked, and which commits were involved.

---

## 📋 The Session Briefing

When starting a new session, users can trigger the `load-briefing` prompt to have the agent read the **Memory Journal Briefing** via the `memory://briefing` (or `memory://briefing/{+repo}`) resource.

> [!TIP]
> **Mid-Session Context Recovery:** If an agent loses track of the active `project_number` or `workspace_id` mid-session, query the lightweight repo-scoped `memory://agent-context/{+repo}` resource (append `?session_id=<conversation-id>` after context compaction to list link targets, or `?pin_session=false` to inspect another repo without pinning; avoid unscoped `memory://agent-id` in multi-repo setups) rather than reloading the full `memory://briefing`.

The briefing assembles a live contextual snapshot. See [Session Briefings](Session-Briefings) for the full row-by-row reference, graph pivots, stale-anchor workflow, and tuning; the highlights are:

- **Journal Health & Guardrails**: `memory://briefing` surfaces 14-day unlinked-entry alerts (recommending `relationships` / `link_entries`, or `optimize-journal` in legacy `--no-briefing-graph` mode) and deprecation warnings, while built-in issue logging (`logs/agent-issues.jsonl`) and `session-summary` `## Unfinished / Blocked` capture server friction for `CMS-04` (`cms-rem-supervisor`). Tagging recurring tooling, CLI, hook, skill, rule, or MCP friction with `agent-friction` (on a `session-summary`, `technical_note`, or `commit --journal --tags agent-friction`) feeds optional daily cross-repo `CMS-11` triage (see [Automations](Automations)).
- **GitHub State**: Active PRs, CI monitor status, and issue counts.
- **Recent Journal Context**: In `memory://briefing`, surfaces the latest `session-summary` entry ID, type, link degree badge (when graph pivots are enabled), and headline preview so the agent can inspect `#id` for `## Unfinished / Blocked` and `## Context for Next Session`.
- **Audit-Driven `Assurance` Rollup**: Surfaces live workspace trust (`0.25` unaudited baseline up to `1.00`, or `0.00 (🚨 Critical open · ...)`), Big Four + supplementary `audit_profile` coverage, and drifted-file counts from the SQLite `audit_runs` ledger (see [Audit-Driven Trust](Audit-Driven-Trust)).
- **Git History & Velocity**: Recent Git commits are displayed with aggregate velocity (`Velocity (N): X high · Y low`) and commit→entry links (`→#<id>`), while `briefingImportanceThreshold` filters low-importance personal journal entries in the briefing (only the `Summary:` fetch up to `briefingSummaries` unconditionally bypasses `briefingImportanceThreshold`; overflow `session-summary` entries considered for `Latest:` still pass through `filterImportant`).
- **Live Repo & Code Map Pointers**: Surfaces a compact `Map: memory://repo-map/{+repo}` pointer (and conditional `Code map: <path>` when `code-map.md`, `test-server/code-map.md`, or `docs/code-map.md` exists — emitting 0 tokens when absent) so agents can pull bounded file trees with live file counts, single-pass git recency, and SQLite `entry_anchors` on demand (see [Resources](Resources)).
- **Active Workspace Details**: Active projects, environment configurations, and metrics.

---

## 🚀 Bootstrapping a Workspace

Before you can effectively record session summaries for a project, the workspace must be registered. Workspaces are not implicitly created; they must be explicitly bootstrapped to establish the tracking metadata and boundaries.

You can bootstrap a workspace using:

- **CLI:** `memory-journal-mcp project create "my-project" --path "/path/to/repo" --number 123 [--db <path>]`
- **MCP Code Mode:** `mj.admin.registerProject({ name: "my-project", absolute_path: "/path/to/repo", project_number: 123 })`

Once bootstrapped, the `workspace_id` is automatically tracked and injected into your session briefings.

---

## 🛠️ How to Create a Session Summary

At the end of a productive session, agents should record a session summary. You can create a personal summary or a team summary if you're collaborating in a shared workspace.

### Option 1: MCP Code Mode / MCP Tool (Recommended)
Execute directly in Code Mode via `mj.core.createEntry` (`create_entry`) or `mj.team.teamCreateEntry` (`team_create_entry`):
```javascript
await mj.core.createEntry({
  content: "## Accomplished\n- ...\n\n## Unfinished / Blocked\n- None\n\n## Context for Next Session\n- ...\n\n## Commits\n- `<sha>`",
  entry_type: "retrospective",
  tags: ["session-summary", "architecture"],
  auto_context: { type: "session-commits", commits: ["<sha>"], branch: "main" },
  impact_score: 0.8,
  trust_score: 0.9,
  validation_status: "passed",
  // Note: share_with_team: true already mirrors auto_context, session_id, and anchors;
  // call mj.team.teamCreateEntry (team_create_entry) directly when persisting team-DB relationships or auto_link edges.
});
```

### Option 2: CLI Scratch File (YAML Frontmatter or `--metadata`)
`memory-journal-mcp entry create --file <scratch_dir>/session-summary.md` natively parses YAML frontmatter (`--- ... ---`) directly from the Markdown file (or accepts a companion `--metadata` JSON file):

**Standard Session Summary:**
```bash
memory-journal-mcp entry create \
  --file <scratch_dir>/session-summary.md \
  [--metadata <scratch_dir>/metadata.json]
```

**Team Session Summary:**
If you are prompted to run the `team-session-summary` prompt for a shared workspace, simply append the `--team` flag:
```bash
memory-journal-mcp entry create --team \
  --file <scratch_dir>/session-summary.md \
  [--metadata <scratch_dir>/metadata.json]
```

### Required Fields & Metadata (`metadata.json` / YAML Frontmatter)

To ensure high-fidelity context retrieval, every session summary MUST define the following fields accurately:

- `type`: Must be exactly `"retrospective"`.
- `tags`: Must include `"session-summary"`, alongside 2-3 relevant domain tags (e.g., `"architecture"`, `"refactor"`). Include `"agent-friction"` when the session hit recurring tooling or workflow friction so it stays protected from auto-prune (when configured) and is picked up by optional daily `CMS-11` triage.
- `project`: Positive integer GitHub Project number (e.g., `5` or `p5`; optional, auto-resolved from the active workspace; repository names go in `workspace` / `workspace_id`).
- `impact`: Decimal score (0.0 - 1.0) analyzing blast radius (e.g., 0.9+ for core architecture, 0.1 for simple docs).
- `trust`: Decimal score (0.0 - 1.0) reflecting audit-driven verification rigor (`0.00` failed validation or open Critical findings, `0.25` unaudited baseline / `validation_status: "none"`, `0.6–0.8` partial/decayed audit coverage with passing gates, `0.85–1.0` converged Big Four + `audit_profile` runs; queryable via `get_audit_trust`).
- `validation_status`: `"passed"`, `"none"`, or `"failed"`.
  Note: The schema DB field 'validation_status' (passed | none | failed) is distinct from the commit prompt's input argument 'validation' (none | lint | full).
- `auto_context`: When sent with `session-summary`, must contain a non-empty `commits` array. For `memory://commits/{project_number}`, `memory://commits/{project_number}/by-issue`, and `memory://commits/{project_number}/by-pr` to index them, each SHA must be 7–40 hex characters. `branch`, `pr`, and `repo` are optional. `type` is not required.
- `relationships`: An array of links to previous entries (e.g., `[{"targetId": 123, "relationType": "resolved"}]`; note that `create_entry` also auto-heals `target_id`/`relation_type`). Always link to the previous session summary to maintain the causal chain.

> [!TIP]
> Both `create_entry` (personal journal) and `team_create_entry` (team journal) populate `entry_anchors` via `resolveEntryAnchors` from explicit `anchors` or modified files automatically extracted from `auto_context.commits` (up to 10 commits and 25 files), and validate the 4 required Markdown headers (`## Accomplished`, `## Unfinished / Blocked`, `## Context for Next Session`, `## Commits`) whenever the `"session-summary"` tag is present.

### Option 3: MCP Prompt (`/session-summary` or `/team-session-summary`)
You can also invoke the `/session-summary` or `/team-session-summary` MCP prompt to guide the agent through generating a structured retrospective. Remember that `CreateEntrySchema` and `TeamCreateEntrySchema` require all 4 headers (including `## Commits`) in `content`; `share_with_team: true` mirrors `auto_context`, `session_id`, and `anchors`, while `mj.team.teamCreateEntry` (`team_create_entry`) is needed to persist team-DB `relationships` or `auto_link` edges directly.

### 📏 Size Limits

- `content`: `1`–`50,000` characters (`MAX_CONTENT_LENGTH`).
- `tags`: up to `100` tags, each `<= 100` characters.
- `auto_context`: up to `100,000` characters.
- `anchors`: up to `100` anchors (`anchor_path <= 500` chars, `anchor_type <= 64` chars).
- `workspace_id` / `session_id`: up to `255` characters.

See [Schema](Schema) for database tables, indexes, and on-disk storage estimates.

---

## 🏗️ The Golden Structure (`session.md`)

For maximum readability and parsing efficiency by future agents, the markdown content of a Session Summary MUST follow this EXACT structure. **Do not add extraneous headers, introductions, or top-level sections.**

```markdown
## Accomplished
- [Concrete item 1 done this session]
- [Concrete item 2 done this session]

## Unfinished / Blocked
- [Remaining items, dependencies pending, or "None"]

## Context for Next Session
- [Entry IDs, branch names, PR numbers, pending decisions]

## Commits
- [Commit SHAs or "None"]
```

> [!WARNING]
> **Strict Formatting Rule**
> Do NOT add sections like "## Summary", "## Overview", or "## Notes". Keep the four headers: `## Accomplished`, `## Unfinished / Blocked`, `## Context for Next Session`, and `## Commits`. When agent healing is enabled (default `true`), Code Mode and standard MCP `tools/call` / `callTool()` dispatches run `applyBatchAndMutationInterceptions` before schema validation, normalizing heading synonyms and appending `- ` (for `## Accomplished` / `## Context for Next Session`) or `- None` (for `## Unfinished / Blocked` / `## Commits`) for missing sections—even on heading-free prose (`normalizeSynonyms: true`, `usePeriodOnNone: false`). By contrast, when schemas are parsed directly without that interception (via `healAgentHallucinations`), schema-level `healSessionSummaryPayload` enforces a `#` Markdown heading guard before normalizing synonyms and appending `- None.` (`usePeriodOnNone: true`), rejecting heading-free prose. Setting `--no-agent-healing` or `MCP_AGENT_HEALING=false` disables both paths so heading-free prose and missing headers are strictly rejected. The CLI writes through `DatabaseAdapter.createEntry` and does not check the headers.

---

## 🚫 When NOT to Create a Summary

Session Summaries are designed to track **substantive momentum**. 
Do **NOT** create a session summary if:

- You ran a testing pass and everything passed, but no code was changed.
- You merely viewed files or explored architecture without making decisions or edits.
- The session was aborted or failed without producing actionable insights.

*Keep the signal-to-noise ratio high!*
