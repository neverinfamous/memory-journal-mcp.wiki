# 🛠️ Memory Journal MCP Server - Documentation Wiki

> [!TIP]
> **Value Proposition:** Memory Journal provides persistent, searchable project memory, eliminating AI context amnesia. By maintaining a continuous knowledge graph of your development history, it ensures every AI conversation is fully informed, saving time and preventing repeated work.

Welcome to the complete documentation for Memory Journal MCP Server!

## Key Highlights

- **Complete TypeScript Rewrite** - Native SQLite via better-sqlite3, zero WASM dependencies
- **Expansive MCP Tool Suite** with intelligent configurable filtering
- **Code Mode** — Execute multi-step workflows in a hardened `worker_threads` + `vm.createContext` sandbox via the `mj.*` API, featuring a pre-warmed worker pool, frozen prototypes, RPC allowlisting, and a 100KB egress boundary with auto-compaction.
- **Dynamic Context Management** - Zero-waste adaptive session briefings (`Assurance` audit-driven trust rollups, conditional blockers, `Decision conflicts:`, stale anchors, dirty-file decision overlap, and `History-Impact` velocity) plus automatic history recall and entry creation
- **GitHub Integration** - Issues, PRs, CI/CD, Kanban boards, and Milestones CRUD
- **Dynamic Project Routing** - Seamlessly switch contexts across multiple repositories using a single server instance. Dynamic registration (`memory-journal-mcp project create` or `mj.admin.registerProject`) is primary, and `PROJECT_REGISTRY` is still accepted.
- **Multi-Tenancy** - Isolate data and contexts via `--default-workspace-id` or `DEFAULT_WORKSPACE_ID` (workspace auto-resolution runs automatically when `workspace_id` is omitted; explicit `workspace_id: 'default'` is preserved)
- **GitHub Commander** - Native MCP prompts for PR review, triage, and audits
- **Backup & Restore Tools** - `backup_journal`, `list_backups`, `restore_backup`, `cleanup_backups`
- **Semantic Search & Embeddings** - ML-powered similarity with swappable embedding models (`--embedding-model`)
- **Auto-Prune Lifecycle Management** - Automated archiving and soft-deletion based on age and importance score
- **Database Encryption** - At-rest encryption via SQLCipher (`MJ_DB_ENCRYPTION_KEY` / `DB_ENCRYPTION_KEY`)
- **OAuth 2.1 Support** - Built-in secure authentication for HTTP transport deployments
- **Cognitive Automations (CMS)** - Client-driven digests, pruning, and CLI maintenance (`admin`)
- **Structured Error Handling** — Every tool handler returns deterministic `{ success: false, error, code, category, suggestion, recoverable }` payloads via `formatHandlerError()`—never throwing raw MCP exceptions—empowering AI agents with actionable self-healing suggestions.
- **[Full Changelog →](https://github.com/neverinfamous/memory-journal-mcp/blob/main/CHANGELOG.md)**

**Installation** (Node.js 24+, recommend Node.js 26.x LTS):

```bash
npm install -g memory-journal-mcp
```

## 🚀 Quick Navigation

### Getting Started

- **[Quick Start](Quick-Start)** - Get up and running in about 5 minutes
- **[Installation](Installation)** - npm, Docker, and source installation
- **[Configuration](Configuration)** - Database paths, security, environment variables
- **[CLI Reference](CLI)** - Command-line interface and subcommands
- **[HTTP Transport](HTTP-Transport)** - Dual-transport SSE/HTTP compliance
- **[Tool Filtering](Tool-Filtering)** - Expose only the tool groups you need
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

- **[Git Integration](Git-Integration)** - Auto-context capture, audit-driven dynamic trust, anchor staleness, and CI/CD status

- **[GitHub Projects](GitHub-Projects-Integration)** - Issue and project management

### AI Integration

- **[Resources Guide](Resources)** - Multiple MCP resources
- **[Prompts Guide](Prompts)** - Multiple interactive MCP prompts
- **[Agent Skills](Skills)** - Three bundled SEP-2640 skills (`memory-journal-mcp`, `opentelemetry`, and `datadog` with nested `dd-*` skills) and custom user skills
- **[Automations](Automations)** - Nightly CMS consolidation (`CMS-02`), REM self-healing supervisor (`CMS-04`), optional host stages (including `CMS-11` friction triage), and cross-client scheduling
- **[Session Briefings](Session-Briefings)** - Live session-start snapshot: rows, graph pivots, stale-anchor signals, and tuning
- **[Repo Maps](Repo-Maps)** - Live file tree with git recency, SQLite entry anchors, curated/header labels, and code-map discovery
- **[Session Summaries](Session-Summaries)** - The flagship feature for context continuity
- **[Audit-Driven Trust](Audit-Driven-Trust)** - Dynamic 0.00–1.00 assurance ledger, Git SHA-ancestry decay, and auto-computed commit confidence
- **[Examples & Tutorials](Examples)** - Real-world usage patterns

### Enterprise & Architecture

- **[Architecture](Architecture)** - System design and implementation
- **[Observability](Observability)** - Prometheus `/metrics`, Grafana, Loki, Datadog, and MCP metric resources
- **[Audit Trail](Audit-Trail)** - JSONL audit logging, `memory://audit`, `search_audit_log`, and log shipping
- **[Maintenance & Optimization](Maintenance-and-Optimization)** - Database tuning, pruning, and lifecycle management
- **[Deployment](Deployment)** - CI/CD pipeline and release architecture
- **[Database Schema](Schema)** - Tables, relationships, and indexes
- **[Team Collaboration](Team-Collaboration)** - Separate team database with RBAC

### Release Notes & Changelog

- **[Changelog](https://github.com/neverinfamous/memory-journal-mcp/blob/main/CHANGELOG.md)** - Complete version history and release notes

---

## ✨ What is Memory Journal?

Memory Journal is a **project context management system** designed to solve the fragmented AI context problem in large-scale development. When working with AI assistance across multiple threads and sessions, context is constantly lost. Memory Journal maintains a persistent, searchable knowledge graph of your project work, decisions, and progress - ensuring every AI conversation has access to your complete development history.

**At its core, Memory Journal acts as:** Long-term memory for AI-assisted development, bridging the gap between disconnected threads and enabling context continuity across your entire project lifecycle.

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

**🎯 Multiple MCP Prompts:**

Includes workflows for adversarial audits, GitHub Commander, and entry management.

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

Pages include code examples and operational notes.

---

## 🔗 External Resources

- **[📰 Release Article](https://adamic.tech/articles/memory-journal-mcp-server)** - Modular architecture, team collaboration
- **[📋 Complete Changelog](https://github.com/neverinfamous/memory-journal-mcp/blob/main/CHANGELOG.md)** - Full version history
- **[GitHub Repository](https://github.com/neverinfamous/memory-journal-mcp)** - Source code
- **[Docker Hub](https://hub.docker.com/r/writenotenow/memory-journal-mcp)** - Container images
- **[npm Package](https://www.npmjs.com/package/memory-journal-mcp)** - Node.js package
- **[MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.neverinfamous/memory-journal-mcp)** - Official listing
- **[AI Documentation Search](https://search.adamic.tech)** - Search all tools across all MCP servers
- **[Issues & Support](https://github.com/neverinfamous/memory-journal-mcp/issues)** - Bug reports

---

## 🚀 Getting Started

Ready to begin? Start with the **[Installation Guide](Installation)** or jump straight to the **[Quick Start Guide](Quick-Start)**!

**Questions?** Check out the **[Examples](Examples)** page for common patterns and use cases.
