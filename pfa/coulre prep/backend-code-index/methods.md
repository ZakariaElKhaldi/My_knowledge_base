# Methods

Total: 355

## `CrowdSignalAccountAdapter.add_message`

- Kind: `method`
- Defined: [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:14)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `CrowdSignalAccountAdapter`
- Signature args: `self, request, level, message_template, message_context, extra_tags, message`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `CrowdSignalSocialAdapter.save_user`

- Kind: `method`
- Defined: [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:20)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `CrowdSignalSocialAdapter`
- Signature args: `self, request, sociallogin, form`

### Static Usages

- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:21): `user = super().save_user(request, sociallogin, form)`

## `APIKeyAuthentication.authenticate`

- Kind: `method`
- Defined: [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:17)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `APIKeyAuthentication`
- Signature args: `self, request`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `APIKeyAuthentication._extract_key`

- Kind: `method`
- Defined: [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:38)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `APIKeyAuthentication`
- Signature args: `self, request`

### Static Usages

- [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:18): `key = self._extract_key(request)`

## `APIKeyAuthentication.authenticate_header`

- Kind: `method`
- Defined: [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:52)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `APIKeyAuthentication`
- Signature args: `self, request`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `CustomUser.__str__`

- Kind: `method`
- Defined: [apps/accounts/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/models.py:18)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `CustomUser`
- Signature args: `self`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `APIKey.__str__`

- Kind: `method`
- Defined: [apps/accounts/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/models.py:42)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `APIKey`
- Signature args: `self`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `UserPreference.__str__`

- Kind: `method`
- Defined: [apps/accounts/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/models.py:62)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `UserPreference`
- Signature args: `self`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `IsAdmin.has_permission`

- Kind: `method`
- Defined: [apps/accounts/permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/permissions.py:10)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `IsAdmin`
- Signature args: `self, request, view`

### Static Usages

- [apps/accounts/permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/permissions.py:17): `def has_permission(self, request, view):`
- [apps/accounts/permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/permissions.py:24): `def has_permission(self, request, view):`
- [apps/accounts/permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/permissions.py:41): `def has_permission(self, request, view):`
- [apps/accounts/permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/permissions.py:53): `def has_permission(self, request, view):`
- [apps/accounts/permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/permissions.py:70): `def has_permission(self, request, view):`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:40): `assert self.perm.has_permission(self._req_for(user), None) is True`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:46): `assert self.perm.has_permission(self._req_for(user), None) is False`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:52): `assert self.perm.has_permission(self._req_for(user), None) is False`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:57): `assert self.perm.has_permission(self._req_for(AnonymousUser()), None) is False`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:77): `assert self.perm.has_permission(self._req_for(user), None) is True`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:83): `assert self.perm.has_permission(self._req_for(user), None) is True`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:89): `assert self.perm.has_permission(self._req_for(user), None) is False`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:94): `assert self.perm.has_permission(self._req_for(AnonymousUser()), None) is False`

## `IsAnalyst.has_permission`

- Kind: `method`
- Defined: [apps/accounts/permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/permissions.py:17)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `IsAnalyst`
- Signature args: `self, request, view`

### Static Usages

- [apps/accounts/permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/permissions.py:10): `def has_permission(self, request, view):`
- [apps/accounts/permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/permissions.py:24): `def has_permission(self, request, view):`
- [apps/accounts/permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/permissions.py:41): `def has_permission(self, request, view):`
- [apps/accounts/permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/permissions.py:53): `def has_permission(self, request, view):`
- [apps/accounts/permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/permissions.py:70): `def has_permission(self, request, view):`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:40): `assert self.perm.has_permission(self._req_for(user), None) is True`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:46): `assert self.perm.has_permission(self._req_for(user), None) is False`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:52): `assert self.perm.has_permission(self._req_for(user), None) is False`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:57): `assert self.perm.has_permission(self._req_for(AnonymousUser()), None) is False`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:77): `assert self.perm.has_permission(self._req_for(user), None) is True`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:83): `assert self.perm.has_permission(self._req_for(user), None) is True`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:89): `assert self.perm.has_permission(self._req_for(user), None) is False`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:94): `assert self.perm.has_permission(self._req_for(AnonymousUser()), None) is False`

## `IsAnalystOrAdmin.has_permission`

- Kind: `method`
- Defined: [apps/accounts/permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/permissions.py:24)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `IsAnalystOrAdmin`
- Signature args: `self, request, view`

### Static Usages

- [apps/accounts/permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/permissions.py:10): `def has_permission(self, request, view):`
- [apps/accounts/permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/permissions.py:17): `def has_permission(self, request, view):`
- [apps/accounts/permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/permissions.py:41): `def has_permission(self, request, view):`
- [apps/accounts/permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/permissions.py:53): `def has_permission(self, request, view):`
- [apps/accounts/permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/permissions.py:70): `def has_permission(self, request, view):`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:40): `assert self.perm.has_permission(self._req_for(user), None) is True`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:46): `assert self.perm.has_permission(self._req_for(user), None) is False`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:52): `assert self.perm.has_permission(self._req_for(user), None) is False`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:57): `assert self.perm.has_permission(self._req_for(AnonymousUser()), None) is False`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:77): `assert self.perm.has_permission(self._req_for(user), None) is True`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:83): `assert self.perm.has_permission(self._req_for(user), None) is True`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:89): `assert self.perm.has_permission(self._req_for(user), None) is False`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:94): `assert self.perm.has_permission(self._req_for(AnonymousUser()), None) is False`

## `HasPermission.__init__`

- Kind: `method`
- Defined: [apps/accounts/permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/permissions.py:38)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `HasPermission`
- Signature args: `self, required_scope`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `HasPermission.has_permission`

- Kind: `method`
- Defined: [apps/accounts/permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/permissions.py:41)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `HasPermission`
- Signature args: `self, request, view`

### Static Usages

- [apps/accounts/permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/permissions.py:10): `def has_permission(self, request, view):`
- [apps/accounts/permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/permissions.py:17): `def has_permission(self, request, view):`
- [apps/accounts/permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/permissions.py:24): `def has_permission(self, request, view):`
- [apps/accounts/permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/permissions.py:53): `def has_permission(self, request, view):`
- [apps/accounts/permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/permissions.py:70): `def has_permission(self, request, view):`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:40): `assert self.perm.has_permission(self._req_for(user), None) is True`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:46): `assert self.perm.has_permission(self._req_for(user), None) is False`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:52): `assert self.perm.has_permission(self._req_for(user), None) is False`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:57): `assert self.perm.has_permission(self._req_for(AnonymousUser()), None) is False`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:77): `assert self.perm.has_permission(self._req_for(user), None) is True`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:83): `assert self.perm.has_permission(self._req_for(user), None) is True`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:89): `assert self.perm.has_permission(self._req_for(user), None) is False`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:94): `assert self.perm.has_permission(self._req_for(AnonymousUser()), None) is False`

## `ScopedAPIKeyPermission.has_permission`

- Kind: `method`
- Defined: [apps/accounts/permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/permissions.py:53)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `ScopedAPIKeyPermission`
- Signature args: `self, request, view`

### Static Usages

- [apps/accounts/permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/permissions.py:10): `def has_permission(self, request, view):`
- [apps/accounts/permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/permissions.py:17): `def has_permission(self, request, view):`
- [apps/accounts/permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/permissions.py:24): `def has_permission(self, request, view):`
- [apps/accounts/permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/permissions.py:41): `def has_permission(self, request, view):`
- [apps/accounts/permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/permissions.py:70): `def has_permission(self, request, view):`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:40): `assert self.perm.has_permission(self._req_for(user), None) is True`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:46): `assert self.perm.has_permission(self._req_for(user), None) is False`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:52): `assert self.perm.has_permission(self._req_for(user), None) is False`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:57): `assert self.perm.has_permission(self._req_for(AnonymousUser()), None) is False`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:77): `assert self.perm.has_permission(self._req_for(user), None) is True`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:83): `assert self.perm.has_permission(self._req_for(user), None) is True`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:89): `assert self.perm.has_permission(self._req_for(user), None) is False`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:94): `assert self.perm.has_permission(self._req_for(AnonymousUser()), None) is False`

## `ScopedUserPermission.has_permission`

- Kind: `method`
- Defined: [apps/accounts/permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/permissions.py:70)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `ScopedUserPermission`
- Signature args: `self, request, view`

### Static Usages

- [apps/accounts/permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/permissions.py:10): `def has_permission(self, request, view):`
- [apps/accounts/permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/permissions.py:17): `def has_permission(self, request, view):`
- [apps/accounts/permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/permissions.py:24): `def has_permission(self, request, view):`
- [apps/accounts/permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/permissions.py:41): `def has_permission(self, request, view):`
- [apps/accounts/permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/permissions.py:53): `def has_permission(self, request, view):`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:40): `assert self.perm.has_permission(self._req_for(user), None) is True`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:46): `assert self.perm.has_permission(self._req_for(user), None) is False`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:52): `assert self.perm.has_permission(self._req_for(user), None) is False`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:57): `assert self.perm.has_permission(self._req_for(AnonymousUser()), None) is False`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:77): `assert self.perm.has_permission(self._req_for(user), None) is True`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:83): `assert self.perm.has_permission(self._req_for(user), None) is True`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:89): `assert self.perm.has_permission(self._req_for(user), None) is False`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:94): `assert self.perm.has_permission(self._req_for(AnonymousUser()), None) is False`

## `PasswordResetSerializer.get_email_options`

- Kind: `method`
- Defined: [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:17)
- Use case: Getter/helper function used to fetch or derive data.
- Parent class/context: `PasswordResetSerializer`
- Signature args: `self`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `CrowdSignalRegisterSerializer.get_cleaned_data`

- Kind: `method`
- Defined: [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:57)
- Use case: Getter/helper function used to fetch or derive data.
- Parent class/context: `CrowdSignalRegisterSerializer`
- Signature args: `self`

### Static Usages

- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:58): `data = super().get_cleaned_data()`

## `CrowdSignalRegisterSerializer.validate_email`

- Kind: `method`
- Defined: [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:64)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `CrowdSignalRegisterSerializer`
- Signature args: `self, email`
- Docstring: Ensure email is unique (case-insensitive) and provide a friendly validation error rather than raising an IntegrityError during save.

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `CrowdSignalRegisterSerializer.save`

- Kind: `method`
- Defined: [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:73)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `CrowdSignalRegisterSerializer`
- Signature args: `self, request`

### Static Usages

- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:23): `user.save(update_fields=["role"])`
- [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:35): `api_key.save(update_fields=["last_used_at"])`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:67): `validation error rather than raising an IntegrityError during save.`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:75): `user = super().save(request)`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:82): `user.save(update_fields=["username"])`
- [apps/accounts/tests/test_user_profile.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_profile.py:11): `user.save(update_fields=["first_name", "last_name"])`
- [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:139): `serializer.save()`
- [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:182): `key.save(update_fields=["is_active"])`
- [apps/intelligence/tasks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tasks.py:52): `log.save(update_fields=["status", "completed_at"])`
- [apps/intelligence/tasks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tasks.py:59): `log.save(update_fields=["status", "completed_at"])`
- [apps/intelligence/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/views.py:41): `flag.save(update_fields=["reviewed"])`
- [apps/market/alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/alpaca_stream.py:127): `snapshot.save(update_fields=["price", "high_price", "low_price", "volume"])`
- [apps/portfolio/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/views.py:128): `position.save()`
- [apps/portfolio/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/views.py:131): `portfolio.save(update_fields=["cash"])`
- [apps/portfolio/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/views.py:207): `position.save(update_fields=["quantity"])`
- [apps/portfolio/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/views.py:210): `portfolio.save(update_fields=["cash"])`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:158): `alert.save(update_fields=["resolved"])`
- [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:156): `instance.save()`
- [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:21): `serializer.save(user=self.request.user)`
- [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:48): `rule.save(update_fields=["is_active"])`
- ... 21 shown references truncated to first 20 matches

## `TestAnalystRole.test_role_field_choices_include_analyst`

- Kind: `method`
- Defined: [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:11)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestAnalystRole`
- Signature args: `self`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestAnalystRole.test_create_user_with_analyst_role`

- Kind: `method`
- Defined: [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:16)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestAnalystRole`
- Signature args: `self`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestIsAnalystPermission.setup_method`

- Kind: `method`
- Defined: [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:25)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestIsAnalystPermission`
- Signature args: `self`

### Static Usages

- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:62): `def setup_method(self):`

## `TestIsAnalystPermission._req_for`

- Kind: `method`
- Defined: [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:31)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestIsAnalystPermission`
- Signature args: `self, user`

### Static Usages

- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:40): `assert self.perm.has_permission(self._req_for(user), None) is True`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:46): `assert self.perm.has_permission(self._req_for(user), None) is False`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:52): `assert self.perm.has_permission(self._req_for(user), None) is False`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:57): `assert self.perm.has_permission(self._req_for(AnonymousUser()), None) is False`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:68): `def _req_for(self, user):`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:77): `assert self.perm.has_permission(self._req_for(user), None) is True`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:83): `assert self.perm.has_permission(self._req_for(user), None) is True`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:89): `assert self.perm.has_permission(self._req_for(user), None) is False`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:94): `assert self.perm.has_permission(self._req_for(AnonymousUser()), None) is False`

## `TestIsAnalystPermission.test_grants_analyst_role`

- Kind: `method`
- Defined: [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:36)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestIsAnalystPermission`
- Signature args: `self`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestIsAnalystPermission.test_denies_user_role`

- Kind: `method`
- Defined: [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:42)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestIsAnalystPermission`
- Signature args: `self`

### Static Usages

- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:85): `def test_denies_user_role(self):`

## `TestIsAnalystPermission.test_denies_admin_role`

- Kind: `method`
- Defined: [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:48)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestIsAnalystPermission`
- Signature args: `self`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestIsAnalystPermission.test_denies_unauthenticated`

- Kind: `method`
- Defined: [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:54)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestIsAnalystPermission`
- Signature args: `self`

### Static Usages

- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:91): `def test_denies_unauthenticated(self):`

## `TestIsAnalystOrAdminPermission.setup_method`

- Kind: `method`
- Defined: [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:62)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestIsAnalystOrAdminPermission`
- Signature args: `self`

### Static Usages

- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:25): `def setup_method(self):`

## `TestIsAnalystOrAdminPermission._req_for`

- Kind: `method`
- Defined: [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:68)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestIsAnalystOrAdminPermission`
- Signature args: `self, user`

### Static Usages

- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:31): `def _req_for(self, user):`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:40): `assert self.perm.has_permission(self._req_for(user), None) is True`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:46): `assert self.perm.has_permission(self._req_for(user), None) is False`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:52): `assert self.perm.has_permission(self._req_for(user), None) is False`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:57): `assert self.perm.has_permission(self._req_for(AnonymousUser()), None) is False`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:77): `assert self.perm.has_permission(self._req_for(user), None) is True`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:83): `assert self.perm.has_permission(self._req_for(user), None) is True`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:89): `assert self.perm.has_permission(self._req_for(user), None) is False`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:94): `assert self.perm.has_permission(self._req_for(AnonymousUser()), None) is False`

## `TestIsAnalystOrAdminPermission.test_grants_analyst`

- Kind: `method`
- Defined: [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:73)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestIsAnalystOrAdminPermission`
- Signature args: `self`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestIsAnalystOrAdminPermission.test_grants_admin`

- Kind: `method`
- Defined: [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:79)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestIsAnalystOrAdminPermission`
- Signature args: `self`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestIsAnalystOrAdminPermission.test_denies_user_role`

- Kind: `method`
- Defined: [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:85)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestIsAnalystOrAdminPermission`
- Signature args: `self`

### Static Usages

- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:42): `def test_denies_user_role(self):`

## `TestIsAnalystOrAdminPermission.test_denies_unauthenticated`

- Kind: `method`
- Defined: [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:91)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestIsAnalystOrAdminPermission`
- Signature args: `self`

### Static Usages

- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:54): `def test_denies_unauthenticated(self):`

## `TestCustomUser.test_create_user`

- Kind: `method`
- Defined: [apps/accounts/tests/test_models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_models.py:7)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestCustomUser`
- Signature args: `self`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestCustomUser.test_username_field_is_email`

- Kind: `method`
- Defined: [apps/accounts/tests/test_models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_models.py:15)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestCustomUser`
- Signature args: `self`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestCustomUser.test_default_role_is_user`

- Kind: `method`
- Defined: [apps/accounts/tests/test_models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_models.py:18)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestCustomUser`
- Signature args: `self`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestCustomUser.test_admin_role`

- Kind: `method`
- Defined: [apps/accounts/tests/test_models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_models.py:24)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestCustomUser`
- Signature args: `self`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestAPIKey.test_create_api_key`

- Kind: `method`
- Defined: [apps/accounts/tests/test_models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_models.py:33)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestAPIKey`
- Signature args: `self`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestPasswordEndpointsRouting.test_password_change_url_resolves`

- Kind: `method`
- Defined: [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:9)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestPasswordEndpointsRouting`
- Signature args: `self, auth_client`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestPasswordEndpointsRouting.test_password_reset_url_resolves`

- Kind: `method`
- Defined: [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:13)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestPasswordEndpointsRouting`
- Signature args: `self`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestPasswordEndpointsRouting.test_password_reset_email_uses_frontend_confirm_url`

- Kind: `method`
- Defined: [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:19)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestPasswordEndpointsRouting`
- Signature args: `self, settings, user`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestPasswordEndpointsRouting.test_password_reset_confirm_url_resolves`

- Kind: `method`
- Defined: [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:35)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestPasswordEndpointsRouting`
- Signature args: `self`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestPermissions.test_authenticated_user_can_access_protected_endpoint`

- Kind: `method`
- Defined: [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:10)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestPermissions`
- Signature args: `self`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestPermissions.test_unauthenticated_user_rejected`

- Kind: `method`
- Defined: [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:20)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestPermissions`
- Signature args: `self`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestPermissions.test_regular_user_cannot_resolve_alerts`

- Kind: `method`
- Defined: [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:25)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestPermissions`
- Signature args: `self`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestPermissions.test_admin_can_access_audit`

- Kind: `method`
- Defined: [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:35)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestPermissions`
- Signature args: `self`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestPermissions.test_regular_user_cannot_access_audit`

- Kind: `method`
- Defined: [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:45)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestPermissions`
- Signature args: `self`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestPermissions.test_jwt_refresh_works`

- Kind: `method`
- Defined: [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:55)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestPermissions`
- Signature args: `self`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestUserPreferenceModel.test_default_values`

- Kind: `method`
- Defined: [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:8)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestUserPreferenceModel`
- Signature args: `self`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestUserPreferenceModel.test_one_to_one_with_user`

- Kind: `method`
- Defined: [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:19)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestUserPreferenceModel`
- Signature args: `self`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestUserPreferenceEndpoint.test_anon_get_returns_401`

- Kind: `method`
- Defined: [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:32)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestUserPreferenceEndpoint`
- Signature args: `self`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestUserPreferenceEndpoint.test_auth_get_autocreates_default_row`

- Kind: `method`
- Defined: [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:37)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestUserPreferenceEndpoint`
- Signature args: `self, auth_client, user`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestUserPreferenceEndpoint.test_patch_updates_fields`

- Kind: `method`
- Defined: [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:49)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestUserPreferenceEndpoint`
- Signature args: `self, auth_client, user`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestUserPreferenceEndpoint.test_patch_invalid_theme_returns_400`

- Kind: `method`
- Defined: [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:58)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestUserPreferenceEndpoint`
- Signature args: `self, auth_client, user`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestUserPreferenceEndpoint.test_patch_invalid_digest_returns_400`

- Kind: `method`
- Defined: [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:64)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestUserPreferenceEndpoint`
- Signature args: `self, auth_client, user`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestUserProfileEndpoint.test_get_includes_profile_name_fields`

- Kind: `method`
- Defined: [apps/accounts/tests/test_user_profile.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_profile.py:8)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestUserProfileEndpoint`
- Signature args: `self, auth_client, user`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestUserProfileEndpoint.test_patch_updates_profile_name_fields`

- Kind: `method`
- Defined: [apps/accounts/tests/test_user_profile.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_profile.py:19)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestUserProfileEndpoint`
- Signature args: `self, auth_client, user`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `GitHubLogin.callback_url`

- Kind: `method`
- Defined: [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:34)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `GitHubLogin`
- Signature args: `self`
- Decorators: `property`

### Static Usages

- [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:44): `def callback_url(self):`
- [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:56): `callback_url = f"{settings.FRONTEND_URL}/auth/callback/google"`
- [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:63): `f"in Google Cloud Console: {callback_url}"`
- [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:70): `"redirect_uri": callback_url,`
- [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:85): `callback_url = f"{settings.FRONTEND_URL}/auth/callback/github"`
- [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:88): `"redirect_uri": callback_url,`

## `GoogleLogin.callback_url`

- Kind: `method`
- Defined: [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:44)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `GoogleLogin`
- Signature args: `self`
- Decorators: `property`

### Static Usages

- [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:34): `def callback_url(self):`
- [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:56): `callback_url = f"{settings.FRONTEND_URL}/auth/callback/google"`
- [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:63): `f"in Google Cloud Console: {callback_url}"`
- [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:70): `"redirect_uri": callback_url,`
- [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:85): `callback_url = f"{settings.FRONTEND_URL}/auth/callback/github"`
- [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:88): `"redirect_uri": callback_url,`

## `GoogleOAuthRedirectView.get`

- Kind: `method`
- Defined: [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:53)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `GoogleOAuthRedirectView`
- Signature args: `self, request`
- Endpoint routes: `token/refresh/`

### Static Usages

- [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:47): `x_api_key = request.META.get("HTTP_X_API_KEY")`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:36): `('groups', models.ManyToManyField(blank=True, help_text='The groups this user belongs to. A user will get all permissions granted to each of their groups.', related_name='user_set', related_query_name='user', to='auth.gr`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:59): `email = data.get("email", "")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:32): `resp = auth_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:38): `resp = admin_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:49): `resp = admin_client.get("/api/auth/admin/users/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:32): `request = self.factory.get("/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:69): `request = self.factory.get("/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:16): `db_key = APIKey.objects.get(id=body["id"])`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:30): `list_resp = auth_client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:36): `assert APIKey.objects.get(id=key_id).is_active is False`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:53): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:70): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:87): `resp = client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:31): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:50): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:17): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:22): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:42): `resp = client.get("/api/audit/decisions/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:52): `resp = client.get("/api/audit/decisions/")`
- ... 21 shown references truncated to first 20 matches

## `GitHubOAuthRedirectView.get`

- Kind: `method`
- Defined: [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:83)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `GitHubOAuthRedirectView`
- Signature args: `self, request`
- Endpoint routes: `token/refresh/`

### Static Usages

- [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:47): `x_api_key = request.META.get("HTTP_X_API_KEY")`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:36): `('groups', models.ManyToManyField(blank=True, help_text='The groups this user belongs to. A user will get all permissions granted to each of their groups.', related_name='user_set', related_query_name='user', to='auth.gr`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:59): `email = data.get("email", "")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:32): `resp = auth_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:38): `resp = admin_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:49): `resp = admin_client.get("/api/auth/admin/users/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:32): `request = self.factory.get("/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:69): `request = self.factory.get("/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:16): `db_key = APIKey.objects.get(id=body["id"])`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:30): `list_resp = auth_client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:36): `assert APIKey.objects.get(id=key_id).is_active is False`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:53): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:70): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:87): `resp = client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:31): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:50): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:17): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:22): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:42): `resp = client.get("/api/audit/decisions/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:52): `resp = client.get("/api/audit/decisions/")`
- ... 21 shown references truncated to first 20 matches

## `AdminStatsView.get`

- Kind: `method`
- Defined: [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:110)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `AdminStatsView`
- Signature args: `self, request`
- Endpoint routes: `token/refresh/`

### Static Usages

- [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:47): `x_api_key = request.META.get("HTTP_X_API_KEY")`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:36): `('groups', models.ManyToManyField(blank=True, help_text='The groups this user belongs to. A user will get all permissions granted to each of their groups.', related_name='user_set', related_query_name='user', to='auth.gr`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:59): `email = data.get("email", "")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:32): `resp = auth_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:38): `resp = admin_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:49): `resp = admin_client.get("/api/auth/admin/users/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:32): `request = self.factory.get("/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:69): `request = self.factory.get("/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:16): `db_key = APIKey.objects.get(id=body["id"])`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:30): `list_resp = auth_client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:36): `assert APIKey.objects.get(id=key_id).is_active is False`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:53): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:70): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:87): `resp = client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:31): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:50): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:17): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:22): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:42): `resp = client.get("/api/audit/decisions/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:52): `resp = client.get("/api/audit/decisions/")`
- ... 21 shown references truncated to first 20 matches

## `UserPreferenceView.get`

- Kind: `method`
- Defined: [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:130)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `UserPreferenceView`
- Signature args: `self, request`
- Endpoint routes: `token/refresh/`

### Static Usages

- [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:47): `x_api_key = request.META.get("HTTP_X_API_KEY")`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:36): `('groups', models.ManyToManyField(blank=True, help_text='The groups this user belongs to. A user will get all permissions granted to each of their groups.', related_name='user_set', related_query_name='user', to='auth.gr`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:59): `email = data.get("email", "")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:32): `resp = auth_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:38): `resp = admin_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:49): `resp = admin_client.get("/api/auth/admin/users/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:32): `request = self.factory.get("/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:69): `request = self.factory.get("/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:16): `db_key = APIKey.objects.get(id=body["id"])`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:30): `list_resp = auth_client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:36): `assert APIKey.objects.get(id=key_id).is_active is False`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:53): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:70): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:87): `resp = client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:31): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:50): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:17): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:22): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:42): `resp = client.get("/api/audit/decisions/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:52): `resp = client.get("/api/audit/decisions/")`
- ... 21 shown references truncated to first 20 matches

## `UserPreferenceView.patch`

- Kind: `method`
- Defined: [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:134)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `UserPreferenceView`
- Signature args: `self, request`

### Static Usages

- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:57): `resp = admin_client.patch(f"/api/auth/admin/users/{user.id}/", {"role": "admin"})`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:32): `resp = client.patch("/api/alerts/999/resolve/")`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:51): `response = auth_client.patch(`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:60): `response = auth_client.patch(self.URL, {"theme": "neon"}, format="json")`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:66): `response = auth_client.patch(`
- [apps/accounts/tests/test_user_profile.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_profile.py:20): `response = auth_client.patch(`
- [apps/events/tests/test_bus.py](/home/super_user_zakaria/Dev/pfa/backend/apps/events/tests/test_bus.py:2): `from unittest.mock import MagicMock, patch`
- [apps/events/tests/test_bus.py](/home/super_user_zakaria/Dev/pfa/backend/apps/events/tests/test_bus.py:9): `@patch("apps.events.bus._get_redis")`
- [apps/events/tests/test_bus.py](/home/super_user_zakaria/Dev/pfa/backend/apps/events/tests/test_bus.py:23): `@patch("apps.events.bus._get_redis")`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:49): `assert analyst_client.patch(self._url(flag.pk)).status_code == 403`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:57): `assert admin_client.patch(self._url(flag.pk)).status_code == 200`
- [apps/intelligence/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/views.py:35): `def patch(self, request, pk):`
- [apps/market/tests/test_alpaca_logic.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_alpaca_logic.py:2): `from unittest.mock import MagicMock, patch`
- [apps/market/tests/test_alpaca_logic.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_alpaca_logic.py:11): `@patch("apps.market.alpaca_stream.push_market_update")`
- [apps/market/tests/test_alpaca_logic.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_alpaca_logic.py:42): `@patch("alpaca.data.live.StockDataStream")`
- [apps/market/tests/test_alpaca_logic.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_alpaca_logic.py:50): `with patch.object(manager, "get_active_symbols") as mock_get_symbols:`
- [apps/market/tests/test_alpaca_logic.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_alpaca_logic.py:57): `with patch("time.sleep", return_value=None):`
- [apps/market/tests/test_alpaca_logic.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_alpaca_logic.py:58): `with patch("apps.market.alpaca_stream.logger") as mock_logger:`
- [apps/market/tests/test_alpaca_logic.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_alpaca_logic.py:69): `@patch("apps.market.alpaca_stream.push_market_update")`
- [apps/market/tests/test_clock.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_clock.py:1): `from unittest.mock import patch`
- ... 21 shown references truncated to first 20 matches

## `APIKeyListCreateView.get`

- Kind: `method`
- Defined: [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:146)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `APIKeyListCreateView`
- Signature args: `self, request`
- Endpoint routes: `token/refresh/`

### Static Usages

- [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:47): `x_api_key = request.META.get("HTTP_X_API_KEY")`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:36): `('groups', models.ManyToManyField(blank=True, help_text='The groups this user belongs to. A user will get all permissions granted to each of their groups.', related_name='user_set', related_query_name='user', to='auth.gr`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:59): `email = data.get("email", "")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:32): `resp = auth_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:38): `resp = admin_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:49): `resp = admin_client.get("/api/auth/admin/users/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:32): `request = self.factory.get("/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:69): `request = self.factory.get("/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:16): `db_key = APIKey.objects.get(id=body["id"])`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:30): `list_resp = auth_client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:36): `assert APIKey.objects.get(id=key_id).is_active is False`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:53): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:70): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:87): `resp = client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:31): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:50): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:17): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:22): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:42): `resp = client.get("/api/audit/decisions/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:52): `resp = client.get("/api/audit/decisions/")`
- ... 21 shown references truncated to first 20 matches

## `APIKeyListCreateView.post`

- Kind: `method`
- Defined: [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:152)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `APIKeyListCreateView`
- Signature args: `self, request`

### Static Usages

- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:11): `tries to render message templates during the post-login flow.`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:10): `resp = client.post("/api/auth/registration/", {`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:22): `resp = client.post("/api/auth/registration/", {`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:8): `resp = auth_client.post("/api/auth/api-keys/", {`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:23): `create_resp = auth_client.post("/api/auth/api-keys/", {`
- [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:10): `response = auth_client.post("/api/auth/password/change/", {})`
- [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:16): `response = client.post("/api/auth/password/reset/", {"email": "x@y.com"})`
- [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:23): `response = APIClient().post(`
- [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:38): `response = client.post(`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:61): `resp = client.post("/api/auth/token/refresh/", {"refresh": str(refresh)})`
- [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:28): `@method_decorator(ratelimit(key="ip", rate="20/m", method="POST", block=True), name="post")`
- [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:38): `@method_decorator(ratelimit(key="ip", rate="20/m", method="POST", block=True), name="post")`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:93): `assert APIClient().post(self.URL).status_code == 401`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:102): `assert auth_client.post(self.URL, body, format="json").status_code == 403`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:111): `response = analyst_client.post(self.URL, body, format="json")`
- [apps/intelligence/tests/test_memory.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_memory.py:58): `content=f"post {i}",`
- [apps/intelligence/tests/test_memory.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_memory.py:59): `cleaned_text=f"post {i}",`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:60): `logger.warning("%s returned incomplete post for %s", fetcher.__class__.__name__, symbol)`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:86): `texts = [post.cleaned_text or post.content for post in unscored]`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:89): `for post, detail in zip(unscored, details):`
- ... 21 shown references truncated to first 20 matches

## `APIKeyRevokeView.delete`

- Kind: `method`
- Defined: [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:175)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `APIKeyRevokeView`
- Signature args: `self, request, pk`

### Static Usages

- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:66): `resp = admin_client.delete(f"/api/auth/admin/users/{user_id}/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:34): `del_resp = auth_client.delete(f"/api/auth/api-keys/{key_id}/")`
- [apps/market/alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/alpaca_stream.py:33): `ActiveMarketSubscription.objects.filter(expires_at__lt=now).delete()`
- [apps/market/consumers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/consumers.py:68): `ActiveMarketSubscription.objects.filter(channel_name=self.channel_name).delete()`
- [apps/market/management/commands/purge_seed_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/purge_seed_prices.py:33): `self.style.WARNING(f"[dry-run] Seed snapshots to delete: {count}")`
- [apps/market/management/commands/purge_seed_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/purge_seed_prices.py:37): `deleted, _ = qs.delete()`
- [apps/pipeline/tasks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tasks.py:32): `cache.delete(PIPELINE_LOCK_KEY)`
- [apps/pipeline/tests/test_tasks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_tasks.py:12): `cache.delete(PIPELINE_LOCK_KEY)`
- [apps/pipeline/tests/test_tasks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_tasks.py:14): `cache.delete(PIPELINE_LOCK_KEY)`
- [apps/portfolio/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/views.py:205): `position.delete()`
- [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:162): `instance.conditions.all().delete()`
- [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:167): `instance.actions.all().delete()`
- [apps/strategies/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/tests/test_views.py:87): `resp = auth_client.delete(f"/api/strategies/{rule.id}/")`
- [apps/tickers/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/tests/test_views.py:56): `response = client.delete("/api/tickers/GME/")`
- [apps/tickers/tests/test_watchlist.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/tests/test_watchlist.py:44): `resp = auth_client.delete("/api/watchlist/AAPL/")`
- [apps/tickers/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/urls.py:16): `path("watchlist/<str:symbol>/", WatchlistDeleteView.as_view(), name="watchlist-delete"),`
- [apps/tickers/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/views.py:62): `def delete(self, request, symbol):`
- [apps/tickers/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/views.py:65): `).delete()`

## `JWTAuthMiddleware.__call__`

- Kind: `method`
- Defined: [apps/accounts/ws_auth.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/ws_auth.py:24)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `JWTAuthMiddleware`
- Signature args: `self, scope, receive, send`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `BacktestRun.__str__`

- Kind: `method`
- Defined: [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:34)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `BacktestRun`
- Signature args: `self`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `BacktestRequestSerializer.validate`

- Kind: `method`
- Defined: [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:15)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `BacktestRequestSerializer`
- Signature args: `self, attrs`

### Static Usages

- [apps/market/management/commands/check_price_integrity.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/check_price_integrity.py:17): `help="Ticker symbol to validate (can be passed multiple times). Defaults to all.",`
- [apps/market/management/commands/check_price_integrity.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/check_price_integrity.py:44): `self.stdout.write(self.style.WARNING("No symbols to validate."))`
- [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:22): `def validate(self, attrs):`
- [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:126): `def validate(self, attrs):`

## `TestRunBacktest.test_signal_strategy_produces_metrics`

- Kind: `method`
- Defined: [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:41)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestRunBacktest`
- Signature args: `self, deterministic_setup`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestRunBacktest.test_unknown_symbol_raises`

- Kind: `method`
- Defined: [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:59)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestRunBacktest`
- Signature args: `self, deterministic_setup`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestRunBacktest.test_window_too_long_raises`

- Kind: `method`
- Defined: [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:68)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestRunBacktest`
- Signature args: `self, deterministic_setup`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestRunBacktest.test_sentiment_threshold_strategy_supported`

- Kind: `method`
- Defined: [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:77)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestRunBacktest`
- Signature args: `self, deterministic_setup`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestBacktestEndpoints.test_anon_401`

- Kind: `method`
- Defined: [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:91)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestBacktestEndpoints`
- Signature args: `self`

### Static Usages

- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:8): `def test_anon_401(self):`
- [apps/signals/tests/test_decision_log_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_decision_log_permissions.py:20): `def test_anon_401(self):`

## `TestBacktestEndpoints.test_user_403`

- Kind: `method`
- Defined: [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:95)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestBacktestEndpoints`
- Signature args: `self, auth_client, deterministic_setup`

### Static Usages

- [apps/analytics/tests/test_bulk_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_bulk_export.py:13): `def test_user_403(self, auth_client):`
- [apps/analytics/tests/test_correlation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_correlation.py:24): `def test_user_403(self, auth_client):`
- [apps/analytics/tests/test_sector_rollup.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sector_rollup.py:25): `def test_user_403(self, auth_client):`
- [apps/analytics/tests/test_sentiment_leaderboard.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sentiment_leaderboard.py:25): `def test_user_403(self, auth_client):`
- [apps/analytics/tests/test_signal_heatmap.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_signal_heatmap.py:15): `def test_user_403(self, auth_client):`
- [apps/analytics/tests/test_top_movers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_top_movers.py:33): `def test_user_403(self, auth_client):`
- [apps/intelligence/tests/test_mood_endpoint.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_mood_endpoint.py:20): `def test_user_403(self, auth_client):`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:12): `def test_user_403(self, auth_client):`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:26): `def test_user_403(self, auth_client):`
- [apps/signals/tests/test_decision_log_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_decision_log_permissions.py:24): `def test_user_403(self, auth_client):`

## `TestBacktestEndpoints.test_analyst_post_creates_run`

- Kind: `method`
- Defined: [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:104)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestBacktestEndpoints`
- Signature args: `self, analyst_client, deterministic_setup`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestBacktestEndpoints.test_get_list_only_own_runs`

- Kind: `method`
- Defined: [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:117)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestBacktestEndpoints`
- Signature args: `self, analyst_client, analyst_user, deterministic_setup`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestBacktestEndpoints.test_get_detail_other_user_404`

- Kind: `method`
- Defined: [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:137)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestBacktestEndpoints`
- Signature args: `self, analyst_client, deterministic_setup`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestBulkExport.test_user_403`

- Kind: `method`
- Defined: [apps/analytics/tests/test_bulk_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_bulk_export.py:13)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestBulkExport`
- Signature args: `self, auth_client`

### Static Usages

- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:95): `def test_user_403(self, auth_client, deterministic_setup):`
- [apps/analytics/tests/test_correlation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_correlation.py:24): `def test_user_403(self, auth_client):`
- [apps/analytics/tests/test_sector_rollup.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sector_rollup.py:25): `def test_user_403(self, auth_client):`
- [apps/analytics/tests/test_sentiment_leaderboard.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sentiment_leaderboard.py:25): `def test_user_403(self, auth_client):`
- [apps/analytics/tests/test_signal_heatmap.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_signal_heatmap.py:15): `def test_user_403(self, auth_client):`
- [apps/analytics/tests/test_top_movers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_top_movers.py:33): `def test_user_403(self, auth_client):`
- [apps/intelligence/tests/test_mood_endpoint.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_mood_endpoint.py:20): `def test_user_403(self, auth_client):`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:12): `def test_user_403(self, auth_client):`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:26): `def test_user_403(self, auth_client):`
- [apps/signals/tests/test_decision_log_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_decision_log_permissions.py:24): `def test_user_403(self, auth_client):`

## `TestBulkExport.test_analyst_200`

- Kind: `method`
- Defined: [apps/analytics/tests/test_bulk_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_bulk_export.py:16)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestBulkExport`
- Signature args: `self, analyst_client`

### Static Usages

- [apps/analytics/tests/test_top_movers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_top_movers.py:36): `def test_analyst_200(self, analyst_client):`
- [apps/intelligence/tests/test_mood_endpoint.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_mood_endpoint.py:23): `def test_analyst_200(self, analyst_client):`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:15): `def test_analyst_200(self, analyst_client):`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:29): `def test_analyst_200(self, analyst_client):`
- [apps/signals/tests/test_decision_log_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_decision_log_permissions.py:27): `def test_analyst_200(self, analyst_client, ticker):`
- [apps/signals/tests/test_decision_log_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_decision_log_permissions.py:38): `def test_analyst_200(self, analyst_client, ticker):`

## `TestBulkExport.test_returns_signals_for_listed_symbols`

- Kind: `method`
- Defined: [apps/analytics/tests/test_bulk_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_bulk_export.py:19)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestBulkExport`
- Signature args: `self, analyst_client`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestBulkExport.test_csv_format`

- Kind: `method`
- Defined: [apps/analytics/tests/test_bulk_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_bulk_export.py:34)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestBulkExport`
- Signature args: `self, analyst_client`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestCorrelationEndpoint.test_user_403`

- Kind: `method`
- Defined: [apps/analytics/tests/test_correlation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_correlation.py:24)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestCorrelationEndpoint`
- Signature args: `self, auth_client`

### Static Usages

- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:95): `def test_user_403(self, auth_client, deterministic_setup):`
- [apps/analytics/tests/test_bulk_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_bulk_export.py:13): `def test_user_403(self, auth_client):`
- [apps/analytics/tests/test_sector_rollup.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sector_rollup.py:25): `def test_user_403(self, auth_client):`
- [apps/analytics/tests/test_sentiment_leaderboard.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sentiment_leaderboard.py:25): `def test_user_403(self, auth_client):`
- [apps/analytics/tests/test_signal_heatmap.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_signal_heatmap.py:15): `def test_user_403(self, auth_client):`
- [apps/analytics/tests/test_top_movers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_top_movers.py:33): `def test_user_403(self, auth_client):`
- [apps/intelligence/tests/test_mood_endpoint.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_mood_endpoint.py:20): `def test_user_403(self, auth_client):`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:12): `def test_user_403(self, auth_client):`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:26): `def test_user_403(self, auth_client):`
- [apps/signals/tests/test_decision_log_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_decision_log_permissions.py:24): `def test_user_403(self, auth_client):`

## `TestCorrelationEndpoint.test_requires_at_least_two_symbols`

- Kind: `method`
- Defined: [apps/analytics/tests/test_correlation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_correlation.py:27)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestCorrelationEndpoint`
- Signature args: `self, analyst_client`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestCorrelationEndpoint.test_too_many_symbols_returns_400`

- Kind: `method`
- Defined: [apps/analytics/tests/test_correlation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_correlation.py:30)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestCorrelationEndpoint`
- Signature args: `self, analyst_client`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestCorrelationEndpoint.test_returns_matrix`

- Kind: `method`
- Defined: [apps/analytics/tests/test_correlation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_correlation.py:34)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestCorrelationEndpoint`
- Signature args: `self, analyst_client`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestCorrelationEndpoint.test_flat_series_returns_null_cell`

- Kind: `method`
- Defined: [apps/analytics/tests/test_correlation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_correlation.py:47)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestCorrelationEndpoint`
- Signature args: `self, analyst_client`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestSectorRollup.test_user_403`

- Kind: `method`
- Defined: [apps/analytics/tests/test_sector_rollup.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sector_rollup.py:25)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestSectorRollup`
- Signature args: `self, auth_client`

### Static Usages

- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:95): `def test_user_403(self, auth_client, deterministic_setup):`
- [apps/analytics/tests/test_bulk_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_bulk_export.py:13): `def test_user_403(self, auth_client):`
- [apps/analytics/tests/test_correlation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_correlation.py:24): `def test_user_403(self, auth_client):`
- [apps/analytics/tests/test_sentiment_leaderboard.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sentiment_leaderboard.py:25): `def test_user_403(self, auth_client):`
- [apps/analytics/tests/test_signal_heatmap.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_signal_heatmap.py:15): `def test_user_403(self, auth_client):`
- [apps/analytics/tests/test_top_movers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_top_movers.py:33): `def test_user_403(self, auth_client):`
- [apps/intelligence/tests/test_mood_endpoint.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_mood_endpoint.py:20): `def test_user_403(self, auth_client):`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:12): `def test_user_403(self, auth_client):`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:26): `def test_user_403(self, auth_client):`
- [apps/signals/tests/test_decision_log_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_decision_log_permissions.py:24): `def test_user_403(self, auth_client):`

## `TestSectorRollup.test_returns_per_sector_aggregate`

- Kind: `method`
- Defined: [apps/analytics/tests/test_sector_rollup.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sector_rollup.py:28)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestSectorRollup`
- Signature args: `self, analyst_client`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestSectorRollup.test_blank_sector_grouped_as_uncategorised`

- Kind: `method`
- Defined: [apps/analytics/tests/test_sector_rollup.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sector_rollup.py:42)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestSectorRollup`
- Signature args: `self, analyst_client`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestSentimentLeaderboard.test_user_403`

- Kind: `method`
- Defined: [apps/analytics/tests/test_sentiment_leaderboard.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sentiment_leaderboard.py:25)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestSentimentLeaderboard`
- Signature args: `self, auth_client`

### Static Usages

- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:95): `def test_user_403(self, auth_client, deterministic_setup):`
- [apps/analytics/tests/test_bulk_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_bulk_export.py:13): `def test_user_403(self, auth_client):`
- [apps/analytics/tests/test_correlation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_correlation.py:24): `def test_user_403(self, auth_client):`
- [apps/analytics/tests/test_sector_rollup.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sector_rollup.py:25): `def test_user_403(self, auth_client):`
- [apps/analytics/tests/test_signal_heatmap.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_signal_heatmap.py:15): `def test_user_403(self, auth_client):`
- [apps/analytics/tests/test_top_movers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_top_movers.py:33): `def test_user_403(self, auth_client):`
- [apps/intelligence/tests/test_mood_endpoint.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_mood_endpoint.py:20): `def test_user_403(self, auth_client):`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:12): `def test_user_403(self, auth_client):`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:26): `def test_user_403(self, auth_client):`
- [apps/signals/tests/test_decision_log_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_decision_log_permissions.py:24): `def test_user_403(self, auth_client):`

## `TestSentimentLeaderboard.test_returns_tickers_sorted_by_bullish_ratio`

- Kind: `method`
- Defined: [apps/analytics/tests/test_sentiment_leaderboard.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sentiment_leaderboard.py:28)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestSentimentLeaderboard`
- Signature args: `self, analyst_client`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestSentimentLeaderboard.test_invalid_window_400`

- Kind: `method`
- Defined: [apps/analytics/tests/test_sentiment_leaderboard.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sentiment_leaderboard.py:38)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestSentimentLeaderboard`
- Signature args: `self, analyst_client`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestSignalHeatmap.test_user_403`

- Kind: `method`
- Defined: [apps/analytics/tests/test_signal_heatmap.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_signal_heatmap.py:15)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestSignalHeatmap`
- Signature args: `self, auth_client`

### Static Usages

- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:95): `def test_user_403(self, auth_client, deterministic_setup):`
- [apps/analytics/tests/test_bulk_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_bulk_export.py:13): `def test_user_403(self, auth_client):`
- [apps/analytics/tests/test_correlation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_correlation.py:24): `def test_user_403(self, auth_client):`
- [apps/analytics/tests/test_sector_rollup.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sector_rollup.py:25): `def test_user_403(self, auth_client):`
- [apps/analytics/tests/test_sentiment_leaderboard.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sentiment_leaderboard.py:25): `def test_user_403(self, auth_client):`
- [apps/analytics/tests/test_top_movers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_top_movers.py:33): `def test_user_403(self, auth_client):`
- [apps/intelligence/tests/test_mood_endpoint.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_mood_endpoint.py:20): `def test_user_403(self, auth_client):`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:12): `def test_user_403(self, auth_client):`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:26): `def test_user_403(self, auth_client):`
- [apps/signals/tests/test_decision_log_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_decision_log_permissions.py:24): `def test_user_403(self, auth_client):`

## `TestSignalHeatmap.test_requires_symbols`

- Kind: `method`
- Defined: [apps/analytics/tests/test_signal_heatmap.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_signal_heatmap.py:18)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestSignalHeatmap`
- Signature args: `self, analyst_client`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestSignalHeatmap.test_returns_rows_with_buckets`

- Kind: `method`
- Defined: [apps/analytics/tests/test_signal_heatmap.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_signal_heatmap.py:21)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestSignalHeatmap`
- Signature args: `self, analyst_client`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestTopMoversEndpoint.test_user_403`

- Kind: `method`
- Defined: [apps/analytics/tests/test_top_movers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_top_movers.py:33)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestTopMoversEndpoint`
- Signature args: `self, auth_client`

### Static Usages

- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:95): `def test_user_403(self, auth_client, deterministic_setup):`
- [apps/analytics/tests/test_bulk_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_bulk_export.py:13): `def test_user_403(self, auth_client):`
- [apps/analytics/tests/test_correlation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_correlation.py:24): `def test_user_403(self, auth_client):`
- [apps/analytics/tests/test_sector_rollup.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sector_rollup.py:25): `def test_user_403(self, auth_client):`
- [apps/analytics/tests/test_sentiment_leaderboard.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sentiment_leaderboard.py:25): `def test_user_403(self, auth_client):`
- [apps/analytics/tests/test_signal_heatmap.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_signal_heatmap.py:15): `def test_user_403(self, auth_client):`
- [apps/intelligence/tests/test_mood_endpoint.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_mood_endpoint.py:20): `def test_user_403(self, auth_client):`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:12): `def test_user_403(self, auth_client):`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:26): `def test_user_403(self, auth_client):`
- [apps/signals/tests/test_decision_log_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_decision_log_permissions.py:24): `def test_user_403(self, auth_client):`

## `TestTopMoversEndpoint.test_analyst_200`

- Kind: `method`
- Defined: [apps/analytics/tests/test_top_movers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_top_movers.py:36)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestTopMoversEndpoint`
- Signature args: `self, analyst_client`

### Static Usages

- [apps/analytics/tests/test_bulk_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_bulk_export.py:16): `def test_analyst_200(self, analyst_client):`
- [apps/intelligence/tests/test_mood_endpoint.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_mood_endpoint.py:23): `def test_analyst_200(self, analyst_client):`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:15): `def test_analyst_200(self, analyst_client):`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:29): `def test_analyst_200(self, analyst_client):`
- [apps/signals/tests/test_decision_log_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_decision_log_permissions.py:27): `def test_analyst_200(self, analyst_client, ticker):`
- [apps/signals/tests/test_decision_log_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_decision_log_permissions.py:38): `def test_analyst_200(self, analyst_client, ticker):`

## `TestTopMoversEndpoint.test_returns_movers_sorted_by_delta`

- Kind: `method`
- Defined: [apps/analytics/tests/test_top_movers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_top_movers.py:39)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestTopMoversEndpoint`
- Signature args: `self, analyst_client, two_tickers`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestTopMoversEndpoint.test_invalid_window_returns_400`

- Kind: `method`
- Defined: [apps/analytics/tests/test_top_movers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_top_movers.py:53)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestTopMoversEndpoint`
- Signature args: `self, analyst_client`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestTopMoversEndpoint.test_empty_returns_empty_list`

- Kind: `method`
- Defined: [apps/analytics/tests/test_top_movers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_top_movers.py:56)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestTopMoversEndpoint`
- Signature args: `self, analyst_client`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TopMoversView.get`

- Kind: `method`
- Defined: [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:45)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TopMoversView`
- Signature args: `self, request`
- Endpoint routes: `token/refresh/`

### Static Usages

- [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:47): `x_api_key = request.META.get("HTTP_X_API_KEY")`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:36): `('groups', models.ManyToManyField(blank=True, help_text='The groups this user belongs to. A user will get all permissions granted to each of their groups.', related_name='user_set', related_query_name='user', to='auth.gr`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:59): `email = data.get("email", "")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:32): `resp = auth_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:38): `resp = admin_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:49): `resp = admin_client.get("/api/auth/admin/users/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:32): `request = self.factory.get("/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:69): `request = self.factory.get("/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:16): `db_key = APIKey.objects.get(id=body["id"])`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:30): `list_resp = auth_client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:36): `assert APIKey.objects.get(id=key_id).is_active is False`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:53): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:70): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:87): `resp = client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:31): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:50): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:17): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:22): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:42): `resp = client.get("/api/audit/decisions/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:52): `resp = client.get("/api/audit/decisions/")`
- ... 21 shown references truncated to first 20 matches

## `SentimentLeaderboardView.get`

- Kind: `method`
- Defined: [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:63)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `SentimentLeaderboardView`
- Signature args: `self, request`
- Endpoint routes: `token/refresh/`

### Static Usages

- [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:47): `x_api_key = request.META.get("HTTP_X_API_KEY")`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:36): `('groups', models.ManyToManyField(blank=True, help_text='The groups this user belongs to. A user will get all permissions granted to each of their groups.', related_name='user_set', related_query_name='user', to='auth.gr`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:59): `email = data.get("email", "")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:32): `resp = auth_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:38): `resp = admin_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:49): `resp = admin_client.get("/api/auth/admin/users/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:32): `request = self.factory.get("/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:69): `request = self.factory.get("/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:16): `db_key = APIKey.objects.get(id=body["id"])`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:30): `list_resp = auth_client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:36): `assert APIKey.objects.get(id=key_id).is_active is False`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:53): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:70): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:87): `resp = client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:31): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:50): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:17): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:22): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:42): `resp = client.get("/api/audit/decisions/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:52): `resp = client.get("/api/audit/decisions/")`
- ... 21 shown references truncated to first 20 matches

## `CorrelationView.get`

- Kind: `method`
- Defined: [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:78)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `CorrelationView`
- Signature args: `self, request`
- Endpoint routes: `token/refresh/`

### Static Usages

- [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:47): `x_api_key = request.META.get("HTTP_X_API_KEY")`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:36): `('groups', models.ManyToManyField(blank=True, help_text='The groups this user belongs to. A user will get all permissions granted to each of their groups.', related_name='user_set', related_query_name='user', to='auth.gr`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:59): `email = data.get("email", "")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:32): `resp = auth_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:38): `resp = admin_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:49): `resp = admin_client.get("/api/auth/admin/users/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:32): `request = self.factory.get("/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:69): `request = self.factory.get("/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:16): `db_key = APIKey.objects.get(id=body["id"])`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:30): `list_resp = auth_client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:36): `assert APIKey.objects.get(id=key_id).is_active is False`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:53): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:70): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:87): `resp = client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:31): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:50): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:17): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:22): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:42): `resp = client.get("/api/audit/decisions/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:52): `resp = client.get("/api/audit/decisions/")`
- ... 21 shown references truncated to first 20 matches

## `SectorRollupView.get`

- Kind: `method`
- Defined: [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:95)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `SectorRollupView`
- Signature args: `self, request`
- Endpoint routes: `token/refresh/`

### Static Usages

- [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:47): `x_api_key = request.META.get("HTTP_X_API_KEY")`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:36): `('groups', models.ManyToManyField(blank=True, help_text='The groups this user belongs to. A user will get all permissions granted to each of their groups.', related_name='user_set', related_query_name='user', to='auth.gr`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:59): `email = data.get("email", "")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:32): `resp = auth_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:38): `resp = admin_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:49): `resp = admin_client.get("/api/auth/admin/users/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:32): `request = self.factory.get("/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:69): `request = self.factory.get("/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:16): `db_key = APIKey.objects.get(id=body["id"])`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:30): `list_resp = auth_client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:36): `assert APIKey.objects.get(id=key_id).is_active is False`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:53): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:70): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:87): `resp = client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:31): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:50): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:17): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:22): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:42): `resp = client.get("/api/audit/decisions/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:52): `resp = client.get("/api/audit/decisions/")`
- ... 21 shown references truncated to first 20 matches

## `SignalHeatmapView.get`

- Kind: `method`
- Defined: [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:106)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `SignalHeatmapView`
- Signature args: `self, request`
- Endpoint routes: `token/refresh/`

### Static Usages

- [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:47): `x_api_key = request.META.get("HTTP_X_API_KEY")`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:36): `('groups', models.ManyToManyField(blank=True, help_text='The groups this user belongs to. A user will get all permissions granted to each of their groups.', related_name='user_set', related_query_name='user', to='auth.gr`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:59): `email = data.get("email", "")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:32): `resp = auth_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:38): `resp = admin_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:49): `resp = admin_client.get("/api/auth/admin/users/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:32): `request = self.factory.get("/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:69): `request = self.factory.get("/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:16): `db_key = APIKey.objects.get(id=body["id"])`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:30): `list_resp = auth_client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:36): `assert APIKey.objects.get(id=key_id).is_active is False`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:53): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:70): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:87): `resp = client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:31): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:50): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:17): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:22): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:42): `resp = client.get("/api/audit/decisions/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:52): `resp = client.get("/api/audit/decisions/")`
- ... 21 shown references truncated to first 20 matches

## `BacktestRunListCreateView.get_queryset`

- Kind: `method`
- Defined: [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:125)
- Use case: Getter/helper function used to fetch or derive data.
- Parent class/context: `BacktestRunListCreateView`
- Signature args: `self`

### Static Usages

- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:155): `def get_queryset(self):`
- [apps/intelligence/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/views.py:21): `def get_queryset(self):`
- [apps/intelligence/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/views.py:57): `def get_queryset(self):`
- [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:112): `def get_queryset(self):`
- [apps/portfolio/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/views.py:259): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:47): `queryset = self.filter_queryset(self.get_queryset())`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:73): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:112): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:128): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:167): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:198): `def get_queryset(self):`
- [apps/social/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/views.py:22): `def get_queryset(self):`
- [apps/social/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/views.py:31): `def get_queryset(self):`
- [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:13): `def get_queryset(self):`
- [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:27): `def get_queryset(self):`
- [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:56): `def get_queryset(self):`

## `BacktestRunListCreateView.get_throttles`

- Kind: `method`
- Defined: [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:128)
- Use case: Getter/helper function used to fetch or derive data.
- Parent class/context: `BacktestRunListCreateView`
- Signature args: `self`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `BacktestRunListCreateView.create`

- Kind: `method`
- Defined: [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:133)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `BacktestRunListCreateView`
- Signature args: `self, request, *args, **kwargs`

### Static Usages

- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:24): `# Auto-create portfolio for new users`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:41): `key = APIKey.objects.create(`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:59): `key = APIKey.objects.create(`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:76): `key = APIKey.objects.create(`
- [apps/accounts/tests/test_models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_models.py:37): `key = APIKey.objects.create(`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:12): `pref = UserPreference.objects.create(user=user)`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:23): `UserPreference.objects.create(user=user)`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:25): `UserPreference.objects.create(user=user)`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:50): `UserPreference.objects.create(user=user)`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:59): `UserPreference.objects.create(user=user)`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:65): `UserPreference.objects.create(user=user)`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:23): `ticker = Ticker.objects.create(symbol="AAPL", name="Apple")`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:24): `Watchlist.objects.create(user=user, ticker=ticker)`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:25): `SignalSnapshot.objects.create(`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:64): `ticker = Ticker.objects.create(symbol="MSFT", name="Microsoft")`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:65): `Watchlist.objects.create(user=user, ticker=ticker)`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:66): `SignalSnapshot.objects.create(`
- [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:41): `path("api-keys/", APIKeyListCreateView.as_view(), name="api-key-list-create"),`
- [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:160): `api_key = APIKey.objects.create(`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:292): `return BacktestRun.objects.create(`
- ... 21 shown references truncated to first 20 matches

## `BacktestRunDetailView.get_queryset`

- Kind: `method`
- Defined: [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:155)
- Use case: Getter/helper function used to fetch or derive data.
- Parent class/context: `BacktestRunDetailView`
- Signature args: `self`

### Static Usages

- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:125): `def get_queryset(self):`
- [apps/intelligence/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/views.py:21): `def get_queryset(self):`
- [apps/intelligence/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/views.py:57): `def get_queryset(self):`
- [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:112): `def get_queryset(self):`
- [apps/portfolio/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/views.py:259): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:47): `queryset = self.filter_queryset(self.get_queryset())`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:73): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:112): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:128): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:167): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:198): `def get_queryset(self):`
- [apps/social/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/views.py:22): `def get_queryset(self):`
- [apps/social/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/views.py:31): `def get_queryset(self):`
- [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:13): `def get_queryset(self):`
- [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:27): `def get_queryset(self):`
- [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:56): `def get_queryset(self):`

## `VolumeForecastView.get`

- Kind: `method`
- Defined: [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:164)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `VolumeForecastView`
- Signature args: `self, request`
- Endpoint routes: `token/refresh/`

### Static Usages

- [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:47): `x_api_key = request.META.get("HTTP_X_API_KEY")`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:36): `('groups', models.ManyToManyField(blank=True, help_text='The groups this user belongs to. A user will get all permissions granted to each of their groups.', related_name='user_set', related_query_name='user', to='auth.gr`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:59): `email = data.get("email", "")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:32): `resp = auth_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:38): `resp = admin_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:49): `resp = admin_client.get("/api/auth/admin/users/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:32): `request = self.factory.get("/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:69): `request = self.factory.get("/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:16): `db_key = APIKey.objects.get(id=body["id"])`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:30): `list_resp = auth_client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:36): `assert APIKey.objects.get(id=key_id).is_active is False`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:53): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:70): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:87): `resp = client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:31): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:50): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:17): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:22): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:42): `resp = client.get("/api/audit/decisions/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:52): `resp = client.get("/api/audit/decisions/")`
- ... 21 shown references truncated to first 20 matches

## `BreadthForecastView.get`

- Kind: `method`
- Defined: [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:241)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `BreadthForecastView`
- Signature args: `self, request`
- Decorators: `method_decorator(cache_page(60 * 60 * 12))`
- Endpoint routes: `token/refresh/`

### Static Usages

- [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:47): `x_api_key = request.META.get("HTTP_X_API_KEY")`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:36): `('groups', models.ManyToManyField(blank=True, help_text='The groups this user belongs to. A user will get all permissions granted to each of their groups.', related_name='user_set', related_query_name='user', to='auth.gr`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:59): `email = data.get("email", "")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:32): `resp = auth_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:38): `resp = admin_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:49): `resp = admin_client.get("/api/auth/admin/users/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:32): `request = self.factory.get("/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:69): `request = self.factory.get("/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:16): `db_key = APIKey.objects.get(id=body["id"])`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:30): `list_resp = auth_client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:36): `assert APIKey.objects.get(id=key_id).is_active is False`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:53): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:70): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:87): `resp = client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:31): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:50): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:17): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:22): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:42): `resp = client.get("/api/audit/decisions/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:52): `resp = client.get("/api/audit/decisions/")`
- ... 21 shown references truncated to first 20 matches

## `TestEventBus.test_publish_sends_to_redis`

- Kind: `method`
- Defined: [apps/events/tests/test_bus.py](/home/super_user_zakaria/Dev/pfa/backend/apps/events/tests/test_bus.py:10)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestEventBus`
- Signature args: `self, mock_get_redis`
- Decorators: `patch('apps.events.bus._get_redis')`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestEventBus.test_publish_includes_timestamp`

- Kind: `method`
- Defined: [apps/events/tests/test_bus.py](/home/super_user_zakaria/Dev/pfa/backend/apps/events/tests/test_bus.py:24)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestEventBus`
- Signature args: `self, mock_get_redis`
- Decorators: `patch('apps.events.bus._get_redis')`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestExport.test_export_json`

- Kind: `method`
- Defined: [apps/export/tests/test_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/tests/test_export.py:32)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestExport`
- Signature args: `self, auth_client, ticker`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestExport.test_export_csv`

- Kind: `method`
- Defined: [apps/export/tests/test_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/tests/test_export.py:43)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestExport`
- Signature args: `self, auth_client, ticker`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestExport.test_unauthenticated_denied`

- Kind: `method`
- Defined: [apps/export/tests/test_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/tests/test_export.py:52)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestExport`
- Signature args: `self, ticker`

### Static Usages

- [apps/signals/tests/test_audit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_audit.py:50): `def test_unauthenticated_denied(self):`

## `TestExport.test_unknown_ticker_returns_404`

- Kind: `method`
- Defined: [apps/export/tests/test_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/tests/test_export.py:57)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestExport`
- Signature args: `self, auth_client`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestExport.test_invalid_date_returns_400`

- Kind: `method`
- Defined: [apps/export/tests/test_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/tests/test_export.py:61)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestExport`
- Signature args: `self, auth_client, ticker`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `IgnoreClientContentNegotiation.select_parser`

- Kind: `method`
- Defined: [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:34)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `IgnoreClientContentNegotiation`
- Signature args: `self, request, parsers`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `IgnoreClientContentNegotiation.select_renderer`

- Kind: `method`
- Defined: [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:37)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `IgnoreClientContentNegotiation`
- Signature args: `self, request, renderers, format_suffix`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TickerExportView.get`

- Kind: `method`
- Defined: [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:50)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TickerExportView`
- Signature args: `self, request, symbol`
- Endpoint routes: `token/refresh/`

### Static Usages

- [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:47): `x_api_key = request.META.get("HTTP_X_API_KEY")`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:36): `('groups', models.ManyToManyField(blank=True, help_text='The groups this user belongs to. A user will get all permissions granted to each of their groups.', related_name='user_set', related_query_name='user', to='auth.gr`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:59): `email = data.get("email", "")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:32): `resp = auth_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:38): `resp = admin_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:49): `resp = admin_client.get("/api/auth/admin/users/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:32): `request = self.factory.get("/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:69): `request = self.factory.get("/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:16): `db_key = APIKey.objects.get(id=body["id"])`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:30): `list_resp = auth_client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:36): `assert APIKey.objects.get(id=key_id).is_active is False`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:53): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:70): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:87): `resp = client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:31): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:50): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:17): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:22): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:42): `resp = client.get("/api/audit/decisions/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:52): `resp = client.get("/api/audit/decisions/")`
- ... 21 shown references truncated to first 20 matches

## `TickerExportView.get._parse_date`

- Kind: `method`
- Defined: [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:60)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `get`
- Signature args: `raw, default`

### Static Usages

- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:71): `date_from = _parse_date(`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:75): `date_to = _parse_date(`
- [apps/social/fetchers/google_news.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/google_news.py:83): `"posted_at": self._parse_date(entry.get("published")),`
- [apps/social/fetchers/google_news.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/google_news.py:96): `def _parse_date(self, date_str: str \| None) -> datetime:`
- [apps/social/fetchers/reddit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/reddit.py:185): `"posted_at": self._parse_date(data.get("created_utc")),`
- [apps/social/fetchers/reddit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/reddit.py:194): `def _parse_date(self, timestamp: int \| float \| str \| None) -> datetime:`
- [apps/social/fetchers/stocktwits.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/stocktwits.py:38): `"posted_at": self._parse_date(msg.get("created_at")),`
- [apps/social/fetchers/stocktwits.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/stocktwits.py:54): `def _parse_date(self, date_str: str \| None) -> datetime:`
- [apps/social/fetchers/yahoo_news.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/yahoo_news.py:31): `"posted_at": self._parse_date(entry.get("published")),`
- [apps/social/fetchers/yahoo_news.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/yahoo_news.py:43): `def _parse_date(self, date_str: str \| None) -> datetime:`

## `TickerExportView._csv_response`

- Kind: `method`
- Defined: [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:133)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TickerExportView`
- Signature args: `self, data, symbol`

### Static Usages

- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:125): `return self._csv_response(data, symbol)`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:317): `return self._csv_response(data)`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:320): `def _csv_response(self, data):`

## `TickerExportView._csv_response.generate`

- Kind: `method`
- Defined: [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:134)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `_csv_response`
- Signature args: ``

### Static Usages

- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:51): `Override dj-rest-auth registration to auto-generate username from email,`
- [apps/analytics/timesfm_service.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/timesfm_service.py:4): `Uses Google's TimesFM 1.0 (200M) foundation model to generate`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:150): `response = StreamingHttpResponse(generate(), content_type="text/csv")`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:321): `def generate():`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:337): `response = StreamingHttpResponse(generate(), content_type="text/csv")`
- [apps/signals/tests/test_integration.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_integration.py:22): `"""Create scored posts to generate a signal."""`

## `GlobalSignalExportView.get`

- Kind: `method`
- Defined: [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:162)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `GlobalSignalExportView`
- Signature args: `self, request`
- Endpoint routes: `token/refresh/`

### Static Usages

- [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:47): `x_api_key = request.META.get("HTTP_X_API_KEY")`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:36): `('groups', models.ManyToManyField(blank=True, help_text='The groups this user belongs to. A user will get all permissions granted to each of their groups.', related_name='user_set', related_query_name='user', to='auth.gr`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:59): `email = data.get("email", "")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:32): `resp = auth_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:38): `resp = admin_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:49): `resp = admin_client.get("/api/auth/admin/users/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:32): `request = self.factory.get("/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:69): `request = self.factory.get("/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:16): `db_key = APIKey.objects.get(id=body["id"])`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:30): `list_resp = auth_client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:36): `assert APIKey.objects.get(id=key_id).is_active is False`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:53): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:70): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:87): `resp = client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:31): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:50): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:17): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:22): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:42): `resp = client.get("/api/audit/decisions/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:52): `resp = client.get("/api/audit/decisions/")`
- ... 21 shown references truncated to first 20 matches

## `BulkExportView.get_permissions`

- Kind: `method`
- Defined: [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:232)
- Use case: Getter/helper function used to fetch or derive data.
- Parent class/context: `BulkExportView`
- Signature args: `self`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `BulkExportView.get`

- Kind: `method`
- Defined: [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:236)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `BulkExportView`
- Signature args: `self, request`
- Endpoint routes: `token/refresh/`

### Static Usages

- [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:47): `x_api_key = request.META.get("HTTP_X_API_KEY")`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:36): `('groups', models.ManyToManyField(blank=True, help_text='The groups this user belongs to. A user will get all permissions granted to each of their groups.', related_name='user_set', related_query_name='user', to='auth.gr`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:59): `email = data.get("email", "")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:32): `resp = auth_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:38): `resp = admin_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:49): `resp = admin_client.get("/api/auth/admin/users/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:32): `request = self.factory.get("/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:69): `request = self.factory.get("/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:16): `db_key = APIKey.objects.get(id=body["id"])`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:30): `list_resp = auth_client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:36): `assert APIKey.objects.get(id=key_id).is_active is False`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:53): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:70): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:87): `resp = client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:31): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:50): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:17): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:22): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:42): `resp = client.get("/api/audit/decisions/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:52): `resp = client.get("/api/audit/decisions/")`
- ... 21 shown references truncated to first 20 matches

## `BulkExportView._csv_response`

- Kind: `method`
- Defined: [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:320)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `BulkExportView`
- Signature args: `self, data`

### Static Usages

- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:125): `return self._csv_response(data, symbol)`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:133): `def _csv_response(self, data, symbol):`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:317): `return self._csv_response(data)`

## `BulkExportView._csv_response.generate`

- Kind: `method`
- Defined: [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:321)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `_csv_response`
- Signature args: ``

### Static Usages

- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:51): `Override dj-rest-auth registration to auto-generate username from email,`
- [apps/analytics/timesfm_service.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/timesfm_service.py:4): `Uses Google's TimesFM 1.0 (200M) foundation model to generate`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:134): `def generate():`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:150): `response = StreamingHttpResponse(generate(), content_type="text/csv")`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:337): `response = StreamingHttpResponse(generate(), content_type="text/csv")`
- [apps/signals/tests/test_integration.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_integration.py:22): `"""Create scored posts to generate a signal."""`

## `PortfolioExportView.get`

- Kind: `method`
- Defined: [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:349)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `PortfolioExportView`
- Signature args: `self, request`
- Endpoint routes: `token/refresh/`

### Static Usages

- [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:47): `x_api_key = request.META.get("HTTP_X_API_KEY")`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:36): `('groups', models.ManyToManyField(blank=True, help_text='The groups this user belongs to. A user will get all permissions granted to each of their groups.', related_name='user_set', related_query_name='user', to='auth.gr`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:59): `email = data.get("email", "")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:32): `resp = auth_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:38): `resp = admin_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:49): `resp = admin_client.get("/api/auth/admin/users/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:32): `request = self.factory.get("/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:69): `request = self.factory.get("/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:16): `db_key = APIKey.objects.get(id=body["id"])`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:30): `list_resp = auth_client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:36): `assert APIKey.objects.get(id=key_id).is_active is False`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:53): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:70): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:87): `resp = client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:31): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:50): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:17): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:22): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:42): `resp = client.get("/api/audit/decisions/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:52): `resp = client.get("/api/audit/decisions/")`
- ... 21 shown references truncated to first 20 matches

## `TestMoodSnapshotList._seed`

- Kind: `method`
- Defined: [apps/intelligence/tests/test_mood_endpoint.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_mood_endpoint.py:12)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestMoodSnapshotList`
- Signature args: `self, ticker`

### Static Usages

- [apps/intelligence/tests/test_mood_endpoint.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_mood_endpoint.py:27): `self._seed(ticker)`
- [apps/intelligence/tests/test_mood_endpoint.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_mood_endpoint.py:37): `self._seed(ticker)`
- [apps/intelligence/tests/test_mood_endpoint.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_mood_endpoint.py:38): `self._seed(other)`
- [apps/signals/tests/test_decision_log_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_decision_log_permissions.py:10): `def _seed(self, ticker):`
- [apps/signals/tests/test_decision_log_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_decision_log_permissions.py:28): `self._seed(ticker)`
- [apps/signals/tests/test_decision_log_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_decision_log_permissions.py:32): `self._seed(ticker)`

## `TestMoodSnapshotList.test_user_403`

- Kind: `method`
- Defined: [apps/intelligence/tests/test_mood_endpoint.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_mood_endpoint.py:20)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestMoodSnapshotList`
- Signature args: `self, auth_client`

### Static Usages

- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:95): `def test_user_403(self, auth_client, deterministic_setup):`
- [apps/analytics/tests/test_bulk_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_bulk_export.py:13): `def test_user_403(self, auth_client):`
- [apps/analytics/tests/test_correlation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_correlation.py:24): `def test_user_403(self, auth_client):`
- [apps/analytics/tests/test_sector_rollup.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sector_rollup.py:25): `def test_user_403(self, auth_client):`
- [apps/analytics/tests/test_sentiment_leaderboard.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sentiment_leaderboard.py:25): `def test_user_403(self, auth_client):`
- [apps/analytics/tests/test_signal_heatmap.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_signal_heatmap.py:15): `def test_user_403(self, auth_client):`
- [apps/analytics/tests/test_top_movers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_top_movers.py:33): `def test_user_403(self, auth_client):`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:12): `def test_user_403(self, auth_client):`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:26): `def test_user_403(self, auth_client):`
- [apps/signals/tests/test_decision_log_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_decision_log_permissions.py:24): `def test_user_403(self, auth_client):`

## `TestMoodSnapshotList.test_analyst_200`

- Kind: `method`
- Defined: [apps/intelligence/tests/test_mood_endpoint.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_mood_endpoint.py:23)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestMoodSnapshotList`
- Signature args: `self, analyst_client`

### Static Usages

- [apps/analytics/tests/test_bulk_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_bulk_export.py:16): `def test_analyst_200(self, analyst_client):`
- [apps/analytics/tests/test_top_movers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_top_movers.py:36): `def test_analyst_200(self, analyst_client):`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:15): `def test_analyst_200(self, analyst_client):`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:29): `def test_analyst_200(self, analyst_client):`
- [apps/signals/tests/test_decision_log_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_decision_log_permissions.py:27): `def test_analyst_200(self, analyst_client, ticker):`
- [apps/signals/tests/test_decision_log_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_decision_log_permissions.py:38): `def test_analyst_200(self, analyst_client, ticker):`

## `TestMoodSnapshotList.test_returns_snapshot_list`

- Kind: `method`
- Defined: [apps/intelligence/tests/test_mood_endpoint.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_mood_endpoint.py:26)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestMoodSnapshotList`
- Signature args: `self, analyst_client, ticker`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestMoodSnapshotList.test_filter_by_ticker`

- Kind: `method`
- Defined: [apps/intelligence/tests/test_mood_endpoint.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_mood_endpoint.py:34)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestMoodSnapshotList`
- Signature args: `self, analyst_client, ticker`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestManipulationFlagListPerms.test_anon_401`

- Kind: `method`
- Defined: [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:8)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestManipulationFlagListPerms`
- Signature args: `self`

### Static Usages

- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:91): `def test_anon_401(self):`
- [apps/signals/tests/test_decision_log_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_decision_log_permissions.py:20): `def test_anon_401(self):`

## `TestManipulationFlagListPerms.test_user_403`

- Kind: `method`
- Defined: [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:12)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestManipulationFlagListPerms`
- Signature args: `self, auth_client`

### Static Usages

- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:95): `def test_user_403(self, auth_client, deterministic_setup):`
- [apps/analytics/tests/test_bulk_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_bulk_export.py:13): `def test_user_403(self, auth_client):`
- [apps/analytics/tests/test_correlation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_correlation.py:24): `def test_user_403(self, auth_client):`
- [apps/analytics/tests/test_sector_rollup.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sector_rollup.py:25): `def test_user_403(self, auth_client):`
- [apps/analytics/tests/test_sentiment_leaderboard.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sentiment_leaderboard.py:25): `def test_user_403(self, auth_client):`
- [apps/analytics/tests/test_signal_heatmap.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_signal_heatmap.py:15): `def test_user_403(self, auth_client):`
- [apps/analytics/tests/test_top_movers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_top_movers.py:33): `def test_user_403(self, auth_client):`
- [apps/intelligence/tests/test_mood_endpoint.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_mood_endpoint.py:20): `def test_user_403(self, auth_client):`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:26): `def test_user_403(self, auth_client):`
- [apps/signals/tests/test_decision_log_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_decision_log_permissions.py:24): `def test_user_403(self, auth_client):`

## `TestManipulationFlagListPerms.test_analyst_200`

- Kind: `method`
- Defined: [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:15)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestManipulationFlagListPerms`
- Signature args: `self, analyst_client`

### Static Usages

- [apps/analytics/tests/test_bulk_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_bulk_export.py:16): `def test_analyst_200(self, analyst_client):`
- [apps/analytics/tests/test_top_movers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_top_movers.py:36): `def test_analyst_200(self, analyst_client):`
- [apps/intelligence/tests/test_mood_endpoint.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_mood_endpoint.py:23): `def test_analyst_200(self, analyst_client):`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:29): `def test_analyst_200(self, analyst_client):`
- [apps/signals/tests/test_decision_log_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_decision_log_permissions.py:27): `def test_analyst_200(self, analyst_client, ticker):`
- [apps/signals/tests/test_decision_log_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_decision_log_permissions.py:38): `def test_analyst_200(self, analyst_client, ticker):`

## `TestManipulationFlagListPerms.test_admin_200`

- Kind: `method`
- Defined: [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:18)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestManipulationFlagListPerms`
- Signature args: `self, admin_client`

### Static Usages

- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:32): `def test_admin_200(self, admin_client):`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:51): `def test_admin_200(self, admin_client, ticker):`
- [apps/signals/tests/test_decision_log_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_decision_log_permissions.py:31): `def test_admin_200(self, admin_client, ticker):`

## `TestRetrainLogListPerms.test_user_403`

- Kind: `method`
- Defined: [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:26)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestRetrainLogListPerms`
- Signature args: `self, auth_client`

### Static Usages

- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:95): `def test_user_403(self, auth_client, deterministic_setup):`
- [apps/analytics/tests/test_bulk_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_bulk_export.py:13): `def test_user_403(self, auth_client):`
- [apps/analytics/tests/test_correlation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_correlation.py:24): `def test_user_403(self, auth_client):`
- [apps/analytics/tests/test_sector_rollup.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sector_rollup.py:25): `def test_user_403(self, auth_client):`
- [apps/analytics/tests/test_sentiment_leaderboard.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sentiment_leaderboard.py:25): `def test_user_403(self, auth_client):`
- [apps/analytics/tests/test_signal_heatmap.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_signal_heatmap.py:15): `def test_user_403(self, auth_client):`
- [apps/analytics/tests/test_top_movers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_top_movers.py:33): `def test_user_403(self, auth_client):`
- [apps/intelligence/tests/test_mood_endpoint.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_mood_endpoint.py:20): `def test_user_403(self, auth_client):`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:12): `def test_user_403(self, auth_client):`
- [apps/signals/tests/test_decision_log_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_decision_log_permissions.py:24): `def test_user_403(self, auth_client):`

## `TestRetrainLogListPerms.test_analyst_200`

- Kind: `method`
- Defined: [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:29)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestRetrainLogListPerms`
- Signature args: `self, analyst_client`

### Static Usages

- [apps/analytics/tests/test_bulk_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_bulk_export.py:16): `def test_analyst_200(self, analyst_client):`
- [apps/analytics/tests/test_top_movers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_top_movers.py:36): `def test_analyst_200(self, analyst_client):`
- [apps/intelligence/tests/test_mood_endpoint.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_mood_endpoint.py:23): `def test_analyst_200(self, analyst_client):`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:15): `def test_analyst_200(self, analyst_client):`
- [apps/signals/tests/test_decision_log_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_decision_log_permissions.py:27): `def test_analyst_200(self, analyst_client, ticker):`
- [apps/signals/tests/test_decision_log_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_decision_log_permissions.py:38): `def test_analyst_200(self, analyst_client, ticker):`

## `TestRetrainLogListPerms.test_admin_200`

- Kind: `method`
- Defined: [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:32)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestRetrainLogListPerms`
- Signature args: `self, admin_client`

### Static Usages

- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:18): `def test_admin_200(self, admin_client):`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:51): `def test_admin_200(self, admin_client, ticker):`
- [apps/signals/tests/test_decision_log_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_decision_log_permissions.py:31): `def test_admin_200(self, admin_client, ticker):`

## `TestManipulationFlagReviewStaysAdminOnly._url`

- Kind: `method`
- Defined: [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:40)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestManipulationFlagReviewStaysAdminOnly`
- Signature args: `self, pk`

### Static Usages

- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:49): `assert analyst_client.patch(self._url(flag.pk)).status_code == 403`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:57): `assert admin_client.patch(self._url(flag.pk)).status_code == 200`

## `TestManipulationFlagReviewStaysAdminOnly.test_analyst_403`

- Kind: `method`
- Defined: [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:43)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestManipulationFlagReviewStaysAdminOnly`
- Signature args: `self, analyst_client, ticker`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestManipulationFlagReviewStaysAdminOnly.test_admin_200`

- Kind: `method`
- Defined: [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:51)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestManipulationFlagReviewStaysAdminOnly`
- Signature args: `self, admin_client, ticker`

### Static Usages

- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:18): `def test_admin_200(self, admin_client):`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:32): `def test_admin_200(self, admin_client):`
- [apps/signals/tests/test_decision_log_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_decision_log_permissions.py:31): `def test_admin_200(self, admin_client, ticker):`

## `test_triggers_retrain_when_accuracy_below_threshold.fake_enqueue`

- Kind: `method`
- Defined: [apps/intelligence/tests/test_retrainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_retrainer.py:63)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `test_triggers_retrain_when_accuracy_below_threshold`
- Signature args: `symbol`

### Static Usages

- [apps/intelligence/tests/test_retrainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_retrainer.py:66): `monkeypatch.setattr("apps.intelligence.retrainer._enqueue_retrain", fake_enqueue)`

## `test_evaluate_signal_accuracy_invokes_retrainer_check.fake_check`

- Kind: `method`
- Defined: [apps/intelligence/tests/test_retrainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_retrainer.py:109)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `test_evaluate_signal_accuracy_invokes_retrainer_check`
- Signature args: `symbol`

### Static Usages

- [apps/intelligence/tests/test_retrainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_retrainer.py:113): `monkeypatch.setattr("apps.signals.tasks.check_and_maybe_retrain", fake_check)`

## `ManipulationFlagListView.get_queryset`

- Kind: `method`
- Defined: [apps/intelligence/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/views.py:21)
- Use case: Getter/helper function used to fetch or derive data.
- Parent class/context: `ManipulationFlagListView`
- Signature args: `self`

### Static Usages

- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:125): `def get_queryset(self):`
- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:155): `def get_queryset(self):`
- [apps/intelligence/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/views.py:57): `def get_queryset(self):`
- [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:112): `def get_queryset(self):`
- [apps/portfolio/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/views.py:259): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:47): `queryset = self.filter_queryset(self.get_queryset())`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:73): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:112): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:128): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:167): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:198): `def get_queryset(self):`
- [apps/social/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/views.py:22): `def get_queryset(self):`
- [apps/social/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/views.py:31): `def get_queryset(self):`
- [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:13): `def get_queryset(self):`
- [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:27): `def get_queryset(self):`
- [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:56): `def get_queryset(self):`

## `ManipulationFlagReviewView.patch`

- Kind: `method`
- Defined: [apps/intelligence/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/views.py:35)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `ManipulationFlagReviewView`
- Signature args: `self, request, pk`

### Static Usages

- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:57): `resp = admin_client.patch(f"/api/auth/admin/users/{user.id}/", {"role": "admin"})`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:32): `resp = client.patch("/api/alerts/999/resolve/")`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:51): `response = auth_client.patch(`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:60): `response = auth_client.patch(self.URL, {"theme": "neon"}, format="json")`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:66): `response = auth_client.patch(`
- [apps/accounts/tests/test_user_profile.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_profile.py:20): `response = auth_client.patch(`
- [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:134): `def patch(self, request):`
- [apps/events/tests/test_bus.py](/home/super_user_zakaria/Dev/pfa/backend/apps/events/tests/test_bus.py:2): `from unittest.mock import MagicMock, patch`
- [apps/events/tests/test_bus.py](/home/super_user_zakaria/Dev/pfa/backend/apps/events/tests/test_bus.py:9): `@patch("apps.events.bus._get_redis")`
- [apps/events/tests/test_bus.py](/home/super_user_zakaria/Dev/pfa/backend/apps/events/tests/test_bus.py:23): `@patch("apps.events.bus._get_redis")`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:49): `assert analyst_client.patch(self._url(flag.pk)).status_code == 403`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:57): `assert admin_client.patch(self._url(flag.pk)).status_code == 200`
- [apps/market/tests/test_alpaca_logic.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_alpaca_logic.py:2): `from unittest.mock import MagicMock, patch`
- [apps/market/tests/test_alpaca_logic.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_alpaca_logic.py:11): `@patch("apps.market.alpaca_stream.push_market_update")`
- [apps/market/tests/test_alpaca_logic.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_alpaca_logic.py:42): `@patch("alpaca.data.live.StockDataStream")`
- [apps/market/tests/test_alpaca_logic.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_alpaca_logic.py:50): `with patch.object(manager, "get_active_symbols") as mock_get_symbols:`
- [apps/market/tests/test_alpaca_logic.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_alpaca_logic.py:57): `with patch("time.sleep", return_value=None):`
- [apps/market/tests/test_alpaca_logic.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_alpaca_logic.py:58): `with patch("apps.market.alpaca_stream.logger") as mock_logger:`
- [apps/market/tests/test_alpaca_logic.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_alpaca_logic.py:69): `@patch("apps.market.alpaca_stream.push_market_update")`
- [apps/market/tests/test_clock.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_clock.py:1): `from unittest.mock import patch`
- ... 21 shown references truncated to first 20 matches

## `MoodSnapshotListView.get_queryset`

- Kind: `method`
- Defined: [apps/intelligence/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/views.py:57)
- Use case: Getter/helper function used to fetch or derive data.
- Parent class/context: `MoodSnapshotListView`
- Signature args: `self`

### Static Usages

- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:125): `def get_queryset(self):`
- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:155): `def get_queryset(self):`
- [apps/intelligence/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/views.py:21): `def get_queryset(self):`
- [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:112): `def get_queryset(self):`
- [apps/portfolio/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/views.py:259): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:47): `queryset = self.filter_queryset(self.get_queryset())`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:73): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:112): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:128): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:167): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:198): `def get_queryset(self):`
- [apps/social/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/views.py:22): `def get_queryset(self):`
- [apps/social/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/views.py:31): `def get_queryset(self):`
- [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:13): `def get_queryset(self):`
- [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:27): `def get_queryset(self):`
- [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:56): `def get_queryset(self):`

## `AlpacaStreamManager.__init__`

- Kind: `method`
- Defined: [apps/market/alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/alpaca_stream.py:20)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `AlpacaStreamManager`
- Signature args: `self`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `AlpacaStreamManager.get_symbols`

- Kind: `method`
- Defined: [apps/market/alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/alpaca_stream.py:24)
- Use case: Getter/helper function used to fetch or derive data.
- Parent class/context: `AlpacaStreamManager`
- Signature args: `self`

### Static Usages

- [apps/market/tests/test_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_stream.py:59): `symbols = manager.get_symbols()`
- [apps/social/news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/news_stream.py:22): `def get_symbols(self) -> list[str]:`
- [apps/social/news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/news_stream.py:105): `symbols = self.get_symbols()`

## `AlpacaStreamManager.get_active_symbols`

- Kind: `method`
- Defined: [apps/market/alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/alpaca_stream.py:29)
- Use case: Getter/helper function used to fetch or derive data.
- Parent class/context: `AlpacaStreamManager`
- Signature args: `self`

### Static Usages

- [apps/market/alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/alpaca_stream.py:215): `symbols = self.get_active_symbols()`
- [apps/market/alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/alpaca_stream.py:231): `active = set(self.get_active_symbols())`
- [apps/market/tests/test_alpaca_logic.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_alpaca_logic.py:50): `with patch.object(manager, "get_active_symbols") as mock_get_symbols:`
- [apps/market/tests/test_alpaca_logic.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_alpaca_logic.py:124): `assert manager.get_active_symbols() == ["AAPL"]`

## `AlpacaStreamManager._trade_attr`

- Kind: `method`
- Defined: [apps/market/alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/alpaca_stream.py:43)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `AlpacaStreamManager`
- Signature args: `trade, name, default`
- Decorators: `staticmethod`

### Static Usages

- [apps/market/alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/alpaca_stream.py:67): `symbol = str(self._trade_attr(trade, "symbol", "")).upper()`
- [apps/market/alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/alpaca_stream.py:68): `price = self._as_decimal(self._trade_attr(trade, "price"))`
- [apps/market/alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/alpaca_stream.py:77): `size = int(self._trade_attr(trade, "size", 0) or 0)`
- [apps/market/alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/alpaca_stream.py:78): `timestamp = self._trade_attr(trade, "timestamp", None) or timezone.now()`
- [apps/market/alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/alpaca_stream.py:79): `exchange = str(self._trade_attr(trade, "exchange", "") or "")`
- [apps/market/alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/alpaca_stream.py:81): `self._trade_attr(trade, "id", None)`
- [apps/market/alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/alpaca_stream.py:82): `or self._trade_attr(trade, "trade_id", "")`
- [apps/market/alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/alpaca_stream.py:85): `conditions = self._trade_attr(trade, "conditions", []) or []`

## `AlpacaStreamManager._as_decimal`

- Kind: `method`
- Defined: [apps/market/alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/alpaca_stream.py:49)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `AlpacaStreamManager`
- Signature args: `value`
- Decorators: `staticmethod`

### Static Usages

- [apps/market/alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/alpaca_stream.py:68): `price = self._as_decimal(self._trade_attr(trade, "price"))`

## `AlpacaStreamManager._minute_bucket`

- Kind: `method`
- Defined: [apps/market/alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/alpaca_stream.py:56)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `AlpacaStreamManager`
- Signature args: `ts`
- Decorators: `staticmethod`

### Static Usages

- [apps/market/alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/alpaca_stream.py:89): `bar_timestamp = self._minute_bucket(timestamp)`

## `AlpacaStreamManager._store_trade_and_bar`

- Kind: `method`
- Defined: [apps/market/alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/alpaca_stream.py:63)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `AlpacaStreamManager`
- Signature args: `self, trade`

### Static Usages

- [apps/market/alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/alpaca_stream.py:143): `stored = await sync_to_async(self._store_trade_and_bar, thread_sensitive=False)(trade)`

## `AlpacaStreamManager.handle_trade`

- Kind: `method`
- Defined: [apps/market/alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/alpaca_stream.py:140)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `AlpacaStreamManager`
- Signature args: `self, trade`
- Docstring: Called by Alpaca SDK for every trade tick received.

### Static Usages

- [apps/market/alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/alpaca_stream.py:223): `stream.subscribe_trades(self.handle_trade, *symbols)`
- [apps/market/alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/alpaca_stream.py:235): `stream.subscribe_trades(self.handle_trade, *additions)`
- [apps/market/tests/test_alpaca_logic.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_alpaca_logic.py:67): `mock_stream.subscribe_trades.assert_called_with(manager.handle_trade, "AAPL")`
- [apps/market/tests/test_alpaca_logic.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_alpaca_logic.py:92): `async_to_sync(manager.handle_trade)(first)`
- [apps/market/tests/test_alpaca_logic.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_alpaca_logic.py:93): `async_to_sync(manager.handle_trade)(second)`

## `AlpacaStreamManager.handle_bar`

- Kind: `method`
- Defined: [apps/market/alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/alpaca_stream.py:171)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `AlpacaStreamManager`
- Signature args: `self, bar`
- Docstring: Called by Alpaca SDK for each price bar received (must be async).

### Static Usages

- [apps/market/tests/test_alpaca_logic.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_alpaca_logic.py:27): `async_to_sync(manager.handle_bar)(mock_bar)`
- [apps/market/tests/test_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_stream.py:31): `async_to_sync(manager.handle_bar)(bar)`
- [apps/market/tests/test_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_stream.py:51): `async_to_sync(manager.handle_bar)(bar)`
- [apps/market/tests/test_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_stream.py:77): `async_to_sync(manager.handle_bar)(bar)`
- [apps/market/tests/test_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_stream.py:99): `async_to_sync(manager.handle_bar)(bar)`

## `AlpacaStreamManager.run`

- Kind: `method`
- Defined: [apps/market/alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/alpaca_stream.py:209)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `AlpacaStreamManager`
- Signature args: `self`
- Docstring: Run the Alpaca trade stream with auto-reconnect and active symbol polling.

### Static Usages

- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:43): `run = run_backtest(`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:51): `assert run.status == "ok"`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:52): `assert run.ticker == ticker`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:53): `assert run.user == user`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:54): `assert isinstance(run.trades, list)`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:55): `assert isinstance(run.equity_curve, list)`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:56): `assert run.total_return is not None`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:57): `assert 0.0 <= run.win_rate <= 1.0`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:79): `run = run_backtest(`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:84): `assert run.status == "ok"`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:142): `run = BacktestRun.objects.create(`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:146): `assert analyst_client.get(f"{self.URL}{run.pk}/").status_code == 404`
- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:138): `run = services.run_backtest(`
- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:148): `return Response(BacktestRunSerializer(run).data, status=201)`
- [apps/market/alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/alpaca_stream.py:248): `stream.run()`
- [apps/market/management/commands/purge_seed_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/purge_seed_prices.py:11): `"--dry-run",`
- [apps/market/management/commands/purge_seed_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/purge_seed_prices.py:33): `self.style.WARNING(f"[dry-run] Seed snapshots to delete: {count}")`
- [apps/market/management/commands/run_alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/run_alpaca_stream.py:21): `manager.run()`
- [apps/market/tests/test_alpaca_logic.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_alpaca_logic.py:54): `# Make stream.run fail to verify the catch block`
- [apps/market/tests/test_alpaca_logic.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_alpaca_logic.py:55): `mock_stream.run.side_effect = Exception("Alpaca Error")`
- ... 21 shown references truncated to first 20 matches

## `AlpacaStreamManager.run.monitor_symbols`

- Kind: `method`
- Defined: [apps/market/alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/alpaca_stream.py:227)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `run`
- Signature args: ``

### Static Usages

- [apps/market/alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/alpaca_stream.py:245): `monitor = threading.Thread(target=monitor_symbols, daemon=True)`

## `MarketConsumer.connect`

- Kind: `method`
- Defined: [apps/market/consumers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/consumers.py:19)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `MarketConsumer`
- Signature args: `self`

### Static Usages

- [apps/market/tests/test_consumer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_consumer.py:19): `connected, _ = await communicator.connect()`
- [apps/market/tests/test_consumer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_consumer.py:40): `connected, _ = await communicator.connect()`
- [apps/signals/consumers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/consumers.py:19): `async def connect(self):`
- [apps/signals/tests/test_consumer_auth.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_consumer_auth.py:19): `connected, _ = await communicator.connect()`
- [apps/signals/tests/test_consumer_auth.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_consumer_auth.py:29): `connected, _ = await communicator.connect()`
- [apps/signals/tests/test_consumer_auth.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_consumer_auth.py:38): `connected, _ = await communicator.connect()`
- [scripts/adhoc/scratch_ws.py](/home/super_user_zakaria/Dev/pfa/backend/scripts/adhoc/scratch_ws.py:8): `async with websockets.connect(uri) as websocket:`

## `MarketConsumer.disconnect`

- Kind: `method`
- Defined: [apps/market/consumers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/consumers.py:29)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `MarketConsumer`
- Signature args: `self, close_code`

### Static Usages

- [apps/market/tests/test_consumer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_consumer.py:33): `await communicator.disconnect()`
- [apps/market/tests/test_consumer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_consumer.py:42): `await communicator.disconnect()`
- [apps/signals/consumers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/consumers.py:36): `async def disconnect(self, close_code):`
- [apps/signals/tests/test_consumer_auth.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_consumer_auth.py:31): `await communicator.disconnect()`

## `MarketConsumer.market_update`

- Kind: `method`
- Defined: [apps/market/consumers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/consumers.py:41)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `MarketConsumer`
- Signature args: `self, event`
- Docstring: Called when group_send sends type='market.update'

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `MarketConsumer.receive_json`

- Kind: `method`
- Defined: [apps/market/consumers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/consumers.py:45)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `MarketConsumer`
- Signature args: `self, content, **kwargs`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `MarketConsumer._register_subscription`

- Kind: `method`
- Defined: [apps/market/consumers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/consumers.py:51)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `MarketConsumer`
- Signature args: `self`
- Decorators: `sync_to_async(thread_sensitive=False)`

### Static Usages

- [apps/market/consumers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/consumers.py:26): `self.subscription_task = asyncio.create_task(self._register_subscription())`

## `MarketConsumer._unregister_subscription`

- Kind: `method`
- Defined: [apps/market/consumers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/consumers.py:65)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `MarketConsumer`
- Signature args: `self`
- Decorators: `sync_to_async(thread_sensitive=False)`

### Static Usages

- [apps/market/consumers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/consumers.py:37): `await self._unregister_subscription()`

## `MarketConsumer._extend_subscription`

- Kind: `method`
- Defined: [apps/market/consumers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/consumers.py:71)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `MarketConsumer`
- Signature args: `self`
- Decorators: `sync_to_async(thread_sensitive=False)`

### Static Usages

- [apps/market/consumers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/consumers.py:48): `await self._extend_subscription()`

## `MarketConsumer._skip_threaded_registry_for_memory_tests`

- Kind: `method`
- Defined: [apps/market/consumers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/consumers.py:79)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `MarketConsumer`
- Signature args: ``
- Decorators: `staticmethod`

### Static Usages

- [apps/market/consumers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/consumers.py:52): `if self._skip_threaded_registry_for_memory_tests():`
- [apps/market/consumers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/consumers.py:66): `if self._skip_threaded_registry_for_memory_tests():`
- [apps/market/consumers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/consumers.py:72): `if self._skip_threaded_registry_for_memory_tests():`

## `MarketConsumer._skip_registry_for_tests`

- Kind: `method`
- Defined: [apps/market/consumers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/consumers.py:83)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `MarketConsumer`
- Signature args: ``
- Decorators: `staticmethod`

### Static Usages

- [apps/market/consumers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/consumers.py:25): `if not self._skip_registry_for_tests():`
- [apps/market/consumers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/consumers.py:36): `if not self._skip_registry_for_tests():`
- [apps/market/consumers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/consumers.py:47): `if not self._skip_registry_for_tests():`

## `Command.add_arguments`

- Kind: `method`
- Defined: [apps/market/management/commands/check_price_integrity.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/check_price_integrity.py:12)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `Command`
- Signature args: `self, parser`

### Static Usages

- [apps/market/management/commands/purge_seed_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/purge_seed_prices.py:9): `def add_arguments(self, parser):`
- [apps/signals/management/commands/train_signal_model.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/management/commands/train_signal_model.py:17): `def add_arguments(self, parser):`

## `Command.handle`

- Kind: `method`
- Defined: [apps/market/management/commands/check_price_integrity.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/check_price_integrity.py:26)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `Command`
- Signature args: `self, *args, **options`

### Static Usages

- [apps/market/management/commands/fetch_latest_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/fetch_latest_prices.py:8): `def handle(self, *args, **options):`
- [apps/market/management/commands/purge_seed_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/purge_seed_prices.py:22): `def handle(self, *args, **options):`
- [apps/market/management/commands/run_alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/run_alpaca_stream.py:8): `def handle(self, *args, **options):`
- [apps/pipeline/management/commands/setup_schedule.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/management/commands/setup_schedule.py:7): `def handle(self, *args, **options):`
- [apps/signals/management/commands/train_signal_model.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/management/commands/train_signal_model.py:26): `def handle(self, *args, **options):`
- [apps/signals/ml/trainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/ml/trainer.py:33): `Uses class weights to handle imbalanced data (Paper 4).`
- [apps/signals/tests/test_ml_trainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_trainer.py:32): `"""SMOTE or class weights should handle imbalanced classes."""`
- [apps/social/management/commands/run_news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/management/commands/run_news_stream.py:7): `def handle(self, *args, **options):`

## `Command.handle`

- Kind: `method`
- Defined: [apps/market/management/commands/fetch_latest_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/fetch_latest_prices.py:8)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `Command`
- Signature args: `self, *args, **options`

### Static Usages

- [apps/market/management/commands/check_price_integrity.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/check_price_integrity.py:26): `def handle(self, *args, **options):`
- [apps/market/management/commands/purge_seed_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/purge_seed_prices.py:22): `def handle(self, *args, **options):`
- [apps/market/management/commands/run_alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/run_alpaca_stream.py:8): `def handle(self, *args, **options):`
- [apps/pipeline/management/commands/setup_schedule.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/management/commands/setup_schedule.py:7): `def handle(self, *args, **options):`
- [apps/signals/management/commands/train_signal_model.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/management/commands/train_signal_model.py:26): `def handle(self, *args, **options):`
- [apps/signals/ml/trainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/ml/trainer.py:33): `Uses class weights to handle imbalanced data (Paper 4).`
- [apps/signals/tests/test_ml_trainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_trainer.py:32): `"""SMOTE or class weights should handle imbalanced classes."""`
- [apps/social/management/commands/run_news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/management/commands/run_news_stream.py:7): `def handle(self, *args, **options):`

## `Command.add_arguments`

- Kind: `method`
- Defined: [apps/market/management/commands/purge_seed_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/purge_seed_prices.py:9)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `Command`
- Signature args: `self, parser`

### Static Usages

- [apps/market/management/commands/check_price_integrity.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/check_price_integrity.py:12): `def add_arguments(self, parser):`
- [apps/signals/management/commands/train_signal_model.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/management/commands/train_signal_model.py:17): `def add_arguments(self, parser):`

## `Command.handle`

- Kind: `method`
- Defined: [apps/market/management/commands/purge_seed_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/purge_seed_prices.py:22)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `Command`
- Signature args: `self, *args, **options`

### Static Usages

- [apps/market/management/commands/check_price_integrity.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/check_price_integrity.py:26): `def handle(self, *args, **options):`
- [apps/market/management/commands/fetch_latest_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/fetch_latest_prices.py:8): `def handle(self, *args, **options):`
- [apps/market/management/commands/run_alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/run_alpaca_stream.py:8): `def handle(self, *args, **options):`
- [apps/pipeline/management/commands/setup_schedule.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/management/commands/setup_schedule.py:7): `def handle(self, *args, **options):`
- [apps/signals/management/commands/train_signal_model.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/management/commands/train_signal_model.py:26): `def handle(self, *args, **options):`
- [apps/signals/ml/trainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/ml/trainer.py:33): `Uses class weights to handle imbalanced data (Paper 4).`
- [apps/signals/tests/test_ml_trainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_trainer.py:32): `"""SMOTE or class weights should handle imbalanced classes."""`
- [apps/social/management/commands/run_news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/management/commands/run_news_stream.py:7): `def handle(self, *args, **options):`

## `Command.handle`

- Kind: `method`
- Defined: [apps/market/management/commands/run_alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/run_alpaca_stream.py:8)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `Command`
- Signature args: `self, *args, **options`

### Static Usages

- [apps/market/management/commands/check_price_integrity.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/check_price_integrity.py:26): `def handle(self, *args, **options):`
- [apps/market/management/commands/fetch_latest_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/fetch_latest_prices.py:8): `def handle(self, *args, **options):`
- [apps/market/management/commands/purge_seed_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/purge_seed_prices.py:22): `def handle(self, *args, **options):`
- [apps/pipeline/management/commands/setup_schedule.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/management/commands/setup_schedule.py:7): `def handle(self, *args, **options):`
- [apps/signals/management/commands/train_signal_model.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/management/commands/train_signal_model.py:26): `def handle(self, *args, **options):`
- [apps/signals/ml/trainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/ml/trainer.py:33): `Uses class weights to handle imbalanced data (Paper 4).`
- [apps/signals/tests/test_ml_trainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_trainer.py:32): `"""SMOTE or class weights should handle imbalanced classes."""`
- [apps/social/management/commands/run_news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/management/commands/run_news_stream.py:7): `def handle(self, *args, **options):`

## `PriceSnapshot.__str__`

- Kind: `method`
- Defined: [apps/market/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/models.py:33)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `PriceSnapshot`
- Signature args: `self`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TradeTick.__str__`

- Kind: `method`
- Defined: [apps/market/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/models.py:54)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TradeTick`
- Signature args: `self`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `ActiveMarketSubscription.__str__`

- Kind: `method`
- Defined: [apps/market/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/models.py:69)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `ActiveMarketSubscription`
- Signature args: `self`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestAlpacaStreamLogic.test_handle_bar`

- Kind: `method`
- Defined: [apps/market/tests/test_alpaca_logic.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_alpaca_logic.py:12)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestAlpacaStreamLogic`
- Signature args: `self, mock_push`
- Decorators: `patch('apps.market.alpaca_stream.push_market_update')`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestAlpacaStreamLogic.test_run_reconnect_loop`

- Kind: `method`
- Defined: [apps/market/tests/test_alpaca_logic.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_alpaca_logic.py:43)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestAlpacaStreamLogic`
- Signature args: `self, mock_stream_class`
- Decorators: `patch('alpaca.data.live.StockDataStream')`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestAlpacaStreamLogic.test_handle_trade_persists_tick_and_updates_minute_bar`

- Kind: `method`
- Defined: [apps/market/tests/test_alpaca_logic.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_alpaca_logic.py:70)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestAlpacaStreamLogic`
- Signature args: `self, mock_push`
- Decorators: `patch('apps.market.alpaca_stream.push_market_update')`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestAlpacaStreamLogic.test_get_active_symbols_removes_expired_subscriptions`

- Kind: `method`
- Defined: [apps/market/tests/test_alpaca_logic.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_alpaca_logic.py:109)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestAlpacaStreamLogic`
- Signature args: `self`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_market_clock_returns_shape._T.__init__`

- Kind: `method`
- Defined: [apps/market/tests/test_clock.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_clock.py:32)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `_T`
- Signature args: `self, value`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_market_clock_returns_shape._T.isoformat`

- Kind: `method`
- Defined: [apps/market/tests/test_clock.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_clock.py:35)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `_T`
- Signature args: `self`

### Static Usages

- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:242): `"ts": bucket_start.isoformat(),`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:243): `"bucket_start": bucket_start.isoformat(),`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:330): `"ts": snap.created_at.isoformat(), "side": "buy",`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:336): `"ts": snap.created_at.isoformat(), "side": "sell",`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:344): `equity_curve.append({"ts": snap.created_at.isoformat(), "equity": round(equity, 4)})`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:98): `"symbol": "AAPL", "start": base.isoformat(),`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:99): `"end": (base + timedelta(hours=6)).isoformat(),`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:107): `"symbol": "AAPL", "start": base.isoformat(),`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:108): `"end": (base + timedelta(hours=6)).isoformat(),`
- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:268): `"bucket": bucket.isoformat(),`
- [apps/events/bus.py](/home/super_user_zakaria/Dev/pfa/backend/apps/events/bus.py:25): `"timestamp": now().isoformat(),`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:27): `return {k: v.isoformat() if hasattr(v, "isoformat") else v for k, v in row.items()}`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:202): `s.created_at.isoformat(),`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:215): `"created_at": s.created_at.isoformat(),`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:260): `"created_at": s.created_at.isoformat(),`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:275): `"timestamp": p.timestamp.isoformat(),`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:291): `"posted_at": p.posted_at.isoformat() if p.posted_at else None,`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:306): `"created_at": a.created_at.isoformat(),`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:388): `t.ticker.symbol, t.side, t.quantity, str(t.price), t.executed_at.isoformat(),`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:398): `"executed_at": t.executed_at.isoformat(),`
- ... 21 shown references truncated to first 20 matches

## `test_prices_fetches_alpaca_history_when_no_live_rows.fetch_history`

- Kind: `method`
- Defined: [apps/market/tests/test_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_prices.py:53)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `test_prices_fetches_alpaca_history_when_no_live_rows`
- Signature args: `_symbol`

### Static Usages

- [apps/market/tests/test_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_prices.py:76): `mock_fetch.side_effect = fetch_history`

## `TickerPriceListView.get_queryset`

- Kind: `method`
- Defined: [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:112)
- Use case: Getter/helper function used to fetch or derive data.
- Parent class/context: `TickerPriceListView`
- Signature args: `self`

### Static Usages

- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:125): `def get_queryset(self):`
- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:155): `def get_queryset(self):`
- [apps/intelligence/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/views.py:21): `def get_queryset(self):`
- [apps/intelligence/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/views.py:57): `def get_queryset(self):`
- [apps/portfolio/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/views.py:259): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:47): `queryset = self.filter_queryset(self.get_queryset())`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:73): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:112): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:128): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:167): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:198): `def get_queryset(self):`
- [apps/social/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/views.py:22): `def get_queryset(self):`
- [apps/social/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/views.py:31): `def get_queryset(self):`
- [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:13): `def get_queryset(self):`
- [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:27): `def get_queryset(self):`
- [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:56): `def get_queryset(self):`

## `TickerIndicatorsView.get`

- Kind: `method`
- Defined: [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:134)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TickerIndicatorsView`
- Signature args: `self, request, symbol`
- Endpoint routes: `token/refresh/`

### Static Usages

- [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:47): `x_api_key = request.META.get("HTTP_X_API_KEY")`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:36): `('groups', models.ManyToManyField(blank=True, help_text='The groups this user belongs to. A user will get all permissions granted to each of their groups.', related_name='user_set', related_query_name='user', to='auth.gr`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:59): `email = data.get("email", "")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:32): `resp = auth_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:38): `resp = admin_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:49): `resp = admin_client.get("/api/auth/admin/users/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:32): `request = self.factory.get("/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:69): `request = self.factory.get("/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:16): `db_key = APIKey.objects.get(id=body["id"])`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:30): `list_resp = auth_client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:36): `assert APIKey.objects.get(id=key_id).is_active is False`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:53): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:70): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:87): `resp = client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:31): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:50): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:17): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:22): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:42): `resp = client.get("/api/audit/decisions/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:52): `resp = client.get("/api/audit/decisions/")`
- ... 21 shown references truncated to first 20 matches

## `TickerQuoteView.get`

- Kind: `method`
- Defined: [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:166)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TickerQuoteView`
- Signature args: `self, request, symbol`
- Endpoint routes: `token/refresh/`

### Static Usages

- [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:47): `x_api_key = request.META.get("HTTP_X_API_KEY")`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:36): `('groups', models.ManyToManyField(blank=True, help_text='The groups this user belongs to. A user will get all permissions granted to each of their groups.', related_name='user_set', related_query_name='user', to='auth.gr`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:59): `email = data.get("email", "")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:32): `resp = auth_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:38): `resp = admin_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:49): `resp = admin_client.get("/api/auth/admin/users/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:32): `request = self.factory.get("/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:69): `request = self.factory.get("/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:16): `db_key = APIKey.objects.get(id=body["id"])`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:30): `list_resp = auth_client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:36): `assert APIKey.objects.get(id=key_id).is_active is False`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:53): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:70): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:87): `resp = client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:31): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:50): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:17): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:22): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:42): `resp = client.get("/api/audit/decisions/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:52): `resp = client.get("/api/audit/decisions/")`
- ... 21 shown references truncated to first 20 matches

## `MarketClockView.get`

- Kind: `method`
- Defined: [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:193)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `MarketClockView`
- Signature args: `self, request`
- Endpoint routes: `token/refresh/`

### Static Usages

- [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:47): `x_api_key = request.META.get("HTTP_X_API_KEY")`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:36): `('groups', models.ManyToManyField(blank=True, help_text='The groups this user belongs to. A user will get all permissions granted to each of their groups.', related_name='user_set', related_query_name='user', to='auth.gr`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:59): `email = data.get("email", "")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:32): `resp = auth_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:38): `resp = admin_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:49): `resp = admin_client.get("/api/auth/admin/users/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:32): `request = self.factory.get("/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:69): `request = self.factory.get("/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:16): `db_key = APIKey.objects.get(id=body["id"])`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:30): `list_resp = auth_client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:36): `assert APIKey.objects.get(id=key_id).is_active is False`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:53): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:70): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:87): `resp = client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:31): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:50): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:17): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:22): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:42): `resp = client.get("/api/audit/decisions/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:52): `resp = client.get("/api/audit/decisions/")`
- ... 21 shown references truncated to first 20 matches

## `Command.handle`

- Kind: `method`
- Defined: [apps/pipeline/management/commands/setup_schedule.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/management/commands/setup_schedule.py:7)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `Command`
- Signature args: `self, *args, **options`

### Static Usages

- [apps/market/management/commands/check_price_integrity.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/check_price_integrity.py:26): `def handle(self, *args, **options):`
- [apps/market/management/commands/fetch_latest_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/fetch_latest_prices.py:8): `def handle(self, *args, **options):`
- [apps/market/management/commands/purge_seed_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/purge_seed_prices.py:22): `def handle(self, *args, **options):`
- [apps/market/management/commands/run_alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/run_alpaca_stream.py:8): `def handle(self, *args, **options):`
- [apps/signals/management/commands/train_signal_model.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/management/commands/train_signal_model.py:26): `def handle(self, *args, **options):`
- [apps/signals/ml/trainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/ml/trainer.py:33): `Uses class weights to handle imbalanced data (Paper 4).`
- [apps/signals/tests/test_ml_trainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_trainer.py:32): `"""SMOTE or class weights should handle imbalanced classes."""`
- [apps/social/management/commands/run_news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/management/commands/run_news_stream.py:7): `def handle(self, *args, **options):`

## `Portfolio.__str__`

- Kind: `method`
- Defined: [apps/portfolio/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/models.py:14)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `Portfolio`
- Signature args: `self`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `Position.__str__`

- Kind: `method`
- Defined: [apps/portfolio/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/models.py:27)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `Position`
- Signature args: `self`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `Trade.__str__`

- Kind: `method`
- Defined: [apps/portfolio/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/models.py:43)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `Trade`
- Signature args: `self`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestTradingFlow.test_buy_then_sell`

- Kind: `method`
- Defined: [apps/portfolio/tests/test_trading.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_trading.py:41)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestTradingFlow`
- Signature args: `self, auth_client, setup, user`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestTradingFlow.test_insufficient_funds`

- Kind: `method`
- Defined: [apps/portfolio/tests/test_trading.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_trading.py:55)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestTradingFlow`
- Signature args: `self, auth_client, setup`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestTradingFlow.test_sell_more_than_owned`

- Kind: `method`
- Defined: [apps/portfolio/tests/test_trading.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_trading.py:60)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestTradingFlow`
- Signature args: `self, auth_client, setup`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestTradingFlow.test_buy_limit_below_latest_price_does_not_execute`

- Kind: `method`
- Defined: [apps/portfolio/tests/test_trading.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_trading.py:65)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestTradingFlow`
- Signature args: `self, auth_client, setup, user`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestTradingFlow.test_buy_limit_at_latest_price_executes`

- Kind: `method`
- Defined: [apps/portfolio/tests/test_trading.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_trading.py:76)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestTradingFlow`
- Signature args: `self, auth_client, setup, user`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestTradingFlow.test_sell_limit_above_latest_price_does_not_execute`

- Kind: `method`
- Defined: [apps/portfolio/tests/test_trading.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_trading.py:85)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestTradingFlow`
- Signature args: `self, auth_client, setup, user`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestUserPortfolio.test_get_portfolio_creates_if_missing`

- Kind: `method`
- Defined: [apps/portfolio/tests/test_user_portfolio.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_user_portfolio.py:27)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestUserPortfolio`
- Signature args: `self, auth_client, user`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestUserPortfolio.test_portfolio_isolation`

- Kind: `method`
- Defined: [apps/portfolio/tests/test_user_portfolio.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_user_portfolio.py:32)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestUserPortfolio`
- Signature args: `self, auth_client, user, db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestUserPortfolio.test_unauthenticated_rejected`

- Kind: `method`
- Defined: [apps/portfolio/tests/test_user_portfolio.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_user_portfolio.py:40)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestUserPortfolio`
- Signature args: `self`

### Static Usages

- [apps/strategies/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/tests/test_views.py:91): `def test_unauthenticated_rejected(self):`
- [apps/tickers/tests/test_watchlist.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/tests/test_watchlist.py:55): `def test_unauthenticated_rejected(self, ticker):`

## `PortfolioView.get`

- Kind: `method`
- Defined: [apps/portfolio/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/views.py:64)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `PortfolioView`
- Signature args: `self, request`
- Endpoint routes: `token/refresh/`

### Static Usages

- [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:47): `x_api_key = request.META.get("HTTP_X_API_KEY")`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:36): `('groups', models.ManyToManyField(blank=True, help_text='The groups this user belongs to. A user will get all permissions granted to each of their groups.', related_name='user_set', related_query_name='user', to='auth.gr`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:59): `email = data.get("email", "")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:32): `resp = auth_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:38): `resp = admin_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:49): `resp = admin_client.get("/api/auth/admin/users/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:32): `request = self.factory.get("/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:69): `request = self.factory.get("/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:16): `db_key = APIKey.objects.get(id=body["id"])`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:30): `list_resp = auth_client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:36): `assert APIKey.objects.get(id=key_id).is_active is False`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:53): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:70): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:87): `resp = client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:31): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:50): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:17): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:22): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:42): `resp = client.get("/api/audit/decisions/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:52): `resp = client.get("/api/audit/decisions/")`
- ... 21 shown references truncated to first 20 matches

## `BuyView.post`

- Kind: `method`
- Defined: [apps/portfolio/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/views.py:73)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `BuyView`
- Signature args: `self, request`

### Static Usages

- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:11): `tries to render message templates during the post-login flow.`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:10): `resp = client.post("/api/auth/registration/", {`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:22): `resp = client.post("/api/auth/registration/", {`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:8): `resp = auth_client.post("/api/auth/api-keys/", {`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:23): `create_resp = auth_client.post("/api/auth/api-keys/", {`
- [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:10): `response = auth_client.post("/api/auth/password/change/", {})`
- [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:16): `response = client.post("/api/auth/password/reset/", {"email": "x@y.com"})`
- [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:23): `response = APIClient().post(`
- [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:38): `response = client.post(`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:61): `resp = client.post("/api/auth/token/refresh/", {"refresh": str(refresh)})`
- [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:28): `@method_decorator(ratelimit(key="ip", rate="20/m", method="POST", block=True), name="post")`
- [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:38): `@method_decorator(ratelimit(key="ip", rate="20/m", method="POST", block=True), name="post")`
- [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:152): `def post(self, request):`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:93): `assert APIClient().post(self.URL).status_code == 401`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:102): `assert auth_client.post(self.URL, body, format="json").status_code == 403`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:111): `response = analyst_client.post(self.URL, body, format="json")`
- [apps/intelligence/tests/test_memory.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_memory.py:58): `content=f"post {i}",`
- [apps/intelligence/tests/test_memory.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_memory.py:59): `cleaned_text=f"post {i}",`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:60): `logger.warning("%s returned incomplete post for %s", fetcher.__class__.__name__, symbol)`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:86): `texts = [post.cleaned_text or post.content for post in unscored]`
- ... 21 shown references truncated to first 20 matches

## `SellView.post`

- Kind: `method`
- Defined: [apps/portfolio/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/views.py:148)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `SellView`
- Signature args: `self, request`

### Static Usages

- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:11): `tries to render message templates during the post-login flow.`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:10): `resp = client.post("/api/auth/registration/", {`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:22): `resp = client.post("/api/auth/registration/", {`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:8): `resp = auth_client.post("/api/auth/api-keys/", {`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:23): `create_resp = auth_client.post("/api/auth/api-keys/", {`
- [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:10): `response = auth_client.post("/api/auth/password/change/", {})`
- [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:16): `response = client.post("/api/auth/password/reset/", {"email": "x@y.com"})`
- [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:23): `response = APIClient().post(`
- [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:38): `response = client.post(`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:61): `resp = client.post("/api/auth/token/refresh/", {"refresh": str(refresh)})`
- [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:28): `@method_decorator(ratelimit(key="ip", rate="20/m", method="POST", block=True), name="post")`
- [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:38): `@method_decorator(ratelimit(key="ip", rate="20/m", method="POST", block=True), name="post")`
- [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:152): `def post(self, request):`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:93): `assert APIClient().post(self.URL).status_code == 401`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:102): `assert auth_client.post(self.URL, body, format="json").status_code == 403`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:111): `response = analyst_client.post(self.URL, body, format="json")`
- [apps/intelligence/tests/test_memory.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_memory.py:58): `content=f"post {i}",`
- [apps/intelligence/tests/test_memory.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_memory.py:59): `cleaned_text=f"post {i}",`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:60): `logger.warning("%s returned incomplete post for %s", fetcher.__class__.__name__, symbol)`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:86): `texts = [post.cleaned_text or post.content for post in unscored]`
- ... 21 shown references truncated to first 20 matches

## `PortfolioSummaryView.get`

- Kind: `method`
- Defined: [apps/portfolio/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/views.py:227)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `PortfolioSummaryView`
- Signature args: `self, request`
- Endpoint routes: `token/refresh/`

### Static Usages

- [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:47): `x_api_key = request.META.get("HTTP_X_API_KEY")`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:36): `('groups', models.ManyToManyField(blank=True, help_text='The groups this user belongs to. A user will get all permissions granted to each of their groups.', related_name='user_set', related_query_name='user', to='auth.gr`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:59): `email = data.get("email", "")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:32): `resp = auth_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:38): `resp = admin_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:49): `resp = admin_client.get("/api/auth/admin/users/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:32): `request = self.factory.get("/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:69): `request = self.factory.get("/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:16): `db_key = APIKey.objects.get(id=body["id"])`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:30): `list_resp = auth_client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:36): `assert APIKey.objects.get(id=key_id).is_active is False`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:53): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:70): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:87): `resp = client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:31): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:50): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:17): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:22): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:42): `resp = client.get("/api/audit/decisions/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:52): `resp = client.get("/api/audit/decisions/")`
- ... 21 shown references truncated to first 20 matches

## `TradeListView.get_queryset`

- Kind: `method`
- Defined: [apps/portfolio/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/views.py:259)
- Use case: Getter/helper function used to fetch or derive data.
- Parent class/context: `TradeListView`
- Signature args: `self`

### Static Usages

- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:125): `def get_queryset(self):`
- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:155): `def get_queryset(self):`
- [apps/intelligence/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/views.py:21): `def get_queryset(self):`
- [apps/intelligence/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/views.py:57): `def get_queryset(self):`
- [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:112): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:47): `queryset = self.filter_queryset(self.get_queryset())`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:73): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:112): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:128): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:167): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:198): `def get_queryset(self):`
- [apps/social/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/views.py:22): `def get_queryset(self):`
- [apps/social/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/views.py:31): `def get_queryset(self):`
- [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:13): `def get_queryset(self):`
- [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:27): `def get_queryset(self):`
- [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:56): `def get_queryset(self):`

## `SentimentScorer.__new__`

- Kind: `method`
- Defined: [apps/sentiment/scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/scorer.py:13)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `SentimentScorer`
- Signature args: `cls`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `SentimentScorer._load`

- Kind: `method`
- Defined: [apps/sentiment/scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/scorer.py:19)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `SentimentScorer`
- Signature args: `self`

### Static Usages

- [apps/sentiment/scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/scorer.py:61): `self._load()`
- [apps/sentiment/scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/scorer.py:82): `self._load()`
- [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:26): `with patch.object(scorer, "_load"):`
- [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:37): `with patch.object(scorer, "_load"):`
- [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:47): `with patch.object(scorer, "_load"):`
- [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:58): `with patch.object(scorer, "_load"):`
- [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:70): `with patch.object(scorer, "_load"):`
- [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:83): `with patch.object(scorer, "_load"):`
- [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:92): `with patch.object(scorer, "_load"):`
- [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:103): `with patch.object(scorer, "_load"):`
- [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:112): `with patch.object(scorer, "_load"):`
- [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:141): `with patch.object(scorer, "_load"):`
- [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:154): `with patch.object(scorer, "_load"):`
- [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:163): `with patch.object(scorer, "_load"):`
- [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:172): `with patch.object(scorer, "_load"):`
- [scripts/adhoc/pipeline_out_probe.py](/home/super_user_zakaria/Dev/pfa/backend/scripts/adhoc/pipeline_out_probe.py:3): `scorer._load()`

## `SentimentScorer._parse_result`

- Kind: `method`
- Defined: [apps/sentiment/scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/scorer.py:33)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `SentimentScorer`
- Signature args: `self, result`
- Docstring: Parse a single FinBERT output into a detail dict.

### Static Usages

- [apps/sentiment/scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/scorer.py:64): `return self._parse_result(results)`
- [apps/sentiment/scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/scorer.py:85): `return [self._parse_result(result) for result in all_results]`

## `SentimentScorer.score_detail`

- Kind: `method`
- Defined: [apps/sentiment/scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/scorer.py:56)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `SentimentScorer`
- Signature args: `self, text`
- Docstring: Returns dict with all probabilities and classification: {positive_prob, negative_prob, neutral_prob, composite_score, label}

### Static Usages

- [apps/sentiment/scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/scorer.py:9): `"""Singleton FinBERT scorer. Call score(), score_detail(), or score_batch()."""`
- [apps/sentiment/scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/scorer.py:72): `detail = self.score_detail(text)`
- [apps/sentiment/scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/scorer.py:78): `Returns list of detail dicts (same format as score_detail).`
- [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:64): `# --- Phase 1.2: score_detail and batch scoring tests ---`
- [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:71): `detail = scorer.score_detail("AAPL is great")`
- [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:84): `detail = scorer.score_detail("test text")`
- [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:93): `detail = scorer.score_detail("bullish text")`
- [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:104): `detail = scorer.score_detail("crash coming")`
- [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:113): `detail = scorer.score_detail("sideways trading")`

## `SentimentScorer.score`

- Kind: `method`
- Defined: [apps/sentiment/scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/scorer.py:66)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `SentimentScorer`
- Signature args: `self, text`
- Docstring: Returns (score, label). score in [-1, 1] = positive_prob - negative_prob label in {bullish, bearish, neutral}

### Static Usages

- [apps/intelligence/detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/detector.py:46): `score = compute_pump_score(z, sentiment_delta, consistency)`
- [apps/intelligence/detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/detector.py:47): `if score <= PUMP_SCORE_THRESHOLD or post_count < MIN_POST_COUNT:`
- [apps/intelligence/detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/detector.py:51): `confidence = max(0.0, min(1.0, score / 6.0))`
- [apps/intelligence/detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/detector.py:61): `"pump_score": score,`
- [apps/intelligence/tests/test_detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_detector.py:43): `score = compute_pump_score(`
- [apps/intelligence/tests/test_detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_detector.py:47): `assert score == pytest.approx(4.0 + 0.8 - 0.2)`
- [apps/intelligence/tests/test_detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_detector.py:51): `score = compute_pump_score(volume_z=3.0, sentiment_delta=0.5, consistency=0.5)`
- [apps/intelligence/tests/test_detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_detector.py:52): `assert score == pytest.approx(3.0)`
- [apps/intelligence/tests/test_detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_detector.py:56): `"""High consistency (organic market move) → lower pump score."""`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:20): `4. Batch score unscored posts with FinBERT`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:83): `# Step 4: Batch score unscored posts`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:221): `# score_batch should be called once with all texts, not score() called 3 times`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:223): `assert MockScorer.return_value.score.call_count == 0`
- [apps/sentiment/scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/scorer.py:9): `"""Singleton FinBERT scorer. Call score(), score_detail(), or score_batch()."""`
- [apps/sentiment/scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/scorer.py:35): `scores = {r["label"].lower(): r["score"] for r in result}`
- [apps/sentiment/scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/scorer.py:68): `Returns (score, label).`
- [apps/sentiment/scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/scorer.py:69): `score in [-1, 1] = positive_prob - negative_prob`
- [apps/sentiment/scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/scorer.py:77): `Batch score texts using a single pipeline call.`
- [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:11): `{"label": "Positive", "score": positive},`
- [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:12): `{"label": "Negative", "score": negative},`
- ... 21 shown references truncated to first 20 matches

## `SentimentScorer.score_batch`

- Kind: `method`
- Defined: [apps/sentiment/scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/scorer.py:75)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `SentimentScorer`
- Signature args: `self, texts`
- Docstring: Batch score texts using a single pipeline call. Returns list of detail dicts (same format as score_detail).

### Static Usages

- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:88): `details = scorer.score_batch(texts)`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:39): `MockScorer.return_value.score_batch.return_value = [`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:82): `MockScorer.return_value.score_batch.return_value = [`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:113): `MockScorer.return_value.score_batch.return_value = [`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:137): `MockScorer.return_value.score_batch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:169): `MockScorer.return_value.score_batch.return_value = [`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:213): `MockScorer.return_value.score_batch.return_value = [`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:221): `# score_batch should be called once with all texts, not score() called 3 times`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:222): `MockScorer.return_value.score_batch.assert_called_once()`
- [apps/sentiment/scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/scorer.py:9): `"""Singleton FinBERT scorer. Call score(), score_detail(), or score_batch()."""`
- [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:142): `batch_results = scorer.score_batch(["bullish text", "bearish text"])`
- [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:155): `scorer.score_batch(["text1", "text2", "text3"])`
- [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:164): `result = scorer.score_batch([])`
- [scripts/adhoc/check_model.py](/home/super_user_zakaria/Dev/pfa/backend/scripts/adhoc/check_model.py:18): `results = scorer.score_batch(test_texts)`

## `SignalConsumer._user_from_token`

- Kind: `method`
- Defined: [apps/signals/consumers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/consumers.py:14)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `SignalConsumer`
- Signature args: `token`
- Decorators: `staticmethod, sync_to_async`

### Static Usages

- [apps/signals/consumers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/consumers.py:26): `user = await self._user_from_token(token)`

## `SignalConsumer.connect`

- Kind: `method`
- Defined: [apps/signals/consumers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/consumers.py:19)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `SignalConsumer`
- Signature args: `self`

### Static Usages

- [apps/market/consumers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/consumers.py:19): `async def connect(self):`
- [apps/market/tests/test_consumer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_consumer.py:19): `connected, _ = await communicator.connect()`
- [apps/market/tests/test_consumer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_consumer.py:40): `connected, _ = await communicator.connect()`
- [apps/signals/tests/test_consumer_auth.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_consumer_auth.py:19): `connected, _ = await communicator.connect()`
- [apps/signals/tests/test_consumer_auth.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_consumer_auth.py:29): `connected, _ = await communicator.connect()`
- [apps/signals/tests/test_consumer_auth.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_consumer_auth.py:38): `connected, _ = await communicator.connect()`
- [scripts/adhoc/scratch_ws.py](/home/super_user_zakaria/Dev/pfa/backend/scripts/adhoc/scratch_ws.py:8): `async with websockets.connect(uri) as websocket:`

## `SignalConsumer.disconnect`

- Kind: `method`
- Defined: [apps/signals/consumers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/consumers.py:36)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `SignalConsumer`
- Signature args: `self, close_code`

### Static Usages

- [apps/market/consumers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/consumers.py:29): `async def disconnect(self, close_code):`
- [apps/market/tests/test_consumer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_consumer.py:33): `await communicator.disconnect()`
- [apps/market/tests/test_consumer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_consumer.py:42): `await communicator.disconnect()`
- [apps/signals/tests/test_consumer_auth.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_consumer_auth.py:31): `await communicator.disconnect()`

## `SignalConsumer.signal_new`

- Kind: `method`
- Defined: [apps/signals/consumers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/consumers.py:39)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `SignalConsumer`
- Signature args: `self, event`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `Command.add_arguments`

- Kind: `method`
- Defined: [apps/signals/management/commands/train_signal_model.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/management/commands/train_signal_model.py:17)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `Command`
- Signature args: `self, parser`

### Static Usages

- [apps/market/management/commands/check_price_integrity.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/check_price_integrity.py:12): `def add_arguments(self, parser):`
- [apps/market/management/commands/purge_seed_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/purge_seed_prices.py:9): `def add_arguments(self, parser):`

## `Command.handle`

- Kind: `method`
- Defined: [apps/signals/management/commands/train_signal_model.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/management/commands/train_signal_model.py:26)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `Command`
- Signature args: `self, *args, **options`

### Static Usages

- [apps/market/management/commands/check_price_integrity.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/check_price_integrity.py:26): `def handle(self, *args, **options):`
- [apps/market/management/commands/fetch_latest_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/fetch_latest_prices.py:8): `def handle(self, *args, **options):`
- [apps/market/management/commands/purge_seed_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/purge_seed_prices.py:22): `def handle(self, *args, **options):`
- [apps/market/management/commands/run_alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/run_alpaca_stream.py:8): `def handle(self, *args, **options):`
- [apps/pipeline/management/commands/setup_schedule.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/management/commands/setup_schedule.py:7): `def handle(self, *args, **options):`
- [apps/signals/ml/trainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/ml/trainer.py:33): `Uses class weights to handle imbalanced data (Paper 4).`
- [apps/signals/tests/test_ml_trainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_trainer.py:32): `"""SMOTE or class weights should handle imbalanced classes."""`
- [apps/social/management/commands/run_news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/management/commands/run_news_stream.py:7): `def handle(self, *args, **options):`

## `SignalExplainer.explain_prediction`

- Kind: `method`
- Defined: [apps/signals/ml/explainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/ml/explainer.py:18)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `SignalExplainer`
- Signature args: `self, model, X, feature_names, top_n`
- Docstring: Explain a single prediction using TreeSHAP. Returns feature importances and top contributing features.

### Static Usages

- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:144): `explanation = SignalExplainer().explain_prediction(model, X, FEATURE_NAMES)`
- [apps/signals/tests/test_explainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_explainer.py:25): `result = explainer.explain_prediction(model, X[:1], feature_names)`
- [apps/signals/tests/test_explainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_explainer.py:33): `result = explainer.explain_prediction(model, X[:1], feature_names)`
- [apps/signals/tests/test_explainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_explainer.py:41): `result = explainer.explain_prediction(model, X[:1], feature_names, top_n=3)`

## `SignalExplainer.global_feature_importance`

- Kind: `method`
- Defined: [apps/signals/ml/explainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/ml/explainer.py:64)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `SignalExplainer`
- Signature args: `self, model, X_background, feature_names`
- Docstring: Mean |SHAP| across a background dataset.

### Static Usages

- [apps/signals/tests/test_explainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_explainer.py:52): `result = explainer.global_feature_importance(model, X[:50], feature_names)`

## `SignalPredictor.__init__`

- Kind: `method`
- Defined: [apps/signals/ml/predictor.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/ml/predictor.py:19)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `SignalPredictor`
- Signature args: `self, model_dir`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `SignalPredictor._load_model`

- Kind: `method`
- Defined: [apps/signals/ml/predictor.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/ml/predictor.py:24)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `SignalPredictor`
- Signature args: `self, ticker_symbol`
- Docstring: Load model for ticker, with caching.

### Static Usages

- [apps/signals/ml/predictor.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/ml/predictor.py:57): `model = self._load_model(ticker_symbol)`
- [apps/signals/ml/predictor.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/ml/predictor.py:82): `return self._load_model(ticker_symbol)`

## `SignalPredictor.predict`

- Kind: `method`
- Defined: [apps/signals/ml/predictor.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/ml/predictor.py:41)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `SignalPredictor`
- Signature args: `self, ticker_symbol, feature_vector, fallback_signal, fallback_sentiment`
- Docstring: Predict signal using ML model. Falls back to rule-based if: - No trained model exists - Feature vector is None/empty - Prediction fails

### Static Usages

- [apps/analytics/timesfm_service.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/timesfm_service.py:82): `horizon: Number of future days to predict (max 128).`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:125): `ml_result = predictor.predict(`
- [apps/signals/ml/explainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/ml/explainer.py:34): `prediction = model.predict(X)[0]`
- [apps/signals/ml/predictor.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/ml/predictor.py:63): `prediction = model.predict(X)[0]`
- [apps/signals/ml/trainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/ml/trainer.py:62): `predictions = model.predict(X)`
- [apps/signals/tests/test_ml_predictor.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_predictor.py:31): `result = predictor.predict("AAPL", feature_vector)`
- [apps/signals/tests/test_ml_predictor.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_predictor.py:41): `result = predictor.predict(`
- [apps/signals/tests/test_ml_predictor.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_predictor.py:50): `result = predictor.predict("AAPL", None, fallback_signal="SELL", fallback_sentiment=-0.5)`
- [apps/signals/tests/test_ml_predictor.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_predictor.py:62): `result = predictor.predict("AAPL", fv)`
- [apps/signals/tests/test_ml_trainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_trainer.py:25): `# Model should be able to predict`
- [apps/signals/tests/test_ml_trainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_trainer.py:26): `predictions = model.predict(X[:5])`
- [apps/signals/tests/test_ml_trainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_trainer.py:57): `predictions_before = model.predict(X[:10])`
- [apps/signals/tests/test_ml_trainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_trainer.py:65): `predictions_after = loaded_model.predict(X[:10])`

## `SignalPredictor.get_model`

- Kind: `method`
- Defined: [apps/signals/ml/predictor.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/ml/predictor.py:80)
- Use case: Getter/helper function used to fetch or derive data.
- Parent class/context: `SignalPredictor`
- Signature args: `self, ticker_symbol`
- Docstring: Return loaded model for ticker, or None if not available.

### Static Usages

- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:141): `model = predictor.get_model(symbol)`

## `SignalPredictor._fallback`

- Kind: `method`
- Defined: [apps/signals/ml/predictor.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/ml/predictor.py:84)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `SignalPredictor`
- Signature args: `self, signal, sentiment`
- Docstring: Rule-based fallback result.

### Static Usages

- [apps/signals/ml/predictor.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/ml/predictor.py:55): `return self._fallback(fallback_signal, fallback_sentiment)`
- [apps/signals/ml/predictor.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/ml/predictor.py:59): `return self._fallback(fallback_signal, fallback_sentiment)`
- [apps/signals/ml/predictor.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/ml/predictor.py:78): `return self._fallback(fallback_signal, fallback_sentiment)`

## `SignalModelTrainer.train_xgboost`

- Kind: `method`
- Defined: [apps/signals/ml/trainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/ml/trainer.py:30)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `SignalModelTrainer`
- Signature args: `self, X, y`
- Docstring: Train an XGBoost classifier for 3-class signal prediction. Uses class weights to handle imbalanced data (Paper 4).

### Static Usages

- [apps/signals/management/commands/train_signal_model.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/management/commands/train_signal_model.py:84): `model = trainer.train_xgboost(X, y)`
- [apps/signals/tests/test_explainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_explainer.py:18): `model = trainer.train_xgboost(X, y)`
- [apps/signals/tests/test_ml_predictor.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_predictor.py:19): `model = trainer.train_xgboost(X, y)`
- [apps/signals/tests/test_ml_trainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_trainer.py:23): `model = trainer.train_xgboost(X, y)`
- [apps/signals/tests/test_ml_trainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_trainer.py:38): `model = trainer.train_xgboost(X, y)`
- [apps/signals/tests/test_ml_trainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_trainer.py:45): `model = trainer.train_xgboost(X[:200], y[:200])`
- [apps/signals/tests/test_ml_trainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_trainer.py:56): `model = trainer.train_xgboost(X, y)`
- [apps/signals/tests/test_ml_trainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_trainer.py:74): `trainer.train_xgboost(X, y)`
- [apps/signals/tests/test_ml_trainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_trainer.py:80): `model = trainer.train_xgboost(X, y)`
- [apps/signals/tests/test_train_signal_model_command.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_train_signal_model_command.py:41): `patch("apps.signals.ml.trainer.SignalModelTrainer.train_xgboost", fake_train),`

## `SignalModelTrainer.evaluate`

- Kind: `method`
- Defined: [apps/signals/ml/trainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/ml/trainer.py:60)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `SignalModelTrainer`
- Signature args: `self, model, X, y`
- Docstring: Evaluate model and return accuracy and macro F1.

### Static Usages

- [apps/pipeline/tests/test_beat_schedule.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_beat_schedule.py:23): `entry = settings.CELERY_BEAT_SCHEDULE["signals-evaluate-accuracy-hourly"]`
- [apps/signals/management/commands/train_signal_model.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/management/commands/train_signal_model.py:88): `metrics = trainer.evaluate(model, X[split:], y[split:])`
- [apps/signals/ml/trainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/ml/trainer.py:28): `"""Train and evaluate XGBoost signal prediction models."""`
- [apps/signals/tests/test_ml_trainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_trainer.py:46): `metrics = trainer.evaluate(model, X[200:], y[200:])`
- [apps/signals/tests/test_train_signal_model_command.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_train_signal_model_command.py:43): `"apps.signals.ml.trainer.SignalModelTrainer.evaluate",`
- [config/settings/base.py](/home/super_user_zakaria/Dev/pfa/backend/config/settings/base.py:125): `"signals-evaluate-accuracy-hourly": {`

## `SignalModelTrainer.save_model`

- Kind: `method`
- Defined: [apps/signals/ml/trainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/ml/trainer.py:68)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `SignalModelTrainer`
- Signature args: `self, model, path`
- Docstring: Save trained model to disk.

### Static Usages

- [apps/signals/management/commands/train_signal_model.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/management/commands/train_signal_model.py:96): `trainer.save_model(model, path)`
- [apps/signals/tests/test_ml_predictor.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_predictor.py:23): `trainer.save_model(model, path)`
- [apps/signals/tests/test_ml_trainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_trainer.py:61): `trainer.save_model(model, path)`
- [apps/signals/tests/test_train_signal_model_command.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_train_signal_model_command.py:46): `patch("apps.signals.ml.trainer.SignalModelTrainer.save_model"),`

## `SignalModelTrainer.load_model`

- Kind: `method`
- Defined: [apps/signals/ml/trainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/ml/trainer.py:73)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `SignalModelTrainer`
- Signature args: `self, path`
- Docstring: Load trained model from disk.

### Static Usages

- [apps/signals/ml/predictor.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/ml/predictor.py:34): `model = self._trainer.load_model(path)`
- [apps/signals/tests/test_ml_trainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_trainer.py:64): `loaded_model = trainer.load_model(path)`

## `SignalSnapshot.__str__`

- Kind: `method`
- Defined: [apps/signals/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/models.py:37)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `SignalSnapshot`
- Signature args: `self`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `AlertFlag.__str__`

- Kind: `method`
- Defined: [apps/signals/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/models.py:64)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `AlertFlag`
- Signature args: `self`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `SignalAccuracy.__str__`

- Kind: `method`
- Defined: [apps/signals/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/models.py:81)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `SignalAccuracy`
- Signature args: `self`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `DecisionLog.__str__`

- Kind: `method`
- Defined: [apps/signals/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/models.py:102)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `DecisionLog`
- Signature args: `self`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestSignalAccuracy.test_evaluate_correct_buy_signal`

- Kind: `method`
- Defined: [apps/signals/tests/test_accuracy.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_accuracy.py:19)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestSignalAccuracy`
- Signature args: `self, ticker`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestSignalAccuracy.test_skips_already_evaluated`

- Kind: `method`
- Defined: [apps/signals/tests/test_accuracy.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_accuracy.py:45)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestSignalAccuracy`
- Signature args: `self, ticker`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestDecisionAudit.test_admin_can_list_decisions`

- Kind: `method`
- Defined: [apps/signals/tests/test_audit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_audit.py:42)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestDecisionAudit`
- Signature args: `self, admin_client`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestDecisionAudit.test_regular_user_denied`

- Kind: `method`
- Defined: [apps/signals/tests/test_audit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_audit.py:46)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestDecisionAudit`
- Signature args: `self, user_client`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestDecisionAudit.test_unauthenticated_denied`

- Kind: `method`
- Defined: [apps/signals/tests/test_audit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_audit.py:50)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestDecisionAudit`
- Signature args: `self`

### Static Usages

- [apps/export/tests/test_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/tests/test_export.py:52): `def test_unauthenticated_denied(self, ticker):`

## `TestDecisionAudit.test_list_is_paginated_and_filterable`

- Kind: `method`
- Defined: [apps/signals/tests/test_audit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_audit.py:55)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestDecisionAudit`
- Signature args: `self, admin_client`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestDecisionLogListPerms._seed`

- Kind: `method`
- Defined: [apps/signals/tests/test_decision_log_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_decision_log_permissions.py:10)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestDecisionLogListPerms`
- Signature args: `self, ticker`

### Static Usages

- [apps/intelligence/tests/test_mood_endpoint.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_mood_endpoint.py:12): `def _seed(self, ticker):`
- [apps/intelligence/tests/test_mood_endpoint.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_mood_endpoint.py:27): `self._seed(ticker)`
- [apps/intelligence/tests/test_mood_endpoint.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_mood_endpoint.py:37): `self._seed(ticker)`
- [apps/intelligence/tests/test_mood_endpoint.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_mood_endpoint.py:38): `self._seed(other)`
- [apps/signals/tests/test_decision_log_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_decision_log_permissions.py:28): `self._seed(ticker)`
- [apps/signals/tests/test_decision_log_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_decision_log_permissions.py:32): `self._seed(ticker)`

## `TestDecisionLogListPerms.test_anon_401`

- Kind: `method`
- Defined: [apps/signals/tests/test_decision_log_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_decision_log_permissions.py:20)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestDecisionLogListPerms`
- Signature args: `self`

### Static Usages

- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:91): `def test_anon_401(self):`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:8): `def test_anon_401(self):`

## `TestDecisionLogListPerms.test_user_403`

- Kind: `method`
- Defined: [apps/signals/tests/test_decision_log_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_decision_log_permissions.py:24)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestDecisionLogListPerms`
- Signature args: `self, auth_client`

### Static Usages

- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:95): `def test_user_403(self, auth_client, deterministic_setup):`
- [apps/analytics/tests/test_bulk_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_bulk_export.py:13): `def test_user_403(self, auth_client):`
- [apps/analytics/tests/test_correlation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_correlation.py:24): `def test_user_403(self, auth_client):`
- [apps/analytics/tests/test_sector_rollup.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sector_rollup.py:25): `def test_user_403(self, auth_client):`
- [apps/analytics/tests/test_sentiment_leaderboard.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sentiment_leaderboard.py:25): `def test_user_403(self, auth_client):`
- [apps/analytics/tests/test_signal_heatmap.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_signal_heatmap.py:15): `def test_user_403(self, auth_client):`
- [apps/analytics/tests/test_top_movers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_top_movers.py:33): `def test_user_403(self, auth_client):`
- [apps/intelligence/tests/test_mood_endpoint.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_mood_endpoint.py:20): `def test_user_403(self, auth_client):`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:12): `def test_user_403(self, auth_client):`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:26): `def test_user_403(self, auth_client):`

## `TestDecisionLogListPerms.test_analyst_200`

- Kind: `method`
- Defined: [apps/signals/tests/test_decision_log_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_decision_log_permissions.py:27)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestDecisionLogListPerms`
- Signature args: `self, analyst_client, ticker`

### Static Usages

- [apps/analytics/tests/test_bulk_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_bulk_export.py:16): `def test_analyst_200(self, analyst_client):`
- [apps/analytics/tests/test_top_movers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_top_movers.py:36): `def test_analyst_200(self, analyst_client):`
- [apps/intelligence/tests/test_mood_endpoint.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_mood_endpoint.py:23): `def test_analyst_200(self, analyst_client):`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:15): `def test_analyst_200(self, analyst_client):`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:29): `def test_analyst_200(self, analyst_client):`
- [apps/signals/tests/test_decision_log_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_decision_log_permissions.py:38): `def test_analyst_200(self, analyst_client, ticker):`

## `TestDecisionLogListPerms.test_admin_200`

- Kind: `method`
- Defined: [apps/signals/tests/test_decision_log_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_decision_log_permissions.py:31)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestDecisionLogListPerms`
- Signature args: `self, admin_client, ticker`

### Static Usages

- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:18): `def test_admin_200(self, admin_client):`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:32): `def test_admin_200(self, admin_client):`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:51): `def test_admin_200(self, admin_client, ticker):`

## `TestDecisionLogDetailPerms.test_analyst_200`

- Kind: `method`
- Defined: [apps/signals/tests/test_decision_log_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_decision_log_permissions.py:38)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestDecisionLogDetailPerms`
- Signature args: `self, analyst_client, ticker`

### Static Usages

- [apps/analytics/tests/test_bulk_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_bulk_export.py:16): `def test_analyst_200(self, analyst_client):`
- [apps/analytics/tests/test_top_movers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_top_movers.py:36): `def test_analyst_200(self, analyst_client):`
- [apps/intelligence/tests/test_mood_endpoint.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_mood_endpoint.py:23): `def test_analyst_200(self, analyst_client):`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:15): `def test_analyst_200(self, analyst_client):`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:29): `def test_analyst_200(self, analyst_client):`
- [apps/signals/tests/test_decision_log_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_decision_log_permissions.py:27): `def test_analyst_200(self, analyst_client, ticker):`

## `TestSignalPipelineIntegration.test_compute_signal_produces_result`

- Kind: `method`
- Defined: [apps/signals/tests/test_integration.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_integration.py:56)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestSignalPipelineIntegration`
- Signature args: `self, mock_publish, ticker, seeded_posts, seeded_prices`
- Decorators: `patch('apps.events.bus.publish')`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestSignalPipelineIntegration.test_signal_to_snapshot_to_decision_log`

- Kind: `method`
- Defined: [apps/signals/tests/test_integration.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_integration.py:64)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestSignalPipelineIntegration`
- Signature args: `self, mock_publish, ticker, seeded_posts, seeded_prices`
- Decorators: `patch('apps.events.bus.publish')`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestSignalPipelineIntegration.test_alert_creation`

- Kind: `method`
- Defined: [apps/signals/tests/test_integration.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_integration.py:81)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestSignalPipelineIntegration`
- Signature args: `self, mock_publish, ticker`
- Decorators: `patch('apps.events.bus.publish')`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_train_signal_model_uses_actual_market_direction.fake_train`

- Kind: `method`
- Defined: [apps/signals/tests/test_train_signal_model_command.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_train_signal_model_command.py:35)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `test_train_signal_model_uses_actual_market_direction`
- Signature args: `self, X, y`

### Static Usages

- [apps/signals/tests/test_train_signal_model_command.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_train_signal_model_command.py:41): `patch("apps.signals.ml.trainer.SignalModelTrainer.train_xgboost", fake_train),`

## `test_push_signal_update_sends_to_global_group.capture`

- Kind: `method`
- Defined: [apps/signals/tests/test_ws_push.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ws_push.py:16)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `test_push_signal_update_sends_to_global_group`
- Signature args: `group, message`

### Static Usages

- [apps/signals/tests/test_ws_push.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ws_push.py:20): `layer.group_send = capture`

## `OptionalPaginationListAPIView.list`

- Kind: `method`
- Defined: [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:46)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `OptionalPaginationListAPIView`
- Signature args: `self, request, *args, **kwargs`
- Endpoint routes: `watchlist/`, `watchlist/<str:symbol>/`

### Static Usages

- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:35): `('permissions', models.JSONField(blank=True, default=list)),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:54): `('scopes', models.JSONField(default=list)),`
- [apps/accounts/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/models.py:13): `permissions = models.JSONField(default=list, blank=True)`
- [apps/accounts/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/models.py:36): `scopes = models.JSONField(default=list)`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:98): `default=list,`
- [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:41): `path("api-keys/", APIKeyListCreateView.as_view(), name="api-key-list-create"),`
- [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:44): `path("admin/users/", AdminUserListView.as_view(), name="admin-user-list"),`
- [apps/analytics/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/migrations/0001_initial.py:44): `("trades", models.JSONField(default=list)),`
- [apps/analytics/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/migrations/0001_initial.py:45): `("equity_curve", models.JSONField(default=list)),`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:24): `trades = models.JSONField(default=list)`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:25): `equity_curve = models.JSONField(default=list)`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:30): `def compute_top_movers(window: timedelta, limit: int, direction: str = "both") -> list[dict]:`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:69): `def compute_sentiment_leaderboard(window: timedelta, limit: int) -> list[dict]:`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:97): `def _pearson(x: list[float], y: list[float]) -> float \| None:`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:112): `def compute_correlation_matrix(symbols: list[str], window: timedelta, metric: str) -> dict:`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:122): `series_per_symbol: dict[str, list[float]] = {}`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:146): `syms = list(aligned.keys())`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:159): `def compute_sector_rollup(window: timedelta) -> list[dict]:`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:174): `by_sector: dict[str, list[SignalSnapshot]] = {}`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:195): `def compute_signal_heatmap(symbols: list[str], window: timedelta) -> dict:`
- ... 21 shown references truncated to first 20 matches

## `TickerSignalView.get`

- Kind: `method`
- Defined: [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:61)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TickerSignalView`
- Signature args: `self, request, symbol`
- Endpoint routes: `token/refresh/`

### Static Usages

- [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:47): `x_api_key = request.META.get("HTTP_X_API_KEY")`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:36): `('groups', models.ManyToManyField(blank=True, help_text='The groups this user belongs to. A user will get all permissions granted to each of their groups.', related_name='user_set', related_query_name='user', to='auth.gr`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:59): `email = data.get("email", "")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:32): `resp = auth_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:38): `resp = admin_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:49): `resp = admin_client.get("/api/auth/admin/users/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:32): `request = self.factory.get("/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:69): `request = self.factory.get("/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:16): `db_key = APIKey.objects.get(id=body["id"])`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:30): `list_resp = auth_client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:36): `assert APIKey.objects.get(id=key_id).is_active is False`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:53): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:70): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:87): `resp = client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:31): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:50): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:17): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:22): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:42): `resp = client.get("/api/audit/decisions/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:52): `resp = client.get("/api/audit/decisions/")`
- ... 21 shown references truncated to first 20 matches

## `TickerSignalHistoryView.get_queryset`

- Kind: `method`
- Defined: [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:73)
- Use case: Getter/helper function used to fetch or derive data.
- Parent class/context: `TickerSignalHistoryView`
- Signature args: `self`

### Static Usages

- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:125): `def get_queryset(self):`
- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:155): `def get_queryset(self):`
- [apps/intelligence/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/views.py:21): `def get_queryset(self):`
- [apps/intelligence/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/views.py:57): `def get_queryset(self):`
- [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:112): `def get_queryset(self):`
- [apps/portfolio/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/views.py:259): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:47): `queryset = self.filter_queryset(self.get_queryset())`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:112): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:128): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:167): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:198): `def get_queryset(self):`
- [apps/social/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/views.py:22): `def get_queryset(self):`
- [apps/social/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/views.py:31): `def get_queryset(self):`
- [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:13): `def get_queryset(self):`
- [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:27): `def get_queryset(self):`
- [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:56): `def get_queryset(self):`

## `TickerSignalExplainView.get`

- Kind: `method`
- Defined: [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:83)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TickerSignalExplainView`
- Signature args: `self, request, symbol`
- Endpoint routes: `token/refresh/`

### Static Usages

- [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:47): `x_api_key = request.META.get("HTTP_X_API_KEY")`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:36): `('groups', models.ManyToManyField(blank=True, help_text='The groups this user belongs to. A user will get all permissions granted to each of their groups.', related_name='user_set', related_query_name='user', to='auth.gr`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:59): `email = data.get("email", "")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:32): `resp = auth_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:38): `resp = admin_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:49): `resp = admin_client.get("/api/auth/admin/users/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:32): `request = self.factory.get("/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:69): `request = self.factory.get("/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:16): `db_key = APIKey.objects.get(id=body["id"])`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:30): `list_resp = auth_client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:36): `assert APIKey.objects.get(id=key_id).is_active is False`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:53): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:70): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:87): `resp = client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:31): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:50): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:17): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:22): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:42): `resp = client.get("/api/audit/decisions/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:52): `resp = client.get("/api/audit/decisions/")`
- ... 21 shown references truncated to first 20 matches

## `TickerSignalAccuracyView.get_queryset`

- Kind: `method`
- Defined: [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:112)
- Use case: Getter/helper function used to fetch or derive data.
- Parent class/context: `TickerSignalAccuracyView`
- Signature args: `self`

### Static Usages

- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:125): `def get_queryset(self):`
- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:155): `def get_queryset(self):`
- [apps/intelligence/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/views.py:21): `def get_queryset(self):`
- [apps/intelligence/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/views.py:57): `def get_queryset(self):`
- [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:112): `def get_queryset(self):`
- [apps/portfolio/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/views.py:259): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:47): `queryset = self.filter_queryset(self.get_queryset())`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:73): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:128): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:167): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:198): `def get_queryset(self):`
- [apps/social/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/views.py:22): `def get_queryset(self):`
- [apps/social/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/views.py:31): `def get_queryset(self):`
- [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:13): `def get_queryset(self):`
- [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:27): `def get_queryset(self):`
- [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:56): `def get_queryset(self):`

## `AlertListView.get_queryset`

- Kind: `method`
- Defined: [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:128)
- Use case: Getter/helper function used to fetch or derive data.
- Parent class/context: `AlertListView`
- Signature args: `self`

### Static Usages

- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:125): `def get_queryset(self):`
- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:155): `def get_queryset(self):`
- [apps/intelligence/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/views.py:21): `def get_queryset(self):`
- [apps/intelligence/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/views.py:57): `def get_queryset(self):`
- [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:112): `def get_queryset(self):`
- [apps/portfolio/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/views.py:259): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:47): `queryset = self.filter_queryset(self.get_queryset())`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:73): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:112): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:167): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:198): `def get_queryset(self):`
- [apps/social/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/views.py:22): `def get_queryset(self):`
- [apps/social/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/views.py:31): `def get_queryset(self):`
- [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:13): `def get_queryset(self):`
- [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:27): `def get_queryset(self):`
- [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:56): `def get_queryset(self):`

## `AlertResolveView.patch`

- Kind: `method`
- Defined: [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:152)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `AlertResolveView`
- Signature args: `self, request, pk`

### Static Usages

- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:57): `resp = admin_client.patch(f"/api/auth/admin/users/{user.id}/", {"role": "admin"})`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:32): `resp = client.patch("/api/alerts/999/resolve/")`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:51): `response = auth_client.patch(`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:60): `response = auth_client.patch(self.URL, {"theme": "neon"}, format="json")`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:66): `response = auth_client.patch(`
- [apps/accounts/tests/test_user_profile.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_profile.py:20): `response = auth_client.patch(`
- [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:134): `def patch(self, request):`
- [apps/events/tests/test_bus.py](/home/super_user_zakaria/Dev/pfa/backend/apps/events/tests/test_bus.py:2): `from unittest.mock import MagicMock, patch`
- [apps/events/tests/test_bus.py](/home/super_user_zakaria/Dev/pfa/backend/apps/events/tests/test_bus.py:9): `@patch("apps.events.bus._get_redis")`
- [apps/events/tests/test_bus.py](/home/super_user_zakaria/Dev/pfa/backend/apps/events/tests/test_bus.py:23): `@patch("apps.events.bus._get_redis")`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:49): `assert analyst_client.patch(self._url(flag.pk)).status_code == 403`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:57): `assert admin_client.patch(self._url(flag.pk)).status_code == 200`
- [apps/intelligence/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/views.py:35): `def patch(self, request, pk):`
- [apps/market/tests/test_alpaca_logic.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_alpaca_logic.py:2): `from unittest.mock import MagicMock, patch`
- [apps/market/tests/test_alpaca_logic.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_alpaca_logic.py:11): `@patch("apps.market.alpaca_stream.push_market_update")`
- [apps/market/tests/test_alpaca_logic.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_alpaca_logic.py:42): `@patch("alpaca.data.live.StockDataStream")`
- [apps/market/tests/test_alpaca_logic.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_alpaca_logic.py:50): `with patch.object(manager, "get_active_symbols") as mock_get_symbols:`
- [apps/market/tests/test_alpaca_logic.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_alpaca_logic.py:57): `with patch("time.sleep", return_value=None):`
- [apps/market/tests/test_alpaca_logic.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_alpaca_logic.py:58): `with patch("apps.market.alpaca_stream.logger") as mock_logger:`
- [apps/market/tests/test_alpaca_logic.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_alpaca_logic.py:69): `@patch("apps.market.alpaca_stream.push_market_update")`
- ... 21 shown references truncated to first 20 matches

## `DecisionLogListView.get_queryset`

- Kind: `method`
- Defined: [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:167)
- Use case: Getter/helper function used to fetch or derive data.
- Parent class/context: `DecisionLogListView`
- Signature args: `self`

### Static Usages

- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:125): `def get_queryset(self):`
- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:155): `def get_queryset(self):`
- [apps/intelligence/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/views.py:21): `def get_queryset(self):`
- [apps/intelligence/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/views.py:57): `def get_queryset(self):`
- [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:112): `def get_queryset(self):`
- [apps/portfolio/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/views.py:259): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:47): `queryset = self.filter_queryset(self.get_queryset())`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:73): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:112): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:128): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:198): `def get_queryset(self):`
- [apps/social/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/views.py:22): `def get_queryset(self):`
- [apps/social/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/views.py:31): `def get_queryset(self):`
- [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:13): `def get_queryset(self):`
- [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:27): `def get_queryset(self):`
- [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:56): `def get_queryset(self):`

## `RecentSignalsView.get_queryset`

- Kind: `method`
- Defined: [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:198)
- Use case: Getter/helper function used to fetch or derive data.
- Parent class/context: `RecentSignalsView`
- Signature args: `self`

### Static Usages

- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:125): `def get_queryset(self):`
- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:155): `def get_queryset(self):`
- [apps/intelligence/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/views.py:21): `def get_queryset(self):`
- [apps/intelligence/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/views.py:57): `def get_queryset(self):`
- [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:112): `def get_queryset(self):`
- [apps/portfolio/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/views.py:259): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:47): `queryset = self.filter_queryset(self.get_queryset())`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:73): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:112): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:128): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:167): `def get_queryset(self):`
- [apps/social/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/views.py:22): `def get_queryset(self):`
- [apps/social/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/views.py:31): `def get_queryset(self):`
- [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:13): `def get_queryset(self):`
- [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:27): `def get_queryset(self):`
- [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:56): `def get_queryset(self):`

## `GlobalAccuracyView.get`

- Kind: `method`
- Defined: [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:224)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `GlobalAccuracyView`
- Signature args: `self, request`
- Endpoint routes: `token/refresh/`

### Static Usages

- [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:47): `x_api_key = request.META.get("HTTP_X_API_KEY")`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:36): `('groups', models.ManyToManyField(blank=True, help_text='The groups this user belongs to. A user will get all permissions granted to each of their groups.', related_name='user_set', related_query_name='user', to='auth.gr`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:59): `email = data.get("email", "")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:32): `resp = auth_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:38): `resp = admin_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:49): `resp = admin_client.get("/api/auth/admin/users/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:32): `request = self.factory.get("/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:69): `request = self.factory.get("/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:16): `db_key = APIKey.objects.get(id=body["id"])`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:30): `list_resp = auth_client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:36): `assert APIKey.objects.get(id=key_id).is_active is False`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:53): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:70): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:87): `resp = client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:31): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:50): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:17): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:22): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:42): `resp = client.get("/api/audit/decisions/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:52): `resp = client.get("/api/audit/decisions/")`
- ... 21 shown references truncated to first 20 matches

## `_HTMLTextExtractor.__init__`

- Kind: `method`
- Defined: [apps/social/cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/cleaner.py:39)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `_HTMLTextExtractor`
- Signature args: `self`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `_HTMLTextExtractor.handle_data`

- Kind: `method`
- Defined: [apps/social/cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/cleaner.py:43)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `_HTMLTextExtractor`
- Signature args: `self, data`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `_HTMLTextExtractor.get_text`

- Kind: `method`
- Defined: [apps/social/cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/cleaner.py:46)
- Use case: Getter/helper function used to fetch or derive data.
- Parent class/context: `_HTMLTextExtractor`
- Signature args: `self`

### Static Usages

- [apps/social/cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/cleaner.py:55): `result = extractor.get_text().strip()`

## `AlpacaNewsFetcher.__init__`

- Kind: `method`
- Defined: [apps/social/fetchers/alpaca_news.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/alpaca_news.py:16)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `AlpacaNewsFetcher`
- Signature args: `self`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `AlpacaNewsFetcher.fetch`

- Kind: `method`
- Defined: [apps/social/fetchers/alpaca_news.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/alpaca_news.py:28)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `AlpacaNewsFetcher`
- Signature args: `self, symbol`

### Static Usages

- [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:208): `{"detail": f"Failed to fetch market clock: {exc}"},`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:51): `raw_posts = fetcher.fetch(symbol, company_name)`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:53): `raw_posts = fetcher.fetch(symbol)`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:55): `logger.error("%s fetch failed for %s: %s", fetcher.__class__.__name__, symbol, e)`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:27): `MockReddit.return_value.fetch.return_value = [`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:35): `MockStockTwits.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:36): `MockAlpaca.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:37): `MockYahoo.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:38): `MockGoogle.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:70): `MockReddit.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:71): `MockStockTwits.return_value.fetch.return_value = [`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:79): `MockAlpaca.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:80): `MockYahoo.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:81): `MockGoogle.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:108): `MockReddit.return_value.fetch.return_value = [post_data]`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:109): `MockStockTwits.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:110): `MockAlpaca.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:111): `MockYahoo.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:112): `MockGoogle.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:132): `MockReddit.return_value.fetch.side_effect = Exception("Reddit down")`
- ... 21 shown references truncated to first 20 matches

## `BaseFetcher.fetch`

- Kind: `method`
- Defined: [apps/social/fetchers/base.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/base.py:17)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `BaseFetcher`
- Signature args: `self, symbol`
- Decorators: `abstractmethod`
- Docstring: Return normalized posts with source, external_id, title, url, content, posted_at, and optional metadata.

### Static Usages

- [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:208): `{"detail": f"Failed to fetch market clock: {exc}"},`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:51): `raw_posts = fetcher.fetch(symbol, company_name)`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:53): `raw_posts = fetcher.fetch(symbol)`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:55): `logger.error("%s fetch failed for %s: %s", fetcher.__class__.__name__, symbol, e)`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:27): `MockReddit.return_value.fetch.return_value = [`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:35): `MockStockTwits.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:36): `MockAlpaca.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:37): `MockYahoo.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:38): `MockGoogle.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:70): `MockReddit.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:71): `MockStockTwits.return_value.fetch.return_value = [`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:79): `MockAlpaca.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:80): `MockYahoo.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:81): `MockGoogle.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:108): `MockReddit.return_value.fetch.return_value = [post_data]`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:109): `MockStockTwits.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:110): `MockAlpaca.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:111): `MockYahoo.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:112): `MockGoogle.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:132): `MockReddit.return_value.fetch.side_effect = Exception("Reddit down")`
- ... 21 shown references truncated to first 20 matches

## `BaseFetcher.request_json`

- Kind: `method`
- Defined: [apps/social/fetchers/base.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/base.py:24)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `BaseFetcher`
- Signature args: `self, method, url, retries, backoff_seconds, **kwargs`

### Static Usages

- [apps/social/fetchers/reddit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/reddit.py:77): `data = self.request_json(`
- [apps/social/fetchers/reddit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/reddit.py:113): `data = self.request_json(`
- [apps/social/fetchers/stocktwits.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/stocktwits.py:17): `data = self.request_json("GET", url)`

## `BaseFetcher._retry_delay`

- Kind: `method`
- Defined: [apps/social/fetchers/base.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/base.py:83)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `BaseFetcher`
- Signature args: `self, retry_after, backoff_seconds, attempt`

### Static Usages

- [apps/social/fetchers/base.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/base.py:40): `delay = self._retry_delay(retry_after, backoff_seconds, attempt)`

## `GoogleNewsFetcher.fetch`

- Kind: `method`
- Defined: [apps/social/fetchers/google_news.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/google_news.py:67)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `GoogleNewsFetcher`
- Signature args: `self, symbol, company_name`

### Static Usages

- [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:208): `{"detail": f"Failed to fetch market clock: {exc}"},`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:51): `raw_posts = fetcher.fetch(symbol, company_name)`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:53): `raw_posts = fetcher.fetch(symbol)`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:55): `logger.error("%s fetch failed for %s: %s", fetcher.__class__.__name__, symbol, e)`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:27): `MockReddit.return_value.fetch.return_value = [`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:35): `MockStockTwits.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:36): `MockAlpaca.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:37): `MockYahoo.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:38): `MockGoogle.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:70): `MockReddit.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:71): `MockStockTwits.return_value.fetch.return_value = [`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:79): `MockAlpaca.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:80): `MockYahoo.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:81): `MockGoogle.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:108): `MockReddit.return_value.fetch.return_value = [post_data]`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:109): `MockStockTwits.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:110): `MockAlpaca.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:111): `MockYahoo.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:112): `MockGoogle.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:132): `MockReddit.return_value.fetch.side_effect = Exception("Reddit down")`
- ... 21 shown references truncated to first 20 matches

## `GoogleNewsFetcher._parse_date`

- Kind: `method`
- Defined: [apps/social/fetchers/google_news.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/google_news.py:96)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `GoogleNewsFetcher`
- Signature args: `self, date_str`

### Static Usages

- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:60): `def _parse_date(raw, default):`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:71): `date_from = _parse_date(`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:75): `date_to = _parse_date(`
- [apps/social/fetchers/google_news.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/google_news.py:83): `"posted_at": self._parse_date(entry.get("published")),`
- [apps/social/fetchers/reddit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/reddit.py:185): `"posted_at": self._parse_date(data.get("created_utc")),`
- [apps/social/fetchers/reddit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/reddit.py:194): `def _parse_date(self, timestamp: int \| float \| str \| None) -> datetime:`
- [apps/social/fetchers/stocktwits.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/stocktwits.py:38): `"posted_at": self._parse_date(msg.get("created_at")),`
- [apps/social/fetchers/stocktwits.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/stocktwits.py:54): `def _parse_date(self, date_str: str \| None) -> datetime:`
- [apps/social/fetchers/yahoo_news.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/yahoo_news.py:31): `"posted_at": self._parse_date(entry.get("published")),`
- [apps/social/fetchers/yahoo_news.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/yahoo_news.py:43): `def _parse_date(self, date_str: str \| None) -> datetime:`

## `RedditFetcher.__init__`

- Kind: `method`
- Defined: [apps/social/fetchers/reddit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/reddit.py:38)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `RedditFetcher`
- Signature args: `self, client_id, client_secret, user_agent, limit, max_pages, allow_public_fallback, public_delay_seconds`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `RedditFetcher.fetch`

- Kind: `method`
- Defined: [apps/social/fetchers/reddit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/reddit.py:60)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `RedditFetcher`
- Signature args: `self, symbol`

### Static Usages

- [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:208): `{"detail": f"Failed to fetch market clock: {exc}"},`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:51): `raw_posts = fetcher.fetch(symbol, company_name)`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:53): `raw_posts = fetcher.fetch(symbol)`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:55): `logger.error("%s fetch failed for %s: %s", fetcher.__class__.__name__, symbol, e)`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:27): `MockReddit.return_value.fetch.return_value = [`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:35): `MockStockTwits.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:36): `MockAlpaca.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:37): `MockYahoo.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:38): `MockGoogle.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:70): `MockReddit.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:71): `MockStockTwits.return_value.fetch.return_value = [`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:79): `MockAlpaca.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:80): `MockYahoo.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:81): `MockGoogle.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:108): `MockReddit.return_value.fetch.return_value = [post_data]`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:109): `MockStockTwits.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:110): `MockAlpaca.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:111): `MockYahoo.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:112): `MockGoogle.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:132): `MockReddit.return_value.fetch.side_effect = Exception("Reddit down")`
- ... 21 shown references truncated to first 20 matches

## `RedditFetcher._fetch_public_json`

- Kind: `method`
- Defined: [apps/social/fetchers/reddit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/reddit.py:105)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `RedditFetcher`
- Signature args: `self, symbol`

### Static Usages

- [apps/social/fetchers/reddit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/reddit.py:65): `return self._fetch_public_json(symbol)`

## `RedditFetcher._get_access_token`

- Kind: `method`
- Defined: [apps/social/fetchers/reddit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/reddit.py:138)
- Use case: Getter/helper function used to fetch or derive data.
- Parent class/context: `RedditFetcher`
- Signature args: `self`

### Static Usages

- [apps/social/fetchers/reddit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/reddit.py:61): `token = self._get_access_token()`

## `RedditFetcher._parse_listing_child`

- Kind: `method`
- Defined: [apps/social/fetchers/reddit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/reddit.py:165)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `RedditFetcher`
- Signature args: `self, child, fetch_mode`

### Static Usages

- [apps/social/fetchers/reddit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/reddit.py:95): `parsed = self._parse_listing_child(child)`
- [apps/social/fetchers/reddit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/reddit.py:132): `parsed = self._parse_listing_child(child, fetch_mode="public_json")`

## `RedditFetcher._parse_date`

- Kind: `method`
- Defined: [apps/social/fetchers/reddit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/reddit.py:194)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `RedditFetcher`
- Signature args: `self, timestamp`

### Static Usages

- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:60): `def _parse_date(raw, default):`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:71): `date_from = _parse_date(`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:75): `date_to = _parse_date(`
- [apps/social/fetchers/google_news.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/google_news.py:83): `"posted_at": self._parse_date(entry.get("published")),`
- [apps/social/fetchers/google_news.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/google_news.py:96): `def _parse_date(self, date_str: str \| None) -> datetime:`
- [apps/social/fetchers/reddit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/reddit.py:185): `"posted_at": self._parse_date(data.get("created_utc")),`
- [apps/social/fetchers/stocktwits.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/stocktwits.py:38): `"posted_at": self._parse_date(msg.get("created_at")),`
- [apps/social/fetchers/stocktwits.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/stocktwits.py:54): `def _parse_date(self, date_str: str \| None) -> datetime:`
- [apps/social/fetchers/yahoo_news.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/yahoo_news.py:31): `"posted_at": self._parse_date(entry.get("published")),`
- [apps/social/fetchers/yahoo_news.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/yahoo_news.py:43): `def _parse_date(self, date_str: str \| None) -> datetime:`

## `StockTwitsFetcher.fetch`

- Kind: `method`
- Defined: [apps/social/fetchers/stocktwits.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/stocktwits.py:15)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `StockTwitsFetcher`
- Signature args: `self, symbol`

### Static Usages

- [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:208): `{"detail": f"Failed to fetch market clock: {exc}"},`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:51): `raw_posts = fetcher.fetch(symbol, company_name)`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:53): `raw_posts = fetcher.fetch(symbol)`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:55): `logger.error("%s fetch failed for %s: %s", fetcher.__class__.__name__, symbol, e)`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:27): `MockReddit.return_value.fetch.return_value = [`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:35): `MockStockTwits.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:36): `MockAlpaca.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:37): `MockYahoo.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:38): `MockGoogle.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:70): `MockReddit.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:71): `MockStockTwits.return_value.fetch.return_value = [`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:79): `MockAlpaca.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:80): `MockYahoo.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:81): `MockGoogle.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:108): `MockReddit.return_value.fetch.return_value = [post_data]`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:109): `MockStockTwits.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:110): `MockAlpaca.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:111): `MockYahoo.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:112): `MockGoogle.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:132): `MockReddit.return_value.fetch.side_effect = Exception("Reddit down")`
- ... 21 shown references truncated to first 20 matches

## `StockTwitsFetcher._message_url`

- Kind: `method`
- Defined: [apps/social/fetchers/stocktwits.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/stocktwits.py:46)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `StockTwitsFetcher`
- Signature args: `self, msg`

### Static Usages

- [apps/social/fetchers/stocktwits.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/stocktwits.py:36): `"url": self._message_url(msg),`

## `StockTwitsFetcher._parse_date`

- Kind: `method`
- Defined: [apps/social/fetchers/stocktwits.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/stocktwits.py:54)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `StockTwitsFetcher`
- Signature args: `self, date_str`

### Static Usages

- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:60): `def _parse_date(raw, default):`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:71): `date_from = _parse_date(`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:75): `date_to = _parse_date(`
- [apps/social/fetchers/google_news.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/google_news.py:83): `"posted_at": self._parse_date(entry.get("published")),`
- [apps/social/fetchers/google_news.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/google_news.py:96): `def _parse_date(self, date_str: str \| None) -> datetime:`
- [apps/social/fetchers/reddit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/reddit.py:185): `"posted_at": self._parse_date(data.get("created_utc")),`
- [apps/social/fetchers/reddit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/reddit.py:194): `def _parse_date(self, timestamp: int \| float \| str \| None) -> datetime:`
- [apps/social/fetchers/stocktwits.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/stocktwits.py:38): `"posted_at": self._parse_date(msg.get("created_at")),`
- [apps/social/fetchers/yahoo_news.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/yahoo_news.py:31): `"posted_at": self._parse_date(entry.get("published")),`
- [apps/social/fetchers/yahoo_news.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/yahoo_news.py:43): `def _parse_date(self, date_str: str \| None) -> datetime:`

## `YahooNewsFetcher.fetch`

- Kind: `method`
- Defined: [apps/social/fetchers/yahoo_news.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/yahoo_news.py:19)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `YahooNewsFetcher`
- Signature args: `self, symbol`

### Static Usages

- [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:208): `{"detail": f"Failed to fetch market clock: {exc}"},`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:51): `raw_posts = fetcher.fetch(symbol, company_name)`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:53): `raw_posts = fetcher.fetch(symbol)`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:55): `logger.error("%s fetch failed for %s: %s", fetcher.__class__.__name__, symbol, e)`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:27): `MockReddit.return_value.fetch.return_value = [`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:35): `MockStockTwits.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:36): `MockAlpaca.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:37): `MockYahoo.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:38): `MockGoogle.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:70): `MockReddit.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:71): `MockStockTwits.return_value.fetch.return_value = [`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:79): `MockAlpaca.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:80): `MockYahoo.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:81): `MockGoogle.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:108): `MockReddit.return_value.fetch.return_value = [post_data]`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:109): `MockStockTwits.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:110): `MockAlpaca.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:111): `MockYahoo.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:112): `MockGoogle.return_value.fetch.return_value = []`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:132): `MockReddit.return_value.fetch.side_effect = Exception("Reddit down")`
- ... 21 shown references truncated to first 20 matches

## `YahooNewsFetcher._parse_date`

- Kind: `method`
- Defined: [apps/social/fetchers/yahoo_news.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/yahoo_news.py:43)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `YahooNewsFetcher`
- Signature args: `self, date_str`

### Static Usages

- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:60): `def _parse_date(raw, default):`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:71): `date_from = _parse_date(`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:75): `date_to = _parse_date(`
- [apps/social/fetchers/google_news.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/google_news.py:83): `"posted_at": self._parse_date(entry.get("published")),`
- [apps/social/fetchers/google_news.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/google_news.py:96): `def _parse_date(self, date_str: str \| None) -> datetime:`
- [apps/social/fetchers/reddit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/reddit.py:185): `"posted_at": self._parse_date(data.get("created_utc")),`
- [apps/social/fetchers/reddit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/reddit.py:194): `def _parse_date(self, timestamp: int \| float \| str \| None) -> datetime:`
- [apps/social/fetchers/stocktwits.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/stocktwits.py:38): `"posted_at": self._parse_date(msg.get("created_at")),`
- [apps/social/fetchers/stocktwits.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/stocktwits.py:54): `def _parse_date(self, date_str: str \| None) -> datetime:`
- [apps/social/fetchers/yahoo_news.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/yahoo_news.py:31): `"posted_at": self._parse_date(entry.get("published")),`

## `Command.handle`

- Kind: `method`
- Defined: [apps/social/management/commands/run_news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/management/commands/run_news_stream.py:7)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `Command`
- Signature args: `self, *args, **options`

### Static Usages

- [apps/market/management/commands/check_price_integrity.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/check_price_integrity.py:26): `def handle(self, *args, **options):`
- [apps/market/management/commands/fetch_latest_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/fetch_latest_prices.py:8): `def handle(self, *args, **options):`
- [apps/market/management/commands/purge_seed_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/purge_seed_prices.py:22): `def handle(self, *args, **options):`
- [apps/market/management/commands/run_alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/run_alpaca_stream.py:8): `def handle(self, *args, **options):`
- [apps/pipeline/management/commands/setup_schedule.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/management/commands/setup_schedule.py:7): `def handle(self, *args, **options):`
- [apps/signals/management/commands/train_signal_model.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/management/commands/train_signal_model.py:26): `def handle(self, *args, **options):`
- [apps/signals/ml/trainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/ml/trainer.py:33): `Uses class weights to handle imbalanced data (Paper 4).`
- [apps/signals/tests/test_ml_trainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_trainer.py:32): `"""SMOTE or class weights should handle imbalanced classes."""`

## `SocialPost.__str__`

- Kind: `method`
- Defined: [apps/social/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/models.py:46)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `SocialPost`
- Signature args: `self`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `AlpacaNewsStreamManager.__init__`

- Kind: `method`
- Defined: [apps/social/news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/news_stream.py:18)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `AlpacaNewsStreamManager`
- Signature args: `self`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `AlpacaNewsStreamManager.get_symbols`

- Kind: `method`
- Defined: [apps/social/news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/news_stream.py:22)
- Use case: Getter/helper function used to fetch or derive data.
- Parent class/context: `AlpacaNewsStreamManager`
- Signature args: `self`

### Static Usages

- [apps/market/alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/alpaca_stream.py:24): `def get_symbols(self) -> list[str]:`
- [apps/market/tests/test_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_stream.py:59): `symbols = manager.get_symbols()`
- [apps/social/news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/news_stream.py:105): `symbols = self.get_symbols()`

## `AlpacaNewsStreamManager._extract_symbols`

- Kind: `method`
- Defined: [apps/social/news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/news_stream.py:28)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `AlpacaNewsStreamManager`
- Signature args: `news`
- Decorators: `staticmethod`

### Static Usages

- [apps/social/news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/news_stream.py:59): `symbols = self._extract_symbols(news)`

## `AlpacaNewsStreamManager._extract_content`

- Kind: `method`
- Defined: [apps/social/news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/news_stream.py:37)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `AlpacaNewsStreamManager`
- Signature args: `news`
- Decorators: `staticmethod`

### Static Usages

- [apps/social/news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/news_stream.py:67): `content = self._extract_content(news)`

## `AlpacaNewsStreamManager._extract_external_id`

- Kind: `method`
- Defined: [apps/social/news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/news_stream.py:42)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `AlpacaNewsStreamManager`
- Signature args: `news`
- Decorators: `staticmethod`

### Static Usages

- [apps/social/news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/news_stream.py:63): `external_id = self._extract_external_id(news)`

## `AlpacaNewsStreamManager._extract_posted_at`

- Kind: `method`
- Defined: [apps/social/news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/news_stream.py:46)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `AlpacaNewsStreamManager`
- Signature args: `news`
- Decorators: `staticmethod`

### Static Usages

- [apps/social/news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/news_stream.py:72): `posted_at = self._extract_posted_at(news)`

## `AlpacaNewsStreamManager.handle_news`

- Kind: `method`
- Defined: [apps/social/news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/news_stream.py:54)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `AlpacaNewsStreamManager`
- Signature args: `self, news`

### Static Usages

- [apps/social/news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/news_stream.py:113): `stream.subscribe_news(self.handle_news, *symbols)`
- [apps/social/tests/test_news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_news_stream.py:28): `async_to_sync(manager.handle_news)(news)`
- [apps/social/tests/test_news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_news_stream.py:60): `async_to_sync(manager.handle_news)(news)`
- [apps/social/tests/test_news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_news_stream.py:82): `async_to_sync(manager.handle_news)(news)`

## `AlpacaNewsStreamManager.run`

- Kind: `method`
- Defined: [apps/social/news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/news_stream.py:100)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `AlpacaNewsStreamManager`
- Signature args: `self`

### Static Usages

- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:43): `run = run_backtest(`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:51): `assert run.status == "ok"`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:52): `assert run.ticker == ticker`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:53): `assert run.user == user`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:54): `assert isinstance(run.trades, list)`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:55): `assert isinstance(run.equity_curve, list)`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:56): `assert run.total_return is not None`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:57): `assert 0.0 <= run.win_rate <= 1.0`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:79): `run = run_backtest(`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:84): `assert run.status == "ok"`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:142): `run = BacktestRun.objects.create(`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:146): `assert analyst_client.get(f"{self.URL}{run.pk}/").status_code == 404`
- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:138): `run = services.run_backtest(`
- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:148): `return Response(BacktestRunSerializer(run).data, status=201)`
- [apps/market/alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/alpaca_stream.py:209): `def run(self) -> None:`
- [apps/market/alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/alpaca_stream.py:248): `stream.run()`
- [apps/market/management/commands/purge_seed_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/purge_seed_prices.py:11): `"--dry-run",`
- [apps/market/management/commands/purge_seed_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/purge_seed_prices.py:33): `self.style.WARNING(f"[dry-run] Seed snapshots to delete: {count}")`
- [apps/market/management/commands/run_alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/run_alpaca_stream.py:21): `manager.run()`
- [apps/market/tests/test_alpaca_logic.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_alpaca_logic.py:54): `# Make stream.run fail to verify the catch block`
- ... 21 shown references truncated to first 20 matches

## `SocialPostSerializer.get_content`

- Kind: `method`
- Defined: [apps/social/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/serializers.py:11)
- Use case: Getter/helper function used to fetch or derive data.
- Parent class/context: `SocialPostSerializer`
- Signature args: `self, obj`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `SocialPostSerializer.get_display_content`

- Kind: `method`
- Defined: [apps/social/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/serializers.py:14)
- Use case: Getter/helper function used to fetch or derive data.
- Parent class/context: `SocialPostSerializer`
- Signature args: `self, obj`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestFetcherMocks.test_reddit_fetcher`

- Kind: `method`
- Defined: [apps/social/tests/test_fetcher_mocks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_fetcher_mocks.py:10)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestFetcherMocks`
- Signature args: `self, mock_request, mock_post`
- Decorators: `patch('apps.social.fetchers.reddit.requests.post'), patch('apps.social.fetchers.base.requests.request')`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestFetcherMocks.test_stocktwits_fetcher`

- Kind: `method`
- Defined: [apps/social/tests/test_fetcher_mocks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_fetcher_mocks.py:44)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestFetcherMocks`
- Signature args: `self, mock_get`
- Decorators: `patch('apps.social.fetchers.base.requests.request')`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestFetcherMocks.test_stocktwits_error_handling`

- Kind: `method`
- Defined: [apps/social/tests/test_fetcher_mocks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_fetcher_mocks.py:68)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestFetcherMocks`
- Signature args: `self, mock_get`
- Decorators: `patch('apps.social.fetchers.base.requests.request')`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TickerPostListView.get_queryset`

- Kind: `method`
- Defined: [apps/social/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/views.py:22)
- Use case: Getter/helper function used to fetch or derive data.
- Parent class/context: `TickerPostListView`
- Signature args: `self`

### Static Usages

- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:125): `def get_queryset(self):`
- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:155): `def get_queryset(self):`
- [apps/intelligence/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/views.py:21): `def get_queryset(self):`
- [apps/intelligence/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/views.py:57): `def get_queryset(self):`
- [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:112): `def get_queryset(self):`
- [apps/portfolio/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/views.py:259): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:47): `queryset = self.filter_queryset(self.get_queryset())`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:73): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:112): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:128): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:167): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:198): `def get_queryset(self):`
- [apps/social/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/views.py:31): `def get_queryset(self):`
- [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:13): `def get_queryset(self):`
- [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:27): `def get_queryset(self):`
- [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:56): `def get_queryset(self):`

## `SocialFeedView.get_queryset`

- Kind: `method`
- Defined: [apps/social/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/views.py:31)
- Use case: Getter/helper function used to fetch or derive data.
- Parent class/context: `SocialFeedView`
- Signature args: `self`

### Static Usages

- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:125): `def get_queryset(self):`
- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:155): `def get_queryset(self):`
- [apps/intelligence/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/views.py:21): `def get_queryset(self):`
- [apps/intelligence/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/views.py:57): `def get_queryset(self):`
- [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:112): `def get_queryset(self):`
- [apps/portfolio/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/views.py:259): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:47): `queryset = self.filter_queryset(self.get_queryset())`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:73): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:112): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:128): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:167): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:198): `def get_queryset(self):`
- [apps/social/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/views.py:22): `def get_queryset(self):`
- [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:13): `def get_queryset(self):`
- [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:27): `def get_queryset(self):`
- [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:56): `def get_queryset(self):`

## `SocialFeedView._limited_quality_feed`

- Kind: `method`
- Defined: [apps/social/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/views.py:48)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `SocialFeedView`
- Signature args: `self, qs`

### Static Usages

- [apps/social/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/views.py:44): `return self._limited_quality_feed(qs)`

## `SocialFeedView._diversified_global_feed`

- Kind: `method`
- Defined: [apps/social/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/views.py:57)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `SocialFeedView`
- Signature args: `self, qs`

### Static Usages

- [apps/social/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/views.py:46): `return self._diversified_global_feed(qs)`

## `SocialFeedView._is_quality_feed_post`

- Kind: `method`
- Defined: [apps/social/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/views.py:77)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `SocialFeedView`
- Signature args: `self, post`

### Static Usages

- [apps/social/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/views.py:51): `if self._is_quality_feed_post(post):`
- [apps/social/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/views.py:63): `if not self._is_quality_feed_post(post):`

## `TrendingView.get`

- Kind: `method`
- Defined: [apps/social/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/views.py:89)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TrendingView`
- Signature args: `self, request`
- Endpoint routes: `token/refresh/`

### Static Usages

- [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:47): `x_api_key = request.META.get("HTTP_X_API_KEY")`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:36): `('groups', models.ManyToManyField(blank=True, help_text='The groups this user belongs to. A user will get all permissions granted to each of their groups.', related_name='user_set', related_query_name='user', to='auth.gr`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:59): `email = data.get("email", "")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:32): `resp = auth_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:38): `resp = admin_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:49): `resp = admin_client.get("/api/auth/admin/users/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:32): `request = self.factory.get("/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:69): `request = self.factory.get("/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:16): `db_key = APIKey.objects.get(id=body["id"])`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:30): `list_resp = auth_client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:36): `assert APIKey.objects.get(id=key_id).is_active is False`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:53): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:70): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:87): `resp = client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:31): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:50): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:17): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:22): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:42): `resp = client.get("/api/audit/decisions/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:52): `resp = client.get("/api/audit/decisions/")`
- ... 21 shown references truncated to first 20 matches

## `TickerSentimentView.get`

- Kind: `method`
- Defined: [apps/social/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/views.py:105)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TickerSentimentView`
- Signature args: `self, request, symbol`
- Endpoint routes: `token/refresh/`

### Static Usages

- [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:47): `x_api_key = request.META.get("HTTP_X_API_KEY")`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:36): `('groups', models.ManyToManyField(blank=True, help_text='The groups this user belongs to. A user will get all permissions granted to each of their groups.', related_name='user_set', related_query_name='user', to='auth.gr`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:59): `email = data.get("email", "")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:32): `resp = auth_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:38): `resp = admin_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:49): `resp = admin_client.get("/api/auth/admin/users/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:32): `request = self.factory.get("/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:69): `request = self.factory.get("/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:16): `db_key = APIKey.objects.get(id=body["id"])`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:30): `list_resp = auth_client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:36): `assert APIKey.objects.get(id=key_id).is_active is False`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:53): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:70): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:87): `resp = client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:31): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:50): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:17): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:22): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:42): `resp = client.get("/api/audit/decisions/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:52): `resp = client.get("/api/audit/decisions/")`
- ... 21 shown references truncated to first 20 matches

## `StrategyRule.__str__`

- Kind: `method`
- Defined: [apps/strategies/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/models.py:16)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `StrategyRule`
- Signature args: `self`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `RuleCondition.__str__`

- Kind: `method`
- Defined: [apps/strategies/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/models.py:53)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `RuleCondition`
- Signature args: `self`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `RuleAction.__str__`

- Kind: `method`
- Defined: [apps/strategies/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/models.py:74)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `RuleAction`
- Signature args: `self`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `StrategyExecution.__str__`

- Kind: `method`
- Defined: [apps/strategies/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/models.py:90)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `StrategyExecution`
- Signature args: `self`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `RuleConditionSerializer.validate`

- Kind: `method`
- Defined: [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:22)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `RuleConditionSerializer`
- Signature args: `self, attrs`

### Static Usages

- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:15): `def validate(self, attrs):`
- [apps/market/management/commands/check_price_integrity.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/check_price_integrity.py:17): `help="Ticker symbol to validate (can be passed multiple times). Defaults to all.",`
- [apps/market/management/commands/check_price_integrity.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/check_price_integrity.py:44): `self.stdout.write(self.style.WARNING("No symbols to validate."))`
- [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:126): `def validate(self, attrs):`

## `RuleActionSerializer.validate_action_type`

- Kind: `method`
- Defined: [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:55)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `RuleActionSerializer`
- Signature args: `self, value`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `StrategyRuleSerializer.get_execution_count`

- Kind: `method`
- Defined: [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:91)
- Use case: Getter/helper function used to fetch or derive data.
- Parent class/context: `StrategyRuleSerializer`
- Signature args: `self, obj`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `StrategyRuleSerializer.get_last_execution_at`

- Kind: `method`
- Defined: [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:94)
- Use case: Getter/helper function used to fetch or derive data.
- Parent class/context: `StrategyRuleSerializer`
- Signature args: `self, obj`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `StrategyRuleSerializer.get_last_success_at`

- Kind: `method`
- Defined: [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:98)
- Use case: Getter/helper function used to fetch or derive data.
- Parent class/context: `StrategyRuleSerializer`
- Signature args: `self, obj`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `StrategyRuleSerializer.get_last_failed_at`

- Kind: `method`
- Defined: [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:102)
- Use case: Getter/helper function used to fetch or derive data.
- Parent class/context: `StrategyRuleSerializer`
- Signature args: `self, obj`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `StrategyRuleSerializer.get_last_triggered_at`

- Kind: `method`
- Defined: [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:106)
- Use case: Getter/helper function used to fetch or derive data.
- Parent class/context: `StrategyRuleSerializer`
- Signature args: `self, obj`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `StrategyRuleSerializer.get_last_execution_success`

- Kind: `method`
- Defined: [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:115)
- Use case: Getter/helper function used to fetch or derive data.
- Parent class/context: `StrategyRuleSerializer`
- Signature args: `self, obj`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `StrategyRuleSerializer.get_last_event_type`

- Kind: `method`
- Defined: [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:119)
- Use case: Getter/helper function used to fetch or derive data.
- Parent class/context: `StrategyRuleSerializer`
- Signature args: `self, obj`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `StrategyRuleSerializer.get_health`

- Kind: `method`
- Defined: [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:123)
- Use case: Getter/helper function used to fetch or derive data.
- Parent class/context: `StrategyRuleSerializer`
- Signature args: `self, obj`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `StrategyRuleSerializer.validate`

- Kind: `method`
- Defined: [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:126)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `StrategyRuleSerializer`
- Signature args: `self, attrs`

### Static Usages

- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:15): `def validate(self, attrs):`
- [apps/market/management/commands/check_price_integrity.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/check_price_integrity.py:17): `help="Ticker symbol to validate (can be passed multiple times). Defaults to all.",`
- [apps/market/management/commands/check_price_integrity.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/check_price_integrity.py:44): `self.stdout.write(self.style.WARNING("No symbols to validate."))`
- [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:22): `def validate(self, attrs):`

## `StrategyRuleSerializer.create`

- Kind: `method`
- Defined: [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:136)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `StrategyRuleSerializer`
- Signature args: `self, validated_data`

### Static Usages

- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:24): `# Auto-create portfolio for new users`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:41): `key = APIKey.objects.create(`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:59): `key = APIKey.objects.create(`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:76): `key = APIKey.objects.create(`
- [apps/accounts/tests/test_models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_models.py:37): `key = APIKey.objects.create(`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:12): `pref = UserPreference.objects.create(user=user)`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:23): `UserPreference.objects.create(user=user)`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:25): `UserPreference.objects.create(user=user)`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:50): `UserPreference.objects.create(user=user)`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:59): `UserPreference.objects.create(user=user)`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:65): `UserPreference.objects.create(user=user)`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:23): `ticker = Ticker.objects.create(symbol="AAPL", name="Apple")`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:24): `Watchlist.objects.create(user=user, ticker=ticker)`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:25): `SignalSnapshot.objects.create(`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:64): `ticker = Ticker.objects.create(symbol="MSFT", name="Microsoft")`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:65): `Watchlist.objects.create(user=user, ticker=ticker)`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:66): `SignalSnapshot.objects.create(`
- [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:41): `path("api-keys/", APIKeyListCreateView.as_view(), name="api-key-list-create"),`
- [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:160): `api_key = APIKey.objects.create(`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:292): `return BacktestRun.objects.create(`
- ... 21 shown references truncated to first 20 matches

## `StrategyRuleSerializer.update`

- Kind: `method`
- Defined: [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:149)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `StrategyRuleSerializer`
- Signature args: `self, instance, validated_data`

### Static Usages

- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:28): `SignalSnapshot.objects.filter(pk=s.pk).update(`
- [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:116): `SignalSnapshot.objects.filter(pk=s.pk).update(created_at=created_at)`
- [apps/analytics/tests/test_sector_rollup.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sector_rollup.py:14): `SignalSnapshot.objects.filter(pk=s.pk).update(`
- [apps/analytics/tests/test_sentiment_leaderboard.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sentiment_leaderboard.py:14): `SignalSnapshot.objects.filter(pk=s.pk).update(`
- [apps/analytics/tests/test_signal_heatmap.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_signal_heatmap.py:29): `SignalSnapshot.objects.filter(pk=s.pk).update(`
- [apps/analytics/tests/test_top_movers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_top_movers.py:22): `SignalSnapshot.objects.filter(pk=s.pk).update(`
- [apps/intelligence/tasks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tasks.py:39): `"""Run train_signal_model management command for a ticker, update RetrainLog."""`
- [apps/intelligence/tests/test_retrainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_retrainer.py:120): `SignalSnapshot.objects.filter(pk=snap.pk).update(created_at=now - timedelta(hours=2))`
- [apps/intelligence/tests/test_retrainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_retrainer.py:142): `RetrainLog.objects.filter(pk=old_log.pk).update(`
- [apps/market/consumers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/consumers.py:42): `"""Called when group_send sends type='market.update'"""`
- [apps/market/consumers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/consumers.py:74): `ActiveMarketSubscription.objects.filter(channel_name=self.channel_name).update(`
- [apps/market/tests/test_consumer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_consumer.py:26): `{"type": "market.update", "data": {"type": "price", "price": "150.00"}},`
- [apps/market/utils.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/utils.py:10): `"""Push a market update to all WebSocket clients subscribed to this ticker."""`
- [apps/market/utils.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/utils.py:15): `{"type": "market.update", "data": data},`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:23): `7. Push enriched update via WebSocket`
- [apps/signals/tests/test_accuracy.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_accuracy.py:25): `# Backdate created_at (auto_now_add bypass via update())`
- [apps/signals/tests/test_accuracy.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_accuracy.py:26): `SignalSnapshot.objects.filter(pk=snapshot.pk).update(`
- [apps/signals/tests/test_accuracy.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_accuracy.py:51): `SignalSnapshot.objects.filter(pk=snapshot.pk).update(`
- [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:206): `SocialPost.objects.filter(pk=post.pk).update(fetched_at=window_time)`
- [apps/signals/utils.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/utils.py:14): `"""Broadcast a signal update to all ws/signals/ subscribers."""`
- ... 21 shown references truncated to first 20 matches

## `TestStrategyCRUD.test_create_rule`

- Kind: `method`
- Defined: [apps/strategies/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/tests/test_views.py:40)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestStrategyCRUD`
- Signature args: `self, auth_client, user`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestStrategyCRUD.test_list_rules`

- Kind: `method`
- Defined: [apps/strategies/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/tests/test_views.py:56)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestStrategyCRUD`
- Signature args: `self, auth_client, user`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestStrategyCRUD.test_user_isolation`

- Kind: `method`
- Defined: [apps/strategies/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/tests/test_views.py:62)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestStrategyCRUD`
- Signature args: `self, auth_client, other_user`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestStrategyCRUD.test_toggle_rule`

- Kind: `method`
- Defined: [apps/strategies/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/tests/test_views.py:67)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestStrategyCRUD`
- Signature args: `self, auth_client, user`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestStrategyCRUD.test_toggle_rule_honors_explicit_state`

- Kind: `method`
- Defined: [apps/strategies/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/tests/test_views.py:76)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestStrategyCRUD`
- Signature args: `self, auth_client, user`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestStrategyCRUD.test_delete_rule`

- Kind: `method`
- Defined: [apps/strategies/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/tests/test_views.py:85)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestStrategyCRUD`
- Signature args: `self, auth_client, user`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestStrategyCRUD.test_unauthenticated_rejected`

- Kind: `method`
- Defined: [apps/strategies/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/tests/test_views.py:91)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestStrategyCRUD`
- Signature args: `self`

### Static Usages

- [apps/portfolio/tests/test_user_portfolio.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_user_portfolio.py:40): `def test_unauthenticated_rejected(self):`
- [apps/tickers/tests/test_watchlist.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/tests/test_watchlist.py:55): `def test_unauthenticated_rejected(self, ticker):`

## `TestStrategyCRUD.test_create_rule_with_ticker`

- Kind: `method`
- Defined: [apps/strategies/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/tests/test_views.py:96)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestStrategyCRUD`
- Signature args: `self, auth_client, user, ticker`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestStrategyCRUD.test_patch_rule_updates_tickers`

- Kind: `method`
- Defined: [apps/strategies/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/tests/test_views.py:106)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestStrategyCRUD`
- Signature args: `self, auth_client, user, ticker`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestStrategyCRUD.test_patch_conditions_and_actions_preserves_order`

- Kind: `method`
- Defined: [apps/strategies/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/tests/test_views.py:124)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestStrategyCRUD`
- Signature args: `self, auth_client, user`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestStrategyCRUD.test_patch_name_preserves_conditions`

- Kind: `method`
- Defined: [apps/strategies/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/tests/test_views.py:150)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestStrategyCRUD`
- Signature args: `self, auth_client, user`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestStrategyCRUD.test_list_includes_execution_summary`

- Kind: `method`
- Defined: [apps/strategies/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/tests/test_views.py:165)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestStrategyCRUD`
- Signature args: `self, auth_client, user`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestStrategyCRUD.test_rejects_invalid_condition_operator`

- Kind: `method`
- Defined: [apps/strategies/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/tests/test_views.py:184)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestStrategyCRUD`
- Signature args: `self, auth_client`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestStrategyCRUD.test_rejects_auto_trade_action`

- Kind: `method`
- Defined: [apps/strategies/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/tests/test_views.py:195)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestStrategyCRUD`
- Signature args: `self, auth_client`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestStrategyCRUD.test_engine_logs_triggered_and_non_triggered_evaluations`

- Kind: `method`
- Defined: [apps/strategies/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/tests/test_views.py:206)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestStrategyCRUD`
- Signature args: `self, user, ticker`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `StrategyListCreateView.get_queryset`

- Kind: `method`
- Defined: [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:13)
- Use case: Getter/helper function used to fetch or derive data.
- Parent class/context: `StrategyListCreateView`
- Signature args: `self`

### Static Usages

- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:125): `def get_queryset(self):`
- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:155): `def get_queryset(self):`
- [apps/intelligence/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/views.py:21): `def get_queryset(self):`
- [apps/intelligence/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/views.py:57): `def get_queryset(self):`
- [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:112): `def get_queryset(self):`
- [apps/portfolio/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/views.py:259): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:47): `queryset = self.filter_queryset(self.get_queryset())`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:73): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:112): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:128): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:167): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:198): `def get_queryset(self):`
- [apps/social/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/views.py:22): `def get_queryset(self):`
- [apps/social/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/views.py:31): `def get_queryset(self):`
- [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:27): `def get_queryset(self):`
- [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:56): `def get_queryset(self):`

## `StrategyListCreateView.perform_create`

- Kind: `method`
- Defined: [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:20)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `StrategyListCreateView`
- Signature args: `self, serializer`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `StrategyDetailView.get_queryset`

- Kind: `method`
- Defined: [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:27)
- Use case: Getter/helper function used to fetch or derive data.
- Parent class/context: `StrategyDetailView`
- Signature args: `self`

### Static Usages

- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:125): `def get_queryset(self):`
- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:155): `def get_queryset(self):`
- [apps/intelligence/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/views.py:21): `def get_queryset(self):`
- [apps/intelligence/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/views.py:57): `def get_queryset(self):`
- [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:112): `def get_queryset(self):`
- [apps/portfolio/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/views.py:259): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:47): `queryset = self.filter_queryset(self.get_queryset())`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:73): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:112): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:128): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:167): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:198): `def get_queryset(self):`
- [apps/social/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/views.py:22): `def get_queryset(self):`
- [apps/social/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/views.py:31): `def get_queryset(self):`
- [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:13): `def get_queryset(self):`
- [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:56): `def get_queryset(self):`

## `StrategyToggleView.post`

- Kind: `method`
- Defined: [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:36)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `StrategyToggleView`
- Signature args: `self, request, pk`

### Static Usages

- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:11): `tries to render message templates during the post-login flow.`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:10): `resp = client.post("/api/auth/registration/", {`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:22): `resp = client.post("/api/auth/registration/", {`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:8): `resp = auth_client.post("/api/auth/api-keys/", {`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:23): `create_resp = auth_client.post("/api/auth/api-keys/", {`
- [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:10): `response = auth_client.post("/api/auth/password/change/", {})`
- [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:16): `response = client.post("/api/auth/password/reset/", {"email": "x@y.com"})`
- [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:23): `response = APIClient().post(`
- [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:38): `response = client.post(`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:61): `resp = client.post("/api/auth/token/refresh/", {"refresh": str(refresh)})`
- [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:28): `@method_decorator(ratelimit(key="ip", rate="20/m", method="POST", block=True), name="post")`
- [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:38): `@method_decorator(ratelimit(key="ip", rate="20/m", method="POST", block=True), name="post")`
- [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:152): `def post(self, request):`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:93): `assert APIClient().post(self.URL).status_code == 401`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:102): `assert auth_client.post(self.URL, body, format="json").status_code == 403`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:111): `response = analyst_client.post(self.URL, body, format="json")`
- [apps/intelligence/tests/test_memory.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_memory.py:58): `content=f"post {i}",`
- [apps/intelligence/tests/test_memory.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_memory.py:59): `cleaned_text=f"post {i}",`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:60): `logger.warning("%s returned incomplete post for %s", fetcher.__class__.__name__, symbol)`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:86): `texts = [post.cleaned_text or post.content for post in unscored]`
- ... 21 shown references truncated to first 20 matches

## `StrategyExecutionListView.get_queryset`

- Kind: `method`
- Defined: [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:56)
- Use case: Getter/helper function used to fetch or derive data.
- Parent class/context: `StrategyExecutionListView`
- Signature args: `self`

### Static Usages

- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:125): `def get_queryset(self):`
- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:155): `def get_queryset(self):`
- [apps/intelligence/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/views.py:21): `def get_queryset(self):`
- [apps/intelligence/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/views.py:57): `def get_queryset(self):`
- [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:112): `def get_queryset(self):`
- [apps/portfolio/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/views.py:259): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:47): `queryset = self.filter_queryset(self.get_queryset())`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:73): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:112): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:128): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:167): `def get_queryset(self):`
- [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:198): `def get_queryset(self):`
- [apps/social/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/views.py:22): `def get_queryset(self):`
- [apps/social/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/views.py:31): `def get_queryset(self):`
- [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:13): `def get_queryset(self):`
- [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:27): `def get_queryset(self):`

## `Ticker.__str__`

- Kind: `method`
- Defined: [apps/tickers/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/models.py:11)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `Ticker`
- Signature args: `self`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `Watchlist.__str__`

- Kind: `method`
- Defined: [apps/tickers/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/models.py:25)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `Watchlist`
- Signature args: `self`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestWatchlist.test_add_ticker_to_watchlist`

- Kind: `method`
- Defined: [apps/tickers/tests/test_watchlist.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/tests/test_watchlist.py:31)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestWatchlist`
- Signature args: `self, auth_client, ticker`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestWatchlist.test_list_watchlist`

- Kind: `method`
- Defined: [apps/tickers/tests/test_watchlist.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/tests/test_watchlist.py:36)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestWatchlist`
- Signature args: `self, auth_client, ticker`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestWatchlist.test_remove_from_watchlist`

- Kind: `method`
- Defined: [apps/tickers/tests/test_watchlist.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/tests/test_watchlist.py:42)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestWatchlist`
- Signature args: `self, auth_client, ticker`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestWatchlist.test_watchlist_isolation`

- Kind: `method`
- Defined: [apps/tickers/tests/test_watchlist.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/tests/test_watchlist.py:47)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestWatchlist`
- Signature args: `self, auth_client, ticker, db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `TestWatchlist.test_unauthenticated_rejected`

- Kind: `method`
- Defined: [apps/tickers/tests/test_watchlist.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/tests/test_watchlist.py:55)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TestWatchlist`
- Signature args: `self, ticker`

### Static Usages

- [apps/portfolio/tests/test_user_portfolio.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_user_portfolio.py:40): `def test_unauthenticated_rejected(self):`
- [apps/strategies/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/tests/test_views.py:91): `def test_unauthenticated_rejected(self):`

## `WatchlistListCreateView.get`

- Kind: `method`
- Defined: [apps/tickers/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/views.py:25)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `WatchlistListCreateView`
- Signature args: `self, request`
- Endpoint routes: `token/refresh/`

### Static Usages

- [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:47): `x_api_key = request.META.get("HTTP_X_API_KEY")`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:36): `('groups', models.ManyToManyField(blank=True, help_text='The groups this user belongs to. A user will get all permissions granted to each of their groups.', related_name='user_set', related_query_name='user', to='auth.gr`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:59): `email = data.get("email", "")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:32): `resp = auth_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:38): `resp = admin_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:49): `resp = admin_client.get("/api/auth/admin/users/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:32): `request = self.factory.get("/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:69): `request = self.factory.get("/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:16): `db_key = APIKey.objects.get(id=body["id"])`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:30): `list_resp = auth_client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:36): `assert APIKey.objects.get(id=key_id).is_active is False`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:53): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:70): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:87): `resp = client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:31): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:50): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:17): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:22): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:42): `resp = client.get("/api/audit/decisions/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:52): `resp = client.get("/api/audit/decisions/")`
- ... 21 shown references truncated to first 20 matches

## `WatchlistListCreateView.post`

- Kind: `method`
- Defined: [apps/tickers/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/views.py:29)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `WatchlistListCreateView`
- Signature args: `self, request`

### Static Usages

- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:11): `tries to render message templates during the post-login flow.`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:10): `resp = client.post("/api/auth/registration/", {`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:22): `resp = client.post("/api/auth/registration/", {`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:8): `resp = auth_client.post("/api/auth/api-keys/", {`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:23): `create_resp = auth_client.post("/api/auth/api-keys/", {`
- [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:10): `response = auth_client.post("/api/auth/password/change/", {})`
- [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:16): `response = client.post("/api/auth/password/reset/", {"email": "x@y.com"})`
- [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:23): `response = APIClient().post(`
- [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:38): `response = client.post(`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:61): `resp = client.post("/api/auth/token/refresh/", {"refresh": str(refresh)})`
- [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:28): `@method_decorator(ratelimit(key="ip", rate="20/m", method="POST", block=True), name="post")`
- [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:38): `@method_decorator(ratelimit(key="ip", rate="20/m", method="POST", block=True), name="post")`
- [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:152): `def post(self, request):`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:93): `assert APIClient().post(self.URL).status_code == 401`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:102): `assert auth_client.post(self.URL, body, format="json").status_code == 403`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:111): `response = analyst_client.post(self.URL, body, format="json")`
- [apps/intelligence/tests/test_memory.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_memory.py:58): `content=f"post {i}",`
- [apps/intelligence/tests/test_memory.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_memory.py:59): `cleaned_text=f"post {i}",`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:60): `logger.warning("%s returned incomplete post for %s", fetcher.__class__.__name__, symbol)`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:86): `texts = [post.cleaned_text or post.content for post in unscored]`
- ... 21 shown references truncated to first 20 matches

## `TickerMoodView.get`

- Kind: `method`
- Defined: [apps/tickers/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/views.py:42)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `TickerMoodView`
- Signature args: `self, request, symbol`
- Endpoint routes: `token/refresh/`

### Static Usages

- [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:47): `x_api_key = request.META.get("HTTP_X_API_KEY")`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:36): `('groups', models.ManyToManyField(blank=True, help_text='The groups this user belongs to. A user will get all permissions granted to each of their groups.', related_name='user_set', related_query_name='user', to='auth.gr`
- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:59): `email = data.get("email", "")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:32): `resp = auth_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:38): `resp = admin_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:49): `resp = admin_client.get("/api/auth/admin/users/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:32): `request = self.factory.get("/")`
- [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:69): `request = self.factory.get("/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:16): `db_key = APIKey.objects.get(id=body["id"])`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:30): `list_resp = auth_client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:36): `assert APIKey.objects.get(id=key_id).is_active is False`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:53): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:70): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:87): `resp = client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:31): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:50): `response = APIClient().get("/api/auth/google/redirect/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:17): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:22): `resp = client.get("/api/tickers/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:42): `resp = client.get("/api/audit/decisions/")`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:52): `resp = client.get("/api/audit/decisions/")`
- ... 21 shown references truncated to first 20 matches

## `WatchlistDeleteView.delete`

- Kind: `method`
- Defined: [apps/tickers/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/views.py:62)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Parent class/context: `WatchlistDeleteView`
- Signature args: `self, request, symbol`

### Static Usages

- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:66): `resp = admin_client.delete(f"/api/auth/admin/users/{user_id}/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:34): `del_resp = auth_client.delete(f"/api/auth/api-keys/{key_id}/")`
- [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:175): `def delete(self, request, pk):`
- [apps/market/alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/alpaca_stream.py:33): `ActiveMarketSubscription.objects.filter(expires_at__lt=now).delete()`
- [apps/market/consumers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/consumers.py:68): `ActiveMarketSubscription.objects.filter(channel_name=self.channel_name).delete()`
- [apps/market/management/commands/purge_seed_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/purge_seed_prices.py:33): `self.style.WARNING(f"[dry-run] Seed snapshots to delete: {count}")`
- [apps/market/management/commands/purge_seed_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/purge_seed_prices.py:37): `deleted, _ = qs.delete()`
- [apps/pipeline/tasks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tasks.py:32): `cache.delete(PIPELINE_LOCK_KEY)`
- [apps/pipeline/tests/test_tasks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_tasks.py:12): `cache.delete(PIPELINE_LOCK_KEY)`
- [apps/pipeline/tests/test_tasks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_tasks.py:14): `cache.delete(PIPELINE_LOCK_KEY)`
- [apps/portfolio/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/views.py:205): `position.delete()`
- [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:162): `instance.conditions.all().delete()`
- [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:167): `instance.actions.all().delete()`
- [apps/strategies/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/tests/test_views.py:87): `resp = auth_client.delete(f"/api/strategies/{rule.id}/")`
- [apps/tickers/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/tests/test_views.py:56): `response = client.delete("/api/tickers/GME/")`
- [apps/tickers/tests/test_watchlist.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/tests/test_watchlist.py:44): `resp = auth_client.delete("/api/watchlist/AAPL/")`
- [apps/tickers/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/urls.py:16): `path("watchlist/<str:symbol>/", WatchlistDeleteView.as_view(), name="watchlist-delete"),`
- [apps/tickers/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/views.py:65): `).delete()`

