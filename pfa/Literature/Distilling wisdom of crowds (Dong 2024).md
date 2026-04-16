---
aliases: [Dong 2024]
tags: [source/paper]
year: 2024
authors: "Dong, Li and Zheng, Haichao and Li, Liting and Zhou, Chunyu"
journal: Decision Support Systems
doi: 10.1016/j.dss.2024.114190
---

# Distilling wisdom of crowds in online communities: A novel prediction market constructed with comment posters

## Summary
This research addresses the "noise" problem inherent in online forums (such as Eastmoney) when trying to extract the [[Wisdom of Crowds]]. Instead of simple sentiment aggregation, the authors construct an "artificial prediction market." The participants, called "artificial human traders," are machine analogs of the online posters. This market structure dynamically filters low-quality comments through price mechanism discovery, proving superior to standard prediction polls.

## Methodology & Mathematical Model
The framework transforms raw textual data into actionable trading behaviors within an artificial market environment, setting up an interaction—or "co-competition"—between human signals and algorithmic logic.

### 1. NLP Feature Extraction
The model utilizes advanced NLP transformers (specifically BERT coupled with BiLSTM elements) to process user comments into high-dimensional feature vectors. These extracted opinions are treated as the "beliefs" of the artificial human traders.

### 2. Market Pricing Mechanism
Unlike traditional static aggregation, this paper models endogenous price formation driven by market scoring rules (like the Logarithmic Market Scoring Rule - LMSR). The market behaves as an iterative belief update system where the cost function $C(q)$ dictates the price $p_i$ of an outcome $i$:
$$p_i(q) = \frac{\exp(q_i / b)}{\sum_j \exp(q_j / b)}$$
Where:
- $q_i$ represents the outstanding quantity of shares for outcome $i$.
- $b$ is the liquidity parameter. As $b$ increases, the market yields smaller price volatility for a given trading volume.

By assigning trading capabilities to the "artificial traders" based on the strength of their extracted sentiment vectors, the market naturally drives the price sequence $P$ toward the true expectation. Accurate, high-quality comments make profitable "trades," gaining more influence, while noisy or inaccurate comments are filtered out through market losses.

## Related References
- [[Wisdom of Crowds]]: The foundational theory being tested and refined here.
- [[Methods for aggregating investor sentiment (Liu 2024)]]: Liu's paper discusses the issues of traditional "simple averaging" of sentiment, providing the precise reason Dong et al. had to invent this complex market mechanism.
