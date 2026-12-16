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
| `trust_score` | `0.0 - 1.0` | **Confidence.** Measures how rigorously an entry has been verified. Unaudited entries sit at a baseline of `0.25`, scaling up to `1.0` as audit runs converge (`record_audit_run` / `get_audit_trust`), while failed validations or open Critical findings drop to `0.0`. |

### Status Markers
In addition to decimal scores, entries carry explicit categorical statuses:

- **`validation_status`**: Marks the state of the entry's claims (`passed`, `none`, or `failed`).
- **`significance_type`**: Distinct structural markers used to categorize highly critical entries (`milestone`, `breakthrough`, `decision`, `architecture`, `lesson_learned`, `blocker_resolved`, `release`, `security`). 

---

## 2. Autonomous Pruning Engine

To maintain high performance, the journal uses an automated garbage collection system.

### Importance Calculation
The SQLite adapter (`src/database/sqlite-adapter/entries/importance.ts`) dynamically computes a live `importance` score for each entry using four weighted base components:

1. **Significance / Impact (`30%`)**: `Math.max(impact_score, significance_type ? 0.5 : 0.0) * 0.30`.
2. **Relationships (`35%`)**: `Math.min(rel_count / 5, 1.0) * 0.35`, reaching its maximum at 5 linked entries.
3. **Causal Relationships (`20%`)**: `Math.min(causal_count / 3, 1.0) * 0.20` for `blocked_by`, `resolved`, and `caused` links, reaching its maximum at 3 causal links.
4. **Recency (`15%`)**: `Math.max(0, 1 - daysSince / 90) * 0.15`, which provides up to a `+0.15` boost for newly created entries and decays linearly over a 90-day window.

The sum of these four weighted components (`baseScore`) is then multiplied by `anchorMultiplier * trustMultiplier`:

- **`anchorMultiplier`**: `0.1` if any linked code anchor is `invalidated`, `0.8` if `stale`, or `1.0` otherwise.
- **`trustMultiplier`**: `Math.max(0.1, 0.65 + 1.15 * (trust_score ?? 0.25) + validationPenalty)` (where `validation_status: "failed"` subtracts `-0.55`, while `"passed"` and `"none"` add `0.0` because audit-driven `trust_score` already reflects verification convergence).

### Automated Garbage Collection
The `run_auto_prune` administrative tool scans the database for entries that have decayed beneath acceptable importance thresholds.

- **MCP Tool Parameters & Return Fields (`run_auto_prune`)**: Accepts `dry_run` (boolean), `archive_older_than_days` (number), `prune_older_than_days` (number), `hard_delete_older_than_days` (number), `importance_threshold` (number), `workspace_id` (string, optional; `'*'` for all workspaces), `project_number` (positive integer, optional), and `target` (`'personal'` | `'team'` | `'both'`, default `'personal'`). When omitted, thresholds fall back to the server's configured lifecycle options (`archiveOlderThanDays`, `pruneOlderThanDays`, `hardDeleteOlderThanDays`, `pruneImportanceThreshold`), or default to `0` (disabled) for age thresholds and `0.15` for `importance_threshold`. Returns `{ success: boolean, archivedCount: number, prunedCount: number, hardDeletedCount: number, backupFile?: string, dryRun: boolean, teamResult?: ..., teamSkippedReason?: string }` (when `dry_run` is `false`, `run_auto_prune` probes candidates first, skips creating a `pre-prune-<timestamp>.db` backup on zero-candidate runs, writes a `pre-prune-*.db` snapshot and keeps the 5 newest `pre-prune-*.db` files only when candidates exist, runs `PRAGMA optimize`, and cleans stale vectors). Likewise, `cleanup_backups` excludes `pre-prune-*.db` snapshots from its regular `backup_*` `keep_count` budget and sweeps stale `> 15m` `.tmp*` sidecars from `backups/`. Concurrent live `run_auto_prune` calls on the same database adapter fail fast with `CONFLICT` (`dry_run: true` skips the guard).
- **Physical SQLite Maintenance (`optimize_database` / `mj.admin.optimizeDatabase`)**: Accepts `target` (`'personal'` | `'team'` | `'both'`, default `'personal'`), `vacuum` (`'auto'` | `'always'` | `'never'`, default `'auto'` when `freelist_count / page_count >= freelist_threshold`), `freelist_threshold` (`0.0–1.0`, default `0.10`), and `dry_run` (boolean). Runs fail-closed `PRAGMA integrity_check` and `PRAGMA foreign_key_check` before pruning dead zero-usage `tags` rows, reconciling `tags.usage_count`, cleaning orphaned `vec_embeddings` rows (`cleanupStaleVectors`), compacting both FTS5 indexes (`INSERT INTO fts_content(fts_content) VALUES ('optimize')` and independently `INSERT INTO fts_trigram(fts_trigram) VALUES ('optimize')` when present), refreshing `PRAGMA optimize` planner statistics, checkpointing WAL (`PRAGMA wal_checkpoint(TRUNCATE)`), and conditionally running `VACUUM` (gated on `>= 2x` database size free disk space, followed by a post-`VACUUM` `PRAGMA wal_checkpoint(TRUNCATE)` so `-wal` drops back to `0` bytes in a single call).
- **Scheduling & CLI Flags**: Startup auto-pruning runs automatically on server startup in both `stdio` and `http` modes whenever any `*-older-than-days > 0` (`--archive-older-than-days`, `--prune-older-than-days`, or `--hard-delete-older-than-days`) is configured. Recurring pruning can be run via nightly **[CMS-02 Automations](Automations)** (`mj.admin.runAutoPrune`) or invoked on-demand / from OS schedulers via `memory-journal-mcp admin prune [--dry-run] [--exclude-tags <tags>]`. Additional CLI/startup pruning flags include `--prune-importance-threshold`, `--prune-dry-run`, and `--prune-exclude-tags` (`PRUNE_EXCLUDE_TAGS` / CLI `--exclude-tags`).
- **Safety Locks**: `--prune-exclude-tags` applies to startup prune, `memory-journal-mcp admin prune --exclude-tags`, and the `run_auto_prune` MCP tool (from the server config). Excluded tags are skipped for archive, soft-delete, and hard-delete. Recommend including `agent-friction` and `agent-friction-deferred` alongside `architecture,important,keep,never-prune,reference` in `pruneExcludeTags` / `--prune-exclude-tags` / `PRUNE_EXCLUDE_TAGS` so open and deferred friction entries survive short retention windows until triaged (`CMS-11`; see [Automations](Automations)). Age and `importance_threshold` still protect entries scoring at or above `importance_threshold` (including entries with a defined `significance_type` or sufficient `impact_score` under default trust/threshold settings) on the archive and soft-delete paths. In the `optimize-journal` workflow, `db.getOrphanCount(workspaceId)` counts all non-deleted entries lacking active non-self peer relationships (`deleted_at IS NULL`), while noise pruning strictly restricts soft-deletion to transient entries with `significanceType === null`, `impactScore < 0.5`, and `0` relationships.

---

## 3. Session Summary Filtering

Agents are instructed to generate Session Summaries (`entry_type: "retrospective"`) at the conclusion of work bursts using the `session-summary` prompt. Both the `session-summary` prompt and `CreateEntrySchema` / `TeamCreateEntrySchema` mandate all 4 exact headers (`## Accomplished`, `## Unfinished / Blocked`, `## Context for Next Session`, and `## Commits`), and `CreateEntrySchema` / `TeamCreateEntrySchema` require a non-empty `auto_context.commits` array when `auto_context` is provided (omitted on zero-commit sessions) to securely bind session activity to the knowledge graph.

When retrieving historical context to construct these retrospectives, agents execute `get_recent_entries` utilizing the `sort_by: "importance"` parameter. Because of the heuristic scoring rules, this guarantees that critical architectural context (`impact_score: 0.9`) and successfully verified implementations (`validation_status: "passed"`) surface to the absolute top of the context window, bypassing trivial or unverified scratchpad notes.

---

## 4. The Optimize Journal & CMS Workflows

> [!NOTE]
> For full configuration templates (`sidecar.json`), portable prompts, and cross-client scheduling instructions (Antigravity, Cursor, Claude Code, and cron), see the **[Automations Guide](Automations)**.

### `optimize-journal` (`CMS-02` NREM Consolidation)
For exhaustive database maintenance, the server provides the `/mcp:memory-journal-mcp:optimize-journal` workflow prompt (`src/handlers/prompts/optimizer.ts`). It accepts six optional arguments:

- `mode`: `'quick' | 'targeted' | 'full'` (default: `'quick'`)
- `targetDimension`: `'unassigned' | 'relationships' | 'scores' | 'tags' | 'legacy-commits' | 'all'` (default: `'all'`)
- `project`: Target project name or number (omit to optimize all projects globally)
- `limit`: Entry processing cap (`0` = unlimited across all history, or `1`–`50000`, default: `500` or `0` in `full`/`autoRun` mode)
- `lookback`: Number of recent unverified entries to inspect (`1`–`2000`, default: `10`)
- `autoRun`: `"true" | "false"` (default: `"false"`) — execute all phases without interactive stopping

The workflow is structured into three progressive options:

1. **Option A (Quick Health & Priority Workspace Unassigned Audit — Executed Automatically)**: Inspects `memory://health`, creates pre-flight safety backups (`backup_journal`, `cleanup_backups({ keep_count: 15 })`, plus `team_backup` when `teamDatabase.configured` is `true`), and scans all Personal workspaces (`workspace_id: '*'`, cursor-paginated via `res.next_cursor` with `include_archived: true` and `mj.admin.listProjects({})` `project_number` parity checks) plus Team DB across registered `(workspace_id, project_number)` scopes to immediately migrate any unassigned, `'default'`, or stale-`projectNumber` entries to their registered project (`mj.admin.updateEntry` / `mj.team.teamUpdateEntry`), accompanied by a root-cause investigation.
2. **Option B (Ground-Truth Verification, Staleness Sweep & Targeted Quality Audit — Executed Automatically)**: Cross-checks recent entries against Git/GitHub ground truth, reconciles unresolved 14-day `Decision conflicts:` (`project_decision` pairs sharing `valid`/`pending` anchors in `memory://briefing/*`) via `evolves_from` or `resolved` when one supersedes the other, runs `mj.git.checkEntryStaleness` across anchored workspaces (`check_entry_staleness` skips already-`invalidated` anchors by default unless `include_invalidated: true`, which re-evaluates and heals restored or companion-wiki files back to `valid` when unmodified; pass `include_downstream_impact: true` to inspect 1-hop `impacted_entries`; `check_entry_staleness` is excluded from automatic top-level `mj_execute_code` `session_id` injection unless explicitly passed in inner args; chunk `{ entry_id }` sweeps to `5–8` entries per call, or `4–5` for anchor-heavy entries, and reserve `mj.core.markAnchorsStale` for explicit overrides while inspecting its 1-hop `impacted_entries` on `invalidated` transitions), and audits the selected `targetDimension` (`unassigned`, `relationships`, `scores`, `tags`, `legacy-commits`, or `all` — enforcing **Trust Calibration** on `scores` / `all` by preserving live `0.25–1.00` `trust_score` values from `commit` / `mj.git.getAuditTrust`, zeroing `validation_status: 'failed'` entries where `trust_score !== 0`, backfilling missing or out-of-range scores via `mj.git.getAuditTrust`, and never inflating unaudited `0.25–0.89` commit narratives to `0.90+`; see [Audit-Driven Trust](Audit-Driven-Trust)) using `mj.core.getRecentEntries({ limit: 500, cursor, workspace_id: '*', include_archived: true })` for cursor pagination and `mj.admin.batchUpdateEntries` in single-batch calls of `<= 30` entries per concrete `workspace_id` + `project_number` `mj_execute_code` call (cloning read VM proxy arrays via `Array.from(e.tags ?? [], String)` and passing `auto_index: false` on metadata-only or archive-only batches where `content` is unchanged to avoid redundant synchronous `sqlite-vec` (`vec0`) re-embedding).
3. **Option C (Comprehensive Multi-Agent Domain Audit, Episodic Compaction & Noise Pruning — Executed Automatically in `full` / `autoRun` Mode)**: Partitions entries by project domain and performs 5-dimension single-pass optimization alongside **CMS-02 NREM Episodic-to-Semantic Compaction** (when `>10` non-commit, non-summary entries older than `14 days` exist for the same feature, audit campaign, or recurring log stream — including `test_entry`, `development_note`, `bug_fix`, `technical_note`, `project_decision`, `feature_implementation`, `other`, `personal_reflection`, non-summary `retrospective`, or daily maintenance logs, while preserving `keep`-tagged entries unarchived — synthesizing a semantic `retrospective` or `project_decision` entry with `significance_type: 'architecture'` or `'milestone'` and `trust_score: 0.95`, tagged `semantic-summary` — never `session-summary` — linked via `evolves_from` and archiving the raw fragments with `is_archived: true` and `auto_index: false`), concrete-scope orphan linking (`linkEntries` with explicit `workspace_id` + `project_number`, leaving ephemeral auto-prune breadcrumbs unlinked), splitting whitespace-smashed multi-tag strings or colon-prefixed legacy tags via `batchUpdateEntries({ auto_index: false })` and global synonym tag merging (`mergeTags({ source_tag, target_tag, workspace_id: '*' })` from a concrete `workspace_id` + `project_number` mutating call), `runAutoPrune({ workspace_id: '*', target })`, Personal + Team DB vector index parity (checking `rebuildInProgress` first, skipping if active, and rebuilding on count drift or `formatVersionStale: true` via `rebuildVectorIndex({ workspace_id: '*', background: true })` and `teamRebuildVectorIndex({ workspace_id: '*', background: true })` — or CLI `memory-journal-mcp admin rebuild-index --all-workspaces` / `--team --all-workspaces` — on large corpora `>1,000` entries to stay within Code Mode's 30s timeout), and physical SQLite optimization via `mj.admin.optimizeDatabase({ target: 'both', vacuum: 'auto' })` (integrity/FK checks, dead-tag pruning, FTS5 compaction, WAL truncate checkpoint, and conditional `VACUUM` with automatic post-`VACUUM` WAL truncation). Operations are logged with `entry_type: 'maintenance'` and tags `['cms', 'cms-02-nrem-consolidation', 'database-optimizer', 'maintenance']`.

### `cms-rem-supervisor` (`CMS-04` REM Meta-Cognitive Supervisor)
Complementing `optimize-journal`, the `/mcp:memory-journal-mcp:cms-rem-supervisor` prompt (`src/handlers/prompts/cms-supervisor.ts`) runs the **REM Meta-Cognitive Supervisor & Self-Adaptation workflow (`CMS-04`)** with optional arguments `lookbackHours` (`1`–`168`, default `24`) and `autoRestore` (`"true" | "false"`, default `"true"`):

- **Phase A (Post-NREM Supervisor Audit & Safety Rollback)**: Audits recent `CMS-02` maintenance runs (`compact: true, max_content_bytes: 1200`), unresolved briefing `Decision conflicts:`, and soft-deleted entries, automatically restoring (`mj.admin.restoreEntry`) any high-value entry (`significanceType !== null`, `impactScore >= 0.5`, or active relationships) that was erroneously soft-deleted, and verifies zero unassigned entries and vector index parity.
- **Phase B (Cross-Run Experience, Telemetry Mining & Closed-Loop Self-Improvement)**: Mines `<repo>/logs/agent-issues.jsonl` and recent `## Unfinished / Blocked` sections to formulate targeted schema/healer/prompt adaptations, and proactively implements deterministic bug fixes, prompt/tool/schema/instruction optimizations, or automation/doc improvements noticed during the run on clean unlocked repos. Audit events go to the `--audit-log` path (`AUDIT_LOG_PATH`). That logging is off until the flag or env var is set. There is no default `logs/mcp-audit.jsonl`.
- **Phase C (Batched Adaptation & Targeted Code-vs-Docs Single-Pass Validation Gate)**: Applies approved fixes and enforces the Targeted Code-vs-Docs Single-Pass Validation Gate strictly once (skipping checks when `0` files changed, committing docs-only edits with `--validation none`, and running targeted `eslint`, `typecheck`, targeted `vitest`, plus conditional `build` and targeted `playwright` only when `src/` or markdown instructions change).
- **Phase D (Telemetry Cleanup & Supervisor Journal Entry)**: Logs the completed supervisor run with tags `['cms', 'cms-04-rem-supervisor', 'meta-learning', 'maintenance']`.

---

## 5. SQLite Engine & Statement Cache Optimizations

- **Prepared Statement Cache**: `NativeConnectionManager` maintains a 256-entry LRU prepared statement cache (`prepare()`). Cache hits refresh recency before evicting the least-recently-used statement at capacity, and `CREATE`, `ALTER`, and `DROP` clear it. This avoids repeated SQL compilation on hot paths (`createEntry`, `searchEntries`, `getRecentEntries`, `calculateImportance`).
- **PRAGMA Tuning**: Concurrency, safety, referential integrity, and read/write throughput are optimized via `journal_mode = WAL`, `synchronous = NORMAL`, `foreign_keys = ON`, `trusted_schema = OFF`, `cache_size = -64000` (64MB), `temp_store = MEMORY`, `busy_timeout = 5000`, and `mmap_size = 268435456` (256MB, applied when unencrypted / non-SQLCipher).
- **Virtual Table Query Planner Pinning**: FTS5 (`fts_content` `MATCH` and `fts_trigram` `detail=none` unescaped `LIKE`, `INDEX 32:L0` with `ORDER BY fts.rank`) queries use `CROSS JOIN memory_journal` to pin virtual table index driving, while `sqlite-vec` (`vec_embeddings`) queries drive from the `vec0` table first using `CROSS JOIN memory_journal` with proportional KNN over-fetching when workspace/project filters are selective.
- **Single-Transaction Mutations & Batched Importance**: Write operations execute inside a single `better-sqlite3` synchronous transaction, and search/list hydration computes importance scores in a single batched pass (`attachImportanceScoresToEntries` / `getEntriesByIdsWithImportance`).

### Code Mode Batching
Instead of repeatedly calling `search_entries` over the top-level MCP tool transport, the workflow instructs the AI to utilize **Code Mode** (`mj_execute_code`). The JavaScript snippet executes inside an isolated `worker_threads` + `vm.createContext` sandbox and communicates with the host via an allowlisted `MessageChannel` RPC bridge (`mj.*` API). This keeps all intermediate loop data and filtering logic inside the sandbox so only the final compacted summary is returned to the LLM context window.

### Orphan Detection & Graph Hygiene
The optimizer tracks global orphan count and density via `db.getOrphanCount('*')` (non-deleted entries with `0` active non-self peer relationships). In Option B and Option C, orphan entries are linked to their parent specifications, commits, or session summaries via `mj.relationships.linkEntries`, and stale, erroneous, or noise edges are pruned via `mj.relationships.unlinkEntries` (and `mj.team.teamUnlinkEntries` for Team DB — always passing concrete `workspace_id` and `project_number`, never `'*'`; omitting `relationship_type` removes all directed edges between the pair; Migration 035 enforces canonical 9-alias normalization and atomic `INSERT OR IGNORE` deduplication), while zero-value transient noise (`significanceType === null`, `impactScore < 0.5`, and `0` relationships) is safely soft-deleted via `mj.admin.deleteEntry` or `mj.admin.batchDeleteEntries`.
