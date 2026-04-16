---
aliases: [Saravanos 2025]
tags: [source/paper]
year: 2025
authors: "Saravanos, Christina and Kanavos, Andreas"
journal: Neural Computing and Applications
doi: 10.1007/s00521-024-10807-w
---

# Forecasting stock market volatility using social media sentiment analysis

## Summary
This paper presents a hybrid predictive model integrating historical stock market data with a wide array of Twitter sentiment features to forecast daily closing prices and market volatility. The core finding challenges the conventional wisdom that too many social media features lead to sparsity problems. Instead, it proves that auxiliary metrics—like "tweet diffusion" and the influence of prominent users—significantly enhance the predictive power of [[Deep Learning Models]].

## Methodology & Mathematical Model
The researchers deploy a hybrid architecture combining advanced regression techniques with Deep Neural Networks (DNNs). The fundamental hypothesis is that traditional regression models handle the linear structures of financial data, while DNNs extract the non-linear, complex patterns from unstructured sentiment data.

### Input Vector Construction
The input at time $t$, denoted as $X_t$, is a concatenated feature space:
$$X_t = [P_{t-n \dots t-1}, S_{t-n \dots t-1}, F_{t-n \dots t-1}]$$
Where:
- $P$ represents the historical market values (closing prices, returns).
- $S$ represents the aggregated polarity and intensity sentiment scores.
- $F$ represents auxiliary features such as tweet volume and user influence scoring.

### Deep Neural Network Mapping
Within the DNN architecture, the non-linear mapping from the input state to the predicted market value $\hat{y}_{t+1}$ is defined by:
$$\hat{y}_{t+1} = f(W \cdot X_t + b)$$
Where $f$ denotes the activation functions (typically combinations of ReLU for hidden layers to prevent vanishing gradients), $W$ is the weight matrix learned via backpropagation, and $b$ is the bias vector. 

The optimization process minimizes the Mean Squared Error (MSE):
$$L = \frac{1}{N} \sum_{i=1}^{N} (y_i - \hat{y}_i)^2$$

## Related References
- [[Social Media Sentiment]]: Core concept establishing sentiment as a state variable for market prediction.
- [[Deep Learning Models]]: The underlying architecture enabling the analysis of highly dimensional feature spaces without succumbing to sparsity.
- For contrasting models utilizing classical algorithms rather than DNNs, refer to the SVM ensemble approach by [[Stock price movement prediction Stocktwits (Liu 2023)]].
