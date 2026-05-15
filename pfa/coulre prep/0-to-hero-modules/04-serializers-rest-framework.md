# 04 - Serializers and REST Framework

## What Serialization Means

Serialization means converting complex Python/Django objects into simple data formats such as JSON.

Django model object:

```python
Ticker(symbol="AAPL", name="Apple Inc.")
```

JSON response:

```json
{
  "symbol": "AAPL",
  "name": "Apple Inc."
}
```

Deserialization is the reverse: taking incoming JSON and validating/converting it into Python data or model instances.

## Why DRF Serializers Exist

Serializers solve three problems:

1. Convert models to JSON.
2. Validate incoming request data.
3. Create/update model instances safely.

## `ModelSerializer`

Example from `apps/tickers/serializers.py`:

```python
class TickerSerializer(serializers.ModelSerializer):
    class Meta:
        model = Ticker
        fields = ["id", "symbol", "name", "created_at"]
        read_only_fields = ["created_at"]
```

### Syntax explanation

`class TickerSerializer(serializers.ModelSerializer):`

This creates a serializer based on a Django model.

`class Meta:`

DRF looks for this inner class to understand which model and fields to use.

`model = Ticker`

The serializer is connected to the `Ticker` model.

`fields = [...]`

Only these fields appear in API input/output.

`read_only_fields = [...]`

Clients cannot write those fields. Django controls them.

## Serializer With Computed Fields

Example from `SocialPostSerializer`:

```python
class SocialPostSerializer(serializers.ModelSerializer):
    content = serializers.SerializerMethodField()
    display_content = serializers.SerializerMethodField()
    ticker_symbol = serializers.CharField(source="ticker.symbol", read_only=True)

    def get_content(self, obj):
        return obj.cleaned_text or obj.content
```

### Syntax explanation

`SerializerMethodField()` means the value comes from a method on the serializer.

DRF will call:

```python
get_content(self, obj)
```

`obj` is the model instance being serialized.

`source="ticker.symbol"` means follow the relation from post to ticker and output the ticker's symbol.

## Plain Serializer

Not every serializer maps directly to a model.

Example:

```python
class APIKeyCreateSerializer(serializers.Serializer):
    name = serializers.CharField(max_length=100)
    scopes = serializers.ListField(child=serializers.CharField(max_length=64), required=False, default=list)
    expires_at = serializers.DateTimeField(required=False, allow_null=True)
```

This validates request input for creating API keys. It does not automatically save a model.

## Validation

Serializers can validate a single field or the whole object.

Example idea:

```python
def validate_email(self, email):
    if CustomUser.objects.filter(email__iexact=email).exists():
        raise serializers.ValidationError("A user with that email already exists.")
    return email
```

### Meaning

If invalid, serializer returns errors and the view returns HTTP 400.

## How A Serializer Is Used In A View

Typical create flow:

```python
serializer = SomeSerializer(data=request.data)
if not serializer.is_valid():
    return Response(serializer.errors, status=400)
obj = serializer.save()
return Response(SomeSerializer(obj).data, status=201)
```

### Syntax explanation

`data=request.data` means input mode.

`.is_valid()` runs validation.

`.validated_data` contains clean Python data.

`.save()` creates or updates model if serializer supports it.

`.data` returns JSON-ready representation.

## Project Examples

### `PriceSnapshotSerializer`

Small output serializer for market prices:

```python
fields = ["price", "open_price", "high_price", "low_price", "volume", "timestamp"]
```

### `PortfolioSerializer`

Nested serializer:

```python
positions = PositionSerializer(many=True, read_only=True)
```

This means portfolio output includes a list of positions.

### `SignalSnapshotSerializer`

Includes signal result and explainability metrics:

```python
"signal",
"sentiment",
"momentum",
"consistency",
"prediction_method",
"feature_importances",
```

## What To Say To Jury

"Serializers are the boundary between Django models and API JSON. They control which fields are exposed, validate incoming data, and let us add computed fields like `ticker_symbol` without changing the database model."

## Mini QCM

1. What does `ModelSerializer` use to generate fields?
- A) CSS classes
- B) Django model metadata
- C) Redis channels
- D) Celery tasks
- Correct: **B**

2. What does `read_only_fields` mean?
- A) Field cannot be returned
- B) Client cannot write this field
- C) Field is deleted
- D) Field is hidden from admin
- Correct: **B**
