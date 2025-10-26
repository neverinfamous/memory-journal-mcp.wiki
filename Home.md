# 🛠️ Memory Journal MCP Server - Documentation Wiki

Welcome to the complete documentation for Memory Journal MCP Server v1.2.1!

## 🚀 Quick Navigation

### Getting Started
- **[Installation](Installation)** - PyPI, Docker, and source installation
- **[Quick Start Guide](Quick-Start)** - Get up and running in 2 minutes
- **[Configuration](Configuration)** - Database paths, security, environment variables

### Features & Usage
- **[Tools Reference](Tools)** - Complete guide to all 16 MCP tools
- **[Prompts Guide](Prompts)** - 10 interactive workflow prompts
- **[Relationship Visualization](Visualization)** - Generate Mermaid graphs
- **[Search Guide](Search)** - FTS5, date range, and semantic search
- **[Examples & Tutorials](Examples)** - Real-world usage patterns

### Technical Documentation
- **[Architecture](Architecture)** - System design and implementation
- **[Database Schema](Schema)** - Tables, relationships, and indexes
- **[Performance](Performance)** - Optimization and best practices
- **[Security](Security)** - Input validation, WAL mode, Docker hardening

### Advanced Topics
- **[Git Integration](Git-Integration)** - Auto-context capture
- **[GitHub Projects Integration](GitHub-Projects-Integration)** - Phase 1 foundation
- **[Phase 2: Advanced Projects](Phase-2-Advanced-Projects)** - Analytics & tracking
- **[Phase 3: Organization Support](Phase-3-Organization-Support)** - Team collaboration (NEW)
- **[Semantic Search](Semantic-Search)** - ML-powered similarity
- **[Entry Relationships](Relationships)** - Building knowledge graphs
- **[Data Export](Export)** - JSON and Markdown formats

---

## ✨ What is Memory Journal?

Memory Journal is an MCP server that captures your development work as structured journal entries with automatic project context. Think of it as a scrapbook for your projects that understands Git, GitHub issues, and the relationships between your work.

### Key Features

**🛠️ 16 MCP Tools**
- Complete CRUD operations
- Triple search system (FTS5 + date + semantic)
- Entry relationships and visualization
- Analytics and goal tracking
- Cross-project insights (NEW in v1.2.0)
- Data export (JSON/Markdown)

**🎯 10 Workflow Prompts**
- Daily standups
- Sprint retrospectives
- Weekly digests
- Period analysis
- Goal tracking
- Context bundles
- Project status summaries (NEW in v1.2.0)
- Milestone tracking (NEW in v1.2.0)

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
1. **Full-text** - SQLite FTS5 with highlighting
2. **Date range** - Time-based filtering with tags
3. **Semantic** - FAISS vector similarity

---

## 🎯 Common Use Cases

### Daily Development Work
- Log technical achievements and breakthroughs
- Track bug fixes and debugging sessions
- Document architecture decisions
- Capture "aha!" moments

### Team Collaboration
- Prepare daily standups from recent entries
- Generate sprint retrospectives
- Share context bundles with teammates
- Track project milestones

### Personal Growth
- Reflect on learning and growth
- Track career milestones
- Document thought processes
- Build a knowledge base

### Project Management
- Link related work items
- Visualize project dependencies
- Track goal progress
- Generate weekly summaries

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

- **[📰 v1.1.2 Release Article](https://adamic.tech/articles/2025-10-04-memory-journal-mcp-v1-1-2)** - Knowledge graphs, performance optimizations, and relationship mapping
- **[GitHub Repository](https://github.com/neverinfamous/memory-journal-mcp)** - Source code
- **[Docker Hub](https://hub.docker.com/r/writenotenow/memory-journal-mcp)** - Container images
- **[PyPI Package](https://pypi.org/project/memory-journal-mcp/)** - Python package
- **[MCP Registry](https://registry.modelcontextprotocol.io/)** - Official listing
- **[AI Documentation Search](https://search.adamic.tech)** - Search all 151 tools across all MCP servers
- **[Issues & Support](https://github.com/neverinfamous/memory-journal-mcp/issues)** - Bug reports

---

## 🚀 Getting Started

Ready to begin? Start with the **[Installation Guide](Installation)** or jump straight to the **[Quick Start Guide](Quick-Start)**!

**Questions?** Check out the **[Examples](Examples)** page for common patterns and use cases.
