# CrowdSignal Backend: 0 to Hero

This is the index. Study the modules in order. They are written to teach the Django/backend concepts first, then connect them to this project.

## How To Use This

1. Read modules 01 to 04 first. These explain the Django foundation: project structure, settings, ORM, serializers, and DRF views.
2. Read modules 05 to 08 next. These explain auth, routing, Celery, WebSockets, and event flow.
3. Read modules 09 to 11 last. These explain the actual CrowdSignal business logic and how to answer jury questions.
4. Use `backend-teaching-modules.md` for QCM practice after reading these notes.

## Module List

1. [[0-to-hero-modules/01-django-big-picture|01 - Django Big Picture]]
2. [[0-to-hero-modules/02-settings-routing-apps|02 - Settings, Routing, and Apps]]
3. [[0-to-hero-modules/03-orm-models-migrations|03 - ORM, Models, and Migrations]]
4. [[0-to-hero-modules/04-serializers-rest-framework|04 - Serializers and REST Framework]]
5. [[0-to-hero-modules/05-drf-views-generic-views|05 - DRF Views and Generic Views]]
6. [[0-to-hero-modules/06-auth-permissions-security|06 - Auth, Permissions, and Security]]
7. [[0-to-hero-modules/07-celery-background-jobs|07 - Celery and Background Jobs]]
8. [[0-to-hero-modules/08-channels-websockets-events|08 - Channels, WebSockets, and Events]]
9. [[0-to-hero-modules/09-project-domain-flow|09 - Project Domain Flow]]
10. [[0-to-hero-modules/10-pipeline-signal-engine|10 - Pipeline and Signal Engine]]
11. [[0-to-hero-modules/11-jury-defense-cheatsheet|11 - Jury Defense Cheat Sheet]]

## One-Sentence Backend Pitch

CrowdSignal is a Django REST + realtime backend that ingests financial social/news/market data, scores sentiment, computes explainable trading signals, pushes live updates through WebSockets, and protects user-specific actions with JWT/API-key authentication and role/scope permissions.

## Mental Model

A request or event moves through the backend like this:

```text
Client / Stream / Celery Beat
        |
        v
Django URL / Channels Route / Celery Task
        |
        v
View or Consumer or Task
        |
        v
Serializer + Permission + ORM Model
        |
        v
Database / Redis / External API
        |
        v
Response / WebSocket Push / Event Publish
```

## Files You Should Know By Name

- `backend/config/settings/base.py`: global Django, DRF, Celery, Channels configuration.
- `backend/config/urls.py`: REST API route composition.
- `backend/config/asgi.py`: HTTP + WebSocket entrypoint.
- `backend/config/celery.py`: Celery app bootstrap.
- `backend/apps/accounts/*`: auth, users, permissions, API keys.
- `backend/apps/tickers/*`: tracked market symbols and watchlists.
- `backend/apps/social/*`: social/news post storage and feed APIs.
- `backend/apps/sentiment/scorer.py`: FinBERT sentiment scoring.
- `backend/apps/signals/*`: signal snapshots, alerts, accuracy, audit logs.
- `backend/apps/market/*`: prices, indicators, live trade stream, market websocket.
- `backend/apps/portfolio/*`: simulated trading with transaction safety.
- `backend/apps/pipeline/pipeline.py`: main fetch -> score -> signal orchestration.

## 5-Minute Presentation Script

This backend is a Django monolith split into domain apps under `apps/`. The main API is built with Django REST Framework, and most endpoints are authenticated by default through JWT or API keys. The data model is defined with Django ORM models: users, tickers, social posts, market prices, signals, alerts, and portfolio trades.

The main business flow starts with the pipeline. It fetches posts/news for each ticker, cleans text, stores unique social posts, scores unscored text with FinBERT, computes sentiment and momentum, saves a `SignalSnapshot`, creates alerts when needed, and pushes realtime updates through Django Channels.

For background work, Celery runs scheduled tasks such as the pipeline and signal accuracy evaluation. For realtime updates, ASGI routes WebSocket connections to Channels consumers, and Redis is used as the channel layer in multi-process environments.

The backend is designed around three priorities: correctness, security, and explainability. Correctness appears in atomic portfolio trades using database row locks. Security appears in global authentication, roles, and API key scopes. Explainability appears in decision logs, signal explain endpoints, and stored aggregation metrics.
