# Retail Attention on Earnings Announcement Days (2024)

Source: https://www.sciencedirect.com/science/article/abs/pii/S221463502400073X

## Core Finding

This paper uses StockTwits to build a direct measure of retail attention around earnings
announcements. It separates firm-level abnormal retail attention from market-level
abnormal attention. The paper reports that firm-level abnormal retail attention
strengthens immediate earnings price response, while market-level abnormal attention can
weaken the immediate response.

## Implementation Implication

CrowdSignal should not use one undifferentiated attention metric. The implementation
should separate:

- ticker-specific attention,
- market-wide attention,
- source-specific attention,
- event-window attention.

This helps explain why some CrowdSignal days/tickers work and others collapse into
noise.

## Metrics To Add

| Metric | Purpose |
|---|---|
| firm_attention_z | Ticker-specific abnormal attention |
| market_attention_z | Whole-market abnormal attention |
| firm_minus_market_attention | Isolates ticker-specific attention |
| CAR `[0,+1]` | Immediate event response |
| CAR `[2,+75]` | Longer drift/reversal test for future daily data |

