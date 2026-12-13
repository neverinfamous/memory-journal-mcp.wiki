# 🗺️ Repo Maps

> [!TIP]
> **Value Proposition:** `memory://repo-map` is a live, read-only, token-budgeted repository file tree (~**400–900 tokens** at defaults) that supplements [Session Briefings](Session-Briefings) with directory file counts, single-pass cached Git recency, live SQLite `entry_anchors` rollups, two-tier file descriptions, and automatic `code-map.md` section discovery — requiring **zero external scripts** and **zero tracked-file edits**.

---

## ✨ What a Repo Map Is

When an agent starts a session, `memory://briefing/{+repo}` surfaces a compact pointer (`Map: memory://repo-map/<repo>` and conditional `Code map: <path>`). Instead of running recursive directory listings or guessing file layouts, agents read the live repo map directly:

- `memory://repo-map` — active workspace (resolved from `PROJECT_REGISTRY`, sticky session scope, or local `cwd` on stdio).
- `memory://repo-map/{+repo}` — an explicit registered repository (for example `memory://repo-map/my-repo?path=src&depth=2`). Alias: `memory://journal/repo-map`.
- `memory-journal-mcp admin repo-map` — the offline CLI counterpart using the exact same rendering engine.

Reading `memory://repo-map/{+repo}` is **strictly read-only** and never mutates sticky session workspace scope (`?pin_session` is rejected — omit it).

---

## 🧱 Enriched Layers

Every repo map combines five bounded signals into one compact Markdown response:

| Layer | Source | Freshness & Cost |
| --- | --- | --- |
| **Bounded Directory Tree & Counts** | Async filesystem walk (`MAX_WALK_ENTRIES = 5,000`, skips build/vendor/ignored dirs) | 60s private LRU cache (`max 32` entries), shared across `include_git`/`include_anchors`/`max_entries` pivots |
| **Git Recency** | Single-pass `git --no-optional-locks log --no-renames --name-only -n 100` (`2 MiB` buffer, `8s` timeout) | 60s LRU cache (`gitAvailable: false` is never negative-cached; concurrent cold calls coalesce in-flight) |
| **Live SQLite `entry_anchors`** | Single indexed `queryRepoMapAnchors` query (`deleted_at IS NULL`, `is_archived = 0`, excludes `invalidated`/`unresolvable`) rolled up to ancestor directories (`📌 N #id1, #id2`) | **Always live** on every read — new journal anchors appear immediately without waiting for scan TTL expiry |
| **Two-Tier File Labels** | Tier 1: curated `# purpose` comments from `AGENT_README.md` (`<!-- BEGIN: REPO_TREE -->`) or `REPO_MAP.md`. Tier 2: deterministic header fallback (`# H1`, `[INTENT]`, leading JSDoc, `package.json` `description`; max `40` files × `1 KB`) | Cached alongside the bounded scan (`60s` TTL) |
| **`code-map.md` Discovery** | Parallel probe of `test-server/code-map.md`, `docs/code-map.md`, `code-map.md` (`64 KB` scan for `Last Updated` + top `##` sections) | Emits **0 tokens** when no code map exists |

---

## 🔍 Query Parameters

| Parameter | Default | Bounds / Values | Description |
| --- | --- | --- | --- |
| `path` | _(repo root)_ | Safe relative subpath | Drill into a subdirectory (e.g. `?path=src/handlers`) |
| `depth` | `2` | `1`–`4` | Directory traversal depth |
| `max_entries` | `120` | `1`–`250` | Maximum rendered tree rows |
| `include_git` | `true` | `true` \| `false` | Toggle single-pass git recency overlay |
| `include_anchors` | `true` | `true` \| `false` | Toggle live SQLite `entry_anchors` overlay |

Invalid bounds, blank `?path=`, `?pin_session`, wildcard `*`, or forbidden prototype keys (`__proto__`, `constructor`, `prototype`) fail closed with `ProtocolError(InvalidParams)`.

---

## 💻 Offline CLI (`admin repo-map`)

Inspect any registered or local repository directly from the terminal or CI scripts:

```bash
# Root overview (depth 1)
memory-journal-mcp admin repo-map --repo my-repo --depth 1

# Subdirectory drill-down without opening SQLite
memory-journal-mcp admin repo-map --repo my-repo --path src/handlers --depth 2 --no-anchors

# Machine-readable JSON envelope ({ workspaceId, markdown })
memory-journal-mcp admin repo-map --repo my-repo --depth 1 --json
```

Passing `--no-anchors` skips opening the SQLite database completely. See [CLI Reference](CLI#admin) for all shared database/config flags.

---

## ⚙️ Setting Up Your Own Repositories

1. **Zero-Config Single Repo:** Run `memory-journal-mcp` over stdio inside your repository and read `memory://repo-map` (or `memory://repo-map/default`).
2. **Multi-Repo Workspaces:** Register each repository's local `path` (and optional `project_number`) in `PROJECT_REGISTRY` via `memory-journal-mcp project create <name> --path /abs/path` or `memory-journal.config.json`, then read `memory://repo-map/<name>`.
3. **Optional Curated Labels & Architecture Index:**
   - Add an `AGENT_README.md` with a `<!-- BEGIN: REPO_TREE -->` … `<!-- END: REPO_TREE -->` block (or `REPO_MAP.md`) to supply human-curated `# purpose` comments alongside automatic header extraction.
   - Add a `code-map.md` at `test-server/code-map.md`, `docs/code-map.md`, or `code-map.md` to surface its section index automatically in both `memory://briefing/{+repo}` and `memory://repo-map/{+repo}`.
   - Multi-repo fleets can optionally pair live `memory://repo-map/{+repo}` reads with a scheduled static-curation pass (`CMS-08`; see [Automations](Automations)) to keep `AGENT_README.md` labels and `code-map.md` fresh.

---

## 🔐 Security & Transport Boundaries

- **Path & Symlink Containment:** `resolveSafeSubpathAsync` rejects `..`, leading `/` / `\`, Win32 drives/UNC/ADS (`:`), and control characters, walks every prefix segment with `lstat` (blocking intra-repo symlinks/junctions), verifies `fs.promises.realpath()` containment, skips symlinks/junctions during directory walks, and opens label/code-map files with `O_NOFOLLOW` + `handle.stat().isFile()`.
- **Secret & Restricted Directory Exclusions:** Always excludes `.env*` (allowing only `.env.{example,sample,template}`), `secrets.env`, `.dev.vars*`, `*.pem`/`*.key`/`*.p12`/`*.pfx`/`*.jks`/`*.keystore`/`*.tfvars`, SSH private keys, `.git-credentials`, `.pgpass`, `terraform.tfstate`, `mcp_config*.json` (allowing only `.example`/`.sample`/`.template` and `mcp-config-example.json`), `memory-journal.config.json`, `credentials.json`, `.npmrc`, `.netrc`, `.pypirc`, `.agents/scratch`, and credential directories (`.ssh`, `.aws`, `.gnupg`, `.kube`, `.docker`, `.azure`, `.terraform`) — including case-insensitive direct `?path=` targets.
- **Prompt-Injection Fencing:** Over MCP `resources/read`, both the `Code map:` metadata line (inline fence) and the rendered tree (block fence) use per-response 128-bit `<untrusted_remote_content_<32-hex>>` fences (redrawing on nonce collisions; offline CLI falls back to static `<untrusted_remote_content>`).
- **HTTP / Stateless Transports:** Ambient host `process.cwd()` fallback is disabled (`networkTransport === true`), and `ALLOWED_IO_ROOTS` containment is enforced on registered repository paths.

---

## 🔗 Related

- [Session Briefings](Session-Briefings) — surfaces `Map:` and `Code map:` pointers at session start
- [Resources](Resources) — complete URI catalog (`memory://repo-map`, `memory://briefing`, `memory://graph`, `memory://agent-context`)
- [CLI Reference](CLI#admin) — `memory-journal-mcp admin repo-map` flags and output modes
- [Automations](Automations) — optional `CMS-08` static `AGENT_README.md` curation & `.git` maintenance
- [Configuration](Configuration) — `PROJECT_REGISTRY`, `ALLOWED_IO_ROOTS`, and multi-repo setup
