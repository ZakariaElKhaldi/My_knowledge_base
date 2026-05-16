# Place Your Bets? The Value of Investment Research on Reddit's WallStreetBets (Bradley 2024)

Source: https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3806065

## Core Finding

Bradley, Hanousek, Jame, and Xiao study WallStreetBets due-diligence recommendations.
The paper reports that before the GameStop short squeeze, WSB recommendations predicted
returns and cash-flow news. After GameStop, the informativeness declined, especially for
attention-grabbing reports.

## Implementation Implication

CrowdSignal needs regime splits and crowd-quality filters. A high-attention social
signal should not automatically be treated as high-quality information.

Useful implementation features:

- pre/post regime indicator,
- due-diligence quality proxy,
- attention-grabbing/hype flag,
- agreement between original post and comments,
- author concentration and repeat-author indicators.

## Metrics To Add

| Metric | Purpose |
|---|---|
| regime_split_result | Tests whether signal quality changes by market/social regime |
| attention_quality_filter | Separates informative posts from hype-heavy posts |
| one_month_return | Future comparison if daily long-horizon data is added |
| event_hpr | Practical holding-period return after recommendation-like events |

