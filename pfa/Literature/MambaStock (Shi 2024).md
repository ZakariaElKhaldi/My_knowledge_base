---
aliases: [Shi 2024, MambaStock]
tags: [source/paper]
year: 2024
authors: "Shi, Zhuangwei"
arxiv: 2402.18959
---

# MambaStock: Selective State Space Model for Stock Prediction

## Summary
Shi applies the **Mamba selective state-space architecture** (originally for language modeling) to stock-price prediction, showing it outperforms LSTM, Transformer, and classical time-series baselines across multiple tickers **without any manual feature engineering**. Key operational advantage: Mamba's linear-time sequence modeling handles arbitrarily long histories (years of daily data) on a single GPU, where a transformer would OOM or require patching.

## Methodology & Mathematical Model

### 1. State-Space Core
A continuous-time state-space model:
$$h'(t) = A h(t) + B x(t), \quad y(t) = C h(t)$$
Discretized via zero-order hold with learnable step size $\Delta$:
$$\bar{A} = \exp(\Delta A), \quad \bar{B} = (\Delta A)^{-1}(\exp(\Delta A) - I) \cdot \Delta B$$

### 2. Selectivity Mechanism
Unlike earlier SSMs (S4), Mamba's matrices $\bar{B}, C, \Delta$ are **functions of the input** $x_t$, making the recurrence content-aware:
$$\bar{B}_t = \text{Linear}_B(x_t),\ C_t = \text{Linear}_C(x_t),\ \Delta_t = \text{softplus}(\text{Linear}_\Delta(x_t))$$
This lets the model selectively "remember" or "forget" specific timesteps — something an LSTM does via gates and a transformer does via attention, but Mamba does in $O(L)$ via parallel associative scan.

### 3. Input Representation for Stocks
Features per timestep: OHLC + volume + log-returns. No manual technical indicators, no sentiment, no dictionary features. The model learns its own representations from raw price sequences.

### 4. Training
- Loss: MSE on next-day closing price.
- Optimizer: Adam, lr=1e-3, cosine schedule.
- Reported to match or beat LSTM/Transformer baselines on SSE Composite, CSI 300, and selected US equities.

## Why It Matters for CrowdSignal
The project's current XGBoost predictor needs 50+ historical `SignalSnapshot` rows per ticker (cold-start blocker). A Mamba model trained globally across all tickers would generalize — a new ticker inherits learned dynamics from the trained-on tickers, eliminating cold start.

**Caveat:** MambaStock as published uses only price features. For CrowdSignal, we'd extend the input tensor with per-timestep sentiment aggregates (similar to the [[DDQN Sentiment Trading (Hirchoua 2024)]] state design).

## Related References
- [[Time Series Foundation Models]]: Parent concept — Mamba is the linear-time alternative to transformers.
- [[Deep Learning Models]]: LSTM is the generation Mamba supersedes.
- [[Stock Price Prediction Optimized Deep Learning (Mu 2023)]]: Direct LSTM baseline; Mamba avoids the Sparrow Search hyperparameter overhead.
