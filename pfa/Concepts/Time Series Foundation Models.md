---
aliases: [TimesFM, PatchTST, Mamba, State Space Models, Foundation Models]
tags: [concept, time-series, transformer, model]
---

# Time Series Foundation Models

## Overview
**Foundation models for time series** are large pretrained models that forecast any univariate series zero-shot, without per-ticker retraining. They break a decade of "each stock needs its own LSTM." 2024–2025 candidates:

1. **PatchTST** (ICLR 2023) — channel-independent transformer on patched sub-series; simple, strong baseline.
2. **TimesFM** (Google, 2024–2025) — 200M-param decoder transformer pretrained on 100B real-world time-points; zero-shot forecasts outperform fine-tuned models on many series.
3. **MambaStock** — selective state-space model (Mamba) applied to stock prediction; linear-time complexity vs. transformer's quadratic.

See [[MambaStock (Shi 2024)]].

## Mathematical Foundations

### 1. Patching (PatchTST)
Instead of tokenizing per time-step, PatchTST splits a length-$L$ series into $N$ patches of length $P$:
$$x^{(p)} = [x_{iP+1}, \dots, x_{(i+1)P}], \quad i = 0, \dots, N-1$$
Each patch becomes a transformer token. Benefits: **quadratic attention cost reduced by $P^2$**, local semantics preserved, long horizons accessible. Reported ~21% MSE reduction vs. other transformer baselines.

**Channel Independence:** each ticker/variate processed by the *same* shared transformer weights but as separate inputs. Prevents noisy cross-variate leakage.

### 2. Selective State Space (Mamba)
Generalized state-space:
$$h_t = \bar{A} h_{t-1} + \bar{B} x_t, \quad y_t = C h_t$$
where $(\bar{A}, \bar{B})$ depend on input $x_t$ (the "selective" part), letting the model focus on relevant timesteps. Computed in parallel via associative scan, giving $O(L)$ time vs. $O(L^2)$ attention. Strong on long, noisy series.

### 3. Zero-Shot Foundation Forecasting (TimesFM)
Pretrained on diverse series, TimesFM conditions on a context window $(x_{1:L})$ and outputs $(x_{L+1:L+H})$ directly — no finance-specific fine-tuning required. Reported 6% better MASE over previous best models at release, #1 on GiftEval leaderboard in Sept 2025.

## Why They Matter for Social Sentiment Systems
Current CrowdSignal uses per-ticker XGBoost trained on historical `SignalSnapshot` rows. Cold-start problem: **a new ticker needs 50+ snapshots before ML activates.** A pretrained foundation model eliminates this — zero-shot forecast from first price tick, and the sentiment score becomes an exogenous covariate rather than a label predictor.

Practical note: pure time-series foundation models don't ingest sentiment directly; they need to be wrapped in a multi-modal fusion layer (sentiment as exogenous regressor) or used as a *component* of a hybrid model.

## Related References
- [[MambaStock (Shi 2024)]]: Direct stock-prediction application of Mamba.
- [[Deep Learning Models]]: Broader category; these are the transformer/SSM subbranch.
- [[Stock Price Prediction Optimized Deep Learning (Mu 2023)]]: Classical LSTM baseline being superseded.
