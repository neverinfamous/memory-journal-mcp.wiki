# Team Collaboration via Git

_Added in v2.0.0_

## Overview

Memory Journal v2.0.0 introduces Git-based team collaboration, allowing you to share specific journal entries with your team while maintaining privacy for personal entries. This feature uses a two-database architecture with explicit opt-in sharing.

## 🎯 Why Team Collaboration?

When working on projects with AI assistance across team members, sharing context becomes crucial:

- **Shared Context** - Team members see relevant project decisions and implementations
- **Privacy Preserved** - Personal reflections and private notes remain local
- **Git Integration** - Leverage existing Git workflows for synchronization
- **Version Control** - Complete history of shared entries with Git's versioning
- **Access Control** - Git repository permissions control who sees shared entries

## 🏗️ How It Works

### Two-Database Architecture

Memory Journal uses two separate SQLite database files:

1. **Personal Database**: `memory_journal.db`
   - Local to your machine
   - Gitignored (never committed)
   - Contains all your entries (personal and project)
   - Private by default

2. **Team Database**: `.memory-journal-team.db`
   - Git-tracked (committed to repository)
   - Contains only explicitly shared entries
   - Visible to all team members with repo access
   - Synced via standard Git push/pull

### Privacy Model

- **Default Behavior**: All entries are private (personal database only)
- **Opt-In Sharing**: Mark `share_with_team: true` to copy entry to team database
- **Explicit Control**: You choose exactly what to share
- **No Automatic Sharing**: Entries are never shared without your explicit consent
- **Personal Flag Removed**: Team entries are always marked as project-level (not personal)

### Data Flow

```
1. Create entry with share_with_team=true
   ↓
2. Entry saved to personal database (memory_journal.db)
   ↓
3. Entry copied to team database (.memory-journal-team.db)
   ↓
4. Commit .memory-journal-team.db to Git
   ↓
5. Team members pull and see your shared entry
   ↓
6. Search automatically includes both personal + team entries
```

## 🚀 Usage

### Creating a Shared Entry

Use the `create_entry` tool with `share_with_team: true`:

```javascript
create_entry({
  content:
    "Implemented new authentication flow using JWT tokens with refresh rotation. Decision: 15-minute access tokens, 7-day refresh tokens.",
  entry_type: "technical_decision",
  tags: ["authentication", "security", "architecture"],
  share_with_team: true, // ← Share with team
  project_number: 1,
});
```

**Result:**

```
✅ Created journal entry #42
Type: technical_decision
Personal: false
Tags: authentication, security, architecture
🔗 Entry shared with team (copied to .memory-journal-team.db)
```

### Creating a Private Entry

Simply omit `share_with_team` or set it to `false` (default):

```javascript
create_entry({
  content:
    "Feeling uncertain about the approach, need to discuss with senior dev tomorrow.",
  entry_type: "personal_reflection",
  tags: ["reflection"],
  share_with_team: false, // ← Private (default)
});
```

**Result:**

```
✅ Created journal entry #43
Type: personal_reflection
Personal: true
Tags: reflection
```

This entry remains in your personal database only.

## 🔍 Searching Across Databases

Search operations automatically query both personal and team databases:

### Full-Text Search

```javascript
search_entries({
  query: "authentication",
  limit: 10,
});
```

**Result:**

```
Found 8 entries (5 personal, 3 team):

👥 #42 (technical_decision) - 2025-10-28T10:30:00
Personal: false
Source: Team-shared entry
Snippet: Implemented new authentication flow using JWT tokens...

#43 (personal_reflection) - 2025-10-28T11:15:00
Personal: true
Snippet: Feeling uncertain about the approach...
```

Team entries are marked with 👥 indicator.

### Date Range Search

```javascript
search_by_date_range({
  start_date: "2025-10-01",
  end_date: "2025-10-31",
  tags: ["architecture"],
});
```

Results include both personal and team entries within the date range.

## 📡 Team Resources

### memory://team/recent

Access recent team-shared entries directly.

**Discovering Resources:** Call `ListMcpResources()` to discover available resources. Cursor prefixes server names with `user-`:

```javascript
// List all resources (discovers actual server name)
ListMcpResources();

// Fetch using Cursor's prefixed server name
FetchMcpResource({
  server: "user-memory-journal-mcp",
  uri: "memory://team/recent",
});
```

**Natural language (in Cursor):**

```javascript
"Read the memory://team/recent resource";
```

Returns:

```json
{
  "count": 5,
  "entries": [
    {
      "id": 42,
      "entry_type": "technical_decision",
      "content": "Implemented new authentication flow...",
      "timestamp": "2025-10-28T10:30:00",
      "tags": ["authentication", "security"],
      "source": "team_shared"
    },
    ...
  ]
}
```

## 🔄 Git Workflow

### Initial Setup (First Team Member)

1. Create shared entries with `share_with_team: true`
2. Verify team database exists:
   ```bash
   ls -la .memory-journal-team.db
   ```
3. Commit and push:
   ```bash
   git add .memory-journal-team.db
   git commit -m "Add team collaboration database with initial entries"
   git push
   ```

### Syncing (All Team Members)

**Pull updates:**

```bash
git pull  # Automatically updates .memory-journal-team.db
```

**Share new entries:**

1. Create entries with `share_with_team: true`
2. Commit and push:
   ```bash
   git add .memory-journal-team.db
   git commit -m "Share team context for feature X"
   git push
   ```

### Viewing Team Database Status

Use the team database manager to check status:

```python
from database.team_db import TeamDatabaseManager
team_db = TeamDatabaseManager()
status = team_db.sync_status()
print(f"Git tracked: {status['git_tracked']}")
print(f"Has changes: {status['has_changes']}")
print(f"Entry count: {team_db.get_entry_count()}")
```

## 🎨 Use Cases

### 1. Architecture Decisions

Share important technical decisions with the team:

```javascript
create_entry({
  content:
    "Decision: Using microservices architecture for the new payment system. Rationale: Better scalability, independent deployment, technology flexibility per service.",
  entry_type: "technical_decision",
  tags: ["architecture", "microservices", "payments"],
  significance_type: "technical_breakthrough",
  share_with_team: true,
});
```

### 2. Implementation Notes

Document implementations for team reference:

```javascript
create_entry({
  content:
    "Completed payment gateway integration. Key points: Webhook endpoints at /api/webhooks/stripe, retry logic with exponential backoff, idempotency keys for duplicate prevention.",
  entry_type: "technical_achievement",
  tags: ["implementation", "payments", "stripe"],
  share_with_team: true,
  project_number: 2,
});
```

### 3. Code Review Insights

Share learnings from code reviews:

```javascript
create_entry({
  content:
    "Code review feedback: Always validate input at API boundaries, not just in business logic. Added input validation middleware to all endpoints.",
  entry_type: "learning",
  tags: ["code-review", "security", "best-practices"],
  share_with_team: true,
});
```

### 4. Bug Investigation Results

Document bug findings for team awareness:

```javascript
create_entry({
  content:
    "Root cause of payment processing bug: Race condition in concurrent transaction handling. Fixed by adding database-level locking. See commit #abc123.",
  entry_type: "bug_resolution",
  tags: ["debugging", "payments", "concurrency"],
  share_with_team: true,
});
```

## 🔒 Security & Privacy

### What's Shared?

When you set `share_with_team: true`, the following data is copied to the team database:

- ✅ Entry content
- ✅ Entry type
- ✅ Tags
- ✅ Timestamp
- ✅ Project associations (GitHub Projects)
- ✅ Significance markers
- ✅ Relationships (if entry is linked to other entries)

### What's NOT Shared?

- ❌ Entries without `share_with_team: true`
- ❌ Personal reflections (unless explicitly shared)
- ❌ Metadata about your personal database
- ❌ Entries marked with `is_personal: true` (flag is removed in team DB)

### Access Control

- Team database access is controlled by Git repository permissions
- Only team members with repository access can see shared entries
- Use Git's branch protection, private repos, or organization access controls
- Sensitive data should never be marked `share_with_team: true`

## 📊 Team Database Statistics

Check team collaboration status:

```javascript
// Via Python
from database.team_db import TeamDatabaseManager
team_db = TeamDatabaseManager()

# Get statistics
count = team_db.get_entry_count()
print(f"Team has shared {count} entries")

# Get recent entries
recent = team_db.get_team_entries(limit=10)
for entry in recent:
    print(f"- {entry['timestamp']}: {entry['content'][:50]}")
```

## 🛠️ Advanced Topics

### Filtering Team Entries

Query team database with filters:

```python
team_entries = team_db.get_team_entries(
    limit=50,
    tags=["architecture", "security"],
    entry_type="technical_decision",
    start_date="2025-10-01",
    end_date="2025-10-31"
)
```

### Database Structure

Both databases use the same schema (`src/schema.sql`):

- `memory_journal` table - Core entries
- `tags` table - Tag definitions
- `entry_tags` table - Entry-tag associations
- `relationships` table - Entry relationships
- `significant_entries` table - Significance markers

### Updating Shared Entries

If you update an entry that was previously shared, you need to reshare it:

1. Update the entry in your personal database
2. No automatic re-sync to team database
3. Re-share if needed by creating a new shared entry or manually updating team DB

### Conflict Resolution

Git handles conflicts in `.memory-journal-team.db`:

- SQLite databases are binary files
- Use "accept theirs" or "accept yours" strategy
- Or manually merge by exporting/importing entries
- Consider coordination: share entries during designated times

## 🔍 Troubleshooting

### Team Database Not Found

**Error:** `[WARNING] Team database initialization failed`

**Solution:**

```bash
# Create team database
python -c "from src.database.team_db import TeamDatabaseManager; TeamDatabaseManager()"
```

### Entries Not Appearing for Team

**Checklist:**

1. ✅ Entry created with `share_with_team: true`
2. ✅ Team database file exists (`.memory-journal-team.db`)
3. ✅ File is committed to Git
4. ✅ Team members have pulled latest changes
5. ✅ MCP server restarted after pull

### Git Tracking Issues

**Problem:** `.memory-journal-team.db` not tracked by Git

**Solution:**

```bash
# Force add despite .db ignore rule
git add -f .memory-journal-team.db
git commit -m "Add team collaboration database"
```

**Verify:**

```bash
git ls-files | grep memory-journal-team
# Should output: .memory-journal-team.db
```

## 📚 Related Documentation

- [Home](Home.md) - Complete documentation overview
- [Tools](Tools.md) - All MCP tools reference
- [Examples](Examples.md) - Usage examples and patterns
- [Architecture](Architecture.md) - System architecture details

## 🎯 Best Practices

1. **Share Intentionally** - Only share entries with lasting team value
2. **Use Descriptive Content** - Write for team consumption, not just yourself
3. **Tag Consistently** - Use shared tag conventions for easier filtering
4. **Commit Regularly** - Push shared entries at logical intervals
5. **Coordinate Timing** - Avoid simultaneous commits to prevent conflicts
6. **Review Before Sharing** - Ensure no sensitive personal data
7. **Link to Code** - Include commit hashes, PR numbers for context
8. **Update Team** - Notify team when sharing important entries

## 🚀 Getting Started

**Quick Start:**

1. Create an entry with team sharing:

   ```javascript
   create_entry({
     content: "Team: Starting work on feature X",
     share_with_team: true,
   });
   ```

2. Verify sharing worked:
   - Check for "🔗 Entry shared with team" message
   - Query `memory://team/recent` resource

3. Commit to Git:

   ```bash
   git add .memory-journal-team.db
   git commit -m "Share initial team context"
   git push
   ```

4. Team pulls and searches:
   ```bash
   git pull
   # Use MCP search tools - team entries appear automatically
   ```

## 💡 Tips

- Use `share_with_team: true` for architecture decisions, bug resolutions, and implementations
- Keep personal reflections and sensitive notes private
- Leverage search to find both your own and team entries
- Use tags to organize shared knowledge
- Review `memory://team/recent` periodically to stay updated

---

**Questions?** See [Troubleshooting](#troubleshooting) or open an issue on [GitHub](https://github.com/neverinfamous/memory-journal-mcp/issues).
