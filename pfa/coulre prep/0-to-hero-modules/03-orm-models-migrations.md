# 03 - ORM, Models, and Migrations

## What ORM Means

ORM means **Object Relational Mapper**.

It lets you write Python classes instead of raw SQL for most database work.

Instead of writing:

```sql
SELECT * FROM tickers WHERE symbol = 'AAPL';
```

Django lets you write:

```python
Ticker.objects.get(symbol="AAPL")
```

Django converts that Python code into SQL.

## What Is A Model?

A Django model is a Python class that maps to a database table.

Example from `apps/tickers/models.py`:

```python
class Ticker(models.Model):
    symbol = models.CharField(max_length=10, unique=True)
    name = models.CharField(max_length=200, blank=True)
    sector = models.CharField(max_length=50, blank=True, db_index=True)
    created_at = models.DateTimeField(auto_now_add=True)

    def __str__(self):
        return self.symbol
```

### Syntax explanation

`class Ticker(models.Model):`

This creates a model class. Because it inherits from `models.Model`, Django knows it should become a database table.

`symbol = models.CharField(max_length=10, unique=True)`

This creates a text column. `max_length=10` limits length. `unique=True` adds a database uniqueness constraint.

`created_at = models.DateTimeField(auto_now_add=True)`

This stores the creation timestamp automatically when the row is first inserted.

`def __str__(self):`

This controls how the object appears in admin, shell, and logs.

## Common Field Types In This Project

### `CharField`

Short text.

```python
role = models.CharField(max_length=20, choices=[...], default="user")
```

### `TextField`

Long text.

```python
content = models.TextField()
```

### `FloatField`

Floating point number.

```python
sentiment_score = models.FloatField(null=True, blank=True)
```

### `DecimalField`

Precise decimal number. Better for money/prices.

```python
cash = models.DecimalField(max_digits=14, decimal_places=2)
```

### `DateTimeField`

Date + time.

```python
posted_at = models.DateTimeField()
```

### `JSONField`

Stores structured JSON.

```python
permissions = models.JSONField(default=list, blank=True)
```

## Relationships

### `ForeignKey`

Many-to-one relationship.

Example:

```python
ticker = models.ForeignKey("tickers.Ticker", on_delete=models.CASCADE, related_name="posts")
```

Meaning: many `SocialPost` rows can belong to one `Ticker`.

`on_delete=models.CASCADE` means if the ticker is deleted, related posts are deleted too.

`related_name="posts"` means you can access posts from a ticker:

```python
ticker.posts.all()
```

### `OneToOneField`

One-to-one relationship.

```python
user = models.OneToOneField(settings.AUTH_USER_MODEL, on_delete=models.CASCADE, related_name="portfolio")
```

Meaning one user has one portfolio.

### `ManyToManyField`

Many-to-many relationship.

```python
tickers = models.ManyToManyField("tickers.Ticker", blank=True)
```

Meaning one strategy can apply to many tickers, and one ticker can belong to many strategies.

## Model Meta

Example:

```python
class Meta:
    unique_together = ("user", "ticker")
```

This adds a database constraint. In `Watchlist`, it prevents the same user from adding the same ticker twice.

Another example:

```python
class Meta:
    ordering = ["-created_at"]
```

This makes query results sort newest-first by default.

## QuerySet Basics

### Get one row

```python
Ticker.objects.get(symbol="AAPL")
```

If no row exists, raises `Ticker.DoesNotExist`. If multiple rows exist, raises `MultipleObjectsReturned`.

### Filter rows

```python
SignalSnapshot.objects.filter(ticker__symbol="AAPL")
```

` ticker__symbol` means follow the foreign key to `Ticker` and filter on its `symbol` field.

### Order rows

```python
.order_by("-created_at")
```

Minus means descending.

### Get first row

```python
.first()
```

Returns first object or `None`.

### Create row

```python
PriceSnapshot.objects.create(ticker=ticker, price=123.45, timestamp=timezone.now())
```

### Get or create

```python
item, created = Watchlist.objects.get_or_create(user=request.user, ticker=ticker)
```

Returns object and boolean. `created=True` means Django inserted a new row.

## Migrations

A migration is Django's way of turning model changes into database schema changes.

Commands:

```bash
python manage.py makemigrations
python manage.py migrate
```

### Meaning

- `makemigrations`: inspect model changes and create migration files.
- `migrate`: apply migration files to the database.

## Important Project Models

### `CustomUser`

Owns email login, role, permissions.

### `Ticker`

A stock symbol.

### `SocialPost`

A social/news item with sentiment fields.

### `SignalSnapshot`

The generated BUY/SELL/HOLD output.

### `AlertFlag`

A warning generated from signal behavior.

### `PriceSnapshot`

Market price OHLCV data.

### `Portfolio`, `Position`, `Trade`

Paper trading system.

## What To Say To Jury

"The ORM maps Python model classes to database tables. We use relationships to model the business domain: posts belong to tickers, signals belong to tickers, portfolios belong to users, and trades belong to portfolios. Constraints such as `unique_together` protect data quality, and migrations version database schema changes."
