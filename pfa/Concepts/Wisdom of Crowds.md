---
aliases: [Collective Intelligence]
tags: [concept, theory]
---

# Wisdom of Crowds

## Overview
The **Wisdom of Crowds** refers to the sociological and statistical phenomenon where large groups of people—even unstructured ones—are collectively smarter than individual experts when solving problems, predicting outcomes, or assessing value. In finance, this implies that markets aggregate massive asymmetric information to arrive at a "correct" stock price.

## Mathematical Formulation

The theoretical foundation for the Wisdom of Crowds is modeled by **Condorcet's Jury Theorem (1785)**. 

### Core Assumptions
1.  **Competence ($p$):** Each individual investor has an independent probability $p$ of making the "correct" market prediction (where $0 < p < 1$).
2.  **Independence:** Each voter acts independently without copying others.

### The Theorem Equation
Let $P_n$ be the probability that a majority of a crowd of size $n$ makes the correct decision. For an odd number of actors $n$ (where $n = 2k + 1$), the probability is the sum of a binomial distribution representing at least a majority being correct:
$$P_n = \sum_{i=k+1}^{n} \binom{n}{i} p^i (1-p)^{n-i}$$

### Critical Insights from the Math
If the individual competence $p > 0.5$ (people are slightly better than random a guessing a trend), then as the crowd size scales to infinity, the probability of the aggregate prediction being exactly right approaches certainty:
$$\text{As } n \to \infty, \quad P_n \to 1$$
Conversely, if the crowd is misinformed (e.g., due to a [[Pump and Dump]]) and $p < 0.5$, then as the crowd grows, it is mathematically guaranteed to be entirely wrong ($P_n \to 0$).

## Related References
- This theorem is actively tested in modern environments. Because online crowds violate the "Independence" assumption via herding behavior, researchers must invent ways to "distill" the math back to a workable state, as seen in the artificial market equations in [[Distilling wisdom of crowds (Dong 2024)]].
- Underpins the entire rationale behind tracking [[Social Media Sentiment]].
