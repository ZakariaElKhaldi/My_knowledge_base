# Backend Teaching Modules (Exam + Jury Prep)

Use this as a training workbook. Each module has:
1. Objective
2. What to explain
3. Code anchors
4. QCM questions
5. Oral-defense questions

---

## Module 1: Django Backbone

### Objective
Explain how the backend boots and routes traffic.

### What to explain
- `settings` defines installed apps, auth defaults, database, cache, Celery, Channels.
- `urls.py` composes app endpoints.
- `asgi.py` serves HTTP + WebSocket.
- `celery.py` boots async workers.

### Code anchors
- `backend/config/settings/base.py`
- `backend/config/urls.py`
- `backend/config/asgi.py`
- `backend/config/celery.py`

### QCM
1. Which file combines HTTP and WebSocket protocols?
- A) `wsgi.py`
- B) `asgi.py`
- C) `urls.py`
- D) `manage.py`
- Correct: **B**

2. Default global DRF permission is:
- A) `AllowAny`
- B) `IsAdminUser`
- C) `IsAuthenticated`
- D) `DjangoModelPermissions`
- Correct: **C**

### Oral-defense
- Why ASGI and not only WSGI?
- What is the risk of setting broad `ALLOWED_HOSTS` in production?

---

## Module 2: Auth, Roles, and Scopes

### Objective
Defend the security model.

### What to explain
- `CustomUser` with email login + role.
- JWT + OAuth + API key support.
- Role checks (`IsAdmin`, `IsAnalystOrAdmin`) and scope checks (`required_scopes`).

### Code anchors
- `backend/apps/accounts/models.py`
- `backend/apps/accounts/authentication.py`
- `backend/apps/accounts/permissions.py`
- `backend/apps/accounts/views.py`

### QCM
1. API key can be passed using:
- A) `Authorization: Bearer <key>` only
- B) Cookie only
- C) `Authorization: ApiKey <key>` or `X-API-Key`
- D) Query parameter only
- Correct: **C**

2. Why keep `AUTH_USER_MODEL` custom from the beginning?
- A) Faster migrations
- B) Avoid hard migration pain later when changing user schema
- C) To disable admin
- D) For frontend styling
- Correct: **B**

### Oral-defense
- Why combine JWT and API key auth?
- How would you harden JWT and refresh flow in production?

---

## Module 3: Domain Data Model

### Objective
Show clean separation of concerns across apps.

### What to explain
- `tickers`: symbols + watchlist.
- `social`: posts from multiple sources with dedup keys.
- `signals`: snapshots, alerts, accuracy, audit logs.
- `market`: price snapshots and trade ticks.
- `portfolio`: positions/trades.

### QCM
1. Duplicate social posts are prevented mainly by:
- A) frontend filter
- B) Redis cache
- C) `unique_together (ticker, source, external_id)`
- D) Celery retry policy
- Correct: **C**

2. Best model for explainability of decisions:
- A) `Trade`
- B) `DecisionLog`
- C) `UserPreference`
- D) `Watchlist`
- Correct: **B**

### Oral-defense
- Why split models into separate apps instead of one giant app?

---

## Module 4: Pipeline Event Flow (Most Important)

### Objective
Answer “how data moves end-to-end”.

### Event flow you should memorize
1. Fetch source posts/news.
2. Clean/filter text.
3. Persist unique `SocialPost`.
4. Score with FinBERT.
5. Aggregate sentiment + momentum.
6. Save `SignalSnapshot`.
7. Generate alerts if needed.
8. Push websocket update.
9. Publish domain event to Redis bus.

### Code anchors
- `backend/apps/pipeline/pipeline.py`
- `backend/apps/signals/engine.py`
- `backend/apps/signals/alerts.py`
- `backend/apps/signals/utils.py`
- `backend/apps/events/bus.py`

### QCM
1. Pipeline orchestration entry point is:
- A) `market/views.py`
- B) `pipeline/pipeline.py`
- C) `export/views.py`
- D) `accounts/views.py`
- Correct: **B**

2. Signal websocket broadcast helper:
- A) `push_market_update`
- B) `publish`
- C) `push_signal_update`
- D) `run_pipeline`
- Correct: **C**

### Oral-defense
- Why keep event bus publish failures non-fatal?
- How would you make event delivery guaranteed (at-least-once)?

---

## Module 5: Realtime (Channels)

### Objective
Explain WebSocket behavior and auth.

### What to explain
- `/ws/signals/` uses JWT auth middleware.
- `/ws/market/{TICKER}/` uses group subscriptions.
- Channel layer is Redis in multi-process production.

### QCM
1. In-memory channel layer limitation:
- A) Too secure
- B) Works only per-process; cross-process pushes fail
- C) Disables HTTP
- D) Breaks migrations
- Correct: **B**

2. Market consumer group naming style:
- A) `signal_{ticker}`
- B) `market_{ticker}`
- C) `ticker.market`
- D) `group_{user}`
- Correct: **B**

### Oral-defense
- Why ASGI + Daphne needed for websocket endpoints?

---

## Module 6: Celery + Scheduling

### Objective
Explain background execution.

### What to explain
- Worker executes tasks.
- Beat triggers schedules.
- Examples: `pipeline.run_pipeline`, `signals.evaluate_accuracy`.
- Overlap protection with cache lock key.

### QCM
1. Beat’s role is to:
- A) execute every task itself
- B) schedule tasks
- C) replace Redis
- D) serve APIs
- Correct: **B**

2. Lock key in pipeline task is used to:
- A) encrypt payloads
- B) prevent overlapping runs
- C) speed database
- D) refresh JWT
- Correct: **B**

### Oral-defense
- What happens if worker is down but beat is up?

---

## Module 7: Transaction Safety in Portfolio

### Objective
Defend financial correctness.

### What to explain
- Buy/sell wrap writes in `transaction.atomic()`.
- Use `select_for_update()` row locks.
- Validate funds and position quantity before write.

### QCM
1. Without row locks, major risk is:
- A) slower UI only
- B) duplicate users
- C) race conditions causing overspend/oversell
- D) wrong URL routing
- Correct: **C**

2. `transaction.atomic()` guarantees:
- A) all writes in block commit or rollback together
- B) automatic retries forever
- C) websocket auth
- D) model serialization
- Correct: **A**

### Oral-defense
- Why does correctness matter more than throughput here?

---

## Module 8: Analytics + Export

### Objective
Explain value-add endpoints beyond CRUD.

### What to explain
- Analytics services: movers, correlations, heatmap, backtests.
- Export supports JSON/CSV and filters.
- Throttling for expensive operations.

### QCM
1. Backtest endpoint protection includes:
- A) No auth
- B) Analyst/admin permission + throttle
- C) CSRF only
- D) Admin only and no rate limit
- Correct: **B**

2. Export endpoint can return:
- A) XML only
- B) CSV and JSON
- C) protobuf only
- D) HTML only
- Correct: **B**

---

## Module 9: Fast Oral Drill (20 Questions)

1. Why custom user model?
2. Why DRF generic views in some places and APIView in others?
3. Why JWT + OAuth + API keys together?
4. How dedup works for social posts?
5. How signal thresholds are applied?
6. Where is explainability stored?
7. How alerts are cooled down?
8. Why Celery instead of synchronous pipeline?
9. How periodic tasks are scheduled?
10. How websocket auth works?
11. Why Redis channel layer in production?
12. How race conditions are prevented in trading?
13. What are `required_scopes` used for?
14. How market quote freshness is handled?
15. How fallback behavior works if external API fails?
16. How quality filtering is done on social text?
17. Why source-tracking on market prices?
18. Which pieces are MVP vs scaffolded?
19. What would you scale first under load?
20. What observability would you add next?

---

## Module 10: Final Night Revision Plan (90 minutes)

1. 20 min: Read `backend-0-to-hero.md` once.
2. 20 min: Practice Module 4 and 7 out loud (pipeline + transaction safety).
3. 20 min: Solve all QCM without looking at answers.
4. 20 min: Answer 10 oral questions from Module 9 in your own words.
5. 10 min: Build your 2-minute architecture pitch.

---

## 2-Minute Pitch Template

"This backend is a Django monolith structured by domain apps. DRF serves authenticated APIs with JWT, OAuth, and optional API-key scopes. Social and market data are ingested, cleaned, scored, and transformed into explainable signal snapshots. Celery handles periodic and heavy background processing, while Channels pushes realtime updates to clients. For correctness, portfolio trades use atomic DB transactions with row-level locks. The design prioritizes security, explainability, and reliability, with advanced analytics and strategy automation layered on top." 

