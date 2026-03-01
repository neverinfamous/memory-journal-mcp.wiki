# Data Export

Export project context and development history in JSON or Markdown formats for archival, analysis, or team sharing.

---

## Overview

The `export_entries` tool lets you export project context for:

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

### Export All Entries (JSON)

```javascript
export_entries({
  format: "json",
});
```

**Output:**

```json
[
  {
    "id": 42,
    "entry_type": "technical_achievement",
    "content": "Implemented lazy loading for ML dependencies...",
    "timestamp": "2025-10-04 16:45:30",
    "is_personal": false,
    "tags": ["performance", "optimization", "ml"],
    "significance_type": "technical_breakthrough",
    "auto_context": {
      "repo_name": "memory-journal-mcp",
      "branch": "main",
      ...
    }
  },
  ...
]
```

---

### Export All Entries (Markdown)

```javascript
export_entries({
  format: "markdown",
});
```

**Output:**

```markdown
# Memory Journal Export

Export Date: 2025-10-04
Total Entries: 54

---

## Entry #42 - 2025-10-04 16:45:30

**Type:** technical_achievement  
**Personal:** False  
**Tags:** performance, optimization, ml  
**Significance:** technical_breakthrough

Implemented lazy loading for ML dependencies - startup time improved from 14s to 2-3s!

**Context:**

- Repository: memory-journal-mcp
- Branch: main
- Commit: 5ee4651 - Add relationship visualization

---

## Entry #41 - 2025-10-04 14:20:15

...
```

---

## Filtered Exports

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
[
  {
    "id": integer,
    "entry_type": string,
    "content": string,
    "timestamp": string (ISO 8601),
    "is_personal": boolean,
    "tags": [string],
    "significance_type": string | null,
    "auto_context": object | null
  }
]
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

```markdown
# Memory Journal Export

Export Date: YYYY-MM-DD
Total Entries: N

---

## Entry #ID - TIMESTAMP

**Type:** entry_type
**Personal:** True/False
**Tags:** tag1, tag2, tag3
**Significance:** significance_type

CONTENT

**Context:**

- Repository: repo_name
- Branch: branch_name
- Commit: hash - message

---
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
  is_personal: false,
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

**Save as `journal-backup-2025-10-04.json`**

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

**Script (future enhancement):**

```javascript
// Planned feature
export_entries({
  format: "markdown",
  output_file: "./exports/journal-2025-10.md",
});
```

---

## JSON Schema

Complete JSON export schema:

```typescript
interface JournalEntry {
  id: number;
  entry_type: string;
  content: string;
  timestamp: string; // ISO 8601
  is_personal: boolean;
  tags: string[];
  significance_type: string | null;
  auto_context: {
    repo_name?: string;
    repo_path?: string;
    branch?: string;
    last_commit?: {
      hash: string;
      message: string;
    };
    github_issues?: {
      count: number;
      recent_issues: Array<{
        number: number;
        title: string;
        state: string;
      }>;
    };
    cwd?: string;
    timestamp?: string;
  } | null;
}

type ExportData = JournalEntry[];
```

---

## Import (Future)

Planned import functionality:

```javascript
// Future feature
import_entries({
  source: "./exports/backup.json",
  merge_strategy: "skip_duplicates",
});
```

**Merge strategies:**

- `skip_duplicates` - Skip existing IDs
- `update_existing` - Update if ID exists
- `create_new` - Always create new entries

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
  is_personal: true,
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
  is_personal: false,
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
| 10,000  | JSON     | <2s    |
| 10,000  | Markdown | <5s    |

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
// Remove filters to see all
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
const typeCounts = data.reduce((acc, entry) => {
  acc[entry.entry_type] = (acc[entry.entry_type] || 0) + 1;
  return acc;
}, {});
console.log(typeCounts);
```

---

## Future Enhancements

Planned features:

1. **Direct file output**

   ```javascript
   export_entries({ output_file: "./export.md" });
   ```

2. **Import functionality**

   ```javascript
   import_entries({ source: "./backup.json" });
   ```

3. **Custom templates**

   ```javascript
   export_entries({ template: "sprint-retro" });
   ```

4. **Multiple formats**
   - HTML
   - PDF
   - CSV

5. **Scheduled exports**
   - Automatic weekly backups
   - Email reports

---

**Next:** Check [Examples](Examples) or [Tools Reference](Tools).
