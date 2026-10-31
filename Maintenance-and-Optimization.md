# Database Maintenance & Optimization

> [!TIP]
> **Value Proposition:** Memory Journal is built for the long haul. Its autonomous pruning and heuristic scoring keep your project's context window lean, performant, and relevant over months of development, preventing token bloat without losing critical history.

The memory journal is designed to operate continuously for months or years without failure. To prevent unbounded disk growth and context window saturation, the journal features a sophisticated maintenance architecture powered by heuristic scoring, an autonomous pruning engine, and interactive optimization workflows.

---

## 1. The Heuristic Scoring System

Entries in the journal are assigned heuristic scores by agents to determine their value, confidence, and blast radius. These scores dictate how the entries are filtered, retrieved, and eventually pruned.

| Metric | Range | Description |
| :--- | :---: | :--- |
| `impact_score` | `0.0 - 1.0` | **Blast Radius.** Measures the systemic impact of an entry. For example, `0.1` represents a minor typo fix or simple documentation update, while `0.9` represents a core architectural shift or critical security patch. |
| `trust_score` | `0.0 - 1.0` | **Confidence.** Measures how rigorously an entry has been verified. Unverified drafts or assumed implementations sit at a baseline of `0.3 - 0.5`. Fully verified code (e.g. passing test suites, peer review) scores `0.8 - 1.0`. Failed validations or hallucinations drop to `0.0 - 0.2`. |

### Status Markers
In addition to decimal scores, entries carry explicit categorical statuses:
- **`validation_status`**: Marks the state of the entry's claims (`passed`, `none`, or `failed`).
- **`significance_type`**: Distinct structural markers used to categorize highly critical entries (e.g., `core_concept`, `architectural_decision`, `security_policy`). 

---

## 2. Autonomous Pruning Engine

To maintain high performance, the journal uses an automated garbage collection system.

### Importance Calculation
The SQLite adapter (`src/database/sqlite-adapter/entries/importance.ts`) dynamically computes a live `importance` score for each entry using four weighted base components:
1. **Significance / Impact (`30%`)**: `Math.max(impact_score, significance_type ? 1.0 : 0.0) * 0.30` (or `0.5` for `significance_type` in batch/SQL scoring).
2. **Relationships (`35%`)**: `Math.min(rel_count / 5, 1.0) * 0.35`, reaching its maximum at 5 linked entries.
3. **Causal Relationships (`20%`)**: `Math.min(causal_count / 3, 1.0) * 0.20` for `blocked_by`, `resolved`, and `caused` links, reaching its maximum at 3 causal links.
4. **Recency (`15%`)**: `Math.max(0, 1 - daysSince / 90) * 0.15`, which provides up to a `+0.15` boost for newly created entries and decays linearly over a 90-day window.

The sum of these four weighted components (`baseScore`) is then multiplied by `anchorMultiplier * trustMultiplier`:
- **`anchorMultiplier`**: `0.1` if any linked code anchor is `invalidated`, `0.8` if `stale`, or `1.0` otherwise.
- **`trustMultiplier`**: `0.5 + trust_score + validationMultiplier` (where `validation_status: "passed"` adds `+0.5` and `"failed"` subtracts `-0.4`).

### Automated Garbage Collection
The `run_auto_prune` administrative tool scans the database for entries that have decayed beneath acceptable importance thresholds.
- **Scheduling**: Can be triggered natively via the `--auto-prune-interval` CLI flag or the `AUTO_PRUNE_INTERVAL_MINUTES` environment variable. Additional pruning flags include `--archive-older-than-days`, `--prune-older-than-days`, `--hard-delete-older-than-days`, `--prune-importance-threshold`, `--prune-dry-run`, and `--prune-exclude-tags`.
- **Safety Locks**: The pruning engine is incredibly safe. Entries with `validation_status = 'passed'` or a defined `significance_type` are strictly immune to autonomous hard-deletion and will persist indefinitely unless manually removed.

---

## 3. Session Summary Filtering

Agents are instructed to generate Session Summaries (`entry_type: "retrospective"`) at the conclusion of work bursts using the `session-summary` prompt. The prompt structures summaries around `## Accomplished`, `## Unfinished / Blocked`, and `## Context for Next Session` headers (plus a `## Commits` section when validated via the direct MCP tool `CreateEntrySchema`), alongside the `auto_context.commits` payload to securely bind session activity to the knowledge graph.

When retrieving historical context to construct these retrospectives, agents execute `get_recent_entries` utilizing the `sort_by: "importance"` parameter. Because of the heuristic scoring rules, this guarantees that critical architectural context (`impact_score: 0.9`) and successfully verified implementations (`validation_status: "passed"`) surface to the absolute top of the context window, bypassing trivial or unverified scratchpad notes.

---

## 4. The Optimize Journal Workflow

For exhaustive database maintenance, the framework provides an interactive `/mcp:memory-journal-mcp:optimize-journal` workflow prompt. This workflow guides the AI and user through an automated pre-flight backup, unassigned workspace repair, and a comprehensive **7-dimension audit** (including orphan detection, stale/invalidated anchors, duplicate consolidation, tag normalization, and vector index synchronization).

### Code Mode Batching
Instead of repeatedly calling `search_entries` over the top-level MCP tool transport, the workflow instructs the AI to utilize **Code Mode** (`mj_execute_code`). The JavaScript snippet executes inside an isolated `worker_threads` + `vm.createContext` sandbox and communicates with the host via an allowlisted `MessageChannel` RPC bridge (`mj.*` API). This keeps all intermediate loop data and filtering logic inside the sandbox so only the final compacted summary is returned to the LLM context window.

### Orphan Detection
The optimization script zeroes in on "Orphans"—entries with `0` active relationships. Because of the aforementioned Recency Boost, brand new orphans will still score around `0.15`. The script safely strips this boost by calculating the *true base importance* (`importance - importanceBreakdown.recency`). If the base importance is exactly `0.0` and it has no relationships, it is flagged as a safe candidate for batch soft-deletion via `batch_delete_entries`.
