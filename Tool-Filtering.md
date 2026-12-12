# Tool Filtering

> [!IMPORTANT]
> **Value Proposition:** Maximize context window efficiency and prevent client overload by selectively exposing only necessary tools, ensuring agents remain fast, focused, and reliable.

Some MCP clients have tool limits. Use the `MEMORY_JOURNAL_MCP_TOOL_FILTER` environment variable (or `--tool-filter` CLI flag / `"toolFilter"` in `memory-journal.config.{yaml,yml,json}`) to expose only the tools you need, reducing token overhead and staying under client limits.

---

## Overview

Memory Journal MCP organizes its comprehensive toolset into modular functional groups out of the box. Tool filtering enables only the groups and tools you list, so the client receives a smaller tool schema.

Tool filtering solves this by letting you **selectively enable/disable tools** at the server level.

> [!IMPORTANT]
> All shortcuts and tool groups include **Code Mode** (`mj_execute_code`) and `update_configuration` (`ALWAYS_ENABLED_TOOLS`) by default so agents can always execute code or dynamically adjust their tool filter at runtime. See **[Code Mode](Code-Mode)** for details.

---

## Configuration

Set the `MEMORY_JOURNAL_MCP_TOOL_FILTER` environment variable in your MCP client configuration.

### Naming Across Surfaces

To avoid any ambiguity across configuration surfaces, use the exact identifier corresponding to where you configure the filter:

| Surface | Identifier | Example |
| --- | --- | --- |
| **Environment Variable (Primary)** | `MEMORY_JOURNAL_MCP_TOOL_FILTER` | `MEMORY_JOURNAL_MCP_TOOL_FILTER="starter"` |
| **CLI Flag** | `--tool-filter` | `memory-journal-mcp --tool-filter starter` |
| **Config File** (`memory-journal.config.{yaml,yml,json}`, e.g., `./memory-journal.config.yaml` or `~/.memory-journal/config.json`) | `"toolFilter"` | `{ "toolFilter": "starter" }` |
| **Runtime Tool** (`update_configuration`) | `tool_filter` | `update_configuration({ tool_filter: "full" })` |

> [!NOTE]
> **Three Ways to Configure Active Tool Filtering at Startup:**
>
> 1. **Environment Variable:** `MEMORY_JOURNAL_MCP_TOOL_FILTER` (in `.env`, Docker `-e`, and MCP JSON `"env"` blocks)
> 2. **CLI Flag:** `--tool-filter <filter>` (passed in `"args"` or shell commands)
> 3. **Config File:** `"toolFilter"` property in `memory-journal.config.{yaml,yml,json}` (auto-discovered from `./memory-journal.config.{yaml,yml,json}`, `~/.gemini/config/memory-journal.config.{json,yaml}`, or `~/.memory-journal/config.json`, or passed via `--config`)
>
> *Scope Note on `TOOL_FILTER`:* `TOOL_FILTER` is **not** read by the filter parser or `initialization-config.ts` (`server-options-builder.ts`, `initialization-config.ts`, and `getToolFilterFromEnv()` only evaluate `--tool-filter`, `MEMORY_JOURNAL_MCP_TOOL_FILTER`, and `"toolFilter"` in `memory-journal.config.{yaml,yml,json}`). Always use `MEMORY_JOURNAL_MCP_TOOL_FILTER` when configuring environment variables.

### Cursor / Windsurf / Antigravity (npm)

```json
{
  "mcpServers": {
    "memory-journal-mcp": {
      "command": "memory-journal-mcp",
      "args": ["--tool-filter", "-admin,-backup"]
    }
  }
}
```

### Claude Desktop (npm)

```json
{
  "mcpServers": {
    "memory-journal-mcp": {
      "command": "memory-journal-mcp",
      "args": ["--tool-filter", "-admin"]
    }
  }
}
```

### Docker

```json
{
  "mcpServers": {
    "memory-journal-mcp": {
      "command": "docker",
      "args": [
        "run",
        "-i",
        "--rm",
        "-v",
        "./data:/app/data",
        "writenotenow/memory-journal-mcp:latest",
        "--tool-filter",
        "-admin,-backup"
      ]
    }
  }
}
```

Or via shell:

```bash
docker run -i --rm \
  -e MEMORY_JOURNAL_MCP_TOOL_FILTER="-github,-analytics" \
  -v ./data:/app/data \
  writenotenow/memory-journal-mcp:latest
```

---

## Filter Syntax

| Syntax           | Description                          | Example                                    |
| ---------------- | ------------------------------------ | ------------------------------------------ |
| `shortcut`       | Use a predefined bundle (whitelist)  | `starter` enables core + search + codemode |
| `group`          | Enable a specific group (whitelist)  | `core,search` enables only those groups    |
| `tool_name`      | Enable a specific tool (whitelist)   | `create_entry,search_entries` enables only those tools |
| `-group`         | Disable all tools in a group         | `-analytics` disables analytics tools    |
| `-tool`          | Disable a specific tool              | `-delete_entry` disables only delete_entry |
| `+tool`          | Re-enable a tool after group disable | `full,-admin,+update_entry` re-enables update |
| `-write`         | Disable all mutating tools and activate the read-only gate | `-write` or `full,-write` keeps only read-only tools active |
| `+write`         | Re-enable mutating tools and clear the read-only gate | `-write,+write` or `readonly,+write` restores mutating tools |

**Rules are processed left-to-right**, so order matters.

### Examples

```bash
# Disable then enable (starting from full preset) = tool is ENABLED
MEMORY_JOURNAL_MCP_TOOL_FILTER="full,-admin,+update_entry"
# Result: update_entry is enabled, delete_entry is disabled

# Enable then disable = tool is DISABLED
MEMORY_JOURNAL_MCP_TOOL_FILTER="full,+update_entry,-admin"
# Result: update_entry is disabled (along with all admin tools)
```

> **Important:** Filter rules are evaluated left-to-right. Starting with a leading `-` begins from all tools and also supports subsequent `+tool` re-inclusions (e.g., `-admin,+update_entry` enables `update_entry` while excluding the rest of `admin`); prefixing `full,` (e.g., `full,-admin,+update_entry`) is equivalent and optional for clarity.

### Custom Tool Selection

You can list individual tool names (without `+` prefix) to create a fully custom whitelist — only the tools you specify will be enabled:

```bash
# Enable specific tools only (whitelist mode; plus always-enabled mj_execute_code and update_configuration)
MEMORY_JOURNAL_MCP_TOOL_FILTER="create_entry,search_entries,semantic_search"

# Mix tools from different groups
MEMORY_JOURNAL_MCP_TOOL_FILTER="create_entry,get_github_issues,backup_journal"

# Combine with a shortcut and subtract
MEMORY_JOURNAL_MCP_TOOL_FILTER="starter,+export_entries"
```

This is useful for scripted or automated clients that need a minimal, precise set of capabilities.

---

## Available Groups

| Group           | Description                                                                                             |
| --------------- | ------------------------------------------------------------------------------------------------------- |
| `codemode`      | Sandboxed JavaScript execution 🌟 **Recommended**. See [Code Mode](Code-Mode) for details.                |
| `core`          | Core entry lifecycle tools (create, read, tags, test).                                                  |
| `search`        | Full-text, date-range, and semantic/vector search capabilities.                                         |
| `analytics`     | Statistics and cross-project insights.                                                                  |
| `relationships` | Link entries and visualize knowledge graphs.                                                            |
| `io`            | Export/import journal data in JSON and Markdown formats.                                                |
| `admin`         | Entry mutations, vector index management, pruning, and global configuration.                            |
| `github`        | GitHub integration (Issues, PRs, milestones, Kanban boards).                                            |
| `git`           | Git integration (commit history, release info, staleness checks, audit-driven trust).                   |
| `backup`        | Database backup and restoration.                                                                        |
| `team`          | Shared collaborative team database functions.                                                           |

> **Note:** The legacy group name `export` is transparently mapped to `io` for backward compatibility (e.g., `--tool-filter=export` or `-export`).
>
> For a complete list of individual tools within each group, refer to the **[Tools Reference](Tools)**.

---

## Meta-Groups (Presets)

Meta-groups are shortcuts that expand to multiple tool groups at once. Use them as the **first** item in a whitelist-mode filter:

| Meta-Group  | Expands To                                                                                                 |
| ----------- | ---------------------------------------------------------------------------------------------------------- |
| `starter`   | `core`, `search`, `codemode`                                                                               |
| `essential` | `core`, `codemode`                                                                                         |
| `full`      | `core`, `search`, `analytics`, `relationships`, `io`, `admin`, `github`, `git`, `backup`, `team`, `codemode` |
| `readonly`  | `core`, `search`, `analytics`, `relationships`, `io`, `git`, `codemode`                                       |

### Usage

Meta-groups enable **whitelist mode** — only the specified groups are active:

```bash
# Start with starter preset (core + search + codemode)
MEMORY_JOURNAL_MCP_TOOL_FILTER="starter"

# Starter minus a specific tool
MEMORY_JOURNAL_MCP_TOOL_FILTER="starter,-get_vector_index_stats"

# readonly enables core, search, analytics, relationships, io, git, and codemode
MEMORY_JOURNAL_MCP_TOOL_FILTER="readonly"

# Full preset minus admin (same as -admin in blacklist mode)
MEMORY_JOURNAL_MCP_TOOL_FILTER="full,-admin"
```

> **Note:** Meta-groups without a `+`/`-` prefix activate whitelist mode. Subsequent `-tool` or `-group` rules subtract from the preset. This differs from blacklist mode (starting with `-`), which begins with all tools enabled.

---

## Common Configurations

### Production Use (Disable Admin Tools)

Disable destructive admin tools in production:

```bash
MEMORY_JOURNAL_MCP_TOOL_FILTER="-admin"
```

This reduces the total number of available tools.

### No Admin Mode

Prevent modifications to existing entries (update, delete, merge tags, vector index management):

```bash
MEMORY_JOURNAL_MCP_TOOL_FILTER="-admin"
```

Users can still create new entries and link entries. `-admin` does not remove team write tools.

> [!TIP]
> The `readonly` preset enables `core`, `search`, `analytics`, `relationships`, `io`, `git`, and `codemode` (leaving out `admin`, `github`, `backup`, and `team`), then drops tools whose `readOnlyHint` is not `true` (including `MUTATING_NON_EXEMPT_TOOLS` such as `create_entry`, `mark_anchors_stale`, `link_entries`, `unlink_entries`, `check_entry_staleness`, `record_audit_run`, `export_markdown`, `import_markdown`, and `import_external`) from registration, `tools/list`, and `tools/call` (`26` active tools). Passing `-write` activates the same read-only visibility gate (without omitting read-only tools from other groups, unless excluded), and a subsequent `+write` (or `write` / `-readonly`) clears the gate. `update_configuration` and `mj_execute_code` stay available under every filter. Code Mode also limits `mj.*` dispatch to `readOnlyHint: true`.

### Core Only (Minimal Footprint)

Only keep essential CRUD operations:

```bash
MEMORY_JOURNAL_MCP_TOOL_FILTER="-search,-analytics,-relationships,-io,-admin,-github,-git,-backup,-team"
```

### Lightweight Mode

Keep core and search, disable everything else:

```bash
MEMORY_JOURNAL_MCP_TOOL_FILTER="-analytics,-relationships,-io,-admin,-github,-git,-backup,-team"
```

### Admin Tools with Specific Exceptions

Disable admin group but keep update_entry:

```bash
MEMORY_JOURNAL_MCP_TOOL_FILTER="full,-admin,+update_entry"
```

### Analytics Focus

`-admin,-backup` removes those two groups and leaves the rest (`core`, `search`, `analytics`, `relationships`, `io`, `github`, `git`, `team`, `codemode`):

```bash
MEMORY_JOURNAL_MCP_TOOL_FILTER="-admin,-backup"
```

---

## Behavior Notes

1. **No Filter = All Tools**: If `MEMORY_JOURNAL_MCP_TOOL_FILTER` is not set or empty, all tools are enabled (backward compatible).

2. **Unknown Tokens**: Unknown tokens do not abort startup and are logged as warnings via `warnUnknownFilterTokens()` (`logger.warning(...)`). A bare name that is not a group or meta-group is stored as a tool name and only takes effect when a registered tool has that exact name.

3. **Disabled Tool Calls**: If a disabled tool is called directly, it returns a structured error response (`"Tool '${name}' is disabled by the active --tool-filter configuration."`, `code: 'TOOL_DISABLED'`, `category: 'authorization'`, `recoverable: false`, `suggestion: 'Update the active tool filter or use an enabled tool.'`). Note that `mj_execute_code` and `update_configuration` are in `ALWAYS_ENABLED_TOOLS` and remain accessible under any filter.

4. **Startup & Dynamic Updates**: CLI flags and environment variables are applied at startup. At runtime, you can dynamically update the active tool filter via `update_configuration({ tool_filter: "..." })`, which re-evaluates enabled tools and emits `notifications/tools/list_changed` without restarting the server.

---

## Client Compatibility

Tool filtering works with **all MCP-compliant clients**:

| Client            | Status   | Notes                     |
| ----------------- | -------- | ------------------------- |
| Cursor            | ✅ Works | Recommended for clarity   |
| Claude Desktop    | ✅ Works | Full compatibility        |
| Windsurf          | ✅ Works | Useful for tool limits    |
| Other MCP Clients | ✅ Works | Standard MCP protocol     |

The filtering happens server-side, so no client-specific code is needed.

---

## Token Efficiency

Tool filtering reduces context window consumption by removing tool schema definitions from each request. Each tool definition consumes tokens for its name, description, and parameter schema. Savings grow as fewer groups are exposed. `core` and `essential` expose the same tools because Code Mode and `update_configuration` are always on. Code Mode compacts oversized results to a configurable limit (default 100KB).

### Configurations

| Configuration | Filter | Exposed groups |
| --- | --- | --- |
| **Full** (default) | `full` _(or none)_ | All tool groups |
| **No Admin** | `-admin` | All groups except `admin` (team write tools remain) |
| **Read-Only** | `readonly` | `core`, `search`, `analytics`, `relationships`, `io`, `git`, `codemode` |
| **Developer** | `core,search,git,github,codemode` | `core`, `search`, `git`, `github`, `codemode` |
| **Starter** | `starter` | `core`, `search`, `codemode` |
| **Core** | `core` | Same tools as `essential` |
| **Essential** | `essential` | Same tools as `core` |
| **Code Mode Only** | `codemode` | `mj_execute_code` and `update_configuration` |

### Real-World Impact

- Each AI request includes tool schemas in the context
- Fewer tools means a smaller context and more room for content

### Why This Matters

1. **MCP Client Limits** - Certain clients have strict tool limits or show warnings for high tool counts.
2. **Faster AI Responses** - Smaller context = faster processing
3. **Reduced API Costs** - Fewer tokens = lower bills
4. **Cleaner Tool Lists** - AI can focus on relevant tools
5. **Better Tool Selection** - AI makes better choices with fewer options

---

## Use Cases

### 1. Production Deployment

```bash
MEMORY_JOURNAL_MCP_TOOL_FILTER="-admin"
```

Disable destructive admin tools (update, delete) in production environments.

### 2. Team Collaboration

```bash
MEMORY_JOURNAL_MCP_TOOL_FILTER="-admin"
```

`-admin` does not remove team write tools.

### 3. CI/CD Pipeline

```bash
MEMORY_JOURNAL_MCP_TOOL_FILTER="core,search,analytics,codemode"
```

When the goal is core operations, search, and analytics, use the whitelist `core,search,analytics,codemode`.

### 4. Lightweight Desktop Client

```bash
MEMORY_JOURNAL_MCP_TOOL_FILTER="-analytics,-relationships,-io,-admin,-github,-git,-backup,-team"
```

Minimal tool set for basic journaling without advanced features. Same filter as Lightweight Mode.

### 5. Power User Workflow

No filtering - use all tools for maximum capability.

---

## Troubleshooting

### Filter Not Working

1. **Check configuration**: Ensure `MEMORY_JOURNAL_MCP_TOOL_FILTER` (env var), `--tool-filter` (CLI flag), or `"toolFilter"` (in `memory-journal.config.{yaml,yml,json}`) is set accurately
2. **Restart server (or update dynamically)**: Environment/CLI filter changes apply at startup (or call `update_configuration` with `tool_filter` to update at runtime and trigger `notifications/tools/list_changed`)
3. **Check syntax**: Use a valid preset/group/tool name for whitelist mode (e.g., `starter`, `codemode`, `core,search`), prefix pure exclusion rules with `-` (e.g., `-admin,-github`), or combine a base preset with `-` and `+` overrides (e.g., `full,-admin,+update_entry`)
4. **Check the filter string**: Unknown tokens do not abort startup and are logged as warnings via `logger.warning(...)`

### Tool Still Appears

1. **Check spelling**: Tool and group names are case-sensitive
2. **Check order**: Enable (`+`) after disable (`-`) = enabled
3. **Refresh or restart**: Call `update_configuration` to emit `notifications/tools/list_changed`, or restart the MCP server if changing CLI/env config

### All Tools Disabled

Note that `update_configuration` and `mj_execute_code` (`ALWAYS_ENABLED_TOOLS`) remain active under any filter, allowing live recovery at runtime via `update_configuration({ tool_filter: "full" })` without restarting the server.

Alternatively, to reset via environment configuration:

```bash
# Remove the filter temporarily
unset MEMORY_JOURNAL_MCP_TOOL_FILTER
```

Then restart the server.

---

## See Also

- [Code Mode](Code-Mode) - Sandboxed code execution for maximum token efficiency
- [Quick Start](Quick-Start) - Getting started guide
- [Tools](Tools) - Complete tool reference
- [Installation](Installation) - Installation and configuration
- [Changelog](https://github.com/neverinfamous/memory-journal-mcp/blob/main/CHANGELOG.md) - Version history

---

## Examples in Context

### Example 1: Cursor / Antigravity Configuration

```json
{
  "mcpServers": {
    "memory-journal-mcp": {
      "command": "memory-journal-mcp",
      "args": ["--tool-filter", "-admin"],
      "env": {
        "GITHUB_TOKEN": "ghp_your_token_here"
      }
    }
  }
}
```

### Example 2: Docker Compose

```yaml
services:
  memory-journal:
    image: writenotenow/memory-journal-mcp:latest
    volumes:
      - ./data:/app/data
    environment:
      - MEMORY_JOURNAL_MCP_TOOL_FILTER=-admin,-backup
      - GITHUB_TOKEN=${GITHUB_TOKEN}
    stdin_open: true
    tty: true
```

### Example 3: Shell Script

```bash
#!/bin/bash
export MEMORY_JOURNAL_MCP_TOOL_FILTER="-admin,-backup"
export GITHUB_TOKEN="your_token"

docker run -i --rm \
  -e MEMORY_JOURNAL_MCP_TOOL_FILTER \
  -e GITHUB_TOKEN \
  -v ./data:/app/data \
  writenotenow/memory-journal-mcp:latest
```

---

**Need help?** [Open an issue](https://github.com/neverinfamous/memory-journal-mcp/issues) on GitHub.
