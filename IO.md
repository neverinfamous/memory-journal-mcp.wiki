# Data Export

> [!TIP]
> **Value Proposition:** Memory Journal supports data portability and structured archival, so you can export a window of entries or take a database file snapshot without vendor lock-in.

Export project context and development history in JSON or Markdown formats for archival, analysis, or team sharing.

---

## Overview

The `export_entries` (and `team_export_entries`) tool lets you export project context (`export_entries` accepts `format`, `start_date`, `end_date`, `entry_types` array, `tags`, `limit`, `workspace_id`, and `project_number`, while `team_export_entries` accepts `format`, `start_date`, `end_date`, singular `entry_type`, `tags`, `limit`, `workspace_id`, and required `project_number`) for:

- Backups
- Reports
- Sharing
- Documentation
- Migration

**Formats:**

- JSON (structured data)
- Markdown (human-readable)

---

## Basic Usage

### Export Recent Entries (JSON)

```javascript
export_entries({
  format: "json",
});
```

**Output:**

```json
{
  "format": "json",
  "entries": [
    {
      "id": 42,
      "entryType": "technical_achievement",
      "content": "Implemented lazy loading for ML dependencies...",
      "timestamp": "2025-10-04T16:45:30.000Z",
      "isPersonal": false,
      "tags": ["performance", "optimization", "ml"],
      "significanceType": "breakthrough",
      "workspaceId": "default",
      "sessionId": "session-123",
      "autoContext": "{\"commits\":[\"5ee4651\"]}"
    }
  ],
  "count": 1,
  "truncated": false
}
```

---

### Export Recent Entries (Markdown)

```javascript
export_entries({
  format: "markdown",
});
```

**Output:**

```json
{
  "format": "markdown",
  "content": "## 2025-10-04T16:45:30.000Z\n\n**Type:** technical_achievement\n\nImplemented lazy loading for ML dependencies - startup time improved from 14s to 2-3s!\n\n---",
  "count": 1,
  "truncated": false
}
```

---

## Filtered Exports

> [!NOTE]
> Unfiltered `export_entries` and `team_export_entries` return the newest `limit` entries (default `100`, max `5000`), not the whole database. `truncated: false` only means the 5MB ceiling was not hit. For a full file snapshot, use `backup_journal`. To export a window, pass `start_date` and/or `end_date`—both personal and team exports fill any omitted bound with `1970-01-01` or `2999-12-31`. `export_entries` additionally accepts `workspace_id` and `project_number` (actively resolving workspace and filtering SQL queries by `project_number`). Export payloads are capped at **5MB** (`truncated: true` is returned when the 5MB payload byte ceiling—estimated as UTF-8 content byte length + 500 bytes per entry—is exceeded). For all directory-based Markdown/external imports (`import_markdown`, `import_external`, `team_import_markdown`, `team_import_external`), whenever `!result.success && result.errors.length > 0`, the handler throws `AggregateMcpError` (formatted via `formatHandlerError`).
>
> **Supported Preprocessor & Interceptor Aliases:**
>
> - `type` -> `format` on `export_entries` (schema preprocessor `preprocessExportEntries`, plus Code Mode `convertKeysToSnakeCase` for `export_entries` / `team_export_entries`), and Code Mode `format_type` (or camelCase `formatType`) -> `format`
> - Directory aliases: schema preprocessors (`export_markdown`, `import_markdown`, `import_external`) map `path` / `filepath` / `target_dir` / `dir` -> `output_dir` or `source_dir`; `applyIoInterceptions` (across both personal and team IO tools) maps `path` / `file` / `filepath` / `dir` / `folder` / `target` / `target_dir` (`targetDir`) / `source` -> `output_dir` (on `export_markdown` / `team_export_markdown`) or `source_dir` (on `import_markdown` / `team_import_markdown` / `import_external` / `team_import_external`, excluding `source` on `import_external` / `team_import_external`); and `filename` -> `source_dir` (never `output_dir`) on `import_external` / `team_import_external` (`applyGenericInterceptions`) and in Code Mode `convertKeysToSnakeCase` on `import_markdown` / `team_import_markdown` / `import_external` / `team_import_external` when `project_number`, `tags`, or `dry_run` is present
> - `source` (plus `applyIoInterceptions` `format`) -> `source_format` on `import_external` and `team_import_external`
> - `keep` -> `limit` via the global IO argument interceptor (`applyIoInterceptions`)

### By Date Range

```javascript
export_entries({
  format: "markdown",
  start_date: "2025-10-01",
  end_date: "2025-10-31",
});
```

**Use cases:**

- Monthly reports
- Sprint summaries
- Quarterly reviews

---

### By Tags

```javascript
export_entries({
  format: "json",
  tags: ["performance", "optimization"],
});
```

**Use cases:**

- Topic-specific exports
- Project documentation
- Feature tracking

---

### By Entry Type

```javascript
export_entries({
  format: "markdown",
  entry_types: ["technical_achievement", "project_decision"],
});
```

**Use cases:**

- Achievement reports
- Performance reviews
- Portfolio building

---

### Combined Filters

```javascript
export_entries({
  format: "markdown",
  start_date: "2025-10-01",
  end_date: "2025-10-31",
  tags: ["sprint-15"],
  entry_types: ["technical_achievement", "project_decision"],
});
```

**Use cases:**

- Sprint retrospectives
- Filtered reports
- Specific project documentation

---

## Export Formats

### JSON Format

**Structure:**

```json
{
  "format": "json",
  "entries": [
    {
      "id": integer,
      "entryType": string,
      "content": string,
      "timestamp": string (ISO 8601),
      "isPersonal": boolean,
      "tags": [string],
      "significanceType": string | null,
      "workspaceId": string (optional),
      "sessionId": string | null,
      "autoContext": string | null
    }
  ],
  "count": integer,
  "truncated": boolean
}
```

**Benefits:**

- Machine-readable
- Structured data
- Easy to parse
- Import to other tools

**Use cases:**

- Data migration
- Programmatic analysis
- Integration with other tools
- Backup with full fidelity

---

### Markdown Format

**Structure:**

```json
{
  "format": "markdown",
  "content": "## 2025-10-04T16:45:30.000Z\n\n**Type:** technical_achievement\n\nImplemented lazy loading...\n\n---",
  "count": integer,
  "truncated": boolean
}
```

**Benefits:**

- Human-readable
- Beautiful formatting
- Easy to share
- Works in documentation

**Use cases:**

- Reports
- Documentation
- Sharing with team
- Blog posts
- Portfolio

---

## Use Cases

### Monthly Report

```javascript
export_entries({
  format: "markdown",
  start_date: "2025-10-01",
  end_date: "2025-10-31",
});
```

**Save to file and share with team.**

---

### Sprint Retrospective

```javascript
export_entries({
  format: "markdown",
  start_date: "2025-10-01",
  end_date: "2025-10-14",
  tags: ["sprint-15"],
});
```

**Include in retrospective document.**

---

### Achievement Portfolio

```javascript
export_entries({
  format: "markdown",
  entry_types: ["technical_achievement", "project_decision"],
  tags: ["significant"],
});
```

**Use for performance reviews or portfolio.**

---

### Data Backup

```javascript
export_entries({
  format: "json",
});
```

**Save as `journal-backup-2025-10-04.json`** *(Note: For SQLite database file snapshots in `backups/`, use `backup_journal` / `restore_backup`. The MCP `restore_backup` tool automatically creates a persistent `pre_restore_<timestamp>.db` snapshot in `backups/` inside the maintenance lock before restoring—aborting if that backup fails—whereas CLI `admin restore` restores directly without creating a `pre_restore_*` snapshot.)*

---

### Migration to Another Tool

```javascript
export_entries({
  format: "json",
});
```

**Parse JSON and import to target system.**

---

## Saving Exports

### Copy to Clipboard

1. Run export tool
2. Select all text
3. Copy (Ctrl+C / Cmd+C)
4. Paste into file

### Save to File

**Manually:**

1. Run export tool
2. Copy output
3. Create file (e.g., `export.md`)
4. Paste and save

**Direct file output (using `export_markdown`):**

```javascript
// Write entries directly to disk as .md files with JSON frontmatter
export_markdown({
  output_dir: "/path/to/vault/journal-2025-10",
  start_date: "2025-10-01",
});
```

```javascript
// Note: export_entries returns an in-memory JSON or Markdown payload; use export_markdown to write files directly to disk.
export_entries({
  format: "markdown",
});
```

> [!TIP]
> `export_entries` (and `team_export_entries`) returns an in-memory JSON or Markdown payload; use `export_markdown` (or `team_export_markdown`) to write `.md` files directly to disk.
>
> **Team In-Memory Export (`team_export_entries`):** Accepts `format` (`'json' | 'markdown'`, default `'json'`), `start_date` and/or `end_date` (either bound activates date range filtering, filling any omitted bound with `1970-01-01` or `2999-12-31`), singular `entry_type`, `tags`, `limit` (default: `100`, schema max: `5000`; over-fetches `Math.min(Math.max(limit * 5, 500), 5000)` rows internally when filtering by `entry_type` or `tags`), `workspace_id`, and `project_number` (required for cross-tenant isolation; fails closed with `VALIDATION_ERROR` if unresolved), returning `{ success, format, data, count, truncated }`.

---

## JSON Schema

Complete JSON export schema (enforced by Zod `EntryOutputSchema` validation):

```typescript
interface JournalEntryOutput {
  id: number;
  entryType: string;
  content: string;
  timestamp: string; // ISO 8601
  isPersonal: boolean;
  tags?: string[];
  significanceType?: string | null;
  autoContext?: string | null;
  author?: string | null;
  flagMetadata?: Record<string, unknown> | null;
  deletedAt?: string | null;
  isArchived?: boolean;
  projectNumber?: number | null;
  projectName?: string;
  projectOwner?: string | null;
  issueNumber?: number | null;
  issueUrl?: string | null;
  prNumber?: number | null;
  prUrl?: string | null;
  prStatus?: string | null;
  workflowRunId?: number | null;
  workflowName?: string | null;
  workflowStatus?: string | null;
  workspaceId?: string;
  source?: "personal" | "team";
  alsoInTeam?: number;
  originPersonalId?: number;
  importanceScore?: number;
  impactScore?: number;
  trustScore?: number;
  validationStatus?: "passed" | "none" | "failed";
  version?: number;
  sessionId?: string | null;
}

interface ExportJsonResponse {
  format: "json";
  entries: JournalEntryOutput[];
  count: number;
  truncated: boolean;
}
```

---

## Markdown File Export (`export_markdown`)

Export journal entries as individual `.md` files with strict JSON frontmatter enclosed in `---` fences — ideal for archival, documentation systems, and round-trip journal synchronization.

**Parameters:**

- `output_dir` (required, string): Directory path to write `.md` files into (requires `--allowed-io-roots` / `ALLOWED_IO_ROOTS`; `os.tmpdir()` is unconditionally refused). Files are written with `0o600` permissions in 50-file chunks: `fsPromises.realpath` and `assertSafeDirectoryPathAsync` are verified before and after each 50-file chunk, while each file write uses `lstat`, `O_CREAT | O_WRONLY | O_TRUNC | O_NOFOLLOW` (`0o600`), and `handle.stat().isFile()`.
- `start_date` (optional, string): Start date filter (YYYY-MM-DD)
- `end_date` (optional, string): End date filter (YYYY-MM-DD)
- `tags` (optional, array): Filter by tags
- `entry_types` (optional, array): Filter by entry types
- `limit` (optional, integer): Maximum entries to export (default: 100, max: 500)
- `workspace_id` (optional, string): Primary workspace isolation filter.
- `project_number` (optional, integer): Resolves workspace and filters exported entries by GitHub Project number.

**Example:**

```javascript
export_markdown({
  output_dir: "/path/to/vault/journal",
  start_date: "2026-01-01",
  tags: ["milestone"],
});
```

**Output per file** (`1-implemented-lazy-loading.md`):

```markdown
---
{
  "mj_id": 1,
  "entry_type": "technical_achievement",
  "tags": [
    "milestone",
    "performance"
  ],
  "timestamp": "2026-04-08T12:00:00Z",
  "workspace_id": "default",
  "source": "memory-journal-mcp"
}
---

Implemented lazy loading for ML dependencies...
```

> [!NOTE]
> Filenames are deterministic (`{id}-{slug}.md`) — re-exporting the same entries overwrites existing files without duplication. `workspace_id` is emitted explicitly (preserving `"default"` so round-trip imports stay isolated), and `project_number` is also emitted in frontmatter whenever present on the entry.

---

## Markdown File Import (`import_markdown`)

Import `.md` files with strict JSON frontmatter enclosed in `---` fences back into the journal — enabling full round-trip interoperability.

**Parameters:**

- `source_dir` (required, string): Directory containing `.md` files to import. **Note:** This directory must be permitted by the `--allowed-io-roots` CLI flag or `ALLOWED_IO_ROOTS` environment variable (enforces per-file realpath verification, `O_RDONLY | O_NOFOLLOW` descriptor-level symlink protection, and a **5MB** per-file size limit).
- `dry_run` (optional, boolean): Preview what would be imported without writing (default: `false`)
- `limit` (optional, integer): Maximum entries to process (default: 100, max: 500)
- `workspace_id` (optional, string): Primary workspace isolation filter.
- `project_number` (optional, integer): Locks workspace ownership via `resolveImportScope` and stamps `project_number` on imported entries.


**Example:**

```javascript
import_markdown({
  source_dir: "/path/to/vault/journal",
  dry_run: true, // Preview first
});
```

**Import rules:**

- Files without `mj_id` frontmatter are created as new entries
- Files with `mj_id` are matched to existing entries and automatically updated/upserted (unless `dry_run: true`)
- Files with empty body content are skipped (reported in `skipped` count), while malformed frontmatter or schema validation failures are recorded in the `errors` array (`{ file, error }`). Both personal (`import_markdown` / `import_external`) and team (`TeamImportMarkdownOutputSchema` / `TeamImportExternalOutputSchema`) import output schemas declare `{ success, created, updated, skipped, relationshipsLinked, vectorsIndexed, errors, dry_run }`.

---

## External Imports (`import_external`)

Import knowledge management exports (Notion, Obsidian, Logseq) into the journal. This tool normalizes wikilinks, YAML frontmatter, and block hierarchies automatically.

**Parameters:**

- `source_dir` (required, string): Directory containing files to import. **Note:** This directory must be permitted by the `--allowed-io-roots` CLI flag or `ALLOWED_IO_ROOTS` environment variable (enforces per-file realpath verification, `O_RDONLY | O_NOFOLLOW` descriptor-level symlink protection, and a **5MB** per-file size limit).
- `source_format` (required, string): Source format (`notion`, `obsidian`, or `logseq`).
- `dry_run` (optional, boolean): Preview what would be imported without writing (default: `false`).
- `limit` (optional, integer): Maximum files to process (default: 100, max: 500).
- `default_entry_type` (optional, string): Fallback entry type if heuristics cannot determine one.
- `workspace_id` (optional, string): Primary workspace isolation filter.
- `project_number` (optional, integer): Locks workspace ownership via `resolveImportScope` and stamps `project_number` on imported entries.

**Example:**

```javascript
import_external({
  source_dir: "/path/to/notion/export",
  source_format: "notion",
  dry_run: true, // Preview first
});
```

---

## Advanced Examples

### Project Documentation

```javascript
export_entries({
  format: "markdown",
  tags: ["memory-journal-mcp"],
  entry_types: [
    "project_decision",
    "technical_achievement",
    "feature_implementation",
  ],
});
```

**Use in `CHANGELOG.md` or project wiki.**

---

### Personal Growth Journal

```javascript
export_entries({
  format: "markdown",
  start_date: "2025-01-01",
  end_date: "2025-12-31",
});
```

**Annual reflection and growth tracking.**

---

### Feature Development History

```javascript
export_entries({
  format: "markdown",
  tags: ["visualization", "mermaid"],
  start_date: "2025-09-01",
});
```

**Document entire feature development timeline.**

---

## Best Practices

### Regular Backups

**Weekly backup:**

```javascript
export_entries({
  format: "json",
});
```

Save as: `journal-backup-YYYY-MM-DD.json`

---

### Monthly Reports

**End of month:**

```javascript
export_entries({
  format: "markdown",
  start_date: "2025-10-01",
  end_date: "2025-10-31",
});
```

Share with team or save for records.

---

### Quarterly Reviews

**Every 3 months:**

```javascript
export_entries({
  format: "markdown",
  start_date: "2025-07-01",
  end_date: "2025-09-30",
  entry_types: ["project_decision", "technical_achievement"],
});
```

Use for performance reviews.

---

## Performance

### Export Speed

| Entries | Format   | Time   |
| ------- | -------- | ------ |
| 100     | JSON     | <100ms |
| 100     | Markdown | <200ms |
| 1,000   | JSON     | <500ms |
| 1,000   | Markdown | <1s    |
| 5,000 (max) | JSON   | <1.5s  |
| 5,000 (max) | Markdown | <3s  |

---

### Large Exports

**For >1000 entries:**

- Use filters (date range, tags)
- Export in batches
- Use JSON (faster than Markdown)

---

## Troubleshooting

### Export Too Large

**Problem:** Output is overwhelming.

**Solution:**

```javascript
// Add filters
export_entries({
  format: "markdown",
  start_date: "2025-10-01", // Limit time range
  tags: ["specific-project"], // Limit scope
});
```

---

### Missing Entries

**Check:**

- Date range is correct
- Tags are spelled correctly
- Entries aren't soft-deleted

**Solution:**

```javascript
// Newest `limit` entries (default 100), not the whole database
export_entries({
  format: "json",
});
```

---

### Formatting Issues

**JSON:**

- Valid JSON output
- Can validate with `jq` or JSON validator

**Markdown:**

- Standard Markdown syntax
- Renders in GitHub, Obsidian, etc.

---

## Integration Examples

### GitHub Wiki

```javascript
export_entries({
  format: "markdown",
  tags: ["memory-journal-mcp"],
  start_date: "2025-10-01",
});
```

Copy to wiki page for project documentation.

---

### Blog Post

```javascript
export_entries({
  format: "markdown",
  entry_types: ["technical_achievement"],
  tags: ["optimization", "performance"],
});
```

Edit and publish as blog post.

---

### Notion / Obsidian

```javascript
export_entries({
  format: "markdown",
});
```

Import into note-taking tool.

---

### Data Analysis

```javascript
export_entries({
  format: "json",
});
```

Parse with JavaScript for analysis:

```javascript
import { readFileSync } from "fs";

const data = JSON.parse(readFileSync("export.json", "utf-8"));
const typeCounts = data.entries.reduce((acc, entry) => {
  acc[entry.entryType] = (acc[entry.entryType] || 0) + 1;
  return acc;
}, {});
console.log(typeCounts);
```

---

## Future Enhancements

Planned features:

1. **Custom templates**

   ```javascript
   export_entries({ template: "sprint-retro" });
   ```

2. **Additional export formats**
   - HTML
   - PDF
   - CSV

3. **Email & webhook report delivery**
   - Automated digest notifications

---

## Batch Operations

Memory Journal provides native batch tools to process multiple entries in a single tool call. This is highly efficient when importing data from custom JSON exports, bulk-updating tags, or cleaning up data.

### Available Batch Tools

- **Core DB**: `batch_create_entries`, `batch_update_entries`, `batch_delete_entries`
- **Team DB**: `team_batch_create_entries`, `team_batch_update_entries`, `team_batch_delete_entries`

### Example: Batch Creation

```javascript
batch_create_entries({
  entries: [
    { content: "First migrated entry", entry_type: "technical_achievement", tags: ["migrated"] },
    { content: "Second migrated entry", entry_type: "bug_fix", tags: ["migrated"] }
  ],
  workspace_id: "my-app",
  project_number: 1,
  auto_index: true
});
```

*Note: Batch operations are limited to 50 items per request to maintain performance. `batch_create_entries` accepts `workspace_id` and `project_number` both at the top level (propagated as defaults to all entries in the batch) and on individual entry objects, and persists the full `CreateEntrySchema` fields on each item: core entry fields (`content`, `entry_type`, `tags`, `is_personal`, `significance_type`, `share_with_team`, `auto_link`), GitHub/CI metadata (`project_number`, `project_owner`, `issue_number`, `issue_url`, `pr_number`, `pr_url`, `pr_status`, `workflow_run_id`, `workflow_name`, `workflow_status`), `auto_context`, `relationships`, `anchors`, quality telemetry (`impact_score`, `trust_score`, `validation_status`), `session_id`, `workspace_id`, and top-level `auto_index` (optional, boolean, default: `true`). Similarly, `batch_update_entries` (which also normalizes top-level `items` / `entries` -> `updates`, item-level `id` -> `entry_id`, and item-level `type` -> `entry_type`) accepts per-entry `entry_id`, `content`, `entry_type`, `tags`, `anchors`, `is_personal`, `significance_type`, `is_archived`, `auto_context`, `auto_index`, `impact_score`, `trust_score`, `validation_status`, `session_id`, `workspace_id`, `target_workspace_id`, `expected_version`, and GitHub/CI metadata (`project_number`, `project_owner`, `issue_number`, `issue_url`, `pr_number`, `pr_url`, `pr_status`, `workflow_run_id`, `workflow_name`, `workflow_status`), plus top-level `workspace_id`, `project_number`, and `auto_index` (optional, boolean, default: `true`).*

---

**Next:** Check [Examples](Examples) or [Tools Reference](Tools).
