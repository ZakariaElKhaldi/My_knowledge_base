---
aliases: [Liu 2023]
tags: [source/paper]
year: 2023
authors: "Liu, Jin-Xian and Leu, Jenq-Shiou and Holst, Stefan"
journal: PeerJ Computer Science
doi: 10.7717/peerj-cs.1403
---

# Stock price movement prediction based on Stocktwits investor sentiment using FinBERT and ensemble SVM

## Summary
The authors investigate predicting the movement of the SPDR S&P 500 ETF (SPY) using data from Stocktwits. To combat the issue of standard sentiment analyzers misclassifying neutral financial terms, the study utilizes [[FinBERT]]. Furthermore, it improves upon classical predictive benchmarks by designing an ensemble Support Vector Machine (SVM) through Bootstrap Aggregating (Bagging).

## Methodology & Mathematical Model

### 1. Sentiment Index Formulation
After FinBERT classifies the Stocktwits data into probabilities, a discrete mathematical formulation is required to aggregate these subjective opinions into an objective "Sentiment Index" for a given time window. An index $S_t$ must balance bullish, bearish, and neutral ratios to accurately reflect momentum:
$$S_t = \frac{N_{bullish} - N_{bearish}}{N_{bullish} + N_{bearish} + N_{neutral}}$$
*(Note: Various formulations of polarity indices exist. This structure is common in literature utilizing three-class discrete mapping to separate dominant sentiment from ambient noise).*

### 2. Ensemble SVM Classification
Instead of utilizing a single SVM hyper-plane, the authors apply the Bagging technique to reduce variance and avoid look-ahead bias (by using a rolling window). 
For $K$ independent sub-samples drawn with replacement, $K$ base SVM classifiers $\{h_1, h_2, \dots, h_K\}$ are trained. 
The standard SVM objective for each base model $k$ involves minimizing:
$$\min_{w,b,\xi} \frac{1}{2} \|w\|^2 + C \sum_{i=1}^{n} \xi_i$$
Subject to margin constraints $y_i(w \cdot \phi(x_i) + b) \geq 1 - \xi_i$.

The final ensemble prediction $H(x)$ for instance $x$ is determined by a majority voting scheme across the $K$ models:
$$H(x) = \text{mode} \{ h_1(x), h_2(x), \dots, h_K(x) \}$$
This ensemble approach yielded a 4-5% better F1-score compared to standalone models.

## Related References
- [[FinBERT]]: The central NLP model required to generate accurate inputs for the SVM.
- [[Deep Learning Models]]: SVMs serve as a classical comparison to the more complex Deep Neural Networks used in models like [[Forecasting stock market volatility (Saravanos 2025)]].
- [[Social Media Sentiment]]: The general domain of forecasting applied specifically to Stocktwits.
