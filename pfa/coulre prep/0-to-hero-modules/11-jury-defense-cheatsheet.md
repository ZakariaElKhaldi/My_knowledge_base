# 11 - Jury Defense Cheat Sheet

## Best Short Architecture Answer

"The backend is a Django monolith organized into domain apps. DRF exposes authenticated REST APIs, Celery runs scheduled and heavy jobs, Channels handles realtime WebSockets, PostgreSQL stores persistent data, and Redis supports Celery, Channels, cache, and pub/sub events."

## Common Questions

### Why Django?

Because the project needs fast, reliable backend development with ORM, auth, admin, migrations, and a strong API ecosystem. Django gives stable foundations, and DRF/Channels/Celery extend it for APIs, realtime, and async work.

### What is the ORM doing?

It maps Python model classes to database tables. It lets us query with Python like `Ticker.objects.get(symbol="AAPL")` instead of writing raw SQL manually.

### Why serializers?

Serializers convert Django model objects to JSON and validate incoming JSON before creating/updating database rows.

### Why generic views?

For standard CRUD endpoints, generic views remove boilerplate. For custom business actions like buy/sell or signal explanation, we use `APIView`.

### How does auth work?

DRF checks authentication classes globally. API key auth checks `Authorization: ApiKey` or `X-API-Key`; JWT auth checks bearer tokens. Permissions then verify roles/scopes.

### How do you prevent duplicate posts?

The `SocialPost` model has a unique constraint on `(ticker, source, external_id)`, and the pipeline uses `get_or_create`.

### How is the signal created?

The engine looks at recent scored social posts and recent price snapshots. It computes aggregated sentiment, momentum, and consistency, then applies thresholds to output BUY, SELL, or HOLD.

### Is the signal explainable?

Yes. `DecisionLog` stores input summary, scoring detail, and engine output. The explain endpoint also exposes aggregation metrics and counts.

### Why Celery?

The pipeline and accuracy evaluation can be slow or scheduled. Celery keeps that work out of normal API request handling.

### Why Channels?

Signals and market prices should update live. Channels lets the server push updates to connected clients over WebSockets.

### Why Redis?

Redis is used for Celery queueing, Celery results, Channels cross-process messaging, caching, and event pub/sub.

### How do you avoid portfolio race conditions?

Buy/sell endpoints use `transaction.atomic()` and `select_for_update()` to lock portfolio and position rows during updates.

### What is production risk?

Production needs stronger settings: restricted `ALLOWED_HOSTS`, strict CORS, secure cookies, real secret management, logging/monitoring, and Redis-backed Channels.

### What is MVP vs future work?

Core auth, ingest, signal, portfolio, export, and analytics are implemented. Some intelligence and strategy automation features are scaffolded for post-MVP expansion.

## Hard Questions And Defensible Answers

### If FinBERT is slow, what happens?

Currently batch scoring reduces repeated calls. For scale, I would move scoring fully into Celery, cache model loading per worker, and possibly use a dedicated inference service.

### If Redis fails, does the system stop?

Core database writes can continue, but Celery, channel delivery, and pub/sub are affected. Some publish helpers catch and log failures so signal generation itself does not crash because of event publishing.

### If two users buy at the same time, what happens?

They have separate portfolios, so no conflict. If the same user sends two simultaneous trades, row locks protect the portfolio and position from inconsistent updates.

### Why not microservices?

For a PFA/MVP, a modular monolith is simpler, easier to test, and avoids distributed-system complexity. The app boundaries still make future extraction possible if needed.

### How would you scale this?

First scale workers horizontally, use Redis-backed Channels, optimize database queries/indexes, split inference into workers/services, and add observability. Only after that consider service extraction.

## Final Answer Template

When stuck, answer in this shape:

```text
In our current implementation, this is handled by <component/file>.
The reason is <correctness/security/performance/explainability>.
The limitation is <honest limitation>.
The next production improvement would be <realistic next step>.
```
