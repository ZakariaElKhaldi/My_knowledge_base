# Social Media Attention, Stock Returns and Retail Trades (Hu and Yan 2024)

Source: https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4861540

## Core Finding

Hu and Yan study abnormal Reddit WallStreetBets attention and its relationship with
stock returns and retail trading. The paper reports that high Reddit attention is
associated with higher cumulative returns and retail trading activity. Around earnings
announcements, abnormal social media attention helps diffuse firm information among
retail investors.

## Implementation Implication

CrowdSignal should treat abnormal attention as an event, not only as a model feature.
The benchmark should compute event-window returns around attention spikes and compare
those returns with a market benchmark.

## Metrics To Add

| Metric | Purpose |
|---|---|
| abnormal_attention_event | Marks a Reddit/retail discussion spike |
| CAR `[0,+1]` | Immediate event response |
| CAR `[0,+5]` | Short-term cumulative response |
| HPR | Holding-period return after an attention event |
| retail_attention_return | Return after abnormal social attention |

