---
aliases: [Collective Intelligence, Efficient Market Hypothesis]
tags: [concept, theory, statistics]
---

# Wisdom of Crowds

## Overview
The **Wisdom of Crowds** refers to the statistical and sociological phenomenon where large, decentralized groups of people—even unstructured and uneducated ones—are collectively smarter than individual experts when solving problems, predicting outcomes, or assessing value. 

In financial modeling, this concept underpins the Efficient Market Hypothesis (EMH), which implies that markets aggregate massive amounts of asymmetric information from millions of traders to arrive at a "correct" stock price. 

## Theoretical Origins
The foundational empirical evidence came from statistician Francis Galton in 1906. He observed a crowd of 787 villagers guessing the weight of an ox. While individual guesses were wildly inaccurate, the median guess (1,207 lbs) was essentially perfect (the ox weighed 1,198 lbs). The errors of the crowd effectively cancelled each other out.

## Mathematical Formulations

To utilize this concept in quantitative finance and prediction markets, researchers rely on two foundational mathematical frameworks:

### 1. Condorcet's Jury Theorem (Binary Prediction)
If a market must decide between two outcomes (e.g., stock goes UP or DOWN), Condorcet models the probability $P_n$ that a majority of a crowd of size $n$ makes the correct decision.

Assume each investor has an independent probability $p$ of guessing correctly. For an odd number of actors $n$ (where $n = 2k + 1$), the probability is the sum of a binomial distribution:
$$P_n = \sum_{i=k+1}^{n} \binom{n}{i} p^i (1-p)^{n-i}$$

**Critical Insight:** If the individual competence $p > 0.5$ (people are slightly better than flipping a coin), then as the crowd size scales to infinity, the probability of the aggregate prediction being exactly right approaches absolute certainty:
$$\text{As } n \to \infty, \quad P_n \to 1$$
However, if the crowd is misinformed (e.g., heavily influenced by a [[Pump and Dump]]) and $p < 0.5$, the crowd becomes mathematically guaranteed to be entirely wrong.

### 2. The Diversity Prediction Theorem (Continuous Prediction)
For estimating continuous prices rather than binary directions, Scott Page formulated the Diversity Prediction Theorem. It proves that collective error is mitigated not just by individual accuracy, but critically by *diversity of opinion*.

If $f_i$ is the price estimate of individual $i$, $\theta$ is the true underlying asset value, and $\bar{f}$ is the average crowd estimate:
$$\underbrace{(\bar{f} - \theta)^2}_{\text{Collective Error}} = \underbrace{\frac{1}{n} \sum_{i=1}^n (f_i - \theta)^2}_{\text{Average Individual Squared Error}} - \underbrace{\frac{1}{n} \sum_{i=1}^n (f_i - \bar{f})^2}_{\text{Predictive Diversity (Variance)}}$$

**Critical Insight:** The collective error of the market is mathematically guaranteed to be lower than or equal to the average individual error. By increasing the dispersion (variance) of opinions, the "Predictive Diversity" term grows larger, subtracting from the individual error and driving the collective market error toward zero.

## Breakdown in Modern Financial Social Media
The mathematics above strictly rely on the **Independence Assumption**—meaning individuals must guess without copying others.
When social media enters the equation, "herding behavior" destroys independence. The Predictive Diversity drops to near-zero, and the Collective Error spikes.

Recent WallStreetBets literature adds one more limitation: crowd quality changes by
regime. [[Place Your Bets WSB Value (Bradley 2024)]] reports that WSB due-diligence
informativeness declined after the GameStop event, and [[WSB Opinion Leaders (Mancini
2024)]] shows that opinion-leader structure changed after the squeeze. CrowdSignal should
therefore benchmark crowd signals by regime and user-quality proxies, not only by average
sentiment.

## Related References
- Researchers are forced to invent complex algorithmic ways to "re-distill" this math when dealing with noisy, herd-like online forums. See the artificial market equations designed to fix this in [[Distilling wisdom of crowds (Dong 2024)]].
- Underpins the absolute fundamental rationale behind tracking [[Social Media Sentiment]]. If the crowd wasn't wise, sentiment tracking would have no predictive power.
- See [[Deep Learning Models]] for how systems like LSTMs attempt to find the "wisdom" (signal) through the extreme noise of market data.
