# Classes

Readable class index. Migration classes are moved to `migration-classes.md` because dozens of identical `Migration` headings made this page render poorly in Obsidian.

Search by class name, app name, base class, or file path.

# App: `accounts`

## `CrowdSignalAccountAdapter - apps/accounts/adapters.py`

- Class: `CrowdSignalAccountAdapter`
- Defined: [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:7)
- Use case: Project class. Check definition, bases, and references.
- Bases: `DefaultAccountAdapter`
- Docstring: API-only backend — suppress all flash messages (no browser UI to receive them). Also works around a Python 3.14 + Django 4.2 Context.__copy__ crash when allauth tries to render message templates during the post-login flow.

### Direct Static References

- [config/settings/base.py](/home/super_user_zakaria/Dev/pfa/backend/config/settings/base.py:221): `ACCOUNT_ADAPTER = "apps.accounts.adapters.CrowdSignalAccountAdapter"`

## `CrowdSignalSocialAdapter - apps/accounts/adapters.py`

- Class: `CrowdSignalSocialAdapter`
- Defined: [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:19)
- Use case: Project class. Check definition, bases, and references.
- Bases: `DefaultSocialAccountAdapter`

### Direct Static References

- [config/settings/base.py](/home/super_user_zakaria/Dev/pfa/backend/config/settings/base.py:220): `SOCIALACCOUNT_ADAPTER = "apps.accounts.adapters.CrowdSignalSocialAdapter"`

## `APIKeyAuthentication - apps/accounts/authentication.py`

- Class: `APIKeyAuthentication`
- Defined: [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:8)
- Use case: DRF authentication class.
- Bases: `authentication.BaseAuthentication`
- Docstring: Supports either: - Authorization: ApiKey &lt;key&gt; - X-API-Key: &lt;key&gt;

### Direct Static References

- [apps/accounts/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/models.py:26): `- Add APIKeyAuthentication backend in accounts/backends.py`
- [config/settings/base.py](/home/super_user_zakaria/Dev/pfa/backend/config/settings/base.py:145): `"apps.accounts.authentication.APIKeyAuthentication",`

## `CustomUser - apps/accounts/models.py`

- Class: `CustomUser`
- Defined: [apps/accounts/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/models.py:5)
- Use case: Django model: database-backed domain entity.
- Bases: `AbstractUser`

### Direct Static References

- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:21): `name='CustomUser',`
- [apps/accounts/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/models.py:33): `user = models.ForeignKey(CustomUser, on_delete=models.CASCADE, related_name="api_keys")`
- [apps/accounts/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/models.py:51): `CustomUser, on_delete=models.CASCADE, related_name="preferences"`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:7): `from .models import APIKey, CustomUser, UserPreference`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:23): `model = CustomUser`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:52): `since CustomUser requires a username but we don't expose it at signup.`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:69): `if CustomUser.objects.filter(email__iexact=email).exists():`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:80): `while CustomUser.objects.filter(username=user.username).exclude(pk=user.pk).exists():`
- More references omitted after first 8. Use Obsidian search for `CustomUser`.

## `APIKey - apps/accounts/models.py`

- Class: `APIKey`
- Defined: [apps/accounts/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/models.py:22)
- Use case: Django model: database-backed domain entity.
- Bases: `models.Model`
- Docstring: POST-MVP: API key authentication for programmatic access. TODO: - Add APIKeyAuthentication backend in accounts/backends.py - Add key generation endpoint: POST /api/auth/api-keys/ - Add key revocation endpoint: DELETE /api/auth/api-keys/{id}/ - Add scope enforcement middleware checking key.scopes against view requirements - Scopes: signals.read, alerts.read, export.read, market.read, portfolio.read, portfolio.write

### Direct Static References

- [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:5): `from .models import APIKey`
- [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:23): `APIKey.objects`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:49): `name='APIKey',`
- [apps/accounts/permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/permissions.py:4): `from .models import APIKey`
- [apps/accounts/permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/permissions.py:58): `if isinstance(request.auth, APIKey):`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:7): `from .models import APIKey, CustomUser, UserPreference`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:88): `model = APIKey`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:3): `from apps.accounts.models import APIKey`
- More references omitted after first 8. Use Obsidian search for `APIKey`.

## `UserPreference - apps/accounts/models.py`

- Class: `UserPreference`
- Defined: [apps/accounts/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/models.py:46)
- Use case: Django model: database-backed domain entity.
- Bases: `models.Model`

### Direct Static References

- [apps/accounts/migrations/0003_userpreference.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0003_userpreference.py:16): `name="UserPreference",`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:7): `from .models import APIKey, CustomUser, UserPreference`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:39): `model = UserPreference`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:3): `from apps.accounts.models import CustomUser, UserPreference`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:12): `pref = UserPreference.objects.create(user=user)`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:23): `UserPreference.objects.create(user=user)`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:25): `UserPreference.objects.create(user=user)`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:47): `assert UserPreference.objects.filter(user=user).exists()`
- More references omitted after first 8. Use Obsidian search for `UserPreference`.

## `IsAdmin - apps/accounts/permissions.py`

- Class: `IsAdmin`
- Defined: [apps/accounts/permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/permissions.py:7)
- Use case: DRF permission class.
- Bases: `BasePermission`
- Docstring: Allows access only to users with role='admin'.

### Direct Static References

- [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:19): `from .permissions import IsAdmin`
- [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:96): `permission_classes = [IsAuthenticated, IsAdmin]`
- [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:103): `permission_classes = [IsAuthenticated, IsAdmin]`
- [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:108): `permission_classes = [IsAuthenticated, IsAdmin]`
- [apps/intelligence/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/views.py:6): `from apps.accounts.permissions import IsAdmin, IsAnalystOrAdmin`
- [apps/intelligence/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/views.py:33): `permission_classes = [IsAuthenticated, IsAdmin]`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:8): `IsAdmin,`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:150): `permission_classes = [IsAuthenticated, IsAdmin]`

## `IsAnalyst - apps/accounts/permissions.py`

- Class: `IsAnalyst`
- Defined: [apps/accounts/permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/permissions.py:14)
- Use case: DRF permission class.
- Bases: `BasePermission`
- Docstring: Allows access only to users with role='analyst'.

### Direct Static References

- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:1): `"""Analyst role + IsAnalyst / IsAnalystOrAdmin permission classes."""`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:26): `from apps.accounts.permissions import IsAnalyst`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:28): `self.perm = IsAnalyst()`

## `IsAnalystOrAdmin - apps/accounts/permissions.py`

- Class: `IsAnalystOrAdmin`
- Defined: [apps/accounts/permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/permissions.py:21)
- Use case: DRF permission class.
- Bases: `BasePermission`
- Docstring: Allows access to users with role='analyst' or role='admin'.

### Direct Static References

- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:1): `"""Analyst role + IsAnalyst / IsAnalystOrAdmin permission classes."""`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:63): `from apps.accounts.permissions import IsAnalystOrAdmin`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:65): `self.perm = IsAnalystOrAdmin()`
- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:15): `from apps.accounts.permissions import IsAnalystOrAdmin`
- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:43): `permission_classes = [IsAuthenticated, IsAnalystOrAdmin]`
- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:61): `permission_classes = [IsAuthenticated, IsAnalystOrAdmin]`
- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:76): `permission_classes = [IsAuthenticated, IsAnalystOrAdmin]`
- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:93): `permission_classes = [IsAuthenticated, IsAnalystOrAdmin]`
- More references omitted after first 8. Use Obsidian search for `IsAnalystOrAdmin`.

## `HasPermission - apps/accounts/permissions.py`

- Class: `HasPermission`
- Defined: [apps/accounts/permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/permissions.py:31)
- Use case: DRF permission class.
- Bases: `BasePermission`
- Docstring: RBAC scaffold — checks user.permissions JSONField. POST-MVP: Enforce this on views alongside API key scope checks. Usage: HasPermission("signals.read")

### Direct Static References

- [apps/accounts/permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/permissions.py:35): `Usage: HasPermission("signals.read")`

## `ScopedAPIKeyPermission - apps/accounts/permissions.py`

- Class: `ScopedAPIKeyPermission`
- Defined: [apps/accounts/permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/permissions.py:47)
- Use case: DRF permission class.
- Bases: `BasePermission`
- Docstring: Enforce view.required_scopes when request uses API key auth. JWT-authenticated users continue through regular RBAC rules.

### Direct Static References

- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:17): `from apps.accounts.permissions import ScopedAPIKeyPermission, ScopedUserPermission`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:43): `permission_classes = [IsAuthenticated, ScopedAPIKeyPermission, ScopedUserPermission]`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:157): `permission_classes = [IsAuthenticated, ScopedAPIKeyPermission, ScopedUserPermission]`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:225): `permission_classes = [IsAuthenticated, ScopedAPIKeyPermission, ScopedUserPermission]`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:344): `permission_classes = [IsAuthenticated, ScopedAPIKeyPermission, ScopedUserPermission]`
- [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:8): `from apps.accounts.permissions import ScopedAPIKeyPermission, ScopedUserPermission`
- [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:109): `permission_classes = [IsAuthenticated, ScopedAPIKeyPermission, ScopedUserPermission]`
- [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:131): `permission_classes = [IsAuthenticated, ScopedAPIKeyPermission, ScopedUserPermission]`
- More references omitted after first 8. Use Obsidian search for `ScopedAPIKeyPermission`.

## `ScopedUserPermission - apps/accounts/permissions.py`

- Class: `ScopedUserPermission`
- Defined: [apps/accounts/permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/permissions.py:64)
- Use case: DRF permission class.
- Bases: `BasePermission`
- Docstring: Optional JWT-user scope enforcement. Controlled by settings.ENFORCE_USER_SCOPE_PERMISSIONS.

### Direct Static References

- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:17): `from apps.accounts.permissions import ScopedAPIKeyPermission, ScopedUserPermission`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:43): `permission_classes = [IsAuthenticated, ScopedAPIKeyPermission, ScopedUserPermission]`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:157): `permission_classes = [IsAuthenticated, ScopedAPIKeyPermission, ScopedUserPermission]`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:225): `permission_classes = [IsAuthenticated, ScopedAPIKeyPermission, ScopedUserPermission]`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:344): `permission_classes = [IsAuthenticated, ScopedAPIKeyPermission, ScopedUserPermission]`
- [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:8): `from apps.accounts.permissions import ScopedAPIKeyPermission, ScopedUserPermission`
- [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:109): `permission_classes = [IsAuthenticated, ScopedAPIKeyPermission, ScopedUserPermission]`
- [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:131): `permission_classes = [IsAuthenticated, ScopedAPIKeyPermission, ScopedUserPermission]`
- More references omitted after first 8. Use Obsidian search for `ScopedUserPermission`.

## `PasswordResetSerializer - apps/accounts/serializers.py`

- Class: `PasswordResetSerializer`
- Defined: [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:16)
- Use case: DRF serializer: validates input and formats output JSON.
- Bases: `BasePasswordResetSerializer`

### Direct Static References

- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:2): `from dj_rest_auth.serializers import PasswordResetSerializer as BasePasswordResetSerializer`
- [config/settings/base.py](/home/super_user_zakaria/Dev/pfa/backend/config/settings/base.py:176): `"PASSWORD_RESET_SERIALIZER": "apps.accounts.serializers.PasswordResetSerializer",`

## `UserSerializer - apps/accounts/serializers.py`

- Class: `UserSerializer`
- Defined: [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:21)
- Use case: DRF serializer: validates input and formats output JSON.
- Bases: `serializers.ModelSerializer`

### Direct Static References

- [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:24): `UserSerializer,`
- [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:95): `serializer_class = UserSerializer`
- [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:102): `serializer_class = UserSerializer`
- [config/settings/base.py](/home/super_user_zakaria/Dev/pfa/backend/config/settings/base.py:175): `"USER_DETAILS_SERIALIZER": "apps.accounts.serializers.UserSerializer",`

## `UserSerializer.Meta - apps/accounts/serializers.py`

- Class: `UserSerializer.Meta`
- Defined: [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:22)
- Use case: Inner metadata class used by Django/DRF for model/serializer options.

### Direct Static References

- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:38): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:87): `class Meta:`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:30): `class Meta:`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:24): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:15): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:29): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:52): `class Meta:`
- [apps/intelligence/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/serializers.py:9): `class Meta:`
- More references omitted after first 8. Use Obsidian search for `Meta`.

## `UserPreferenceSerializer - apps/accounts/serializers.py`

- Class: `UserPreferenceSerializer`
- Defined: [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:37)
- Use case: DRF serializer: validates input and formats output JSON.
- Bases: `serializers.ModelSerializer`

### Direct Static References

- [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:23): `UserPreferenceSerializer,`
- [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:132): `return Response(UserPreferenceSerializer(pref).data)`
- [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:136): `serializer = UserPreferenceSerializer(pref, data=request.data, partial=True)`

## `UserPreferenceSerializer.Meta - apps/accounts/serializers.py`

- Class: `UserPreferenceSerializer.Meta`
- Defined: [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:38)
- Use case: Inner metadata class used by Django/DRF for model/serializer options.

### Direct Static References

- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:22): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:87): `class Meta:`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:30): `class Meta:`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:24): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:15): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:29): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:52): `class Meta:`
- [apps/intelligence/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/serializers.py:9): `class Meta:`
- More references omitted after first 8. Use Obsidian search for `Meta`.

## `CrowdSignalRegisterSerializer - apps/accounts/serializers.py`

- Class: `CrowdSignalRegisterSerializer`
- Defined: [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:49)
- Use case: DRF serializer: validates input and formats output JSON.
- Bases: `BaseRegisterSerializer`
- Docstring: Override dj-rest-auth registration to auto-generate username from email, since CustomUser requires a username but we don't expose it at signup.

### Direct Static References

- [config/settings/base.py](/home/super_user_zakaria/Dev/pfa/backend/config/settings/base.py:174): `"REGISTER_SERIALIZER": "apps.accounts.serializers.CrowdSignalRegisterSerializer",`

## `APIKeySerializer - apps/accounts/serializers.py`

- Class: `APIKeySerializer`
- Defined: [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:86)
- Use case: DRF serializer: validates input and formats output JSON.
- Bases: `serializers.ModelSerializer`

### Direct Static References

- [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:22): `APIKeySerializer,`
- [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:150): `return Response(APIKeySerializer(keys, many=True).data)`
- [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:167): `data = APIKeySerializer(api_key).data`

## `APIKeySerializer.Meta - apps/accounts/serializers.py`

- Class: `APIKeySerializer.Meta`
- Defined: [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:87)
- Use case: Inner metadata class used by Django/DRF for model/serializer options.

### Direct Static References

- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:22): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:38): `class Meta:`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:30): `class Meta:`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:24): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:15): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:29): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:52): `class Meta:`
- [apps/intelligence/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/serializers.py:9): `class Meta:`
- More references omitted after first 8. Use Obsidian search for `Meta`.

## `APIKeyCreateSerializer - apps/accounts/serializers.py`

- Class: `APIKeyCreateSerializer`
- Defined: [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:93)
- Use case: DRF serializer: validates input and formats output JSON.
- Bases: `serializers.Serializer`

### Direct Static References

- [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:21): `APIKeyCreateSerializer,`
- [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:155): `serializer = APIKeyCreateSerializer(data=request.data)`

## `TestAnalystRole - apps/accounts/tests/test_analyst_role.py`

- Class: `TestAnalystRole`
- Defined: [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:10)
- Use case: Project class. Check definition, bases, and references.

### Direct Static References

- No direct static references found. For views/serializers/models this can still be used by Django or DRF dynamically.

## `TestIsAnalystPermission - apps/accounts/tests/test_analyst_role.py`

- Class: `TestIsAnalystPermission`
- Defined: [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:24)
- Use case: Project class. Check definition, bases, and references.

### Direct Static References

- No direct static references found. For views/serializers/models this can still be used by Django or DRF dynamically.

## `TestIsAnalystOrAdminPermission - apps/accounts/tests/test_analyst_role.py`

- Class: `TestIsAnalystOrAdminPermission`
- Defined: [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:61)
- Use case: Project class. Check definition, bases, and references.

### Direct Static References

- No direct static references found. For views/serializers/models this can still be used by Django or DRF dynamically.

## `TestCustomUser - apps/accounts/tests/test_models.py`

- Class: `TestCustomUser`
- Defined: [apps/accounts/tests/test_models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_models.py:6)
- Use case: Django model: database-backed domain entity.

### Direct Static References

- No direct static references found. For views/serializers/models this can still be used by Django or DRF dynamically.

## `TestAPIKey - apps/accounts/tests/test_models.py`

- Class: `TestAPIKey`
- Defined: [apps/accounts/tests/test_models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_models.py:32)
- Use case: Django model: database-backed domain entity.

### Direct Static References

- No direct static references found. For views/serializers/models this can still be used by Django or DRF dynamically.

## `TestPasswordEndpointsRouting - apps/accounts/tests/test_password_endpoints.py`

- Class: `TestPasswordEndpointsRouting`
- Defined: [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:6)
- Use case: Project class. Check definition, bases, and references.
- Docstring: Verify dj_rest_auth password routes are wired.

### Direct Static References

- No direct static references found. For views/serializers/models this can still be used by Django or DRF dynamically.

## `TestPermissions - apps/accounts/tests/test_permissions.py`

- Class: `TestPermissions`
- Defined: [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:9)
- Use case: DRF permission class.

### Direct Static References

- No direct static references found. For views/serializers/models this can still be used by Django or DRF dynamically.

## `TestUserPreferenceModel - apps/accounts/tests/test_user_preferences.py`

- Class: `TestUserPreferenceModel`
- Defined: [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:7)
- Use case: Project class. Check definition, bases, and references.

### Direct Static References

- No direct static references found. For views/serializers/models this can still be used by Django or DRF dynamically.

## `TestUserPreferenceEndpoint - apps/accounts/tests/test_user_preferences.py`

- Class: `TestUserPreferenceEndpoint`
- Defined: [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:29)
- Use case: Project class. Check definition, bases, and references.

### Direct Static References

- No direct static references found. For views/serializers/models this can still be used by Django or DRF dynamically.

## `TestUserProfileEndpoint - apps/accounts/tests/test_user_profile.py`

- Class: `TestUserProfileEndpoint`
- Defined: [apps/accounts/tests/test_user_profile.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_profile.py:5)
- Use case: Project class. Check definition, bases, and references.

### Direct Static References

- No direct static references found. For views/serializers/models this can still be used by Django or DRF dynamically.

## `GitHubLogin - apps/accounts/views.py`

- Class: `GitHubLogin`
- Defined: [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:29)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `SocialLoginView`

### Direct Static References

- [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:18): `GitHubLogin,`
- [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:31): `path("github/", GitHubLogin.as_view(), name="github-login"),`

## `GoogleLogin - apps/accounts/views.py`

- Class: `GoogleLogin`
- Defined: [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:39)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `SocialLoginView`

### Direct Static References

- [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:20): `GoogleLogin,`
- [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:33): `path("google/", GoogleLogin.as_view(), name="google-login"),`

## `GoogleOAuthRedirectView - apps/accounts/views.py`

- Class: `GoogleOAuthRedirectView`
- Defined: [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:48)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `APIView`
- Docstring: GET — redirect browser to Google's OAuth consent page.

### Direct Static References

- [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:21): `GoogleOAuthRedirectView,`
- [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:34): `path("google/redirect/", GoogleOAuthRedirectView.as_view(), name="google-oauth-redirect"),`

## `GitHubOAuthRedirectView - apps/accounts/views.py`

- Class: `GitHubOAuthRedirectView`
- Defined: [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:78)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `APIView`
- Docstring: GET — redirect browser to GitHub's OAuth consent page.

### Direct Static References

- [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:19): `GitHubOAuthRedirectView,`
- [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:32): `path("github/redirect/", GitHubOAuthRedirectView.as_view(), name="github-oauth-redirect"),`

## `AdminUserListView - apps/accounts/views.py`

- Class: `AdminUserListView`
- Defined: [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:94)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `generics.ListAPIView`

### Direct Static References

- [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:17): `AdminUserListView,`
- [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:44): `path("admin/users/", AdminUserListView.as_view(), name="admin-user-list"),`

## `AdminUserDetailView - apps/accounts/views.py`

- Class: `AdminUserDetailView`
- Defined: [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:101)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `generics.RetrieveUpdateDestroyAPIView`

### Direct Static References

- [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:16): `AdminUserDetailView,`
- [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:45): `path("admin/users/&lt;int:pk&gt;/", AdminUserDetailView.as_view(), name="admin-user-detail"),`

## `AdminStatsView - apps/accounts/views.py`

- Class: `AdminStatsView`
- Defined: [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:107)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `APIView`

### Direct Static References

- [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:15): `AdminStatsView,`
- [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:46): `path("admin/stats/", AdminStatsView.as_view(), name="admin-stats"),`

## `UserPreferenceView - apps/accounts/views.py`

- Class: `UserPreferenceView`
- Defined: [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:126)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `APIView`
- Docstring: GET / PATCH /api/auth/preferences/ — auto-creates row on first GET.

### Direct Static References

- [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:22): `UserPreferenceView,`
- [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:40): `path("preferences/", UserPreferenceView.as_view(), name="user-preferences"),`

## `APIKeyListCreateView - apps/accounts/views.py`

- Class: `APIKeyListCreateView`
- Defined: [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:143)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `APIView`

### Direct Static References

- [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:13): `APIKeyListCreateView,`
- [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:41): `path("api-keys/", APIKeyListCreateView.as_view(), name="api-key-list-create"),`

## `APIKeyRevokeView - apps/accounts/views.py`

- Class: `APIKeyRevokeView`
- Defined: [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:172)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `APIView`

### Direct Static References

- [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:14): `APIKeyRevokeView,`
- [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:42): `path("api-keys/&lt;int:pk&gt;/", APIKeyRevokeView.as_view(), name="api-key-revoke"),`

## `JWTAuthMiddleware - apps/accounts/ws_auth.py`

- Class: `JWTAuthMiddleware`
- Defined: [apps/accounts/ws_auth.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/ws_auth.py:18)
- Use case: Project class. Check definition, bases, and references.
- Bases: `BaseMiddleware`
- Docstring: WebSocket JWT auth for Channels. Supports access token via query param: ?token=&lt;jwt&gt;

### Direct Static References

- [apps/accounts/ws_auth.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/ws_auth.py:42): `return JWTAuthMiddleware(inner)`

# App: `analytics`

## `AnalyticsConfig - apps/analytics/apps.py`

- Class: `AnalyticsConfig`
- Defined: [apps/analytics/apps.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/apps.py:4)
- Use case: Django app configuration class.
- Bases: `AppConfig`

### Direct Static References

- No direct static references found. For views/serializers/models this can still be used by Django or DRF dynamically.

## `BacktestRun - apps/analytics/models.py`

- Class: `BacktestRun`
- Defined: [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:7)
- Use case: Django model: database-backed domain entity.
- Bases: `models.Model`

### Direct Static References

- [apps/analytics/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/migrations/0001_initial.py:19): `name="BacktestRun",`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:3): `from .models import BacktestRun`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:11): `choices=[c[0] for c in BacktestRun.STRATEGY_CHOICES], default="signal"`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:25): `model = BacktestRun`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:263): `from apps.analytics.models import BacktestRun`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:292): `return BacktestRun.objects.create(`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:374): `return BacktestRun.objects.create(`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:12): `from apps.analytics.models import BacktestRun`
- More references omitted after first 8. Use Obsidian search for `BacktestRun`.

## `BacktestRun.Meta - apps/analytics/models.py`

- Class: `BacktestRun.Meta`
- Defined: [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:30)
- Use case: Inner metadata class used by Django/DRF for model/serializer options.

### Direct Static References

- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:22): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:38): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:87): `class Meta:`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:24): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:15): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:29): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:52): `class Meta:`
- [apps/intelligence/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/serializers.py:9): `class Meta:`
- More references omitted after first 8. Use Obsidian search for `Meta`.

## `BacktestRequestSerializer - apps/analytics/serializers.py`

- Class: `BacktestRequestSerializer`
- Defined: [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:6)
- Use case: DRF serializer: validates input and formats output JSON.
- Bases: `serializers.Serializer`

### Direct Static References

- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:21): `from .serializers import BacktestRequestSerializer, BacktestRunSerializer`
- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:134): `serializer = BacktestRequestSerializer(data=request.data)`

## `BacktestRunSerializer - apps/analytics/serializers.py`

- Class: `BacktestRunSerializer`
- Defined: [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:21)
- Use case: DRF serializer: validates input and formats output JSON.
- Bases: `serializers.ModelSerializer`

### Direct Static References

- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:21): `from .serializers import BacktestRequestSerializer, BacktestRunSerializer`
- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:123): `serializer_class = BacktestRunSerializer`
- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:148): `return Response(BacktestRunSerializer(run).data, status=201)`
- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:153): `serializer_class = BacktestRunSerializer`

## `BacktestRunSerializer.Meta - apps/analytics/serializers.py`

- Class: `BacktestRunSerializer.Meta`
- Defined: [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:24)
- Use case: Inner metadata class used by Django/DRF for model/serializer options.

### Direct Static References

- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:22): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:38): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:87): `class Meta:`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:30): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:15): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:29): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:52): `class Meta:`
- [apps/intelligence/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/serializers.py:9): `class Meta:`
- More references omitted after first 8. Use Obsidian search for `Meta`.

## `TestRunBacktest - apps/analytics/tests/test_backtest.py`

- Class: `TestRunBacktest`
- Defined: [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:40)
- Use case: Project class. Check definition, bases, and references.

### Direct Static References

- No direct static references found. For views/serializers/models this can still be used by Django or DRF dynamically.

## `TestBacktestEndpoints - apps/analytics/tests/test_backtest.py`

- Class: `TestBacktestEndpoints`
- Defined: [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:88)
- Use case: Project class. Check definition, bases, and references.

### Direct Static References

- No direct static references found. For views/serializers/models this can still be used by Django or DRF dynamically.

## `TestBulkExport - apps/analytics/tests/test_bulk_export.py`

- Class: `TestBulkExport`
- Defined: [apps/analytics/tests/test_bulk_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_bulk_export.py:10)
- Use case: Project class. Check definition, bases, and references.

### Direct Static References

- No direct static references found. For views/serializers/models this can still be used by Django or DRF dynamically.

## `TestCorrelationEndpoint - apps/analytics/tests/test_correlation.py`

- Class: `TestCorrelationEndpoint`
- Defined: [apps/analytics/tests/test_correlation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_correlation.py:21)
- Use case: Project class. Check definition, bases, and references.

### Direct Static References

- No direct static references found. For views/serializers/models this can still be used by Django or DRF dynamically.

## `TestSectorRollup - apps/analytics/tests/test_sector_rollup.py`

- Class: `TestSectorRollup`
- Defined: [apps/analytics/tests/test_sector_rollup.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sector_rollup.py:22)
- Use case: Project class. Check definition, bases, and references.

### Direct Static References

- No direct static references found. For views/serializers/models this can still be used by Django or DRF dynamically.

## `TestSentimentLeaderboard - apps/analytics/tests/test_sentiment_leaderboard.py`

- Class: `TestSentimentLeaderboard`
- Defined: [apps/analytics/tests/test_sentiment_leaderboard.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sentiment_leaderboard.py:22)
- Use case: Project class. Check definition, bases, and references.

### Direct Static References

- No direct static references found. For views/serializers/models this can still be used by Django or DRF dynamically.

## `TestSignalHeatmap - apps/analytics/tests/test_signal_heatmap.py`

- Class: `TestSignalHeatmap`
- Defined: [apps/analytics/tests/test_signal_heatmap.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_signal_heatmap.py:12)
- Use case: Project class. Check definition, bases, and references.

### Direct Static References

- No direct static references found. For views/serializers/models this can still be used by Django or DRF dynamically.

## `TestTopMoversEndpoint - apps/analytics/tests/test_top_movers.py`

- Class: `TestTopMoversEndpoint`
- Defined: [apps/analytics/tests/test_top_movers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_top_movers.py:30)
- Use case: Project class. Check definition, bases, and references.

### Direct Static References

- No direct static references found. For views/serializers/models this can still be used by Django or DRF dynamically.

## `AnalystExportThrottle - apps/analytics/throttles.py`

- Class: `AnalystExportThrottle`
- Defined: [apps/analytics/throttles.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/throttles.py:4)
- Use case: DRF throttle class.
- Bases: `ScopedRateThrottle`

### Direct Static References

- No direct static references found. For views/serializers/models this can still be used by Django or DRF dynamically.

## `BacktestThrottle - apps/analytics/throttles.py`

- Class: `BacktestThrottle`
- Defined: [apps/analytics/throttles.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/throttles.py:8)
- Use case: DRF throttle class.
- Bases: `UserRateThrottle`

### Direct Static References

- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:22): `from .throttles import BacktestThrottle`
- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:130): `return [BacktestThrottle()]`

## `TimesFMUnavailableError - apps/analytics/timesfm_service.py`

- Class: `TimesFMUnavailableError`
- Defined: [apps/analytics/timesfm_service.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/timesfm_service.py:27)
- Use case: Project class. Check definition, bases, and references.
- Bases: `RuntimeError`
- Docstring: Raised when TimesFM dependency/model runtime is unavailable.

### Direct Static References

- [apps/analytics/timesfm_service.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/timesfm_service.py:35): `raise TimesFMUnavailableError("TimesFM dependency is not installed.")`
- [apps/analytics/timesfm_service.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/timesfm_service.py:62): `raise TimesFMUnavailableError("TimesFM model failed to initialize.") from exc`
- [apps/analytics/timesfm_service.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/timesfm_service.py:68): `"""Raises TimesFMUnavailableError if model/dependency is unavailable."""`
- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:37): `isinstance(exc, timesfm_service.TimesFMUnavailableError)`
- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:38): `or exc.__class__.__name__ == "TimesFMUnavailableError"`

## `TopMoversView - apps/analytics/views.py`

- Class: `TopMoversView`
- Defined: [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:42)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `APIView`

### Direct Static References

- [apps/analytics/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/urls.py:10): `TopMoversView,`
- [apps/analytics/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/urls.py:16): `path("top-movers/", TopMoversView.as_view(), name="analytics-top-movers"),`

## `SentimentLeaderboardView - apps/analytics/views.py`

- Class: `SentimentLeaderboardView`
- Defined: [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:60)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `APIView`

### Direct Static References

- [apps/analytics/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/urls.py:8): `SentimentLeaderboardView,`
- [apps/analytics/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/urls.py:20): `path("sentiment-leaderboard/", SentimentLeaderboardView.as_view(), name="analytics-sentiment-leaderboard"),`

## `CorrelationView - apps/analytics/views.py`

- Class: `CorrelationView`
- Defined: [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:75)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `APIView`

### Direct Static References

- [apps/analytics/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/urls.py:6): `CorrelationView,`
- [apps/analytics/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/urls.py:21): `path("correlation/", CorrelationView.as_view(), name="analytics-correlation"),`

## `SectorRollupView - apps/analytics/views.py`

- Class: `SectorRollupView`
- Defined: [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:92)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `APIView`

### Direct Static References

- [apps/analytics/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/urls.py:7): `SectorRollupView,`
- [apps/analytics/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/urls.py:22): `path("sector-rollup/", SectorRollupView.as_view(), name="analytics-sector-rollup"),`

## `SignalHeatmapView - apps/analytics/views.py`

- Class: `SignalHeatmapView`
- Defined: [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:103)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `APIView`

### Direct Static References

- [apps/analytics/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/urls.py:9): `SignalHeatmapView,`
- [apps/analytics/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/urls.py:23): `path("signal-heatmap/", SignalHeatmapView.as_view(), name="analytics-signal-heatmap"),`

## `BacktestRunListCreateView - apps/analytics/views.py`

- Class: `BacktestRunListCreateView`
- Defined: [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:121)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `generics.ListCreateAPIView`

### Direct Static References

- [apps/analytics/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/urls.py:5): `BacktestRunListCreateView,`
- [apps/analytics/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/urls.py:24): `path("backtest/", BacktestRunListCreateView.as_view(), name="analytics-backtest-list"),`

## `BacktestRunDetailView - apps/analytics/views.py`

- Class: `BacktestRunDetailView`
- Defined: [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:151)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `generics.RetrieveAPIView`

### Direct Static References

- [apps/analytics/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/urls.py:4): `BacktestRunDetailView,`
- [apps/analytics/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/urls.py:25): `path("backtest/&lt;int:pk&gt;/", BacktestRunDetailView.as_view(), name="analytics-backtest-detail"),`

## `VolumeForecastView - apps/analytics/views.py`

- Class: `VolumeForecastView`
- Defined: [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:159)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `APIView`
- Docstring: 30-day volume forecast powered by Google TimesFM.

### Direct Static References

- [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:8): `from apps.analytics.views import BreadthForecastView, VolumeForecastView`
- [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:38): `resp = VolumeForecastView.as_view()(req)`
- [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:49): `resp = VolumeForecastView.as_view()(req)`
- [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:67): `resp = VolumeForecastView.as_view()(req)`
- [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:88): `resp1 = VolumeForecastView.as_view()(req)`
- [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:97): `resp2 = VolumeForecastView.as_view()(req)`
- [apps/analytics/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/urls.py:11): `VolumeForecastView,`
- [apps/analytics/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/urls.py:17): `path("forecast/volume/", VolumeForecastView.as_view(), name="analytics-forecast-volume"),`

## `BreadthForecastView - apps/analytics/views.py`

- Class: `BreadthForecastView`
- Defined: [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:235)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `APIView`
- Docstring: 30-day market breadth (A/D line) forecast powered by Google TimesFM.

### Direct Static References

- [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:8): `from apps.analytics.views import BreadthForecastView, VolumeForecastView`
- [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:129): `resp = BreadthForecastView.as_view()(req)`
- [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:146): `resp = BreadthForecastView.as_view()(req)`
- [apps/analytics/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/urls.py:12): `BreadthForecastView,`
- [apps/analytics/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/urls.py:18): `path("forecast/breadth/", BreadthForecastView.as_view(), name="analytics-forecast-breadth"),`

# App: `events`

## `TestEventBus - apps/events/tests/test_bus.py`

- Class: `TestEventBus`
- Defined: [apps/events/tests/test_bus.py](/home/super_user_zakaria/Dev/pfa/backend/apps/events/tests/test_bus.py:8)
- Use case: Project class. Check definition, bases, and references.

### Direct Static References

- No direct static references found. For views/serializers/models this can still be used by Django or DRF dynamically.

# App: `export`

## `TestExport - apps/export/tests/test_export.py`

- Class: `TestExport`
- Defined: [apps/export/tests/test_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/tests/test_export.py:31)
- Use case: Project class. Check definition, bases, and references.

### Direct Static References

- No direct static references found. For views/serializers/models this can still be used by Django or DRF dynamically.

## `IgnoreClientContentNegotiation - apps/export/views.py`

- Class: `IgnoreClientContentNegotiation`
- Defined: [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:30)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `BaseContentNegotiation`
- Docstring: Bypass DRF's ?format= interception so the view can read ?format=csv as a plain query param. Scoped to TickerExportView.

### Direct Static References

- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:45): `content_negotiation_class = IgnoreClientContentNegotiation`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:159): `content_negotiation_class = IgnoreClientContentNegotiation`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:227): `content_negotiation_class = IgnoreClientContentNegotiation`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:346): `content_negotiation_class = IgnoreClientContentNegotiation`

## `TickerExportView - apps/export/views.py`

- Class: `TickerExportView`
- Defined: [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:42)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `APIView`

### Direct Static References

- [apps/export/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/urls.py:3): `from .views import BulkExportView, GlobalSignalExportView, PortfolioExportView, TickerExportView`
- [apps/export/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/urls.py:9): `path("&lt;str:symbol&gt;/", TickerExportView.as_view(), name="ticker-export"),`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:32): `?format=csv as a plain query param. Scoped to TickerExportView."""`

## `GlobalSignalExportView - apps/export/views.py`

- Class: `GlobalSignalExportView`
- Defined: [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:156)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `APIView`

### Direct Static References

- [apps/export/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/urls.py:3): `from .views import BulkExportView, GlobalSignalExportView, PortfolioExportView, TickerExportView`
- [apps/export/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/urls.py:6): `path("signals/", GlobalSignalExportView.as_view(), name="export-signals"),`

## `BulkExportView - apps/export/views.py`

- Class: `BulkExportView`
- Defined: [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:222)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `APIView`
- Docstring: GET /api/export/bulk/?symbols=AAPL,MSFT&amp;include=signals,prices&amp;format=csv|json

### Direct Static References

- [apps/export/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/urls.py:3): `from .views import BulkExportView, GlobalSignalExportView, PortfolioExportView, TickerExportView`
- [apps/export/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/urls.py:8): `path("bulk/", BulkExportView.as_view(), name="export-bulk"),`

## `PortfolioExportView - apps/export/views.py`

- Class: `PortfolioExportView`
- Defined: [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:343)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `APIView`

### Direct Static References

- [apps/export/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/urls.py:3): `from .views import BulkExportView, GlobalSignalExportView, PortfolioExportView, TickerExportView`
- [apps/export/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/urls.py:7): `path("portfolio/", PortfolioExportView.as_view(), name="export-portfolio"),`

# App: `intelligence`

## `ManipulationFlagAdmin - apps/intelligence/admin.py`

- Class: `ManipulationFlagAdmin`
- Defined: [apps/intelligence/admin.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/admin.py:7)
- Use case: Django admin configuration class.
- Bases: `admin.ModelAdmin`

### Direct Static References

- No direct static references found. For views/serializers/models this can still be used by Django or DRF dynamically.

## `MarketMoodSnapshotAdmin - apps/intelligence/admin.py`

- Class: `MarketMoodSnapshotAdmin`
- Defined: [apps/intelligence/admin.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/admin.py:14)
- Use case: Django admin configuration class.
- Bases: `admin.ModelAdmin`

### Direct Static References

- No direct static references found. For views/serializers/models this can still be used by Django or DRF dynamically.

## `RetrainLogAdmin - apps/intelligence/admin.py`

- Class: `RetrainLogAdmin`
- Defined: [apps/intelligence/admin.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/admin.py:21)
- Use case: Django admin configuration class.
- Bases: `admin.ModelAdmin`

### Direct Static References

- No direct static references found. For views/serializers/models this can still be used by Django or DRF dynamically.

## `MarketMoodSnapshot - apps/intelligence/models.py`

- Class: `MarketMoodSnapshot`
- Defined: [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:4)
- Use case: Django model: database-backed domain entity.
- Bases: `models.Model`
- Docstring: Rolling sentiment embedding per ticker — captures how mood evolves over time.

### Direct Static References

- [apps/intelligence/admin.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/admin.py:3): `from .models import ManipulationFlag, MarketMoodSnapshot, RetrainLog`
- [apps/intelligence/admin.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/admin.py:13): `@admin.register(MarketMoodSnapshot)`
- [apps/intelligence/memory.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/memory.py:27): `from apps.intelligence.models import MarketMoodSnapshot`
- [apps/intelligence/memory.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/memory.py:52): `return MarketMoodSnapshot.objects.create(`
- [apps/intelligence/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/migrations/0001_initial.py:39): `name="MarketMoodSnapshot",`
- [apps/intelligence/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/serializers.py:3): `from .models import ManipulationFlag, MarketMoodSnapshot, RetrainLog`
- [apps/intelligence/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/serializers.py:47): `model = MarketMoodSnapshot`
- [apps/intelligence/tests/test_memory.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_memory.py:10): `from apps.intelligence.models import MarketMoodSnapshot`
- More references omitted after first 8. Use Obsidian search for `MarketMoodSnapshot`.

## `MarketMoodSnapshot.Meta - apps/intelligence/models.py`

- Class: `MarketMoodSnapshot.Meta`
- Defined: [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:15)
- Use case: Inner metadata class used by Django/DRF for model/serializer options.

### Direct Static References

- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:22): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:38): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:87): `class Meta:`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:30): `class Meta:`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:24): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:29): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:52): `class Meta:`
- [apps/intelligence/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/serializers.py:9): `class Meta:`
- More references omitted after first 8. Use Obsidian search for `Meta`.

## `ManipulationFlag - apps/intelligence/models.py`

- Class: `ManipulationFlag`
- Defined: [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:19)
- Use case: Django model: database-backed domain entity.
- Bases: `models.Model`
- Docstring: Detected manipulation pattern — bot activity, pump-and-dump, coordinated campaigns.

### Direct Static References

- [apps/intelligence/admin.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/admin.py:3): `from .models import ManipulationFlag, MarketMoodSnapshot, RetrainLog`
- [apps/intelligence/admin.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/admin.py:6): `@admin.register(ManipulationFlag)`
- [apps/intelligence/detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/detector.py:16): `from apps.intelligence.models import ManipulationFlag`
- [apps/intelligence/detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/detector.py:52): `return ManipulationFlag.objects.create(`
- [apps/intelligence/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/migrations/0001_initial.py:67): `name="ManipulationFlag",`
- [apps/intelligence/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/serializers.py:3): `from .models import ManipulationFlag, MarketMoodSnapshot, RetrainLog`
- [apps/intelligence/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/serializers.py:10): `model = ManipulationFlag`
- [apps/intelligence/tests/test_detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_detector.py:14): `from apps.intelligence.models import ManipulationFlag`
- More references omitted after first 8. Use Obsidian search for `ManipulationFlag`.

## `ManipulationFlag.Meta - apps/intelligence/models.py`

- Class: `ManipulationFlag.Meta`
- Defined: [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:29)
- Use case: Inner metadata class used by Django/DRF for model/serializer options.

### Direct Static References

- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:22): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:38): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:87): `class Meta:`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:30): `class Meta:`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:24): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:15): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:52): `class Meta:`
- [apps/intelligence/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/serializers.py:9): `class Meta:`
- More references omitted after first 8. Use Obsidian search for `Meta`.

## `RetrainLog - apps/intelligence/models.py`

- Class: `RetrainLog`
- Defined: [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:33)
- Use case: Django model: database-backed domain entity.
- Bases: `models.Model`
- Docstring: Log of model retraining events triggered by accuracy drift.

### Direct Static References

- [apps/intelligence/admin.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/admin.py:3): `from .models import ManipulationFlag, MarketMoodSnapshot, RetrainLog`
- [apps/intelligence/admin.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/admin.py:20): `@admin.register(RetrainLog)`
- [apps/intelligence/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/migrations/0001_initial.py:17): `name="RetrainLog",`
- [apps/intelligence/retrainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/retrainer.py:8): `from apps.intelligence.models import RetrainLog`
- [apps/intelligence/retrainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/retrainer.py:18): `def check_and_maybe_retrain(ticker_symbol: str) -&gt; RetrainLog | None:`
- [apps/intelligence/retrainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/retrainer.py:42): `recent = RetrainLog.objects.filter(`
- [apps/intelligence/retrainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/retrainer.py:48): `log = RetrainLog.objects.create(`
- [apps/intelligence/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/serializers.py:3): `from .models import ManipulationFlag, MarketMoodSnapshot, RetrainLog`
- More references omitted after first 8. Use Obsidian search for `RetrainLog`.

## `RetrainLog.Meta - apps/intelligence/models.py`

- Class: `RetrainLog.Meta`
- Defined: [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:52)
- Use case: Inner metadata class used by Django/DRF for model/serializer options.

### Direct Static References

- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:22): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:38): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:87): `class Meta:`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:30): `class Meta:`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:24): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:15): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:29): `class Meta:`
- [apps/intelligence/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/serializers.py:9): `class Meta:`
- More references omitted after first 8. Use Obsidian search for `Meta`.

## `ManipulationFlagSerializer - apps/intelligence/serializers.py`

- Class: `ManipulationFlagSerializer`
- Defined: [apps/intelligence/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/serializers.py:6)
- Use case: DRF serializer: validates input and formats output JSON.
- Bases: `serializers.ModelSerializer`

### Direct Static References

- [apps/intelligence/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/views.py:10): `ManipulationFlagSerializer,`
- [apps/intelligence/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/views.py:18): `serializer_class = ManipulationFlagSerializer`
- [apps/intelligence/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/views.py:42): `return Response(ManipulationFlagSerializer(flag).data)`

## `ManipulationFlagSerializer.Meta - apps/intelligence/serializers.py`

- Class: `ManipulationFlagSerializer.Meta`
- Defined: [apps/intelligence/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/serializers.py:9)
- Use case: Inner metadata class used by Django/DRF for model/serializer options.

### Direct Static References

- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:22): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:38): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:87): `class Meta:`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:30): `class Meta:`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:24): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:15): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:29): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:52): `class Meta:`
- More references omitted after first 8. Use Obsidian search for `Meta`.

## `RetrainLogSerializer - apps/intelligence/serializers.py`

- Class: `RetrainLogSerializer`
- Defined: [apps/intelligence/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/serializers.py:23)
- Use case: DRF serializer: validates input and formats output JSON.
- Bases: `serializers.ModelSerializer`

### Direct Static References

- [apps/intelligence/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/views.py:12): `RetrainLogSerializer,`
- [apps/intelligence/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/views.py:47): `serializer_class = RetrainLogSerializer`

## `RetrainLogSerializer.Meta - apps/intelligence/serializers.py`

- Class: `RetrainLogSerializer.Meta`
- Defined: [apps/intelligence/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/serializers.py:26)
- Use case: Inner metadata class used by Django/DRF for model/serializer options.

### Direct Static References

- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:22): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:38): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:87): `class Meta:`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:30): `class Meta:`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:24): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:15): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:29): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:52): `class Meta:`
- More references omitted after first 8. Use Obsidian search for `Meta`.

## `MarketMoodSnapshotSerializer - apps/intelligence/serializers.py`

- Class: `MarketMoodSnapshotSerializer`
- Defined: [apps/intelligence/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/serializers.py:43)
- Use case: DRF serializer: validates input and formats output JSON.
- Bases: `serializers.ModelSerializer`

### Direct Static References

- [apps/intelligence/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/views.py:11): `MarketMoodSnapshotSerializer,`
- [apps/intelligence/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/views.py:54): `serializer_class = MarketMoodSnapshotSerializer`

## `MarketMoodSnapshotSerializer.Meta - apps/intelligence/serializers.py`

- Class: `MarketMoodSnapshotSerializer.Meta`
- Defined: [apps/intelligence/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/serializers.py:46)
- Use case: Inner metadata class used by Django/DRF for model/serializer options.

### Direct Static References

- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:22): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:38): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:87): `class Meta:`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:30): `class Meta:`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:24): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:15): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:29): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:52): `class Meta:`
- More references omitted after first 8. Use Obsidian search for `Meta`.

## `TestMoodSnapshotList - apps/intelligence/tests/test_mood_endpoint.py`

- Class: `TestMoodSnapshotList`
- Defined: [apps/intelligence/tests/test_mood_endpoint.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_mood_endpoint.py:9)
- Use case: Project class. Check definition, bases, and references.

### Direct Static References

- No direct static references found. For views/serializers/models this can still be used by Django or DRF dynamically.

## `TestManipulationFlagListPerms - apps/intelligence/tests/test_permissions.py`

- Class: `TestManipulationFlagListPerms`
- Defined: [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:5)
- Use case: DRF permission class.

### Direct Static References

- No direct static references found. For views/serializers/models this can still be used by Django or DRF dynamically.

## `TestRetrainLogListPerms - apps/intelligence/tests/test_permissions.py`

- Class: `TestRetrainLogListPerms`
- Defined: [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:23)
- Use case: DRF permission class.

### Direct Static References

- No direct static references found. For views/serializers/models this can still be used by Django or DRF dynamically.

## `TestManipulationFlagReviewStaysAdminOnly - apps/intelligence/tests/test_permissions.py`

- Class: `TestManipulationFlagReviewStaysAdminOnly`
- Defined: [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:37)
- Use case: DRF permission class.
- Docstring: Mutating action stays admin-only.

### Direct Static References

- No direct static references found. For views/serializers/models this can still be used by Django or DRF dynamically.

## `ManipulationFlagListView - apps/intelligence/views.py`

- Class: `ManipulationFlagListView`
- Defined: [apps/intelligence/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/views.py:16)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `generics.ListAPIView`
- Docstring: GET /api/intelligence/flags/ — analyst+admin, newest first.

### Direct Static References

- [apps/intelligence/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/urls.py:4): `ManipulationFlagListView,`
- [apps/intelligence/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/urls.py:11): `path("flags/", ManipulationFlagListView.as_view(), name="manipulation-flag-list"),`

## `ManipulationFlagReviewView - apps/intelligence/views.py`

- Class: `ManipulationFlagReviewView`
- Defined: [apps/intelligence/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/views.py:31)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `APIView`
- Docstring: PATCH /api/intelligence/flags/&lt;pk&gt;/review/ — admin only (mutates).

### Direct Static References

- [apps/intelligence/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/urls.py:5): `ManipulationFlagReviewView,`
- [apps/intelligence/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/urls.py:12): `path("flags/&lt;int:pk&gt;/review/", ManipulationFlagReviewView.as_view(), name="manipulation-flag-review"),`

## `RetrainLogListView - apps/intelligence/views.py`

- Class: `RetrainLogListView`
- Defined: [apps/intelligence/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/views.py:45)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `generics.ListAPIView`
- Docstring: GET /api/intelligence/retrain-logs/ — analyst+admin, newest first.

### Direct Static References

- [apps/intelligence/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/urls.py:7): `RetrainLogListView,`
- [apps/intelligence/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/urls.py:13): `path("retrain-logs/", RetrainLogListView.as_view(), name="retrain-log-list"),`

## `MoodSnapshotListView - apps/intelligence/views.py`

- Class: `MoodSnapshotListView`
- Defined: [apps/intelligence/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/views.py:52)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `generics.ListAPIView`
- Docstring: GET /api/intelligence/mood/?ticker=&lt;symbol&gt; — analyst+admin.

### Direct Static References

- [apps/intelligence/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/urls.py:6): `MoodSnapshotListView,`
- [apps/intelligence/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/urls.py:14): `path("mood/", MoodSnapshotListView.as_view(), name="mood-snapshot-list"),`

# App: `market`

## `AlpacaStreamManager - apps/market/alpaca_stream.py`

- Class: `AlpacaStreamManager`
- Defined: [apps/market/alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/alpaca_stream.py:19)
- Use case: Project class. Check definition, bases, and references.

### Direct Static References

- [apps/market/management/commands/run_alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/run_alpaca_stream.py:9): `from apps.market.alpaca_stream import AlpacaStreamManager`
- [apps/market/management/commands/run_alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/run_alpaca_stream.py:20): `manager = AlpacaStreamManager()`
- [apps/market/tests/test_alpaca_logic.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_alpaca_logic.py:5): `from apps.market.alpaca_stream import AlpacaStreamManager`
- [apps/market/tests/test_alpaca_logic.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_alpaca_logic.py:26): `manager = AlpacaStreamManager()`
- [apps/market/tests/test_alpaca_logic.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_alpaca_logic.py:48): `manager = AlpacaStreamManager()`
- [apps/market/tests/test_alpaca_logic.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_alpaca_logic.py:72): `manager = AlpacaStreamManager()`
- [apps/market/tests/test_alpaca_logic.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_alpaca_logic.py:122): `manager = AlpacaStreamManager()`
- [apps/market/tests/test_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_stream.py:8): `from apps.market.alpaca_stream import AlpacaStreamManager`
- More references omitted after first 8. Use Obsidian search for `AlpacaStreamManager`.

## `MarketConsumer - apps/market/consumers.py`

- Class: `MarketConsumer`
- Defined: [apps/market/consumers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/consumers.py:18)
- Use case: Channels consumer: handles WebSocket lifecycle/events.
- Bases: `AsyncJsonWebsocketConsumer`

### Direct Static References

- [apps/market/routing.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/routing.py:3): `from .consumers import MarketConsumer`
- [apps/market/routing.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/routing.py:6): `re_path(r"ws/market/(?P&lt;ticker&gt;[A-Z]+)/$", MarketConsumer.as_asgi()),`

## `Command - apps/market/management/commands/check_price_integrity.py`

- Class: `Command`
- Defined: [apps/market/management/commands/check_price_integrity.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/check_price_integrity.py:9)
- Use case: Project class. Check definition, bases, and references.
- Bases: `BaseCommand`

### Direct Static References

- [apps/market/management/commands/fetch_latest_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/fetch_latest_prices.py:5): `class Command(BaseCommand):`
- [apps/market/management/commands/purge_seed_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/purge_seed_prices.py:6): `class Command(BaseCommand):`
- [apps/market/management/commands/run_alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/run_alpaca_stream.py:5): `class Command(BaseCommand):`
- [apps/pipeline/management/commands/setup_schedule.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/management/commands/setup_schedule.py:4): `class Command(BaseCommand):`
- [apps/signals/management/commands/train_signal_model.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/management/commands/train_signal_model.py:14): `class Command(BaseCommand):`
- [apps/social/management/commands/run_news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/management/commands/run_news_stream.py:4): `class Command(BaseCommand):`

## `Command - apps/market/management/commands/fetch_latest_prices.py`

- Class: `Command`
- Defined: [apps/market/management/commands/fetch_latest_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/fetch_latest_prices.py:5)
- Use case: Project class. Check definition, bases, and references.
- Bases: `BaseCommand`

### Direct Static References

- [apps/market/management/commands/check_price_integrity.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/check_price_integrity.py:9): `class Command(BaseCommand):`
- [apps/market/management/commands/purge_seed_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/purge_seed_prices.py:6): `class Command(BaseCommand):`
- [apps/market/management/commands/run_alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/run_alpaca_stream.py:5): `class Command(BaseCommand):`
- [apps/pipeline/management/commands/setup_schedule.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/management/commands/setup_schedule.py:4): `class Command(BaseCommand):`
- [apps/signals/management/commands/train_signal_model.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/management/commands/train_signal_model.py:14): `class Command(BaseCommand):`
- [apps/social/management/commands/run_news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/management/commands/run_news_stream.py:4): `class Command(BaseCommand):`

## `Command - apps/market/management/commands/purge_seed_prices.py`

- Class: `Command`
- Defined: [apps/market/management/commands/purge_seed_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/purge_seed_prices.py:6)
- Use case: Project class. Check definition, bases, and references.
- Bases: `BaseCommand`

### Direct Static References

- [apps/market/management/commands/check_price_integrity.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/check_price_integrity.py:9): `class Command(BaseCommand):`
- [apps/market/management/commands/fetch_latest_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/fetch_latest_prices.py:5): `class Command(BaseCommand):`
- [apps/market/management/commands/run_alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/run_alpaca_stream.py:5): `class Command(BaseCommand):`
- [apps/pipeline/management/commands/setup_schedule.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/management/commands/setup_schedule.py:4): `class Command(BaseCommand):`
- [apps/signals/management/commands/train_signal_model.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/management/commands/train_signal_model.py:14): `class Command(BaseCommand):`
- [apps/social/management/commands/run_news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/management/commands/run_news_stream.py:4): `class Command(BaseCommand):`

## `Command - apps/market/management/commands/run_alpaca_stream.py`

- Class: `Command`
- Defined: [apps/market/management/commands/run_alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/run_alpaca_stream.py:5)
- Use case: Project class. Check definition, bases, and references.
- Bases: `BaseCommand`

### Direct Static References

- [apps/market/management/commands/check_price_integrity.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/check_price_integrity.py:9): `class Command(BaseCommand):`
- [apps/market/management/commands/fetch_latest_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/fetch_latest_prices.py:5): `class Command(BaseCommand):`
- [apps/market/management/commands/purge_seed_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/purge_seed_prices.py:6): `class Command(BaseCommand):`
- [apps/pipeline/management/commands/setup_schedule.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/management/commands/setup_schedule.py:4): `class Command(BaseCommand):`
- [apps/signals/management/commands/train_signal_model.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/management/commands/train_signal_model.py:14): `class Command(BaseCommand):`
- [apps/social/management/commands/run_news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/management/commands/run_news_stream.py:4): `class Command(BaseCommand):`

## `PriceSnapshot - apps/market/models.py`

- Class: `PriceSnapshot`
- Defined: [apps/market/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/models.py:5)
- Use case: Django model: database-backed domain entity.
- Bases: `models.Model`

### Direct Static References

- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:10): `from apps.market.models import PriceSnapshot`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:130): `qs = PriceSnapshot.objects.filter(`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:133): `source__in=PriceSnapshot.LIVE_SOURCES,`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:216): `PriceSnapshot.objects.filter(`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:218): `source__in=PriceSnapshot.LIVE_SOURCES,`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:283): `PriceSnapshot.objects`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:287): `source__in=PriceSnapshot.LIVE_SOURCES,`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:7): `from apps.market.models import PriceSnapshot`
- More references omitted after first 8. Use Obsidian search for `PriceSnapshot`.

## `PriceSnapshot.Meta - apps/market/models.py`

- Class: `PriceSnapshot.Meta`
- Defined: [apps/market/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/models.py:30)
- Use case: Inner metadata class used by Django/DRF for model/serializer options.

### Direct Static References

- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:22): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:38): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:87): `class Meta:`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:30): `class Meta:`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:24): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:15): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:29): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:52): `class Meta:`
- More references omitted after first 8. Use Obsidian search for `Meta`.

## `TradeTick - apps/market/models.py`

- Class: `TradeTick`
- Defined: [apps/market/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/models.py:37)
- Use case: Django model: database-backed domain entity.
- Bases: `models.Model`

### Direct Static References

- [apps/market/alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/alpaca_stream.py:64): `from apps.market.models import PriceSnapshot, TradeTick`
- [apps/market/alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/alpaca_stream.py:91): `TradeTick.objects.create(`
- [apps/market/migrations/0003_tradetick_activemarketsubscription.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/migrations/0003_tradetick_activemarketsubscription.py:17): `name="TradeTick",`
- [apps/market/tests/test_alpaca_logic.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_alpaca_logic.py:7): `from apps.market.models import ActiveMarketSubscription, PriceSnapshot, TradeTick`
- [apps/market/tests/test_alpaca_logic.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_alpaca_logic.py:95): `assert TradeTick.objects.filter(ticker=ticker).count() == 2`

## `TradeTick.Meta - apps/market/models.py`

- Class: `TradeTick.Meta`
- Defined: [apps/market/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/models.py:47)
- Use case: Inner metadata class used by Django/DRF for model/serializer options.

### Direct Static References

- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:22): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:38): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:87): `class Meta:`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:30): `class Meta:`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:24): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:15): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:29): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:52): `class Meta:`
- More references omitted after first 8. Use Obsidian search for `Meta`.

## `ActiveMarketSubscription - apps/market/models.py`

- Class: `ActiveMarketSubscription`
- Defined: [apps/market/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/models.py:58)
- Use case: Django model: database-backed domain entity.
- Bases: `models.Model`

### Direct Static References

- [apps/market/alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/alpaca_stream.py:30): `from apps.market.models import ActiveMarketSubscription`
- [apps/market/alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/alpaca_stream.py:33): `ActiveMarketSubscription.objects.filter(expires_at__lt=now).delete()`
- [apps/market/alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/alpaca_stream.py:35): `ActiveMarketSubscription.objects`
- [apps/market/consumers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/consumers.py:11): `from .models import ActiveMarketSubscription`
- [apps/market/consumers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/consumers.py:55): `ActiveMarketSubscription.objects.update_or_create(`
- [apps/market/consumers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/consumers.py:68): `ActiveMarketSubscription.objects.filter(channel_name=self.channel_name).delete()`
- [apps/market/consumers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/consumers.py:74): `ActiveMarketSubscription.objects.filter(channel_name=self.channel_name).update(`
- [apps/market/migrations/0003_tradetick_activemarketsubscription.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/migrations/0003_tradetick_activemarketsubscription.py:41): `name="ActiveMarketSubscription",`
- More references omitted after first 8. Use Obsidian search for `ActiveMarketSubscription`.

## `ActiveMarketSubscription.Meta - apps/market/models.py`

- Class: `ActiveMarketSubscription.Meta`
- Defined: [apps/market/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/models.py:64)
- Use case: Inner metadata class used by Django/DRF for model/serializer options.

### Direct Static References

- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:22): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:38): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:87): `class Meta:`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:30): `class Meta:`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:24): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:15): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:29): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:52): `class Meta:`
- More references omitted after first 8. Use Obsidian search for `Meta`.

## `PriceSnapshotSerializer - apps/market/serializers.py`

- Class: `PriceSnapshotSerializer`
- Defined: [apps/market/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/serializers.py:6)
- Use case: DRF serializer: validates input and formats output JSON.
- Bases: `serializers.ModelSerializer`

### Direct Static References

- [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:11): `from .serializers import PriceSnapshotSerializer`
- [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:108): `serializer_class = PriceSnapshotSerializer`
- [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:186): `return Response(PriceSnapshotSerializer(snap).data)`

## `PriceSnapshotSerializer.Meta - apps/market/serializers.py`

- Class: `PriceSnapshotSerializer.Meta`
- Defined: [apps/market/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/serializers.py:7)
- Use case: Inner metadata class used by Django/DRF for model/serializer options.

### Direct Static References

- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:22): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:38): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:87): `class Meta:`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:30): `class Meta:`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:24): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:15): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:29): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:52): `class Meta:`
- More references omitted after first 8. Use Obsidian search for `Meta`.

## `TestAlpacaStreamLogic - apps/market/tests/test_alpaca_logic.py`

- Class: `TestAlpacaStreamLogic`
- Defined: [apps/market/tests/test_alpaca_logic.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_alpaca_logic.py:10)
- Use case: Project class. Check definition, bases, and references.

### Direct Static References

- No direct static references found. For views/serializers/models this can still be used by Django or DRF dynamically.

## `TickerPriceListView - apps/market/views.py`

- Class: `TickerPriceListView`
- Defined: [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:107)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `generics.ListAPIView`

### Direct Static References

- [apps/market/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/urls.py:3): `from .views import MarketClockView, TickerIndicatorsView, TickerPriceListView, TickerQuoteView`
- [apps/market/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/urls.py:7): `path("tickers/&lt;str:symbol&gt;/prices/", TickerPriceListView.as_view(), name="ticker-prices"),`

## `TickerIndicatorsView - apps/market/views.py`

- Class: `TickerIndicatorsView`
- Defined: [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:130)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `APIView`

### Direct Static References

- [apps/market/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/urls.py:3): `from .views import MarketClockView, TickerIndicatorsView, TickerPriceListView, TickerQuoteView`
- [apps/market/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/urls.py:8): `path("tickers/&lt;str:symbol&gt;/indicators/", TickerIndicatorsView.as_view(), name="ticker-indicators"),`

## `TickerQuoteView - apps/market/views.py`

- Class: `TickerQuoteView`
- Defined: [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:161)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `APIView`
- Docstring: Returns the single most recent PriceSnapshot for a ticker.

### Direct Static References

- [apps/market/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/urls.py:3): `from .views import MarketClockView, TickerIndicatorsView, TickerPriceListView, TickerQuoteView`
- [apps/market/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/urls.py:9): `path("tickers/&lt;str:symbol&gt;/quote/", TickerQuoteView.as_view(), name="ticker-quote"),`

## `MarketClockView - apps/market/views.py`

- Class: `MarketClockView`
- Defined: [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:189)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `APIView`

### Direct Static References

- [apps/market/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/urls.py:3): `from .views import MarketClockView, TickerIndicatorsView, TickerPriceListView, TickerQuoteView`
- [apps/market/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/urls.py:6): `path("market/clock/", MarketClockView.as_view(), name="market-clock"),`

# App: `pipeline`

## `Command - apps/pipeline/management/commands/setup_schedule.py`

- Class: `Command`
- Defined: [apps/pipeline/management/commands/setup_schedule.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/management/commands/setup_schedule.py:4)
- Use case: Project class. Check definition, bases, and references.
- Bases: `BaseCommand`

### Direct Static References

- [apps/market/management/commands/check_price_integrity.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/check_price_integrity.py:9): `class Command(BaseCommand):`
- [apps/market/management/commands/fetch_latest_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/fetch_latest_prices.py:5): `class Command(BaseCommand):`
- [apps/market/management/commands/purge_seed_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/purge_seed_prices.py:6): `class Command(BaseCommand):`
- [apps/market/management/commands/run_alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/run_alpaca_stream.py:5): `class Command(BaseCommand):`
- [apps/signals/management/commands/train_signal_model.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/management/commands/train_signal_model.py:14): `class Command(BaseCommand):`
- [apps/social/management/commands/run_news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/management/commands/run_news_stream.py:4): `class Command(BaseCommand):`

# App: `portfolio`

## `Portfolio - apps/portfolio/models.py`

- Class: `Portfolio`
- Defined: [apps/portfolio/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/models.py:7)
- Use case: Django model: database-backed domain entity.
- Bases: `models.Model`

### Direct Static References

- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:25): `from apps.portfolio.models import Portfolio`
- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:27): `Portfolio.objects.get_or_create(user=user, defaults={"cash": Decimal("100000.00")})`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:19): `from apps.portfolio.models import Portfolio, Trade`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:353): `portfolio = Portfolio.objects.get(user=request.user)`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:354): `except Portfolio.DoesNotExist:`
- [apps/portfolio/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/migrations/0001_initial.py:20): `name='Portfolio',`
- [apps/portfolio/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/models.py:15): `return f"Portfolio({self.user.email})"`
- [apps/portfolio/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/models.py:19): `portfolio = models.ForeignKey(Portfolio, on_delete=models.CASCADE, related_name="positions")`
- More references omitted after first 8. Use Obsidian search for `Portfolio`.

## `Position - apps/portfolio/models.py`

- Class: `Position`
- Defined: [apps/portfolio/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/models.py:18)
- Use case: Django model: database-backed domain entity.
- Bases: `models.Model`

### Direct Static References

- [apps/portfolio/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/migrations/0001_initial.py:41): `name='Position',`
- [apps/portfolio/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/serializers.py:3): `from .models import Portfolio, Position, Trade`
- [apps/portfolio/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/serializers.py:10): `model = Position`
- [apps/portfolio/tests/test_summary.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_summary.py:4): `from apps.portfolio.models import Portfolio, Position, Trade`
- [apps/portfolio/tests/test_summary.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_summary.py:33): `position = Position.objects.create(`
- [apps/portfolio/tests/test_trading.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_trading.py:8): `from apps.portfolio.models import Portfolio, Position, Trade`
- [apps/portfolio/tests/test_trading.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_trading.py:53): `assert Position.objects.get(portfolio=portfolio).quantity == 5`
- [apps/portfolio/tests/test_trading.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_trading.py:97): `assert Position.objects.get(portfolio=portfolio, ticker=setup).quantity == 10`
- More references omitted after first 8. Use Obsidian search for `Position`.

## `Position.Meta - apps/portfolio/models.py`

- Class: `Position.Meta`
- Defined: [apps/portfolio/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/models.py:24)
- Use case: Inner metadata class used by Django/DRF for model/serializer options.

### Direct Static References

- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:22): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:38): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:87): `class Meta:`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:30): `class Meta:`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:24): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:15): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:29): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:52): `class Meta:`
- More references omitted after first 8. Use Obsidian search for `Meta`.

## `Trade - apps/portfolio/models.py`

- Class: `Trade`
- Defined: [apps/portfolio/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/models.py:31)
- Use case: Django model: database-backed domain entity.
- Bases: `models.Model`

### Direct Static References

- [apps/export/tests/test_global_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/tests/test_global_export.py:6): `from apps.portfolio.models import Trade`
- [apps/export/tests/test_global_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/tests/test_global_export.py:33): `Trade.objects.create(`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:19): `from apps.portfolio.models import Portfolio, Trade`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:362): `qs = Trade.objects.filter(portfolio=portfolio).select_related("ticker").order_by("-executed_at")`
- [apps/portfolio/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/migrations/0001_initial.py:29): `name='Trade',`
- [apps/portfolio/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/serializers.py:3): `from .models import Portfolio, Position, Trade`
- [apps/portfolio/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/serializers.py:26): `model = Trade`
- [apps/portfolio/tests/test_summary.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_summary.py:4): `from apps.portfolio.models import Portfolio, Position, Trade`
- More references omitted after first 8. Use Obsidian search for `Trade`.

## `PositionSerializer - apps/portfolio/serializers.py`

- Class: `PositionSerializer`
- Defined: [apps/portfolio/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/serializers.py:6)
- Use case: DRF serializer: validates input and formats output JSON.
- Bases: `serializers.ModelSerializer`

### Direct Static References

- [apps/portfolio/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/serializers.py:15): `positions = PositionSerializer(many=True, read_only=True)`

## `PositionSerializer.Meta - apps/portfolio/serializers.py`

- Class: `PositionSerializer.Meta`
- Defined: [apps/portfolio/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/serializers.py:9)
- Use case: Inner metadata class used by Django/DRF for model/serializer options.

### Direct Static References

- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:22): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:38): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:87): `class Meta:`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:30): `class Meta:`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:24): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:15): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:29): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:52): `class Meta:`
- More references omitted after first 8. Use Obsidian search for `Meta`.

## `PortfolioSerializer - apps/portfolio/serializers.py`

- Class: `PortfolioSerializer`
- Defined: [apps/portfolio/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/serializers.py:14)
- Use case: DRF serializer: validates input and formats output JSON.
- Bases: `serializers.ModelSerializer`

### Direct Static References

- [apps/portfolio/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/views.py:14): `from .serializers import PortfolioSerializer, TradeSerializer`
- [apps/portfolio/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/views.py:66): `return Response(PortfolioSerializer(portfolio).data)`
- [apps/portfolio/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/views.py:141): `return Response(PortfolioSerializer(portfolio).data)`
- [apps/portfolio/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/views.py:220): `return Response(PortfolioSerializer(portfolio).data)`

## `PortfolioSerializer.Meta - apps/portfolio/serializers.py`

- Class: `PortfolioSerializer.Meta`
- Defined: [apps/portfolio/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/serializers.py:17)
- Use case: Inner metadata class used by Django/DRF for model/serializer options.

### Direct Static References

- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:22): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:38): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:87): `class Meta:`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:30): `class Meta:`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:24): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:15): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:29): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:52): `class Meta:`
- More references omitted after first 8. Use Obsidian search for `Meta`.

## `TradeSerializer - apps/portfolio/serializers.py`

- Class: `TradeSerializer`
- Defined: [apps/portfolio/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/serializers.py:22)
- Use case: DRF serializer: validates input and formats output JSON.
- Bases: `serializers.ModelSerializer`

### Direct Static References

- [apps/portfolio/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/views.py:14): `from .serializers import PortfolioSerializer, TradeSerializer`
- [apps/portfolio/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/views.py:254): `serializer_class = TradeSerializer`

## `TradeSerializer.Meta - apps/portfolio/serializers.py`

- Class: `TradeSerializer.Meta`
- Defined: [apps/portfolio/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/serializers.py:25)
- Use case: Inner metadata class used by Django/DRF for model/serializer options.

### Direct Static References

- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:22): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:38): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:87): `class Meta:`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:30): `class Meta:`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:24): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:15): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:29): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:52): `class Meta:`
- More references omitted after first 8. Use Obsidian search for `Meta`.

## `TestTradingFlow - apps/portfolio/tests/test_trading.py`

- Class: `TestTradingFlow`
- Defined: [apps/portfolio/tests/test_trading.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_trading.py:40)
- Use case: Project class. Check definition, bases, and references.

### Direct Static References

- No direct static references found. For views/serializers/models this can still be used by Django or DRF dynamically.

## `TestUserPortfolio - apps/portfolio/tests/test_user_portfolio.py`

- Class: `TestUserPortfolio`
- Defined: [apps/portfolio/tests/test_user_portfolio.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_user_portfolio.py:26)
- Use case: Project class. Check definition, bases, and references.

### Direct Static References

- No direct static references found. For views/serializers/models this can still be used by Django or DRF dynamically.

## `PortfolioView - apps/portfolio/views.py`

- Class: `PortfolioView`
- Defined: [apps/portfolio/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/views.py:60)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `APIView`

### Direct Static References

- [apps/portfolio/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/urls.py:3): `from .views import BuyView, PortfolioSummaryView, PortfolioView, SellView, TradeListView`
- [apps/portfolio/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/urls.py:6): `path("portfolio/", PortfolioView.as_view(), name="portfolio"),`

## `BuyView - apps/portfolio/views.py`

- Class: `BuyView`
- Defined: [apps/portfolio/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/views.py:69)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `APIView`

### Direct Static References

- [apps/portfolio/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/urls.py:3): `from .views import BuyView, PortfolioSummaryView, PortfolioView, SellView, TradeListView`
- [apps/portfolio/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/urls.py:7): `path("portfolio/buy/", BuyView.as_view(), name="portfolio-buy"),`

## `SellView - apps/portfolio/views.py`

- Class: `SellView`
- Defined: [apps/portfolio/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/views.py:144)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `APIView`

### Direct Static References

- [apps/portfolio/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/urls.py:3): `from .views import BuyView, PortfolioSummaryView, PortfolioView, SellView, TradeListView`
- [apps/portfolio/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/urls.py:8): `path("portfolio/sell/", SellView.as_view(), name="portfolio-sell"),`

## `PortfolioSummaryView - apps/portfolio/views.py`

- Class: `PortfolioSummaryView`
- Defined: [apps/portfolio/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/views.py:223)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `APIView`

### Direct Static References

- [apps/portfolio/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/urls.py:3): `from .views import BuyView, PortfolioSummaryView, PortfolioView, SellView, TradeListView`
- [apps/portfolio/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/urls.py:9): `path("portfolio/summary/", PortfolioSummaryView.as_view(), name="portfolio-summary"),`

## `TradeListView - apps/portfolio/views.py`

- Class: `TradeListView`
- Defined: [apps/portfolio/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/views.py:253)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `generics.ListAPIView`

### Direct Static References

- [apps/portfolio/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/urls.py:3): `from .views import BuyView, PortfolioSummaryView, PortfolioView, SellView, TradeListView`
- [apps/portfolio/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/urls.py:10): `path("portfolio/trades/", TradeListView.as_view(), name="portfolio-trades"),`

# App: `sentiment`

## `SentimentScorer - apps/sentiment/scorer.py`

- Class: `SentimentScorer`
- Defined: [apps/sentiment/scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/scorer.py:8)
- Use case: Project class. Check definition, bases, and references.
- Docstring: Singleton FinBERT scorer. Call score(), score_detail(), or score_batch().

### Direct Static References

- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:3): `from apps.sentiment.scorer import SentimentScorer`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:38): `scorer = SentimentScorer()`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:18): `@patch("apps.pipeline.pipeline.SentimentScorer")`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:53): `@patch("apps.pipeline.pipeline.SentimentScorer")`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:94): `@patch("apps.pipeline.pipeline.SentimentScorer")`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:125): `@patch("apps.pipeline.pipeline.SentimentScorer")`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:148): `@patch("apps.pipeline.pipeline.SentimentScorer")`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:191): `@patch("apps.pipeline.pipeline.SentimentScorer")`
- More references omitted after first 8. Use Obsidian search for `SentimentScorer`.

# App: `signals`

## `SignalConsumer - apps/signals/consumers.py`

- Class: `SignalConsumer`
- Defined: [apps/signals/consumers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/consumers.py:9)
- Use case: Channels consumer: handles WebSocket lifecycle/events.
- Bases: `AsyncJsonWebsocketConsumer`

### Direct Static References

- [apps/signals/routing.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/routing.py:5): `re_path(r"ws/signals/$", consumers.SignalConsumer.as_asgi()),`

## `Command - apps/signals/management/commands/train_signal_model.py`

- Class: `Command`
- Defined: [apps/signals/management/commands/train_signal_model.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/management/commands/train_signal_model.py:14)
- Use case: Project class. Check definition, bases, and references.
- Bases: `BaseCommand`

### Direct Static References

- [apps/market/management/commands/check_price_integrity.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/check_price_integrity.py:9): `class Command(BaseCommand):`
- [apps/market/management/commands/fetch_latest_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/fetch_latest_prices.py:5): `class Command(BaseCommand):`
- [apps/market/management/commands/purge_seed_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/purge_seed_prices.py:6): `class Command(BaseCommand):`
- [apps/market/management/commands/run_alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/run_alpaca_stream.py:5): `class Command(BaseCommand):`
- [apps/pipeline/management/commands/setup_schedule.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/management/commands/setup_schedule.py:4): `class Command(BaseCommand):`
- [apps/social/management/commands/run_news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/management/commands/run_news_stream.py:4): `class Command(BaseCommand):`

## `SignalExplainer - apps/signals/ml/explainer.py`

- Class: `SignalExplainer`
- Defined: [apps/signals/ml/explainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/ml/explainer.py:15)
- Use case: Project class. Check definition, bases, and references.
- Docstring: Explain signal predictions using SHAP values.

### Direct Static References

- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:109): `from apps.signals.ml.explainer import SignalExplainer`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:144): `explanation = SignalExplainer().explain_prediction(model, X, FEATURE_NAMES)`
- [apps/signals/tests/test_explainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_explainer.py:4): `from apps.signals.ml.explainer import SignalExplainer`
- [apps/signals/tests/test_explainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_explainer.py:24): `explainer = SignalExplainer()`
- [apps/signals/tests/test_explainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_explainer.py:32): `explainer = SignalExplainer()`
- [apps/signals/tests/test_explainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_explainer.py:40): `explainer = SignalExplainer()`
- [apps/signals/tests/test_explainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_explainer.py:51): `explainer = SignalExplainer()`

## `SignalPredictor - apps/signals/ml/predictor.py`

- Class: `SignalPredictor`
- Defined: [apps/signals/ml/predictor.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/ml/predictor.py:16)
- Use case: Project class. Check definition, bases, and references.
- Docstring: Predict trading signals using trained ML model with rule-based fallback.

### Direct Static References

- [apps/intelligence/tasks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tasks.py:63): `from apps.signals.ml.predictor import SignalPredictor`
- [apps/intelligence/tasks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tasks.py:65): `predictor = SignalPredictor()`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:110): `from apps.signals.ml.predictor import SignalPredictor`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:124): `predictor = SignalPredictor()`
- [apps/signals/tests/test_ml_predictor.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_predictor.py:8): `from apps.signals.ml.predictor import SignalPredictor`
- [apps/signals/tests/test_ml_predictor.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_predictor.py:28): `predictor = SignalPredictor(model_dir=trained_model_dir)`
- [apps/signals/tests/test_ml_predictor.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_predictor.py:38): `predictor = SignalPredictor(model_dir="/nonexistent/path")`
- [apps/signals/tests/test_ml_predictor.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_predictor.py:49): `predictor = SignalPredictor(model_dir="/tmp")`
- More references omitted after first 8. Use Obsidian search for `SignalPredictor`.

## `SignalModelTrainer - apps/signals/ml/trainer.py`

- Class: `SignalModelTrainer`
- Defined: [apps/signals/ml/trainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/ml/trainer.py:27)
- Use case: Project class. Check definition, bases, and references.
- Docstring: Train and evaluate XGBoost signal prediction models.

### Direct Static References

- [apps/signals/management/commands/train_signal_model.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/management/commands/train_signal_model.py:7): `from apps.signals.ml.trainer import ACTUAL_DIRECTION_LABEL_MAP, SignalModelTrainer`
- [apps/signals/management/commands/train_signal_model.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/management/commands/train_signal_model.py:83): `trainer = SignalModelTrainer()`
- [apps/signals/ml/predictor.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/ml/predictor.py:11): `from apps.signals.ml.trainer import LABEL_MAP, SignalModelTrainer`
- [apps/signals/ml/predictor.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/ml/predictor.py:21): `self._trainer = SignalModelTrainer()`
- [apps/signals/tests/test_explainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_explainer.py:5): `from apps.signals.ml.trainer import SignalModelTrainer`
- [apps/signals/tests/test_explainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_explainer.py:17): `trainer = SignalModelTrainer()`
- [apps/signals/tests/test_ml_predictor.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_predictor.py:9): `from apps.signals.ml.trainer import SignalModelTrainer`
- [apps/signals/tests/test_ml_predictor.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_predictor.py:18): `trainer = SignalModelTrainer()`
- More references omitted after first 8. Use Obsidian search for `SignalModelTrainer`.

## `SignalSnapshot - apps/signals/models.py`

- Class: `SignalSnapshot`
- Defined: [apps/signals/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/models.py:4)
- Use case: Django model: database-backed domain entity.
- Bases: `models.Model`

### Direct Static References

- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:7): `from apps.signals.models import SignalSnapshot`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:25): `SignalSnapshot.objects.create(`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:66): `SignalSnapshot.objects.create(`
- [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:112): `from apps.signals.models import SignalSnapshot`
- [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:119): `"signals_today": SignalSnapshot.objects.filter(`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:11): `from apps.signals.models import SignalSnapshot`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:35): `earliest_per_ticker: dict[int, SignalSnapshot] = {}`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:36): `latest_per_ticker: dict[int, SignalSnapshot] = {}`
- More references omitted after first 8. Use Obsidian search for `SignalSnapshot`.

## `SignalSnapshot.Meta - apps/signals/models.py`

- Class: `SignalSnapshot.Meta`
- Defined: [apps/signals/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/models.py:34)
- Use case: Inner metadata class used by Django/DRF for model/serializer options.

### Direct Static References

- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:22): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:38): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:87): `class Meta:`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:30): `class Meta:`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:24): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:15): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:29): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:52): `class Meta:`
- More references omitted after first 8. Use Obsidian search for `Meta`.

## `AlertFlag - apps/signals/models.py`

- Class: `AlertFlag`
- Defined: [apps/signals/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/models.py:41)
- Use case: Django model: database-backed domain entity.
- Bases: `models.Model`

### Direct Static References

- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:20): `from apps.signals.models import AlertFlag, SignalSnapshot`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:117): `AlertFlag.objects.filter(`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:309): `AlertFlag.objects`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:234): `from apps.signals.models import AlertFlag`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:236): `AlertFlag.objects.create(`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:238): `type=AlertFlag.TYPE_PUMP_SUSPECTED,`
- [apps/signals/alerts.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/alerts.py:6): `from apps.signals.models import AlertFlag`
- [apps/signals/alerts.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/alerts.py:16): `def check_and_create_alert(ticker, signal_data: dict) -&gt; AlertFlag | None:`
- More references omitted after first 8. Use Obsidian search for `AlertFlag`.

## `AlertFlag.Meta - apps/signals/models.py`

- Class: `AlertFlag.Meta`
- Defined: [apps/signals/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/models.py:61)
- Use case: Inner metadata class used by Django/DRF for model/serializer options.

### Direct Static References

- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:22): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:38): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:87): `class Meta:`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:30): `class Meta:`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:24): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:15): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:29): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:52): `class Meta:`
- More references omitted after first 8. Use Obsidian search for `Meta`.

## `SignalAccuracy - apps/signals/models.py`

- Class: `SignalAccuracy`
- Defined: [apps/signals/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/models.py:68)
- Use case: Django model: database-backed domain entity.
- Bases: `models.Model`

### Direct Static References

- [apps/intelligence/retrainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/retrainer.py:20): `from apps.signals.models import SignalAccuracy`
- [apps/intelligence/retrainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/retrainer.py:28): `accuracy_qs = SignalAccuracy.objects.filter(`
- [apps/intelligence/tests/test_retrainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_retrainer.py:10): `from apps.signals.models import SignalAccuracy, SignalSnapshot`
- [apps/intelligence/tests/test_retrainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_retrainer.py:20): `"""Create `count` SignalAccuracy rows with given 24h win rate."""`
- [apps/intelligence/tests/test_retrainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_retrainer.py:31): `SignalAccuracy.objects.create(`
- [apps/signals/management/commands/train_signal_model.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/management/commands/train_signal_model.py:8): `from apps.signals.models import SignalAccuracy`
- [apps/signals/management/commands/train_signal_model.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/management/commands/train_signal_model.py:39): `SignalAccuracy.objects.filter(signal_snapshot__ticker=ticker)`
- [apps/signals/migrations/0002_signalaccuracy.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/migrations/0002_signalaccuracy.py:15): `name="SignalAccuracy",`
- More references omitted after first 8. Use Obsidian search for `SignalAccuracy`.

## `DecisionLog - apps/signals/models.py`

- Class: `DecisionLog`
- Defined: [apps/signals/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/models.py:85)
- Use case: Django model: database-backed domain entity.
- Bases: `models.Model`

### Direct Static References

- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:28): `from apps.signals.models import DecisionLog, SignalSnapshot`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:197): `DecisionLog.objects.create(`
- [apps/signals/migrations/0003_decisionlog.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/migrations/0003_decisionlog.py:16): `name="DecisionLog",`
- [apps/signals/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/serializers.py:3): `from .models import AlertFlag, DecisionLog, SignalAccuracy, SignalSnapshot`
- [apps/signals/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/serializers.py:66): `model = DecisionLog`
- [apps/signals/tests/test_audit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_audit.py:6): `from apps.signals.models import DecisionLog, SignalSnapshot`
- [apps/signals/tests/test_audit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_audit.py:61): `DecisionLog.objects.create(`
- [apps/signals/tests/test_decision_log_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_decision_log_permissions.py:3): `from apps.signals.models import DecisionLog, SignalSnapshot`
- More references omitted after first 8. Use Obsidian search for `DecisionLog`.

## `DecisionLog.Meta - apps/signals/models.py`

- Class: `DecisionLog.Meta`
- Defined: [apps/signals/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/models.py:96)
- Use case: Inner metadata class used by Django/DRF for model/serializer options.

### Direct Static References

- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:22): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:38): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:87): `class Meta:`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:30): `class Meta:`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:24): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:15): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:29): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:52): `class Meta:`
- More references omitted after first 8. Use Obsidian search for `Meta`.

## `SignalSnapshotSerializer - apps/signals/serializers.py`

- Class: `SignalSnapshotSerializer`
- Defined: [apps/signals/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/serializers.py:6)
- Use case: DRF serializer: validates input and formats output JSON.
- Bases: `serializers.ModelSerializer`

### Direct Static References

- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:21): `SignalSnapshotSerializer,`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:65): `return Response(SignalSnapshotSerializer(snap).data)`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:69): `serializer_class = SignalSnapshotSerializer`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:194): `serializer_class = SignalSnapshotSerializer`

## `SignalSnapshotSerializer.Meta - apps/signals/serializers.py`

- Class: `SignalSnapshotSerializer.Meta`
- Defined: [apps/signals/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/serializers.py:9)
- Use case: Inner metadata class used by Django/DRF for model/serializer options.

### Direct Static References

- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:22): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:38): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:87): `class Meta:`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:30): `class Meta:`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:24): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:15): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:29): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:52): `class Meta:`
- More references omitted after first 8. Use Obsidian search for `Meta`.

## `AlertFlagSerializer - apps/signals/serializers.py`

- Class: `AlertFlagSerializer`
- Defined: [apps/signals/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/serializers.py:33)
- Use case: DRF serializer: validates input and formats output JSON.
- Bases: `serializers.ModelSerializer`

### Direct Static References

- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:18): `AlertFlagSerializer,`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:119): `serializer_class = AlertFlagSerializer`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:159): `return Response(AlertFlagSerializer(alert).data)`

## `AlertFlagSerializer.Meta - apps/signals/serializers.py`

- Class: `AlertFlagSerializer.Meta`
- Defined: [apps/signals/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/serializers.py:36)
- Use case: Inner metadata class used by Django/DRF for model/serializer options.

### Direct Static References

- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:22): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:38): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:87): `class Meta:`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:30): `class Meta:`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:24): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:15): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:29): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:52): `class Meta:`
- More references omitted after first 8. Use Obsidian search for `Meta`.

## `SignalAccuracySerializer - apps/signals/serializers.py`

- Class: `SignalAccuracySerializer`
- Defined: [apps/signals/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/serializers.py:50)
- Use case: DRF serializer: validates input and formats output JSON.
- Bases: `serializers.ModelSerializer`

### Direct Static References

- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:20): `SignalAccuracySerializer,`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:108): `serializer_class = SignalAccuracySerializer`

## `SignalAccuracySerializer.Meta - apps/signals/serializers.py`

- Class: `SignalAccuracySerializer.Meta`
- Defined: [apps/signals/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/serializers.py:53)
- Use case: Inner metadata class used by Django/DRF for model/serializer options.

### Direct Static References

- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:22): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:38): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:87): `class Meta:`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:30): `class Meta:`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:24): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:15): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:29): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:52): `class Meta:`
- More references omitted after first 8. Use Obsidian search for `Meta`.

## `DecisionLogSerializer - apps/signals/serializers.py`

- Class: `DecisionLogSerializer`
- Defined: [apps/signals/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/serializers.py:62)
- Use case: DRF serializer: validates input and formats output JSON.
- Bases: `serializers.ModelSerializer`

### Direct Static References

- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:19): `DecisionLogSerializer,`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:163): `serializer_class = DecisionLogSerializer`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:188): `serializer_class = DecisionLogSerializer`

## `DecisionLogSerializer.Meta - apps/signals/serializers.py`

- Class: `DecisionLogSerializer.Meta`
- Defined: [apps/signals/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/serializers.py:65)
- Use case: Inner metadata class used by Django/DRF for model/serializer options.

### Direct Static References

- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:22): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:38): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:87): `class Meta:`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:30): `class Meta:`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:24): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:15): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:29): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:52): `class Meta:`
- More references omitted after first 8. Use Obsidian search for `Meta`.

## `TestSignalAccuracy - apps/signals/tests/test_accuracy.py`

- Class: `TestSignalAccuracy`
- Defined: [apps/signals/tests/test_accuracy.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_accuracy.py:18)
- Use case: Project class. Check definition, bases, and references.

### Direct Static References

- No direct static references found. For views/serializers/models this can still be used by Django or DRF dynamically.

## `TestDecisionAudit - apps/signals/tests/test_audit.py`

- Class: `TestDecisionAudit`
- Defined: [apps/signals/tests/test_audit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_audit.py:41)
- Use case: Project class. Check definition, bases, and references.

### Direct Static References

- No direct static references found. For views/serializers/models this can still be used by Django or DRF dynamically.

## `TestDecisionLogListPerms - apps/signals/tests/test_decision_log_permissions.py`

- Class: `TestDecisionLogListPerms`
- Defined: [apps/signals/tests/test_decision_log_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_decision_log_permissions.py:7)
- Use case: DRF permission class.

### Direct Static References

- No direct static references found. For views/serializers/models this can still be used by Django or DRF dynamically.

## `TestDecisionLogDetailPerms - apps/signals/tests/test_decision_log_permissions.py`

- Class: `TestDecisionLogDetailPerms`
- Defined: [apps/signals/tests/test_decision_log_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_decision_log_permissions.py:37)
- Use case: DRF permission class.

### Direct Static References

- No direct static references found. For views/serializers/models this can still be used by Django or DRF dynamically.

## `TestSignalPipelineIntegration - apps/signals/tests/test_integration.py`

- Class: `TestSignalPipelineIntegration`
- Defined: [apps/signals/tests/test_integration.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_integration.py:54)
- Use case: Project class. Check definition, bases, and references.

### Direct Static References

- No direct static references found. For views/serializers/models this can still be used by Django or DRF dynamically.

## `SignalPagePagination - apps/signals/views.py`

- Class: `SignalPagePagination`
- Defined: [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:25)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `PageNumberPagination`

### Direct Static References

- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:44): `pagination_class = SignalPagePagination`

## `DecisionLogPagination - apps/signals/views.py`

- Class: `DecisionLogPagination`
- Defined: [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:31)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `PageNumberPagination`

### Direct Static References

- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:165): `pagination_class = DecisionLogPagination`

## `OptionalPaginationListAPIView - apps/signals/views.py`

- Class: `OptionalPaginationListAPIView`
- Defined: [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:37)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `generics.ListAPIView`
- Docstring: Backward compatible: - no page/page_size =&gt; legacy plain array response - with page or page_size =&gt; DRF paginated envelope

### Direct Static References

- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:68): `class TickerSignalHistoryView(OptionalPaginationListAPIView):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:107): `class TickerSignalAccuracyView(OptionalPaginationListAPIView):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:193): `class RecentSignalsView(OptionalPaginationListAPIView):`

## `TickerSignalView - apps/signals/views.py`

- Class: `TickerSignalView`
- Defined: [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:57)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `APIView`

### Direct Static References

- [apps/signals/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/urls.py:13): `TickerSignalView,`
- [apps/signals/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/urls.py:17): `path("tickers/&lt;str:symbol&gt;/signal/", TickerSignalView.as_view(), name="ticker-signal"),`

## `TickerSignalHistoryView - apps/signals/views.py`

- Class: `TickerSignalHistoryView`
- Defined: [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:68)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `OptionalPaginationListAPIView`

### Direct Static References

- [apps/signals/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/urls.py:12): `TickerSignalHistoryView,`
- [apps/signals/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/urls.py:18): `path("tickers/&lt;str:symbol&gt;/signal/history/", TickerSignalHistoryView.as_view(), name="ticker-signal-history"),`

## `TickerSignalExplainView - apps/signals/views.py`

- Class: `TickerSignalExplainView`
- Defined: [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:79)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `APIView`

### Direct Static References

- [apps/signals/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/urls.py:11): `TickerSignalExplainView,`
- [apps/signals/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/urls.py:19): `path("tickers/&lt;str:symbol&gt;/signal/explain/", TickerSignalExplainView.as_view(), name="ticker-signal-explain"),`

## `TickerSignalAccuracyView - apps/signals/views.py`

- Class: `TickerSignalAccuracyView`
- Defined: [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:107)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `OptionalPaginationListAPIView`

### Direct Static References

- [apps/signals/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/urls.py:10): `TickerSignalAccuracyView,`
- [apps/signals/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/urls.py:20): `path("tickers/&lt;str:symbol&gt;/signal/accuracy/", TickerSignalAccuracyView.as_view(), name="signal-accuracy"),`

## `AlertListView - apps/signals/views.py`

- Class: `AlertListView`
- Defined: [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:118)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `generics.ListAPIView`

### Direct Static References

- [apps/signals/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/urls.py:4): `AlertListView,`
- [apps/signals/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/urls.py:21): `path("alerts/", AlertListView.as_view(), name="alert-list"),`

## `AlertResolveView - apps/signals/views.py`

- Class: `AlertResolveView`
- Defined: [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:149)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `APIView`

### Direct Static References

- [apps/signals/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/urls.py:5): `AlertResolveView,`
- [apps/signals/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/urls.py:22): `path("alerts/&lt;int:pk&gt;/resolve/", AlertResolveView.as_view(), name="alert-resolve"),`

## `DecisionLogListView - apps/signals/views.py`

- Class: `DecisionLogListView`
- Defined: [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:162)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `generics.ListAPIView`

### Direct Static References

- [apps/signals/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/urls.py:7): `DecisionLogListView,`
- [apps/signals/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/urls.py:23): `path("audit/decisions/", DecisionLogListView.as_view(), name="decision-list"),`

## `DecisionLogDetailView - apps/signals/views.py`

- Class: `DecisionLogDetailView`
- Defined: [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:187)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `generics.RetrieveAPIView`

### Direct Static References

- [apps/signals/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/urls.py:6): `DecisionLogDetailView,`
- [apps/signals/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/urls.py:24): `path("audit/decisions/&lt;int:pk&gt;/", DecisionLogDetailView.as_view(), name="decision-detail"),`

## `RecentSignalsView - apps/signals/views.py`

- Class: `RecentSignalsView`
- Defined: [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:193)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `OptionalPaginationListAPIView`

### Direct Static References

- [apps/signals/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/urls.py:9): `RecentSignalsView,`
- [apps/signals/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/urls.py:25): `path("signals/recent/", RecentSignalsView.as_view(), name="signals-recent"),`

## `GlobalAccuracyView - apps/signals/views.py`

- Class: `GlobalAccuracyView`
- Defined: [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:220)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `APIView`

### Direct Static References

- [apps/signals/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/urls.py:8): `GlobalAccuracyView,`
- [apps/signals/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/urls.py:26): `path("signals/accuracy/global/", GlobalAccuracyView.as_view(), name="signals-accuracy-global"),`

# App: `social`

## `_HTMLTextExtractor - apps/social/cleaner.py`

- Class: `_HTMLTextExtractor`
- Defined: [apps/social/cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/cleaner.py:38)
- Use case: Project class. Check definition, bases, and references.
- Bases: `HTMLParser`

### Direct Static References

- [apps/social/cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/cleaner.py:52): `extractor = _HTMLTextExtractor()`

## `AlpacaNewsFetcher - apps/social/fetchers/alpaca_news.py`

- Class: `AlpacaNewsFetcher`
- Defined: [apps/social/fetchers/alpaca_news.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/alpaca_news.py:13)
- Use case: Project class. Check definition, bases, and references.
- Bases: `BaseFetcher`

### Direct Static References

- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:6): `from apps.social.fetchers.alpaca_news import AlpacaNewsFetcher`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:42): `(AlpacaNewsFetcher(), None),`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:21): `@patch("apps.pipeline.pipeline.AlpacaNewsFetcher")`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:56): `@patch("apps.pipeline.pipeline.AlpacaNewsFetcher")`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:97): `@patch("apps.pipeline.pipeline.AlpacaNewsFetcher")`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:128): `@patch("apps.pipeline.pipeline.AlpacaNewsFetcher")`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:151): `@patch("apps.pipeline.pipeline.AlpacaNewsFetcher")`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:194): `@patch("apps.pipeline.pipeline.AlpacaNewsFetcher")`
- More references omitted after first 8. Use Obsidian search for `AlpacaNewsFetcher`.

## `BaseFetcher - apps/social/fetchers/base.py`

- Class: `BaseFetcher`
- Defined: [apps/social/fetchers/base.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/base.py:11)
- Use case: Project class. Check definition, bases, and references.
- Bases: `ABC`

### Direct Static References

- [apps/social/fetchers/alpaca_news.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/alpaca_news.py:8): `from .base import BaseFetcher`
- [apps/social/fetchers/alpaca_news.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/alpaca_news.py:13): `class AlpacaNewsFetcher(BaseFetcher):`
- [apps/social/fetchers/google_news.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/google_news.py:10): `from .base import BaseFetcher`
- [apps/social/fetchers/google_news.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/google_news.py:64): `class GoogleNewsFetcher(BaseFetcher):`
- [apps/social/fetchers/reddit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/reddit.py:9): `from .base import BaseFetcher`
- [apps/social/fetchers/reddit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/reddit.py:35): `class RedditFetcher(BaseFetcher):`
- [apps/social/fetchers/stocktwits.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/stocktwits.py:5): `from .base import BaseFetcher`
- [apps/social/fetchers/stocktwits.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/stocktwits.py:12): `class StockTwitsFetcher(BaseFetcher):`
- More references omitted after first 8. Use Obsidian search for `BaseFetcher`.

## `GoogleNewsFetcher - apps/social/fetchers/google_news.py`

- Class: `GoogleNewsFetcher`
- Defined: [apps/social/fetchers/google_news.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/google_news.py:64)
- Use case: Project class. Check definition, bases, and references.
- Bases: `BaseFetcher`

### Direct Static References

- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:8): `from apps.social.fetchers.google_news import GoogleNewsFetcher`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:44): `(GoogleNewsFetcher(), ticker.name),`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:19): `@patch("apps.pipeline.pipeline.GoogleNewsFetcher")`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:54): `@patch("apps.pipeline.pipeline.GoogleNewsFetcher")`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:95): `@patch("apps.pipeline.pipeline.GoogleNewsFetcher")`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:126): `@patch("apps.pipeline.pipeline.GoogleNewsFetcher")`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:149): `@patch("apps.pipeline.pipeline.GoogleNewsFetcher")`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:192): `@patch("apps.pipeline.pipeline.GoogleNewsFetcher")`
- More references omitted after first 8. Use Obsidian search for `GoogleNewsFetcher`.

## `RedditFetcher - apps/social/fetchers/reddit.py`

- Class: `RedditFetcher`
- Defined: [apps/social/fetchers/reddit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/reddit.py:35)
- Use case: Project class. Check definition, bases, and references.
- Bases: `BaseFetcher`

### Direct Static References

- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:5): `from apps.social.fetchers.reddit import RedditFetcher`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:40): `(RedditFetcher(), None),`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:23): `@patch("apps.pipeline.pipeline.RedditFetcher")`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:58): `@patch("apps.pipeline.pipeline.RedditFetcher")`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:99): `@patch("apps.pipeline.pipeline.RedditFetcher")`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:130): `@patch("apps.pipeline.pipeline.RedditFetcher")`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:153): `@patch("apps.pipeline.pipeline.RedditFetcher")`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:196): `@patch("apps.pipeline.pipeline.RedditFetcher")`
- More references omitted after first 8. Use Obsidian search for `RedditFetcher`.

## `StockTwitsFetcher - apps/social/fetchers/stocktwits.py`

- Class: `StockTwitsFetcher`
- Defined: [apps/social/fetchers/stocktwits.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/stocktwits.py:12)
- Use case: Project class. Check definition, bases, and references.
- Bases: `BaseFetcher`

### Direct Static References

- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:9): `from apps.social.fetchers.stocktwits import StockTwitsFetcher`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:41): `(StockTwitsFetcher(), None),`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:22): `@patch("apps.pipeline.pipeline.StockTwitsFetcher")`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:57): `@patch("apps.pipeline.pipeline.StockTwitsFetcher")`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:98): `@patch("apps.pipeline.pipeline.StockTwitsFetcher")`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:129): `@patch("apps.pipeline.pipeline.StockTwitsFetcher")`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:152): `@patch("apps.pipeline.pipeline.StockTwitsFetcher")`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:195): `@patch("apps.pipeline.pipeline.StockTwitsFetcher")`
- More references omitted after first 8. Use Obsidian search for `StockTwitsFetcher`.

## `YahooNewsFetcher - apps/social/fetchers/yahoo_news.py`

- Class: `YahooNewsFetcher`
- Defined: [apps/social/fetchers/yahoo_news.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/yahoo_news.py:16)
- Use case: Project class. Check definition, bases, and references.
- Bases: `BaseFetcher`

### Direct Static References

- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:7): `from apps.social.fetchers.yahoo_news import YahooNewsFetcher`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:43): `(YahooNewsFetcher(), None),`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:20): `@patch("apps.pipeline.pipeline.YahooNewsFetcher")`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:55): `@patch("apps.pipeline.pipeline.YahooNewsFetcher")`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:96): `@patch("apps.pipeline.pipeline.YahooNewsFetcher")`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:127): `@patch("apps.pipeline.pipeline.YahooNewsFetcher")`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:150): `@patch("apps.pipeline.pipeline.YahooNewsFetcher")`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:193): `@patch("apps.pipeline.pipeline.YahooNewsFetcher")`

## `Command - apps/social/management/commands/run_news_stream.py`

- Class: `Command`
- Defined: [apps/social/management/commands/run_news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/management/commands/run_news_stream.py:4)
- Use case: Project class. Check definition, bases, and references.
- Bases: `BaseCommand`

### Direct Static References

- [apps/market/management/commands/check_price_integrity.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/check_price_integrity.py:9): `class Command(BaseCommand):`
- [apps/market/management/commands/fetch_latest_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/fetch_latest_prices.py:5): `class Command(BaseCommand):`
- [apps/market/management/commands/purge_seed_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/purge_seed_prices.py:6): `class Command(BaseCommand):`
- [apps/market/management/commands/run_alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/run_alpaca_stream.py:5): `class Command(BaseCommand):`
- [apps/pipeline/management/commands/setup_schedule.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/management/commands/setup_schedule.py:4): `class Command(BaseCommand):`
- [apps/signals/management/commands/train_signal_model.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/management/commands/train_signal_model.py:14): `class Command(BaseCommand):`

## `SocialPost - apps/social/models.py`

- Class: `SocialPost`
- Defined: [apps/social/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/models.py:4)
- Use case: Django model: database-backed domain entity.
- Bases: `models.Model`

### Direct Static References

- [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:114): `from apps.social.models import SocialPost`
- [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:122): `"total_posts": SocialPost.objects.count(),`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:12): `from apps.social.models import SocialPost`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:137): `qs = SocialPost.objects.filter(`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:21): `from apps.social.models import SocialPost`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:94): `SocialPost.objects.filter(`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:294): `SocialPost.objects`
- [apps/intelligence/memory.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/memory.py:28): `from apps.social.models import SocialPost`
- More references omitted after first 8. Use Obsidian search for `SocialPost`.

## `SocialPost.Meta - apps/social/models.py`

- Class: `SocialPost.Meta`
- Defined: [apps/social/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/models.py:42)
- Use case: Inner metadata class used by Django/DRF for model/serializer options.

### Direct Static References

- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:22): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:38): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:87): `class Meta:`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:30): `class Meta:`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:24): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:15): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:29): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:52): `class Meta:`
- More references omitted after first 8. Use Obsidian search for `Meta`.

## `AlpacaNewsStreamManager - apps/social/news_stream.py`

- Class: `AlpacaNewsStreamManager`
- Defined: [apps/social/news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/news_stream.py:13)
- Use case: Project class. Check definition, bases, and references.
- Docstring: Long-running Alpaca news websocket ingester with reconnect/backoff.

### Direct Static References

- [apps/social/management/commands/run_news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/management/commands/run_news_stream.py:8): `from apps.social.news_stream import AlpacaNewsStreamManager`
- [apps/social/management/commands/run_news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/management/commands/run_news_stream.py:11): `manager = AlpacaNewsStreamManager()`
- [apps/social/tests/test_news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_news_stream.py:9): `from apps.social.news_stream import AlpacaNewsStreamManager`
- [apps/social/tests/test_news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_news_stream.py:17): `manager = AlpacaNewsStreamManager()`
- [apps/social/tests/test_news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_news_stream.py:38): `manager = AlpacaNewsStreamManager()`
- [apps/social/tests/test_news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_news_stream.py:71): `manager = AlpacaNewsStreamManager()`

## `SocialPostSerializer - apps/social/serializers.py`

- Class: `SocialPostSerializer`
- Defined: [apps/social/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/serializers.py:6)
- Use case: DRF serializer: validates input and formats output JSON.
- Bases: `serializers.ModelSerializer`

### Direct Static References

- [apps/social/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/views.py:11): `from .serializers import SocialPostSerializer`
- [apps/social/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/views.py:20): `serializer_class = SocialPostSerializer`
- [apps/social/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/views.py:28): `serializer_class = SocialPostSerializer`

## `SocialPostSerializer.Meta - apps/social/serializers.py`

- Class: `SocialPostSerializer.Meta`
- Defined: [apps/social/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/serializers.py:17)
- Use case: Inner metadata class used by Django/DRF for model/serializer options.

### Direct Static References

- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:22): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:38): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:87): `class Meta:`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:30): `class Meta:`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:24): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:15): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:29): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:52): `class Meta:`
- More references omitted after first 8. Use Obsidian search for `Meta`.

## `TestFetcherMocks - apps/social/tests/test_fetcher_mocks.py`

- Class: `TestFetcherMocks`
- Defined: [apps/social/tests/test_fetcher_mocks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_fetcher_mocks.py:7)
- Use case: Project class. Check definition, bases, and references.

### Direct Static References

- No direct static references found. For views/serializers/models this can still be used by Django or DRF dynamically.

## `TickerPostListView - apps/social/views.py`

- Class: `TickerPostListView`
- Defined: [apps/social/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/views.py:19)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `generics.ListAPIView`

### Direct Static References

- [apps/social/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/urls.py:3): `from .views import SocialFeedView, TickerPostListView, TickerSentimentView, TrendingView`
- [apps/social/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/urls.py:6): `path("tickers/&lt;str:symbol&gt;/posts/", TickerPostListView.as_view(), name="ticker-posts"),`

## `SocialFeedView - apps/social/views.py`

- Class: `SocialFeedView`
- Defined: [apps/social/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/views.py:27)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `generics.ListAPIView`

### Direct Static References

- [apps/social/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/urls.py:3): `from .views import SocialFeedView, TickerPostListView, TickerSentimentView, TrendingView`
- [apps/social/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/urls.py:7): `path("social/feed/", SocialFeedView.as_view(), name="social-feed"),`

## `TrendingView - apps/social/views.py`

- Class: `TrendingView`
- Defined: [apps/social/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/views.py:88)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `APIView`

### Direct Static References

- [apps/social/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/urls.py:3): `from .views import SocialFeedView, TickerPostListView, TickerSentimentView, TrendingView`
- [apps/social/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/urls.py:8): `path("social/trending/", TrendingView.as_view(), name="social-trending"),`

## `TickerSentimentView - apps/social/views.py`

- Class: `TickerSentimentView`
- Defined: [apps/social/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/views.py:104)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `APIView`

### Direct Static References

- [apps/social/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/urls.py:3): `from .views import SocialFeedView, TickerPostListView, TickerSentimentView, TrendingView`
- [apps/social/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/urls.py:9): `path("tickers/&lt;str:symbol&gt;/social/sentiment/", TickerSentimentView.as_view(), name="ticker-social-sentiment"),`

# App: `strategies`

## `ConditionResult - apps/strategies/engine.py`

- Class: `ConditionResult`
- Defined: [apps/strategies/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/engine.py:31)
- Use case: Project class. Check definition, bases, and references.

### Direct Static References

- [apps/strategies/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/engine.py:144): `def evaluate_rule(rule: StrategyRule, context: dict[str, Any]) -&gt; tuple[bool, list[ConditionResult]]:`
- [apps/strategies/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/engine.py:170): `def _evaluate_condition(condition, context: dict[str, Any]) -&gt; ConditionResult:`
- [apps/strategies/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/engine.py:174): `return ConditionResult(`

## `StrategyRule - apps/strategies/models.py`

- Class: `StrategyRule`
- Defined: [apps/strategies/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/models.py:5)
- Use case: Django model: database-backed domain entity.
- Bases: `models.Model`

### Direct Static References

- [apps/strategies/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/engine.py:12): `from apps.strategies.models import StrategyExecution, StrategyRule`
- [apps/strategies/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/engine.py:53): `StrategyRule.objects`
- [apps/strategies/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/engine.py:144): `def evaluate_rule(rule: StrategyRule, context: dict[str, Any]) -&gt; tuple[bool, list[ConditionResult]]:`
- [apps/strategies/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/engine.py:160): `def execute_actions(rule: StrategyRule, context: dict[str, Any]) -&gt; list[str]:`
- [apps/strategies/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/migrations/0001_initial.py:19): `name="StrategyRule",`
- [apps/strategies/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/models.py:41): `rule = models.ForeignKey(StrategyRule, on_delete=models.CASCADE, related_name="conditions")`
- [apps/strategies/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/models.py:66): `rule = models.ForeignKey(StrategyRule, on_delete=models.CASCADE, related_name="actions")`
- [apps/strategies/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/models.py:79): `rule = models.ForeignKey(StrategyRule, on_delete=models.CASCADE, related_name="executions")`
- More references omitted after first 8. Use Obsidian search for `StrategyRule`.

## `RuleCondition - apps/strategies/models.py`

- Class: `RuleCondition`
- Defined: [apps/strategies/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/models.py:20)
- Use case: Django model: database-backed domain entity.
- Bases: `models.Model`

### Direct Static References

- [apps/strategies/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/migrations/0001_initial.py:72): `name="RuleCondition",`
- [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:5): `from .models import RuleAction, RuleCondition, StrategyExecution, StrategyRule`
- [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:19): `model = RuleCondition`
- [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:144): `RuleCondition.objects.create(rule=rule, **cond)`
- [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:164): `RuleCondition.objects.create(rule=instance, **cond)`
- [apps/strategies/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/tests/test_views.py:7): `from apps.strategies.models import RuleAction, RuleCondition, StrategyExecution, StrategyRule`
- [apps/strategies/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/tests/test_views.py:69): `RuleCondition.objects.create(rule=rule, field="signal", operator="eq", value="BUY", order=0)`
- [apps/strategies/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/tests/test_views.py:78): `RuleCondition.objects.create(rule=rule, field="signal", operator="eq", value="BUY", order=0)`
- More references omitted after first 8. Use Obsidian search for `RuleCondition`.

## `RuleCondition.Meta - apps/strategies/models.py`

- Class: `RuleCondition.Meta`
- Defined: [apps/strategies/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/models.py:50)
- Use case: Inner metadata class used by Django/DRF for model/serializer options.

### Direct Static References

- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:22): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:38): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:87): `class Meta:`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:30): `class Meta:`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:24): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:15): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:29): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:52): `class Meta:`
- More references omitted after first 8. Use Obsidian search for `Meta`.

## `RuleAction - apps/strategies/models.py`

- Class: `RuleAction`
- Defined: [apps/strategies/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/models.py:57)
- Use case: Django model: database-backed domain entity.
- Bases: `models.Model`

### Direct Static References

- [apps/strategies/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/migrations/0001_initial.py:138): `name="RuleAction",`
- [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:5): `from .models import RuleAction, RuleCondition, StrategyExecution, StrategyRule`
- [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:52): `model = RuleAction`
- [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:146): `RuleAction.objects.create(rule=rule, **action)`
- [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:169): `RuleAction.objects.create(rule=instance, **action)`
- [apps/strategies/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/tests/test_views.py:7): `from apps.strategies.models import RuleAction, RuleCondition, StrategyExecution, StrategyRule`
- [apps/strategies/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/tests/test_views.py:70): `RuleAction.objects.create(rule=rule, action_type="notify", config={}, order=0)`
- [apps/strategies/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/tests/test_views.py:79): `RuleAction.objects.create(rule=rule, action_type="notify", config={}, order=0)`
- More references omitted after first 8. Use Obsidian search for `RuleAction`.

## `RuleAction.Meta - apps/strategies/models.py`

- Class: `RuleAction.Meta`
- Defined: [apps/strategies/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/models.py:71)
- Use case: Inner metadata class used by Django/DRF for model/serializer options.

### Direct Static References

- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:22): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:38): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:87): `class Meta:`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:30): `class Meta:`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:24): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:15): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:29): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:52): `class Meta:`
- More references omitted after first 8. Use Obsidian search for `Meta`.

## `StrategyExecution - apps/strategies/models.py`

- Class: `StrategyExecution`
- Defined: [apps/strategies/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/models.py:78)
- Use case: Django model: database-backed domain entity.
- Bases: `models.Model`

### Direct Static References

- [apps/strategies/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/engine.py:12): `from apps.strategies.models import StrategyExecution, StrategyRule`
- [apps/strategies/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/engine.py:39): `def evaluate_strategies_for_event(event_type: str, payload: dict[str, Any]) -&gt; list[StrategyExecution]:`
- [apps/strategies/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/engine.py:60): `executions: list[StrategyExecution] = []`
- [apps/strategies/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/engine.py:65): `execution = StrategyExecution.objects.create(`
- [apps/strategies/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/engine.py:84): `execution = StrategyExecution.objects.create(`
- [apps/strategies/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/engine.py:237): `def recent_health(last_execution: StrategyExecution | None, active: bool) -&gt; str:`
- [apps/strategies/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/migrations/0001_initial.py:44): `name="StrategyExecution",`
- [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:5): `from .models import RuleAction, RuleCondition, StrategyExecution, StrategyRule`
- More references omitted after first 8. Use Obsidian search for `StrategyExecution`.

## `StrategyExecution.Meta - apps/strategies/models.py`

- Class: `StrategyExecution.Meta`
- Defined: [apps/strategies/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/models.py:87)
- Use case: Inner metadata class used by Django/DRF for model/serializer options.

### Direct Static References

- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:22): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:38): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:87): `class Meta:`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:30): `class Meta:`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:24): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:15): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:29): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:52): `class Meta:`
- More references omitted after first 8. Use Obsidian search for `Meta`.

## `RuleConditionSerializer - apps/strategies/serializers.py`

- Class: `RuleConditionSerializer`
- Defined: [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:17)
- Use case: DRF serializer: validates input and formats output JSON.
- Bases: `serializers.ModelSerializer`

### Direct Static References

- [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:62): `conditions = RuleConditionSerializer(many=True, required=False)`

## `RuleConditionSerializer.Meta - apps/strategies/serializers.py`

- Class: `RuleConditionSerializer.Meta`
- Defined: [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:18)
- Use case: Inner metadata class used by Django/DRF for model/serializer options.

### Direct Static References

- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:22): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:38): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:87): `class Meta:`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:30): `class Meta:`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:24): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:15): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:29): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:52): `class Meta:`
- More references omitted after first 8. Use Obsidian search for `Meta`.

## `RuleActionSerializer - apps/strategies/serializers.py`

- Class: `RuleActionSerializer`
- Defined: [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:50)
- Use case: DRF serializer: validates input and formats output JSON.
- Bases: `serializers.ModelSerializer`

### Direct Static References

- [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:63): `actions = RuleActionSerializer(many=True, required=False)`

## `RuleActionSerializer.Meta - apps/strategies/serializers.py`

- Class: `RuleActionSerializer.Meta`
- Defined: [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:51)
- Use case: Inner metadata class used by Django/DRF for model/serializer options.

### Direct Static References

- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:22): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:38): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:87): `class Meta:`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:30): `class Meta:`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:24): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:15): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:29): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:52): `class Meta:`
- More references omitted after first 8. Use Obsidian search for `Meta`.

## `StrategyRuleSerializer - apps/strategies/serializers.py`

- Class: `StrategyRuleSerializer`
- Defined: [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:61)
- Use case: DRF serializer: validates input and formats output JSON.
- Bases: `serializers.ModelSerializer`

### Direct Static References

- [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:6): `from .serializers import StrategyExecutionSerializer, StrategyRuleSerializer`
- [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:10): `serializer_class = StrategyRuleSerializer`
- [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:25): `serializer_class = StrategyRuleSerializer`
- [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:49): `return Response(StrategyRuleSerializer(rule).data)`

## `StrategyRuleSerializer.Meta - apps/strategies/serializers.py`

- Class: `StrategyRuleSerializer.Meta`
- Defined: [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:76)
- Use case: Inner metadata class used by Django/DRF for model/serializer options.

### Direct Static References

- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:22): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:38): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:87): `class Meta:`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:30): `class Meta:`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:24): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:15): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:29): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:52): `class Meta:`
- More references omitted after first 8. Use Obsidian search for `Meta`.

## `StrategyExecutionSerializer - apps/strategies/serializers.py`

- Class: `StrategyExecutionSerializer`
- Defined: [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:174)
- Use case: DRF serializer: validates input and formats output JSON.
- Bases: `serializers.ModelSerializer`

### Direct Static References

- [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:6): `from .serializers import StrategyExecutionSerializer, StrategyRuleSerializer`
- [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:53): `serializer_class = StrategyExecutionSerializer`

## `StrategyExecutionSerializer.Meta - apps/strategies/serializers.py`

- Class: `StrategyExecutionSerializer.Meta`
- Defined: [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:175)
- Use case: Inner metadata class used by Django/DRF for model/serializer options.

### Direct Static References

- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:22): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:38): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:87): `class Meta:`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:30): `class Meta:`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:24): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:15): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:29): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:52): `class Meta:`
- More references omitted after first 8. Use Obsidian search for `Meta`.

## `TestStrategyCRUD - apps/strategies/tests/test_views.py`

- Class: `TestStrategyCRUD`
- Defined: [apps/strategies/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/tests/test_views.py:39)
- Use case: DRF/API view: handles HTTP requests.

### Direct Static References

- No direct static references found. For views/serializers/models this can still be used by Django or DRF dynamically.

## `StrategyListCreateView - apps/strategies/views.py`

- Class: `StrategyListCreateView`
- Defined: [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:9)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `generics.ListCreateAPIView`

### Direct Static References

- [apps/strategies/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/urls.py:6): `StrategyListCreateView,`
- [apps/strategies/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/urls.py:11): `path("", StrategyListCreateView.as_view(), name="strategy-list"),`

## `StrategyDetailView - apps/strategies/views.py`

- Class: `StrategyDetailView`
- Defined: [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:24)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `generics.RetrieveUpdateDestroyAPIView`

### Direct Static References

- [apps/strategies/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/urls.py:4): `StrategyDetailView,`
- [apps/strategies/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/urls.py:12): `path("&lt;int:pk&gt;/", StrategyDetailView.as_view(), name="strategy-detail"),`

## `StrategyToggleView - apps/strategies/views.py`

- Class: `StrategyToggleView`
- Defined: [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:35)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `APIView`

### Direct Static References

- [apps/strategies/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/urls.py:7): `StrategyToggleView,`
- [apps/strategies/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/urls.py:13): `path("&lt;int:pk&gt;/toggle/", StrategyToggleView.as_view(), name="strategy-toggle"),`

## `StrategyExecutionListView - apps/strategies/views.py`

- Class: `StrategyExecutionListView`
- Defined: [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:52)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `generics.ListAPIView`

### Direct Static References

- [apps/strategies/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/urls.py:5): `StrategyExecutionListView,`
- [apps/strategies/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/urls.py:14): `path("&lt;int:pk&gt;/executions/", StrategyExecutionListView.as_view(), name="strategy-executions"),`

# App: `tickers`

## `TickerAdmin - apps/tickers/admin.py`

- Class: `TickerAdmin`
- Defined: [apps/tickers/admin.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/admin.py:7)
- Use case: Django admin configuration class.
- Bases: `admin.ModelAdmin`

### Direct Static References

- No direct static references found. For views/serializers/models this can still be used by Django or DRF dynamically.

## `WatchlistAdmin - apps/tickers/admin.py`

- Class: `WatchlistAdmin`
- Defined: [apps/tickers/admin.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/admin.py:14)
- Use case: Django admin configuration class.
- Bases: `admin.ModelAdmin`

### Direct Static References

- No direct static references found. For views/serializers/models this can still be used by Django or DRF dynamically.

## `Ticker - apps/tickers/models.py`

- Class: `Ticker`
- Defined: [apps/tickers/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/models.py:5)
- Use case: Django model: database-backed domain entity.
- Bases: `models.Model`

### Direct Static References

- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:8): `from apps.tickers.models import Ticker, Watchlist`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:23): `ticker = Ticker.objects.create(symbol="AAPL", name="Apple")`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:64): `ticker = Ticker.objects.create(symbol="MSFT", name="Microsoft")`
- [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:113): `from apps.tickers.models import Ticker`
- [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:118): `"total_tickers": Ticker.objects.count(),`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:4): `from apps.tickers.models import Ticker`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:15): `ticker = models.ForeignKey(Ticker, on_delete=models.CASCADE)`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:13): `from apps.tickers.models import Ticker`
- More references omitted after first 8. Use Obsidian search for `Ticker`.

## `Watchlist - apps/tickers/models.py`

- Class: `Watchlist`
- Defined: [apps/tickers/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/models.py:15)
- Use case: Django model: database-backed domain entity.
- Bases: `models.Model`

### Direct Static References

- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:8): `from apps.tickers.models import Ticker, Watchlist`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:24): `Watchlist.objects.create(user=user, ticker=ticker)`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:65): `Watchlist.objects.create(user=user, ticker=ticker)`
- [apps/export/tests/test_global_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/tests/test_global_export.py:5): `from apps.tickers.models import Watchlist`
- [apps/export/tests/test_global_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/tests/test_global_export.py:11): `Watchlist.objects.create(user=user, ticker=ticker)`
- [apps/export/tests/test_global_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/tests/test_global_export.py:25): `Watchlist.objects.create(user=user, ticker=ticker)`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:22): `from apps.tickers.models import Ticker, Watchlist`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:165): `watchlist_tickers = Watchlist.objects.filter(`
- More references omitted after first 8. Use Obsidian search for `Watchlist`.

## `Watchlist.Meta - apps/tickers/models.py`

- Class: `Watchlist.Meta`
- Defined: [apps/tickers/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/models.py:22)
- Use case: Inner metadata class used by Django/DRF for model/serializer options.

### Direct Static References

- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:22): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:38): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:87): `class Meta:`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:30): `class Meta:`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:24): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:15): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:29): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:52): `class Meta:`
- More references omitted after first 8. Use Obsidian search for `Meta`.

## `TickerSerializer - apps/tickers/serializers.py`

- Class: `TickerSerializer`
- Defined: [apps/tickers/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/serializers.py:6)
- Use case: DRF serializer: validates input and formats output JSON.
- Bases: `serializers.ModelSerializer`

### Direct Static References

- [apps/tickers/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/views.py:8): `from .serializers import TickerSerializer, WatchlistSerializer`
- [apps/tickers/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/views.py:13): `serializer_class = TickerSerializer`
- [apps/tickers/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/views.py:20): `serializer_class = TickerSerializer`

## `TickerSerializer.Meta - apps/tickers/serializers.py`

- Class: `TickerSerializer.Meta`
- Defined: [apps/tickers/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/serializers.py:7)
- Use case: Inner metadata class used by Django/DRF for model/serializer options.

### Direct Static References

- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:22): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:38): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:87): `class Meta:`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:30): `class Meta:`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:24): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:15): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:29): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:52): `class Meta:`
- More references omitted after first 8. Use Obsidian search for `Meta`.

## `WatchlistSerializer - apps/tickers/serializers.py`

- Class: `WatchlistSerializer`
- Defined: [apps/tickers/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/serializers.py:13)
- Use case: DRF serializer: validates input and formats output JSON.
- Bases: `serializers.ModelSerializer`

### Direct Static References

- [apps/tickers/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/views.py:8): `from .serializers import TickerSerializer, WatchlistSerializer`
- [apps/tickers/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/views.py:27): `return Response(WatchlistSerializer(items, many=True).data)`
- [apps/tickers/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/views.py:38): `return Response(WatchlistSerializer(item).data, status=status.HTTP_201_CREATED)`

## `WatchlistSerializer.Meta - apps/tickers/serializers.py`

- Class: `WatchlistSerializer.Meta`
- Defined: [apps/tickers/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/serializers.py:17)
- Use case: Inner metadata class used by Django/DRF for model/serializer options.

### Direct Static References

- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:22): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:38): `class Meta:`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:87): `class Meta:`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:30): `class Meta:`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:24): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:15): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:29): `class Meta:`
- [apps/intelligence/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/models.py:52): `class Meta:`
- More references omitted after first 8. Use Obsidian search for `Meta`.

## `TestWatchlist - apps/tickers/tests/test_watchlist.py`

- Class: `TestWatchlist`
- Defined: [apps/tickers/tests/test_watchlist.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/tests/test_watchlist.py:30)
- Use case: Project class. Check definition, bases, and references.

### Direct Static References

- No direct static references found. For views/serializers/models this can still be used by Django or DRF dynamically.

## `TickerListCreateView - apps/tickers/views.py`

- Class: `TickerListCreateView`
- Defined: [apps/tickers/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/views.py:11)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `generics.ListCreateAPIView`

### Direct Static References

- [apps/tickers/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/urls.py:5): `TickerListCreateView,`
- [apps/tickers/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/urls.py:12): `path("tickers/", TickerListCreateView.as_view(), name="ticker-list"),`

## `TickerDetailView - apps/tickers/views.py`

- Class: `TickerDetailView`
- Defined: [apps/tickers/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/views.py:18)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `generics.RetrieveDestroyAPIView`

### Direct Static References

- [apps/tickers/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/urls.py:4): `TickerDetailView,`
- [apps/tickers/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/urls.py:14): `path("tickers/&lt;str:symbol&gt;/", TickerDetailView.as_view(), name="ticker-detail"),`

## `WatchlistListCreateView - apps/tickers/views.py`

- Class: `WatchlistListCreateView`
- Defined: [apps/tickers/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/views.py:24)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `APIView`

### Direct Static References

- [apps/tickers/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/urls.py:8): `WatchlistListCreateView,`
- [apps/tickers/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/urls.py:15): `path("watchlist/", WatchlistListCreateView.as_view(), name="watchlist-list"),`

## `TickerMoodView - apps/tickers/views.py`

- Class: `TickerMoodView`
- Defined: [apps/tickers/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/views.py:41)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `APIView`

### Direct Static References

- [apps/tickers/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/urls.py:6): `TickerMoodView,`
- [apps/tickers/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/urls.py:13): `path("tickers/&lt;str:symbol&gt;/mood/", TickerMoodView.as_view(), name="ticker-mood"),`

## `WatchlistDeleteView - apps/tickers/views.py`

- Class: `WatchlistDeleteView`
- Defined: [apps/tickers/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/views.py:61)
- Use case: DRF/API view: handles HTTP requests.
- Bases: `APIView`

### Direct Static References

- [apps/tickers/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/urls.py:7): `WatchlistDeleteView,`
- [apps/tickers/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/urls.py:16): `path("watchlist/&lt;str:symbol&gt;/", WatchlistDeleteView.as_view(), name="watchlist-delete"),`

