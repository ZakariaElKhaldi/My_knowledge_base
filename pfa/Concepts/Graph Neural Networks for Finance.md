---
aliases: [GNN, GCN, GAT, Cross-Asset Graph Models]
tags: [concept, machine-learning, model, graph]
---

# Graph Neural Networks for Finance

## Overview
**Graph Neural Networks (GNNs)** model assets as nodes and their relationships (sector membership, supply-chain, correlation, co-mention on social media) as edges. Standard predictive models (LSTM, XGBoost) treat each ticker independently — a critical blind spot, since shocks propagate through sectors, supplier dependencies, and social co-mentions. GNNs close this gap.

Three dominant variants in finance:
1. **GCN** (Kipf & Welling 2017) — spectral convolution over fixed graph.
2. **GAT** (Veličković 2018) — learned attention weights per edge.
3. **Temporal GNN / TFT-GNN** — unrolls graph structure across time; current 2025 SOTA for stock prediction.

See [[GNN Sentiment Stock Forecasting (Expert Systems 2025)]] and [[DASF-Net (2025)]].

## Mathematical Formulation

### 1. Graph Construction
Given $N$ tickers, build adjacency $A \in \mathbb{R}^{N \times N}$. Edge weights can encode:
- **Sector co-membership:** $A_{ij} = 1$ if same GICS sector
- **Return correlation:** $A_{ij} = \rho(r_i, r_j)$ over rolling window
- **Co-mention on social media:** $A_{ij} = |\{\text{posts mentioning both } i, j\}|$ (relevant for [[Social Media Sentiment]])
- **Supply chain:** directed edges from supplier → customer

### 2. Message Passing Layer (GCN)
Each node aggregates features from neighbors. With normalized adjacency $\hat{A} = D^{-1/2}(A + I)D^{-1/2}$:
$$H^{(l+1)} = \sigma(\hat{A} H^{(l)} W^{(l)})$$
Node features $H^{(0)}$ are the per-ticker feature vectors (sentiment score, technical indicators, volume).

### 3. Attention-Weighted Message Passing (GAT)
$$e_{ij} = \text{LeakyReLU}(a^T [W h_i \| W h_j])$$
$$\alpha_{ij} = \frac{\exp(e_{ij})}{\sum_{k \in \mathcal{N}(i)} \exp(e_{ik})}$$
$$h_i' = \sigma\left(\sum_{j \in \mathcal{N}(i)} \alpha_{ij} W h_j\right)$$
This lets the network learn *which* neighbors matter for each ticker's prediction, rather than trusting a static sector graph.

### 4. Sentiment Fusion Layer
Recent models (DASF-Net, TFT-GNN) concatenate sentiment vectors at the node level:
$$h_i^{(0)} = [\text{TechFeatures}_i \| \text{SentimentEmbedding}_i]$$
where `SentimentEmbedding` comes from [[FinBERT]] or a [[Large Language Models in Finance|FinLLM]].

## Why It Matters for Social Sentiment Systems
A meme stock squeeze (see [[Pump and Dump]]) propagates across Reddit co-mentions: a pump on GME spills into AMC, BB, KOSS. A GNN with social-co-mention edges captures this contagion structure that per-ticker models miss entirely. Expected lift: 5–15% over independent-asset baselines in 2024–2025 benchmarks.

## Related References
- [[DASF-Net (2025)]]: Diffusion-aware sentiment fusion over financial graphs.
- [[GNN Sentiment Stock Forecasting (Expert Systems 2025)]]: End-to-end GNN + sentiment pipeline.
- [[Social Media Sentiment]]: Co-mention matrices are the natural edge set.
- [[Deep Learning Models]]: GNNs are a deep architecture class.
