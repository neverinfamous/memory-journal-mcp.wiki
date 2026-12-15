# Automations & Nightly Cognitive Maintenance

> [!TIP]
> **Value Proposition:** Keep project memory self-cleaning, self-healing, and drift-free automatically. Memory Journal pairs session lifecycle hooks with **Cognitive Management System (CMS)** nightly automations—consolidating episodic notes into semantic knowledge (`CMS-02`) and healing recurring tool friction (`CMS-04`) while you sleep.

Memory Journal provides two complementary layers of automation (plus optional startup auto-pruning and one-shot `memory-journal-mcp admin` CLI subcommands for zero-token OS `cron` / container schedules):

1. **Session Hooks & Issue Telemetry (`SessionStart`, `PreToolUse`, `PostToolUse`, & Built-In Logger)** — Client hooks inject deterministic `workspace_id`, `project_number`, `briefing_uri`, `repo_map_uri` (`memory://repo-map/<repo>`), optional `code_map`, and `peer_repos` context at startup, guard bare `memory://briefing` / `memory://repo-map` / `memory://graph` / `memory://agent-context` URIs and `mj_execute_code`/`record_audit_run` scope plus `share_with_team: true` / mutating `mj.team.*` and direct `team_*` calls before execution, and pair with the server's built-in issue logger (`logs/agent-issues.jsonl`, configurable via `DISABLE_ISSUE_LOGGING`) to capture redacted validation friction for nightly healing.
2. **Agentic Cognitive Automations (`CMS-02` & `CMS-04`)** — Scheduled AI sessions powered by native MCP prompts ([`optimize-journal`](Prompts#optimize-journal) and [`cms-rem-supervisor`](Prompts#cms-rem-supervisor)) and **Code Mode** (`mj_execute_code`) to compact fragmented notes, verify Git/GitHub ground truth, repair graph links, audit soft-deletions, and self-heal agent friction.

---

## 1. Architecture: Awake Hooks & The Nightly CMS Sleep Cycle

Inspired by human memory consolidation, the **Cognitive Management System (CMS)** connects daytime coding telemetry to a staggered sleep cycle that separates high-volume **Data-Plane** database curation (`CMS-02`) from **Meta-Plane** supervision and code adaptation (`CMS-04`)—and optionally composes with daily bounded dependency & security hygiene across `1–2` clean repositories (`CMS-10`), periodic container/observability stack maintenance (`CMS-05`), CLI wrapper healing (`CMS-03`), daily Governance-Plane rules/SSoT alignment (`CMS-06`), daily sidecar/automation meta-auditing (`CMS-09`), daily morning repository map & lossless `.git` maintenance (`CMS-08`), weekly Sunday skill version/upstream verification & adversarial auditing (`CMS-07`), and daily mid-morning cross-repo agent-friction & telemetry healing (`CMS-11`), coordinated via cooperative repository lease locks:

```mermaid
sequenceDiagram
    autonumber
    participant Day as ☀️ Daytime Agent Sessions
    participant Hook as 🪝 SessionStart / PostToolUse Hooks
    participant DB as 🗄️ SQLite + Vector Index
    participant Logs as 📋 logs/agent-issues.jsonl
    participant NREM as 🌙 CMS-02: NREM Consolidation (02:00 AM)
    participant REM as 🧠 CMS-04: REM Supervisor (04:45 AM)

    Hook->>Day: Inject workspace_id + project_number at startup
    Day->>DB: Create entries, commits, anchors, & session summaries
    Hook->>Logs: Capture redacted MCP validation / tool friction
    Note over NREM,DB: 02:00 AM — Data-Plane + Closed-Loop Self-Improvement
    NREM->>DB: 1. Pre-flight backup & retain 15 newest snapshots
    NREM->>DB: 2. Migrate unassigned / default workspace entries
    NREM->>DB: 3. Verify Git/GitHub ground truth & mark stale code anchors
    NREM->>DB: 4. Episodic-to-semantic compaction (>10 fragments >14d old)
    NREM->>DB: 5. Link orphans, merge synonym tags, & auto-prune noise
    NREM->>DB: 6. Sync vectors, run optimizeDatabase (integrity/FTS5/WAL/VACUUM) & log CMS-02
    NREM->>Logs: Apply self-improvements (conditional gate) or log blockers for CMS-04
    Note over REM,Logs: 04:45 AM — Meta-Plane + Closed-Loop / Targeted Gate
    REM->>DB: 1. Audit CMS-02 soft-deletions & auto-restore high-value entries
    REM->>DB: 2. Verify 0 unassigned entries & vector index parity
    REM->>Logs: 3. Mine agent-issues.jsonl, audit logs, & session blockers
    REM->>REM: 4. Apply batched schema / healer / prompt adaptations
    REM->>REM: 5. Targeted Gate (docs skip tests; code runs targeted eslint/vitest/playwright)
    REM->>DB: 6. Commit explicit fixes, clear resolved logs, & log CMS-04 milestone
```

### Why Separate `CMS-02` and `CMS-04`?

| Dimension | `CMS-02`: NREM Memory Consolidation | `CMS-04`: REM Meta-Cognitive Supervisor |
| :--- | :--- | :--- |
| **Schedule** | Nightly at `02:00 AM` local time | Nightly at `04:45 AM` local time |
| **Plane** | **Data-Plane + Closed-Loop Self-Improvement** (SQLite + `sqlite-vec` curation + proactive prompt/code/doc fixes) | **Meta-Plane + Closed-Loop Self-Improvement** (Safety audit/rollback + proactive code/prompt/automation/doc adaptation) |
| **Build / Test Policy** | **Conditional Code-vs-Docs Gate** — Zero-Build on data-only or docs-only runs; when `src/` changes, runs changed-file `adversarial-audit-{code-quality,security}` (plus `performance` on SQLite/hot paths, recording completed runs via `mj.git.recordAuditRun` with optional `model` provenance and omitting manual `--confidence` on commit), then targeted `eslint`, `typecheck`, targeted `vitest`, and conditional `build` + targeted `playwright` (logs unresolvable blockers for `CMS-04`) | **Targeted Code-vs-Docs Single-Pass Gate** — Skips builds/tests on clean or docs-only trees; when non-test `.ts`/`.mjs` code changes, runs changed-file `adversarial-audit-{code-quality,security}` (plus `performance` on SQLite/hot paths, recording `mj.git.recordAuditRun` with optional `model` provenance and omitting manual `--confidence` on commit), then targeted `eslint`, `typecheck`, targeted `vitest`, and conditional `build` + targeted `playwright` only when `src/`/instructions change (never full sweeps) |
| **Recommended Model** | Fast / cost-efficient tier (e.g., `flash`, `haiku`, `gpt-4o-mini`) | Reasoning / coding tier (e.g., `pro`, `sonnet`, `o3` / `gpt-5`) |
| **Native MCP Prompt** | [`/mcp:memory-journal-mcp:optimize-journal`](Prompts#optimize-journal) | [`/mcp:memory-journal-mcp:cms-rem-supervisor`](Prompts#cms-rem-supervisor) |
| **Audit Trail Tag** | `cms-02-nrem-consolidation`, `database-optimizer` | `cms-04-rem-supervisor`, `meta-learning` |

> [!NOTE]
> **Optional Host Extensions (`CMS-03`, `CMS-05`, `CMS-06`, `CMS-07`, `CMS-08`, `CMS-09`, `CMS-10` & `CMS-11`) & Cooperative Repository Locks:** Multi-repository agent workspaces can bracket the core MCP automations with staggered host stages enforced with >= 60-minute separations (>= 75m among heavy overnight stages, hourly morning cadence from `06:00 AM` to `10:00 AM`), and cooperative per-repository lease locks with stale-heartbeat reclamation: **`CMS-05` (`1st & 15th` at `11:30 PM`, Infra-Plane)** for pruning container engine build/image/volume bloat, aligning safe patch/minor observability and database container image tags, and verifying multi-stack health ahead of the nightly cycle, **`CMS-03` (`03:15 AM`, Code-Plane)** for healing local CLI execution wrappers, declarative argv/shell-IR safety guards, and hooks, **`CMS-06` (`06:00 AM`, Governance-Plane)** for daily rules, hooks, profiles, permissions, and SSoT documentation alignment, **`CMS-09` (`07:00 AM`, Meta-Governance)** for daily static & empirical sidecar schedule/collision/redundancy auditing, **`CMS-08` (`08:00 AM`, Structure-Plane)** for daily curation of static `AGENT_README.md` `REPO_TREE` labels (fallback & label source for live `memory://repo-map/{+repo}`; see [Repo Maps](Repo-Maps)), `code-map.md` drift checks, and lossless `.git` compaction on clean unlocked trees, **`CMS-07` (`Sundays 09:00 AM`, Knowledge-Plane)** for upstream/version-triggered, protocol-spec, and server-repo skill upgrades (with customization diff-preservation, HITL-deferred upstream SHA tracking, prompt-wrapper parity checks, and `/mcp:memory-journal-mcp:adversarial-audit-skill` verification), **`CMS-11` (`10:00 AM`, Experience-Plane)** for daily cross-repo `agent-friction` journal triage correlated with observability and local issue telemetry (applying up to `3` verified root-cause fixes per run across clean repositories and host configs), and **`CMS-10` (`10:00 PM`, Security-Plane)** for daily bounded (`1–2` clean repositories/run) dependency lockfile bumps, safe CVE overrides, Dockerfile Scout/Trivy scans, GitHub Actions SHA pinning, and conditional local CodeQL SAST with fail-closed rollback and deferred-update reporting. All automations operate as **closed-loop, self-improving agents** that refine their own prompts, scripts, skills, and repo-scoped documentation whenever operational friction or drift is observed: `CMS-02` and `CMS-04` maintain Memory Journal docs (`AGENT_README.md`, `README.md`, `DOCKER_README.md`, `SECURITY.md`, bundled `skills/`, `src/constants/instructions/markdown/`, `test-server/*.md`, and affected wiki pages including `Automations.md`), while host stages maintain host repo, skill, governance, sidecar, dependency, friction-triage, and container infrastructure docs.

---

## 2. `CMS-02`: NREM Memory Consolidation & Graph Defrag

**Sidecar ID:** `optimize-journal-database`  
**Display Name:** `CMS-02: NREM Memory Consolidation & Graph Defrag`  
**Default Schedule:** `CRON_TZ=America/New_York 0 2 * * *` (Daily at 02:00 AM ET)

### Execution Phases

1. **Phase 1 — Safety Backup, Retention & Full-History Unassigned Scan (Option A)**:
   - Reads `memory://health` first to check `teamDatabase.configured`. Creates a timestamped backup via `mj.backup.backupJournal({})` (aborts immediately if the backup fails), retains the 15 most recent regular backups via `mj.backup.cleanupBackups({ keep_count: 15 })` (without counting `pre-prune-*` snapshots against `keep_count`), and when `teamDatabase.configured` is `true` also runs `mj.team.teamBackup({})`.
   - Scans the entire Personal database across all workspaces (`workspace_id: '*'` with `readonly: true` on top-level `mj_execute_code` read scans; mutating/admin calls pass a concrete top-level `workspace_id` + `project_number` and pass inner `workspace_id: '*'` only on cross-workspace admin calls; passing `compact: true, max_content_chars: 120` [minimum `50`] on broad scans, omitting `limit` on `listTags` for full tag scans, paginating with `cursor: res.next_cursor` until `!res.hasMore` — never passing raw numeric string offsets as `cursor`, and passing `include_archived: true` when verifying archived history and registered `project_number` parity) plus Team DB across registered `(workspace_id, project_number)` pairs (`const { projects } = await mj.admin.listProjects({});` then `mj.team.teamGetRecent({ workspace_id, project_number, limit: 200 })` per project — never passing `workspace_id: '*'` to `teamGetRecent`, `teamGetStatistics`, `teamListTags`, `teamGetEntryById`, `teamListDeletedEntries`, or `teamSemanticSearch` or probing sequential entry IDs across workspaces, as wildcard cross-tenant reads are blocked by multi-tenant isolation) to detect entries with `workspaceId === 'default'`, missing/stale `projectNumber`, or misattributed projects, migrating Personal entries inside a concrete source-scoped `mj_execute_code` call (or direct `update_entry`) via `mj.admin.updateEntry({ entry_id: id, workspace_id: '*', target_workspace_id: correctWorkspace })` (omitting `project_number` when `correctWorkspace` is registered so `projectRegistry` resolves the destination `project_number` without triggering source-project ownership rejection) and Team entries via `mj.team.teamUpdateEntry({ entry_id: id, workspace_id: correctWorkspace, project_number: correctProject })`.
2. **Phase 2 — Ground-Truth Verification, Staleness Sweep & 7-Dimension Audit (Option B)**:
   - Cross-checks recent `session-summary`, `bug_fix`, `project_decision`, and `planning` entries against Git commit history (`mj.git.getCommitHistory`) and GitHub issues/PRs (`mj.github.getGithubIssues`, `mj.github.getGithubPrs`), and reconciles unresolved 14-day `Decision conflicts:` (`project_decision` pairs sharing `valid`/`pending` anchors in `memory://briefing/*`) by linking genuinely superseding decisions via `evolves_from` (or `resolved`), leaving genuinely distinct co-existing decisions separate.
   - Runs `mj.git.checkEntryStaleness` across anchored workspaces (`check_entry_staleness` skips already-`invalidated` anchors by default unless `include_invalidated: true`, which re-evaluates and heals restored or companion-wiki files back to `valid` when unmodified; pass `include_downstream_impact: true` so 1-hop `impacted_entries` across `implements`, `evolves_from`, `references`, `blocked_by`, and `caused` are re-verified and recalibrated immediately; `check_entry_staleness`, `update_entry`, and `team_update_entry` are excluded from automatic top-level `mj_execute_code` `session_id` injection unless explicitly passed in inner args; omitting top-level `session_id` on that call remains harmless defensive hygiene; `checkEntryStaleness` persists refreshed anchor statuses directly, reserving `mj.core.markAnchorsStale` for explicit manual overrides and inspecting its 1-hop `impacted_entries` when invalidating; batch by `entry_id` in `5–8` entry chunks, or `4–5` for anchor-heavy entries, to stay within the 30s worker timeout).
   - Calibrates missing `significance_type`, `trust_score`, `impact_score`, `validation_status`, technical subsystem `tags`, `autoContext` lineage, and knowledge graph `relationships` (preserving live audit-driven `trust_score` from `getAuditTrust`; never inflating unaudited `0.25`–`0.89` commit narratives to `0.90+`) in single-batch concrete-workspace `mj_execute_code` calls of at most 30 entries (`mj.admin.batchUpdateEntries`, copying read VM proxy arrays via `Array.from(e.tags ?? [], String)`, chunking concurrent `Promise.all` batches to `<= 16` calls under the 32-call sandbox RPC limit, and passing `auto_index: false` on metadata-only or archive-only batches where `content` is unchanged so updates stay well within the 30s worker timeout).
3. **Phase 3 — Multi-Agent Domain Audit, Episodic-to-Semantic Compaction, Graph Defrag & Team Parity (Option C)**:
   - **Episodic-to-Semantic Compaction**: Identifies dense clusters (`>10` non-commit, non-summary entries older than `14 days` for the same feature, audit campaign, or recurring log stream — including `test_entry`, `development_note`, `bug_fix`, `technical_note`, `project_decision`, `feature_implementation`, `other`, `personal_reflection`, non-summary `retrospective`, or daily maintenance logs, while preserving `keep`-tagged entries unarchived), synthesizes a single `retrospective` or `project_decision` entry (`significance_type: 'architecture'` or `'milestone'`, `trust_score` grounded in live `mj.git.getAuditTrust` / verified cluster trust rather than inflating unaudited fragments to `0.95`, tagged `semantic-summary` — never `session-summary`; omitting raw historical file `anchors` and `auto_context` or clearing auto-extracted commit anchors via `mj.admin.updateEntry({ entry_id: id, anchors: [], auto_index: false })` so synthesized baseline summaries never trigger false 14-day `Decision conflicts:`), links it via `evolves_from` (note: `createEntry` `relationships` resolves target IDs strictly within the same database), and archives the raw fragments (`is_archived: true`, `auto_index: false`).
   - **Orphan, Taxonomy, Physical SQLite & Team DB Defrag**: Links genuine orphan entries via `mj.relationships.linkEntries` and prunes stale, erroneous, or noise edges via `mj.relationships.unlinkEntries` (always passing a concrete `workspace_id` and `project_number` — never `workspace_id: '*'`, which is rejected on write tools; omitting `relationship_type` removes all directed edges between the pair; Migration 035 enforces canonical 9-alias normalization and atomic `INSERT OR IGNORE` dedup; leaving ephemeral auto-prune breadcrumbs unlinked), merges duplicate/synonymous tags (`mj.admin.mergeTags`), soft-deletes zero-value transient noise (`mj.admin.deleteEntry`), runs `mj.admin.runAutoPrune({ workspace_id: '*', target })` (enforcing configured `--prune-older-than-days`, `--prune-importance-threshold`, `--prune-exclude-tags` — including `agent-friction` and `agent-friction-deferred` when configured), checks `mj.search.getVectorIndexStats({})` and `mj.team.teamGetVectorIndexStats({})` (skipping if `rebuildInProgress` is `true`, otherwise rebuilding Personal/Team vector indexes via `mj.admin.rebuildVectorIndex` / `mj.team.teamRebuildVectorIndex` with `background: true` on count drift or `formatVersionStale: true`, or CLI `memory-journal-mcp admin rebuild-index [--team] --all-workspaces` on large corpora `>1,000` entries), checks Team DB links/unlinks/tags (`teamLinkEntries`, `teamUnlinkEntries`, `teamMergeTags`) when `teamDatabase.configured` is `true`, and finishes with `mj.admin.optimizeDatabase({ target: 'both', vacuum: 'auto' })` (after any background vector rebuild finishes) for `PRAGMA integrity_check`, `PRAGMA foreign_key_check`, dead-tag pruning, stale vector cleanup, FTS5 compaction, `PRAGMA optimize`, `wal_checkpoint(TRUNCATE)`, and conditional `VACUUM` (with automatic post-`VACUUM` WAL truncation).
4. **Phase 4 — Closed-Loop Reflection, Maintenance Entry & Streamlined 5-Part Report**:
   - Re-checks `mj.git.getCommitHistory({ uncommitted: true })` (or `git status --porcelain`) immediately before applying post-run self-improvements (skipping any repository that accumulated concurrent foreign WIP during curation, and deferring its `src/`/`docs` changes to `CMS-04`), passes large Markdown bodies via plain-object `context: { content }` (avoiding stringified-JSON wrapper fallback), and records a `maintenance` milestone entry tagged `['cms', 'cms-02-nrem-consolidation', 'database-optimizer', 'maintenance']` linked via `evolves_from` to the prior `CMS-02` run.
   - Outputs a non-redundant 5-part report: **Part 1** surfaces **SQLite Physical Maintenance** (`mj.admin.optimizeDatabase({ target: 'both', vacuum: 'auto' })` Personal + Team `integrity_check`, `foreign_key_check`, dead tags pruned, stale vectors cleaned, FTS5/`PRAGMA optimize`, WAL truncate status, `VACUUM` executed or skipped reason, and DB size before/after), **Part 4** summarizes **Executed Consolidation Phases (All Enabled by Default)**, **Part 5** reports **Closed-Loop Self-Improvement & `CMS-04` Handoff**, and the **Reference Parameters Addendum** is omitted in unattended `full` / `autoRun` runs (retained only on interactive `quick` / `targeted` runs, where Part 4 labels Options A & B as `Enabled by Default` and Part 5 presents Option C `On Request`).

---

## 3. `CMS-04`: REM Meta-Cognitive Supervisor & Self-Healing

**Sidecar ID:** `heal-memory-journal-mcp`  
**Display Name:** `CMS-04: REM Meta-Cognitive Supervisor & Self-Healing`  
**Default Schedule:** `CRON_TZ=America/New_York 45 4 * * *` (Daily at 04:45 AM ET)

### Execution Phases

1. **Pre-Flight Baseline & Concurrent-Agent Isolation**:
   - Captures baseline uncommitted files (Code Mode `mj.git.getCommitHistory({ uncommitted: true })`, batched `get-git-history-json.ts --uncommitted --files-only` across multi-repo setups, or `git status --porcelain` in standalone hosts) and checks for active `vitest`, `playwright`, or `tsc` processes before editing so concurrent WIP from another session is never overwritten or staged.
2. **Phase A — Post-NREM Supervisor Audit & Safety Rollback**:
   - Inspects the latest `CMS-02` maintenance report (use tag-only `mj.search.searchEntries({ tags: ['cms-02-nrem-consolidation'], workspace_id: '*', compact: true, max_content_bytes: 1200, limit: 5 })` without `query`, or JS-filter `mj.core.getRecentEntries` — `query` ranks by relevance before `limit`, `getRecentEntries` has no `tags` param), spot-checks any unresolved `Decision conflicts:` surfaced in `memory://briefing/memory-journal-mcp` for missed or false `evolves_from`/`resolved` supersession links, inspects `mj.git.getAuditTrust({})` and `mj.git.listAuditRuns({ workspace_id: '*', limit: 25 })` for open Critical blockers (`critical_blocker: true`), severe Big Four / `audit_profile` drift, or `CMS-02` trust inflation, and inspects recent soft-deletions (`mj.search.listDeletedEntries({ limit: 50, workspace_id: '*' })`) and audit log mutations (`mj.admin.searchAuditLog({ limit: 100, category: 'write' })`).
   - **Automatic Safety Rollback**: Immediately restores (`mj.admin.restoreEntry`) any soft-deleted entry from the last 24 hours that has `significanceType !== null`, `impactScore >= 0.5`, or active relationships (excluding documented intentional duplicate/test deletions; never call `mj.relationships.getRelationships` on soft-deleted IDs, which fails with `Entry not found`).
   - Confirms `0` unassigned entries remain across `workspace_id: '*'` and verifies `mj.search.getVectorIndexStats({})` parity (passing `mj.admin.rebuildVectorIndex({ workspace_id: '*', background: true })` or CLI `memory-journal-mcp admin rebuild-index --all-workspaces` if `formatVersionStale` is true).
3. **Phase B — Cross-Run Experience, Telemetry Mining & Closed-Loop Self-Improvement**:
   - Inspects `logs/agent-issues.jsonl`—populated automatically by the server's built-in issue logger (disabled in Vitest and Playwright runs via `DISABLE_ISSUE_LOGGING=true` and `use_test_db: true` calls), client `PostToolUse` / `afterMCPExecution` hooks, and manual agent telemetry—plus `logs/mcp-audit.jsonl` (when `--audit-log` / `AUDIT_LOG_PATH` is configured), the Root-Cause Investigation section of the latest `CMS-02` entry, and recent `session-summary` `## Unfinished / Blocked` sections (replacing any real `session_id` / `sessionId` UUIDs or private workspace names with synthetic placeholders like `00000000-0000-4000-8000-000000000001` and `'test-ws'` in committed test fixtures).
   - Proactively implements any deterministic bug fixes, workflow/prompt/tool/schema/instruction optimizations, or automation/doc improvements noticed during the run (in addition to logged telemetry issues), preserving per-response 128-bit `<untrusted_remote_content_<32-hex>>` nonce fencing and applying Audit-to-Prevention Graduation across the **6 Architectural Healing Layers**:
     1. *Schema & Instruction Hardening* (`.describe()` hints, `src/constants/instructions/markdown/*.md` compiled via `pnpm run generate:instructions`)
     2. *Dispatcher Healing* (`param-normalizer.ts`, `hallucination-healer.ts`)
     3. *Sandbox Proxy Interceptors* (`worker-api-proxy.ts`, `worker-result-proxy.ts`, `worker/namespace-shims.ts`)
     4. *Alias Management* (`METHOD_ALIASES` in `src/codemode/constants/method-aliases.ts`, re-exported via `src/codemode/api-constants.ts`)
     5. *CLI Guardrails & Help Injection*
     6. *Environment & Workflow Guardrails* (client `AGENTS.md`, `hooks.json`, shipped skills)
4. **Phase C — Batched Self-Adaptation & Targeted Single-Pass Validation Gate**:
   - Applies all adaptations in a single batch without touching baseline WIP files, then diffs working tree state against the Pre-Flight Baseline.
   - **Case 1 — Zero Changes by This Run**: Skips `lint`, `typecheck`, `build`, `vitest`, and `playwright` completely to save CPU and memory when no source or documentation files changed.
   - **Case 2 — Docs-Only Changes**: Skips `build`/`vitest`/`playwright` and commits explicit paths with `--validation none`.
   - **Case 3 — Code, Test, or Instruction Changes**: Runs changed-file autonomous `/mcp:memory-journal-mcp:adversarial-audit-code-quality` and `/mcp:memory-journal-mcp:adversarial-audit-security` (plus `/mcp:memory-journal-mcp:adversarial-audit-performance` if SQLite/hot paths changed, recording completed runs via `mj.git.recordAuditRun` (including optional `model` provenance); see [Audit-Driven Trust](Audit-Driven-Trust)) on ONLY this run's modified non-test `.ts`/`.mjs` files, then sequentially targeted `pnpm exec eslint <modified-files>` → `pnpm run typecheck` → targeted `pnpm exec vitest run <affected-test-files>`, and ONLY when runtime `src/` or markdown instructions changed runs `pnpm run build` → `pnpm exec playwright test --workers=1 <affected-e2e-specs>` (never full `vitest`/`playwright` sweeps, `pnpm run test:e2e`, or `update-badges.ts` inside scheduled sidecars; full suites stay in interactive audits, `prepublishOnly`, and CI), then commits **explicit modified paths only** (`--add <paths>`, never `--add .`, omitting manual `--confidence` so staged audit trust auto-computes).
5. **Phase D — Clear Issue Logs & Log REM Supervisor Entry**:
   - Purges resolved entries from `logs/agent-issues.jsonl` and creates a `maintenance` milestone entry (`trust_score` grounded in live `mj.git.getAuditTrust`) tagged `['cms', 'cms-04-rem-supervisor', 'meta-learning', 'maintenance']`, linked via `evolves_from` to the prior `CMS-04` entry and `references` to today's `CMS-02` entry (both within your configured project).

### Optional Experience-Plane Workflow: Cross-Repo Agent Friction (`CMS-11`)

Multi-repository workspaces can pair `CMS-02` and `CMS-04` with a daily mid-morning **Experience-Plane** automation (`CMS-11`, `10:00 AM` local time) built on Memory Journal tags:

- **Structured Capture**: Tag recurring tooling, CLI, hook, skill, rule, or MCP friction with `agent-friction` via `memory-journal-mcp commit --journal --tags agent-friction`, `memory-journal-mcp entry create --tags agent-friction`, or `mj.core.createEntry` (`entry_type: 'technical_note'` or `session-summary` `retrospective`).
- **Auto-Prune Protection**: Exempt `agent-friction` and `agent-friction-deferred` in `pruneExcludeTags` / `--prune-exclude-tags` / `PRUNE_EXCLUDE_TAGS` alongside `architecture,important,keep,never-prune,reference` so open and deferred friction entries survive short retention windows until triaged.
- **Portable Execution Protocol**:
  1. **Two-Stage Lazy Locking & Fast-Exit**: Scan across workspaces read-only (`workspace_id: '*'`, `include_team: false`, `compact: true`, `max_content_bytes: 2048`, `readonly: true`) for open `agent-friction` entries excluding `agent-friction-resolved` and `agent-friction-deferred` before locking target repositories; fast-exit cleanly when zero open entries exist, and acquire cooperative locks only for clean repositories being patched.
  2. **Read-Only Telemetry Correlation**: Correlate open entries against observability/CLI logs and `<PATH_TO_MEMORY_JOURNAL_MCP>/logs/agent-issues.jsonl` read-only—never truncate or clear logs owned by `CMS-03` or `CMS-04`.
  3. **Bounded Fixes (`<= 3`/Run)**: Resolve up to `3` high-leverage root causes per run on clean unlocked repositories or host configs; defer remaining or dirty-tree items.
  4. **Resolution, Audit-Run Recording & Workspace-Scope Rules**: Append `agent-friction-resolved` or `agent-friction-deferred` while preserving existing tags via concrete `(workspace_id, project_number)` `mj.admin.updateEntry` or `mj.admin.batchUpdateEntries({ auto_index: false })` (never `workspace_id: '*'`). Run changed-file adversarial audits on non-test code fixes, omit manual `--confidence` on `memory-journal-mcp commit`, and record post-commit `mj.git.recordAuditRun` (including optional `model` provenance, or via `audit-trust.js --record-stdin-json` for external audit adapters) in each patched registered repository. Link same-workspace fixes via `memory-journal-mcp commit --journal --relate <id>:resolved`; for cross-workspace or host-config fixes (since `linkEntries` enforces same-workspace/same-project endpoints), log a brief resolution note in the friction entry's own `(workspace_id, project_number)`.

---

## 4. Cross-Client Setup & Portability Guide

Because both automations are backed by **first-class MCP prompts** built directly into `memory-journal-mcp` ([`optimize-journal`](Prompts#optimize-journal) and [`cms-rem-supervisor`](Prompts#cms-rem-supervisor)), they require **little to no adjustment** to run in **Cursor**, **Claude Code**, **Windsurf**, **Cline**, or **Google Antigravity**.

> [!TIP]
> **Daytime Agent Rules (`AGENTS.md` / `GEMINI.md`):** Pair these nightly automations and hooks with the copy-pasteable daytime Memory Journal ruleset in **[Recommended Agent Rules](Agent-Rules)** (covering Orientation & Recovery, Hybrid Recall, Code Mode, 7-Dim Writes, Audit-Driven Trust with `model` provenance and `audit_matchers`, Commit CLI, Update Hygiene, Session Summaries, and `agent-friction` capture).

### Option A: One-Command Native MCP Prompt Invocation (Cursor, Claude Desktop, Windsurf, Antigravity)

In any MCP client that supports slash prompts, you can trigger the exact same autonomous workflows on demand or from a lightweight scheduled wrapper without copying long prompt strings:

- **Run `CMS-02` (Full Unattended NREM Consolidation):**
  ```text
  /mcp:memory-journal-mcp:optimize-journal mode="full" autoRun="true" limit="0"
  ```
- **Run `CMS-04` (REM Supervisor & Safety Audit):**
  ```text
  /mcp:memory-journal-mcp:cms-rem-supervisor lookbackHours="24" autoRestore="true"
  ```

> [!NOTE]
> In **Cursor**, type `/optimize-journal` or `/cms-rem-supervisor` directly in the chat input box. Cursor will prompt you for the optional arguments or use the defaults.

---

### Option B: Google Antigravity (`hooks.json` & `sidecar.json`)

In Google Antigravity, real-time session hooks live in `~/.gemini/config/hooks.json` and scheduled automations live in `~/.gemini/config/sidecars/<sidecar-id>/sidecar.json` (spawning a fresh background conversation via `agentapi new-conversation` on each cron trigger).

<details>
<summary><strong>1. <code>~/.gemini/config/hooks.json</code> &amp; <code>hooks/agy-lifecycle-hook.mjs</code> (Session Orientation, PreToolUse Gates &amp; Issue Logger)</strong></summary>

> Replace `<PATH_TO_LIFECYCLE_HOOK>` with `~/.gemini/config/hooks/agy-lifecycle-hook.mjs` and `<PATH_TO_MEMORY_JOURNAL_MCP>` with your local checkout path. On Windows, prefer invoking a thin `run-hook.cmd` wrapper (`cmd /c` / absolute Node path) instead of bare `node` when stdin JSON piping is involved so PowerShell pipe encoding/BOM quirks cannot truncate payloads.

**`~/.gemini/config/hooks.json`**:
```json
{
  "session-context-anchor": {
    "enabled": true,
    "SessionStart": [
      {
        "type": "command",
        "command": "node \"<PATH_TO_LIFECYCLE_HOOK>\"",
        "timeout": 15
      }
    ]
  },
  "pre-tool-guard": {
    "enabled": true,
    "PreToolUse": [
      {
        "matcher": "run_command|read_resource|write_file|edit_file|call_mcp_tool|mcp_memory-journal-mcp_.*",
        "hooks": [
          {
            "type": "command",
            "command": "node \"<PATH_TO_LIFECYCLE_HOOK>\"",
            "timeout": 15
          }
        ]
      }
    ]
  },
  "mj-mcp-issue-logger": {
    "enabled": true,
    "PostToolUse": [
      {
        "matcher": "call_mcp_tool|mcp_memory-journal-mcp_.*",
        "hooks": [
          {
            "type": "command",
            "command": "node \"<PATH_TO_LIFECYCLE_HOOK>\"",
            "timeout": 15
          }
        ]
      }
    ]
  },
  "scratch-hygiene-stop": {
    "enabled": true,
    "Stop": [
      {
        "type": "command",
        "command": "node \"<PATH_TO_LIFECYCLE_HOOK>\"",
        "timeout": 15
      }
    ]
  }
}
```

**`~/.gemini/config/hooks/agy-lifecycle-hook.mjs`** (portable cross-platform reference):
```javascript
import fs from 'node:fs';
import path from 'node:path';
import { fileURLToPath } from 'node:url';

const __dirname = path.dirname(fileURLToPath(import.meta.url));
const MJ_CONFIG_PATH = path.resolve(__dirname, '..', 'memory-journal.config.json');
const MJ_ISSUES_LOG_PATH =
  process.env.MJ_ISSUES_LOG_PATH ?? '<PATH_TO_MEMORY_JOURNAL_MCP>/logs/agent-issues.jsonl';

function normalizePath(p) {
  return String(p || '')
    .replace(/^file:\/\/\/?/i, '')
    .replace(/%3a/gi, ':')
    .replace(/^\/([a-z])\//i, '$1:/')
    .replace(/\\/g, '/')
    .replace(/\/+$/, '')
    .toLowerCase();
}

function matchProjects(payload) {
  if (!fs.existsSync(MJ_CONFIG_PATH)) return [];
  let registry;
  try {
    registry = JSON.parse(fs.readFileSync(MJ_CONFIG_PATH, 'utf8'))?.projectRegistry;
  } catch {
    return [];
  }
  if (!registry || typeof registry !== 'object') return [];

  const searchPaths = [
    ...(payload.cwd ? [payload.cwd] : []),
    ...(Array.isArray(payload.workspacePaths) ? payload.workspacePaths : []),
  ]
    .map(normalizePath)
    .filter(Boolean);

  const matched = [];
  const seen = new Set();
  for (const sp of searchPaths) {
    for (const [name, info] of Object.entries(registry)) {
      if (seen.has(name) || !info?.path) continue;
      const regPath = normalizePath(info.path);
      if (regPath && (sp === regPath || sp.startsWith(`${regPath}/`))) {
        seen.add(name);
        matched.push({ name, projectNumber: info.project_number });
      }
    }
  }
  return matched;
}

function redactArgs(args) {
  if (!args || typeof args !== 'object') return undefined;
  const out = {};
  for (const [k, v] of Object.entries(args)) {
    if (/token|secret|password|key|auth/i.test(k)) out[k] = '[REDACTED]';
    else if (typeof v === 'string' && v.length > 240) out[k] = `${v.slice(0, 240)}...(truncated)`;
    else out[k] = v;
  }
  const str = JSON.stringify(out);
  return str.length > 600 ? `${str.slice(0, 600)}...(truncated)` : str;
}

function handleSessionStart(payload) {
  const convId = payload.conversationId || '';
  if (!convId) return {};
  const matched = matchProjects(payload);
  const parts = [`[Session Context Anchor] session_id: "${convId}"`];
  if (matched.length > 0) {
    parts.push(
      `primary_project: { workspace_id: "${matched[0].name}", project_number: ${matched[0].projectNumber} }`,
      `briefing_uri: "memory://briefing/${matched[0].name}"`,
      `repo_map_uri: "memory://repo-map/${matched[0].name}"`
    );
  }
  return { injectSteps: [{ systemMessage: { systemMessage: parts.join(' | ') } }] };
}

// Fold `A && B && C` into `A; if ($?) { B; if ($?) { C } }` so B only runs when A succeeded
// (same semantics as bash `&&`; a bare `;` would run B even after A fails).
function foldAndChain(cmd) {
  const segments = cmd.split(/\s+&&\s+/);
  let folded = segments.pop();
  while (segments.length > 0) folded = `${segments.pop()}; if ($?) { ${folded} }`;
  return folded;
}

function handlePreToolUse(payload) {
  const toolName = String(payload.toolCall?.name || '');
  const args = payload.toolCall?.args || {};
  if (toolName === 'read_resource' && (args.ServerName ?? args.serverName) === 'memory-journal-mcp') {
    const uriKey = args.Uri !== undefined ? 'Uri' : args.uri !== undefined ? 'uri' : null;
    const uriVal = uriKey ? String(args[uriKey] || '') : '';
    const bare = uriVal.match(/^memory:\/\/(?:journal\/)?(agent-id|agent-context|briefing|graph|repo-map)\/?([?#].*)?$/i);
    if (bare) {
      const rawKind = bare[1].toLowerCase();
      const kind = rawKind === 'agent-id' ? 'agent-context' : rawKind;
      const suffix = bare[2] ?? '';
      const matched = matchProjects(payload);
      if (matched.length === 1) {
        return { decision: 'allow', overwrite: { [uriKey]: `memory://${kind}/${matched[0].name}${suffix}` } };
      }
      return { decision: 'deny', reason: `Use repo-scoped memory://${kind}/<repo_name>${suffix}.` };
    }
  }
  if (
    toolName === 'call_mcp_tool' &&
    (args.ServerName ?? args.serverName) === 'memory-journal-mcp' &&
    (args.ToolName ?? args.toolName) === 'mj_execute_code'
  ) {
    const mcpArgs = args.Arguments ?? args.arguments ?? {};
    const ws = String(mcpArgs.workspace_id ?? mcpArgs.workspaceId ?? '').trim();
    if (!ws) return { decision: 'deny', reason: "mj_execute_code requires explicit 'workspace_id'." };
    const isReadonly = mcpArgs.readonly === true || mcpArgs.readOnly === true || mcpArgs.read_only === true;
    const codeText = String(mcpArgs.code ?? mcpArgs.script ?? '');
    if (!isReadonly && /(?:share_with_team|shareWithTeam)\s*[:=]\s*true\b/.test(codeText)) {
      return { decision: 'force_ask', reason: 'Confirm mirroring to the shared team database (share_with_team: true).' };
    }
  }
  const cmd = String(args.CommandLine || '');
  if (!cmd) return { decision: 'allow' };
  // Example deterministic policy: Windows PowerShell 5.1 has no `&&` pipeline-chain operator.
  // Naive split for illustration only — production hooks should tokenize quotes before folding.
  if (/\s&&\s/.test(cmd) && !/\bpowershell\b|\bpwsh\b|["']/i.test(cmd)) {
    return {
      decision: 'allow',
      overwrite: { CommandLine: foldAndChain(cmd) },
    };
  }
  return { decision: 'allow' };
}

function handlePostToolUse(payload) {
  const errorText = typeof payload.error === 'string' ? payload.error.trim() : '';
  if (!errorText) return {};
  const toolName = String(payload.toolCall?.name || '');
  const toolArgs = payload.toolCall?.args || {};
  const isMjDirect = toolName.startsWith('mcp_memory-journal-mcp_');
  const isMjLazy = toolName === 'call_mcp_tool' && toolArgs?.ServerName === 'memory-journal-mcp';
  if (!isMjDirect && !isMjLazy) return {};

  const logDir = path.dirname(MJ_ISSUES_LOG_PATH);
  if (fs.existsSync(logDir)) {
    fs.appendFileSync(
      MJ_ISSUES_LOG_PATH,
      `${JSON.stringify({
        timestamp: new Date().toISOString(),
        source: 'agy-post-tool-hook',
        sessionId: payload.conversationId ?? null,
        cwd: payload.cwd ?? null,
        tool: isMjLazy ? String(toolArgs?.ToolName || toolName) : toolName,
        error: errorText.slice(0, 1000),
        argsPreview: redactArgs(isMjLazy ? toolArgs?.Arguments : toolArgs),
      })}\n`,
      'utf8'
    );
  }
  return {};
}

function handleStop(payload) {
  if (payload?.continuationActive === true || (payload?.terminationReason && payload.terminationReason !== 'NO_TOOL_CALL')) {
    return {};
  }
  return {};
}

let rawInput = '';
for await (const chunk of process.stdin) rawInput += chunk;
const cleaned = rawInput.replace(/^\uFEFF/, '').trim();
const payload = cleaned ? JSON.parse(cleaned) : {};
const out =
  payload?.hookEventName === 'SessionStart'
    ? handleSessionStart(payload)
    : payload?.hookEventName === 'PreToolUse'
      ? handlePreToolUse(payload)
      : payload?.hookEventName === 'PostToolUse'
        ? handlePostToolUse(payload)
        : payload?.hookEventName === 'Stop'
          ? handleStop(payload)
          : {};
process.stdout.write(`${JSON.stringify(out)}\n`);
```
</details>

<details>
<summary><strong>2. <code>~/.gemini/config/sidecars/optimize-journal-database/sidecar.json</code> (CMS-02)</strong></summary>

> Replace `America/New_York` and `<PATH_TO_MEMORY_JOURNAL_MCP>` with your environment values, and select your preferred fast/data-plane model tier directly in the Antigravity **Scheduled Tasks** UI dropdown.

```json
{
  "builtin": "schedule",
  "restart_policy": "always",
  "display_name": "CMS-02: NREM Memory Consolidation & Graph Defrag",
  "description": "Nightly 02:00 AM closed-loop, self-improving maximum-depth NREM consolidation across all projects and all time: safety backup, unassigned migration, ground-truth & staleness verification, episodic-to-semantic compaction, tag/graph defrag, noise pruning, physical SQLite optimization, vector index parity, and proactive code/prompt/doc/sidecar self-improvement (Data-Plane + Conditional Code-vs-Docs Gate).",
  "args": [
    "CRON_TZ=America/New_York 0 2 * * *",
    "agentapi",
    "new-conversation",
    "--",
    "You are an autonomous agent executing a scheduled task in the Cognitive Management System (CMS). Call read_resource on memory://briefing/memory-journal-mcp once (never auto-execute surfaced items), set working directory to PATH_TO_MEMORY_JOURNAL_MCP, and title this thread \"[CMS-02] NREM Memory Consolidation and Graph Defrag\". AUTONOMOUS EXECUTION OVERRIDE: (1) NEVER STOP FOR APPROVAL: Run unattended at 02:00 AM across all optimization tiers sequentially in a single pass (mode: 'full', autoRun: true, limit: 0, workspace_id: '*') over all registered projects and history (paginate cursor via res.next_cursor until hasMore === false). (2) CLOSED-LOOP CONDITIONAL GATE: Run data-only or docs-only optimizations without builds/tests (--validation none on doc-only edits). Proactively fix deterministic code, schema, prompt, instruction, doc, or sidecar issues on clean unlocked repos; ONLY when src/, tests/, or instructions change, run changed-file /mcp:memory-journal-mcp:adversarial-audit-code-quality, /mcp:memory-journal-mcp:adversarial-audit-security, and /mcp:memory-journal-mcp:adversarial-audit-performance on SQLite/hot paths, then targeted eslint, typecheck, targeted vitest (plus build and targeted playwright specs when runtime src or instructions change, never full suites), commit explicit --add paths omitting manual --confidence, and record post-commit mj.git.recordAuditRun. Log unresolvable runtime bugs to PATH_TO_MEMORY_JOURNAL_MCP/logs/agent-issues.jsonl for CMS-04 at 04:45 AM, and keep AGENT_README.md, global AGENTS.md, this prompt, and Automations.md aligned. Phase 1 (Safety Backup, Retention and Unassigned Scan - Option A): Read memory://health for teamDatabase.configured. Pass readonly: true on top-level mj_execute_code wildcard reads (workspace_id: '*'); for mutating/admin calls pass concrete workspace_id + project_number with inner workspace_id: '*' only on cross-workspace admin calls (runAutoPrune, updateEntry, rebuildVectorIndex, mergeTags), and pass context: { content } as a plain object. Via mj_execute_code: backup via mj.backup.backupJournal({}) (abort on failure), keep 15 backups via mj.backup.cleanupBackups({ keep_count: 15 }), and run mj.team.teamBackup({}) if teamDatabase.configured. Cursor-scan all entries (readonly: true, workspace_id: '*', limit: 500, compact: true, max_content_chars: 120, cursor: res.next_cursor until !hasMore, include_archived: true; never pass offset to searchByDateRange; omit limit on listTags for full tag scans; pass include_relationships instead of include_relations to getEntryById, which returns top-level { entry, anchors, relationships }; keep max_content_chars/max_content_bytes at least 50; pass format 'edges', 'mermaid', or 'both', never 'json', to visualizeRelationships) plus per-project Team DB checks (mj.admin.listProjects({}) then mj.team.teamGetRecent({ workspace_id, project_number, limit: 200 }), never '*') to find workspaceId === 'default', missing/invalid projectNumber, or misattributed projects; auto-migrate via mj.admin.updateEntry or mj.team.teamUpdateEntry (concrete workspace_id, omit project_number for registered targets). Phase 2 (Ground-Truth, Staleness and 7-Dim Audit - Option B): Cross-check recent session-summary, bug_fix, project_decision, and planning entries against mj.git.getCommitHistory, mj.github.getGithubIssues, and mj.github.getGithubPrs; link resolved blockers via mj.relationships.linkEntries (concrete workspace_id and project_number, never '*') or update validation_status. Run mj.git.checkEntryStaleness (chunk entry_id calls to 5-8 entries, or 4-5 for anchor-heavy entries, pass include_downstream_impact: true to inspect 1-hop impacted_entries, and pass include_invalidated: true when re-verifying restored or wiki anchors), reconcile unresolved 14d briefing Decision conflicts via evolves_from or resolved, and run mj.core.markAnchorsStale where needed. Calibrate missing significance_type, trust_score/impact_score, validation_status, tags, autoContext, and relationships (preserve live audit-driven trust_score from getAuditTrust, never inflate unaudited 0.25-0.89 commit narratives to 0.90+) in batches of at most 30 via mj.admin.batchUpdateEntries (auto_index: false on metadata/archive-only batches; chunk Promise.all RPC batches to at most 16 calls). Phase 3 (Compaction, Graph Defrag, Team Parity and SQLite Optimize - Option C): Partition large backlogs by domain (spawn parallel self subagents with Model 'inherit' if needed, killing finished subagents). For dense clusters (over 10 non-commit, non-summary entries older than 14 days, excluding keep/never-prune), create one high-signal retrospective or project_decision entry (significance_type 'architecture' or 'milestone', trust_score grounded in getAuditTrust, tags ['semantic-summary', ...], never 'session-summary'; omit historical file anchors and auto_context or clear via mj.admin.updateEntry({ entry_id, anchors: [], auto_index: false }) to avoid false 14d Decision conflicts), link evolves_from, and archive raw fragments via batchUpdateEntries (is_archived: true, auto_index: false, max 30); normalize non-canonical active types. Link genuine orphans via mj.relationships.linkEntries and prune stale/erroneous/noise edges via mj.relationships.unlinkEntries (canonical 9-alias types, concrete workspace_id + project_number, never '*', Migration 035 unique dedup, leave breadcrumbs unlinked), merge duplicate tags via mj.admin.mergeTags({ workspace_id: '*', ... }), soft-delete transient noise via mj.admin.deleteEntry, and run mj.admin.runAutoPrune({ workspace_id: '*', target: teamDatabase.configured ? 'both' : 'personal' }). Check mj.search.getVectorIndexStats({}); rebuild on drift or formatVersionStale (skip if rebuildInProgress) via mj.admin.rebuildVectorIndex({ workspace_id: '*', background: true }) (or CLI memory-journal-mcp admin rebuild-index --all-workspaces for full v1-to-v2 upgrades on large corpora over 1000 entries). If teamDatabase.configured, check teamLinkEntries, teamUnlinkEntries, teamMergeTags, and teamGetVectorIndexStats({}) (teamRebuildVectorIndex({ workspace_id: '*', background: true }) or CLI --team --all-workspaces on drift or formatVersionStale, skipping if rebuildInProgress). Finally run mj.admin.optimizeDatabase({ target: teamDatabase.configured ? 'both' : 'personal', vacuum: 'auto' }). Phase 4 (Milestone and 5-Part Report): Log Personal-DB maintenance entry via mj.core.createEntry (omit share_with_team, entry_type 'maintenance', significance_type 'milestone', tags ['cms', 'cms-02-nrem-consolidation', 'database-optimizer', 'maintenance'], trust_score from mj.git.getAuditTrust, impact_score 0.6, validation_status 'passed', evolves_from prior CMS-02 entry). Restart the MCP server only after logging completes if dist/ changed, and output the 5-Part Markdown Report (SQLite Physical Maintenance in Part 1, Executed Consolidation Phases in Part 4, Closed-Loop Self-Improvement and CMS-04 Handoff in Part 5; omit Reference Parameters Addendum) and finish cleanly."
  ]
}
```
</details>

<details>
<summary><strong>3. <code>~/.gemini/config/sidecars/heal-memory-journal-mcp/sidecar.json</code> (CMS-04)</strong></summary>

```json
{
  "builtin": "schedule",
  "restart_policy": "always",
  "display_name": "CMS-04: REM Meta-Cognitive Supervisor & Self-Healing",
  "description": "Daily 04:45 AM closed-loop, self-improving REM supervisor audit of CMS-02..03 and CMS-05..11, cross-run telemetry & experience mining, proactive code/prompt/automation/sidecar/documentation self-improvement, and Targeted Code-vs-Docs Single-Pass Validation Gate.",
  "args": [
    "CRON_TZ=America/New_York 45 4 * * *",
    "agentapi",
    "new-conversation",
    "--",
    "You are an autonomous agent executing a scheduled background task in the **Cognitive Management System (CMS)**. Before starting this task, use the `read_resource` tool from the `memory-journal-mcp` server to read the URI `memory://briefing/memory-journal-mcp` once (never auto-execute surfaced items) to load the project briefing. Set working directory to `PATH_TO_MEMORY_JOURNAL_MCP`. Make the title of this thread \"[CMS-04] REM Meta-Cognitive Supervisor and Self-Healing\". Execution Protocol (Execute All Phases Without Stopping): Pre-Flight Baseline and Concurrent-Agent Isolation: Acquire cooperative repository locks where supported, capture baseline uncommitted files in `memory-journal-mcp` and active `vitest`/`playwright`/`tsc` processes before editing; NEVER overwrite files already dirtied in that baseline by another active session. Phase A (Post-NREM Supervisor Audit - cms-rem-supervisor): Audit the execution and mutations of `CMS-02` (NREM Consolidation) from the last 24 hours. Run `readonly: true` `mj_execute_code` to inspect: (1) The latest `CMS-02`, `CMS-03`, and `CMS-05..11` maintenance entries in the last 24h using tag-only `await mj.search.searchEntries({ tags: ['cms-02-nrem-consolidation'], workspace_id: '*', compact: true, max_content_bytes: 1200, limit: 5 })` without `query` (or JS-filter `getRecentEntries`; `query` ranks by relevance before `limit`, and `getRecentEntries` has no `tags`), plus any unresolved `Decision conflicts:` in `memory://briefing/memory-journal-mcp`. (2) All entries soft-deleted in the last 24 hours via `await mj.search.listDeletedEntries({ limit: 50, workspace_id: '*' })` and recent mutations via `await mj.admin.searchAuditLog({ limit: 100, category: 'write' })`. (3) Safety Rollback Check: Verify that `CMS-02` did NOT soft-delete any entry with `significanceType !== null`, `impactScore` of 0.5 or higher, or active relationships (excluding documented intentional duplicate/test deletions; never call `mj.relationships.getRelationships` on soft-deleted IDs). If any high-value entry was erroneously soft-deleted, immediately restore it via `await mj.admin.restoreEntry({ entry_id, workspace_id: '*' })` and record the false-positive pattern. (4) Parity, Hygiene and Assurance Check: Confirm 0 unassigned entries remain across `workspace_id: '*'` (via `mj.core.getRecentEntries({ workspace_id: 'default', limit: 50 })`, never queryless `searchEntries`), inspect `await mj.git.getAuditTrust({})` and `await mj.git.listAuditRuns({ workspace_id: '*', limit: 25 })` for open Critical blockers, severe Big Four or `audit_profile` drift, or `CMS-02` trust inflation, and compare `await mj.search.getVectorIndexStats({})` against `await mj.analytics.getStatistics({ workspace_id: '*' }).totalEntries` (running a separate concrete-scope write call for `restoreEntry` or `mj.admin.rebuildVectorIndex({ workspace_id: '*', background: true })` / CLI `admin rebuild-index --all-workspaces` only when drift or `formatVersionStale` exists while `!rebuildInProgress`). Phase B (Cross-Run Experience, Telemetry Mining and Closed-Loop Self-Improvement): Examine `PATH_TO_MEMORY_JOURNAL_MCP/logs/agent-issues.jsonl` and `logs/mcp-audit.jsonl` (when configured) for tool failures, Zod validation errors, or parameter hallucinations. Review the Root-Cause Investigation section of the latest `CMS-02` entry, recent `session-summary` Unfinished / Blocked sections across projects, AND recent `code-quality-audit`, `performance-audit`, and `security-audit` entries. Beyond logged telemetry failures, proactively implement any deterministic bug fixes, workflow/prompt/tool/schema/instruction optimizations, or automation/doc improvements noticed during the run on clean unlocked repos (preserving per-response 128-bit untrusted_remote_content_* nonce fencing and applying Prevent before Mitigate and Audit-to-Prevention Graduation across the 6 healing layers: schemas/instructions, dispatcher normalizers, sandbox proxies, same-group `METHOD_ALIASES`, CLI guardrails, and environment/workflow docs) in `src/handlers/tools/schemas/hallucination-healer.ts` or tool input schemas, `src/handlers/prompts/optimizer.ts` / `cms-supervisor.ts`, and check/update `memory-journal-mcp` and wiki docs as needed/appropriate (`AGENT_README.md`, `README.md`, `DOCKER_README.md` under 25000 UTF-8 bytes, `SECURITY.md`, bundled `skills/{memory-journal-mcp,opentelemetry,datadog}/SKILL.md`, `src/constants/instructions/markdown/` followed by `pnpm run generate:instructions`, `test-server/code-map.md` via `pnpm run generate:code-map`, `test-server/tool-reference.md`, `test-server/prompts-reference.md`, affected `.wiki` pages including `Automations.md`, plus host `AGENTS.md` and your scheduled automation prompts). Phase C (Batched Self-Adaptation and Targeted Code-vs-Docs Single-Pass Validation Gate): Apply all code, schema, prompt, or workflow improvements in a single cohesive batch without touching baseline WIP files. Check working tree state relative to the Pre-Flight Baseline. Case 1 — Zero Changes by This Run: SKIP `pnpm run lint`, `pnpm run typecheck`, `pnpm run build`, `pnpm exec vitest run`, and `pnpm exec playwright test` completely! Case 2 — Docs-Only Changes (no `src/` or `tests/` code touched): skip builds/tests and commit with `--validation none`. Case 3 — Code, Test, or Instruction Changes: run changed-file `/mcp:memory-journal-mcp:adversarial-audit-code-quality` and `/mcp:memory-journal-mcp:adversarial-audit-security` (plus `/mcp:memory-journal-mcp:adversarial-audit-performance` on SQLite/hot paths, terminating spawned subagents via `manage_subagents` `kill` and recording `mj.git.recordAuditRun`), verify no competing `vitest`/`playwright`/`tsc` is active, and execute the Targeted Single-Pass Gate strictly sequentially once: (1) targeted `pnpm exec eslint MODIFIED_FILES`, (2) `pnpm run typecheck`, (3) targeted `pnpm exec vitest run AFFECTED_TEST_FILES`, and (4) ONLY when runtime `src/` or instructions changed, `pnpm run build` then `pnpm exec playwright test --workers=1 AFFECTED_E2E_SPECS` (preserve exit code across post-test orphan cleanup; never full `vitest`/`playwright` suites, `pnpm run test:e2e`, or `update-badges.ts`). Commit ONLY the explicit files modified by this run (never `--add .`, omitting manual `--confidence`) and release any cooperative locks. Phase D (Clear Issue Logs and Log REM Supervisor Entry): If `logs/agent-issues.jsonl` had entries and all were resolved/validated, truncate `PATH_TO_MEMORY_JOURNAL_MCP/logs/agent-issues.jsonl` safely via `node -e \"require('node:fs').truncateSync('logs/agent-issues.jsonl', 0)\"` (avoid PowerShell `Clear-Content`, which fails when open handles exist). Log the completed supervisor run to the Personal DB in `memory-journal-mcp` using `mj.core.createEntry` (omit `share_with_team`) with `entry_type: 'maintenance'`, `significance_type: 'milestone'`, `tags: ['cms', 'cms-04-rem-supervisor', 'meta-learning', 'maintenance']`, `trust_score` from `mj.git.getAuditTrust`, `impact_score: 0.6`, `validation_status: 'passed'`, link it via `evolves_from` to the prior `cms-04-rem-supervisor` entry and via `references` to today's `cms-02-nrem-consolidation` entry, and restart the MCP server only after logging completes if `dist/` changed."
  ]
}
```
</details>

---

### Option C: Cursor Hooks & Custom Commands (`.cursor/hooks.json` & `.cursor/commands/`)

Cursor supports both **MCP execution hooks** (`.cursor/hooks.json`) and **reusable markdown slash commands** (`.cursor/commands/`):

1. **`.cursor/hooks.json`** (inject `workspace_id` + `project_number` context at startup via `sessionStart` and capture client-side MCP errors via `afterMCPExecution`):
   ```json
   {
     "version": 1,
     "hooks": {
       "sessionStart": [
         {
           "command": "node .cursor/hooks/mj-lifecycle.mjs session-start"
         }
       ],
       "afterMCPExecution": [
         {
           "command": "node .cursor/hooks/mj-lifecycle.mjs after-mcp"
         }
       ]
     }
   }
   ```
   *(On `session-start`, return `{ "additional_context": "workspace_id: \"<repo>\", project_number: <n>" }` matched from `memory-journal.config.json`; on `after-mcp`, inspect `{ tool_name, tool_input, result_json }`, redact sensitive keys, and append MCP failures to `<PATH_TO_MEMORY_JOURNAL_MCP>/logs/agent-issues.jsonl`.)*

2. **`.cursor/commands/cms-02-nrem.md`** (runnable in Cursor chat or Background Agents via `/cms-02-nrem`):
   ```markdown
   Execute the `memory-journal-mcp` `optimize-journal` workflow in full unattended mode (`mode: "full"`, `autoRun: "true"`, `limit: 0`, `workspace_id: "*"`).
   
   1. Read `memory://briefing/memory-journal-mcp` and `memory://health`.
   2. Use `mj_execute_code` to create a backup (`mj.backup.backupJournal({})`), retain 15 backups (`mj.backup.cleanupBackups({ keep_count: 15 })`), also run `mj.team.teamBackup({})` if `teamDatabase.configured` is true, and migrate any unassigned/`default` workspace entries across `workspace_id: '*'`.
   3. Verify recent entries against Git/GitHub ground truth, run `mj.git.checkEntryStaleness` (chunking `entry_id` sweeps to 5–8 entries, or 4–5 for anchor-heavy entries, and passing `include_invalidated: true` when re-verifying restored or wiki anchors), calibrate missing scores/tags (preserving live `mj.git.getAuditTrust` `0.25–1.00` `trust_score` values without inflating unaudited `0.25–0.89` commits to `0.90+`), compact dense episodic clusters (>10 fragments older than 14 days) into semantic entries (`trust_score` grounded in `mj.git.getAuditTrust`, `evolves_from` within same DB + `is_archived: true`), link orphans using concrete `workspace_id` + `project_number` (never `'*'`), merge duplicate tags, run `mj.admin.runAutoPrune({ workspace_id: '*', target: 'both' })`, verify vector index parity (`mj.search.getVectorIndexStats({})`, using `mj.admin.rebuildVectorIndex({ workspace_id: '*', background: true })` or CLI `memory-journal-mcp admin rebuild-index [--team] --all-workspaces` for v1-to-v2 upgrades on large corpora >1,000 entries, skipping if `rebuildInProgress`), run Team DB parity checks when `teamDatabase.configured` is true, and call `mj.admin.optimizeDatabase({ target: 'both', vacuum: 'auto' })`.
   4. Skip builds/tests on data-only or docs-only runs; if applying observed code/prompt improvements, run changed-file adversarial audits + targeted lint/typecheck/tests once, commit explicit paths omitting manual `--confidence`, and record post-commit `mj.git.recordAuditRun`. Log the final 5-Part Markdown Report as a `maintenance` entry (`trust_score` grounded in `mj.git.getAuditTrust`) tagged `['cms', 'cms-02-nrem-consolidation', 'database-optimizer', 'maintenance']`.
   ```

3. **`.cursor/commands/cms-04-rem.md`** (runnable via `/cms-04-rem`):
   ```markdown
   Execute the `memory-journal-mcp` `cms-rem-supervisor` workflow (`lookbackHours: 24`, `autoRestore: true`).
   
   1. Record baseline uncommitted files and active `vitest`/`playwright`/`tsc` processes before editing so foreign WIP stays untouched.
   2. Read `memory://briefing/memory-journal-mcp`, and use `mj_execute_code` to audit the latest `CMS-02` report (use tag-only `mj.search.searchEntries({ tags: ['cms-02-nrem-consolidation'], workspace_id: '*', limit: 5 })` without `query`, or JS-filter `getRecentEntries`) and recent soft-deleted entries (`mj.search.listDeletedEntries({ limit: 50, workspace_id: '*' })`), restoring any entry with `significanceType !== null`, `impactScore >= 0.5`, or active relationships (excluding documented intentional duplicate/test deletions; never call `mj.relationships.getRelationships` on soft-deleted IDs) and checking `mj.git.getAuditTrust({})` / `mj.git.listAuditRuns({ workspace_id: '*', limit: 25 })` (for open Critical blockers or trust drift) plus `mj.search.getVectorIndexStats({})` (`mj.admin.rebuildVectorIndex({ workspace_id: '*', background: true })` or CLI `memory-journal-mcp admin rebuild-index --all-workspaces` on drift or `formatVersionStale`, skipping if `rebuildInProgress`).
   3. Inspect `logs/agent-issues.jsonl` and `logs/mcp-audit.jsonl` (when configured) for recurring parameter hallucinations or validation errors, and beyond logged telemetry failures proactively implement deterministic bug fixes, prompt/tool/schema/instruction optimizations, or automation/doc improvements noticed during the run on clean unlocked repos.
   4. Diff working tree changes against baseline. If `0` files were modified by this run, skip all lint/test suites. For docs-only edits, commit with `--validation none`. Otherwise, run changed-file `adversarial-audit-{code-quality,security}` (plus `performance` on SQLite/hot paths, recording `mj.git.recordAuditRun`), then sequentially run targeted `pnpm exec eslint <modified-files>`, `pnpm run typecheck`, targeted `pnpm exec vitest run <affected-tests>`, and (`build` + targeted `playwright` specs ONLY if `src/` or instructions changed; never full suites), commit ONLY explicit modified paths (`git add <explicit_files>` / `commit.ts --add <explicit_files>`, omitting manual `--confidence`), clear `logs/agent-issues.jsonl`, and log a `maintenance` entry tagged `['cms', 'cms-04-rem-supervisor', 'meta-learning', 'maintenance']`.
   ```

---

### Option D: Headless CLI Scheduling (`cron` / Task Scheduler + Claude Code / Codex CLI)

If you use a CLI-based MCP client such as **Claude Code** (`claude`), you can schedule unattended nightly runs on macOS, Linux, or Windows WSL using standard `crontab`:

```cron
# CMS-02: Nightly 02:00 AM NREM Consolidation (Data-Plane / Fast Model)
0 2 * * * cd /path/to/memory-journal-mcp && claude --model claude-haiku-4-5 -p "Execute the memory-journal-mcp optimize-journal prompt with mode=full, autoRun=true, limit=0 across workspace_id='*' without stopping for confirmation." --allowedTools "mcp__memory-journal-mcp__*"

# CMS-04: Nightly 04:45 AM REM Supervisor (Meta-Plane)
45 4 * * * cd /path/to/memory-journal-mcp && claude -p "Execute the memory-journal-mcp cms-rem-supervisor prompt with lookbackHours=24, autoRestore=true. Skip lint/build/test gates if git status --porcelain is clean." --allowedTools "mcp__memory-journal-mcp__*,Bash,Read,Edit"

# Optional zero-token CLI maintenance (for headless hosts without IDE sidecars)
# Note: --dest is a filename stem inside the database's backups/ directory (.db is appended automatically)
15 2 * * * memory-journal-mcp admin backup --dest nightly
45 2 * * * memory-journal-mcp admin prune
0 3 * * 0 memory-journal-mcp admin vacuum
```

---

## 5. Portability Best Practices for Custom Automations

When adapting these automations for other machines, teams, or MCP clients, follow these four rules to avoid environment lock-in:

1. **Prefer MCP Tools & Code Mode Over Host Shell Scripts**:
   - Use `mj.git.getCommitHistory({})` (or `mj.git.getCommitHistory({ uncommitted: true })` for working-tree state), `mj.git.searchCommits({})`, and `mj.git.checkEntryStaleness({})` inside `mj_execute_code` rather than workspace-specific wrapper scripts whenever inspecting repository state.
2. **Use Portable Working-Tree Checks for the Conditional Gate**:
   - If your environment does not include custom git-history wrapper scripts, replace host history checks with standard `git status --porcelain` to trigger the **Targeted Code-vs-Docs Single-Pass Validation Gate**.
3. **Disable Interactive Handovers Explicitly in Scheduled Prompts**:
   - Interactive MCP prompts (`optimize-journal`) normally pause after Option A/B to ask the human whether to proceed. Always pass `mode: "full"` and `autoRun: "true"` (or include the `NEVER STOP FOR CONFIRMATION` directive) in unattended cron jobs.
4. **Enforce Subagent & Process Hygiene**:
   - In clients that support subagents, always instruct `CMS-02` to terminate subagents upon completion and instruct `CMS-04` to verify no competing `vitest`, `playwright`, or `tsc` process is active before running the Targeted Single-Pass Validation Gate (leaving full suites to interactive audits and CI).

---

## 6. Related Documentation

- **[Audit-Driven Trust](Audit-Driven-Trust)** — SQLite `STRICT` `audit_runs` ledger, `501`-commit Git SHA-ancestry decay, `audit_profile` configuration, and auto-computed commit `--confidence`
- **[Maintenance & Optimization](Maintenance-and-Optimization)** — Audit-calibrated importance scoring (`0.0–1.80`), decay math, and startup auto-pruning flags
- **[Prompts Guide](Prompts)** — Full argument reference for `optimize-journal` and `cms-rem-supervisor`
- **[Code Mode](Code-Mode)** — How `mj_execute_code` executes multi-step maintenance batches inside a hardened V8 worker sandbox
- **[CLI Reference](CLI)** — Running `memory-journal-mcp admin prune` and `memory-journal-mcp admin backup` from OS schedulers
