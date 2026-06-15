# 🛠️ Memory Journal MCP Server - Documentation Wiki

Welcome to the complete documentation for Memory Journal MCP Server!

### Key Highlights

- **Complete TypeScript Rewrite** - Native SQLite via better-sqlite3, zero WASM dependencies
- **100 MCP Tools** in 10 groups with configurable filtering
- **Code Mode** — execute multi-step operations in a secure sandbox via `mj.*` API (up to 90% token savings)
- **Dynamic Context Management** - AI agents automatically query history and create entries
- **GitHub Integration** - Issues, PRs, CI/CD, Kanban boards, and Milestones CRUD
- **Dynamic Project Routing** - Seamlessly switch contexts across multiple repositories using a single server instance via `PROJECT_REGISTRY`
- **GitHub Commander** - Shipped workflow skills for PR review, triage, and audits
- **Backup & Restore Tools** - `backup_journal`, `list_backups`, `restore_backup`, `cleanup_backups`
- **Semantic Search & Embeddings** - ML-powered similarity with swappable embedding models (`--embedding-model`)
- **Auto-Prune Lifecycle Management** - Automated archiving and soft-deletion based on age and importance score
- **Database Encryption** - At-rest encryption via SQLCipher (`DB_ENCRYPTION_KEY`)
- **Scheduled Digests & Reports** - Automated webhook delivery of metrics and summaries
- **Deterministic Error Handling** - Every tool returns structured `{success, error, code, category, suggestion, recoverable}` responses — no raw exceptions
- **[Full Changelog →](https://github.com/neverinfamous/memory-journal-mcp/blob/main/CHANGELOG.md)**

**Installation** (Node.js 24+):

```bash
npm install -g memory-journal-mcp
```

## 🚀 Quick Navigation

### Getting Started

- **[Installation](Installation)** - npm, Docker, and source installation
- **[Quick Start Guide](Quick-Start)** - Get up and running in 2 minutes
- **[Configuration](Configuration)** - Database paths, security, environment variables

### Features & Usage

- **[Tools Reference](Tools)** - Complete guide to all 100 MCP tools
- **[Code Mode](Code-Mode)** 🌟 - Sandboxed JavaScript execution with `mj.*` API (up to 90% token savings)
- **[Prompts Guide](Prompts)** - 19 interactive workflow prompts (including PR workflows, CI/CD failure analysis, flag triage, and session acknowledgment)
- **[Resources Guide](Resources)** - 57 MCP resources (51 core: 33 static + 18 template, plus 6 aliases, including dynamic session briefings, team resources, health, GitHub status, Insights, Milestones, Kanban, GitHub Actions, rules, workflows, skills, help, flags, latency percentiles)
- **[Relationship Visualization](Visualization)** - Generate Mermaid graphs
- **[Search Guide](Search)** - Full-text, date range, and semantic search
- **[Examples & Tutorials](Examples)** - Real-world usage patterns

### Technical Documentation

- **[Architecture](Architecture)** - System design and implementation
- **[Database Schema](Schema)** - Tables, relationships, and indexes
- **[Performance](Performance)** - Optimization and best practices
- **[Security](https://github.com/neverinfamous/memory-journal-mcp/blob/main/SECURITY.md)** - Input validation, database security, Docker hardening

### Advanced Topics

- **[Code Mode](Code-Mode)** - Sandboxed code execution for maximum token efficiency
- **[Tool Filtering](Tool-Filtering)** - Reduce token usage by up to 90% (v2.2.0)
- **[Git Integration](Git-Integration)** - Auto-context capture
- **[Copilot Integration](Copilot-Integration)** - Cross-agent memory bridge between IDE agents and GitHub Copilot
- **[GitHub Projects Integration](GitHub-Projects-Integration)** - v1.2.0 foundation
- **[Advanced GitHub Projects](Advanced-Projects)** - Cross-project analytics & tracking
- **[Organization Support](Organization-Support)** - Team collaboration
- **[Team Collaboration](Team-Collaboration)** - Separate team database with author attribution

- **[GitHub Actions](Git-Integration#github-actions)** - CI status in context bundle (v2.1.0)
- **[Semantic Search](Semantic-Search)** - ML-powered similarity (included by default in v3.0.0)
- **[Entry Relationships](Relationships)** - Building knowledge graphs
- **[Data Export & IO](IO)** - JSON and Markdown formats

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

**🛠️ 100 MCP Tools**

- Complete CRUD operations
- Triple search system (full-text + date + semantic)
- Entry relationships and visualization
- Analytics and goal tracking
- **Backup & Restore** (v3.0.0)
- **GitHub Projects v2 Kanban** (v3.0.0+)
- **GitHub Issue Lifecycle Tools**
- **GitHub Milestones CRUD**
- Cross-project insights
- **Repository insights** (stars, traffic, referrers)
- Data export & import (JSON/Markdown, External Import for Notion/Obsidian/Logseq)
- **Team Collaboration** (44 tools — team CRUD, admin, analytics, vector, insights, relationships, IO, backup, Hush Protocol flags, RBAC, member management, and author aliases)
- **Cross-Team Search** - Seamlessly discover knowledge across multiple team databases
- **Agent Skills** (Shipped `github-commander` workflows via `memory://skills`)

**🎯 19 Workflow Prompts**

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
- Flag triage dashboard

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
