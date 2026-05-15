---
aliases: [Konstantinidis 2024, FinLlama]
tags: [source/paper]
year: 2024
authors: "Konstantinidis, Thanos and Iacovides, Giorgos and Xu, Mingxue and Constantinides, Thomas G. and Mandic, Danilo"
venue: "5th ACM International Conference on AI in Finance (ICAIF '24)"
arxiv: 2403.12285
doi: 10.1145/3677052.3698696
---

# FinLlama: LLM-Based Financial Sentiment Analysis for Algorithmic Trading

## Summary
Konstantinidis et al. fine-tune **Llama 2 7B** on labeled financial news using parameter-efficient LoRA + 8-bit quantization, producing **FinLlama** — an open, deployable alternative to GPT-4 and [[FinBERT]] that is both more accurate on sentiment valence *and* small enough to run on a single GPU. A downstream portfolio-management simulation shows FinLlama-weighted portfolios achieve higher risk-adjusted returns than [[FinBERT]]-weighted baselines, even during high-volatility regimes.

## Methodology & Mathematical Model

### 1. Why Not Plain FinBERT or GPT-4?
- FinBERT: trained on a limited vocabulary; no generative capacity; misses context > 512 tokens.
- GPT-4: top accuracy but API-gated, expensive, non-deterministic, cannot be fine-tuned on private corpora.
- FinLlama: the middle path — local, fine-tunable, cheap at inference.

### 2. LoRA Fine-Tuning Math
Base weight $W_0 \in \mathbb{R}^{d \times k}$ is frozen; a low-rank update is learned:
$$W_{\text{FT}} = W_0 + \Delta W = W_0 + B A, \quad B \in \mathbb{R}^{d \times r},\ A \in \mathbb{R}^{r \times k},\ r \ll d$$
Rank $r = 8$–$64$. This reduces trainable parameters by ~10,000x, letting the full 7B model fit on consumer hardware via 8-bit quantization. See [[Large Language Models in Finance]].

### 3. Generator–Discriminator Sentiment Head
Unlike FinBERT's single softmax head, FinLlama uses:
- **Generator:** LLM emits a sentiment token + confidence token.
- **Discriminator:** small NN takes the LLM's hidden state and outputs calibrated valence $\in [-1, +1]$ and strength.

This two-stage structure outputs not just "bullish/bearish/neutral" but also a magnitude — directly compatible with the [[Methods for aggregating investor sentiment (Liu 2024)]] weighted-aggregation paradigm.

### 4. Backtest Setup
Sentiment signals aggregated daily, mapped to portfolio weights via a simple max-Sharpe optimization. Compared to FinBERT-signal, VADER-signal, and buy-and-hold baselines.

### 5. Key Results
- Sentiment classification: FinLlama > FinBERT on Financial PhraseBank and Twitter Financial News.
- Portfolio Sharpe ratio: higher than FinBERT-baseline during 2020 COVID-volatility regime.
- Inference cost: ~4× FinBERT, ~1/50× GPT-4 API.

## Related References
- [[FinBERT]]: Prior-generation baseline that FinLlama replaces.
- [[Large Language Models in Finance]]: Parent concept note covering LoRA, QLoRA, and the FinLLM landscape.
- [[Social Media Sentiment]]: The mining-step $M$ in the pipeline — FinLlama can drop in as a replacement for FinBERT.
- [[Methods for aggregating investor sentiment (Liu 2024)]]: The aggregation step downstream of FinLlama.
