# Database Maintenance & Optimization

> [!TIP]
> **Value Proposition:** Memory Journal provides persistent, searchable project memory, eliminating AI context amnesia. By maintaining a continuous knowledge graph of your development history, it ensures every AI conversation is fully informed, saving time and preventing repeated work.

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
The SQLite adapter dynamically computes a live `importance` score for each entry. The formula evaluates:
1. The base `impact_score` and `trust_score`.
2. A **Recency Boost** (usually `+0.15`), which temporarily elevates newly created entries so they remain in immediate context regardless of their long-term value.
3. Categorical Penalties (e.g., entries with `validation_status: "failed"` are severely penalized).

### Automated Garbage Collection
The `run_auto_prune` administrative tool scans the database for entries that have decayed beneath acceptable importance thresholds.
- **Scheduling**: Can be triggered natively via the `--auto-prune-interval` CLI flag or the `AUTO_PRUNE_INTERVAL_MINUTES` environment variable. Additional pruning flags include `--archive-older-than-days`, `--prune-older-than-days`, `--hard-delete-older-than-days`, `--prune-importance-threshold`, `--prune-dry-run`, and `--prune-exclude-tags`.
- **Safety Locks**: The pruning engine is incredibly safe. Entries with `validation_status = 'passed'` or a defined `significance_type` are strictly immune to autonomous hard-deletion and will persist indefinitely unless manually removed.

---

## 3. Session Summary Filtering

Agents are instructed to generate Session Summaries (`entry_type: "retrospective"`) at the conclusion of work bursts using the `session-summary` prompt. The prompt strictly requires a 'Commits' section and the `auto_context` payload to securely bind session activity to the knowledge graph.

When retrieving historical context to construct these retrospectives, agents execute `mj_get_recent_entries` utilizing the `sort_by: "importance"` parameter. Because of the heuristic scoring rules, this guarantees that critical architectural context (`impact_score: 0.9`) and successfully verified implementations (`validation_status: "passed"`) surface to the absolute top of the context window, bypassing trivial or unverified scratchpad notes.

---

## 4. The Optimize Journal Workflow

For exhaustive database cleanup, the framework provides an interactive `/mcp:memory-journal-mcp:optimize-journal` workflow prompt. This workflow guides the AI and user through safe, manual soft-deletion of low-value entries (Orphans).

### Code Mode Batching
Instead of repeatedly calling `mj_search_entries` over RPC (which hits serialization limits), the workflow instructs the AI to utilize **Code Mode** (`mj_execute_code`). By injecting a raw JavaScript snippet that executes directly against the sandboxed SQLite adapter, the agent can perform 500+ read iterations locally in milliseconds.

### Orphan Detection
The optimization script zeroes in on "Orphans"—entries with `0` active relationships. Because of the aforementioned Recency Boost, brand new orphans will still score around `0.15`. The script safely strips this boost by calculating the *true base importance* (`importance - importanceBreakdown.recency`). If the base importance is exactly `0.0` and it has no relationships, it is flagged as a safe candidate for batch soft-deletion via `batch_delete_entries`.
