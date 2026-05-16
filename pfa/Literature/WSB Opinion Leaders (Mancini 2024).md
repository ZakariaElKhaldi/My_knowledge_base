# The Rise and Fall of WallStreetBets: Social Roles and Opinion Leaders (Mancini 2024)

Source: https://arxiv.org/abs/2403.05876

## Core Finding

Mancini et al. identify social roles inside WallStreetBets around the GameStop short
squeeze. The paper reports that opinion leaders were characterized by large risky
investments and constant updates on one stock. It also reports that after the squeeze,
the community changed: no new comparable opinion leaders were found and the community
became less focused on investments.

## Implementation Implication

CrowdSignal should improve its early-adopter and retail-crowd proxies with user-quality
features when identity fields are available.

Do not claim direct "opinion leader" detection unless the dataset contains stable user
identity and repeated activity. Until then, use weaker language:

> early-author concentration

or:

> repeat-poster attention proxy.

## Metrics To Add

| Metric | Purpose |
|---|---|
| unique_author_count | Distinguishes broad crowd attention from one-user spam |
| top_author_share | Detects concentration |
| repeat_author_share | Detects persistent posters |
| early_author_share | Measures early-adopter concentration |

