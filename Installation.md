# Installation Guide

Complete installation instructions for Memory Journal MCP Server v2.2.0 - Project context management for AI-assisted development.

**✨ New in v2.2.0**: [Tool Filtering](Tool-Filtering) - Reduce token usage by up to 69% by disabling unused tools.

## Prerequisites

- **MCP Client**: Cursor IDE, Claude Desktop, or any MCP-compatible client
- **Python 3.10+** (for PyPI installation)
- **Docker** (for Docker installation)

## Why Install Memory Journal?

If you're working on large projects with AI assistance, you're likely experiencing:
- **Thread amnesia** - Each AI conversation starts from scratch
- **Lost decisions** - Architecture choices scattered across disconnected threads
- **Repeated work** - AI suggests solutions you've already tried

Memory Journal solves this by providing **persistent project memory** that makes every AI conversation informed by your complete development history.

---

## ⚡ **Install to Cursor IDE (Fastest)**

### **One-Click Installation**

Click the button below to install directly into Cursor:

[![Install to Cursor](https://img.shields.io/badge/Install%20to%20Cursor-Click%20Here-blue?style=for-the-badge)](cursor://anysphere.cursor-deeplink/mcp/install?name=Memory%20Journal%20MCP&config=eyJtZW1vcnktam91cm5hbCI6eyJhcmdzIjpbInJ1biIsIi0tcm0iLCItaSIsIi12IiwiLi9kYXRhOi9hcHAvZGF0YSIsIndyaXRlbm90ZW5vdy9tZW1vcnktam91cm5hbC1tY3A6bGF0ZXN0IiwicHl0aG9uIiwic3JjL3NlcnZlci5weSJdLCJjb21tYW5kIjoiZG9ja2VyIn19)

Or copy this deep link and paste into your browser:
```
cursor://anysphere.cursor-deeplink/mcp/install?name=Memory%20Journal%20MCP&config=eyJtZW1vcnktam91cm5hbCI6eyJhcmdzIjpbInJ1biIsIi0tcm0iLCItaSIsIi12IiwiLi9kYXRhOi9hcHAvZGF0YSIsIndyaXRlbm90ZW5vdy9tZW1vcnktam91cm5hbC1tY3A6bGF0ZXN0IiwicHl0aG9uIiwic3JjL3NlcnZlci5weSJdLCJjb21tYW5kIjoiZG9ja2VyIn19
```

**Requirements:**
- ✅ Docker installed and running
- ✅ ~500MB disk space available

**What happens:**
1. Cursor prompts you to install the server
2. Automatically configures the Docker setup
3. Creates a `./data` directory for your journal database
4. Restarts Cursor and connects to Memory Journal

---

## Option 1: PyPI Package (Recommended for Simplicity)

The fastest way to get started. Installs directly from PyPI.

### Installation Steps

**1. Install the Package**

```bash
pip install memory-journal-mcp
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
test_simple({ message: "Hello Memory Journal!" })
```

### Optional: Semantic Search

For ML-powered semantic search capabilities:

```bash
pip install sentence-transformers faiss-cpu
```

Note: This adds ~500MB of dependencies. The server works perfectly without them.

---

## Option 2: Docker (Recommended for Full Features)

Single optimized Alpine-based image (225MB) with all features included.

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
        "run", "--rm", "-i",
        "-v", "./data:/app/data",
        "writenotenow/memory-journal-mcp:latest",
        "python", "src/server.py"
      ]
    }
  }
}
```

**4. Restart Your Client**

Restart Cursor or your MCP client.

**5. Verify Installation**

The server should start in ~2-3 seconds and show 16 tools, 14 prompts, and 8 resources.

### Docker Configuration Options

**Custom database path:**
```json
{
  "command": "docker",
  "args": [
    "run", "--rm", "-i",
    "-v", "/path/to/your/data:/app/data",
    "-e", "DB_PATH=/app/data/custom.db",
    "writenotenow/memory-journal-mcp:latest",
    "python", "src/server.py"
  ]
}
```

**Enable debug logging:**
```json
{
  "args": [
    "run", "--rm", "-i",
    "-v", "./data:/app/data",
    "-e", "DEBUG=true",
    "writenotenow/memory-journal-mcp:latest",
    "python", "src/server.py"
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
pip install -r requirements.txt
```

**3. Optional: Install Semantic Search**

```bash
pip install sentence-transformers faiss-cpu
```

**4. Configure Your MCP Client**

Add to your `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "memory-journal-mcp": {
      "command": "python",
      "args": ["/full/path/to/memory-journal-mcp/src/server.py"]
    }
  }
}
```

**5. Restart Your Client**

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
  content: "Testing Memory Journal installation"
})
```

You should see: `✅ Minimal entry created #1`

### Check Available Tools

The server should provide:
- **16 Tools**: create_entry, search_entries, semantic_search, link_entries, etc.
- **14 Prompts**: get-context-bundle, prepare-standup, project-status-summary, pr-summary, code-review-prep, pr-retrospective, actions-failure-digest, etc.
- **13 Resources**: memory://recent, memory://significant, memory://graph/recent, memory://team/recent, memory://projects/{number}/timeline, memory://issues/{issue_number}/entries, memory://prs/{pr_number}/entries, memory://prs/{pr_number}/timeline, memory://graph/actions, memory://actions/recent, memory://actions/workflows/{name}/timeline, memory://actions/branches/{branch}/timeline, memory://actions/commits/{sha}/timeline

**Listing Resources:** To discover available resources, always call `list_mcp_resources()` with NO parameters first. MCP clients may prefix server names (e.g., Cursor adds `user-`), so use the exact identifier from the output.

---

## Troubleshooting

### Server Won't Start

**PyPI Installation:**
- Check Python version: `python --version` (need 3.10+)
- Reinstall: `pip uninstall memory-journal-mcp && pip install memory-journal-mcp`
- Check logs in your MCP client

**Docker Installation:**
- Verify Docker is running: `docker ps`
- Check image exists: `docker images | grep memory-journal`
- Test manually: `docker run --rm writenotenow/memory-journal-mcp:latest python src/server.py`
- Check data directory permissions

### Slow Startup (>10 seconds)

This shouldn't happen in v2.1.0! If it does:
- Check you're on latest version (v2.1.0+)
- For PyPI: Try Docker image instead
- Check system resources (CPU/memory)

### Semantic Search Not Working

If `semantic_search` tool is missing:
- For PyPI: Install optional dependencies
  ```bash
  pip install sentence-transformers faiss-cpu
  ```
- For Docker: Semantic search is included by default
- Check server logs for "Vector search capabilities available"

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

---

## Next Steps

- **[Quick Start Guide](Quick-Start)** - Learn basic usage
- **[Tool Filtering](Tool-Filtering)** - Reduce token usage by up to 69%
- **[Configuration](Configuration)** - Customize your setup
- **[Tools Reference](Tools)** - Explore all 16 tools
- **[Examples](Examples)** - See real-world usage patterns

---

## System Requirements

### Minimum
- **Python**: 3.10+
- **Memory**: 512MB RAM
- **Disk**: 100MB (without semantic search) or 1GB (with semantic search)
- **OS**: Windows, macOS, Linux

### Recommended
- **Python**: 3.11+
- **Memory**: 2GB RAM (for semantic search)
- **Disk**: 2GB (for models + data)
- **Docker**: 20.10+ (for Docker installation)

---

## Security Considerations

### PyPI Installation
- Installs to user's Python environment
- Database stored in package directory or custom path
- No network access required after installation

### Docker Installation
- Non-root container execution
- Minimal Alpine Linux base
- Volume-mounted data directory
- No privileged access required
- Supply chain security with SHA-pinned images

---

**Need Help?** Open an issue on [GitHub](https://github.com/neverinfamous/memory-journal-mcp/issues).


