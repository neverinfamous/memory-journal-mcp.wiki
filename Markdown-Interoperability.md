# Markdown Interoperability

> [!TIP]
> **Value Proposition:** Bidirectional sync is JSON frontmatter via `export_markdown` / `import_markdown`. One-way YAML ingestion is `import_external` / `team_import_external` for Notion, Obsidian, and Logseq. Hugo and Jekyll are not supported formats.

Memory Journal is built to be an open ecosystem and to avoid data lock-in. 

While legacy options let you export the database to a single JSON export, the **Markdown Interoperability** tools exchange individual Markdown files.

This means your journal entries can natively live inside your Obsidian Vault, Logseq folder, or Git-backed CMS—and be imported back into the MCP server when you move between environments.

---

## The Concept: Files as the Source of Truth

The system uses **strict JSON frontmatter** enclosed in `---` fences layered on top of markdown body text to map exact SQL shapes. This standard relies on the same universally recognized attributes mapped to the JSON API, eliminating friction.

### ⬇️ Exporting a Vault (`export_markdown`)

When you run `export_markdown`, the MCP server grabs matching entries out of SQLite and converts each to a standard `.md` flat file in the target directory. 

You execute the command by defining an `output_dir` (e.g., `../my-vault` or `C:\Users\<you>\obsidian`), and the application handles the rest:

```json
{
  "output_dir": "C:\\Users\\<you>\\Documents\\obsidian\\MemoryJournal",
  "tags": ["architecture"],
  "limit": 500
}
```

**Results:**
The system renders a localized file named using the deterministic `{id}-{slug}.md` pattern derived from the entry ID and content slug. Example file generated: `813-session-summary-markdown-interoperability.md`.

Inside the file, everything is structurally preserved as strict JSON frontmatter enclosed in `---` fences (personal `export_markdown` omits `author`, which is emitted only by `team_export_markdown`, while `workspace_id` and `project_number` are emitted before `source` when present):

```markdown
---
{
  "mj_id": 813,
  "entry_type": "retrospective",
  "timestamp": "2026-04-08T13:19:43.775Z",
  "tags": [
    "session-summary",
    "testing",
    "markdown-interoperability"
  ],
  "significance": "milestone",
  "relationships": [
    {
      "type": "implements",
      "target_id": 810
    }
  ],
  "source": "memory-journal-mcp"
}
---

Session Summary: Markdown Interoperability Testing (Phase 3)

**1. Accomplished in this Session**
- Successfully finalized the rigorous Phase 3 Testing infrastructure...

**2. Commits**
- `feat: markdown export support`
- `test: Phase 3 coverage`
```

### ⬆️ Importing a Vault (`import_markdown`)

Conversely, you can batch-import up to 500 `.md` files per call into the SQLite and Vector databases directly from your OS. Point the tool at any mapped folder structure, and Memory Journal scans the target directory (non-recursively) for `.md` files containing `---`-fenced JSON frontmatter (any `.md` files without a `---` frontmatter block are imported directly as body content with default metadata, e.g., `entry_type: 'personal_reflection'`).

It runs dual-schema validation logic parsing strict Zod patterns (`FrontmatterSchema`, enforcing bounds including `tags` max `50` and `relationships` max `100`) over the JSON frontmatter (strictly separating input validation from strict internal domain type validation). 

```json
{
  "source_dir": "C:\\Users\\<you>\\Documents\\obsidian\\MemoryJournal",
  "dry_run": true
}
```

> [!WARNING]
> Always ensure you execute an import with `dry_run: true` on an untested vault first! The system will simulate the mapping algorithms but prevent writes, confirming exactly how many valid structural rows the system identified vs how many parse errors it hit.

#### Resolving Updates vs. Creates
When iterating over the directories, if the JSON frontmatter explicitly carries an `mj_id` integer matching an existing local entry in the target workspace, the system fires an **Update** (`updateEntry`, updating `content`, `entryType`, `tags`, `workspaceId`, `significance` (mapped to `significanceType`), `project_number`, `anchors`, and additive `relationships`) instead of an **Insert** (`createEntry`, which likewise applies `significance` (mapped to `significanceType`), `project_number`, and `anchors` from frontmatter). This ensures no data is duplicated across roundtrip exports and imports. If the `mj_id` is not found in the target workspace, the importer gracefully falls back to creating a new entry. In team mode (`team_import_markdown`), updates also verify author ownership before overwriting an existing entry.

---

## 🛡️ Security Boundaries & Pathing

All file access is strictly guarded and **fail-closed**: `--allowed-io-roots` (or the `ALLOWED_IO_ROOTS` environment variable) is strictly required for all Markdown export and import tools.
If an agent hallucinates or maliciously attempts a path traversal attack to peek into or execute operations on forbidden system components (e.g., `../../../../etc/passwd` or `\\Windows\\System32`), `assertSafeDirectoryPath` throws a `PathTraversalError`, which is caught and returned via `formatHandlerError()` as a structured `{ success: false, error, code: "PATH_TRAVERSAL", category: "validation", suggestion, recoverable: false }` payload. Safe paths are strictly defined via the `--allowed-io-roots` CLI flag or `ALLOWED_IO_ROOTS` environment variable.

- **Export Security Guards (`export_markdown` / `team_export_markdown`)**: Requires `--allowed-io-roots` / `ALLOWED_IO_ROOTS` (fail-closed when unconfigured) and unconditionally refuses `os.tmpdir()` (OS temporary directories) even if configured inside `ALLOWED_IO_ROOTS`, writes files with restrictive `0o600` permissions in **50-file chunks**, verifies `realpathSync.native` and `assertSafeDirectoryPath` before and after each 50-file chunk, and opens each file with `lstat`, `O_CREAT | O_WRONLY | O_TRUNC | O_NOFOLLOW` (`0o600`), and `handle.stat().isFile()`.
- **Import Security Guards (`import_markdown`, `import_external`, `team_import_markdown`, `team_import_external`)**: Requires `--allowed-io-roots` / `ALLOWED_IO_ROOTS` (fail-closed when unconfigured), enforces per-file `assertSafeFilePath` realpath verification, `O_RDONLY | O_NOFOLLOW` descriptor-level symlink rejection, and a **5MB** per-file size limit.

---

## 📋 Tool Parameter Reference

> [!NOTE]
> The team counterparts (`team_export_markdown`, `team_import_markdown`, and `team_import_external`) accept the same parameters below (`team_export_markdown` omits `entry_types`), with `project_number` marked `✅*` for team workspace scoping: it is auto-resolved via `resolveTeamProjectNumber` from `workspace_id`, `output_dir`/`source_dir`, or `DEFAULT_PROJECT_NUMBER`, failing closed with `VALIDATION_ERROR` only when unresolved.

### `export_markdown` (and `team_export_markdown`)

| Parameter | Type | Required | Description |
| :--- | :--- | :---: | :--- |
| `output_dir` | string | ✅ | Target directory for `.md` files (requires `--allowed-io-roots` / `ALLOWED_IO_ROOTS`; `os.tmpdir()` is unconditionally refused) |
| `start_date` | string | ❌ | Start date filter (`YYYY-MM-DD`) |
| `end_date` | string | ❌ | End date filter (`YYYY-MM-DD`) |
| `entry_types` | string[] | ❌ | Filter by entry types (`export_markdown` only) |
| `tags` | string[] | ❌ | Filter by tags |
| `limit` | number | ❌ | Max entries to export (default: `100`, max: `500`) |
| `workspace_id` | string | ❌ | Workspace isolation identifier |
| `project_number` | number | ❌ (`✅*` in team) | Resolves workspace and scopes exported entries by GitHub Project number (on `team_export_markdown`, auto-resolved via `resolveTeamProjectNumber` from `workspace_id`, `output_dir`, or `DEFAULT_PROJECT_NUMBER`, failing closed with `VALIDATION_ERROR` only when unresolved) |

### `import_markdown` (and `team_import_markdown`)

| Parameter | Type | Required | Description |
| :--- | :--- | :---: | :--- |
| `source_dir` | string | ✅ | Directory containing `.md` files to import (requires `--allowed-io-roots` / `ALLOWED_IO_ROOTS`) |
| `dry_run` | boolean | ❌ | Parse and validate without writing to database (default: `false`) |
| `limit` | number | ❌ | Max files to process (default: `100`, max: `500`) |
| `workspace_id` | string | ❌ | Workspace isolation identifier |
| `project_number` | number | ❌ (`✅*` in team) | Resolves workspace and scopes/stamps imported entries by GitHub Project number (on `team_import_markdown`, auto-resolved via `resolveTeamProjectNumber` from `workspace_id`, `source_dir`, or `DEFAULT_PROJECT_NUMBER`, failing closed with `VALIDATION_ERROR` only when unresolved; on personal imports locks workspace ownership and stamps `project_number` on imported entries) |

### `import_external` (and `team_import_external`)

| Parameter | Type | Required | Description |
| :--- | :--- | :---: | :--- |
| `source_dir` | string | ✅ | Directory containing external files to import (requires `--allowed-io-roots` / `ALLOWED_IO_ROOTS`) |
| `source_format` | string | ✅ | Source format: `'notion'`, `'obsidian'`, or `'logseq'` |
| `dry_run` | boolean | ❌ | Parse and validate without writing to database (default: `false`) |
| `limit` | number | ❌ | Max files to process (default: `100`, max: `500`) |
| `default_entry_type` | string | ❌ | Fallback entry type if heuristics cannot determine one |
| `workspace_id` | string | ❌ | Workspace isolation identifier |
| `project_number` | number | ❌ (`✅*` in team) | Resolves workspace and scopes/stamps imported entries by GitHub Project number (on `team_import_external`, auto-resolved via `resolveTeamProjectNumber` from `workspace_id`, `source_dir`, or `DEFAULT_PROJECT_NUMBER`, failing closed with `VALIDATION_ERROR` only when unresolved; on personal imports locks workspace ownership and stamps `project_number` on imported entries) |

### Return Payloads

- **Export (`export_markdown` / `team_export_markdown`)**:
  ```typescript
  {
    success: boolean;
    exported_count: number;
    output_dir: string;
    files: string[];
    skipped?: number;
  }
  ```
- **Import (`import_markdown`, `import_external`)**:
  ```typescript
  {
    success: boolean;
    created: number;
    updated: number;
    skipped: number;
    relationshipsLinked: number;
    vectorsIndexed: number;
    errors: { file: string; error: string }[];
    dry_run: boolean;
  }
  ```
- **Team Markdown & External Import (`team_import_markdown`, `team_import_external`)**:
  ```typescript
  {
    success: boolean;
    created: number;
    updated: number;
    skipped: number;
    relationshipsLinked: number;
    vectorsIndexed: number;
    errors: { file: string; error: string }[];
    dry_run: boolean;
  }
  ```

> [!NOTE]
> `TeamImportMarkdownOutputSchema` and `TeamImportExternalOutputSchema` declare the same `{ success, created, updated, skipped, relationshipsLinked, vectorsIndexed, errors, dry_run }` shape as personal imports. Whenever one or more files fail with parse or validation errors (`!result.success && result.errors.length > 0`), all four directory import handlers (`import_markdown`, `import_external`, `team_import_markdown`, and `team_import_external`) throw an `AggregateMcpError` (`code: "AGGREGATE_ERROR"`) formatted via `formatHandlerError()`, returning `{ success: false, error, code: "AGGREGATE_ERROR", category: "internal", recoverable: false, aggregated_errors: [{ file, message }] }`.

## 🤝 Code Mode Namespace (`mj.io`)

Like all systems in the Memory Journal environment, these tools have full implementations within Code Mode (`mj_execute_code`), and the team counterparts (`team_export_markdown`, `team_import_markdown`, `team_import_external`) are full team-scoped implementations of the underlying Markdown export and import engines. Both standard JSON mapping and File Markdown execution are housed under a localized `mj.io` namespace logic object.

```javascript
// Export directly inside the sandbox mapping
const report = await mj.io.exportMarkdown({
    output_dir: 'cm_test_export',
    limit: 5
})

// Return simulation checks from the same process
const integrationTest = await mj.io.importMarkdown({
    source_dir: 'cm_test_export',
    dry_run: true
})
```

## 👯 Team Collaboration Integration

This workflow is also available through the team Markdown tools. 

You can map an environment with `team_export_markdown` and `team_import_markdown`. The JSON frontmatter cleanly manages resolution parsing on the `author` attribution metric inherently across the multi-client network, while `import_external` and `team_import_external` parse external Obsidian, Notion, and Logseq YAML frontmatter.

| Scope    | Tool                   | Description                                                                   |
| -------- | ---------------------- | ----------------------------------------------------------------------------- |
| Standard | `export_markdown`      | Dumps SQLite entries to `.md` files with `---`-fenced JSON frontmatter        |
| Standard | `import_markdown`      | Imports and upserts flat `.md` files with JSON frontmatter to DB              |
| Standard | `import_external`      | Imports external Obsidian/Notion/Logseq `.md` files with YAML frontmatter     |
| Team     | `team_export_markdown` | Dumps the shared Team DB entries to `.md` files with JSON frontmatter         |
| Team     | `team_import_markdown` | Upserts `.md` collections resolving `author` configuration                    |
| Team     | `team_import_external` | Imports external Obsidian/Notion/Logseq `.md` files into the shared Team DB   |
