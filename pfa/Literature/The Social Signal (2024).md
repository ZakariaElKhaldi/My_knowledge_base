# The Social Signal (2024)

Source: https://www.sciencedirect.com/science/article/abs/pii/S0304405X2400093X

## Core Finding

This paper studies firm-day social media data from StockTwits, Twitter, and Seeking
Alpha from 2012 to 2021. It separates social media into two different signals:

- **attention**: how much people talk about a firm,
- **sentiment**: whether the discussion is positive or negative.

The important result is that attention and sentiment should not be treated as the same
feature. The paper reports that the first principal component of attention explains 67%
of cross-platform variation, while the first principal component of sentiment explains
39%. It also reports that common attention generally predicts negative next-day abnormal
returns, while common sentiment predicts positive next-day abnormal returns.

## Implementation Implication

CrowdSignal should split attention from sentiment in the benchmark layer:

- attention z-score,
- attention velocity,
- market-level attention,
- firm-level attention,
- sentiment score,
- sentiment direction,
- attention reversal after high-attention days.

This supports the current thesis: attention is a strong force, but not always a bullish
force. High attention can indicate overreaction and later reversal.

## Metrics To Add

| Metric | Purpose |
|---|---|
| attention_z | Detect abnormal firm-level discussion |
| market_attention_z | Separate market-wide noise from ticker-specific attention |
| attention_reversal_return | Test whether high attention reverses later |
| next_day_abnormal_return | Match the paper's return-prediction framing |

