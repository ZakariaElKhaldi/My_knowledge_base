---
aliases: [Affuso 2019]
tags: [source/paper]
year: 2019
authors: "Affuso, Ermanno and Lahtinen, Kyre Dane"
journal: Empirical Economics
doi: 10.1007/s00181-018-1430-y
---

# Social media sentiment and market behavior

## Summary
Affuso and Lahtinen empirically investigate the impact of investor sentiment (derived from millions of Twitter posts) on stock returns and trading volume for companies in the S&P 100. Using time-series econometrics, they demonstrate a two-way causal relationship. Crucially, they quantified that negative tweets have a direct economic effect (-0.078% on daily returns) more than double the magnitude of positive tweets, supporting behavioral finance theories regarding loss aversion and risk misvaluation.

## Methodology & Mathematical Model

### 1. Granger Causality & Time-Series Framework
The core methodology is rooted in structural econometrics rather than machine learning. The authors utilize single-equation and Vector Autoregression (VAR) frameworks to test for **Granger causality**—testing if historical values of Twitter sentiment ($S$) provide statistically significant predictive power for current market variables ($Y$) beyond what historical $Y$ values provide alone.

The mathematical model takes the standard autoregressive distributed lag structure:
$$Y_t = \alpha + \sum_{i=1}^{p} \beta_i Y_{t-i} + \sum_{j=1}^{q} \gamma_j S_{t-j} + \epsilon_t$$
Where:
- $Y_t$ = the specific market variable at time $t$ (e.g., daily stock return).
- $S_{t-j}$ = the social media sentiment variable lagged by $j$ periods.
- $\beta_i, \gamma_j$ = the coefficients representing the magnitude of effect.
- $\epsilon_t$ = the econometric error term.

### 2. Interpreting the Results
The methodology focuses on performing F-tests to assess whether the coefficients $\gamma_j$ are jointly significantly different from zero. 

By running these equations, the authors were able to isolate the direct effects. For negative sentiment, the isolated $\gamma$ coefficient equated to a negative $0.078\%$ impact on returns, whereas the positive sentiment coefficient only equated to $0.036\%$, modeling a clear asymmetry in how crowds process financial news.

## Related References
- [[Social Media Sentiment]]: A foundational paper proving the tangible economic value of tracking sentiment.
- In contrast to predictive machine learning models like [[Forecasting stock market volatility (Saravanos 2025)]], this paper establishes baseline causal economics.
- [[News vs. Social Media (Kim-Hahm 2025)]] acts as a spiritual successor, updating this concept for the Big Tech era.
