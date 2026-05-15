# 09 - Project Domain Flow

## The Main Domain Objects

### User

Authenticated person using the platform.

### Ticker

A tracked stock symbol like `AAPL` or `TSLA`.

### SocialPost

A social/news item related to a ticker.

### PriceSnapshot

A market price record.

### SignalSnapshot

The generated trading signal.

### AlertFlag

A warning created when signal behavior looks risky or unusual.

### Portfolio / Position / Trade

Paper trading records.

## Main Business Flow

```text
Ticker exists
    -> pipeline fetches social/news posts
    -> text is cleaned
    -> post is deduplicated and stored
    -> FinBERT scores sentiment
    -> signal engine aggregates sentiment + momentum
    -> SignalSnapshot is saved
    -> alerts may be created
    -> websocket update is pushed
    -> event is published
```

## Social Data Flow

Sources:

- Reddit
- StockTwits
- Alpaca News
- Yahoo News
- Google News

Stored model:

```python
class SocialPost(models.Model):
    ticker = models.ForeignKey("tickers.Ticker", on_delete=models.CASCADE, related_name="posts")
    source = models.CharField(max_length=20, choices=SOURCE_CHOICES)
    external_id = models.CharField(max_length=200)
    content = models.TextField()
    cleaned_text = models.TextField(blank=True)
    sentiment_score = models.FloatField(null=True, blank=True)
    sentiment_label = models.CharField(max_length=20, choices=LABEL_CHOICES, blank=True)
```

## Market Data Flow

Market stream receives trade ticks.

Then:

1. Store raw `TradeTick`.
2. Update/create minute-level `PriceSnapshot`.
3. Push update to `market_{symbol}` websocket group.

## Signal Flow

Signal engine gets:

- recent scored posts
- recent price snapshots

It computes:

- sentiment
- momentum
- consistency
- final signal: BUY, SELL, HOLD

## Portfolio Flow

User submits buy/sell.

Backend:

1. validates symbol and quantity
2. fetches latest price
3. locks portfolio/position rows
4. updates cash and quantity
5. stores trade history
6. returns updated portfolio

## What To Say To Jury

"The project is event-driven around tickers. Every important object is connected to a ticker: posts, prices, signals, alerts, and analytics. This makes it easy to trace one symbol from raw data to final dashboard output."
