---
aliases: [DNN, Neural Networks, LSTM, SVM]
tags: [concept, machine-learning, model]
---

# Deep Learning Models

## Overview
**Deep Learning Models** operate using stacked layers of artificial neural networks to map highly complex, non-linear relationships. In stock market prediction, financial researchers deploy these models because they do not suffer from the "sparsity" constraints of classical linear econometrics when flooded with millions of disparate social media data points.

## Prominent Architectural Models in Financial Prediction

### 1. LSTM (Long Short-Term Memory)
LSTMs are recurrent neural networks constructed to solve the vanishing gradient problem, making them exceptionally powerful for time-series stock data. They govern information flow using standard mathematical gates.
For example, the **Forget Gate** dictates what mathematical memory to discard based on the new input:
$$f_t = \sigma(W_f \cdot [h_{t-1}, x_t] + b_f)$$
While the **Cell State Update** mathematically writes the new consensus memory:
$$C_t = f_t * C_{t-1} + i_t * \tilde{C}_t$$
*See [[Stock Price Prediction Optimized Deep Learning (Mu 2023)]] for how swarm algorithms optimize these matrices.*

### 2. General Deep Neural Networks (DNN)
Used to concatenate drastically different feature sets (like pricing histories + tweet volumes). The network acts as a universal function approximator:
$$\hat{y}_{t+1} = \text{ReLU}(W \cdot X_t + b)$$
Optimized by minimizing a loss function (like MSE) against historically correct market prices. 
*See [[Forecasting stock market volatility (Saravanos 2025)]].*

### 3. Transformers (BERT)
Attention-based deep learning models that evaluate the semantic vectors of text simultaneously rather than sequentially. 
*See [[FinBERT]].*

### Classical Machine Learning (Non-Deep) References
Many papers use classical ML as standard benchmarks or in ensemble layers to retain interpretability, rather than standard Deep Learning.
- **XGBoost / Gradient Boosting:** Employed heavily when model interpretability via SHAP values is required, as seen in [[Stock Price Prediction FinBERT-Enhanced (Ruan 2025)]].
- **Support Vector Machines (SVM):** Utilized for classification boundaries, specifically optimized via "Bagging" ensembles as seen in [[Stock price movement prediction Stocktwits (Liu 2023)]].

### 4. State Space Models (Mamba)
Linear-time alternative to transformers with content-aware state updates. The recurrence $h_t = \bar{A} h_{t-1} + \bar{B} x_t$ is computed in parallel via associative scan, making it viable for very long price histories. See [[Time Series Foundation Models]] and [[MambaStock (Shi 2024)]].

### 5. Graph Neural Networks
Model assets as nodes and relationships (sector, correlation, co-mention) as edges — capturing cross-asset contagion that independent models miss. See [[Graph Neural Networks for Finance]] and [[GNN Sentiment Stock Forecasting (Expert Systems 2025)]].

### 6. Large Language Models
Transformer-scale autoregressive models fine-tuned on finance corpora. Exceed [[FinBERT]] on sentiment F1 and gain reasoning capacity via chain-of-thought. See [[Large Language Models in Finance]] and [[FinLlama (Konstantinidis 2024)]].

### 7. Reinforcement Learning
Sequential decision-making over market states; optimizes cumulative reward rather than next-step accuracy. See [[Reinforcement Learning for Trading]] and [[DDQN Sentiment Trading (Hirchoua 2024)]].
