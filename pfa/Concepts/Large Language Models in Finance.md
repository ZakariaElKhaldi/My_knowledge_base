---
aliases: [FinLLMs, Financial LLMs, FinGPT, FinLlama, FinMA]
tags: [concept, nlp, model, llm]
---

# Large Language Models in Finance

## Overview
**Financial Large Language Models (FinLLMs)** extend general-purpose transformer LLMs (GPT-4, Llama 2/3, BLOOMZ, Mistral) with finance-specific supervised fine-tuning. They dominate classical [[FinBERT]] on sentiment F1 when instruction-tuned, but remain volatile on direct stock-movement prediction (45–54% accuracy vs. 50% baseline).

FinLLMs fall into three tiers:
1. **Closed-source API models** — GPT-4o, Claude, Gemini; strongest zero-shot reasoning, no fine-tune control, cost-sensitive.
2. **Open-source fine-tuned** — [[FinLlama (Konstantinidis 2024)]], FinGPT, FinMA-7B/30B; trainable on private corpora, deployable locally, LoRA/QLoRA for memory efficiency.
3. **Reasoning models** — O1, Claude "thinking" models, RETuning; use chain-of-thought before emitting direction/probability. See [[RETuning Chain-of-Thought (2025)]].

## Mathematical Underpinnings

### 1. Parameter-Efficient Fine-Tuning (LoRA)
Full fine-tuning of a 7B Llama requires ~28 GB VRAM; prohibitive for PFA-scale compute. **LoRA** freezes the base weight matrix $W_0 \in \mathbb{R}^{d \times k}$ and learns a low-rank update:
$$W = W_0 + \Delta W = W_0 + B A, \quad B \in \mathbb{R}^{d \times r},\ A \in \mathbb{R}^{r \times k},\ r \ll \min(d,k)$$
Combined with 8-bit quantization (QLoRA), this reduces trainable parameters by ~10,000x while preserving accuracy.

### 2. Instruction-Tuned Sentiment Head
After fine-tuning, FinLLMs classify via a constrained generation head:
$$P(\text{label} | \text{prompt}) = \prod_{t=1}^{T} P(y_t | y_{<t}, \text{prompt})$$
where the label tokens are restricted to the sentiment vocabulary (e.g., `{bullish, bearish, neutral}`). This is the "generator-discriminator" scheme used by [[FinLlama (Konstantinidis 2024)]].

### 3. Chain-of-Thought Prompting
For complex signals, CoT decomposes the output into reasoning + final verdict:
$$P(y | x) = \sum_{z} P(y | z, x) \cdot P(z | x)$$
where $z$ is a latent reasoning trace. Reasoning LLMs sample $z$ explicitly and ground it in retrieved evidence. **Caveat:** CoT can amplify hallucinations in high-noise domains like single-stock prediction — see RETuning's reflective-evidence correction.

## Practical Benchmarks
| Model | Sentiment F1 | Stock Movement Acc. | Cost |
|---|---|---|---|
| FinBERT | ~85% | ~50% | Tiny |
| FinMA-30B | 87% | 52% | Medium |
| FinLlama-7B (LoRA) | 88%+ | ~53% | Low with LoRA |
| GPT-4 | 87% | 54% | API cost |
| FinGPT | 88–95% (varies) | 45–53% | Low |

Takeaway: **Sentiment is a solved problem; direction prediction is not.** The real gains from LLMs are in richer feature extraction (event classification, actor attribution, event-driven summaries), not in end-to-end price forecasting.

## Related References
- [[FinBERT]]: The prior-generation baseline; LLMs now exceed it on labeled sentiment sets.
- [[FinLlama (Konstantinidis 2024)]]: LoRA-fine-tuned Llama 2 with generator-discriminator sentiment head.
- [[RETuning Chain-of-Thought (2025)]]: Reflective evidence tuning for reasoning-based prediction.
- [[Social Media Sentiment]]: The aggregation pipeline where LLMs drop in as the Mining $M$ step replacement.
- [[Deep Learning Models]]: The broader category.
