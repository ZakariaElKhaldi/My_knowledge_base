# 06 - Auth, Permissions, and Security

## Authentication vs Authorization

Authentication answers: "Who are you?"

Authorization answers: "Are you allowed to do this?"

In this project:

- Authentication: JWT, OAuth, API keys.
- Authorization: roles, permissions, API key scopes.

## Custom User Model

From `apps/accounts/models.py`:

```python
class CustomUser(AbstractUser):
    email = models.EmailField(unique=True)
    role = models.CharField(
        max_length=20,
        choices=[("user", "User"), ("analyst", "Analyst"), ("admin", "Admin")],
        default="user",
    )
    permissions = models.JSONField(default=list, blank=True)

    USERNAME_FIELD = "email"
    REQUIRED_FIELDS = ["username"]
```

### Syntax explanation

`AbstractUser` gives all normal Django user behavior, then we customize it.

`USERNAME_FIELD = "email"` means login identity is email, not username.

`role` enables simple RBAC.

`permissions` is a JSON list for future/flexible scopes.

## JWT Authentication

JWT means JSON Web Token.

Flow:

```text
User logs in -> backend returns access token + refresh token
Frontend sends access token in Authorization header
Backend validates token on each request
```

Header:

```http
Authorization: Bearer <access_token>
```

Settings:

```python
SIMPLE_JWT = {
    "ACCESS_TOKEN_LIFETIME": timedelta(minutes=5),
    "REFRESH_TOKEN_LIFETIME": timedelta(days=7),
    "ROTATE_REFRESH_TOKENS": True,
    "BLACKLIST_AFTER_ROTATION": True,
}
```

Short access tokens reduce risk if stolen. Refresh rotation limits replay.

## OAuth

OAuth is used for Google/GitHub login through `allauth` and `dj-rest-auth`.

The backend provides redirect endpoints and social login views.

## API Key Authentication

From `apps/accounts/authentication.py`:

```python
class APIKeyAuthentication(authentication.BaseAuthentication):
    keyword = "ApiKey"

    def authenticate(self, request):
        key = self._extract_key(request)
        if not key:
            return None
```

### Syntax explanation

DRF calls `authenticate()` for each request.

If no API key is found, it returns `None`, so DRF can try the next auth method, JWT.

API key can be passed as:

```http
Authorization: ApiKey <key>
```

or:

```http
X-API-Key: <key>
```

## Permissions

### `IsAdmin`

```python
class IsAdmin(BasePermission):
    def has_permission(self, request, view):
        return request.user.is_authenticated and request.user.role == "admin"
```

Allows only authenticated admin users.

### `IsAnalystOrAdmin`

Allows analyst or admin.

### `ScopedAPIKeyPermission`

Checks whether an API key has the required scope.

Example view:

```python
class TickerSignalView(APIView):
    permission_classes = [IsAuthenticated, ScopedAPIKeyPermission, ScopedUserPermission]
    required_scopes = ["signals.read"]
```

Meaning: user must be authenticated, and API key clients need `signals.read`.

## Security Design To Defend

1. Default API access is authenticated.
2. Admin/analyst endpoints use role checks.
3. API keys are restricted by scopes.
4. API key management itself requires JWT, not an API key.
5. Auth endpoints are rate-limited.

## What To Say To Jury

"Authentication identifies the caller through JWT, OAuth, or API keys. Authorization is layered on top through user roles and API key scopes. By default, DRF requires authentication globally, so endpoints are private unless explicitly opened."
