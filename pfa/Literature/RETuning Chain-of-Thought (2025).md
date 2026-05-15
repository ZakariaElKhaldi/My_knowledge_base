---
aliases: [RETuning, Chain-of-Thought Stock Prediction]
tags: [source/paper]
year: 2025
arxiv: 2510.21604
---

# RETuning: Upgrading Inference-Time Scaling for Stock Movement Prediction with Large Language Models

## Summary
This arxiv paper identifies a critical failure of LLM stock prediction: models **parrot human analyst opinions rather than reason independently**. Proposes **RETuning (Reflective Evidence Tuning)** — a fine-tuning procedure that forces the LLM to (1) dynamically build a reasoning framework per stock, (2) enumerate evidence for/against each direction (up/down/hold), (3) *reflect* on the evidence strength before emitting a final verdict.

## Methodology & Mathematical Model

### 1. Baseline CoT Failure Mode
Standard chain-of-thought decodes:
$$P(y | x) = \sum_z P(y | z, x) P(z | x)$$
where $z$ is the reasoning trace. On financial data, the trained LLM learns a shortcut: $z$ becomes "analyst consensus is bullish → predict up." This collapses the ensemble benefit.

### 2. Reflective Evidence Structure
RETuning imposes a structured $z$:
1. **Frame step:** identify relevant factors for *this specific stock* (earnings, competitors, macro).
2. **Evidence step:** for each factor, list evidence buckets $\{e^+_i, e^-_i, e^0_i\}$ supporting up/down/flat.
3. **Weigh step:** assign evidence weights $w_i$ based on recency, source credibility.
4. **Reflect step:** compute a scalar direction score $\Sigma_i w_i \cdot \text{sign}(e_i)$; emit direction with confidence proportional to $|\Sigma|$.

### 3. Training Signal
Beyond next-token prediction, adds a **reasoning-quality loss** that penalizes reasoning traces that correlate too strongly with analyst-consensus wording (anti-parroting regularizer). Loss:
$$\mathcal{L} = \mathcal{L}_{\text{NTP}} + \lambda_1 \mathcal{L}_{\text{evidence-coverage}} + \lambda_2 \mathcal{L}_{\text{anti-parrot}}$$

### 4. Results
- Improved stock-movement prediction accuracy beyond standard supervised fine-tuning baselines.
- Reasoning traces scored higher in manual evaluation for *independence* and *evidence grounding*.
- Computationally more expensive at inference (longer reasoning traces), but scales better with inference-time budget.

## Why It Matters for CrowdSignal
Current signal engine is mechanistic: aggregate sentiment + consistency → threshold. For admin-facing `DecisionLog` transparency, an LLM that can *narrate* why a signal fired (instead of just listing numbers) is a UX win. Post-MVP: add an optional "explain this signal" endpoint that passes the DecisionLog scoring detail to a RETuning-style LLM and returns a human-readable rationale.

## Related References
- [[Large Language Models in Finance]]: Parent concept.
- [[Stock Price Prediction FinBERT-Enhanced (Ruan 2025)]]: Contrast — SHAP-based explainability for a static model vs. RETuning's reasoning-based explainability for an LLM.
