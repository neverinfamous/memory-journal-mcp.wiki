# Tool Filtering

*New in v2.2.0*

Some MCP clients have tool limits (e.g., Windsurf's 100-tool limit). Use the `MEMORY_JOURNAL_MCP_TOOL_FILTER` environment variable to expose only the tools you need, reducing token overhead and staying under client limits.

---

## Overview

The Memory Journal MCP Server exposes **31 tools** by default (was 29 in v3.0.x). While this is modest compared to some servers, some MCP clients:
- Have hard limits on tool count (Windsurf: 100 tools)
- Become unstable with too many tools (Cursor: warnings at ~80, issues past ~120)
- Consume more tokens sending tool definitions

Tool filtering solves this by letting you **selectively enable/disable tools** at the server level.

---

## Configuration

Set the `MEMORY_JOURNAL_MCP_TOOL_FILTER` environment variable in your MCP client configuration.

### Cursor / Windsurf (npm)

```json
{
  "mcpServers": {
    "memory-journal-mcp": {
      "command": "memory-journal-mcp",
      "env": {
        "MEMORY_JOURNAL_MCP_TOOL_FILTER": "-test,-admin"
      }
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
      "env": {
        "MEMORY_JOURNAL_MCP_TOOL_FILTER": "-test"
      }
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
        "run", "-i", "--rm",
        "-e", "MEMORY_JOURNAL_MCP_TOOL_FILTER=-test,-admin",
        "-v", "./data:/app/data",
        "writenotenow/memory-journal-mcp:latest"
      ]
    }
  }
}
```

Or via shell:

```bash
docker run -i --rm \
  -e MEMORY_JOURNAL_MCP_TOOL_FILTER="-test,-analytics" \
  -v ./data:/app/data \
  writenotenow/memory-journal-mcp:latest
```

---

## Filter Syntax

| Syntax | Description | Example |
|--------|-------------|---------|
| `-group` | Disable all tools in a group | `-analytics` disables 2 analytics tools |
| `-tool` | Disable a specific tool | `-delete_entry` disables only delete_entry |
| `+tool` | Re-enable a tool after group disable | `+update_entry` re-enables update |

**Rules are processed left-to-right**, so order matters.

### Examples

```bash
# Disable then enable = tool is ENABLED
MEMORY_JOURNAL_MCP_TOOL_FILTER="-admin,+update_entry"
# Result: update_entry is enabled, delete_entry is disabled

# Enable then disable = tool is DISABLED  
MEMORY_JOURNAL_MCP_TOOL_FILTER="+update_entry,-admin"
# Result: update_entry is disabled (along with all admin tools)
```

---

## Available Groups

| Group | Tool Count | Tools |
|-------|------------|-------|
| `core` | 6 | create_entry, create_entry_minimal, search_entries, get_recent_entries, get_entry_by_id, list_tags |
| `search` | 4 | semantic_search, search_by_date_range, get_vector_index_stats, rebuild_vector_index |
| `analytics` | 2 | get_statistics, get_cross_project_insights |
| `relationships` | 2 | link_entries, visualize_relationships |
| `export` | 1 | export_entries |
| `admin` | 3 | update_entry, delete_entry, add_to_vector_index |
| `backup` | 3 | backup_journal, list_backups, restore_backup |
| `github` | 9 | get_github_issues, get_github_prs, get_github_issue, get_github_pr, get_github_context, get_kanban_board, move_kanban_item, create_github_issue_with_entry, close_github_issue_with_entry |
| `test` | 1 | test_simple |

**Total: 31 tools across 9 groups**

---

## Common Configurations

### Production Use (Disable Test Tools)

Disable test and development tools in production:

```bash
MEMORY_JOURNAL_MCP_TOOL_FILTER="-test"
```

This reduces from 31 to 29 tools.

### Read-Only Mode

Prevent any modifications to existing entries:

```bash
MEMORY_JOURNAL_MCP_TOOL_FILTER="-admin"
```

Users can create new entries but cannot update or delete existing ones.

### Core Only (Minimal Footprint)

Only keep essential CRUD operations (~5 tools):

```bash
MEMORY_JOURNAL_MCP_TOOL_FILTER="-search,-analytics,-relationships,-export,-admin,-test"
```

### Lightweight Mode

Keep core and search, disable everything else (~7 tools):

```bash
MEMORY_JOURNAL_MCP_TOOL_FILTER="-analytics,-relationships,-export,-admin,-test"
```

### Admin Tools with Specific Exceptions

Disable admin group but keep update_entry:

```bash
MEMORY_JOURNAL_MCP_TOOL_FILTER="-admin,+update_entry"
```

### Analytics Focus

Keep analytics and relationships, disable admin:

```bash
MEMORY_JOURNAL_MCP_TOOL_FILTER="-admin,-test"
```

---

## Behavior Notes

1. **No Filter = All Tools**: If `MEMORY_JOURNAL_MCP_TOOL_FILTER` is not set or empty, all 31 tools are enabled (backward compatible).

2. **Unknown Names Ignored**: Invalid group or tool names are logged as warnings but don't cause errors.

3. **Disabled Tool Calls**: If a disabled tool is called directly, it returns an error message: `"Tool 'X' is disabled by filtering configuration"`

4. **Caching**: Filter configuration is cached at startup. Restart the server to apply changes.

---

## Client Compatibility

Tool filtering works with **all MCP-compliant clients**:

| Client | Status | Notes |
|--------|--------|-------|
| Cursor | ✅ Works | Recommended for clarity |
| Claude Desktop | ✅ Works | Full compatibility |
| Windsurf | ✅ Works | Useful for 100-tool limit |
| Other MCP Clients | ✅ Works | Standard MCP protocol |

The filtering happens server-side, so no client-specific code is needed.

---

## Token Efficiency

Tool filtering reduces context window consumption by removing tool schema definitions from each request. Each tool definition consumes tokens for its name, description, and parameter schema.

### Token Savings by Configuration

| Configuration | Filter | Tools | Est. Token Savings |
|---------------|--------|-------|-------------------|
| **Full** (default) | *(none)* | 31 | Baseline (~4,800 tokens) |
| **Production** | `-test` | 29 | ~6% (~300 tokens/request) |
| **Read-only** | `-admin` | 29 | ~6% (~300 tokens/request) |
| **Focused** | `-test,-admin` | 27 | ~13% (~600 tokens/request) |
| **Minimal Search** | `-analytics,-relationships,-export,-admin,-test` | 20 | ~35% (~1,700 tokens/request) |
| **Core Only** | `-search,-analytics,-relationships,-export,-admin,-test` | 7 | **~77%** (~3,700 tokens/request) |

### Real-World Impact

**Per-conversation savings** depend on how many tool calls are made:
- Each AI request includes tool schemas in the context
- Fewer tools = smaller context = more room for actual content
- At typical API pricing (~$0.002/1K tokens), lightweight mode saves ~$0.003/request

### Why This Matters

1. **MCP Client Limits** - Windsurf has a 100-tool limit; Cursor warns at ~80 tools
2. **Faster AI Responses** - Smaller context = faster processing
3. **Reduced API Costs** - Fewer tokens = lower bills
4. **Cleaner Tool Lists** - AI can focus on relevant tools
5. **Better Tool Selection** - AI makes better choices with fewer options

---

## Use Cases

### 1. Production Deployment

```bash
MEMORY_JOURNAL_MCP_TOOL_FILTER="-test"
```

Remove test tools in production environments.

### 2. Team Collaboration

```bash
MEMORY_JOURNAL_MCP_TOOL_FILTER="-admin"
```

Allow team members to create entries but not modify or delete others' work.

### 3. CI/CD Pipeline

```bash
MEMORY_JOURNAL_MCP_TOOL_FILTER="-admin,-test,-export"
```

Automated systems only need core operations and analytics.

### 4. Lightweight Desktop Client

```bash
MEMORY_JOURNAL_MCP_TOOL_FILTER="-search,-analytics,-relationships,-export,-admin,-test"
```

Minimal tool set for basic journaling without advanced features.

### 5. Power User Workflow

No filtering - use all 31 tools for maximum capability.

---

## Troubleshooting

### Filter Not Working

1. **Check environment variable name**: Must be exactly `MEMORY_JOURNAL_MCP_TOOL_FILTER`
2. **Restart server**: Filter is cached at startup
3. **Check syntax**: Rules must start with `-` or `+`
4. **Check logs**: Look for filter warnings in stderr

### Tool Still Appears

1. **Check spelling**: Tool and group names are case-sensitive
2. **Check order**: Enable (`+`) after disable (`-`) = enabled
3. **Clear cache**: Restart the MCP server

### All Tools Disabled

If you accidentally disable everything:

```bash
# Remove the filter temporarily
unset MEMORY_JOURNAL_MCP_TOOL_FILTER
```

Then restart the server.

---

## See Also

- [Quick Start](Quick-Start) - Getting started guide
- [Tools](Tools) - Complete tool reference
- [Installation](Installation) - Installation and configuration
- [Changelog](CHANGELOG) - Version history

---

## Examples in Context

### Example 1: Cursor Configuration

```json
{
  "mcpServers": {
    "memory-journal-mcp": {
      "command": "memory-journal-mcp",
      "env": {
        "MEMORY_JOURNAL_MCP_TOOL_FILTER": "-test",
        "GITHUB_TOKEN": "ghp_your_token_here"
      }
    }
  }
}
```

### Example 2: Docker Compose

```yaml
version: '3.8'
services:
  memory-journal:
    image: writenotenow/memory-journal-mcp:latest
    volumes:
      - ./data:/app/data
    environment:
      - MEMORY_JOURNAL_MCP_TOOL_FILTER=-test,-admin
      - GITHUB_TOKEN=${GITHUB_TOKEN}
    stdin_open: true
    tty: true
```

### Example 3: Shell Script

```bash
#!/bin/bash
export MEMORY_JOURNAL_MCP_TOOL_FILTER="-test,-admin"
export GITHUB_TOKEN="your_token"

docker run -i --rm \
  -e MEMORY_JOURNAL_MCP_TOOL_FILTER \
  -e GITHUB_TOKEN \
  -v ./data:/app/data \
  writenotenow/memory-journal-mcp:latest
```

---

**Need help?** [Open an issue](https://github.com/neverinfamous/memory-journal-mcp/issues) on GitHub.
