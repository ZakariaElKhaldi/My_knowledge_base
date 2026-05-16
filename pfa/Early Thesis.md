## 1. Core Thesis

The crowd contains signal, but the crowd alone does not reliably predict the market.

The strongest thesis is:

> CrowdSignal shows that market movement is not driven by one actor, one metric, or one
> direction of causality. It behaves like a feedback system where attention, early
> adopters, retail discussion, expert/news signals, volume pressure, price action, and
> model confidence continuously pull on each other.

Short version:

> The crowd does not simply predict the market. The crowd becomes part of the market's
> gravity.

## 2. Experiment Evidence

Experiment window in the local database: 2026-03-11 to 2026-05-14.

| Measure                    |  Count |
| -------------------------- | -----: |
| Signal snapshots           |  6,585 |
| Evaluated accuracy records |  5,492 |
| Social posts               | 16,743 |
| Price snapshots            | 11,742 |

Main accuracy result:

| Horizon | Correct / Evaluated | Accuracy | Baseline relation              |
| ------- | ------------------: | -------: | ------------------------------ |
| 1h      |       3,221 / 5,384 |   59.83% | Above 49.62% majority baseline |
| 24h     |       2,432 / 5,345 |   45.50% | Below 49.62% majority baseline |

Truth:

> The system has a meaningful short-term edge, but the edge decays over 24h.

So the correct claim is not:

> Social media predicts the market.

The correct claim is:

> Social media acts as an early pressure signal. Its predictive power depends on timing,
> ticker, attention intensity, market momentum, and whether the signal is absorbed or
> reversed after the first reaction.

## 3. Multi-Matrix Prediction

The experiment did not rely on one metric. It fused several views of the same market
event:

- live/seed market price snapshots for momentum and later accuracy checks,
- social time-series data from recent scored posts,
- aggregated sentiment metrics: bullish ratio, normalized index, time-decay score, and
  source-weighted score,
- signal-engine interaction features: sentiment, momentum, consistency, and post count,
- model outputs from rule-based, ensemble, XGBoost, and ML prediction methods.

Direct answer:

> Using more than crowd sentiment improved the short-term prediction, but not the 24h
> prediction.

Method averages:

| Method     | 1h accuracy | 24h accuracy | Interpretation                             |
| ---------- | ----------: | -----------: | ------------------------------------------ |
| Rule-based |      60.77% |       44.14% | Strongest 1h average, weak 24h             |
| Ensemble   |      60.20% |       46.66% | Stable short-term, best method-level 24h   |
| XGBoost    |      58.86% |       45.73% | Similar to ensemble, not decisively better |
| ML model   |       7.69% |          N/A | Too few evaluated records for conclusion   |

Signal-type averages:

| Signal | 1h accuracy | 24h accuracy | Interpretation |
|---|---:|---:|---|
| BUY | 62.48% | 49.74% | Best short-term direction |
| SELL | 60.12% | 52.33% | Best 24h direction |
| HOLD | 58.81% | 39.04% | Useful short-term, weak over 24h |

Truth:

> More matrices do not automatically mean better prediction. They help when they are
> aligned in time and interpreted as interacting forces. Live market data tells what the
> market is doing now, social time-series data tells where attention is building, and
> signal metrics summarize the pressure between them.

## 4. Peaks, Lows, and Averages

Ticker peaks and lows:

| Category | Ticker | Accuracy |
|---|---:|---:|
| Best 1h ticker | TSLA | 67.21% |
| Worst 1h ticker | GOOGL | 51.93% |
| Best 24h ticker | MA | 56.57% |
| Worst 24h ticker | AMZN | 38.51% |

Daily peaks and lows:

| Category | Date | Accuracy |
|---|---:|---:|
| Best 1h day | 2026-04-03 | 71.08% |
| Worst 1h day | 2026-05-11 | 16.67% |
| Best 24h day | 2026-03-11 | 58.93% |
| Worst 24h day | 2026-03-18 | 30.49% |

Interpretation:

> The system is event-sensitive. Some tickers and days produce strong predictive structure,
> while others collapse into noise. This supports the idea that prediction quality depends
> on market regime, ticker behavior, and timing.

## 5. Confidence Analysis

There were 3,606 evaluated records with non-null prediction confidence.

Confidence-threshold results:

| Threshold | 1h accuracy | 24h accuracy |
|---|---:|---:|
| Confidence >= 0.50 | 59.34% | 46.19% |
| Confidence >= 0.60 | 59.72% | 46.56% |
| Confidence >= 0.70 | 59.75% | 46.26% |
| Confidence >= 0.75 | 60.03% | 46.34% |
| Confidence >= 0.80 | 58.31% | 46.27% |
| Confidence >= 0.90 | 56.02% | 49.38% |

Confidence clusters:

| Cluster | Confidence range | Records | Avg confidence | 1h accuracy | 24h accuracy |
|---|---:|---:|---:|---:|---:|
| Weak confidence | 0.50-0.60 | 667 | 0.5596 | 57.68% | 44.58% |
| Moderate confidence | 0.60-0.70 | 799 | 0.6503 | 59.65% | 47.37% |
| Strong confidence | 0.70-0.80 | 798 | 0.7519 | 62.11% | 46.23% |
| Very strong confidence | 0.80-0.90 | 809 | 0.8484 | 59.73% | 44.39% |
| Extreme confidence | 0.90-1.00 | 533 | 0.9342 | 56.02% | 49.38% |

Cluster interpretation:

- Strong confidence was the best 1h cluster at 62.11%.
- Extreme confidence was not the best 1h cluster; it fell to 56.02%.
- Extreme confidence had the best 24h cluster result at 49.38%, but that is still only
  around baseline.
- Confidence helps as a filter, but it is not proof of correctness.

Truth:

> The model's confidence is not perfectly calibrated. A more confident prediction is not
> always a more correct prediction.

Correct thesis wording:

> Confident predictions preserve the short-term edge, especially around 1h, but confidence
> alone is not enough. The model can be highly confident and still wrong when the market
> regime changes or the signal has already been absorbed.

## 6. Causal Framing: Not Chicken and Egg

The market is not a simple cause-effect system.

The weak framing is:

> Sentiment causes price.

or:

> Price causes sentiment.

The better framing is:

> The market behaves more like a gravitational feedback system than a chicken-and-egg
> system.

The system loops:

> attention -> signal -> price reaction -> more attention -> new signal

This means prediction must be understood as feedback, not one-way causality.

## 7. Attention Is the Strongest Force

The strongest actor is not raw sentiment. It is attention.

Observed patterns:

- post_count -> signal_count is one of the strongest edges,
- retail_commenters_attention -> crowd_consensus_attention,
- price_return -> retail_commenters_attention,
- early_adopters_attention -> market_price.

Truth:

> In this system, attention behaves like mass. The more attention an actor accumulates, the
> stronger its gravitational pull becomes.

## 8. Crowd Structure

The crowd is not one body. It has layers.

Early adopters matter because the strongest archetype edge found was:

> early_adopters -> retail_commenters

Meaning:

- early posts often precede wider retail reaction,
- early adopters pull later retail actors,
- the crowd does not move all at once; it cascades.

Retail feedback loop:

> retail_commenters -> early_adopters -> retail_commenters

Larger market loop:

> retail_commenters -> early_adopters_attention -> market_price ->
> crowd_consensus_attention -> early_adopters -> retail_commenters

Truth:

> The market eats its own signal. Crowd attention creates movement, movement creates more
> attention, and the new attention reinforces or mutates the original signal.

## 9. Whale and Institution Limitation

Whales and institutions are not directly visible in the current database.

Because the system does not contain institutional ownership, block trade identity, or
order-flow identity, large actors are only visible through proxies such as abnormal volume.

Observed proxy edge:

> whales_institutions -> expert_news_attention

Honest wording:

> Whale-like pressure is visible through abnormal volume, but direct whale identification
> requires institutional ownership, block trade, or order-flow data.

## 10. Comparison With Literature

This comparison only uses numbers that are present in the project outputs, the local
literature notes, or web-checked sources. If a paper reports a different task metric
such as F1, Sharpe, Calmar, cumulative reward, or return impact, it is treated as
related evidence, not as a direct accuracy benchmark.

Project result to compare against:

| CrowdSignal metric | Result | Direct interpretation |
|---|---:|---|
| 1h directional accuracy | 59.83% | Above 49.62% majority baseline |
| 24h directional accuracy | 45.50% | Below 49.62% majority baseline |
| BUY/SELL-only directional match | 51.30% | Slightly above random direction |
| Best method-level 1h accuracy | 60.77% rule-based | Short-term signal is strongest |
| Best method-level 24h accuracy | 46.66% ensemble | Still below majority baseline |

Direct head-to-head numbers:

| Comparison | CrowdSignal number | Comparator number | Difference | Meaning |
|---|---:|---:|---:|---|
| 1h accuracy vs majority baseline | 59.83% | 49.62% | +10.21 pp | Clear short-term lift |
| 24h accuracy vs majority baseline | 45.50% | 49.62% | -4.12 pp | No 24h lift |
| Rule-based 1h vs ensemble 1h | 60.77% | 60.20% | Rule-based +0.57 pp | Rule-based is slightly better at 1h |
| Ensemble 24h vs rule-based 24h | 46.66% | 44.14% | Ensemble +2.52 pp | Ensemble is better at 24h |
| Ensemble 24h vs XGBoost 24h | 46.66% | 45.73% | Ensemble +0.93 pp | Ensemble is only slightly better |
| BUY 1h vs SELL 1h | 62.48% | 60.12% | BUY +2.36 pp | BUY signals are better short-term |
| SELL 24h vs BUY 24h | 52.33% | 49.74% | SELL +2.59 pp | SELL signals are better at 24h |
| Strong confidence 1h vs extreme confidence 1h | 62.11% | 56.02% | Strong +6.09 pp | Extreme confidence is not better calibrated |
| Best 1h day vs worst 1h day | 71.08% | 16.67% | +54.41 pp | Performance is highly regime/event-sensitive |
| Best 1h ticker vs worst 1h ticker | 67.21% | 51.93% | +15.28 pp | Performance depends strongly on ticker |

Literature numeric-distance table:

| Literature benchmark                                         |               Literature number |                      Closest CrowdSignal number |                           Numeric distance | Valid head-to-head?                      |
| ------------------------------------------------------------ | ------------------------------: | ----------------------------------------------: | -----------------------------------------: | ---------------------------------------- |
| Liu et al. 2023 best FinBERT + ensemble SVM F1               |                       65.30% F1 |                              59.83% 1h accuracy |                                   -5.47 pp | No, F1 vs accuracy                       |
| Liu et al. 2023 ensemble improvement over standalone         |                  +4 to +5 pp F1 | Ensemble 24h over rule-based: +2.52 pp accuracy | CrowdSignal is about 1.48 to 2.48 pp lower | Partial only, different metric and setup |
| La Morgia et al. 2023 pump detection                         |                       94.50% F1 |                            No pump-detection F1 |                                        N/A | No                                       |
| Affuso & Lahtinen 2019 positive sentiment return effect      |     +0.036% daily return effect |                    No return-effect coefficient |                                        N/A | No                                       |
| Affuso & Lahtinen 2019 negative sentiment return effect      |     -0.078% daily return effect |                    No return-effect coefficient |                                        N/A | No                                       |
| Affuso & Lahtinen 2019 negative vs positive effect magnitude |    2.17x larger negative effect |               SELL 24h is 2.59 pp above BUY 24h |                 Directionally related only | No                                       |
| Hirchoua et al. 2024 cumulative reward lift                  |                            +70% |                                No reward metric |                                        N/A | No                                       |
| Hirchoua et al. 2024 Calmar ratio                            |                0.9 -> 1.3, +0.4 |                                No Calmar metric |                                        N/A | No                                       |
| Hirchoua et al. 2024 Sharpe ratio                            |          about 1.0 -> 1.4, +0.4 |                                No Sharpe metric |                                        N/A | No                                       |
| Warkulat & Pelster 2024 highest WSB attention HPR            |                       -8.5% HPR |                                   No HPR metric |                                        N/A | No                                       |
| Corbet et al. 2022 WSB event CAR                             |                +404 to +542 bps |                                   No CAR metric |                                        N/A | No                                       |
| Mu 2023 optimized LSTM improvement                           | +10.74% average R^2 improvement |                            No R^2 optimizer run |                                        N/A | No                                       |
| GNN sentiment forecasting note                               |             +0.3 to +0.5 Sharpe |                                No Sharpe metric |                                        N/A | No                                       |

Head-to-head truth:

> The only fully valid numeric head-to-head comparisons today are inside CrowdSignal:
> against the majority baseline, between our own methods, between signal types, between
> confidence bands, and between tickers/days. Literature numbers are useful benchmarks,
> but most are not the same metric, so they should be shown as numeric distance rather
> than as wins or losses.

New literature implementation implications:

| Literature addition                                    | What it changes in CrowdSignal                                                                                      |
| ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------- |
| [[The Social Signal (2024)]]                           | Split attention from sentiment because attention can predict reversal while sentiment can predict positive returns. |
| [[Social Media Attention Retail Trades (Hu Yan 2024)]] | Treat abnormal Reddit attention as an event and compute CAR/HPR around spikes.                                      |
| [[Retail Attention Earnings StockTwits (2024)]]        | Separate ticker-level attention from market-level attention before judging signal quality.                          |
| [[Place Your Bets WSB Value (Bradley 2024)]]           | Add regime and quality filters because WSB-style advice quality can decay after major meme-stock events.            |
| [[WSB Opinion Leaders (Mancini 2024)]]                 | Add user-quality proxies when author identity exists; otherwise avoid claiming opinion-leader detection.            |
| [[FinRL Benchmarking (Liu 2020 2021)]]                 | Add trading metrics: cumulative return, Sharpe, Calmar, max drawdown, transaction-cost-adjusted return.             |

Implementation rule:

> Before improving the model, generate benchmark outputs that expose the current model's
> F1/AUC, CAR/HPR, Sharpe/Calmar, and baseline deltas. Improvements must then be judged
> against this frozen current-model benchmark.

Literature comparison:

| Source                                                              |                                                                                                      Reported finding / number |                                                                          CrowdSignal comparable number | Comparison                                                                                                                                                                    |
| ------------------------------------------------------------------- | -----------------------------------------------------------------------------------------------------------------------------: | -----------------------------------------------------------------------------------------------------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Affuso & Lahtinen, 2019, social-media sentiment and market behavior |                                                   Positive sentiment direct return effect: 0.036%; negative sentiment: -0.078% |                        No return-effect coefficient estimated; 1h accuracy 59.83%, 24h accuracy 45.50% | Supports that social sentiment contains market information, especially asymmetric negative pressure. Our experiment validates directional prediction, not return-effect size. |
| Liu et al., 2023, StockTwits + FinBERT + ensemble SVM               |                                                                        Ensemble F1-score is 4-5% better than standalone models |  Ensemble: 60.20% 1h / 46.66% 24h; rule-based: 60.77% 1h / 44.14% 24h; XGBoost: 58.86% 1h / 45.73% 24h | Our ensemble did not beat rule-based at 1h, but it was the best method-level 24h result by +2.52 pp over rule-based and +0.93 pp over XGBoost.                                |
| La Morgia et al., 2023, pump-and-dump detection                     |                                                                                               94.5% F1-score within 25 seconds |                                                  No validated pump-detection F1; 94 alert records only | Not directly comparable. Our alert/manipulation layer is a proxy layer, not a validated real-time fraud detector.                                                             |
| Hirchoua et al., 2024, DDQN + sentiment trading                     |                                                             +70% cumulative reward; Calmar 0.9 -> 1.3; Sharpe about 1.0 -> 1.4 |                                                No trading simulation, Sharpe, Calmar, or reward metric | Not directly comparable. This is an important next-step benchmark if the project adds portfolio backtesting.                                                                  |
| Liu, 2024, investor-sentiment aggregation review                    |                                                    Aggregation method directly affects reliability of social sentiment indices | Individual feature correlations were weak; multi-matrix system produced 59.83% at 1h but 45.50% at 24h | Strongly aligned. Our results show that raw sentiment alone is insufficient and must be validated against market outcomes.                                                    |
| Warkulat & Pelster, 2024, r/wallstreetbets attention                |                             Highest WSB attention positions realize -8.5% holding-period returns while average HPR is positive |       Attention edges are strongest, but 24h accuracy is weak; extreme confidence is only 56.02% at 1h | Supports our caution that attention is powerful but not always bullish or reliably predictive.                                                                                |
| Corbet et al., 2022, r/wallstreetbets attention events              | r/wallstreetbets target firms show +404 to +542 bps CAR around the [-1, +1] event window; longer CARs remain significant at 1% |                                    Our best daily 1h accuracy: 71.08%; worst daily 1h accuracy: 16.67% | Supports event sensitivity. Our result is not a CAR estimate, but it agrees that attention effects are concentrated around events and regimes.                                |
| FinLlama, 2024                                                      |         FinLlama improves financial sentiment classification and portfolio-management returns versus older sentiment baselines |           Current system uses rule/ensemble/XGBoost/ML signal methods, not an LLM sentiment classifier | Related future work, not a current benchmark.                                                                                                                                 |
| Ruan & Jiang, 2025, FinBERT-enhanced XGBoost                        |              FinBERT-enhanced features outperform technical-only and lexicon baselines in AUC, F1, and simulated profitability |                                           XGBoost: 58.86% 1h / 45.73% 24h; no AUC/F1/profitability run | Directionally related, but not directly comparable until CrowdSignal exports the same AUC/F1/trading metrics.                                                                 |

Remaining local literature notes:

| Local literature note | Number or finding available in the vault | CrowdSignal relation |
|---|---|---|
| Distilling wisdom of crowds (Dong 2024) | No hard numeric benchmark in the local note | Conceptually related to weighting high-quality crowd comments; current project has no user-level profit/reputation weighting. |
| FinLlama (Konstantinidis 2024) | Local note says portfolio Sharpe is higher than FinBERT during 2020 volatility, but does not give a numeric Sharpe | Future LLM sentiment benchmark; not a current model in the experiment. |
| Forecasting stock market volatility (Saravanos 2025) | Local note says Twitter diffusion and prominent-user influence improve predictive power, but gives no table value | Supports adding diffusion/user influence enrichment; current project has post counts and source weighting, not follower-network diffusion. |
| GNN Sentiment Stock Forecasting (Expert Systems 2025) | Local note reports Sharpe improvement of about 0.3-0.5 over independent-asset baselines | Related to the project gravity graph; current project has lagged correlations, not a trained GNN or Sharpe backtest. |
| MambaStock (Shi 2024) | Local note says MambaStock outperforms LSTM, Transformer, and classical baselines, but gives no numeric value | Price-sequence baseline candidate; current system is social/market-signal fusion, not pure OHLCV sequence modeling. |
| Mu 2023 optimized deep learning | Local note reports average R^2 improvement of 10.74% over standard parameter settings | Related to hyperparameter optimization; current experiment did not run optimizer comparisons. |
| News vs. Social Media (Kim-Hahm 2025) | Local note says social media affects volume/volatility for Amazon and Microsoft, while Apple is diluted | Matches ticker sensitivity: CrowdSignal varies strongly by ticker, but our table measures accuracy, not volume/volatility regression effects. |
| RETuning Chain-of-Thought (2025) | Local note says stock-movement accuracy improves over supervised fine-tuning, but gives no numeric value | Useful for future explanation layer; current `DecisionLog` is mechanistic, not LLM reasoning-based. |
| WSB Retail Attention (Long 2024) | Local note reports a positive coefficient significant at 1% for days 1-5 | Supports short-window attention effects; CrowdSignal's strongest accuracy is also short-window 1h, while 24h weakens. |

Comparison truth:

> CrowdSignal matches the literature's broad finding that social attention and sentiment
> contain market information, but our measured edge is narrower: useful at 1h, weak at
> 24h, and not yet validated as a trading-return or fraud-detection system.

The table also prevents overclaiming:

- We can compare our model methods against each other because they share the same
  validation records.
- We cannot honestly say CrowdSignal beats papers reporting F1, Sharpe, Calmar, or
  cumulative returns until the project computes those same metrics.
- The strongest confirmed contribution is the feedback-system framing: attention,
  sentiment, price movement, volume, and model confidence interact rather than acting as
  independent predictors.

Web-checked sources used for the comparison:

- La Morgia et al., "The Doge of Wall Street": https://arxiv.org/abs/2105.00733
- Affuso & Lahtinen, "Social media sentiment and market behavior": https://ideas.repec.org/a/spr/empeco/v57y2019i1d10.1007_s00181-018-1430-y.html
- Liu et al., StockTwits + FinBERT + ensemble SVM: https://peerj.com/articles/cs-1403.pdf
- Hirchoua et al., DDQN + sentiment trading: https://www.researchgate.net/publication/383030662_Algorithmic_Trading_Using_Double_Deep_Q-Networks_and_Sentiment_Analysis
- Liu, "Methods for aggregating investor sentiment from social media": https://www.nature.com/articles/s41599-024-03434-2
- Warkulat & Pelster, r/wallstreetbets attention: https://www.sciencedirect.com/science/article/pii/S1057521924006537
- Corbet et al., r/wallstreetbets attention and firm stability: https://researchcommons.waikato.ac.nz/bitstream/handle/10289/14916/Reddit.pdf
- FinLlama: https://arxiv.org/abs/2403.12285
- Ruan & Jiang, FinBERT-enhanced stock prediction: https://ideas.repec.org/a/gam/jmathe/v13y2025i17p2747-d1733041.html

## 11. Limitations

Important limitations:

- The local experiment does not contain a clean A/B test where a pure sentiment-only model
  runs beside the multi-matrix model on the exact same events.
- The honest comparison is against the majority baseline and against the behavior of
  individual features.
- Individual feature correlations with correctness were weak. Sentiment, momentum,
  consistency, post count, bullish ratio, normalized index, time-decay score, and
  source-weighted score did not behave like reliable standalone predictors.
- The ML model confidence field is not perfectly calibrated.
- The 24h horizon is much weaker than the 1h horizon.

## 12. Final Thesis Truth

The final thesis say:

> CrowdSignal demonstrates that social-market prediction is not a simple sentiment problem.
> Crowd sentiment has short-term predictive value, especially around immediate reactions,
> but its strength comes from interaction with attention, price momentum, volume pressure,
> signal confidence, and timing. The system is useful as a short-term pressure map, not as
> a universal 24h predictor.

Defense version:

> We do not claim that social media predicts the market by itself. We claim that social
> attention becomes part of the market's feedback system. The strongest predictive signal
> appears when crowd attention, market movement, and model confidence align in the short
> window before the market absorbs or reverses the information.

|                                     |                                                    |
| ----------------------------------- | -------------------------------------------------- |
| easures short-term attention impact |                                                    |
| HPR                                 | Compare to Warkulat & Pelster attention portfolios |
| Abnormal return                     |                                                    |
