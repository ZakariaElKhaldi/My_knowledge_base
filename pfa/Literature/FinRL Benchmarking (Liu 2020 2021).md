# FinRL Benchmarking (Liu 2020-2021)

Sources:

- https://arxiv.org/abs/2011.09607
- https://arxiv.org/abs/2111.09395

## Core Finding

FinRL standardizes trading research around a train-validation-test workflow and reports
trading performance with portfolio metrics, not only prediction accuracy. Common metrics
include cumulative return, annual return, annual volatility, Sharpe ratio, and maximum
drawdown.

## Implementation Implication

CrowdSignal cannot claim trading usefulness from accuracy alone. The experiment layer
must compute trading metrics for the current strategy and baselines.

## Metrics To Add

| Metric | Purpose |
|---|---|
| cumulative_return | Direct profitability |
| annualized_return | Comparable return scale |
| annualized_volatility | Risk denominator |
| Sharpe ratio | Risk-adjusted return |
| Calmar ratio | Return vs max drawdown |
| max_drawdown | Downside risk |
| transaction_cost_adjusted_return | More realistic strategy result |

