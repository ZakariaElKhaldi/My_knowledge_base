# Selective Prediction and Financial ML Validation

Sources:
- Regime-Aware LightGBM for Stock Market Forecasting, MDPI Electronics 2026: https://www.mdpi.com/2079-9292/15/6/1334
- Stock Price Prediction Using FinBERT-Enhanced Sentiment with SHAP Explainability and Differential Privacy, MDPI Mathematics 2025: https://www.mdpi.com/2227-7390/13/17/2747
- Social Media Attention, Stock Returns and Retail Trades, Hu and Yan 2024: https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4861540
- The Social Signal, AEA 2024 program entry: https://www.aeaweb.org/conference/2024/program/paper/EB9zskn5
- FinRL: Deep Reinforcement Learning Framework to Automate Trading in Quantitative Finance, arXiv 2020/2021: https://arxiv.org/abs/2011.09607

## What the literature supports

1. Directional stock prediction is noisy. A raw always-on classifier does not need to reach 65% accuracy to be useful, and papers often report F1, AUC, Sharpe, Calmar, cumulative return, or event-study returns rather than plain accuracy.
2. A defensible trading engine separates raw prediction from actionability. Calibration, confidence thresholds, selective entry, regime filters, and walk-forward validation are used to trade fewer but higher-quality signals.
3. Social-media attention must be separated from sentiment. Attention can indicate overreaction or reversal risk, while sentiment can carry a different directional effect.
4. Benchmarking must use chronological or walk-forward validation. Random splits and parameter selection on the full sample create leakage and overstate performance.
5. Head-to-head comparison is valid only when task, horizon, labels, universe, dates, and metrics match. Otherwise the comparison must be marked partial.

## CrowdSignal implication

The current project should not claim that all raw signals reach 65% accuracy unless the full out-of-sample table proves it. The honest path is an actionable policy layer: keep every raw signal for research, but only mark a signal actionable when a pre-declared validation rule has shown at least 65% held-out signal-correctness accuracy.

Current local evidence points to a 1h BUY-only actionable policy with prediction_confidence in the 0.70 to 0.80 range. In the regenerated benchmark it reaches 65.52% signal-correctness accuracy on chronological holdout, with 29 held-out samples and about 1.76% test coverage. The broader 0.60 to 0.85 band missed the target at 64.29%. This does not solve 24h accuracy and must be revalidated after each data refresh.

## Implementation rules

- Add the policy as metadata or an actionability gate, not as a fake relabeling of weak predictions.
- Report sample size, coverage, train accuracy, test accuracy, and horizon for each candidate policy.
- Treat 65% as an observed validation target, not a guaranteed future return.
- Add benchmark CSVs before claiming improvement.
