---
aliases: [Investor Sentiment, Twitter Sentiment, Social Media Analytics]
tags: [concept, finance, social-media]
---

# Social Media Sentiment

## Overview
**Social Media Sentiment** is the quantified representation of subjective information—opinions, emotions, and attitudes—expressed by the public on platforms like Twitter, Stocktwits, or Reddit. 

In financial modeling, this extracted emotion is considered a discrete "state variable" bearing legitimate predictive power over mass market actions. 

## The Mathematical Pipeline
To convert raw text into a useable financial predictor, a standardized three-step formulation pipeline (Dataset $\rightarrow$ Mining $\rightarrow$ Aggregation) must be executed. 

### 1. Vector Mining ($M$)
Raw textual data ($T_i$) is mathematically mapped into a discrete feature space using dictionaries or NLP transformers like FinBERT. This results in an assigned categorical polarity output (e.g., $+1$ for Bullish, $-1$ for Bearish) or a set of probabilities:
$$P(c | T_i)$$

### 2. Market Aggregation ($A$)
To form a cohesive "Index" usable for correlation, these individual vectors must be structurally aggregated over a unified timeframe $t$.
A simple polarity ratio aggregation:
$$Sentiment_t = \frac{N_{bullish} - N_{bearish}}{N_{bullish} + N_{bearish}}$$
A weighted aggregation model (which adjusts the sentiment's impact based on the financial influence metric $w_i$ of the specific user posting it):
$$Sentiment_t = \sum_{i=1}^{m} w_i \cdot Polarity(T_i)$$

### 3. Econometric Correlation ($Y$)
This derived $Sentiment_t$ variable is then plugged into larger Vector Autoregression or DNN models to observe the resulting $Y_t$ market fluctuation. 

## Related References
- **Impact Analysis**: [[Social media sentiment and market behavior (Affuso 2019)]] proved the immense economic impact of these metrics, while [[News vs. Social Media (Kim-Hahm 2025)]] and [[Forecasting stock market volatility (Saravanos 2025)]] refined the models specifically to Twitter and Big Tech usage.
- **Aggregation Math**: See [[Methods for aggregating investor sentiment (Liu 2024)]] for an explanation of why the $A$ pipeline equations are the primary point of failure in modern models.
- **NLP Underpinning — Classical**: The initial $M$ step uses [[FinBERT]].
- **NLP Underpinning — Modern (2024–2025)**: LLM-based mining via [[Large Language Models in Finance]] and [[FinLlama (Konstantinidis 2024)]] supersedes FinBERT on sentiment F1.
- **Retail-Attention Caveat**: [[WSB Retail Attention (Long 2024)]] shows high social-media attention on a stock predicts *retail buying*, but those retail trades then underperform. Naive "high sentiment → BUY" is a losing strategy; fade-the-hype is empirically justified.
- **Cross-Asset Propagation**: Sentiment shocks propagate across related tickers. See [[Graph Neural Networks for Finance]] to model this contagion.
- **Downstream Signal Generation**: See [[Reinforcement Learning for Trading]] for RL-based agents that consume aggregated sentiment, and [[Time Series Foundation Models]] for zero-shot price forecasters that accept sentiment as an exogenous covariate.

## Attention Is Not Sentiment

Recent literature, especially [[The Social Signal (2024)]], shows that attention and
sentiment must be modeled separately. Attention measures how much a ticker is discussed;
sentiment measures the direction of the discussion. They can predict opposite market
effects:

- sentiment can carry positive information,
- attention can indicate overreaction and later reversal.

For CrowdSignal, this means the model should include separate attention z-score,
attention velocity, source-level attention, and sentiment features instead of treating
post volume as just a confidence booster.
