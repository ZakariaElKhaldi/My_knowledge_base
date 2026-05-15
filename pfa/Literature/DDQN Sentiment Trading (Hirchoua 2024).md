---
aliases: [Hirchoua 2024, DDQN Sentiment]
tags: [source/paper]
year: 2024
authors: "Hirchoua, Badr and Ouhbi, Brahim and Frikh, Bouchra"
journal: "Information (MDPI)"
doi: 10.3390/info15080473
---

# Algorithmic Trading Using Double Deep Q-Networks and Sentiment Analysis

## Summary
This paper demonstrates that augmenting a **Double Deep Q-Network (DDQN)** trading agent's state with sentiment features extracted from 10-K filings and news materially improves risk-adjusted returns. Compared to a pure-price-history DDQN baseline, the sentiment-augmented agent achieves a **70% higher cumulative reward** and lifts the **Calmar ratio from 0.9 to 1.3** on out-of-sample testing.

## Methodology & Mathematical Model

### 1. MDP Formulation
- **State $s_t$:** concatenation of OHLCV window + technical indicators + FinBERT sentiment score + document volume.
$$s_t = [P_{t-k:t},\ \text{RSI}_t,\ \text{MACD}_t,\ S_{t-k:t},\ V_{t-k:t}]$$
- **Action $a_t \in \{\text{BUY}, \text{HOLD}, \text{SELL}\}$**
- **Reward $r_t = (\text{portfolio}_{t+1} - \text{portfolio}_t) - c \cdot |\Delta\text{position}|$** (transaction-cost aware).

### 2. DDQN Update Rule
Standard DQN overestimates Q-values by coupling action selection and evaluation. DDQN decouples them:
$$y^{\text{DDQN}}_t = r_t + \gamma\, Q_{\theta^-}\!\left(s_{t+1},\ \arg\max_{a'} Q_\theta(s_{t+1}, a')\right)$$
$$\mathcal{L}(\theta) = \mathbb{E}\left[(y^{\text{DDQN}}_t - Q_\theta(s_t, a_t))^2\right]$$
Target network $\theta^-$ updated every $\tau$ steps; experience replay buffer of $10^6$ transitions.

### 3. Sentiment Integration
The ablation is the paper's central contribution. Two identical DDQN architectures trained:
- **Baseline:** state = price-only features.
- **Augmented:** state = price features + FinBERT-derived sentiment score from 10-K + news.

Both trained on 2014–2020 S&P 500 data; tested 2021–2022.

### 4. Key Results
| Metric            | Baseline | Augmented | Δ    |
| ----------------- | -------- | --------- | ---- |
| Cumulative reward | 1.0×     | 1.7×      | +70% |
| Calmar ratio      | 0.9      | 1.3       | +44% |
| Max drawdown      | Higher   | Lower     | —    |
| Sharpe            | ~1.0     | ~1.4      | +40% |

## Limitations
- Evaluated on large-cap US equities only; small-cap / crypto behavior untested.
- 10-K sentiment updates infrequently (quarterly); limits responsiveness vs. social-media-sentiment alternative.
- Sentiment signal is a single scalar; no source-weighting or time-decay (contrast with [[Methods for aggregating investor sentiment (Liu 2024)]]).

## Related References
- [[Reinforcement Learning for Trading]]: Parent concept for DDQN.
- [[FinBERT]]: Sentiment extractor used to build the augmented state.
- [[Social Media Sentiment]]: A richer alternative signal source than 10-K (this paper uses 10-K; social is higher-frequency).
- [[Stock Price Prediction FinBERT-Enhanced (Ruan 2025)]]: Supervised counterpart — same sentiment features, different learning paradigm.
