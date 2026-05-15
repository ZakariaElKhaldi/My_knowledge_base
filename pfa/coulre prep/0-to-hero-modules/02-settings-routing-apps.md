# 02 - Settings, Routing, and Apps

## Why Settings Matter

Django settings are the backend's control center. They define installed apps, database connection, middleware, authentication defaults, static files, Celery, Channels, CORS, cache, and external credentials.

In this project, the main settings file is:

```text
backend/config/settings/base.py
```

There are also environment-specific settings:

```text
backend/config/settings/local.py
backend/config/settings/test.py
```

## `INSTALLED_APPS`

Example from this project:

```python
INSTALLED_APPS = [
    "daphne",
    "django.contrib.admin",
    "django.contrib.auth",
    "rest_framework",
    "channels",
    "django_celery_beat",
    "apps.tickers",
    "apps.social",
    "apps.signals",
    "apps.market",
    "apps.pipeline",
    "apps.accounts",
]
```

### Syntax explanation

`INSTALLED_APPS` is a Python list of strings.

Each string points to a Django app. Django loads these apps at startup. If an app is not listed here, Django usually will not discover its models, migrations, admin registrations, management commands, or templates.

### In plain English

This tells Django: "These are the modules that make up my backend. Load them and make their models/routes/admin/migrations available."

## `MIDDLEWARE`

Middleware runs before and after views. It can modify requests, enforce security, add sessions, handle CORS, and attach users.

Example:

```python
MIDDLEWARE = [
    "corsheaders.middleware.CorsMiddleware",
    "django.middleware.security.SecurityMiddleware",
    "django.contrib.sessions.middleware.SessionMiddleware",
    "django.middleware.common.CommonMiddleware",
    "django.middleware.csrf.CsrfViewMiddleware",
    "django.contrib.auth.middleware.AuthenticationMiddleware",
]
```

### Mental model

```text
request -> middleware 1 -> middleware 2 -> view -> middleware 2 -> middleware 1 -> response
```

## `ROOT_URLCONF`

```python
ROOT_URLCONF = "config.urls"
```

This tells Django where the main URL file is.

In this project:

```python
urlpatterns = [
    path("admin/", admin.site.urls),
    path("api/auth/", include("apps.accounts.urls")),
    path("api/", include("apps.tickers.urls")),
    path("api/", include("apps.social.urls")),
    path("api/", include("apps.market.urls")),
    path("api/", include("apps.signals.urls")),
]
```

### Syntax explanation

`path("api/auth/", include("apps.accounts.urls"))` means:

- If URL starts with `/api/auth/`, continue matching inside `apps.accounts.urls`.
- `include()` lets each app manage its own routes.

Example:

```text
/api/auth/login/
```

is resolved as:

```text
config.urls -> api/auth/ -> apps.accounts.urls -> login/
```

## WSGI vs ASGI

### WSGI

Traditional synchronous Python web entrypoint. Good for normal HTTP.

### ASGI

Newer asynchronous interface. Supports HTTP plus long-lived connections like WebSockets.

This project uses ASGI because it has WebSockets:

```python
ASGI_APPLICATION = "config.asgi.application"
```

In `config/asgi.py`:

```python
application = ProtocolTypeRouter(
    {
        "http": django_asgi_app,
        "websocket": websocket_application,
    }
)
```

### Syntax explanation

`ProtocolTypeRouter` checks the protocol type. If it is HTTP, send to Django. If it is WebSocket, send to Channels routing.

## Database Settings

```python
DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.postgresql",
        "NAME": config("POSTGRES_DB", default="crowdsignal"),
        "USER": config("POSTGRES_USER", default="crowdsignal"),
        "PASSWORD": config("POSTGRES_PASSWORD", default="crowdsignal"),
        "HOST": config("DB_HOST", default="db"),
        "PORT": config("DB_PORT", default="5432"),
    }
}
```

### Syntax explanation

`DATABASES` is a dictionary. `default` is the main database connection. `config(...)` reads environment variables using `python-decouple`.

## DRF Settings

```python
REST_FRAMEWORK = {
    "DEFAULT_AUTHENTICATION_CLASSES": [
        "apps.accounts.authentication.APIKeyAuthentication",
        "rest_framework_simplejwt.authentication.JWTAuthentication",
    ],
    "DEFAULT_PERMISSION_CLASSES": [
        "rest_framework.permissions.IsAuthenticated",
    ],
}
```

### Meaning

Every DRF endpoint requires authentication by default. Authentication is attempted using API key first, then JWT.

## What To Say To Jury

"Django settings define the backend runtime: which apps exist, how requests are processed through middleware, where URLs are resolved, how the database is configured, and what authentication DRF applies globally. The project uses ASGI because it supports both HTTP APIs and WebSockets."
