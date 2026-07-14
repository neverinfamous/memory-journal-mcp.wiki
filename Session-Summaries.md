# 📝 Session Lifecycle (Briefings & Summaries)

> [!IMPORTANT]
> **Value Proposition:** The Session Lifecycle maintains context across conversations by creating a structured, machine-actionable chain of context for every session, branch, and thread.

---

## ✨ Why The Session Lifecycle Matters

Traditional AI interactions lack persistence, requiring developers to repeatedly re-establish architectural context. The Session Lifecycle solves this by maintaining a continuous, machine-actionable chain of context—empowering agents to immediately resume complex tasks with full historical awareness.

---

## 📋 The Session Briefing

When starting a new session, users can trigger the `load-briefing` prompt to have the agent read the **Memory Journal Briefing** via the `memory://briefing` (or `memory://briefing/{repo_name}`) resource.

The briefing assembles a live contextual snapshot, including:
- **Journal Health & Guardrails**: Anti-hallucination guardrails and orchestration alerts. Specifically, Session Briefing Guardrails are injected to instruct agents to stop and run the `mcp-heal` prompt when terminal bugs or orchestration failures are encountered.
- **GitHub State**: Active PRs, CI monitor status, and issue counts.
- **Recent Journal Context**: Extracts of pending tasks ("Unfinished / Blocked") and next steps directly from the previous Session Summary.
- **Git History & Velocity**: The most recent commits and their impact/confidence scores. Trivial commits are automatically filtered out (controlled by the `briefingImportanceThreshold` setting) to keep the context window focused on substantive changes.
- **Active Workspace Details**: Active projects, environment configurations, and metrics.

---

## 🚀 Bootstrapping a Workspace

Before you can effectively record session summaries for a project, the workspace must be registered. Workspaces are not implicitly created; they must be explicitly bootstrapped to establish the tracking metadata and boundaries.

You can bootstrap a workspace using:
- **CLI:** `memory-journal-mcp project create "my-project" --path "/path/to/repo" [--db <path>]`
- **MCP Code Mode:** `mj.admin.registerProject({ name: "my-project", path: "/path/to/repo" })`

Once bootstrapped, the `workspace_id` is automatically tracked and injected into your session briefings.

---

## 🛠️ How to Create a Session Summary

At the end of a productive session, agents should record a session summary. You can create a personal summary or a team summary if you're collaborating in a shared workspace.

**Crucial Workflow Shift:** To eliminate shell quote-stripping issues with large JSON payloads, you MUST use the native CLI to save this entry, passing scratch files. Do **NOT** use the MCP tools (`create_entry` or `team_create_entry`) for this mutation.

### Standard Session Summary
```bash
memory-journal-mcp entry create \
  --file <scratch_dir>/session.md \
  --metadata <scratch_dir>/metadata.json
```

### Team Session Summary
If you are prompted to run the `team-session-summary` prompt for a shared workspace, simply append the `--team` flag:
```bash
memory-journal-mcp entry create --team \
  --file <scratch_dir>/session.md \
  --metadata <scratch_dir>/metadata.json
```

### Required Fields & Metadata (`metadata.json`)

To ensure high-fidelity context retrieval, every session summary MUST define the following fields accurately:

- `type`: Must be exactly `"retrospective"`.
- `tags`: Must include `"session-summary"`, alongside 2-3 relevant domain tags (e.g., `"architecture"`, `"refactor"`).
- `project`: The strict numeric ID of the active workspace (found in the briefing).
- `impact`: Decimal score (0.0 - 1.0) analyzing blast radius (e.g., 0.9+ for core architecture, 0.1 for simple docs). *(Note: serves purely as analytical metadata and does not factor into runtime importance scoring.)*
- `trust`: Decimal score (0.0 - 1.0) analyzing testing rigor (e.g., 0.3-0.5 for unverified, 0.8-1.0 for rigorously tested). *(Note: serves purely as analytical metadata and does not factor into runtime importance scoring.)*
- `validation_status`: `"passed"`, `"none"`, or `"failed"`.
  Note: The schema DB field 'validation_status' (passed | none | failed) is distinct from the commit prompt's input argument 'validation' (none | lint | full).
- `auto_context`: A concise JSON payload providing machine-readable commit provenance. Must EXACTLY match: `{"type":"session-commits","commits":["<sha>"],"branch":"<branch_name>","pr":<number>}`
- `relationships`: An array of links to previous entries (e.g., `[{"targetId": 123, "relationType": "resolves"}]`). Always link to the previous session summary to maintain the causal chain.

> [!TIP]
> You can manually trigger the pruning process using the `run_auto_prune` tool to evaluate entry importance, archive old entries, and hard-delete stale softly-deleted ones.

### 📏 Size Limits
See [Schema](Schema) for all size and length constraints.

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
```

> [!WARNING]
> **Strict Formatting Rule**
> Do NOT add sections like "## Summary", "## Overview", or "## Notes". Do NOT omit any of the three required sections. Note that commits are now tracked exclusively in the `auto_context` metadata, NOT in the markdown body.

---

## 🚫 When NOT to Create a Summary

Session Summaries are designed to track **substantive momentum**. 
Do **NOT** create a session summary if:
- You ran a testing pass and everything passed, but no code was changed.
- You merely viewed files or explored architecture without making decisions or edits.
- The session was aborted or failed without producing actionable insights.

*Keep the signal-to-noise ratio high!*
