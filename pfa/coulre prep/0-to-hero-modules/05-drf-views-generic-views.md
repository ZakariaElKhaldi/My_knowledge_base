# 05 - DRF Views and Generic Views

## What A View Is

A view is the code that handles a request and returns a response.

Example:

```text
GET /api/tickers/
```

Django resolves the URL to a view. The view queries the database, serializes data, and returns JSON.

## Function-Based vs Class-Based Views

Django supports both. This project mostly uses class-based views from DRF.

DRF class-based views are useful because they package common API patterns.

## `APIView`

`APIView` is the flexible base class.

Example style:

```python
class UserPreferenceView(APIView):
    permission_classes = [IsAuthenticated]

    def get(self, request):
        pref, _ = UserPreference.objects.get_or_create(user=request.user)
        return Response(UserPreferenceSerializer(pref).data)

    def patch(self, request):
        pref, _ = UserPreference.objects.get_or_create(user=request.user)
        serializer = UserPreferenceSerializer(pref, data=request.data, partial=True)
        if not serializer.is_valid():
            return Response(serializer.errors, status=400)
        serializer.save()
        return Response(serializer.data)
```

### Syntax explanation

`class UserPreferenceView(APIView):`

This creates a DRF view class.

`permission_classes = [IsAuthenticated]`

Only logged-in users can access it.

`def get(self, request):`

Handles HTTP GET.

`def patch(self, request):`

Handles HTTP PATCH.

`Response(...)`

DRF response object. It renders as JSON by default.

## Generic Views

Generic views implement common CRUD patterns so you write less code.

### `ListAPIView`

Read-only list endpoint.

```python
class TickerPostListView(generics.ListAPIView):
    serializer_class = SocialPostSerializer

    def get_queryset(self):
        symbol = self.kwargs["symbol"]
        return SocialPost.objects.filter(ticker__symbol=symbol)
```

Handles `GET` list automatically.

### `ListCreateAPIView`

List on GET, create on POST.

```python
class TickerListCreateView(generics.ListCreateAPIView):
    queryset = Ticker.objects.all().order_by("symbol")
    serializer_class = TickerSerializer
```

DRF automatically does:

- GET -> list tickers
- POST -> validate serializer and create ticker

### `RetrieveDestroyAPIView`

GET one object, DELETE one object.

```python
class TickerDetailView(generics.RetrieveDestroyAPIView):
    queryset = Ticker.objects.all()
    serializer_class = TickerSerializer
    lookup_field = "symbol"
```

`lookup_field = "symbol"` means URL value is matched against `Ticker.symbol`, not `id`.

### `RetrieveUpdateDestroyAPIView`

GET, PATCH/PUT, DELETE one object.

Used for admin user detail.

## `get_queryset()`

Use `get_queryset()` when results depend on request/user/URL.

Example:

```python
def get_queryset(self):
    return StrategyRule.objects.filter(user=self.request.user)
```

This is important for user isolation. A user should only see their own strategies.

## `perform_create()`

Used when you need to attach extra data during create.

```python
def perform_create(self, serializer):
    serializer.save(user=self.request.user)
```

The client does not send `user`. Backend attaches it securely from the authenticated request.

## Permissions On Views

```python
permission_classes = [IsAuthenticated, IsAnalystOrAdmin]
```

All listed permission classes must allow the request.

## Required Scopes

Some views define:

```python
required_scopes = ["signals.read"]
```

Then custom permissions check if an API key has that scope.

## When To Use `APIView` vs Generic Views

Use generic views when the endpoint is standard CRUD.

Use `APIView` when logic is custom:

- buy/sell portfolio
- signal explain endpoint
- OAuth redirect
- export response
- market clock

## What To Say To Jury

"DRF generic views reduce boilerplate for standard CRUD endpoints. When the endpoint needs custom business rules, such as portfolio buy/sell or signal explanation, we use `APIView` to control the flow explicitly."
