---
aliases: [Liu 2024]
tags: [source/paper]
year: 2024
authors: "Liu, Qing and Son, Hosung"
journal: Humanities and Social Sciences Communications
doi: 10.1057/s41599-024-03434-2
---

# Methods for aggregating investor sentiment from social media

## Summary
This paper functions as a systematic review of the mainstream methods researchers use to build investor sentiment indices. While NLP models can classify a single tweet as "bullish" or "bearish," the process of aggregating thousands of these classifications into a cohesive, mathematically sound "Public Sentiment Index" is lacking standardization. Liu and Son analyze the structural pitfalls of simple aggregations, handling neutral classes, and the failure to weight by user influence.

## Methodology & Mathematical Model

The methodology of this paper is a meta-analysis, reviewing how *other* researchers construct their equations. It defines the universal process as D $\rightarrow$ M $\rightarrow$ A (Dataset $\rightarrow$ Mining $\rightarrow$ Aggregation). 

When analyzing **(A) Aggregation**, the paper defines several common mathematical paradigms observed in the literature:

### 1. Polarity Ratios
The most basic mathematical model simply divides or subtracts class counts over a time period $t$ to find a structural ratio. 
$$Sentiment_t = \frac{N_{Positive} - N_{Negative}}{N_{Positive} + N_{Negative}}$$
*(Note: A variation of this exact structural ratio was implemented in [[Stock price movement prediction Stocktwits (Liu 2023)]]).*

### 2. Weighted Sentiment Aggregation
The authors critique the simple ratio model above for failing to recognize that a tweet with 1,000 retweets holds more market value than a tweet with 0. 

A superior aggregation model utilizes influence vectors:
$$Sentiment_t = \sum_{i=1}^{m} w_i \cdot Polarity(T_i)$$
Where:
- $m$ is the total number of texts in timeframe $t$.
- $w_i$ is a weighting coefficient for text $T_i$, often calculated as a function of followers, likes, retweets, or Author PageRank.
- $Polarity(T_i)$ is the core NLP output (often $+1$ for positive, $-1$ for negative).

### 3. Conclusion on Modeling
The core takeaway of the analysis is that the choice of the mathematical aggregation model $A(x)$ drastically alters the correlation tests that follow. If the aggregation step is poorly designed, even state-of-the-art NLP transformers will fail to yield statistically significant market correlations. 

## Related References
- Analyzes the methodologies utilized heavily in [[Social Media Sentiment]] papers.
- Validates the necessity of complex aggregation models, like the artificial trader algorithms designed in [[Distilling wisdom of crowds (Dong 2024)]].
