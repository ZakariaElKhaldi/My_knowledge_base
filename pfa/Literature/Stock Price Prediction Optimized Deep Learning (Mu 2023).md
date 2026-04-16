---
aliases: [Mu 2023]
tags: [source/paper]
year: 2023
authors: "Mu, Guangyu and Gao, Nan and Wang, Yuhan and Dai, Li"
journal: IEEE Access
doi: 10.1109/ACCESS.2023.3278790
---

# A Stock Price Prediction Model Based on Investor Sentiment and Optimized Deep Learning

## Summary
Deep learning recurrent networks like LSTM are highly effective at predicting stock prices, but their hyperparameters are typically set by subjective guesswork. This paper constructs an "MS-SSA-LSTM" model. It extracts an investor sentiment index from the East Money forum, uses the Sparrow Search Algorithm (SSA) to objectively optimize hyperparameters, and feeds the resulting unified data into an LSTM network. 

## Methodology & Mathematical Model

### 1. Swarm Intelligence: Sparrow Search Algorithm (SSA)
The SSA mimics the foraging behavior of sparrows to optimize the LSTM's parameters (e.g., learning rate, hidden nodes). Sparrows are divided into "producers" (searching for food) and "scroungers" (competing for food).
The position $X$ of a "producer" sparrow (evaluating a hyperparameter configuration) updates according to:
$$X_{t+1}^{i,j} = X_{t}^{i,j} \cdot \exp\left(\frac{-i}{\alpha \cdot T}\right)$$
The SSA iterates to find the specific hyperparameter position $X$ that minimizes the RMSE (Root Mean Squared Error) of the subsequent LSTM.

### 2. Time-Series Prediction: LSTM Architecture
Once optimized by the SSA, the LSTM processes the East Money sentiment data alongside historical price data. LSTM cells utilize mathematically defined "gates" to avoid the vanishing gradient problem inherent in standard RNNs.

- **Forget Gate:** Decides what information to discard from the cell state.
  $$f_t = \sigma(W_f \cdot [h_{t-1}, x_t] + b_f)$$
- **Input Gate & Candidate State:** Decides what new information to store.
  $$i_t = \sigma(W_i \cdot [h_{t-1}, x_t] + b_i)$$
  $$\tilde{C}_t = \tanh(W_C \cdot [h_{t-1}, x_t] + b_C)$$
- **Cell State Update:**
  $$C_t = f_t * C_{t-1} + i_t * \tilde{C}_t$$
- **Output Gate & Hidden State:** Determines the next forecasting action block.
  $$o_t = \sigma(W_o \cdot [h_{t-1}, x_t] + b_o)$$
  $$h_t = o_t * \tanh(C_t)$$

The authors conclude that optimizing these equations through SSA yields an average $R^2$ accuracy improvement of 10.74% over standard parameter settings.

## Related References
- [[Deep Learning Models]]: LSTMs are a foundational architecture for time-series forecasting.
- [[Social Media Sentiment]]: The data source crawled from the East Money forum.
- Compares conceptually with [[Forecasting stock market volatility (Saravanos 2025)]], which handled complexity via feature inclusion rather than hyperparameter swarm optimization.
