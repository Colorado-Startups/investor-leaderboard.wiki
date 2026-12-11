# 💎 Investor Leaderboard Wiki (`Venturus`)

```mermaid
flowchart LR
  M["March Private D1 Intake\n3-Yr Colorado-Only Capital\nEmail-Verified Founder Ratings"] -->|"Paul Verifies"| A["April Public Reveal\nVerified Ranges + Bayesian Fan Favs"]
  A --> P["90-Day Worker Purge\nRaw Financials Deleted"]
  A --> W["coloradostartups.org/investors/"]
  A --> K["Venturus MCP\n/mcp/venturus"]
  classDef priv fill:#FEF2F2,stroke:#DC2626,color:#7F1D1D
  classDef pub fill:#ECFDF5,stroke:#059669,color:#065F46
  classDef mcp fill:#F5F3FF,stroke:#7C3AED,color:#4C1D95
  class M,P priv
  class A,W pub
  class K mcp
```

## 📊 KPIs & Tracks

| Track | Measure | Guard |
| --- | --- | --- |
| Verified Capital Deployed | 3-year USD deployed into Colorado companies only | Non-Colorado deals excluded; D1 wall + 90-day purge |
| Founder Rating Rubric | 7 weighted criteria (`1` to `5`, `N >= 5`, Bayesian `m = 10`, `24`-month half-life decay) | `Peak Backer` to `Trail Partner` public at `N >= 5`; caution tiers gated on `community.coloradostartups.org` |
| Shared Leaderboard Engine | Shared `$99` Worker + D1 schema in `Colorado-Startups/startup-leaderboard` | Tracked via [`#8`](https://github.com/Colorado-Startups/investor-leaderboard/issues/8) + [`website#167`](https://github.com/Colorado-Startups/website/issues/167) |
| Web hub | `https://coloradostartups.org/investors/` | First-party source verified |
| Named MCP | `https://coloradostartups.org/mcp/venturus` | `READ_ONLY` keyless Streamable HTTP |
| Discovery | `https://coloradostartups.org/mcp/venturus/server-card` | `/.well-known/ai-catalog.json` (`0.9`) |

## 🤖 Venturus MCP (`READ_ONLY`)

| Tool | Purpose |
| --- | --- |
| `search_investors` | Search firms by words, stage, check size, type, sector, and region |
| `match_investor` | Fit firms to founder stage, check size, sector, and region |
| `top_deployers` | Current honest status of April Colorado-only capital edition |
| `investor_fan_favorites` | Qualified Bayesian Fan Favorites or collecting status |
| `investor_profile` | Public record for one investor firm by id |

## 🎯 Board & Open Trackers

| State | Item | Link |
| --- | --- | --- |
| Board `#23` | Investor Leaderboard Project Board | https://github.com/orgs/Colorado-Startups/projects/23 |
| `Done` | `#1` Directory + rubric + Venturus MCP · `PR #4` 6-region sync · `#5` Visual Wiki | https://github.com/Colorado-Startups/investor-leaderboard/issues/1 |
| `Next` | [`#8`](https://github.com/Colorado-Startups/investor-leaderboard/issues/8) Venturus + 5-tier Engine coordination · `#6` March 2027 intake · `#7` Bayesian Fan Favorites · `PR #3` | https://github.com/Colorado-Startups/investor-leaderboard/issues |

## 🔄 Ecosystem Sync

| Surface | State | Trackers |
| --- | --- | --- |
| Live Hub Integration | Tab #2 (`Investors`) on `coloradostartups.org` nav (`website#234`); unified `81`-firm count parity + 5-tier Founder Rating Rubric (`#167`). | [`Project #23`](https://github.com/orgs/Colorado-Startups/projects/23) · [Issues](https://github.com/Colorado-Startups/investor-leaderboard/issues) |
| Community Integration | Connected with open-source [`Colorado-Startups/guildalf`](https://github.com/Colorado-Startups/guildalf) (gates `Rocky Path` & `Greedy Goblin` caution tiers) | [`Project #30`](https://github.com/orgs/Colorado-Startups/projects/30) |
