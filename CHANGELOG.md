# Wiki Changelog

All notable changes to the memory-journal-mcp wiki.

Format follows [Keep a Changelog](https://keepachangelog.com/).

---

## [Unreleased]

### Fixed

- **Wiki Drift**: Corrected Hush Protocol tool names (`team_pass_flag` → `pass_team_flag`) and schema metadata payload boundaries (`target_user`, `link`, `flag_type`) across `Tools.md`, `Team-Collaboration.md`, `Resources.md`, and `Home.md` per automated drift report.
- **Wiki Drift**: Updated resource counts in `Home.md` and `Resources.md` to accurately reflect the 38 total MCP resources (29 static).

### Added

- **Configuration**: Added `ALLOWED_IO_ROOTS` to the `Configuration.md` environment variables list and `Development (Source + Debug)` template.
- **Installation**: Added `ALLOWED_IO_ROOTS` to the custom database path Docker configuration example in `Installation.md`.
- **Hush Protocol**: Created dedicated `Hush-Protocol.md` documentation guide framing the strategy, sequence diagrams, and configuration workflows for the protocol. Integrated the page into the central navigation sidebar.
- **Hush Protocol**: Documented `pass_team_flag` and `resolve_team_flag` tools in `Team-Collaboration.md` and `Tools.md` Quick Reference.
- **Hush Protocol**: Documented `memory://flags` (active flags dashboard) and `memory://flags/vocabulary` (flag vocabulary) resources in `Resources.md` and `Team-Collaboration.md`.
- **Configuration**: Added `--flag-vocabulary` CLI option and `FLAG_VOCABULARY` env var to `Configuration.md`.
- **Code-Mode**: Added `passTeamFlag`, `resolveTeamFlag`, `flag()`, and `resolveFlag()` aliases to `mj.team` API table.
- **Tools**: Added `flag` entry type to the Entry Types reference list.
- **Global**: Updated all internal references from 68 → 70 tools, 23 → 25 team tools, and 34 → 36 resources (25 → 27 static) across `Architecture.md`, `Code-Mode.md`, `Home.md`, `Installation.md`, `Quick-Start.md`, `Tool-Filtering.md`, `Tools.md`, `Resources.md`, and `Team-Collaboration.md`.
- **Skills**: Documented the `github-copilot-cli` native agent skill and the `Copilot Audit` GitHub Commander workflow across `Skills.md` and `Copilot-Integration.md`.
- **Analytics**: Documented the new `team_get_collaboration_matrix` tool in `Team-Collaboration.md` and `Tools.md`.
- **Resources**: Documented the two new background computed snapshot resources `memory://insights/digest` and `memory://insights/team-collaboration` in `Resources.md`.
- **Configuration**: Documented the new `--digest-interval` HTTP/Docker flag in `Configuration.md` and `HTTP-Transport.md`.
- **Search**: Added "Importance-Sorted Search" section to `Search.md` documenting the `sort_by` parameter, scoring formula, response format, and usage examples across `search_entries`, `search_by_date_range`, and `get_recent_entries`.
- **Search**: Added `Sort by` row to the Search Comparison table showing all three methods support importance sorting.
- **Tools**: Added `sort_by` parameter documentation to `search_entries`, `search_by_date_range`, and `get_recent_entries` in `Tools.md`.
- **Team-Collaboration**: Added `sort_by` parameter to `team_get_recent`, `team_search`, and `team_search_by_date_range` parameter tables.
- **Skills**: Documented `docker`, `github-actions`, `python`, and `tailwind-css` native agent skills.
- **Code-Mode**: Documented the legacy `mj.export.*` API group for sequence backward compatibility.
- **Resources**: Added `Analytics metrics` to the `memory://briefing` payload definition.
- **Examples**: Added the v7.3.0 `Advanced Agent Workflows` section featuring Semantic Search, Team Analytics, and GitHub Commander workflows.

---

## 2026-04-09

### Added

- **Skills**: Documented the native foundational agent skills (`bun`, `github-commander`, `golang`, `mastering-typescript`, `mysql`, `playwright-standard`, `postgres`, `react-best-practices`, `rust`, `shadcn-ui`, `skill-builder`, `sqlite`, `vitest-standard`) that are bundled out-of-the-box in the server distribution.
- **Skills**: Documented the `neverinfamous-agent-skills` package for standalone NPM installation and synchronization via `npx`.

### Changed

- **Navigation**: Renamed `Agent Skills` to `Agent Skills & Workflows` in `_Sidebar.md` to indicate the page handles both native behavior guidelines and pipeline orchestrations.
- **Skills**: Restructured `Skills.md` to split capabilities into "Native Agent Skills" and "GitHub Commander Skills".

---

## 2026-04-08

### Added

- **Skills**: Documented the `Roadmap Kickoff` and `Update Dependencies` GitHub Commander workflows.

### Changed

- **Tool counts**: Updated all references from 65 → 67 tools and 16 GitHub tools → 18 GitHub tools across 5 pages (`Architecture`, `Code-Mode`, `Home`, `Tool-Filtering`, `Tools`) to reflect the new Kanban lifecycle operations (`add_kanban_item`, `delete_kanban_item`).
- **Tool-Filtering**: Updated `export` to `io` for the tool group name and updated filter examples to use `-io` instead of `-export`.
- **Navigation**: Renamed `Export.md` to `IO.md` and updated existing internal links tracking to point to `IO` across `Home.md`, `_Sidebar.md`, and `Semantic-Search.md` to perfectly match the `io` internal tool group structure.

---

## 2026-03-27

### Fixed

- **Home**, **Installation**, **Quick-Start**, **Resources**: Updated stale resource metric counts (`29` → `33`) and template counts (`9` → `13`) representing explicit `{repo}` parameter variants. Updated global prompt counts from `16` → `17`.
- **Architecture**: Synchronized diagram and reference string prompt counts (`16` → `17`).

### Added

- **Configuration**: Added `PROJECT_REGISTRY` environment variable to support dynamic, multi-project workspace routing. Replaces single-project `GITHUB_REPO_PATH` tracking.
- **Configuration**: Added "Dynamic Context Resolution & Auto-Detection" section detailing the multi-project routing behavior
- **Tools**: Documented that `get_github_context` now accepts `owner` and `repo` arguments, enabling dynamic physical directory mounting via `PROJECT_REGISTRY`
- **Resources**: Created dynamic version of the session briefing resource (`memory://briefing/{repo}`) allowing agents to explicitly fetch repo context.
- **Prompts**: Documented the new `team-session-summary` prompt in `Prompts.md`, updated prompt counts to 17 in `Home.md`, and added a "Session Handoffs" use case to `Team-Collaboration.md`.

---

## 2026-03-23

### Fixed

- **Code-Mode**: Corrected `mj.relationships.linkEntries` parameter names from `source_id`/`target_id` to `from_entry_id`/`to_entry_id` — aligns with actual implementation
- **Architecture**: Fixed `error-response-fields.ts` → `error-fields-mixin.ts` (stub re-export); fixed `mutation-tools.ts` description (backward-compat barrel) and added missing `issue-tools.ts`; corrected prompt counts (`workflow.ts` 10, `github.ts` 6)
- **Configuration**: Replaced stale `DEBUG` env var with correct `LOG_LEVEL` (`debug`|`info`|`warning`|`error`, default `info`) in section heading, example, env var list, and dev config template

---

## 2026-03-21 (5)

### Added

- **Architecture**: Updated `server-instructions.ts` description to reflect filter-aware composable segment architecture and `generateInstructions(enabledTools, prompts, entry, level, enabledGroups?)` signature; updated `.md` description to list 6 sections (`CORE`, `COPILOT`, `CODE_MODE`, `GITHUB`, `HELP_POINTERS`, `SERVER_ACCESS`); updated `tool-filter.ts` entry to mention `getEnabledGroups()` helper

### Changed

- **Architecture**: `generateInstructions()` now conditionally includes instruction sections based on enabled tool groups — Code Mode section only when `codemode` enabled; Copilot Review Patterns only when `github` enabled; GitHub Integration (standard+) only when `github` enabled; `semantic_search` Quick Access row only when `search` enabled. Reduces irrelevant instruction tokens for filtered configs.

---

## 2026-03-21 (4)

### Added

- **Resources**: Added `memory://help/gotchas` section documenting field notes, edge cases, and critical usage patterns; updated resource count 27 → 28 (19 → 20 static)
- **Architecture**: Updated `server-instructions.ts`/`.md` descriptions (behavioral guidance + `GOTCHAS_CONTENT`), `help.ts` description (2 → 3 help resources), resource count 27 → 28

### Fixed

- **Home**: Resource count 27 → 28 (19 → 20 static), added `gotchas` to feature list
- **Quick-Start**: Resource count 27 → 28 (19 → 20 static)
- **Installation**: Resource count 27 → 28 (19 → 20 static) in 3 locations; added `memory://help/gotchas` to static resource enumeration

---

## 2026-03-21 (3)

### Fixed

- **Home**: Fixed resource categorization count 20 → 19 static, 7 → 8 template (`memory://help/{group}` is a template resource)
- **Quick-Start**: Fixed resource categorization count 20 → 19 static, 7 → 8 template
- **Installation**: Fixed resource categorization count 20 → 19 static, 7 → 8 template; expanded incomplete resource enumerations from 15 → 19 static (added `rules`, `workflows`, `skills`, `help`) and 7 → 8 template (added `help/{group}`)

---

## 2026-03-21 (2)

### Added

- **Resources**: Added new "Help Resources" section documenting `memory://help` and `memory://help/{group}`; updated resource count from 25 → 27 (18 static → 20 static)
- **Architecture**: Added `help.ts` and `resource-annotations.ts` to directory tree; updated resource count 22 → 27

### Fixed

- **Quick-Start**: Updated stale resource count from 22 → 27 (15 → 20 static)
- **Installation**: Updated stale resource count from 22 → 27 (15 → 20 static) in 2 locations
- **Home**: Updated Resources Guide link count from 25 → 27 (18 → 20 static), added "help" to feature list

---

## 2026-03-21

### Added

- **Resources**: Added new "Agent Awareness Resources" section documenting `memory://rules`, `memory://workflows`, and `memory://skills`; updated resource count from 22 → 25 (15 static → 18 static)
- **Configuration**: Added `--workflow-summary` CLI flag row to options table; added `MEMORY_JOURNAL_WORKFLOW_SUMMARY` to environment variables list
- **Home**: Updated Resources Guide link count from 22 → 25 (18 static + 7 template)

---

## 2026-03-20 (3)

### Fixed

- **Architecture**: Corrected prompt handler split — `workflow.ts` 10 → 13 prompts, `github.ts` 6 → 2 prompts, `index.ts` noted as containing `confirm-briefing` (1 prompt)
- **Team-Collaboration**: Fixed sub-category count from 9 → 8
- **Tool-Filtering**: Renamed misleading "Read-Only Mode" section to "No Admin Mode" (the `-admin` filter still allows creates); added tip pointing to actual `readonly` preset

---

## 2026-03-20 (2)

### Changed

- **Tool counts**: Updated all references from 56 → 61 tools across 9 pages (`Home`, `Quick-Start`, `Performance`, `Installation`, `Architecture`, `Code-Mode`, `Tool-Filtering`, `Team-Collaboration`, `Tools`)
- **Team-Collaboration**: Expanded from 15 → 20 tools — added Vector Search (4) and Analytics (1 → 2) subsections with full parameter tables, examples, and response JSON
- **Tools**: Added 5 new team tool docs (team_semantic_search, team_get_vector_index_stats, team_rebuild_vector_index, team_add_to_vector_index, team_get_cross_project_insights) and 5 Quick Reference rows
- **Tool-Filtering**: Updated team group row (15 → 20 tools), recalculated filter math (e.g., `-admin` = 56, `-github` = 45, `full` preset = 61)
- **Code-Mode**: Expanded `mj.team` API row to 20 methods, added 5 new aliases (semanticSearch, vectorStats, rebuildIndex, addToIndex, insights)
- **Architecture**: Updated directory tree — team tools 15 → 20, analytics 1 → 2, added `vector-tools.ts`

---

## 2026-03-20

### Changed

- **Tool counts**: Updated all references from 44 → 56 tools across 9 pages (`Home`, `Quick-Start`, `Performance`, `Installation`, `Architecture`, `Code-Mode`, `Tool-Filtering`, `Team-Collaboration`, `Tools`)
- **Team-Collaboration**: Expanded from 3 → 15 tools with full documentation (parameter tables, examples, response JSON) organized into 7 sub-categories (Core, Search, Admin, Analytics, Relationships, Export, Backup)
- **Tools**: Expanded team section from 3 → 15 brief docs, added 12 rows to Quick Reference table, dropped "(Unreleased)" label
- **Tool-Filtering**: Updated team group row (3 → 15 tools), recalculated filter math for all configurations (e.g., `-admin` = 51 tools, `full` preset = 56)
- **Code-Mode**: Expanded `mj.team` API row to 15 methods, added 12 new method aliases
- **Architecture**: Updated directory tree from `team.ts` to `team/` directory with 8 sub-modules
