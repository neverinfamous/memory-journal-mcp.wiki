# HTTP Transport

> [!TIP]
> **Value Proposition:** Memory Journal provides robust HTTP and SSE transport layers for secure interoperability and deployment flexibility, from a local daemon to a long-running Node process with a local SQLite file.

HTTP transport configuration and reference for Memory Journal MCP Server.

---

## Protocol Support

Memory Journal supports **both major MCP transport protocols** simultaneously when running in HTTP mode:

| Protocol            | Spec Version | Endpoints                    | Session Management      |
| ------------------- | ------------ | ---------------------------- | ----------------------- |
| **Streamable HTTP** | 2025-03-26 / 2025-11-25 / 2026-07-28 | `POST/GET/DELETE /mcp` | `mcp-session-id` header |
| **Legacy SSE**      | 2024-11-05   | `GET /sse`, `POST /messages` | `sessionId` query param |

**Why both?** By supporting dual protocols natively, Memory Journal bridges one-request-per-call stateless HTTP with stateful, long-running deployments. Streamable HTTP is the current MCP standard. Legacy SSE ensures backward compatibility with older MCP clients (e.g., MCP Inspector, older SDK versions). Stateless mode keeps no session map and rejects Legacy SSE. It still needs a Node process with a local SQLite file.

> [!NOTE]
> Legacy SSE is only available in **stateful mode**. Stateless mode only supports Streamable HTTP.

---

## Starting the Server

**npm:**

```bash
# Stateful (default) — supports both protocols
memory-journal-mcp --transport http --port 3000 --allowed-io-roots /path/to/repo

# Bind to all interfaces (required for containers)
memory-journal-mcp --transport http --port 3000 --server-host 0.0.0.0 --allowed-io-roots /path/to/repo --auth-token "your-secret-token"

# Stateless — one request per call; no session map; Legacy SSE rejected
memory-journal-mcp --transport http --port 3000 --stateless --allowed-io-roots /path/to/repo
```

**Docker:**

```bash
# Stateful
docker run --rm -p 3000:3000 \
  -v ./data:/app/data \
  -e ALLOWED_IO_ROOTS=/app/data \
  -e MCP_AUTH_TOKEN="your-secret-token" \
  writenotenow/memory-journal-mcp:latest \
  --transport http --port 3000 --server-host 0.0.0.0

# Stateless
docker run --rm -p 3000:3000 \
  -v ./data:/app/data \
  -e ALLOWED_IO_ROOTS=/app/data \
  -e MCP_AUTH_TOKEN="your-secret-token" \
  writenotenow/memory-journal-mcp:latest \
  --transport http --port 3000 --server-host 0.0.0.0 --stateless
```

> [!NOTE]
> **Fail-Closed HTTP Startup Guards:**
>
> 1. **`ALLOWED_IO_ROOTS` is mandatory for HTTP transport**: Starting the server in HTTP mode without `--allowed-io-roots` (or `ALLOWED_IO_ROOTS`) terminates immediately with `FATAL: Refusing to bind HTTP transport without explicit ALLOWED_IO_ROOTS`.
> 2. **Authentication is mandatory on `0.0.0.0` (or any non-loopback address)**: The default bind address is `localhost`. To accept connections from outside the container, pass `--server-host 0.0.0.0` (or `-e MCP_HOST=0.0.0.0`). Binding to `0.0.0.0` (or any address other than `localhost`, `127.0.0.1`, or `::1`) enforces a fail-closed security check and requires either `--auth-token` (`MCP_AUTH_TOKEN`) or `--oauth-enabled` (`OAUTH_ENABLED=true`).
> 3. **Wildcard CORS (`*`) requires authentication**: Setting `--cors-origin "*"` (or `MCP_CORS_ORIGIN="*"` / `CORS_ORIGIN="*"`) requires authentication (`MCP_AUTH_TOKEN` / `--auth-token` or `--oauth-enabled` / `OAUTH_ENABLED=true`).
> 4. **Non-loopback OAuth requires `PUBLIC_ORIGIN`**: Enabling `--oauth-enabled` (`OAUTH_ENABLED=true`) when bound to a non-loopback interface (e.g., `0.0.0.0`) requires `--public-origin` (`PUBLIC_ORIGIN`) to be explicitly configured.
>
> **Runnable Templates:** See [`examples/oauth-keycloak/`](https://github.com/neverinfamous/memory-journal-mcp/tree/main/examples/oauth-keycloak) for a turnkey Keycloak 26.8.2 OAuth 2.1 development stack and [`examples/observability/`](https://github.com/neverinfamous/memory-journal-mcp/tree/main/examples/observability) for Prometheus, Grafana, Loki, and Datadog monitoring.

---

## Endpoint Reference

| Endpoint                                   | Description                                       | Mode     |
| ------------------------------------------ | ------------------------------------------------- | -------- |
| `GET /`                                    | Server info (name, version, description, endpoints) | Both     |
| `POST /mcp`                                | JSON-RPC requests (initialize, tools/call, etc.)  | Both     |
| `GET /mcp`                                 | SSE stream for server-to-client notifications     | Stateful |
| `DELETE /mcp`                              | Session termination (`204 No Content` in stateful mode, stateless mode, and for unknown/expired session IDs; `400 Bad Request` `{"error":{"message":"Missing sessionId parameter"}}` if `mcp-session-id` is omitted in stateful mode) | Both |
| `GET / POST /sse`                          | Legacy SSE connection (MCP 2024-11-05) & JSON-RPC POST dispatch | Stateful |
| `POST /messages`                           | Legacy SSE message endpoint                       | Stateful |
| `GET /health`                              | Health check (`{ status: "healthy", timestamp }`) | Both     |
| `GET /metrics`                             | Prometheus metrics export (when enabled). Bearer mode: requires the static Bearer token (`Authorization: Bearer <token>`), including per-user breakdown only when `audit` scope is granted. OAuth: requires a valid access token with `audit` scope (`requireScope('audit')`). Standalone `--metrics-port` (default `127.0.0.1:9465`) requires the Bearer token whenever `--auth-token` / `MCP_AUTH_TOKEN` is set, refuses to bind to non-loopback hosts without an auth token (fail-closed), and is skipped fail-closed when OAuth 2.1 is enabled without a static token (scrape OAuth-protected `GET /metrics` on the HTTP transport instead). | Both     |
| `GET /.well-known/oauth-protected-resource`| RFC 9728 Protected Resource Metadata (mounted when OAuth 2.1 is enabled via `--oauth-enabled` with `--oauth-issuer` and `--oauth-audience`) | Both     |

### Root Info (`GET /`)

Returns server metadata and available endpoints:

```json
{
  "name": "memory-journal-mcp",
  "version": "x.x.x",
  "description": "Project context management for AI-assisted development",
  "endpoints": {
    "POST /mcp": "JSON-RPC requests (Streamable HTTP, MCP 2025-03-26 / 2025-11-25 / 2026-07-28)",
    "GET /mcp": "SSE stream for server-to-client notifications",
    "DELETE /mcp": "Session termination",
    "GET /sse": "Legacy SSE connection (MCP 2024-11-05)",
    "POST /messages": "Legacy SSE message endpoint",
    "GET /health": "Health check",
    "GET /metrics": "Prometheus metrics export (if enabled)"
  },
  "documentation": "https://github.com/neverinfamous/memory-journal-mcp"
}
```

### Health Check (`GET /health`)

Always public (no authentication required). In Bearer mode (`--auth-token` / `MCP_AUTH_TOKEN`), only `GET`/`HEAD /health` skips authentication; `GET /metrics` requires the static Bearer token (and includes per-user breakdown only when `audit` scope is granted via `MCP_AUTH_SCOPES` / `--auth-scopes`). In OAuth mode, `/metrics` requires a valid access token with `audit` scope (`requireScope('audit')`). The standalone `--metrics-port` server (default `127.0.0.1:9465`) requires Bearer auth whenever `--auth-token` / `MCP_AUTH_TOKEN` is configured, fails closed if bound to a non-loopback `MJ_METRICS_HOST` without an auth token, and is skipped fail-closed when OAuth 2.1 is enabled without a static `--auth-token` / `MCP_AUTH_TOKEN` (scrape `/metrics` on the main HTTP server instead). OAuth `publicPaths` are `/health` and the OAuth discovery/JWKS endpoints (`/.well-known/oauth-protected-resource`, `/.well-known/oauth-protected-resource/*`, `/.well-known/oauth-authorization-server`, `/.well-known/jwks.json`); `GET /` requires authentication under OAuth 2.1:

```json
{
  "status": "healthy",
  "timestamp": "2026-03-05T07:00:00.000Z"
}
```

---

## Security Features

Every HTTP response disables `X-Powered-By` and includes the following security headers:

| Header                    | Value                                        |
| ------------------------- | -------------------------------------------- |
| `X-Content-Type-Options`  | `nosniff`                                    |
| `X-Frame-Options`         | `DENY`                                       |
| `Content-Security-Policy` | `default-src 'none'; frame-ancestors 'none'` |
| `Cache-Control`           | `no-store, no-cache, must-revalidate`        |
| `Referrer-Policy`         | `no-referrer`                                |
| `Permissions-Policy`      | `camera=(), microphone=(), geolocation=()`   |

Optionally, when `--enable-hsts` is set:

| Header                        | Value                                    |
| ----------------------------- | ---------------------------------------- |
| `Strict-Transport-Security`   | `max-age=31536000; includeSubDomains`    |

### Rate Limiting

- **100 requests per 60-second fixed window** (`MCP_RATE_LIMIT_MAX`, default 100), 10,000-key cap, keyed strictly by SHA-256 of the client IP (ignoring `Authorization` headers to prevent fake-token rotation DoS). The limiter runs before authentication.
- Returns `429 Too Many Requests` when exceeded
- Bearer mode: only `GET`/`HEAD /health` skips the static token; `/metrics` requires the Bearer token (and `audit` scope for per-user metrics). OAuth: `/metrics` requires a valid access token with `audit` scope. The standalone `--metrics-port` server (default `127.0.0.1:9465`) enforces Bearer auth when configured, refuses non-loopback binds without auth, and is skipped fail-closed when OAuth 2.1 is active without a static token. All main HTTP endpoints remain subject to rate limiting.

### DNS Rebinding Protection (Host Header Validation)

- `createWildcardHostValidationMiddleware()` validates `Host` header syntax on all HTTP binds (rejecting missing or malformed `Host` headers with `403`).
- Loopback binds (`localhost`, `127.0.0.1`, or `::1`) without `--public-origin` additionally enforce `localhostHostValidation()`. Loopback binds with `--public-origin`, custom-host binds (`--server-host`), or `--public-origin` (`PUBLIC_ORIGIN`) binds additionally enforce `hostHeaderValidation(buildAllowedHostHeaders(host, publicOrigin))` against loopback hosts, the configured host, and `publicOrigin` hostname/`host:port`. Authenticated `0.0.0.0`/`::` binds without `--public-origin` skip this secondary allowlist check.

### CORS

Configurable via CLI or environment variable. Supports comma-separated multiple origins (exact-match only):

```bash
# Single origin
memory-journal-mcp --transport http --allowed-io-roots "/path/to/workspace" --cors-origin "http://localhost:3000"

# Multiple origins (comma-separated)
memory-journal-mcp --transport http --allowed-io-roots "/path/to/workspace" --cors-origin "http://localhost:3000,https://app.example.com"

# Environment variable
ALLOWED_IO_ROOTS=/path/to/workspace CORS_ORIGIN=http://localhost:3000 memory-journal-mcp --transport http
```

Default: `blank` (strict opt-in). Use specific origins to enable CORS access (allowed headers include `Content-Type`, `Authorization`, `mcp-session-id`, `Last-Event-ID`, `mcp-protocol-version`, `mcp-method`, and `mcp-name`). Requests with a disallowed `Origin` header receive an explicit `403 Forbidden` response (`{"error":"CORS policy violation"}`).

> [!IMPORTANT]
> **Wildcard CORS (`*`) Requires Authentication:** Setting `--cors-origin "*"` (or `MCP_CORS_ORIGIN="*"` / `CORS_ORIGIN="*"`) requires authentication (`MCP_AUTH_TOKEN` / `--auth-token` or `--oauth-enabled` / `OAUTH_ENABLED=true`). Otherwise, the server refuses to start (fail-closed).

### Body Size Limit, Content-Type & Malformed JSON Envelopes

Request bodies are limited to **1 MB** to prevent memory exhaustion. Non-`application/json` POST bodies (`415 Unsupported Media Type`, `code: -32000`), body-size violations (`413 Payload Too Large`, `code: -32000`), and malformed JSON payloads (`400 Bad Request`, `code: -32700`) return standard JSON-RPC 2.0 error envelopes.

### Host CWD Suppression

When running over HTTP/network transport (`runtime.networkTransport = options.transport === 'http' || options.statelessHttp === true`), the server suppresses all host `process.cwd()` fallbacks across workspace resolution, Git tools, GitHub tools, Code Mode session context/URL dispatch, `list_dir`, and resource handlers (`briefing`, `repo-map`, `rules`, `skills`, and URI templates). Remote callers must supply explicit `workspace_id`/`repo` parameters or rely on `projectRegistry` + `ALLOWED_IO_ROOTS`, preventing host working-directory leakage over the network.

### 404 Handler

Unknown paths return a structured JSON response:

```json
{
  "error": "Not found"
}
```

### Cross-Protocol Guard

In `src/transports/http/server/protocol-handlers.ts` and `protocol-route-handlers.ts`, stateful sessions store `NodeStreamableHTTPServerTransport` and `LegacySSEServerTransport` instances and route requests across `/mcp`, `/sse`, and `/messages` while enforcing principal ownership (`verifySessionOwner`, returning `403 Forbidden` on cross-principal session reuse):

- **Stateful session initialization (`POST /mcp`)**: Initializing a new stateful session on `POST /mcp` requires the `Accept` header to include `text/event-stream` (e.g., `Accept: application/json, text/event-stream`), except `2026-07-28` requests (`mcp-protocol-version: 2026-07-28`, `mcp-method`, or `server/discover`), which route directly to `statelessMcpHandler` even when `Accept: text/event-stream` is present. Otherwise, un-sessioned `POST /mcp` requests route to `statelessMcpHandler`.
- **Shared `POST` handling**: `POST` requests across `/mcp`, `/sse`, and `/messages` share unified JSON-RPC message dispatch for active stateful sessions
- **Duplicate Legacy SSE `GET` streams**: Opening a duplicate `GET /sse` stream for an already active session ID returns `409 Conflict`
- **Legacy `/messages` validation**: `POST /messages?sessionId=<id>` responds with `202 Accepted` while delivering the JSON-RPC response over the `GET /sse` stream; missing or unknown `sessionId` query parameters on `POST /messages` return `400 Bad Request`
- **Streamable HTTP `/mcp` validation & cross-protocol `400` guard**: `POST /mcp`, `GET /mcp`, and `DELETE /mcp` extract the session ID strictly from the `mcp-session-id` header (unlike `/messages` and `/sse`, which accept `?sessionId=`). Using a Legacy SSE session ID on `/mcp` or a Streamable HTTP session ID on `/messages` returns `400 Bad Request` (`{"error":{"message":"Session belongs to a different transport protocol"}}`). Missing session IDs return `405 Method Not Allowed` (`{"error":"Method Not Allowed (Streamable HTTP requires POST initialization)"}`) on `GET /mcp` and `400 Bad Request` (`{"error":{"message":"Missing sessionId parameter"}}`) on `DELETE /mcp`; active stateful sessions return `204 No Content` on `DELETE /mcp`, whereas unknown or expired session IDs return `400 Bad Request` (`{"error":{"message":"Session not found"}}`) on `GET /mcp` and `POST /mcp`, and `204 No Content` on `DELETE /mcp`
- **Stateless mode (`--stateless`)**: `DELETE /mcp` returns `204 No Content` as a graceful no-op, `GET /mcp` returns `405 Method Not Allowed`, and `GET /sse`, `POST /sse`, and `POST /messages` all return `404 Not Found` (`{"error":"Not found"}`)

This prevents session confusion and cross-principal hijacking when both protocols are active simultaneously.

---

## Session Management

### Stateful Mode (Default)

- UUID-based session IDs via `crypto.randomUUID()`
- **30-minute idle timeout** with automatic cleanup
- **Principal-bound sessions (`verifySessionOwner`)** — binds each stateful session to the authenticated caller principal (`403 Forbidden` on cross-principal reuse)
- **Active & per-principal session caps (`MAX_ACTIVE_SESSIONS = 100`, `MAX_SESSIONS_PER_PRINCIPAL = 20`)** — enforces tenant-isolated idle (`> 5s`) LRU eviction at capacity, returning `429 Too Many Requests` when a principal hits 20 active sessions and `503 Service Unavailable` when global capacity is saturated
- **1-minute sweep interval** for expired sessions and subscription listeners
- **Streamable HTTP SSE resumability (`BoundedInMemoryEventStore`)**: Each stateful Streamable HTTP session attaches a per-session `BoundedInMemoryEventStore` (FIFO-capped at `512` events, omitting `getStreamIdForEventId` for graceful unknown-`Last-Event-ID` reattach to `'_GET_stream'`, cleared on session teardown) and `retryInterval: 5000` (5-second SSE reconnect hint)
- **Legacy SSE heartbeats & backpressure**: `LegacySSEServerTransport` emits `unref()`'d 15-second `: keep-alive\n\n` heartbeats and handles stream `drain` backpressure


**Streamable HTTP sessions:**

```bash
# 1. Initialize — server returns mcp-session-id header
curl -X POST http://localhost:3000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"test","version":"1.0"}}}'

# 2. Subsequent requests — include mcp-session-id
curl -X POST http://localhost:3000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "mcp-session-id: YOUR_SESSION_ID" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}'

# 3. Terminate session
curl -X DELETE http://localhost:3000/mcp \
  -H "mcp-session-id: YOUR_SESSION_ID"
```

**Legacy SSE sessions:**

```bash
# 1. Open SSE connection — server sends endpoint event with sessionId
curl -N http://localhost:3000/sse

# 2. Send messages to the returned endpoint
curl -X POST "http://localhost:3000/messages?sessionId=YOUR_SSE_SESSION_ID" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"test","version":"1.0"}}}'
```

### Stateless Mode

No session map. Rejects Legacy SSE. One-request-per-call HTTP. It still needs a Node process with a local SQLite file.

```bash
curl -X POST http://localhost:3000/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"test_simple","arguments":{"message":"Hello"}}}'
```

---

## Stateful vs Stateless

| Feature                | Stateful (default) | Stateless (`--stateless`) |
| ---------------------- | ------------------ | ------------------------- |
| Progress Notifications | ✅ Yes             | ✅ Yes (per-request SSE) |
| SSE Streaming          | ✅ Yes             | ❌ No                     |
| Legacy SSE Protocol    | ✅ Yes             | ❌ No                     |
| Session Management     | ✅ Yes             | ❌ No                     |
| Serverless runtimes    | Not supported      | Not supported (Node + local SQLite) |
| Horizontal Scaling     | ⚠️ Sticky sessions | ✅ Any instance           |

**Choose Stateful when:**

- Running on persistent infrastructure (VMs, containers, dedicated servers)
- Need real-time `resources/subscribe` notifications or persistent `GET /mcp` SSE streams
- Need Legacy SSE for backward compatibility

**Choose Stateless when:**

- One-request-per-call HTTP. Stateless mode keeps no session map and rejects Legacy SSE. It still needs a Node process with a local SQLite file.
- Horizontal scaling without sticky sessions
- Simple request-response patterns

---

## Architecture

The HTTP transport is implemented as a modular directory:

```
src/transports/http/
  types.ts          — Configuration, constants, rate limiting types
  security.ts       — CORS, security headers, rate limiting, client IP
  handlers.ts       — Health check, root info, Prometheus metrics, auth middleware
  server/           — HTTP server implementations
    index.ts        — Barrel re-exports
    context-middleware.ts — Request-context & principal AsyncLocalStorage middleware
    event-store.ts  — BoundedInMemoryEventStore (512-event per-session SSE resumability)
    http-oauth-setup.ts — OAuth 2.1 metadata & middleware bootstrap
    http-transport.ts — HttpTransport class (Express app, DNS rebinding protection, CORS, security headers, rate limiting, auth)
    protocol-handlers.ts — Streamable HTTP stateful/stateless + Legacy SSE transport dispatch and sweep timer
    protocol-route-handlers.ts — Express route registration, session ownership (`verifySessionOwner`), and capacity guards
    session-creator.ts — Stateful Streamable HTTP & Legacy SSE session factory
    legacy-sse.ts   — LegacySSEServerTransport (MCP 2024-11-05)
  index.ts          — Barrel re-export
```

**Key design decisions:**

- **HTTP home** — HTTP transport is `src/transports/http/`. Server setup is `src/server/mcp-server/`.
- **Dual-protocol** — Both `@modelcontextprotocol/node` (`NodeStreamableHTTPServerTransport` / `createMcpHandler`) and `LegacySSEServerTransport` share the same Express app
- **Built-in rate limiting** — 100 requests per 60-second fixed window (`MCP_RATE_LIMIT_MAX`, default 100), 10,000-key cap, keyed strictly by SHA-256 of the client IP (ignoring `Authorization` headers to prevent fake-token rotation DoS). The limiter runs before authentication.
- **Server timeouts** — Request (120s), keep-alive (65s), and headers (66s) for DoS mitigation
- **Session isolation & ownership** — Stateful sessions store `NodeStreamableHTTPServerTransport` and `LegacySSEServerTransport` instances, dispatch by transport instance type, and enforce principal ownership (`verifySessionOwner`, `403 Forbidden` on cross-principal reuse); `createMcpHandler` uses `legacy: 'stateless'` in `--stateless` mode and `legacy: 'reject'` in stateful mode (while Express route guards reject Legacy SSE `/sse` and `/messages` requests in stateless mode)

---

## Configuration Reference

| CLI Flag                             | Env Variable                      | Default               | Description                                                |
| ------------------------------------ | --------------------------------- | --------------------- | ---------------------------------------------------------- |
| `--transport <type>`                 | `TRANSPORT`                       | `stdio`               | Transport type (`stdio` or `http`)                         |
| `--http`                             | —                                 | —                     | Alias for `--transport http`                               |
| `--stdio`                            | —                                 | —                     | Alias for `--transport stdio`                              |
| `--port <number>`                    | `PORT`                            | `3000`                | HTTP port                                                  |
| `--server-host <host>`               | `MCP_HOST` or `HOST`              | `localhost`           | Bind address (`0.0.0.0` for containers)                    |
| `--stateless`                        | `STATELESS`                       | `false`               | Disable session management                                 |
| `--enable-hsts`                      | `MCP_ENABLE_HSTS`                 | `false`               | Enable Strict-Transport-Security header                    |
| `--cors-origin <origins>`            | `CORS_ORIGIN` (fallback: `MCP_CORS_ORIGIN`) | (blank)     | CORS allowed origins (comma-separated)                     |
| `--oauth-enabled`                    | `OAUTH_ENABLED`                   | `false`               | Enable OAuth 2.1 authentication                            |
| `--auth-token <token>`               | `MCP_AUTH_TOKEN`                  | —                     | Bearer token for authentication                            |
| `--auth-scopes <scopes>`             | `MCP_AUTH_SCOPES`                 | `read`                | Comma-separated scopes granted to static Bearer token requests |
| `--oauth-issuer <url>`               | `OAUTH_ISSUER`                    | —                     | OAuth issuer URL                                           |
| `--oauth-audience <aud>`             | `OAUTH_AUDIENCE`                  | —                     | Expected JWT audience claim                                |
| `--oauth-jwks-uri <url>`             | `OAUTH_JWKS_URI`                  | —                     | JWKS endpoint for token verification                       |
| `--oauth-clock-tolerance <seconds>`  | `OAUTH_CLOCK_TOLERANCE`           | `60`                  | Clock skew tolerance for JWT validation                    |
| `--oauth-allow-plaintext-loopback`   | `OAUTH_ALLOW_PLAINTEXT_LOOPBACK`  | `false`               | Allow plain HTTP for loopback interfaces                   |
| `--trust-proxy`                      | `TRUST_PROXY`                     | `false`               | Trust X-Forwarded-* headers                                |
| `--public-origin <url>`              | `PUBLIC_ORIGIN`                   | —                     | Public HTTP origin for RFC 9728 OAuth metadata & Host allowlisting |
| `--archive-older-than-days <n>`      | `ARCHIVE_OLDER_THAN_DAYS`         | `0`                   | Archive entries older than days (0 = disabled)             |
| `--prune-older-than-days <n>`        | `PRUNE_OLDER_THAN_DAYS`           | `0`                   | Soft-delete entries older than days (0 = disabled)         |
| `--hard-delete-older-than-days <n>`  | `HARD_DELETE_OLDER_THAN_DAYS`     | `0`                   | Hard-delete entries older than days                        |
| `--prune-importance-threshold <val>` | `PRUNE_IMPORTANCE_THRESHOLD`      | `0.15`                | Threshold for importance pruning                           |
| `--prune-dry-run`                    | `PRUNE_DRY_RUN`                   | `false`               | Dry run for auto-pruning                                   |
| `--prune-exclude-tags <tags>`        | `PRUNE_EXCLUDE_TAGS`              | —                     | Tags to exclude from pruning                               |
| `--briefing-entries <n>`             | `BRIEFING_ENTRY_COUNT`            | `3`                   | Journal entries in briefing                                |
| `--briefing-commits <n>`             | `BRIEFING_COMMIT_COUNT`           | `3`                   | Number of commits to include in briefing                   |
| `--briefing-summaries <n>`           | `BRIEFING_SUMMARY_COUNT`          | `1`                   | Session summaries in briefing                              |
| `--briefing-include-team` / `--no-briefing-include-team` | `BRIEFING_INCLUDE_TEAM` | `false` | Include team DB entries in briefing |
| `--briefing-issues <n>`              | `BRIEFING_ISSUE_COUNT`            | `0`                   | Issues to list in briefing (0 = hide)                      |
| `--briefing-prs <n>` / `--briefing-pr-count <n>` | `BRIEFING_PR_COUNT`   | `0`                   | PRs to list in briefing (0 = hide unless `BRIEFING_PR_STATUS=true`; `--briefing-prs` wins when both are set) |
| `--briefing-pr-status` / `--no-briefing-pr-status` | `BRIEFING_PR_STATUS` | `false` | Show PR status breakdown (open/merged/closed) |
| `--briefing-milestones <n>`          | `BRIEFING_MILESTONE_COUNT`        | `3`                   | Milestones to list in briefing (0 = hide entirely)         |
| `--briefing-importance-threshold <v>`| `BRIEFING_IMPORTANCE_THRESHOLD`   | `0.3`                 | Min importance to show in briefing                         |
| `--rules-file <path>`                | `RULES_FILE_PATH`                 | —                     | Path to user rules file served by `memory://rules`         |
| `--skills-dir <path>`                | `SKILLS_DIR_PATH`                 | —                     | Path to user skills directory served by `memory://skills`  |
| `--briefing-workflows <n>`           | `BRIEFING_WORKFLOW_COUNT`         | `0`                   | Workflow runs to list in briefing (0 = hide)               |
| `--briefing-workflow-status` / `--no-briefing-workflow-status` | `BRIEFING_WORKFLOW_STATUS` | `false` | Show workflow status breakdown in briefing |
| `--briefing-copilot` / `--no-briefing-copilot` | `BRIEFING_COPILOT_REVIEWS` (alias `BRIEFING_COPILOT`) | `false` | Aggregate Copilot review state in briefing |
| `--briefing-graph` / `--no-briefing-graph` | `BRIEFING_GRAPH`            | `true`                | Relationship graph pivots & linkage hints in briefing      |
| `--briefing-insights` / `--no-briefing-insights` | `BRIEFING_INSIGHTS`   | `true`                | Insights row (GitHub repo stats/traffic + analytics digest) in briefing |
| `--workflow-summary <text>`          | `MEMORY_JOURNAL_WORKFLOW_SUMMARY` | —                     | Free-text workflow summary served by `memory://workflows` resource |
| `--db <path>`                        | `DB_PATH`                         | `./memory_journal.db` | Custom SQLite database file path                           |
| `--database <path>`                  | `DB_PATH`                         | `./memory_journal.db` | Alias for `--db <path>`                                    |
| `--team-db <path>`                   | `TEAM_DB_PATH`                    | —                     | Shared team database file path                             |
| `--team-database <path>`             | `TEAM_DB_PATH`                    | —                     | Alias for `--team-db <path>`                               |
| `--additional-team-dbs <json>`       | `ADDITIONAL_TEAM_DBS`             | —                     | Additional team databases (JSON format)                    |
| `--team-default-role <role>`         | `TEAM_DEFAULT_ROLE`               | `denied`              | Default role for new team members                          |
| `--team-admin <id>`                  | `TEAM_ADMIN`                      | —                     | Bootstrap admin ID for team database                       |
| `--audit-log <path>`                 | `AUDIT_LOG_PATH`                  | —                     | Enable audit logging to file                               |
| `--audit-redact` / `--no-audit-redact` | `AUDIT_REDACT`                  | `redact=true`         | Enable or disable secret redaction in audit log (`redact=true` by default) |
| `--audit-reads`                      | `AUDIT_READS`                     | `false`               | Log read operations                                        |
| `--audit-log-max-size <bytes>`       | `AUDIT_LOG_MAX_SIZE`              | `10485760 (10MB)`     | Max audit log file size before rotation                    |
| `--tool-filter <preset>`             | `MEMORY_JOURNAL_MCP_TOOL_FILTER` (config: `toolFilter`) | `(none — all tools enabled)` | Filter tools (`full`, `codemode`, `starter`, `essential`, `readonly`) |
| `--instruction-level <level>`        | `INSTRUCTION_LEVEL`               | `detailed`            | Server instruction verbosity (`essential`, `detailed`, `full`) |
| `--max-tool-input-elements <count>`  | `MAX_TOOL_INPUT_ELEMENTS`         | `25000`               | Max elements allowed in tool input arrays/objects          |
| `--agent-healing` / `--no-agent-healing` | `MCP_AGENT_HEALING`           | `healing=true`        | Enable or disable autonomous agent self-healing error guidance (`healing=true` by default) |
| `--default-project <project>`        | `DEFAULT_PROJECT_NUMBER`          | —                     | Default project number for entries                         |
| `--default-workspace-id <id>`        | `DEFAULT_WORKSPACE_ID`            | — (unset; CWD/registry resolved, runtime fallback 'default') | Default workspace ID for isolating journal entries         |
| `--auto-rebuild-index`               | `AUTO_REBUILD_INDEX`              | `false`               | Auto-rebuild vector index on startup                       |
| `--auto-upgrade-vectors`             | `AUTO_UPGRADE_VECTORS`            | `false`               | Opt large corpora (`> 1,000` entries) into background v1→v2 vector format upgrade on startup |
| `--embedding-model <model>`          | `EMBEDDING_MODEL`                 | `Xenova/all-MiniLM-L6-v2` | HuggingFace embedding model ID                         |
| `--metrics-export <format>`          | `METRICS_EXPORT`                  | —                     | Enable Prometheus metrics export                           |
| `--persist-metrics`                  | `PERSIST_METRICS`                 | `false`               | Persist metrics across restarts                            |
| `--metrics-path <path>`              | `METRICS_PATH`                    | —                     | File path for persisted metrics JSON state                 |
| `--metrics-port <port>`              | `MJ_METRICS_PORT`                 | `9465` (when prometheus export enabled) | Standalone HTTP port for `/metrics` endpoint |
| —                                    | `MJ_METRICS_HOST`                 | `127.0.0.1`           | Bind host for standalone Prometheus `/metrics` server      |
| —                                    | `MCP_RATE_LIMIT_MAX`              | `100`                 | Max HTTP requests per 60-second fixed window, keyed strictly by SHA-256 of the client IP (ignoring `Authorization` headers). Runs before authentication. 10,000-key cap. |
| `--config <path>`                    | `MEMORY_JOURNAL_CONFIG`           | —                     | Load configuration from `.yaml`, `.yml`, or `.json` file   |
| `--dump-config`                      | —                                 | `false`               | Print resolved configuration and exit                      |
| `--log-level <level>`                | `LOG_LEVEL`                       | `info`                | Logging level (`debug`, `info`, `warning`, `error`)        |
| `--json`                             | —                                 | `false`               | Output structured JSON                                     |
| `--codemode-max-result-size <bytes>` | `CODE_MODE_MAX_RESULT_SIZE`       | `102400`              | Max bytes returned by code execution                       |
| `--codemode-internal-full-access`    | `CODEMODE_INTERNAL_FULL_ACCESS`   | `false`               | Bypass tool filter constraints within the Code Mode sandbox (all groups accessible via mj.*) |
| `--allowed-io-roots <paths>`         | `ALLOWED_IO_ROOTS`                | —                     | Comma-separated paths allowed for I/O operations           |

> [!TIP]
> For full `/metrics` endpoint authentication, standalone port `9465` fail-closed rules, Prometheus/Grafana/Loki/Datadog setup, and JSONL forensic auditing, see [Observability](Observability) and [Audit Trail](Audit-Trail).

---

**Next:** Learn about [Configuration](Configuration) or check [Security](https://github.com/neverinfamous/memory-journal-mcp/blob/main/SECURITY.md).
