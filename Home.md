# 🛠️ Memory Journal MCP Server - Documentation Wiki

> [!TIP]
> **Value Proposition:** Memory Journal provides persistent, searchable project memory, eliminating AI context amnesia. By maintaining a continuous knowledge graph of your development history, it ensures every AI conversation is fully informed, saving time and preventing repeated work.

Welcome to the complete documentation for Memory Journal MCP Server!

### Key Highlights

- **Complete TypeScript Rewrite** - Native SQLite via better-sqlite3, zero WASM dependencies
- **Comprehensive MCP Tool Suite** in multiple groups with configurable filtering
- **Code Mode** — execute multi-step operations in a secure sandbox (using `worker_threads` context) via `mj.*` API (up to 90% token savings, includes `setTimeout`, `sleep` support, alias fallbacks for new batch tools to prevent hallucinations, and `source` alias for `code`)
- **Dynamic Context Management** - AI agents automatically query history and create entries
- **GitHub Integration** - Issues, PRs, CI/CD, Kanban boards, and Milestones CRUD
- **Dynamic Project Routing** - Seamlessly switch contexts across multiple repositories using a single server instance via `PROJECT_REGISTRY`
- **Multi-Tenancy** - Isolate data and contexts via `--default-workspace-id` or `DEFAULT_WORKSPACE_ID`
- **GitHub Commander** - Shipped workflow skills for PR review, triage, and audits
- **Backup & Restore Tools** - `backup_journal`, `list_backups`, `restore_backup`, `cleanup_backups`
- **Semantic Search & Embeddings** - ML-powered similarity with swappable embedding models (`--embedding-model`)
- **Auto-Prune Lifecycle Management** - Automated archiving and soft-deletion based on age and importance score
- **Database Encryption** - At-rest encryption via SQLCipher (`DB_ENCRYPTION_KEY`)
- **OAuth 2.1 Support** - Built-in secure authentication for HTTP transport deployments
- **Scheduled Digests & Reports** - Automated webhook delivery of metrics and summaries
- **Strict Error Handling** - Handlers throw standard `@modelcontextprotocol/sdk/types.js` `McpError` exceptions with exact JSON-RPC codes (e.g., `-32602` for InvalidParams) — no custom structured error responses.
- **[Full Changelog →](https://github.com/neverinfamous/memory-journal-mcp/blob/main/CHANGELOG.md)**

**Installation** (Node.js 24+, recommend Node.js 26.x LTS):

```bash
npm install -g memory-journal-mcp
```

## 🚀 Quick Navigation

### Getting Started

- **[Quick Start](Quick-Start)** - Get up and running in 2 minutes
- **[Installation](Installation)** - npm, Docker, and source installation
- **[Configuration](Configuration)** - Database paths, security, environment variables
- **[HTTP Transport](HTTP-Transport)** - Dual-transport SSE/HTTP compliance
- **[Tool Filtering](Tool-Filtering)** - Reduce token usage by up to 90%
- **[Code Mode](Code-Mode)** 🌟 - Sandboxed JavaScript execution with `mj.*` API
- **[Tools Reference](Tools)** - Complete guide to the comprehensive MCP Tool Suite
- **[Performance](Performance)** - Optimization and best practices
- **[Capacity Planning](Capacity-Planning)** - Database size and scaling

### Core Features

- **[Search Guide](Search)** - Full-text, date range, and semantic search
- **[Semantic Search](Semantic-Search)** - ML-powered similarity (included by default)
- **[Data Export & IO](IO)** - JSON and Markdown formats
- **[Markdown Interoperability](Markdown-Interoperability)** - Two-way sync with local markdown

### Knowledge Graph

- **[Entry Relationships](Relationships)** - Building knowledge graphs
- **[Visualization](Visualization)** - Generate Mermaid graphs

### GitHub Integration

- **[Git Integration](Git-Integration)** - Auto-context capture and CI/CD status

- **[GitHub Projects](GitHub-Projects-Integration)** - Issue and project management



### AI Integration

- **[Resources Guide](Resources)** - Multiple MCP resources
- **[Prompts Guide](Prompts)** - Multiple interactive MCP prompts
- **[Session Summaries](Session-Summaries)** - The killer feature for context continuity
- **[Examples & Tutorials](Examples)** - Real-world usage patterns
- **[Agent Workflows](Workflows)** - Shipped GitHub Commander workflows (now native MCP prompts)

### Enterprise & Architecture

- **[Architecture](Architecture)** - System design and implementation
- **[Database Schema](Schema)** - Tables, relationships, and indexes
- **[Team Collaboration](Team-Collaboration)** - Separate team database with RBAC

### Release Notes & Changelog

- **[Changelog](https://github.com/neverinfamous/memory-journal-mcp/blob/main/CHANGELOG.md)** - Complete version history and release notes

---

## ✨ What is Memory Journal?

Memory Journal is a **project context management system** designed to solve the fragmented AI context problem in large-scale development. When working with AI assistance across multiple threads and sessions, context is constantly lost. Memory Journal maintains a persistent, searchable knowledge graph of your project work, decisions, and progress - ensuring every AI conversation has access to your complete development history.

**Think of it as:** Long-term memory for AI-assisted development, bridging the gap between disconnected threads and enabling context continuity across your entire project lifecycle.

### Key Features

**🧠 Dynamic Context Management**

- Built-in behavioral guidance teaches AI agents when to query project history
- Automatic triggers for creating entries at the right moments
- Proactive knowledge graph building through relationship suggestions

**🛠️ Comprehensive MCP Tool Suite**

- Complete CRUD operations
- Triple search system (full-text + date + semantic)
- Entry relationships and visualization
- Analytics and goal tracking
- **Backup & Restore**
- **GitHub Projects v2 Kanban**
- **GitHub Issue Lifecycle Tools**
- **GitHub Milestones CRUD**
- **Batch Operations** for core and team databases
- **Git Mining Tools** for comprehensive history analysis
- **Repository insights** (stars, traffic, referrers)
- Data export & import (JSON/Markdown, External Import for Notion/Obsidian/Logseq)
- **Team Collaboration** (team CRUD, admin, analytics, vector, insights, relationships, IO, backup, RBAC, member management, and author aliases)
- **Cross-Team Search** - Seamlessly discover knowledge across multiple team databases
- **Agent Workflows** (Shipped `github-commander` workflows now available as native MCP prompts)

**🎯 Multiple MCP prompts**

- mcp-heal
- verify-work
- Daily standups
- Sprint retrospectives
- Weekly digests
- Period analysis
- Goal tracking
- Context bundles
- Project status summaries
- Milestone tracking
- PR summary with journal activity
- Code review preparation
- PR retrospective analysis
- Team session summary

**🔗 Entry Relationships**

- Link entries with typed relationships
- Generate visual Mermaid graphs
- Track how ideas evolve
- Build knowledge graphs

**📊 Comprehensive Analytics**

- Entry statistics by type
- Tag usage tracking
- Activity patterns (day/week/month)
- Significant milestone tracking

**🔍 Triple Search System**

1. **Full-text** - SQLite FTS5 search with BM25 ranking and highlighting
2. **Date range** - Time-based filtering with tags
3. **Semantic** - @huggingface/transformers vector similarity (included by default)

---

## 🎯 Common Use Cases

### AI-Assisted Development (Primary Use Case)

- **Context Continuity** - Provide AI with complete project history across threads
- **Decision Recall** - Query past architectural decisions and their rationale
- **Pattern Recognition** - Find similar problems and solutions from earlier work
- **Progress Tracking** - Show AI your project timeline and current status

### Development Teams & Project Management

- **Thread Handoffs** - Transfer context between team members working with AI
- **Sprint Planning** - Generate comprehensive project status from accumulated history
- **Milestone Tracking** - Monitor progress across fragmented work sessions
- **Knowledge Retention** - Build institutional memory as team composition changes

### Solo Developers

- **Context Recovery** - Resume work after breaks with full project context
- **Architecture Documentation** - Maintain living record of technical decisions
- **Progress Visualization** - See how implementations evolve from initial designs
- **Debugging History** - Track what you've tried when troubleshooting

### Cross-Project Work

- **Multi-Project Context** - Maintain separate knowledge graphs per project
- **Pattern Transfer** - Find solutions from one project applicable to another
- **Time Allocation** - Analyze where development effort is concentrated
- **Team Coordination** - Share project context across organizational boundaries

---

## 📚 Documentation Structure

This wiki is organized into logical sections:

1. **Getting Started** - Installation and configuration
2. **Core Features** - Tools, prompts, and search
3. **Advanced Features** - Relationships, visualization, analytics
4. **Technical Details** - Architecture, schema, performance
5. **Examples** - Real-world usage patterns

Each page includes code examples, screenshots, and best practices.

---

## 🔗 External Resources

- **[📰 v2.0.0 Release Article](https://adamic.tech/articles/memory-journal-mcp-server)** - Modular architecture, team collaboration
- **[📋 Complete Changelog](https://github.com/neverinfamous/memory-journal-mcp/blob/main/CHANGELOG.md)** - Full version history
- **[GitHub Repository](https://github.com/neverinfamous/memory-journal-mcp)** - Source code
- **[Docker Hub](https://hub.docker.com/r/writenotenow/memory-journal-mcp)** - Container images
- **[npm Package](https://www.npmjs.com/package/memory-journal-mcp)** - Node.js package
- **[MCP Registry](https://registry.modelcontextprotocol.io/)** - Official listing
- **[AI Documentation Search](https://search.adamic.tech)** - Search all tools across all MCP servers
- **[Issues & Support](https://github.com/neverinfamous/memory-journal-mcp/issues)** - Bug reports

---

## 🚀 Getting Started

Ready to begin? Start with the **[Installation Guide](Installation)** or jump straight to the **[Quick Start Guide](Quick-Start)**!

**Questions?** Check out the **[Examples](Examples)** page for common patterns and use cases.
