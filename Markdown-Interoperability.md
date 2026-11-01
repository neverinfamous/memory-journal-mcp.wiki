# Markdown Interoperability

> [!TIP]
> **Value Proposition:** Memory Journal prevents data lock-in by natively syncing your project memory with standard Markdown files. Seamlessly integrate with Obsidian, Logseq, or Git-backed CMS workflows with perfect lossless round-tripping.

Memory Journal is built to be an open ecosystem, designed to permanently eliminate data lock-in. 

While legacy options let you export the entire database to a single monolithic JSON export, our **Markdown Interoperability** tools allow you to perfectly sync, route, and natively interoperate your memory database against **individual Markdown files**.

This means your journal entries can natively live inside your Obsidian Vault, Logseq folder, or Git-backed CMS—and be losslessly imported right back into the MCP server when you move between environments.

---

## The Concept: Files as the Source of Truth

The system uses **strict JSON frontmatter** enclosed in `---` fences layered on top of markdown body text to map exact SQL shapes. This standard relies on the same universally recognized attributes mapped to the JSON API, eliminating friction.

### ⬇️ Exporting a Vault (`export_markdown`)

When you run `export_markdown`, the MCP server grabs matching entries out of SQLite and converts each to a standard `.md` flat file in the target directory. 

You execute the command by defining an `output_dir` (e.g., `../my-vault` or `C:\Users\chris\obsidian`), and the application handles the rest:

```json
{
  "output_dir": "C:\\Users\\chris\\Documents\\obsidian\\MemoryJournal",
  "tags": ["architecture"],
  "limit": 500
}
```

**Results:**
The system renders a localized file named using the deterministic `{id}-{slug}.md` pattern derived from the entry ID and content slug. Example file generated: `813-session-summary-markdown-interoperability.md`.

Inside the file, everything is structurally preserved as strict JSON frontmatter enclosed in `---` fences:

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
  "author": "Alice",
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

Conversely, you can pull massive troves of `.md` files _into_ the Memory Journal directly from your OS. Point the tool at any mapped folder structure, and Memory Journal sweeps the directories for `.md` files containing `---`-fenced JSON frontmatter.

It runs dual-schema validation logic parsing strict Zod patterns over the JSON frontmatter (strictly separating input validation from strict internal domain type validation). 

```json
{
  "source_dir": "C:\\Users\\chris\\Documents\\obsidian\\MemoryJournal",
  "dry_run": true
}
```

> **Dry Run Warning:** Always ensure you execute an import with `dry_run: true` on an untested vault first! The system will simulate the mapping algorithms but prevent writes, confirming exactly how many valid structural rows the system identified vs how many parse errors it hit.

#### Resolving Updates vs. Creates
When iterating over the directories, if the JSON frontmatter explicitly carries an `mj_id` integer matching an existing local entry, the system fires an **Update** instead of an **Insert**. This ensures no data is duplicated across roundtrip exports and imports.

---

## 🛡️ Security Boundaries & Pathing

All file access is strictly guarded.
If an agent hallucinates or maliciously attempts a path traversal attack to peek into or execute operations on forbidden system components (e.g., `../../../../etc/passwd` or `\\Windows\\System32`), `assertSafeDirectoryPath` throws a `PathTraversalError`, which is caught and returned via `formatHandlerError()` as a structured `{ success: false, error, code: "PATH_TRAVERSAL", category: "validation", suggestion, recoverable: false }` payload. Safe paths are strictly defined via the `--allowed-io-roots` CLI flag or `ALLOWED_IO_ROOTS` environment variable (refusing OS temp directories when unconfigured). In addition, file imports enforce `O_NOFOLLOW` symlink rejection, a **5MB per-file size limit**, and chunked TOCTOU realpath verification every 25 files.

## 🤝 Code Mode Namespace (`mj.io`)

Like all systems in the Memory Journal environment, these tools have full, zero-latency implementations within Code Mode (`mj_execute_code`). Both standard JSON mapping and File Markdown execution are housed under a localized `mj.io` namespace logic object.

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

This exact workflow scales structurally into the *Team Collaborative* capabilities mapping, guaranteeing equivalent feature parity. 

You can map an environment with `team_export_markdown` and `team_import_markdown`. The JSON frontmatter cleanly manages resolution parsing on the `author` attribution metric inherently across the multi-client network, while `import_external` and `team_import_external` parse external Obsidian, Notion, and Logseq YAML frontmatter.

| Scope    | Tool                   | Description                                                                   |
| -------- | ---------------------- | ----------------------------------------------------------------------------- |
| Standard | `export_markdown`      | Dumps SQLite entries to `.md` files with `---`-fenced JSON frontmatter        |
| Standard | `import_markdown`      | Imports and upserts flat `.md` files with JSON frontmatter to DB              |
| Standard | `import_external`      | Imports external Obsidian/Notion/Logseq `.md` files with YAML frontmatter     |
| Team     | `team_export_markdown` | Dumps the shared Team DB entries to `.md` files with JSON frontmatter         |
| Team     | `team_import_markdown` | Upserts `.md` collections resolving `author` configuration                    |
| Team     | `team_import_external` | Imports external Obsidian/Notion/Logseq `.md` files into the shared Team DB   |
