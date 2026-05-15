# 01 - Django Big Picture

## What Django Is

Django is a Python web framework. A web framework gives you standard building blocks so you do not manually implement routing, database access, authentication, forms, security middleware, admin, and request handling from scratch.

In this project, Django is the backend foundation. Django itself handles the application lifecycle, settings, database models, middleware, URLs, and admin. Django REST Framework adds API tools on top. Channels adds WebSocket support. Celery adds background jobs.

## The Basic Django Request Lifecycle

When a normal HTTP request comes in, the flow is:

```text
Browser / Frontend
    -> Django server
    -> middleware
    -> URL resolver
    -> view function/class
    -> serializer / model / business logic
    -> database or external services
    -> response
```

In this project, a request such as:

```http
GET /api/tickers/AAPL/signal/
Authorization: Bearer <jwt>
```

roughly does this:

```text
Django receives request
    -> config/urls.py matches route
    -> apps.signals.urls matches ticker signal URL
    -> TickerSignalView runs
    -> DRF checks authentication and permissions
    -> ORM queries SignalSnapshot
    -> SignalSnapshotSerializer formats response
    -> JSON returned to frontend
```

## Django Project vs Django App

A **Django project** is the full backend. Here, the project is under:

```text
backend/
```

The **project config package** is:

```text
backend/config/
```

It contains:

```text
settings/
urls.py
asgi.py
wsgi.py
celery.py
```

A **Django app** is a smaller module responsible for one domain area. This project has apps under:

```text
backend/apps/
```

Examples:

```text
apps/accounts
apps/tickers
apps/social
apps/signals
apps/market
apps/portfolio
apps/pipeline
```

## Why Split Into Apps

Splitting into apps keeps responsibilities clear:

- `accounts`: users, auth, roles, API keys.
- `tickers`: stock symbols and watchlists.
- `social`: posts and news data.
- `signals`: signal engine outputs and alerts.
- `market`: prices, indicators, realtime market data.
- `portfolio`: simulated trading.
- `pipeline`: orchestration between apps.

This matters because Django apps are reusable boundaries. Each app usually owns its own models, serializers, views, URLs, tests, and migrations.

## The Main Backend Technologies

### Django

Core web framework. Gives models, settings, middleware, admin, URL routing, management commands.

### Django REST Framework (DRF)

Adds API abstractions:

- `APIView`
- generic views like `ListAPIView`, `ListCreateAPIView`
- serializers
- permissions
- authentication classes
- throttling

### Channels

Adds WebSockets and ASGI protocol routing.

### Celery

Runs background work outside the request-response cycle.

### Redis

Used for Celery broker/result backend, Channels layer, cache, and event bus.

### PostgreSQL

Main relational database in local/prod style settings.

## What You Should Say To Jury

"The backend is a Django monolith organized into domain apps. Django handles core web structure and ORM. DRF exposes authenticated REST APIs. Celery runs heavy and scheduled background work. Channels handles realtime WebSocket updates. Redis supports asynchronous communication and PostgreSQL stores persistent data."

## Mini QCM

1. What is a Django app?
- A) The frontend page
- B) A domain module inside a Django project
- C) A database table only
- D) A CSS component
- Correct: **B**

2. What does DRF add?
- A) API views, serializers, permissions
- B) Only database migrations
- C) Only websocket support
- D) Only frontend components
- Correct: **A**

3. What is Celery used for?
- A) Styling the frontend
- B) Running background tasks
- C) Defining database columns
- D) Writing HTML templates
- Correct: **B**
