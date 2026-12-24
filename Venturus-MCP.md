# Venturus MCP (`io.github.Colorado-Startups/venturus`)

Venturus is a Hero Agent run by Colorado Startups. It is read-only, powered by AI, can make mistakes, and answers only from Colorado Investor Leaderboard data.

```mermaid
flowchart LR
  S1["MCP 2026-07-28 (server/discover)"] --> CORE["Shared mcp/core.ts"]
  S2["MCP 2025-06-18 (initialize)"] --> CORE
  CORE --> HTTP["Cloudflare Worker /mcp/venturus + RFC 9728"]
  CORE --> STDIO["Local Stdio Server (mcp/stdio-server.ts)"]
  CORE --> REG["MCP Registry (io.github.Colorado-Startups/venturus)"]
```

## Protocol Support

| Spec Revision | Handshake Method | Transport |
| --- | --- | --- |
| `2026-07-28` | `server/discover` | Streamable HTTP (`POST /mcp/venturus`) and Stdio |
| `2025-06-18` (plus `2025-11-25`, `2025-03-26`, `2024-11-05`) | `initialize` | Streamable HTTP (`POST /mcp/venturus`) and Stdio |

## Read-Only Tools

| Tool | Purpose |
| --- | --- |
| `search_investors` | Search verified directory firms by query, city, locked region slug, stage, or investor type |
| `match_investor` | Match firms to founder stage, sector, and Colorado Startups region slug |
| `top_deployers` | Report status and window rules for the 3-year Colorado-only capital deployed track |
| `investor_fan_favorites` | Report collecting status, `N >= 5` quorum, `24`-month decay, and `top-public` Karma rules |
| `investor_profile` | Fetch public first-party details for a single investor ID |

## Registry & Verification

| Field | Value |
| --- | --- |
| Registry ID | `io.github.Colorado-Startups/venturus` |
| Remote Streamable HTTP URL | `https://coloradostartups.org/mcp/venturus` |
| Discovery Metadata | `/.well-known/oauth-protected-resource` (`scopes_supported: ["mcp:read"]`) |
| Local Test Suite | `node --test mcp/test-stdio.ts worker/test/worker.test.ts` |
