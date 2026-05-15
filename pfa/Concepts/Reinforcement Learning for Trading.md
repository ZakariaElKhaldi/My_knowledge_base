---
aliases: [RL Trading, DQN, DDQN, PPO, Trading Agent]
tags: [concept, machine-learning, model, reinforcement-learning]
---

# Reinforcement Learning for Trading

## Overview
**Reinforcement Learning (RL)** treats trading as a sequential decision problem rather than a one-shot classification. An agent observes a market state $s_t$, takes an action $a_t \in \{\text{BUY}, \text{HOLD}, \text{SELL}\}$, receives reward $r_t$ (typically $P\&L$ or risk-adjusted return), and updates its policy.

Unlike supervised classifiers (e.g., [[Stock Price Prediction FinBERT-Enhanced (Ruan 2025)]] XGBoost), RL optimizes the *cumulative* return and endogenously handles position sizing, drawdown, and transaction costs. See [[DDQN Sentiment Trading (Hirchoua 2024)]].

## Core Formulations

### 1. Markov Decision Process
The problem is formalized as an MDP $(\mathcal{S}, \mathcal{A}, P, R, \gamma)$. The optimal policy maximizes:
$$V^*(s) = \max_a \mathbb{E}\left[r_t + \gamma V^*(s_{t+1}) \mid s_t = s, a_t = a\right]$$
Discount factor $\gamma \in [0, 1)$ controls how much the agent weights future rewards vs. immediate ones.

### 2. Deep Q-Network (DQN)
Approximates $Q(s, a)$ with a neural network $Q_\theta$. Minimizes the Bellman residual:
$$\mathcal{L}(\theta) = \mathbb{E}_{(s,a,r,s')}\left[\left(r + \gamma \max_{a'} Q_{\theta^-}(s', a') - Q_\theta(s, a)\right)^2\right]$$
where $\theta^-$ is a slowly-updated target network.

### 3. Double DQN (DDQN)
Vanilla DQN overestimates Q-values because $\max$ over a noisy estimate is biased upward. DDQN decouples action selection from evaluation:
$$y^{\text{DDQN}} = r + \gamma Q_{\theta^-}(s', \arg\max_{a'} Q_\theta(s', a'))$$
This is the standard choice in 2024–2025 sentiment-RL literature.

### 4. State Representation with Sentiment
Recent papers augment the state with sentiment tensors:
$$s_t = [\text{OHLCV}_{t-k:t}, \text{TechIndicators}_t, \text{SentimentScore}_t, \text{PostCount}_t]$$
The [[DDQN Sentiment Trading (Hirchoua 2024)]] paper reports a **70% increase in cumulative reward** and **Calmar ratio jump from 0.9 → 1.3** by adding sentiment features to the MDP state.

### 5. Reward Shaping
Naive $r_t = \Delta P\&L$ can reward lucky high-variance strategies. Better formulations:
- **Sharpe-augmented:** $r_t = \mu_t / \sigma_t$
- **Drawdown-penalized:** $r_t = P\&L_t - \lambda \cdot \text{MaxDrawdown}_t$
- **Transaction-cost aware:** $r_t = P\&L_t - c \cdot |\Delta \text{position}|$

## Relation to This Project
The current backend uses a static rule-based threshold (`sentiment > 0.5 AND consistency > 0.5 → BUY`) plus an XGBoost classifier. RL would replace this with a policy that learns position sizing jointly with direction — post-MVP scope.

## Related References
- [[DDQN Sentiment Trading (Hirchoua 2024)]]: DDQN + social-sentiment state augmentation.
- [[Social Media Sentiment]]: The sentiment score feeds state representation.
- [[Deep Learning Models]]: RL networks are a subset.
- Classical supervised alternative: [[Stock Price Prediction FinBERT-Enhanced (Ruan 2025)]].
