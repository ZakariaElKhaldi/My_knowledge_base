---
aliases: [La Morgia 2023]
tags: [source/paper]
year: 2023
authors: "La Morgia, Massimo and Mei, Alessandro and Sassi, Francesco and Stefa, Julinda"
journal: ACM Trans. Internet Technol.
doi: 10.1145/3561300
---

# The Doge of Wall Street: Analysis and Detection of Pump and Dump Cryptocurrency Manipulations

## Summary
Market manipulations, specifically [[Pump and Dump]] schemes, are rampant in low-liquidity cryptocurrency markets. This paper analyzes both traditional top-down coordinated schemes on Telegram/Discord and organic "crowd pumps" orchestrated on Reddit (e.g., DogeCoin, GameStop). The authors successfully build an ensemble machine learning model capable of detecting these frauds within 25 seconds of inception, achieving an F1-score of 94.5%.

## Methodology & Mathematical Model

The core breakthrough of La Morgia et al. is not based on complex econometric equations, but rather innovative feature engineering on high-frequency order book data.

### 1. Data Segmentation & The "Rush Order"
Traditional volume metrics act too slowly for real-time detection. The methodology segments trading data into small temporal chunks ($S$) and uses a sliding window ($W$) to calculate standard deviations.

They introduce the concept of the **Rush Order**. Since large market orders are often executed in multiple tiny fragments at the exact same millisecond by an exchange's matching engine, the authors logically aggregated any trades occurring at identical milliseconds into a single "Rush Order." An abrupt surge in Rush Orders indicates coordinated bot purchasing or "FOMO" buying.

### 2. Feature Engineering
The model operates on 9 engineered features within each time chunk. The most mathematically significant for the splits in their decision trees are:
- **StdRushOrders:** The moving standard deviation of the volume of rush orders.
    $$\sigma_{rush} = \sqrt{\frac{1}{W} \sum_{k=1}^{W} (V_k - \mu_{rush})^2}$$
    Where $V_k$ is the volume of rush orders in chunk $k$, and $\mu_{rush}$ is the moving average (**AvgRushOrders**).
- When a group leader announces the target coin, $\sigma_{rush}$ spikes dramatically out of historical bounds.

### 3. Classification
The authors tested multiple algorithms but settled on ensemble tree-based models, such as **Random Forest** and **AdaBoost**. Random Forest operates by constructing a multitude of decision trees during training and outputting the mode of the classes for classification, heavily leveraging the StdRushOrders feature at the root nodes to flag anomalies instananeously. 

## Related References
- [[Pump and Dump]]: Explains the market mechanics of the fraud investigated here.
- Compare with organic behavior: Unlike the natural [[Social Media Sentiment]] used to predict regular stock movement, this paper studies *weaponized* and highly coordinated social behavior.
