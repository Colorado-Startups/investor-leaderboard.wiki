# Colorado Investor Leaderboard Wiki (`Venturus`)

Venturus is an AI agent run by Colorado Startups.

```mermaid
flowchart LR
  PIN["Colorado-Startups/leaderbeard\n(product.lock + leaderboard.config.yaml)"] --> ENG["worker/ + D1 Schema\n(0001_init.sql)"]
  M["March Private D1 Intake\n3-Yr Colorado-Only Capital"] -->|"Paul Verifies"| A["April Public Reveal\nVerified Ranges + 90-Day Purge"]
  R["Turnstile + Email-Verified Ratings\n(7 Criteria, N >= 5)"] --> K["5-Tier Karma Rubric\n(C=3.0, m=10, 24m Decay, top-public)"]
  ENG --> W["coloradostartups.org/investors/"]
  ENG --> MCP["Venturus MCP\n(/mcp/venturus: 2026-07-28 + 2025-06-18)"]
  classDef pin fill:#EFF6FF,stroke:#2563EB,color:#1E3A8A
  classDef priv fill:#FEF2F2,stroke:#DC2626,color:#7F1D1D
  classDef pub fill:#ECFDF5,stroke:#059669,color:#065F46
  classDef mcp fill:#F5F3FF,stroke:#7C3AED,color:#4C1D95
  class PIN pin
  class M,R priv
  class A,W pub
  class ENG,K,MCP mcp
```

## Wiki Pages

| Page | Covers |
| --- | --- |
| [Home](Home) | Ecosystem overview, Leaderbeard engine pin (`product.lock`), and Board `#23` trackers |
| [Dual-Pillar Scoring](Dual-Pillar-Scoring) | 3-year Colorado-only Capital Deployed (`$`), 90-day Proof Vault purge, and 5-tier Investor Karma math |
| [Venturus MCP](Venturus-MCP) | Dual-spec `/mcp/venturus` (`2026-07-28` + `2025-06-18`), stdio server, and OIDC `server.json` |

## Architecture & Guardrails

| Layer | Runtime | Public Boundary |
| --- | --- | --- |
| Directory & Validator (`data/`, `scripts/`) | Node 24 strict TypeScript | Official first-party HTTPS URLs only; zero raw deal sheets or email addresses |
| Upstream Engine Pin (`product.lock`, `leaderboard.config.yaml`) | `Colorado-Startups/leaderbeard` | Weekly automated `.github/workflows/bump.yml` PRs |
| Edge Worker & D1 (`worker/`) | Cloudflare Workers + D1 (`0001_init.sql`) | Public JSON feeds, Turnstile + hashed D1 ratings, March/April Proof Vault with 90-day purge |
| MCP Bridge (`mcp/`) | Shared `mcp/core.ts` | Dual-spec Streamable HTTP `/mcp/venturus` and offline `mcp/stdio-server.ts` |

## Board #23 & Ecosystem Links

| State | Item | Link |
| --- | --- | --- |
| Board `#23` | Investor Leaderboard Project Board | [Project #23](https://github.com/orgs/Colorado-Startups/projects/23) |
| `Done` | S8a strict Node 24 TypeScript migration + tracked `dist/` | [PR #13](https://github.com/Colorado-Startups/investor-leaderboard/pull/13) |
| `In Progress` | S8b `worker/`, D1 schema, `leaderbeard` pin, and 5-tier / 24m decay rubric | [Issue #11](https://github.com/Colorado-Startups/investor-leaderboard/issues/11) |
| `Next` | March 2027 Colorado-only capital intake and Bayesian Fan Favorites quorum | [Issues #6 & #7](https://github.com/Colorado-Startups/investor-leaderboard/issues) |
| Community Gate | `Rocky Path` and `Greedy Goblin` caution tiers gated on Guildalf | [Project #30](https://github.com/orgs/Colorado-Startups/projects/30) |
