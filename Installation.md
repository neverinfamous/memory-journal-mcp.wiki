# Installation Guide

> [!TIP]
> **Value Proposition:** Memory Journal provides persistent, searchable project memory, eliminating AI context amnesia. By maintaining a continuous knowledge graph of your development history, it ensures every AI conversation is fully informed, saving time and preventing repeated work.

Complete installation instructions for Memory Journal MCP Server - Project context management for AI-assisted development.

## Prerequisites

- **MCP Client**: Antigravity IDE, Cursor, Claude Desktop, or any MCP-compatible client
- **Node.js 24+** (recommend Node.js 26.x LTS) (for npm/source installation)
- **pnpm** (for building from source)
- **Docker** (for Docker installation)

## Why Install Memory Journal?

If you're working on large projects with AI assistance, you're likely experiencing:

- **Thread amnesia** - Each AI conversation starts from scratch
- **Lost decisions** - Architecture choices scattered across disconnected threads
- **Repeated work** - AI suggests solutions you've already tried

Memory Journal solves this by providing **persistent project memory** that makes every AI conversation informed by your complete development history.

---

## ⚡ Antigravity IDE / Cursor (Fastest)

### One-Click Installation

> [!NOTE]
> You can configure the server using either `npx` (requires Node.js 24+) or `Docker` (requires Docker running).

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

Restart your MCP client. The server should appear in your MCP servers list.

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

## Option 2: Docker (pinned image and a volume-mounted database)

Single optimized Node.js Alpine-based image with all features included.

### Installation Steps

**1. Pull the Image**

```bash
docker pull writenotenow/memory-journal-mcp:latest
```

For supply chain security (SHA-pinned):

```bash
# Find SHA tags at: https://hub.docker.com/r/writenotenow/memory-journal-mcp/tags
docker pull writenotenow/memory-journal-mcp:sha-<short-commit>
# Or pin by immutable manifest digest:
docker pull writenotenow/memory-journal-mcp@sha256:<manifest-digest>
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

Restart your MCP client.

**5. Verify Installation**

The server should start in ~2-3 seconds and show numerous tools (multiple groups), multiple prompts, and multiple resources.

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
    "LOG_LEVEL=debug",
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
pnpm install
```

**3. Build**

```bash
pnpm run build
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
memory-journal-mcp --transport http --port 3000 --allowed-io-roots /path/to/allowed/dir
```

**npm (stateless — no-session HTTP):**

```bash
memory-journal-mcp --transport http --port 3000 --stateless --allowed-io-roots /path/to/allowed/dir
```

**From source:**

```bash
node dist/cli.js --transport http --port 3000 --allowed-io-roots /path/to/allowed/dir
node dist/cli.js --transport http --port 3000 --stateless --allowed-io-roots /path/to/allowed/dir
```

**Docker (stateful):**

```bash
docker run --rm -p 3000:3000 \
  -v ./data:/app/data \
  -e ALLOWED_IO_ROOTS="/app/data" \
  -e MCP_AUTH_TOKEN="your-secret-token" \
  writenotenow/memory-journal-mcp:latest \
  --transport http --port 3000 --server-host 0.0.0.0
```

**Docker (stateless):**

```bash
docker run --rm -p 3000:3000 \
  -v ./data:/app/data \
  -e ALLOWED_IO_ROOTS="/app/data" \
  -e MCP_AUTH_TOKEN="your-secret-token" \
  writenotenow/memory-journal-mcp:latest \
  --transport http --port 3000 --server-host 0.0.0.0 --stateless
```

> [!NOTE]
> **Fail-Closed HTTP Startup Guards:**
>
> 1. **`ALLOWED_IO_ROOTS` is mandatory for HTTP transport**: Starting the server in HTTP mode without `--allowed-io-roots` (or `ALLOWED_IO_ROOTS`) terminates immediately with `FATAL: Refusing to bind HTTP transport without explicit ALLOWED_IO_ROOTS`.
> 2. **Authentication is mandatory on `0.0.0.0` (or any non-loopback address)**: Binding to `0.0.0.0` or any non-loopback address (anything other than `localhost`, `127.0.0.1`, or `::1`) requires explicit authentication (`MCP_AUTH_TOKEN` / `--auth-token` or `--oauth-enabled` / `OAUTH_ENABLED=true`). The server fails closed if exposed on a non-loopback interface without authentication.
> 3. **Wildcard CORS (`*`) requires authentication**: Setting `--cors-origin "*"` (or `MCP_CORS_ORIGIN="*"` / `CORS_ORIGIN="*"`) requires authentication (`MCP_AUTH_TOKEN` / `--auth-token` or `--oauth-enabled` / `OAUTH_ENABLED=true`).
> 4. **Non-loopback OAuth requires `PUBLIC_ORIGIN`**: Enabling `--oauth-enabled` (`OAUTH_ENABLED=true`) when bound to a non-loopback interface (e.g., `0.0.0.0`) requires `--public-origin` (`PUBLIC_ORIGIN`) to be explicitly configured.

### Stateful vs Stateless Modes

| Mode                      | Progress Notifications | Legacy SSE | Sessionless HTTP |
| ------------------------- | ---------------------- | ---------- | ---------- |
| Stateful (default)        | ✅ Yes                 | ✅ Yes     | ❌ Requires session |
| Stateless (`--stateless`) | ✅ Yes (per-request SSE) | ❌ No      | ✅ Per-request   |

**Choose Stateful when:**

- Running on persistent infrastructure (VMs, containers)
- Need real-time `resources/subscribe` notifications
- Need SSE streaming for real-time notifications

**Choose Stateless when:**

- Running on persistent Node/container hosts with local SQLite where you want per-request JSON-RPC without session state (edge/serverless platforms such as Lambda, Workers, and Vercel are unsupported due to native SQLite)
- Horizontal scaling without sticky sessions
- Simple request-response patterns

### Endpoints

| Method   | Path        | Description                                      | Mode     |
| -------- | ----------- | ------------------------------------------------ | -------- |
| `GET`    | `/`         | Server info and available endpoints              | Both     |
| `POST`   | `/mcp`      | JSON-RPC requests (initialize, tools/call, etc.) | Both     |
| `GET`    | `/mcp`      | SSE stream for active session (requires `mcp-session-id` header or `?sessionId=` in stateful mode, returning `405` if omitted and `400` if unknown; in stateless mode: `POST /mcp` uses per-request transports, `GET /mcp` returns `405`, `GET /sse` returns `404`, and `POST /messages` returns `400`) | Stateful |
| `DELETE` | `/mcp`      | Session termination (returns `204 No Content` no-op in stateless mode) | Both     |
| `GET / POST` | `/sse`      | Legacy SSE connection (`GET`, MCP 2024-11-05) and shared JSON-RPC POST dispatch (`POST`) | GET: Stateful / POST: Both |
| `POST`   | `/messages` | Legacy SSE message endpoint                      | Stateful |
| `GET`    | `/health`   | Health check (`{ status, timestamp }`)           | Both     |
| `GET`    | `/metrics`  | Prometheus metrics export (when enabled)         | Both     |
| `GET`    | `/.well-known/oauth-protected-resource` | RFC 9728 Protected Resource Metadata (mounted when OAuth 2.1 is enabled via `--oauth-enabled` with `--oauth-issuer` and `--oauth-audience`) | Both |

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
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"test_simple","arguments":{"message":"Hello"}}}'
```

---

## Verification

After installation, verify the server is running (e.g., ask your AI assistant: `"Create a test journal entry for project 1 to verify Memory Journal is working"`):

### Check Server Status

1. Open your MCP client
2. Look for `"memory-journal-mcp"` in the MCP servers list
3. Status should show green/connected

### Test Basic Functionality

Try creating a simple entry:

```javascript
create_entry({
  content: "Testing Memory Journal installation",
  workspace_id: "my-app",
  project_number: 1,
});
```

You should see a response confirming the entry was created (e.g., `id: 1`).

### Check Available Capabilities

The server should provide:

- **A comprehensive suite of tools**: Such as `create_entry`, `search_entries`, `semantic_search`, and GitHub integrations. [View all tools in the Tools Reference](Tools).
- **Multiple prompts**: Such as `prepare-standup`, `session-summary`, and `issue-commander`. [View all workflow prompts in the Prompts Guide](Prompts).
- **Multiple Resources**:
  - **Static** (includes): `memory://briefing`, `memory://instructions`, `memory://recent`, `memory://staleness`, `memory://audit`, `memory://health`, etc.
  - **Template** (includes): `memory://agent-context/{+repo}`, `memory://briefing/{+repo}`, `memory://staleness/{project_number}`, `memory://issues/{issue_number}/entries`, `memory://prs/{pr_number}/entries`, etc.

**Listing Resources:** To discover available resources, call `ListMcpResources()` with NO parameters or with the specific server name. Note: Static resources appear in the listing; template resources require parameters and are accessed directly by URI.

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
- Test manually: `docker run --rm writenotenow/memory-journal-mcp:latest --help`
- Check data directory permissions

### Slow Startup (>10 seconds)

This shouldn't happen by default! The embedding model warms asynchronously in the background on startup so server startup stays fast (~2–3s) while avoiding cold-start latency. If it does:

- Check you're on latest version
- Check system resources (CPU/memory)

### Semantic Search Not Working

Semantic search is included by default using @huggingface/transformers. If issues occur:

- Check server logs for "Vector search manager eager initialization started in background" and "Vector search initialized successfully"
- Because the embedding model warms asynchronously in the background on startup, a search issued immediately before background warm-up completes may wait briefly for initialization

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

**MCP Clients:**

- **Listing Resources**: Call `ListMcpResources()` without specifying a server parameter, or with the client-specific server name prefix.

**Google Antigravity IDE:**

- **Server instructions**: Auto-injected via MCP protocol. The `memory://instructions` resource is available for manual reference if needed.
- **Session start**: Use the `/load-briefing` prompt. When called without arguments (and a project registry is configured), it displays an interactive `Available Projects` table and asks which project(s) to load (where the user can append `--show` to their reply to print the loaded briefing table in chat instead of silent ingestion), or accepts an optional `projects` argument (`"my-app,1"`) to read `memory://briefing/{name}` directly, falling back to `memory://briefing` when no project registry is configured.
- **Mid-thread context**: If you lose track of your workspace or project number during a long session, read `memory://agent-context/{+repo}` (alias: `memory://agent-id/{+repo}`; use bare `memory://agent-context` / `memory://agent-id` only in single-repo setups) to efficiently reorient yourself.
- **Prompts**: All workflow prompts are accessible via MCP prompts support.

---

## Next Steps

- **[Quick Start Guide](Quick-Start)** - Learn basic usage
- **[Tool Filtering](Tool-Filtering)** - Reduce token usage
- **[Configuration](Configuration)** - Customize your setup
- **[Tools Reference](Tools)** - Explore all tools
- **[Examples](Examples)** - See real-world usage patterns

---

## System Requirements

### Minimum

- **Node.js**: 24+ (recommend Node.js 26.x LTS)
- **Memory**: 512MB RAM
- **Disk**: 100MB (ML models loaded on demand)
- **OS**: Windows, macOS, Linux

### Recommended

- **Node.js**: 24+ (recommend Node.js 26.x LTS)
- **Memory**: 2GB RAM (for semantic search)
- **Disk**: 500MB (for models + data)
- **Docker**: 20.10+ (for Docker installation)

---

## Security Considerations

### npm Installation

- Installs to global npm directory
- Database stored in `./memory_journal.db` (or custom path via `--db` / `DB_PATH`)
- The first semantic-search warm-up downloads the embedding model from Hugging Face unless it is already cached. GitHub and OAuth JWKS connect only when those features are configured.

### Docker Installation

- Non-root container execution
- Minimal Node.js Alpine base
- Volume-mounted data directory
- No privileged access required
- Supply chain security with SHA-pinned images

---

**Need Help?** Open an issue on [GitHub](https://github.com/neverinfamous/memory-journal-mcp/issues).
