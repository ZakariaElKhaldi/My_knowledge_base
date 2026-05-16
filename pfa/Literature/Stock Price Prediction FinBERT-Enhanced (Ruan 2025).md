---
aliases: [Ruan 2025]
tags: [source/paper]
year: 2025
authors: "Ruan, Linyan and Jiang, Haiwei"
journal: Mathematics
doi: 10.3390/math13172747
---

# Stock Price Prediction Using FinBERT-Enhanced Sentiment with SHAP Explainability and Differential Privacy

## Summary
Financial models face issues with high dimensionality and the "black box" nature of machine learning. Ruan and Jiang propose a multimodal prediction framework that uses FinBERT to extract contextual sentiment from financial news, merges it with technical indicators, and processes it through an XGBoost model. The model is made interpretable via SHAP (SHapley Additive exPlanations) and secures its data against membership inference attacks using differential privacy guarantees.

## Methodology & Mathematical Model

### 1. Sentiment Extraction (FinBERT)
The raw input text is converted into logits $z_c$ via the transformer architecture. The softmax function calculates the sentiment probabilities:
$$P(c | \text{text}) = \frac{e^{z_c}}{\sum_{j \in C} e^{z_j}}$$
Where $C$ represents the sentiment classes (Positive, Negative, Neutral).

### 2. Explainable AI via SHAP
To ensure the XGBoost model isn't a "black box", the authors apply cooperative game theory via the SHAP framework. The goal is to calculate the exact additive attribution of each feature (including the FinBERT sentiment scores) on the final prediction $f(x)$.

The Shapley value $\phi_i$ for feature $i$ is calculated as:
$$\phi_i(f, x) = \sum_{S \subseteq F \setminus \{i\}} \frac{|S|! (|F| - |S| - 1)!}{|F|!} [f_S(x_S \cup \{x_i\}) - f_S(x_S)]$$
Where:
- $F$ is the set of all features inside the XGBoost model.
- $S$ is a subset of features excluding the feature $i$ currently being evaluated.
- $f_S(x_S)$ is the model prediction using *only* the features in subset $S$.

This mathematical decomposition proved that the FinBERT-derived features consistently ranked among the highest in predictive influence across S&P 500 equities.

### 3. Differential Privacy (DP-SGD)
To prevent adversarial attacks from reconstructing the proprietary dataset used in training, the pipeline uses $(\epsilon, \delta)$-differential privacy. By adding calibrated mathematical noise to the gradients during backpropagation, the model ensures that the inclusion of any single text point won't alter the prediction probabilities beyond the $\epsilon$ privacy budget threshold.

## Related References
- [[FinBERT]]: The underlying NLP model used for sentiment.
- [[Deep Learning Models]]: This paper uses XGBoost over deep neural nets in the final layer for better SHAP interpretability.
- [[Social Media Sentiment]]: The general field of utilizing these extracted factors for trading.

## Benchmark Update

Source checked: https://www.mdpi.com/2227-7390/13/17/2747

The paper reports that FinBERT-enhanced technical features outperform technical-only and
VADER/lexicon-sentiment baselines in AUC, F1-score, and simulated profitability. It
reports AUC improvements of roughly 6.8-9.5 percentage points over baselines and notes
that FinBERT-enhanced signals keep Sharpe ratios above 1.0 even in crash regimes.

CrowdSignal implementation implication:

- add technical-only baseline,
- add sentiment-only baseline,
- add sentiment + technical XGBoost baseline,
- export AUC, F1, and simulated PnL/Sharpe so this comparison becomes direct.
