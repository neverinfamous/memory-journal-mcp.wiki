# 🛡️ Audit-Driven Trust

> [!TIP]
> **Value Proposition:** Audit-Driven Dynamic Trust replaces arbitrary agent-invented confidence numbers with an empirical `0.00–1.00` assurance score backed by a SQLite `STRICT` `audit_runs` ledger, Git SHA-ancestry freshness decay, and monotonic multi-pass audit outcomes — automatically powering `memory://briefing` `Assurance` rollups, `memory-journal-mcp commit` confidence trailers, and SQLite importance ranking.

Instead of asking AI agents to guess heuristic `trust_score` values (`0.90–1.00`), Memory Journal treats `0.25` as the unaudited baseline and earns higher assurance only from verified, recorded adversarial and domain audits whose covered files remain fresh in Git history.

> [!NOTE]
> **Disambiguation:** This page documents the **SQLite `STRICT` `audit_runs` code and documentation assurance ledger** (`record_audit_run`, `get_audit_trust`, `list_audit_runs`, and briefing `Assurance`). For the **operational JSONL MCP request telemetry trail** (`memory://audit`, `search_audit_log`, and CLI `admin audit`), see [Audit Trail](Audit-Trail).

---

## 🔄 Lifecycle Architecture

```mermaid
flowchart LR
  A["Adversarial / Domain Audit"] --> B["record_audit_run"]
  B --> C["SQLite STRICT audit_runs"]
  G["Git 501-Commit Ancestry & ls-tree"] --> D["Audit Trust Engine (0.25 + 0.55 Big4 + 0.20 Profile)"]
  C --> D
  D --> E["memory://briefing Assurance Row"]
  D --> F["commit CLI Auto --confidence (+1 Pending Edit Decay)"]
  E --> H["SQLite importanceScore (0.9375x..1.80x)"]
  F --> H
  F --> I["get_commit_history (techDebtAudit)"]
```

---

## 🧮 3-Tier Scoring Equation (`0.00–1.00`) & Outcome Weights

Every workspace or file-scoped trust evaluation combines three additive tiers (clamped to `0.00–1.00` and hard-capped at `0.00` whenever any covering run reports an open Critical finding):

- **Baseline (`0.25`)** — Unaudited starting floor for valid changes (`0.00` when `--validation failed` or `criticalBlocker: true`).
- **Core Big Four (`0.55` total, `0.1375` each)** — `code-quality`, `comments`, `performance`, and `security`.
- **Supplementary / Domain `audit_profile` (`0.20` total)** — Defaults to `["doc-audit"]`. Any Big Four duplicates in `audit_profile` are filtered out automatically, and the `0.20` budget is split equally across the remaining configured profile slugs (`0.20 / N`).

For each audit kind, a covering run contributes `tierSlotWeight * outcomeWeight * freshnessMultiplier`:

| Audit Run State (`computeOutcomeWeight`) | Condition | Outcome Weight | Notes |
| --- | --- | --- | --- |
| **Open Critical Blocker** | `open_counts.critical > 0` | **`0.00`** | Sets `criticalBlocker: true` and hard-caps the affected file/workspace score to `0.00` |
| **`converged`** | `0` open findings, `pass_count >= 2` | **`1.00`** | Multi-pass adversarial convergence |
| **`passed` (multi-pass)** | `0` open findings, `pass_count >= 2` | **`1.00`** | Verified across two or more passes |
| **`passed` (single-pass)** | `0` open findings, `pass_count === 1` | **`0.65`** | Single-pass clean audit |
| **`findings_open` (High)** | `open_counts.high > 0` | **`0.20`** | Unresolved High severity finding(s) |
| **`findings_open` (Moderate)** | `open_counts.moderate > 0` (`high === 0`) | **`0.45`** | Unresolved Moderate severity finding(s) |
| **`findings_open` (Low, multi-pass)** | `open_counts.low > 0` (`high/moderate === 0`), `pass_count >= 2` | **`0.85`** | Minor residual Low finding(s) after multi-pass review |
| **`findings_open` (Low, single-pass)** | `open_counts.low > 0` (`high/moderate === 0`), `pass_count === 1` | **`0.55`** | Minor residual Low finding(s) after single-pass review |

**No Perverse Incentives on Fixes:** `fixed_counts` (`{ critical, high, moderate, low }`) is persisted strictly as historical remediation telemetry and **never** penalizes `outcomeWeight` — agents are rewarded, never punished, for finding and fixing defects before recording an audit.

---

## 🌿 Git SHA-Ancestry Decay, New-File Guard & Layering

Audit assurance decays deterministically as code evolves after an audit's `head_sha`:

- **Single-Pass `501`-Commit Ancestry Window:** `get_audit_trust` scans up to `501` commits (`%H` ancestry) in a single `git --no-optional-locks` pass and maps semantic touches since `head_sha` to a monotonic `freshnessMultiplier`:
  - `0` semantic touches → **`100%`** (`1.00`)
  - `1` semantic touch → **`75%`** (`0.75`)
  - `2` semantic touches → **`50%`** (`0.50`)
  - `3` semantic touches → **`25%`** (`0.25`)
  - `4+` semantic touches (or `head_sha` beyond the `501`-commit window) → **`0%`** (`0.00`)
- **Non-Semantic Commit Exemptions:** `docs`, `style`, and `chore(docs|badges)` commits never decay code-tier (`Big Four`) audit runs.
- **Domain-Path Touch Isolation:** Documentation and domain audits (built-in matchers for `doc-audit`, `cli-audit`, `briefing-audit`, `repo-map-audit`, `prompt-resource-audit`, `dynamic-audit`, and `observability-audit`, plus per-repo `audit_matchers` overrides) decay **only** when their domain paths change — for example, `cli-audit` decays only on `src/cli.ts` / `src/cli/**` commits and `doc-audit` decays only on documentation/wiki paths.
- **Backwards Rename Tracking & Brand-New File Guard:** File history follows renames backwards from current paths to their path at `head_sha`, while `git ls-tree -r -z <head_sha>` (`--no-optional-locks --name-only`) verifies existence at audit time so brand-new files added after a full-repo `["*"]` audit receive **`0%`** inherited audit credit (`0.25` baseline) until audited.
- **Top-16 Per-Kind Covering-Run Layering:** Up to `16` recent runs per `audit_kind` layer together: narrow file/directory `scope_paths` override older `["*"]` baselines on covered paths without erasing full-repo coverage for untouched files, and non-ancestor or off-branch `head_sha` runs (without open Critical blockers) never shadow valid older ancestor runs.
- **Graceful `db_only` Fallback:** When no local Git repository is available (or over `networkTransport` without a registered local repo path), `get_audit_trust` falls back cleanly to `mode: "db_only"`.

---

## ⚙️ Configuring `audit_profile` & `audit_matchers`

Configure `1..32` lowercase supplementary/domain audit slugs (`/^[a-z][a-z0-9-]{1,63}$/`, default `["doc-audit"]`) and optional data-driven `audit_matchers` (repo-relative POSIX path-prefix overrides for non-core `audit_profile` slugs; Big Four core slugs, wildcards `*`, and `..` are rejected fail-closed) per project via `memory-journal.config.{json,yaml}`, `PROJECT_REGISTRY`, or MCP `admin` tools:

```json
{
  "projectRegistry": {
    "my-repo": {
      "path": "/workspace/repos/my-repo",
      "project_number": 1,
      "audit_profile": ["doc-audit", "cf-security-audit"],
      "audit_matchers": {
        "cf-security-audit": ["src/workers", "wrangler.toml"]
      }
    }
  }
}
```

- **MCP Registry Tools (`admin` / `mj.admin.*`):** `register_project` and `update_project` accept optional `audit_profile?: string[]` and `audit_matchers?: Record<string, string[]>` (omitting either field on `update_project` or CLI `memory-journal-mcp project update` preserves the existing configuration; passing `audit_matchers: null` on `update_project` clears custom matchers). `get_project` and `list_projects` return both fields and immediately invalidate cached briefing `Assurance` rollups on change.
- **Model Provenance (`Migration 038`):** `record_audit_run` accepts an optional free-form `model` string (`1..128` printable single-line chars using `"<model>"` or `"<model> (<effort>)"`, e.g., `"gemini-4-carbon (medium)"`) as pure auditability metadata with zero impact on deterministic `0.00–1.00` trust scoring. `get_audit_trust` surfaces `by_audit_kind.*.latest_model` (across both `git` and `db_only` modes), and `list_audit_runs` supports exact `model` filtering.
- **External Audit Ingestion (`--record-stdin-json`):** `dist/cli/commands/audit-trust.js --record-stdin-json` provides a lightweight `< 100ms` Node/SQLCipher CLI endpoint (zero ONNX/Commander/MCP SDK imports) so third-party audit adapters can persist validated `audit_runs` records with identical validation parity to MCP `record_audit_run`.

---

## 🧩 End-to-End Surface Reference

| Surface | Component | Behavior |
| --- | --- | --- |
| **MCP Tools (`git` / `mj.git.*`)** | `record_audit_run`, `get_audit_trust`, `list_audit_runs` | `record_audit_run` (`write` scope; blocked in `readonly`/`-write`) validates SHA, monotonic outcome/counts, POSIX `scope_paths`, and same-workspace `entry_id` inside an `.immediate()` transaction; `get_audit_trust` computes workspace or `paths`-scoped (`1..500`) scores; `list_audit_runs` paginates (`workspace_id: '*'` supported). |
| **Session Briefing** | `memory://briefing` **`Assurance`** row | Renders `0.86 (4/4 Big4 · 1/1 Supp · N drifted files)` or `0.00 (🚨 Critical open · ...)`. Uses an `O(1)` synchronous SQLite `0`-run fast-path (skipping `git` spawns when `audit_runs` is empty) + 60s `(db_path, repo_root, workspace_id, latest_audit_run_id, audit_profile, audit_matchers, head_token)` LRU cache. |
| **Commit CLI & Probe** | `memory-journal-mcp commit` & `dist/cli/commands/audit-trust.js` | When `--confidence` is omitted, auto-computes staged trust pre-trailer with `+1` pending semantic edit decay on modified files, `0.25` baseline/new-file fallback, and `0.00` on `--validation failed`. Non-Node runtimes invoke `node dist/cli/commands/audit-trust.js --stdin-json` (`{ trustScore, baselineScore, criticalBlocker, mode }`). |
| **Importance Engine** | SQLite & JS `importanceScore` (`0.0–1.80`) | Scales base importance by `anchorMultiplier * trustMultiplier`, where `trustMultiplier = MAX(0.1, 0.65 + 1.15 * COALESCE(trust_score, 0.25) + (validation_status === 'failed' ? -0.55 : 0.0))` (`0.9375x` at `0.25` baseline up to `1.80x` at `1.00`, max total `1.80`). |
| **Tech-Debt Mining** | `get_commit_history({ techDebtAudit: true })` | Surfaces high-impact commits (`impact >= 0.5`) whose audit-grounded trust/confidence is below `0.8` (`meta.trust ?? meta.confidence < 0.8`) or `validation === 'failed'`. |
| **Historical Backfill** | `scripts/backfill-audit-runs.ts` | Idempotent CLI utility to seed `audit_runs` from prior structured adversarial/domain audit journal entries. |

---

## 💻 Quick Code Mode Workflow

```javascript
// Inside mj_execute_code with concrete top-level { workspace_id: "my-repo", project_number: 1 }
await mj.git.recordAuditRun({
  audit_kind: "security",
  scope_paths: ["src/auth", "src/handlers"],
  head_sha: "a1b2c3d",
  pass_count: 2,
  outcome: "converged",
  open_counts: { critical: 0, high: 0, moderate: 0, low: 0 },
  fixed_counts: { high: 1, moderate: 2 },
  model: "gemini-4-carbon (medium)"
});

return await mj.git.getAuditTrust({ paths: ["src/auth/token.ts"] });
```

---

## 🔗 Related Pages

- [Git Integration](Git-Integration) — full parameter schemas for `record_audit_run`, `get_audit_trust`, `list_audit_runs`, and `get_commit_history`
- [Session Briefings](Session-Briefings) — live `Assurance` row format, `0`-run fast-path, and 60s LRU cache
- [Prompts Guide](Prompts) — `adversarial-audit-*` closing `recordAuditRun` steps and `optimize-journal` Trust Calibration
- [CLI Reference](CLI) — `memory-journal-mcp commit` auto `--confidence` and standalone `audit-trust.js` (`--stdin-json` probe and `--record-stdin-json` external recorder)
- [Schema](Schema) — `STRICT` `audit_runs` DDL (Migrations `036`–`038`) and `importanceScore` alignment
- [Maintenance & Optimization](Maintenance-and-Optimization) — `CMS-02` NREM non-inflation invariants for `trust_score`
- [Audit Trail](Audit-Trail) — separate operational JSONL MCP tool/resource invocation logging (`memory://audit`, `search_audit_log`)
