---
aliases: [Kim-Hahm 2025]
tags: [source/paper]
year: 2025
authors: "Kim-Hahm, Hyunsun and Abou-Zaid, Ahmed S. and Mohd, Abidalrahman"
journal: Journal of Risk and Financial Management
doi: 10.3390/jrfm18120660
---

# News vs. Social Media: Sentiment Impact on Stock Performance of Big Tech Companies

## Summary
Focusing on the transitional period of January 2015 to January 2020, this paper evaluates the sentiment and attention across traditional news (New York Times), social media (Twitter), and web search (Google Trends). The goal is to determine their relative impact on stock returns, volatility, and trading volume for Apple, Amazon, and Microsoft. The study proves that social media sentiment consistently impacts trading volume and volatility for Amazon and Microsoft, whereas traditional news has highly variable effects. Interestingly, the effect is thoroughly diluted for Apple, likely due to its vastly larger trading base acting as a dampener.

## Methodology & Mathematical Model

### 1. Data Processing and FinBERT Integration
Because financial texts have domain-specific connotations, the authors utilize a specialized pre-trained transformer model to extract sentiment rather than basic dictionary matching.

For each headline or tweet $T_i$ on a given week $t$, FinBERT computes a normalized probability distribution over three classes (Positive, Negative, Neutral):
$$P(c | T_i) = \text{Softmax}(Z_c)$$
These probabilities are aggregated over the week to form the sentiment proxy variables $S_{Twitter, t}$ and $S_{News, t}$.

### 2. Time-Series Empirical Modeling
To empirically evaluate the impact on financial markets, the authors utilize standard econometric regression analysis. 
While measuring variables like log returns ($R_t$) or volatility ($V_t$), the base specification takes the form of an autoregressive distributed lag model:
$$Y_t = \alpha + \sum_{k=1}^{p} \beta_k Y_{t-k} + \gamma_1 S_{Twitter, t} + \gamma_2 S_{News, t} + \gamma_3 \text{Trend}_{t} + \epsilon_t$$
Where:
- $Y_t$ is the financial variable of interest (e.g., Apple's trading volume in week $t$).
- $S_{Twitter, t}$ represents the extracted FinBERT sentiment from Twitter.
- $\text{Trend}_t$ represents the attention proxy from Google Trends.
- $\epsilon_t$ is the normally distributed error term.

By examining the significance of the $\gamma$ coefficients across the three differing companies, the authors draw their conclusions about market behavior sensitivity.

## Related References
- [[Social Media Sentiment]]: Connects to the broader concept of utilizing Twitter to predict market behavior.
- [[FinBERT]]: The NLP technology utilized to accurately determine $S_{Twitter}$ and $S_{News}$.
- For a broader aggregation methodology, review [[Methods for aggregating investor sentiment (Liu 2024)]].
