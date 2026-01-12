# Architecture

System design and implementation details for Memory Journal MCP Server - A project context management system for AI-assisted development.

---

## System Overview

Memory Journal is an MCP (Model Context Protocol) server designed to solve the **fragmented AI context problem**. It provides persistent project memory through structured entries, knowledge graph relationships, and intelligent search - enabling AI to access complete development history across disconnected threads.

**Key Components:**
- **MCP Server** - stdio protocol for AI client integration
- **Modular Architecture** - 30 focused modules (v2.0.0)
- **SQLite Database** - Persistent storage with FTS5 full-text search
- **Knowledge Graph** - Entry relationships tracking decision evolution
- **Git/GitHub Integration** - Automatic context capture from version control
- **Optional ML Search** - Semantic similarity for concept-based queries

**Architecture Highlight:**
- **v2.0.0 Refactoring** - The server was refactored from a 4093-line monolithic file into 30 focused modules (~150-300 lines each) for improved maintainability, testability, and modularity

---

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────┐
│                    MCP Client                            │
│              (Cursor, Claude Desktop, etc.)             │
└─────────────────┬───────────────────────────────────────┘
                  │ stdio (JSON-RPC)
                  ▼
┌─────────────────────────────────────────────────────────────┐
│              Memory Journal Server (v2.0)                    │
│  ┌────────────────────────────────────────────────────┐     │
│  │         MCP Protocol Layer (server.py)              │     │
│  │  • Decorators: @server.list_tools(), etc.          │     │
│  │  • Dispatchers route to handler registries         │     │
│  └──────────┬─────────────────────────────────────────┘     │
│             │                                                 │
│  ┌──────────▼──────────────────────────────────────────┐    │
│  │        Handler Layer (handlers/)                     │    │
│  │  ┌─────────┐  ┌─────────┐  ┌──────────────────┐   │    │
│  │  │Resources│  │  Tools  │  │     Prompts      │   │    │
│  │  │ (list,  │  │ (16     │  │    (10 workflow  │   │    │
│  │  │  read)  │  │  tools) │  │     prompts)     │   │    │
│  │  └─────────┘  └─────────┘  └──────────────────┘   │    │
│  └─────────┬─────────────────────────────────────────┘     │
│            │                                                 │
│  ┌─────────▼───────────┐  ┌─────────────┐  ┌───────────┐  │
│  │  Database Layer     │  │   GitHub    │  │  Vector   │  │
│  │  • MemoryJournalDB  │  │ Integration │  │  Search   │  │
│  │  • Operations       │  │  • API      │  │  Manager  │  │
│  │  • Context Manager  │  │  • Cache    │  │  • FAISS  │  │
│  └─────────┬───────────┘  └──────┬──────┘  └─────┬─────┘  │
│            │                      │                │         │
└────────────┼──────────────────────┼────────────────┼─────────┘
             │                      │                │
             ▼                      ▼                ▼
    ┌─────────────────┐   ┌──────────────┐  ┌──────────────┐
    │SQLite Database  │   │ GitHub API   │  │  ML Models   │
    │ • WAL mode      │   │ • GraphQL v2 │  │• Transformers│
    │ • FTS5 index    │   │ • gh CLI     │  │• vectra      │
    │ • Relationships │   │ • Kanban     │  │(lazy loaded) │
    └─────────────────┘   └──────────────┘  └──────────────┘
```

---

## Modular Architecture (v2.0.0)

Memory Journal v2.0.0 features a completely refactored, modular architecture:

### Module Organization

```
src/ (30 Python files, ~4500 total lines)
├── server.py (175 lines)          # Entry point & MCP dispatchers
├── constants.py                    # Configuration & constants
├── utils.py                        # Utility functions
├── exceptions.py                   # Custom exception classes
├── vector_search.py                # ML/FAISS integration
├── database/                       # Database layer (3 files)
│   ├── base.py                    # MemoryJournalDB class
│   ├── operations.py              # Helper operations
│   └── context.py                 # Git/GitHub context
├── github/                         # GitHub integration (4 files)
│   ├── integration.py             # Main integration class
│   ├── cache.py                   # API caching
│   ├── api.py                     # API operations
│   └── graphql.py                 # GraphQL queries (Projects v2)
└── handlers/                       # MCP handlers (20 files)
    ├── resources.py               # Resource handlers
    ├── tools/                     # Tool handlers (6 files)
    │   ├── registry.py            # Tool dispatcher
    │   ├── entries.py             # Entry CRUD
    │   ├── search.py              # Search operations
    │   ├── analytics.py           # Statistics
    │   ├── relationships.py       # Relationships
    │   └── export.py              # Export
    └── prompts/                   # Prompt handlers (4 files)
        ├── registry.py            # Prompt dispatcher
        ├── analysis.py            # Analysis prompts
        ├── discovery.py           # Discovery prompts
        └── reporting.py           # Reporting prompts
```

### Benefits

- **Maintainability**: 96% reduction in main file size (4093 → 175 lines)
- **Testability**: Each module can be tested independently
- **Reusability**: Modules can be used outside the MCP context
- **Performance**: No degradation, all async operations maintained
- **Compatibility**: 100% backward compatible with v1.x
- **Type Safety**: True Pyright strict compliance with 700+ issues fixed and zero exclusions

---

## Core Components

### 1. MCP Server Layer

**File:** `src/server.py` (175 lines)

**Responsibilities:**
- Initialize all components
- Wire up dependencies
- Register MCP protocol handlers
- Dispatch requests to handler modules

**Changed in v2.0.0**: Reduced from 4093 lines to 175 lines by extracting handlers into separate modules

**Key Functions (v2.0.0):**
```python
# MCP Protocol Decorators
@server.list_tools()
async def handle_list_tools():
    """Delegates to tools_registry.list_tools()"""
    return tools_registry.list_tools()

@server.call_tool()
async def handle_call_tool(name: str, arguments: dict):
    """Delegates to tools_registry.call_tool() which routes to handlers"""
    return await tools_registry.call_tool(name, arguments)

@server.list_resources()
async def handle_list_resources():
    """Delegates to resources.list_resources()"""
    return await resources.list_resources()

@server.read_resource()
async def handle_read_resource(uri):
    """Delegates to resources.read_resource()"""
    return await resources.read_resource(uri)

@server.list_prompts()
async def handle_list_prompts():
    """Delegates to prompts_registry.list_prompts()"""
    return prompts_registry.list_prompts()

@server.get_prompt()
async def handle_get_prompt(name: str, arguments: dict):
    """Delegates to prompts_registry.get_prompt() which routes to handlers"""
    return await prompts_registry.get_prompt(name, arguments)
```

**Dependency Injection Pattern:**
```python
def initialize_components():
    """Initialize all components and wire up dependencies"""
    # Create instances
    db = MemoryJournalDB(DB_PATH)
    github_projects = GitHubProjectsIntegration(db_connection=db)
    project_context_manager = ProjectContextManager(github_projects)
    vector_search = VectorSearchManager(db_path=DB_PATH)
    thread_pool = ThreadPoolExecutor(max_workers=4)
    
    # Pass dependencies to handler modules
    resources.initialize_resource_handlers(db, github_projects, project_context_manager)
    tools_entries.initialize_entry_handlers(db, project_context_manager, vector_search, thread_pool)
    # ... other handlers
```

---

### 2. Database Layer

**Files:** `src/database/` (3 modules)

#### `database/base.py`
**Class:** `MemoryJournalDB`

**Responsibilities:**
- Database initialization & schema setup
- Connection management & transactions
- Schema migrations (v1.0 → v1.1 → v1.2)
- Input validation & security
- Tag auto-creation (thread-safe)

**Key Methods:**
```python
class MemoryJournalDB:
    def __init__(self, db_path: str):
        """Initialize with optimal SQLite settings"""
        self.db_path = db_path
        self.init_database()
    
    def _run_migrations(self, conn):
        """Apply schema changes for version upgrades"""
        # v1.1: Add relationships, soft delete
        # v1.2: Add GitHub Projects support
    
    def get_connection(self):
        """Context manager for transactions"""
        # Returns connection with WAL mode enabled
    
    def _validate_input(self, content, entry_type, tags, significance_type):
        """Validate input for security (length limits, etc.)"""
    
    def auto_create_tags(self, tag_names: List[str]) -> List[int]:
        """Thread-safe tag creation with INSERT OR IGNORE"""
```

#### `database/operations.py`
**Helper functions** for database operations (extracted from main file)

#### `database/context.py`
**Class:** `ProjectContextManager`

**Responsibilities:**
- Git repository detection
- GitHub context gathering
- Async subprocess execution
- Project context formatting

**Key Methods:**
```python
class ProjectContextManager:
    def __init__(self, github_projects_integration):
        """Initialize with GitHub integration"""
    
    async def get_project_context(self) -> dict:
        """Gather Git + GitHub context asynchronously"""
        # Returns: repo_name, branch, commit, issues, projects
    
    def get_project_context_sync(self) -> dict:
        """Synchronous version for non-async contexts"""
```

**Connection Management:**
- Context manager for transactions
- WAL mode for concurrency
- Single connection per transaction
- Automatic rollback on error

---

### 3. Vector Search Layer

**Class:** `VectorSearchManager`

**Responsibilities:**
- Lazy ML model loading
- Generate embeddings
- FAISS index management
- Semantic similarity search

**Lazy Loading Pattern:**
```python
class VectorSearchManager:
    def __init__(self, db_path: str, model_name: str):
        self.model = None  # Not loaded yet
        self.initialized = False
    
    def _ensure_initialized(self):
        """Load model only on first use"""
        if not self.initialized:
            # Import heavy dependencies
            from sentence_transformers import SentenceTransformer
            import faiss
            
            # Load model (~15 seconds first time)
            self.model = SentenceTransformer(self.model_name)
            self.initialized = True
    
    def semantic_search(self, query: str, limit: int):
        self._ensure_initialized()  # Lazy load
        # Perform search...
```

**Performance:**
- Startup: 2-3 seconds (no ML loading)
- First semantic search: 15 seconds (model load)
- Subsequent searches: <1 second

---

### 4. GitHub Integration Layer

**Files:** `src/github/` (3 modules)

#### `github/integration.py`
**Class:** `GitHubProjectsIntegration`

**Responsibilities:**
- Token management (user & org tokens)
- Owner type detection (user vs org)
- URL parsing & validation
- Project context orchestration

**Key Methods:**
```python
class GitHubProjectsIntegration:
    def __init__(self, db_connection, github_token=None, github_org_token=None):
        """Initialize with optional tokens"""
        self.api_manager = None  # Injected later
    
    def detect_owner_type(self, owner: str) -> str:
        """Detect if owner is 'user' or 'org'"""
        # Uses cached detection (24hr TTL)
    
    def extract_project_owner_from_url(self, project_url: str) -> Optional[str]:
        """Parse GitHub Project URL to extract owner"""
```

#### `github/cache.py`
**Functions:** `get_cache()`, `set_cache()`

**Responsibilities:**
- TTL-based caching for GitHub API responses
- SQLite-backed cache storage
- Reduces API calls by 80%+

**Cache TTLs:**
- Owner type: 24 hours
- Projects list: 1 hour
- Project items: 15 minutes
- Milestones: 15 minutes
- Issues: 15 minutes
- Pull requests: 5 minutes
- Workflow runs: 5 minutes

#### `github/api.py`
**API operation functions** (used by `GitHubProjectsIntegration`)

**Key Functions:**
```python
def get_projects(integration, owner, owner_type) -> List[Dict]:
    """Fetch user/org projects via REST API or gh CLI"""

def get_project_items(integration, owner, project_number, owner_type) -> List[Dict]:
    """Fetch project items with status/priority"""

def get_repository_milestones(integration, owner, repo) -> List[Dict]:
    """Fetch repository milestones"""

def get_project_timeline(integration, owner, project_number, days=30) -> List[Dict]:
    """Generate combined journal + GitHub activity timeline"""

# GitHub Actions
def get_repo_workflow_runs(integration, owner, repo, branch=None, status=None, limit=10) -> List[Dict]:
    """Fetch workflow runs with caching and optional filters"""

def get_workflow_run_details(integration, owner, repo, run_id) -> Dict:
    """Get detailed workflow run information"""

def get_workflow_runs_for_commit(integration, owner, repo, sha) -> List[Dict]:
    """Find workflow runs for a specific commit"""

def get_workflow_runs_for_pr(integration, owner, repo, pr_number) -> List[Dict]:
    """Find workflow runs associated with a PR"""

def compute_ci_status(runs: List[Dict]) -> str:
    """Compute overall CI status from workflow runs ('passing', 'failing', 'pending', 'unknown')"""

# GitHub Actions Resources (v2.1.0)
def get_workflow_runs_by_name(integration, owner, repo, workflow_name, branch=None, limit=10) -> List[Dict]:
    """Filter runs by workflow name (case-insensitive)"""

def get_unique_workflow_names(integration, owner, repo, limit=50) -> List[str]:
    """Extract unique workflow names from recent runs"""
```

### 5. Git Integration Layer

**Location:** `src/database/context.py` (part of `ProjectContextManager`)

**Async subprocess execution:**

```python
async def get_project_context(self) -> dict:
    """Capture Git context without blocking"""
    loop = asyncio.get_event_loop()
    
    # Run Git commands in thread pool
    context = await loop.run_in_executor(
        thread_pool,
        self.get_project_context_sync
    )
    
    return {
        'repo_name': repo_name,
        'branch': branch,
        'commit': commit,
        'github_projects': {...}  # From GitHub integration
    }
```

**Benefits:**
- Non-blocking I/O
- Graceful failure
- Optional (works without Git)
- Cached GitHub API responses

---

## Data Flow

### Creating an Entry

```
User Request
    │
    ▼
MCP Tool Call (create_entry)
    │
    ▼
Async Git Context Capture ─────┐
    │                           │
    ▼                           │
Database Transaction Start      │
    │                           │
    ▼                           │
Insert Entry                    │
    │                           │
    ▼                           │
Create Tags (INSERT OR IGNORE) ◄┘
    │
    ▼
Link Entry-Tags
    │
    ▼
Generate Embedding (if enabled)
    │
    ▼
Store in FAISS + SQLite
    │
    ▼
Commit Transaction
    │
    ▼
Return Entry ID
```

---

### Semantic Search

```
User Query
    │
    ▼
Check VectorSearchManager
    │
    ├─ Not Initialized ──► Lazy Load ML Model (15s)
    │                              │
    └──────────────────────────────┘
    │
    ▼
Generate Query Embedding
    │
    ▼
FAISS Similarity Search
    │
    ▼
Retrieve Top-K Entry IDs
    │
    ▼
Fetch Full Entry Details (SQLite)
    │
    ▼
Return Ranked Results
```

---

### Relationship Visualization

```
User Request (entry_id or tags)
    │
    ▼
Async Database Query
    │
    ├─ Entry-Centric ──► Recursive CTE (depth traversal)
    ├─ Tag-Based ────► Tag lookup + relationships
    └─ Recent ───────► ORDER BY timestamp
    │
    ▼
Build Entry Dictionary
    │
    ▼
Build Relationship List
    │
    ▼
Generate Mermaid Syntax
    │
    ├─ Nodes: Entry ID + Preview + Type
    ├─ Edges: Relationship arrows
    └─ Styles: Personal (blue) vs Project (orange)
    │
    ▼
Return Formatted Diagram
```

---

## Database Design

### Core Tables

**memory_journal:**
```sql
CREATE TABLE memory_journal (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    entry_type TEXT NOT NULL,
    content TEXT NOT NULL,
    timestamp TEXT DEFAULT CURRENT_TIMESTAMP,
    is_personal INTEGER DEFAULT 1,
    significance_type TEXT,
    auto_context TEXT,
    deleted_at TEXT  -- Soft delete
);
```

**tags:**
```sql
CREATE TABLE tags (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT UNIQUE NOT NULL,
    usage_count INTEGER DEFAULT 0
);
```

**entry_tags (junction table):**
```sql
CREATE TABLE entry_tags (
    entry_id INTEGER,
    tag_id INTEGER,
    PRIMARY KEY (entry_id, tag_id),
    FOREIGN KEY (entry_id) REFERENCES memory_journal(id),
    FOREIGN KEY (tag_id) REFERENCES tags(id)
);
```

**relationships:**
```sql
CREATE TABLE relationships (
    id INTEGER PRIMARY KEY,
    from_entry_id INTEGER NOT NULL,
    to_entry_id INTEGER NOT NULL,
    relationship_type TEXT NOT NULL,
    description TEXT,
    created_at TEXT DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (from_entry_id) REFERENCES memory_journal(id) ON DELETE CASCADE,
    FOREIGN KEY (to_entry_id) REFERENCES memory_journal(id) ON DELETE CASCADE
);
```

**embeddings (vector storage):**
```sql
CREATE TABLE embeddings (
    entry_id INTEGER PRIMARY KEY,
    embedding BLOB,
    model_name TEXT,
    FOREIGN KEY (entry_id) REFERENCES memory_journal(id) ON DELETE CASCADE
);
```

### Full-Text Search

**FTS5 virtual table:**
```sql
CREATE VIRTUAL TABLE memory_journal_fts USING fts5(
    content,
    entry_type,
    content='memory_journal',
    content_rowid='id'
);
```

**Auto-sync triggers:**
```sql
-- Insert trigger
CREATE TRIGGER memory_journal_ai AFTER INSERT ON memory_journal BEGIN
    INSERT INTO memory_journal_fts(rowid, content, entry_type)
    VALUES (new.id, new.content, new.entry_type);
END;

-- Update trigger
CREATE TRIGGER memory_journal_au AFTER UPDATE ON memory_journal BEGIN
    UPDATE memory_journal_fts SET content = new.content, entry_type = new.entry_type
    WHERE rowid = new.id;
END;

-- Delete trigger
CREATE TRIGGER memory_journal_ad AFTER DELETE ON memory_journal BEGIN
    DELETE FROM memory_journal_fts WHERE rowid = old.id;
END;
```

---

## Performance Optimizations

### SQLite Configuration

```python
PRAGMA journal_mode = WAL;          # Write-Ahead Logging
PRAGMA synchronous = NORMAL;         # Balance speed/safety
PRAGMA cache_size = -64000;          # 64MB cache
PRAGMA mmap_size = 268435456;        # 256MB memory-mapped I/O
PRAGMA temp_store = MEMORY;          # Temp tables in memory
PRAGMA busy_timeout = 30000;         # 30s wait for locks
```

### Indexes

```sql
-- Entry lookups
CREATE INDEX idx_memory_journal_timestamp ON memory_journal(timestamp);
CREATE INDEX idx_memory_journal_type ON memory_journal(entry_type);
CREATE INDEX idx_memory_journal_personal ON memory_journal(is_personal);
CREATE INDEX idx_memory_journal_deleted ON memory_journal(deleted_at);

-- Tag lookups
CREATE INDEX idx_tags_name ON tags(name);
CREATE INDEX idx_entry_tags_entry ON entry_tags(entry_id);
CREATE INDEX idx_entry_tags_tag ON entry_tags(tag_id);

-- Relationship lookups
CREATE INDEX idx_relationships_from ON relationships(from_entry_id);
CREATE INDEX idx_relationships_to ON relationships(to_entry_id);
```

### Lazy Loading

**ML dependencies:**
- Not imported at startup
- Loaded on first semantic search
- Cached for subsequent uses
- Reduces startup from 14s to 2-3s

---

## Concurrency Model

### WAL Mode Benefits

- Multiple concurrent readers
- One writer at a time
- Readers don't block writers
- Writers don't block readers

### Transaction Safety

```python
with db.get_connection() as conn:
    # All operations use same connection
    conn.execute("INSERT INTO memory_journal ...")
    conn.execute("INSERT INTO tags ...")
    conn.execute("INSERT INTO entry_tags ...")
    # Auto-commit on exit, auto-rollback on error
```

**Key principle:** One connection per transaction, no nested connections.

---

## Error Handling

### Graceful Degradation

```python
# Git integration optional
try:
    git_context = await get_git_context()
except Exception:
    git_context = None  # Continue without Git

# Semantic search optional
if VECTOR_SEARCH_AVAILABLE:
    try:
        results = vector_search.semantic_search(query)
    except Exception:
        return "Semantic search unavailable"
else:
    return "Install dependencies: pip install sentence-transformers faiss-cpu"
```

### Input Validation

```python
# Size limits
MAX_CONTENT_SIZE = 50 * 1024  # 50KB
MAX_TAG_LENGTH = 100

# SQL injection prevention
conn.execute("INSERT INTO memory_journal (content) VALUES (?)", (content,))
```

---

## Deployment Architecture

### PyPI Deployment

```
pip install memory-journal-mcp
    │
    ▼
~/.local/lib/python3.11/site-packages/memory_journal_mcp/
    │
    ├── src/server.py
    ├── src/schema.sql
    └── ...
```

### Docker Deployment

```
writenotenow/memory-journal-mcp:latest
    │
    ├── Alpine Linux base (minimal)
    ├── Python 3.11
    ├── All dependencies included
    └── Non-root user execution

Volume Mount: ./data ──► /app/data
```

---

## v2.0.0 Refactoring Details

### What Changed

**Before (v1.x):**
- Single monolithic file: `server.py` (4093 lines)
- All logic in one file (MCP handlers, database, GitHub, search)
- Difficult to navigate and maintain
- Hard to test individual components

**After (v2.0.0):**
- 30 focused modules (~150-300 lines each)
- Clear separation of concerns
- Easy to navigate and understand
- Testable, mockable components

### Migration Path

The refactoring is **100% backward compatible**:
- All MCP tool signatures unchanged
- All MCP prompt signatures unchanged
- All MCP resource URIs unchanged
- Database schema unchanged
- Environment variables unchanged

**No action required** for existing users - simply upgrade and restart!

### Key Refactoring Patterns

**1. Dispatcher Pattern**
```python
# server.py defines MCP decorators
@server.call_tool()
async def handle_call_tool(name, arguments):
    return await tools_registry.call_tool(name, arguments)

# tools/registry.py routes to handlers
async def call_tool(name, arguments):
    if name == "create_entry":
        return await entries.handle_create_entry(arguments)
    # ... other tools
```

**2. Dependency Injection**
```python
# Initialize components
db = MemoryJournalDB(DB_PATH)
vector_search = VectorSearchManager(db_path=DB_PATH)

# Inject into handlers
tools_entries.initialize_entry_handlers(db, context_mgr, vector_search, pool)
```

**3. Module-Level State**
```python
# In handlers/tools/entries.py
db: Optional[MemoryJournalDB] = None
vector_search: Optional[VectorSearchManager] = None

def initialize_entry_handlers(db_instance, vector_search_instance, ...):
    global db, vector_search
    db = db_instance
    vector_search = vector_search_instance
```

### Benefits Realized

- **Maintainability**: 10x easier to navigate and modify
- **Testability**: Each module can be unit tested
- **Reusability**: Components usable outside MCP context
- **Performance**: No degradation (all async preserved)
- **Security**: Easier to audit and validate
- **Documentation**: Self-documenting structure

---

## v2.0.1+ Technical Improvements

### Windows Platform Fixes

**Subprocess Handling:**
- **Issue**: Git commands hung indefinitely on Windows when MCP server used stdio communication
- **Root Cause**: `subprocess.run()` inherited stdin from MCP server's stdio channel, causing deadlocks
- **Solution**: Migrated all subprocess calls to `Popen()` with `stdin=subprocess.DEVNULL`
- **Files Changed**: `database/context.py`, `github/integration.py`
- **Impact**: All Git operations now work reliably on Windows

**Working Directory Management:**
- **Issue**: Server starting in wrong directory, causing "Not a Git repository" errors
- **Solution**: Added `os.chdir(project_root)` on server startup
- **Configuration**: `cwd` parameter in MCP config recommended
- **Impact**: Reliable Git context detection regardless of startup location

### GitHub Projects v2 Migration

**API Modernization:**
- **Old**: REST API endpoints (`/users/{owner}/projects`)
- **New**: GraphQL API (`projectsV2` query)
- **Reason**: REST API deprecated (returns HTTP 410 Gone)
- **New Module**: `github/graphql.py` with GraphQL query definitions
- **Token Requirement**: `read:project` or `project` scope

**Query Example:**
```graphql
query($login: String!, $first: Int!) {
  user(login: $login) {
    projectsV2(first: $first) {
      nodes {
        id
        number
        title
        shortDescription
        url
        public
        closed
        createdAt
        updatedAt
      }
    }
  }
}
```

---

## Future Architecture Improvements

Planned enhancements:

1. **Connection pooling** - Reuse connections
2. **Cache layer** - Redis for hot data
3. **Async database** - aiosqlite for better concurrency
4. **Incremental embeddings** - Background generation
5. **Plugin system** - Custom search/export plugins
6. **Multi-database** - Separate DBs per project
7. **Unit test suite** - Comprehensive coverage for all modules
8. **Integration tests** - End-to-end testing framework

---

**Next:** Check out [Schema](Schema) or [Performance](Performance) pages.

**Learn More:** See the complete [REFACTORING_SUMMARY.md](https://github.com/neverinfamous/memory-journal-mcp/blob/main/REFACTORING_SUMMARY.md) in the repository.

