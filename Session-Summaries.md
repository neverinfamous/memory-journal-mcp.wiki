# 📝 Session Summaries

> **The Killer Feature of Memory Journal MCP.** Context fragmentation is the #1 productivity killer when pairing with AI. Session Summaries solve this by creating a highly structured, machine-actionable chain of context across every session, every branch, and every thread.

---

## ✨ Why Session Summaries Matter

In traditional AI development, when you start a new chat thread, the AI starts with amnesia. You spend the first 10 minutes re-explaining the architecture, recent decisions, and the state of your pending branches.

With **Session Summaries**, your agents proactively read the Memory Journal Briefing on startup, ingest the causal chain of past work, and pick up *exactly* where the last session left off. It turns disjointed chats into a continuous, intelligent pair-programming experience.

---

## 🛠️ How to Create a Session Summary

Agents should use the `create_entry` tool (or `team_create_entry` for shared workspaces) to record session summaries at the end of a productive session.

### Required Fields & Metadata

To ensure high-fidelity context retrieval, every session summary MUST define the following fields accurately:

- `entry_type`: Must be exactly `"retrospective"`.
- `tags`: Must include `"session-summary"`, alongside relevant domain or activity tags (e.g., `"architecture"`, `"refactor"`, `"core"`).
- `project_number`: The strict numeric ID of the active workspace (found in the briefing).
- `session_id`: Your Conversation ID to ensure this session's events are cleanly grouped.
- `relationships`: An array of entry IDs linking back to related tasks, architectural plans, or preceding session summaries to maintain the Knowledge Graph. (Note: Do not call `link_entries` manually, relationships are created under the hood).
- `auto_context`: A concise JSON payload providing machine-readable context (e.g., `{ "commits": ["abc1234", "def5678"] }`).

### 📊 Required Heuristic Scoring

All entries MUST define heuristic scores. This drives the Auto-Prune lifecycle and Trust Engine:
- **`impact_score` (0.0 - 1.0):** What is the blast radius? (e.g., trivial changes = 0.2, major feature = 0.7, core architectural shift = 0.9).
- **`trust_score` (0.0 - 1.0):** How verified is this? (e.g., draft/unverified = 0.4, partially verified = 0.7, rigorously tested/peer-reviewed = 0.9).
- **`validation_status`**: `"passed"`, `"failed"`, or `"none"`.

> [!TIP]
> You can manually trigger the pruning process using the `run_auto_prune` tool to evaluate entry importance, archive old entries, and hard-delete stale softly-deleted ones.

### 📏 Size Limits
- **Content Max Length**: 50,000 characters per entry.
- **Tag Max Length**: 100 characters per tag (up to 50 tags per entry).


---

## 🏗️ The Golden Structure

For maximum readability and parsing efficiency by future agents, the content of a Session Summary MUST follow this EXACT structure. **Do not add extraneous headers, introductions, or top-level sections.**

```markdown
## Accomplished
- [Concrete item 1 done this session]
- [Concrete item 2 done this session]

## Commits
- [short-sha] - [Commit message]
- [short-sha] - [Commit message]

## Unfinished / Blocked
- [Remaining items, dependencies pending, or "None"]

## Context for Next Session
- [Entry IDs, branch names, PR numbers, pending decisions]
```

> [!WARNING]
> **Strict Formatting Rule**
> Do NOT add sections like "## Summary", "## Overview", or "## Notes". Do NOT omit any of the four required sections. Consistency is key to automated insights.

---

## 🚫 When NOT to Create a Summary

Session Summaries are designed to track **substantive momentum**. 
Do **NOT** create a session summary if:
- You ran a testing pass and everything passed, but no code was changed.
- You merely viewed files or explored architecture without making decisions or edits.
- The session was aborted or failed without producing actionable insights.

*Keep the signal-to-noise ratio high!*

---

## 🔗 Best Practices

- **Chain Your Summaries:** Always populate `relationships` with the ID of the *previous* session summary. This builds a beautiful causal graph you can visualize later.
- **Link Your Work:** If your session resolved a bug, link it to the issue ID. If it implemented an architecture plan, link it to the plan's entry ID.
