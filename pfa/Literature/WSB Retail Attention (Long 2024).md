---
aliases: [Long 2024, WSB Attention]
tags: [source/paper]
year: 2024
authors: "Long, Cheng and Lucey, Brian and Yarovaya, Larisa"
journal: "International Review of Financial Analysis"
doi: 10.1016/j.irfa.2024.103708
---

# Social Media Attention and Retail Investor Behavior: Evidence from r/wallstreetbets

## Summary
Long et al. show that **WallStreetBets (WSB) attention predicts retail-investor order imbalances** — specifically buy-imbalances — over the next days. But crucially, **retail trades following WSB attention lose money on average.** The crowd's attention is a *contrarian* signal: when WSB is loudest about a stock, retail pays top-of-cycle prices and subsequently underperforms.

## Methodology & Mathematical Model

### 1. Attention Metric
For each ticker $i$ on day $t$:
$$\text{WSB}_{i,t} = \log(1 + \text{mentions}_{i,t})$$
with tickers extracted via cashtag ($t,GME$) + regex ticker-pattern matching, filtered to S&P 1500 constituents.

### 2. Retail Order Imbalance
Uses TAQ data to compute daily retail buy-sell imbalances:
$$\text{OIB}^{\text{retail}}_{i,t} = \frac{\text{Buy}^{\text{retail}}_{i,t} - \text{Sell}^{\text{retail}}_{i,t}}{\text{Buy}^{\text{retail}}_{i,t} + \text{Sell}^{\text{retail}}_{i,t}}$$

### 3. Predictive Regression
$$\text{OIB}^{\text{retail}}_{i,t+k} = \alpha + \beta \cdot \text{WSB}_{i,t} + \gamma' X_{i,t} + \epsilon_{i,t+k}$$
Controls $X$: price lag, volume, firm size, book-to-market, market sentiment. **Finding:** $\beta > 0$, significant at 1% level, for $k = 1, \dots, 5$ days.

### 4. Return Regression (The Reverse Finding)
$$r_{i,t+k} = \alpha + \delta \cdot \text{WSB}_{i,t} + \gamma' X_{i,t} + \epsilon_{i,t+k}$$
For $k > 0$: $\delta < 0$. Stocks with high WSB attention underperform over subsequent days/weeks.

### 5. Mechanism — Attention-Induced Overpricing
When WSB generates viral attention, retail buys at inflated prices; once the hype fades, mean reversion punishes them. Consistent with "attention-induced buying" behavior in classical finance (Barber & Odean 2008).

## Why It Matters for CrowdSignal
**Critical design warning for the signal engine.** A naive interpretation of "high Reddit sentiment → BUY" is *exactly* the strategy this paper shows loses money. Corrective actions:
1. **Fade extreme hype**: when sentiment + mention-count both exceed a threshold *and* price has already moved >X% on the day, the signal should degrade, not amplify.
2. **Divergence alerts**: the existing [[Pump and Dump]]-style `AlertFlag` in the codebase already flags extreme sentiment — this paper empirically justifies that guardrail.
3. **Time-decay weighting**: the `time_decay_score` in `apps/signals/aggregation.py` helps, but the right move might be an *inverse* weighting when attention is spiking.

## Related References
- [[Social Media Sentiment]]: Foundational concept; this paper is the empirical caveat.
- [[Wisdom of Crowds]]: WSB attention represents *herding* — the failure mode of the Independence Assumption.
- [[The Doge of Wall Street (La Morgia 2023)]]: Weaponized / coordinated version; Long et al. document the organic-herding version.
- [[Distilling wisdom of crowds (Dong 2024)]]: Proposes artificial prediction-market mechanism to filter out this kind of noisy consensus.
