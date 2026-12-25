# Colorado Investor Leaderboard Wiki (`Venturus`)

Venturus is a Hero Agent run by Colorado Startups. It is read-only, powered by AI, can make mistakes, and answers only from Colorado Investor Leaderboard data (Brand Decision 147, [`Colorado-Startups/brand@v5.10.0`](https://github.com/Colorado-Startups/brand/releases/tag/v5.10.0)).

```mermaid
flowchart LR
  PIN["Colorado-Startups/leaderbeard\n(product.lock + leaderboard.config.yaml)"] --> ENG["worker/ + D1 Schema\n(0001 + 0002)"]
  M["March Private D1 Intake\nPast-Year Amount Invested ($)"] -->|"Paul Verifies"| A["April Public Reveal\nVerified Ranges + 90-Day Purge"]
  R["Verified Account + Turnstile Ratings\n(7 Criteria, N >= 5)"] --> K["5-Tier World Impact Karma\n(C=3.0, m=10, 24m Decay, top-public)"]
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
| [Dual-Pillar Scoring](Dual-Pillar-Scoring) | Past-year Amount Invested (`$`), 90-day Proof Vault purge, and 5-tier World Impact Karma math |
| [Venturus MCP](Venturus-MCP) | Dual-spec `/mcp/venturus` (`2026-07-28` + `2025-06-18`), stdio server, and OIDC `server.json` |

## Architecture & Guardrails

| Layer | Runtime | Public Boundary |
| --- | --- | --- |
| Directory & Validator (`data/`, `scripts/`) | Node 24 strict TypeScript | `93` verified investor firms (`57` street-geocoded after [`PR #23`](https://github.com/Colorado-Startups/investor-leaderboard/pull/23): Caruso Ventures / Engage Colorado directory audit + `website#369` West Slope Angels fix); official HTTPS & SEC URLs only |
| Upstream Engine Pin (`product.lock`, `leaderboard.config.yaml`) | `Colorado-Startups/leaderbeard` | Weekly automated `.github/workflows/bump.yml` PRs |
| Edge Worker & D1 (`worker/`) | Cloudflare Workers + D1 (`0001_init.sql` + `0002_account_unique_ratings.sql`) | Public JSON feeds, verified account-session `sub`-hashed + Turnstile ratings with `/api/ratings/mine`, March/April Proof Vault with 90-day purge |
| MCP Bridge (`mcp/`) | Shared `mcp/core.ts` | Dual-spec Streamable HTTP `/mcp/venturus` and offline `mcp/stdio-server.ts` |

## Board #23 & Ecosystem Links

| State | Item | Link |
| --- | --- | --- |
| Board `#23` | Investor Leaderboard Project Board (ordered `Next` -> `Done`) | [Project #23](https://github.com/orgs/Colorado-Startups/projects/23) |
| `Next` (`P1`) | `#6` Run March 2027 verified 3-year Colorado-only capital deployed intake | [Issue #6](https://github.com/Colorado-Startups/investor-leaderboard/issues/6) |
| `Next` (`P2`) | `#7` Publish Bayesian 7-criteria Investor Karma (`N >= 5` quorum, `m = 10`, `C = 3.0`) | [Issue #7](https://github.com/Colorado-Startups/investor-leaderboard/issues/7) |
| `Done` | [`PR #32`](https://github.com/Colorado-Startups/investor-leaderboard/pull/32) (account-required ratings, `UNIQUE(target_id, rater_hash)`, `/api/ratings/mine`, `0002_account_unique_ratings.sql`), [`PR #31`](https://github.com/Colorado-Startups/investor-leaderboard/pull/31) (Hero Agents rename, `brand@v5.10.0`, Decision 147), [`PR #26`](https://github.com/Colorado-Startups/investor-leaderboard/pull/26) (`d1a2095`, closes `#25`: removed prose dash blocking from `tools/checks.ts`), `PVTI_lADOE8y6T84BvRHlzhTnCeE` ([`PR #23`](https://github.com/Colorado-Startups/investor-leaderboard/pull/23), `93` firms / `57` pins), `7` locked regions ([`PR #22`](https://github.com/Colorado-Startups/investor-leaderboard/pull/22): `therma-caldera` + `helios-mesa`), `Track 12B` (`PR #19`, `29/42` street pins), `S8a` (`PR #13`) + `S8b` (`worker/`, D1 schema, `leaderbeard` pin, 5-tier decay), `#8`-`#12` | [Closed Issues](https://github.com/Colorado-Startups/investor-leaderboard/issues?q=is%3Aissue+is%3Aclosed) |
| Engine | Upstream engine & Claude Directory consolidated on `Colorado-Startups/leaderbeard` | [Leaderbeard Wiki](https://github.com/Colorado-Startups/leaderbeard/wiki) |
| Community Gate | `Rocky Path` and `Greedy Goblin` caution tiers gated on Guildalf | [Project #30](https://github.com/orgs/Colorado-Startups/projects/30) |
| Rate Anchor & Quest Hook | `#rate-karma` (`karma-investors` / `karma_investors`) at `https://coloradostartups.org/investors/rate/#rate-karma`; verified Colorado Startups account required (one active rating per investor per account, updatable anytime, guarded by Cloudflare Turnstile) | [PR #32](https://github.com/Colorado-Startups/investor-leaderboard/pull/32) |
