# Hush Protocol

The **Hush Protocol** is a communication framework built into Memory Journal's [Team Collaboration](Team-Collaboration) system. It replaces noisy, asynchronous pings (e.g., Slack DMs or disparate GitHub mentions) with structured, machine-actionable signals called **flags**. 

By keeping requests tightly coupled with their related project context, AI agents can natively detect blockers, review requests, and important notifications instantly across continuous workflows.

---

## 🤫 Core Philosophy

In a high-velocity development team utilizing AI, untracked out-of-band communication causes severe context fragmentation. The Hush Protocol resolves this by:

1. **Structuring intent:** Transforming a casual message ("hey can you look at PR 42?") into a strictly typed signal (`needs_review`).
2. **Contextual coupling:** Attaching the exact issue, user, and relevant links directly to the communication object.
3. **Automated surfacing:** Injecting active flags directly into the `memory://briefing` payload so incoming agents instantly know what needs attention at initialization.
4. **Agent autonomy:** Allowing AI agents to both *raise* and *resolve* flags securely and autonomously.
5. **Real-time notifications:** Supporting MCP `resources/subscribe` so connected clients are notified instantly when flags are created, updated, or resolved.

---

## 🔄 The Protocol Lifecycle

The lifecycle revolves around passing and resolving flags. Below is the Mermaid sequence mapping the end-to-end integration graph.

```mermaid
sequenceDiagram
    autonumber
    actor Alice as Dev/Agent (Alice)
    participant MCP as Memory Journal MCP
    participant DB as Team Database
    actor Bob as Dev/Agent (Bob)

    %% Flag Creation
    Alice->>MCP: team_pass_flag { type: "needs_review", target: "@bob" }
    MCP->>DB: Store Entry (Type: flag)
    DB-->>MCP: Entry ID 58
    MCP-->>Alice: Success (ID: 58)

    %% Handoff & Auto-Surfacing
    note over Bob, MCP: Sometime later...
    Bob->>MCP: Connect Session
    MCP->>DB: Fetch Session Context
    DB-->>MCP: Active Flags (ID 58)
    MCP-->>Bob: memory://briefing (Active Flag 58 surfaced)

    %% Resolution
    Bob->>MCP: team_resolve_flag { flag_id: 58, resolution: "Approved PR" }
    MCP->>DB: Update Entry (resolved: true)
    DB-->>MCP: OK
    MCP-->>Bob: Resolved Successfully
```

---

## 🛠️ The Flag Toolset

You control the protocol through five high-level operations.

### `team_pass_flag`
Creates a new active flag assigned to the configured `TEAM_DB_PATH`.

**Parameters:**
- `flag_type` (required, string): A term defined in the active vocabulary.
- `message` (required, string): Descriptive payload (up to 49,000 chars).
- `target_user` (optional, string): Who the flag is directed to (e.g. `bob` or `@bob`).
- `link` (optional, string): An accompanying reference URL.
- `project_number` (required, integer): Bind explicitly to GitHub context.
- `issue_number` (optional, integer): Bind explicitly to a GitHub issue.
- `workspace_id` (optional, string): Workspace isolation identifier.

### `team_resolve_flag`
Marks an active flag as resolved, clearing it from the `memory://flags` active dashboard. It is globally idempotent.

**Parameters:**
- `flag_id` (required, integer): Matches the source flag's ID.
- `resolution` (optional, string): Context detailing how it was cleared (e.g., `"Fixed locally"`).
- `workspace_id` (optional, string): Workspace isolation identifier.

---

### `team_list_flags`
Query and filter flags with structured metadata. Returns enriched flag objects with computed staleness.

**Parameters:**
- `status` (optional, string): `"active"` (default), `"resolved"`, or `"all"`
- `flag_type` (optional, string): Filter by flag type (e.g., `blocker`)
- `target_user` (optional, string): Filter by target user (with or without `@`)
- `author` (optional, string): Filter by flag author
- `sort_by` (optional, string): `"timestamp"` (default) or `"priority"` (severity-first)
- `limit` (optional, integer): Max flags to return (default: 50)
- `project_number` (required, integer): Filter by explicit GitHub context.
- `workspace_id` (optional, string): Workspace isolation identifier.

### `team_update_flag`
Update a flag's metadata without resolving it. Escalate severity, reassign, edit message, add/update link, or reopen a resolved flag.

**Parameters:**
- `flag_id` (required, integer): ID of the flag entry
- `flag_type` (optional, string): New flag type (validated against vocabulary)
- `target_user` (optional, string|null): New target user (null to clear)
- `message` (optional, string): Updated message body
- `link` (optional, string|null): Updated reference URL (null to clear)
- `reopen` (optional, boolean): Set `true` to reopen a resolved flag
- `workspace_id` (optional, string): Workspace isolation identifier.

### `team_get_flag_analytics`
Get aggregate flag analytics: resolution velocity, type distribution, per-user workload, staleness counts, and period-over-period trends.

**Parameters:**
- `period` (optional, string): Trend comparison period — `"day"`, `"week"` (default), or `"month"`
- `project_number` (required, integer): explicit GitHub project context for analytics
- `workspace_id` (optional, string): Workspace isolation identifier.

---

## 📡 The Flag Resources

To keep automation and agents informed without draining computational search budgets, three static resources are exposed:

### `memory://flags`
**Active Flags Dashboard.** This returns the exact active pool of unresolved flags. By default, this payload is concatenated directly into `memory://briefing` under the `activeFlags` block so agents naturally intercept it upon session start. This resource supports **real-time subscriptions** via `resources/subscribe` to automatically notify your client of flag updates.

### `memory://flags/vocabulary`
**Vocabulary Reference.** A static readout of exactly which flags are legally allowed based on the server's vocabulary configuration.

### `memory://flags/history`
**Resolution History.** Returns recently resolved flags (last 7 days) with resolution details and average time-to-resolution.

---

## ⚙️ Configuration & Vocabulary Restrictions

To prevent taxonomy rot, flag types are strictly verified against the `FLAG_VOCABULARY` environment variable. Any attempt to use an unrecognized flag drops an explicit `{success: false}` error with the allowed subset.

**Default Vocabulary:** `blocker,needs_review,help_requested,fyi`

You can extend or override this when initializing the server:

```bash
# Via Server CLI
memory-journal-mcp --flag-vocabulary "urgent,blocked,review,fyi,infra"

# Via Environment Variable
FLAG_VOCABULARY="urgent,blocked,review,fyi,infra"
```

---

## 🚀 Code Mode Automation

When leveraging **[Code Mode](Code-Mode)** (e.g. running CI analytics or autonomous review sweeps), the Hush Protocol is exposed directly through the robust `mj.team` asynchronous API. 

This enables you to process validation rules, generate PRs, and pass flags without burning extraneous tool-call tokens:

```javascript
// Scan all failures and pass a structured flag dynamically
const failingChecks = await fetchMyCIStatus();

if (failingChecks.length > 0) {
  const flagStatus = await mj.team.passFlag({
    flag_type: 'blocker',
    target_user: '@devops',
    message: `Nightly CI build failed. ${failingChecks.length} broken modules.`,
    link: 'https://github.com/my-org/repo/actions/runs/1234'
  });

  return { success: true, flagged: flagStatus.entry.id };
}

return { success: true, message: "All checks clear." };
```

The full lifecycle is exposed through the `mj.team` API: `passTeamFlag()`, `resolveTeamFlag()`, `teamListFlags()`, `teamUpdateFlag()`, and `teamGetFlagAnalytics()`.

---

## 🚩 Triage Dashboard

Use the `/flag-dashboard` prompt for a guided triage of all active flags. It automatically:

1. **Groups by severity** — `blocker` → `needs_review` → `help_requested` → `fyi` — so the most critical flags surface first.
2. **Detects staleness** — Flags unresolved for more than 24 hours are highlighted with a ⚠️ STALE marker and their age.
3. **Shows recently resolved** — Flags resolved in the last 48 hours are listed for context, preventing duplicate work.
4. **Provides triage actions** — Structured guidance on what to address next.

```
/flag-dashboard
```

---

## 🔔 Standup & Retro Integration

Active flags are automatically injected as **contextual signals** into the `prepare-standup` and `prepare-retro` prompts. This means your daily standups and sprint retrospectives always surface outstanding blockers and review requests — no extra steps needed.

When flags exist, the standup output will include a section like:

```
⚠️ Active Team Flags:
- 🔴 blocker from @alice (36h ago): "Production DB migration stuck"
- 🟡 needs_review from @bob: "PR #89 ready for final review"
```

This closes the loop between flag creation and team awareness, ensuring nothing slips through the cracks during routine workflows.
