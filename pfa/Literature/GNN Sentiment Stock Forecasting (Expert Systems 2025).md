---
aliases: [GNN Sentiment 2025, Expert Systems GNN]
tags: [source/paper]
year: 2025
journal: "Expert Systems with Applications"
doi: 10.1016/j.eswa.2025.128... (S0957417425020445)
---

# GNN-Based Social Media Sentiment Analysis for Stock Market Forecasting and Trading

## Summary
This 2025 paper builds a unified pipeline: **social-media posts → FinBERT sentiment → per-ticker node features → Graph Neural Network with cross-asset edges → direction prediction**. The GNN layer explicitly models how sentiment shocks on one ticker propagate to its graph neighbors (sector peers, co-mentioned stocks, supply-chain partners), something that per-ticker models miss. Trading-simulation results show consistent outperformance over standalone LSTM / XGBoost sentiment models.

## Methodology & Mathematical Model

### 1. Graph Construction
Nodes: tickers. Edges weighted by:
- **Sector co-membership** (GICS)
- **Historical return correlation** over rolling window
- **Social co-mention frequency** — posts that mention two tickers in the same comment
The final adjacency $A$ is the element-wise max of the three normalized matrices.

### 2. Node Features
For each ticker $i$ at time $t$:
$$h_i^{(0)} = [\text{OHLCV}_i,\ \text{RSI}_i,\ \text{MACD}_i,\ \bar{s}_i,\ \text{postCount}_i]$$
where $\bar{s}_i$ is the FinBERT-aggregated sentiment over the last hour.

### 3. Graph Convolutional Update
Layer $l+1$:
$$H^{(l+1)} = \sigma\!\left(\hat{A} H^{(l)} W^{(l)}\right), \quad \hat{A} = D^{-1/2}(A + I) D^{-1/2}$$
Sentiment at ticker $i$ now *leaks* into predictions for neighbor $j$ via $\hat{A}_{ij}$.

### 4. Prediction Head
$$\hat{y}_i = \text{softmax}(W_{\text{out}} h_i^{(L)}) \in \Delta^2 \text{ over } \{\text{UP, DOWN, FLAT}\}$$

### 5. Backtest Results (Paper's Claim)
- GNN + sentiment > LSTM + sentiment > XGBoost + sentiment > price-only baselines.
- Lift is largest during market-wide shocks where contagion matters (COVID, 2022 rate hikes).
- Sharpe improvement: ~0.3–0.5 absolute over independent-asset baselines.

## Why It Matters for CrowdSignal
Current backend treats each watchlist ticker independently — no mechanism for "bad news on NVDA drags AMD sentiment too." Adding a GNN layer would:
1. Require building a sector + co-mention graph from existing `SocialPost.ticker` data.
2. Replace or augment the per-ticker XGBoost with a single global GNN.
3. Enable contagion detection relevant to [[Pump and Dump]] cross-contamination.

## Related References
- [[Graph Neural Networks for Finance]]: Parent concept note.
- [[Social Media Sentiment]]: Node feature source.
- [[FinBERT]]: Per-post sentiment extractor.
- [[DASF-Net (2025)]]: Contemporary GNN paper with diffusion-based propagation.

## Benchmark Update

Source checked: https://www.sciencedirect.com/science/article/pii/S0020025525006887

The implementation takeaway is to treat GNNs as a second-stage model after the benchmark
layer is complete. CrowdSignal already computes co-movement and archetype edges, but it
does not yet train a graph model. A fair future benchmark should compare:

- independent ticker model,
- sector graph,
- return-correlation graph,
- social co-mention graph,
- combined graph.

The correct direct metric should be Sharpe, F1/AUC, and trading return, not graph-edge
correlation alone.
