# 10 - Pipeline and Signal Engine

## Why Pipeline Exists

The pipeline is the orchestrator. It connects many apps into one workflow.

File:

```text
backend/apps/pipeline/pipeline.py
```

Function:

```python
def run_pipeline_for_ticker(symbol: str) -> None:
```

## Step-By-Step Pipeline

### Step 1: Get ticker

```python
ticker = Ticker.objects.get(symbol=symbol)
```

If ticker does not exist, log and stop.

### Step 2: Create scorer and fetchers

```python
scorer = SentimentScorer()
fetchers = [
    (RedditFetcher(), None),
    (StockTwitsFetcher(), None),
    (AlpacaNewsFetcher(), None),
    (YahooNewsFetcher(), None),
    (GoogleNewsFetcher(), ticker.name),
]
```

Each fetcher knows how to pull data from one source.

### Step 3: Fetch, clean, filter, store

For every raw post:

```python
cleaned = clean_text(content)
if not is_quality_post(cleaned):
    continue
```

Then store safely:

```python
SocialPost.objects.get_or_create(
    ticker=ticker,
    source=post_data.get("source", "")[:20],
    external_id=str(post_data.get("external_id") or "")[:200],
    defaults={...},
)
```

### Why `get_or_create`

It avoids duplicate records if the same source item appears again.

## Sentiment Scoring

Unscored posts are selected:

```python
unscored = list(SocialPost.objects.filter(ticker=ticker, sentiment_score__isnull=True))
```

Then scored in batch:

```python
details = scorer.score_batch(texts)
```

Fields updated:

- `sentiment_score`
- `sentiment_label`
- `positive_prob`
- `negative_prob`
- `neutral_prob`

## Signal Engine

File:

```text
backend/apps/signals/engine.py
```

Main function:

```python
def compute_signal(ticker_symbol: str) -> dict | None:
```

### It uses recent data

```python
cutoff = now - timedelta(minutes=30)
posts_qs = SocialPost.objects.filter(
    ticker=ticker,
    fetched_at__gte=cutoff,
    sentiment_score__isnull=False,
)
```

Meaning: only recent scored posts influence the signal.

### Aggregation

```python
agg = compute_aggregated_sentiment(post_dicts, now=now)
raw_sentiment = agg["time_decay_score"]
```

The engine uses time-decay weighted sentiment as the main sentiment.

### Hype dampener

If mentions spike too much, sentiment is reduced.

```python
mention_rate_z = compute_mention_rate_z(post_count, baseline_counts)
sentiment, hype_dampened = apply_hype_dampener(raw_sentiment, mention_rate_z)
```

This helps avoid being fooled by sudden hype.

### Momentum

Momentum uses recent price movement:

```python
raw_momentum = (newest_price - oldest_price) / oldest_price
momentum = max(-1.0, min(1.0, raw_momentum * 10))
```

Momentum is normalized between `-1` and `1`.

### Consistency

```python
consistency = 1.0 - abs(sentiment - momentum) / 2.0
```

If sentiment and momentum agree, consistency is high.

### Final signal

```python
if sentiment > BUY_SENTIMENT_THRESHOLD and consistency > CONSISTENCY_THRESHOLD:
    signal = SignalSnapshot.SIGNAL_BUY
elif sentiment < SELL_SENTIMENT_THRESHOLD and consistency > CONSISTENCY_THRESHOLD:
    signal = SignalSnapshot.SIGNAL_SELL
else:
    signal = SignalSnapshot.SIGNAL_HOLD
```

## Snapshot Creation

The pipeline saves the result:

```python
snapshot = SignalSnapshot.objects.create(
    ticker=result["ticker"],
    sentiment=result["sentiment"],
    momentum=result["momentum"],
    consistency=result["consistency"],
    signal=final_signal,
    post_count=result["post_count"],
)
```

## Decision Logging

Decision logs store explainability:

```python
DecisionLog.objects.create(
    signal_snapshot=snapshot,
    ticker=ticker,
    input_summary=...,
    scoring_detail=...,
    engine_output=...,
)
```

Good jury phrase:

"We do not only store the final signal; we store the reasoning inputs and scoring details."

## Alerts

`check_and_create_alert()` creates alerts for:

- hype fade
- extreme sentiment
- divergence between sentiment and momentum
- suspected pump pattern

It also has cooldown to prevent alert spam.

## WebSocket Push

After saving the snapshot:

```python
push_signal_update({...})
push_market_update(symbol, {...})
```

This updates frontend clients in realtime.

## What To Say To Jury

"The pipeline is the backbone of the product. It fetches data, cleans it, deduplicates it, scores sentiment, computes signal metrics, saves an explainable snapshot, triggers alerts, and broadcasts updates. It is designed so each step is visible and testable."
