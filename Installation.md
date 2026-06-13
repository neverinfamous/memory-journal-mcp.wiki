# Installation Guide

Complete installation instructions for Memory Journal MCP Server - Project context management for AI-assisted development.

## Prerequisites

- **MCP Client**: Cursor IDE, Claude Desktop, or any MCP-compatible client
- **Node.js 24+** (for npm installation)
- **Docker** (for Docker installation)

## Why Install Memory Journal?

If you're working on large projects with AI assistance, you're likely experiencing:

- **Thread amnesia** - Each AI conversation starts from scratch
- **Lost decisions** - Architecture choices scattered across disconnected threads
- **Repeated work** - AI suggests solutions you've already tried

Memory Journal solves this by providing **persistent project memory** that makes every AI conversation informed by your complete development history.

---

## ⚡ Cursor IDE (Fastest)

### One-Click Installation

> [!NOTE]
> The one-click install uses Docker. Ensure Docker is running before clicking.

Add to your `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "memory-journal-mcp": {
      "command": "npx",
      "args": ["-y", "memory-journal-mcp"]
    }
  }
}
```

Or with Docker:

```json
{
  "mcpServers": {
    "memory-journal-mcp": {
      "command": "docker",
      "args": [
        "run",
        "--rm",
        "-i",
        "-v",
        "./data:/app/data",
        "writenotenow/memory-journal-mcp:latest"
      ]
    }
  }
}
```

---

## Option 1: npm Package (Recommended)

The fastest way to get started. Installs directly from npm.

### Installation Steps

**1. Install the Package**

```bash
npm install -g memory-journal-mcp
```

**2. Configure Your MCP Client**

Add to your `~/.cursor/mcp.json` (or equivalent for your MCP client):

```json
{
  "mcpServers": {
    "memory-journal-mcp": {
      "command": "memory-journal-mcp"
    }
  }
}
```

**3. Restart Your Client**

Restart Cursor or your MCP client. The server should appear in your MCP servers list.

**4. Verify Installation**

Try the test tool:

```javascript
test_simple({ message: "Hello Memory Journal!" });
```

### Alternative: npx (No Installation)

Run without installing globally:

```json
{
  "mcpServers": {
    "memory-journal-mcp": {
      "command": "npx",
      "args": ["-y", "memory-journal-mcp"]
    }
  }
}
```

---

## Option 2: Docker (Recommended for Full Features)

Single optimized Node.js Alpine-based image (~100MB) with all features included.

### Installation Steps

**1. Pull the Image**

```bash
docker pull writenotenow/memory-journal-mcp:latest
```

For supply chain security (SHA-pinned):

```bash
# Find SHA tags at: https://hub.docker.com/r/writenotenow/memory-journal-mcp/tags
docker pull writenotenow/memory-journal-mcp:sha256-<manifest-digest>
```

**2. Create Data Directory**

```bash
mkdir data
```

This directory will persist your SQLite database on your host machine.

**3. Configure Your MCP Client**

Add to your `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "memory-journal-mcp": {
      "command": "docker",
      "args": [
        "run",
        "--rm",
        "-i",
        "-v",
        "./data:/app/data",
        "writenotenow/memory-journal-mcp:latest"
      ]
    }
  }
}
```

**4. Restart Your Client**

Restart Cursor or your MCP client.

**5. Verify Installation**

The server should start in ~2-3 seconds and show 100 tools, 19 prompts, and 57 resources (51 core: 33 static + 18 template, plus 6 aliases).

### Docker Configuration Options

**Custom database path:**

```json
{
  "command": "docker",
  "args": [
    "run",
    "--rm",
    "-i",
    "-v",
    "/path/to/your/data:/app/data",
    "-e",
    "DB_PATH=/app/data/custom.db",
    "-e",
    "PROJECT_REGISTRY={\"my-repo\":{\"path\":\"/app/repo\",\"project_number\":1}}",
    "-e",
    "ALLOWED_IO_ROOTS=/app/repo",
    "writenotenow/memory-journal-mcp:latest"
  ]
}
```

**Enable debug logging:**

```json
{
  "args": [
    "run",
    "--rm",
    "-i",
    "-v",
    "./data:/app/data",
    "-e",
    "DEBUG=true",
    "-e",
    "PROJECT_REGISTRY={\"my-repo\":{\"path\":\"/app/repo\",\"project_number\":1}}",
    "writenotenow/memory-journal-mcp:latest"
  ]
}
```

---

## Option 3: From Source

For development or customization.

### Installation Steps

**1. Clone the Repository**

```bash
git clone https://github.com/neverinfamous/memory-journal-mcp.git
cd memory-journal-mcp
```

**2. Install Dependencies**

```bash
npm install
```

**3. Build**

```bash
npm run build
```

**4. Configure Your MCP Client**

Add to your `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "memory-journal-mcp": {
      "command": "node",
      "args": ["/full/path/to/memory-journal-mcp/dist/cli.js"]
    }
  }
}
```

**5. Restart Your Client**

---

## Option 4: HTTP/SSE Transport (Remote Access)

For remote access, web-based clients, or HTTP-compatible MCP hosts.

### Running in HTTP Mode

**npm (stateful - default):**

```bash
memory-journal-mcp --transport http --port 3000
```

**npm (stateless - serverless):**

```bash
memory-journal-mcp --transport http --port 3000 --stateless
```

**From source:**

```bash
node dist/cli.js --transport http --port 3000
node dist/cli.js --transport http --port 3000 --stateless
```

**Docker (stateful):**

```bash
docker run --rm -p 3000:3000 \
  -v ./data:/app/data \
  writenotenow/memory-journal-mcp:latest \
  --transport http --port 3000 --server-host 0.0.0.0
```

**Docker (stateless):**

```bash
docker run --rm -p 3000:3000 \
  -v ./data:/app/data \
  writenotenow/memory-journal-mcp:latest \
  --transport http --port 3000 --server-host 0.0.0.0 --stateless
```

> [!IMPORTANT]
> Docker containers **must** use `--server-host 0.0.0.0` to accept connections from outside the container. Alternatively, set the `MCP_HOST=0.0.0.0` environment variable.

### Stateful vs Stateless Modes

| Mode                      | Progress Notifications | Legacy SSE | Serverless |
| ------------------------- | ---------------------- | ---------- | ---------- |
| Stateful (default)        | ✅ Yes                 | ✅ Yes     | ⚠️ Complex |
| Stateless (`--stateless`) | ❌ No                  | ❌ No      | ✅ Native  |

**Choose Stateful when:**

- Running on persistent infrastructure (VMs, containers)
- Need progress notifications for long-running tools
- Need SSE streaming for real-time notifications

**Choose Stateless when:**

- Deploying to serverless (Lambda, Workers, Vercel)
- Horizontal scaling without sticky sessions
- Simple request-response patterns

### Endpoints

| Method   | Path        | Description                                      | Mode     |
| -------- | ----------- | ------------------------------------------------ | -------- |
| `GET`    | `/`         | Server info and available endpoints              | Both     |
| `POST`   | `/mcp`      | JSON-RPC requests (initialize, tools/call, etc.) | Both     |
| `GET`    | `/mcp`      | SSE stream (stateful only, 405 in stateless)     | Stateful |
| `DELETE` | `/mcp`      | Session termination (stateful only)              | Stateful |
| `GET`    | `/sse`      | Legacy SSE connection (MCP 2024-11-05)           | Stateful |
| `POST`   | `/messages` | Legacy SSE message endpoint                      | Stateful |
| `GET`    | `/health`   | Health check (`{ status, timestamp }`)           | Both     |

### Session Management

In **stateful mode**, include the `mcp-session-id` header (returned from initialization) in subsequent requests.

In **stateless mode**, no session ID is required — each request is independent.

### Example with curl

**Stateful mode:**

```bash
# Initialize session
curl -X POST http://localhost:3000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"test","version":"1.0"}}}'
# Returns mcp-session-id header

# List tools (with session)
curl -X POST http://localhost:3000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "mcp-session-id: YOUR_SESSION_ID" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}'
```

**Stateless mode:**

```bash
# All requests are independent - no session ID needed
curl -X POST http://localhost:3000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"test_simple","arguments":{"message":"Hello"}}}'
```

---

## Verification

After installation, verify the server is running:

### Check Server Status

1. Open your MCP client
2. Look for "memory-journal" in the MCP servers list
3. Status should show green/connected

### Test Basic Functionality

Try creating a simple entry:

```javascript
create_entry_minimal({
  content: "Testing Memory Journal installation",
});
```

You should see: `✅ Minimal entry created #1`

### Check Available Capabilities

The server should provide:

- **100 Tools**: create_entry, search_entries, semantic_search, cross_team_search, link_entries, backup_journal, get_kanban_board, move_kanban_item, create_github_issue_with_entry, close_github_issue_with_entry, get_github_milestones, create_github_milestone, get_repo_insights, get_copilot_reviews, team_create_entry, team_get_recent, team_search, team_get_entry_by_id, team_list_tags, team_search_by_date_range, team_update_entry, team_delete_entry, team_merge_tags, team_get_statistics, team_link_entries, team_visualize_relationships, team_export_entries, team_backup, team_list_backups, team_semantic_search, team_get_vector_index_stats, team_rebuild_vector_index, team_add_to_vector_index, team_get_cross_project_insights, team_get_collaboration_matrix, team_add_member, pass_team_flag, resolve_team_flag, team_list_flags, team_update_flag, team_get_flag_analytics, search_audit_log, update_configuration, import_external, team_import_external, etc.
- **19 Prompts**: get-context-bundle, prepare-standup, project-status-summary, pr-summary, code-review-prep, pr-retrospective, actions-failure-digest, confirm-briefing, session-summary, adversarial-plan-review, flag-dashboard, etc.
- **57 Resources** (51 core: 33 static + 18 template, plus 6 aliases):
  - **Static** (38): `memory://briefing`, `memory://instructions`, `memory://recent`, `memory://significant`, `memory://tags`, `memory://statistics`, `memory://rules`, `memory://workflows`, `memory://skills`, `memory://graph/recent`, `memory://graph/actions`, `memory://github/status`, `memory://github/insights`, `memory://github/milestones`, `memory://actions/recent`, `memory://health`, `memory://help`, `memory://team/recent`, `memory://team/statistics`, `memory://insights/digest`, `memory://insights/team-collaboration`, `memory://insights/reports`, `memory://flags`, `memory://flags/vocabulary`, `memory://flags/history`, `memory://metrics/summary`, `memory://metrics/tokens`, `memory://metrics/resources`, `memory://metrics/system`, `memory://metrics/users`, `memory://metrics/latency`, `memory://audit`, plus 6 aliases (`memory://journal/recent`, `memory://journal/briefing`, `memory://entries/recent`, `memory://status`, `memory://server`, `memory://tools`)
  - **Template** (17, require parameters): `memory://briefing/{repo}`, `memory://help/{group}`, `memory://projects/{number}/timeline`, `memory://issues/{issue_number}/entries`, `memory://prs/{pr_number}/entries`, `memory://prs/{pr_number}/timeline`, `memory://kanban/{project_number}`, `memory://kanban/{repo}/{project_number}`, `memory://kanban/{project_number}/diagram`, `memory://kanban/{repo}/{project_number}/diagram`, `memory://github/status/{repo}`, `memory://github/insights/{repo}`, `memory://github/milestones/{repo}`, `memory://milestones/{repo}/{number}`, `memory://milestones/{number}`, `memory://graph/actions/{repo}`, `memory://actions/recent/{repo}`

**Listing Resources:** To discover available resources, call `ListMcpResources()` with NO parameters or with `server: "user-memory-journal-mcp"` (Cursor prefixes server names with `user-`). Note: Only 39 static resources appear in the listing; 18 template resources require parameters and are accessed directly by URI.

---

## Troubleshooting

### Server Won't Start

**npm Installation:**

- Check Node.js version: `node --version` (need 24+)
- Reinstall: `npm uninstall -g memory-journal-mcp && npm install -g memory-journal-mcp`
- Check logs in your MCP client

**Docker Installation:**

- Verify Docker is running: `docker ps`
- Check image exists: `docker images | grep memory-journal`
- Test manually: `docker run --rm writenotenow/memory-journal-mcp:latest`
- Check data directory permissions

### Slow Startup (>10 seconds)

This shouldn't happen in v3.0.0! ML models are lazy-loaded. If it does:

- Check you're on latest version (v3.0.0+)
- Check system resources (CPU/memory)

### Semantic Search Not Working

In v3.0.0, semantic search is included by default using @huggingface/transformers. If issues occur:

- Check server logs for "Vector search capabilities available"
- First search may be slower (model loading)

### Database Errors

- Check data directory exists and is writable
- For Docker: Verify volume mount `-v ./data:/app/data`
- Database auto-creates on first run
- Backup existing database before troubleshooting

### MCP Client Issues

- Restart the client after configuration changes
- Check JSON syntax in `mcp.json`
- Look for error messages in client logs
- Try the test_simple tool to verify connectivity

### Client Compatibility Notes

**Cursor IDE:**

- **Listing Resources**: Call `ListMcpResources()` without specifying a server parameter, or with `server: "user-memory-journal-mcp"` (Cursor prefixes server names with `user-`).

**Google AntiGravity IDE:**

- **Server instructions**: Auto-injected via MCP protocol. The `memory://instructions` resource is available for manual reference if needed.
- **Session start**: Add to user rules: "At session start, infer `repo_name` from your workspace and read `memory://briefing/{repo_name}`. If no target can be inferred, fallback natively to `memory://briefing`."
- **Prompts**: All 19 workflow prompts are accessible via MCP prompts support.

---

## Next Steps

- **[Quick Start Guide](Quick-Start)** - Learn basic usage
- **[Tool Filtering](Tool-Filtering)** - Reduce token usage by up to 90%
- **[Configuration](Configuration)** - Customize your setup
- **[Tools Reference](Tools)** - Explore all 100 tools
- **[Examples](Examples)** - See real-world usage patterns

---

## System Requirements

### Minimum

- **Node.js**: 24+
- **Memory**: 512MB RAM
- **Disk**: 100MB (ML models loaded on demand)
- **OS**: Windows, macOS, Linux

### Recommended

- **Node.js**: 24+
- **Memory**: 2GB RAM (for semantic search)
- **Disk**: 500MB (for models + data)
- **Docker**: 20.10+ (for Docker installation)

---

## Security Considerations

### npm Installation

- Installs to global npm directory
- Database stored in `~/.memory-journal/` or custom path
- No network access required after installation

### Docker Installation

- Non-root container execution
- Minimal Node.js Alpine base
- Volume-mounted data directory
- No privileged access required
- Supply chain security with SHA-pinned images

---

**Need Help?** Open an issue on [GitHub](https://github.com/neverinfamous/memory-journal-mcp/issues).
