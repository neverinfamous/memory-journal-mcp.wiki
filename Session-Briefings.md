# 📋 Session Briefings

> [!TIP]
> **Value Proposition:** `memory://briefing` is a compact, live snapshot of repository, journal, graph, and git state that an agent reads once at session start — roughly **1k–1.4k tokens** at typical settings — so it can resume work without re-reading code or history.

---

## ✨ What a Briefing Is

The briefing is **assembled on every read** from live state (GitHub, SQLite, local `git`), not stored. Read it with:

- `memory://briefing` — the active workspace (resolved from the registry, session scope, or cwd).
- `memory://briefing/{+repo}` — an explicit registered repository (`?pin_session=false` previews a secondary repo without pinning the session).
- The `load-briefing` prompt — asks the agent to read the briefing and ground itself.

Mid-session, prefer the much lighter `memory://agent-context/{+repo}` (scope + session entries) or `memory://graph/{+repo}` (recent relationship neighborhood, ~600 tokens) instead of reloading the full briefing. See [Resources](Resources) for every URI.

> [!TIP]
> **Recommended Thread Opener:** Passing the exact `memory://briefing/{repo}` URI lets an agent call `read_resource` in one step without probing templates, and specifying `memory://agent-context/{repo}` prevents ambiguous `default` resolution in multi-repo setups:
> - **Everyday (same-repo):** `Read memory://briefing/{repo} once (if unavailable, continue and use memory://agent-context/{repo}?session_id=<id> for recovery).`
> - **Cross-repo / explicit project scope:** `Read memory://briefing/{repo} once for \`{repo}\` (project #{project_number}). If the briefing fails, continue without blocking and use memory://agent-context/{repo}?session_id=<id> (not bare memory://agent-id) for scope recovery.`
>
> Replace `{repo}` in all three places (and `{project_number}` when using the cross-repo template).

---

## 🧱 Rows

| Row | Contents | Controlled by |
| --- | --- | --- |
| **GitHub** | Repo, branch with `(↑N ↓M)` sync, CI status, `Dirty (XM, YU)` working tree (with `· touches #id` when dirty files overlap anchored decisions), `Map:` / `Code map:` pointers | `briefingWorkflows`, `briefingWorkflowStatus` |
| **Tracking** | Issues, PRs (or open/merged/closed breakdown; counts suffix `+` such as `N+ open` when the fetched page hits the cap), active-branch `Current PR (#N): review · CI`, Copilot review summary, milestones | `briefingIssues`, `briefingPrs`, `briefingPrStatus`, `briefingMilestones`, `briefingCopilot` |
| **Journal** | Entry count, workspace, `Latest:` entries (priority tiers when commits are shown: `primary` → `maintenance` [collapsed to newest per identical tag set] → secondary `test_entry` [demoted below non-test primary/maintenance work without tag-set collapse] → overflow `session-summary` → `commit-narrative`; recency fetch excludes `commit-narrative` and backfills only when the importance-filtered `Latest:` selection has fewer than `briefingEntries` entries) with link-degree badges `↔N` / `⚪`, `Summary:` (appends ` · Nd ago` when ≥ 2 days old), optional `Team:` previews | `briefingEntries`, `briefingSummaries`, `briefingImportanceThreshold`, `briefingIncludeTeam` |
| **Assurance** | [Audit-Driven Trust](Audit-Driven-Trust) score (`0.25` unaudited baseline up to `1.00`, or `0.00 (🚨 Critical open · ...)`), counts-only Big Four & supplementary coverage (`N/4 Big4 · M/T Supp`), and drifted-file count (`O(1)` synchronous SQLite `0`-run fast-path skipping `git` spawns when no `audit_runs` exist + 60s `(db_path, repo_root, workspace_id, latest_audit_run_id, audit_profile, audit_matchers, head_token)` LRU cache invalidated immediately by `record_audit_run`, `register_project`, `update_project`, `delete_project`, and `restore_backup`; omitted when `workspace_id` is empty or `'*'`) | Automatic when concrete workspace resolves |
| **Config** | Only actionable state (`mode: readonly`, missing team/GitHub setup, `IO: N roots`) — omitted when empty | — |
| **Insights** | Stars/forks/traffic and an analytics digest (also supplies the Graph row's `🔗 density` metric) | `briefingInsights` |
| **Graph** | Relationship totals, 14-day pivots (below), causal counts, expand hints | `briefingGraph` |
| **Git History** | Recent commits with `→#entryId` links (filtering automated badge-refresh chores) and `History-Impact` velocity | `briefingCommits` |

When high-priority journal anomalies exist, a `⚠️ **Journal Health:**` banner renders above the table (with optional Deprecation and transient Vector Maintenance notices rendering directly below that banner, still above the table).

Setting any count to `0` or any toggle to `false` hides its row **and** skips the GitHub/SQLite/`git` work behind it. All 14 keys are documented in [Configuration](Configuration#session-briefing-customization) and can be hot-reloaded with `update_configuration`.

---

## 🧭 Graph Pivots & Signals

With `briefingGraph: true` (default) the **Graph** row surfaces conditional signals that cost **zero tokens when empty**:

- **Unlinked (14d)** — share of recent entries with no relationships; ⚠️ appears when ≥ 5 samples and > 30% are unlinked.
- **Active threads (14d)** — recency-weighted hubs of fresh work. `commit-narrative` and `session-summary` entries are excluded as hubs (while `session-summary` entries still count as peers, inbound links from `commit-narrative` entries onto non-narrative hubs carry a damped `0.35×` weight, hubs must also have `>= 1` recent non-`commit-narrative` peer (`peer_weight >= 0.2`) so automated commit-narrative auto-links alone cannot resurrect inactive/superseded hubs, and inbound `evolves_from`/`resolved` edges carry a `0.35×` supersession damping so older superseded targets do not outrank their newer replacements; shared-anchor peer lookups exclude archived entries `is_archived = 0`), `project_decision`/`bug_fix`/`feature_implementation`/`planning` hubs receive a `1.25×` boost while routine `maintenance` chains are weighted at `0.25×`, link weight decays quadratically over a ~3-day scale, and inbound/outbound contributions are capped so old, recap, or automated maintenance hubs cannot dominate. Selection ranks unshown non-superseded threads first (`tier0`), then unshown targets superseded by an entry already displayed in `Latest:`/`Summary:` (`tier1Superseded` via covered `querySupersededTargets`), and finally shown hubs (`tier2Shown`). Unshown hubs whose normalized unfenced first-line preview (`rawDedupText`, when the normalized key is `>= 12` chars) matches an entry already shown in `Latest:`/`Summary:` — or matches another active thread after short hex commit SHAs, digit runs, and trailing provenance-only parentheticals (commit SHAs, entry refs, dates, or active workspace name — e.g. `Pass 137 …` / `Pass 138 …`, while preserving semantic qualifiers such as `(OAuth 2.1)`) are masked/stripped — are suppressed/collapsed to the highest-scored hub while keeping `tier2Shown` intact for small workspaces. Clipped previews close an author-balanced inline code span instead of dropping it when dropping would leave under 60% of the label budget, placing `…` inside the closed span (backing up to the last `/`, `-`, `.`, or `_` separator when ≥ 50% of the span remains) so a truncated token never reads as a complete identifier. `(+N)` is the recent link count.
- **Blocked** — `#A ← #B` for unresolved `blocked_by` edges.
- **Decision conflicts** — `#Newer ↔ #Older (<fenced anchor_path>[ +N])` (capped at `3`) when two active, non-archived, un-superseded `project_decision` entries created within the last 14 days share at least one `valid`/`pending` `anchor_path` with no canonical `evolves_from` or `resolved` link in either direction (`commit-narrative` and `session-summary` excluded; transitive supersession chains surface only un-superseded head decisions).
- **Stale anchors** — high-signal non-archived entries whose creation or `reviewed_at` baseline falls within the **last 14 days** (`project_decision`, significant, or impact ≥ 0.7; `commit-narrative`, `maintenance`, and `session-summary` excluded; decisions first) that still carry `stale` file anchors. Sample IDs skip entries already shown in `Latest:`, `Summary:`, or `Active threads` whenever unshown candidates exist.
- **Dirty touches** *(rendered on the **GitHub** row as `Dirty (XM, YU) · touches #id` when `briefingGraph: true`)* — uncommitted files that overlap high-signal anchored decisions and notes (`path`, `path#symbol`, and `path:line`; `commit-narrative`, `maintenance`, and `session-summary` entries excluded).

Setting `briefingGraph: false` removes the pivots and restores the legacy `Context Hubs` list.

---

## 🧹 Keeping `Stale anchors` Actionable

An anchor is *stale* when its file received **real** commits after the entry's baseline. To keep the signal meaningful:

1. **Non-semantic commits are ignored** — `docs`, `style`, and `chore(docs|badges)` commits never flip an anchor stale (and never keep one stale).
2. **Review baseline** — `check_entry_staleness` counts commits since the **later** of the entry timestamp and the anchor's `reviewed_at` (Migration 034). `reviewed_at` is stamped whenever an anchor becomes `valid`, including when you acknowledge it with `mark_anchors_stale({ updates: [{ id, status: 'valid' }] })`.
3. **Recency window** — the briefing counts only active non-archived entries whose creation timestamp or `reviewed_at` review baseline falls within the last 14 days. Older stale anchors remain in storage and in the `memory://repo-map` overlay.
4. **Self-healing** — a stale anchor reverts to `valid` automatically when no semantic commits remain since its baseline.

Workflow: after a refactor, run `check_entry_staleness` (it mutates anchor status), review the listed decisions, and acknowledge the ones that are still correct.

---

## ⚙️ Tuning & Budgets

- Default tuning keeps the briefing small; raise `briefingEntries`/`briefingCommits` only when agents need more history.
- `briefingImportanceThreshold` filters low-importance personal entries in `Latest:` (primary entries fall back independently to sub-threshold primary rows whenever zero primary candidates meet the threshold so `maintenance`, `test_entry`, overflow `session-summary`, or `commit-narrative` rows never evict decisions, bug fixes, or technical notes); `Summary:` fetches bypass `briefingImportanceThreshold` up to `briefingSummaries`, while any older overflow `session-summary` rows in `Latest:` still respect the threshold and rank after primary, `maintenance`, and `test_entry` entries. When `briefingCommits > 0`, `Latest:` excludes `commit-narrative` from the primary recency window (backfilling only when the importance-filtered `Latest:` selection has fewer than `briefingEntries` entries) and collapses repeated `maintenance` rows sharing an identical normalized tag set to the newest selected entry.
- Briefings are untrusted-content aware: remote text (commit subjects, issue titles, previews, conflicting anchor paths) is truncated and fenced in per-response 128-bit nonce `<untrusted_remote_content_<32-hex>>` tags.
- Over HTTP transports (both stateful and stateless), ambient host-CWD fallback (`process.cwd()`) is suppressed so local git/CHANGELOG/code-map probes run **only** for explicitly registered `projectRegistry` repository paths (GitHub REST probes continue to run when `GITHUB_TOKEN` and repository metadata are configured).

---

## 🛠️ Troubleshooting

| Symptom | Cause / Fix |
| --- | --- |
| Row missing | The data source is empty or the matching count is `0` / toggle is `false` (for example `Insights` when `briefingInsights: false`). |
| `Stale anchors` count seems stuck | The entries are inside the 14-day window and their files have real commits — review and acknowledge, or let them age out. |
| No GitHub rows | `GITHUB_TOKEN` unset (`Config` shows `github: no (token unset)` when at least one GitHub REST briefing feature is enabled, and suppresses that notice when all GitHub briefing toggles are `0`/`false`); REST calls are skipped entirely. |
| Briefing resolves the wrong repo | Pass `memory://briefing/{+repo}` and confirm the registry entry in `PROJECT_REGISTRY`. |
| Tool descriptions or toggles look out of date after an upgrade | Refresh the MCP server in your client. Respawns can take a minute under load. |

---

## 🔗 Related

- [Repo Maps](Repo-Maps) — live `memory://repo-map/{+repo}` file tree, git recency, SQLite anchors, and `code-map.md` discovery surfaced from the briefing's `GitHub` row
- [Audit-Driven Trust](Audit-Driven-Trust) — `STRICT` `audit_runs` ledger, 3-tier scoring formula, and SHA-ancestry decay behind the `Assurance` row
- [Session Summaries](Session-Summaries) — the structured retrospectives the briefing surfaces
- [Resources](Resources) — `memory://briefing`, `memory://graph`, `memory://agent-context`, `memory://repo-map`
- [Configuration](Configuration#session-briefing-customization) — all briefing keys, env vars, and CLI flags
- [Relationships](Relationships) — how links feed degree badges and active threads
- [Schema](Schema) — `entry_anchors.reviewed_at` and supporting indexes
