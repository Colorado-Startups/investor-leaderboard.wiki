# Dual-Pillar Scoring (`Venturus`)

Venturus is a Hero Agent run by Colorado Startups. It is read-only, powered by AI, can make mistakes, and answers only from Colorado Investor Leaderboard data.

```mermaid
flowchart LR
  L1["Layer 1: Verified Investor Directory (A to Z)"] --> Q["2D Capital Proof x Investor Karma"]
  L2["Layer 2: 3-Yr Colorado-Only Capital ($) (March -> April, 90d purge)"] --> Q
  L3["Layer 3: Investor Karma (C=3.0, m=10, 24m decay, N>=5 top-public)"] --> Q
```

## Pillar 1: 3-Year Verified Colorado-HQ Capital Deployed (`$`)

| Rule | Policy |
| --- | --- |
| Qualifying scope | Only capital deployed into companies headquartered in Colorado at the time of investment qualifies |
| Out-of-state deals | Excluded and rejected at Proof Vault intake (`colorado_only = 1`) |
| Intake month | March via private Cloudflare D1 intake (`/api/proof/intake`) |
| Reveal month | Early April after Paul verifies qualifying deployments |
| Raw deal sheet purge | Raw D1 Proof Vault rows purge `90` days post-publish (`/api/proof/purge` and weekly cron) |
| Public output | Verified USD ranges (`formatProofRangeUsd`) and percentiles only; zero private deal sheets in git |

## Pillar 2: 7-Criteria Investor Karma

| Parameter | Value | Purpose |
| --- | ---: | --- |
| Prior Mean (`C`) | `3.00` | Fixed midpoint so gated caution rows never shift public standings |
| Shrinkage Weight (`m`) | `10` | Dampens small-sample rating spikes |
| Recency Half-Life | `24` months | Exponential time decay (`0.5^(months/24)`) keeps scores current |
| Public Quorum (`N`) | `5` | Minimum account-verified ratings before any tier publishes |
| Visibility Default | `top-public` | Top 3 positive tiers publish; `< 2.80` tiers stay member-gated on Guildalf |
| Verification | `Account + Turnstile` | Verified Colorado Startups account (`X-CS-Verified-Session` with immutable `sub`) plus Cloudflare Turnstile |
| Rate Anchor & Quest Hook | `#rate-karma` | `karma-investors` (`karma_investors` in D1) at `https://coloradostartups.org/investors/rate/#rate-karma`; one active rating per investor per account, updatable anytime, prefilled via `GET /api/ratings/mine` |

### Seven Weighted Criteria (`sum = 1.00`)

| Criterion ID | Label | Weight |
| --- | --- | ---: |
| `founder_friendliness` | Founder Friendliness & Terms | `0.20` |
| `process_speed` | Speed & Clarity of Process | `0.15` |
| `post_invest_support` | Post-Investment Support | `0.15` |
| `colorado_commitment` | Colorado Ecosystem Commitment | `0.15` |
| `domain_insight` | Domain & Strategic Insight | `0.15` |
| `follow_on_network` | Follow-On & Co-Investor Network | `0.10` |
| `communication_trust` | Communication & Trust | `0.10` |

### Five Rating Tiers

| Tier ID | Label | Score Range | Public in `top-public` |
| --- | --- | --- | --- |
| `peak-backer` | Peak Backer | `4.30` to `5.00` | Yes |
| `basecamp-ally` | Basecamp Ally | `3.60` to `4.29` | Yes |
| `trail-partner` | Trail Partner | `2.80` to `3.59` | Yes |
| `rocky-path` | Rocky Path | `2.00` to `2.79` | No (member-gated) |
| `greedy-goblin` | Greedy Goblin | `1.00` to `1.99` | No (member-gated) |
