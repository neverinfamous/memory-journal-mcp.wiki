# Architecture

System design and implementation details for Memory Journal MCP Server.

---

## System Overview

Memory Journal is an MCP (Model Context Protocol) server that provides journal entry management with Git integration, semantic search, and relationship visualization.

**Key Components:**
- MCP Server (stdio protocol)
- SQLite database (WAL mode)
- Optional ML components (lazy-loaded)
- Git/GitHub integration (subprocess calls)

---

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────┐
│                    MCP Client                            │
│              (Cursor, Claude Desktop, etc.)             │
└─────────────────┬───────────────────────────────────────┘
                  │ stdio (JSON-RPC)
                  ▼
┌─────────────────────────────────────────────────────────┐
│                  Memory Journal Server                   │
│  ┌─────────────────────────────────────────────────┐   │
│  │            MCP Protocol Layer                    │   │
│  │  • list_tools, call_tool                         │   │
│  │  • list_resources, read_resource                 │   │
│  │  • list_prompts, get_prompt                      │   │
│  └─────────┬───────────────────────────────────────┘   │
│            │                                             │
│  ┌─────────▼─────────────┐  ┌─────────────────────┐   │
│  │   MemoryJournalDB     │  │ VectorSearchManager │   │
│  │  • CRUD operations    │  │ • Embeddings        │   │
│  │  • Search (FTS5)      │  │ • FAISS index       │   │
│  │  • Relationships      │  │ • Lazy loading      │   │
│  └─────────┬─────────────┘  └─────────┬───────────┘   │
│            │                            │               │
└────────────┼────────────────────────────┼───────────────┘
             │                            │
             ▼                            ▼
    ┌─────────────────┐       ┌──────────────────┐
    │  SQLite Database│       │  ML Models       │
    │  • WAL mode     │       │  • Transformers  │
    │  • FTS5 index   │       │  • FAISS         │
    │  • Blob storage │       │  (lazy loaded)   │
    └─────────────────┘       └──────────────────┘
             │
             ▼
    ┌─────────────────┐
    │  Git / GitHub   │
    │  • subprocess   │
    │  • async exec   │
    └─────────────────┘
```

---

## Core Components

### 1. MCP Server Layer

**File:** `src/server.py`

**Responsibilities:**
- Implement MCP protocol
- Handle tool calls
- Manage resources and prompts
- Route requests to appropriate handlers

**Key Functions:**
```python
@server.list_tools()
async def handle_list_tools() -> list[types.Tool]:
    """Register all 15 MCP tools"""

@server.call_tool()
async def handle_call_tool(name: str, arguments: dict) -> list[types.TextContent]:
    """Route tool calls to handlers"""

@server.list_resources()
async def handle_list_resources() -> list[types.Resource]:
    """Register MCP resources"""

@server.read_resource()
async def handle_read_resource(uri: AnyUrl) -> str:
    """Serve resource content"""

@server.list_prompts()
async def handle_list_prompts() -> list[types.Prompt]:
    """Register workflow prompts"""

@server.get_prompt()
async def handle_get_prompt(name: str, arguments: dict) -> types.GetPromptResult:
    """Generate prompt content"""
```

---

### 2. Database Layer

**Class:** `MemoryJournalDB`

**Responsibilities:**
- Database initialization
- Schema migrations
- CRUD operations
- FTS5 search
- Transaction management

**Key Methods:**
```python
class MemoryJournalDB:
    def __init__(self, db_path: str):
        """Initialize with optimal SQLite settings"""
    
    def _run_migrations(self, conn):
        """Apply schema changes for upgrades"""
    
    def create_entry(...) -> int:
        """Create entry with auto-context"""
    
    def search_entries(...) -> list:
        """FTS5 full-text search"""
    
    def get_entry_relationships(...) -> dict:
        """Fetch entry relationships"""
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

### 4. Git Integration Layer

**Async subprocess execution:**

```python
async def get_git_context() -> dict:
    """Capture Git context without blocking"""
    loop = asyncio.get_event_loop()
    
    # Run Git commands in thread pool
    repo_name = await loop.run_in_executor(
        thread_pool,
        lambda: subprocess.run(['git', 'rev-parse', '--show-toplevel'], ...)
    )
    
    return {
        'repo_name': repo_name,
        'branch': branch,
        'commit': commit
    }
```

**Benefits:**
- Non-blocking I/O
- Graceful failure
- Optional (works without Git)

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

## Future Architecture Improvements

Planned enhancements:

1. **Connection pooling** - Reuse connections
2. **Cache layer** - Redis for hot data
3. **Async database** - aiosqlite for better concurrency
4. **Incremental embeddings** - Background generation
5. **Plugin system** - Custom search/export plugins
6. **Multi-database** - Separate DBs per project

---

**Next:** Check out [Schema](Schema) or [Performance](Performance) pages.
