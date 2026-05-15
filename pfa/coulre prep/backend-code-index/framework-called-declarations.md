# Framework-Called Declarations

These declarations often show `no direct textual references` because Django, DRF, Channels, Celery, or pytest call them dynamically by convention.

Use this file when a method looks unused but has a framework role.

## `APIKeyAuthentication.authenticate`

- Defined: [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:17)
- Runtime caller: DRF authentication pipeline calls this for each request using this auth class.
- Class bases: `authentication.BaseAuthentication`

## `APIKeyAuthentication.authenticate_header`

- Defined: [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:52)
- Runtime caller: DRF authentication pipeline calls this for each request using this auth class.
- Class bases: `authentication.BaseAuthentication`

## `CustomUser.__str__`

- Defined: [apps/accounts/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/models.py:18)
- Runtime caller: Django/Python calls this for object display in admin, shell, logs, and string conversion.
- Class bases: `AbstractUser`

## `APIKey.__str__`

- Defined: [apps/accounts/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/models.py:42)
- Runtime caller: Django/Python calls this for object display in admin, shell, logs, and string conversion.
- Class bases: `models.Model`

## `UserPreference.__str__`

- Defined: [apps/accounts/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/models.py:62)
- Runtime caller: Django/Python calls this for object display in admin, shell, logs, and string conversion.
- Class bases: `models.Model`

## `IsAdmin.has_permission`

- Defined: [apps/accounts/permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/permissions.py:10)
- Runtime caller: DRF permission pipeline calls this while authorizing a request.
- Class bases: `BasePermission`

## `IsAnalyst.has_permission`

- Defined: [apps/accounts/permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/permissions.py:17)
- Runtime caller: DRF permission pipeline calls this while authorizing a request.
- Class bases: `BasePermission`

## `IsAnalystOrAdmin.has_permission`

- Defined: [apps/accounts/permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/permissions.py:24)
- Runtime caller: DRF permission pipeline calls this while authorizing a request.
- Class bases: `BasePermission`

## `HasPermission.has_permission`

- Defined: [apps/accounts/permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/permissions.py:41)
- Runtime caller: DRF permission pipeline calls this while authorizing a request.
- Class bases: `BasePermission`

## `ScopedAPIKeyPermission.has_permission`

- Defined: [apps/accounts/permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/permissions.py:53)
- Runtime caller: DRF permission pipeline calls this while authorizing a request.
- Class bases: `BasePermission`

## `ScopedUserPermission.has_permission`

- Defined: [apps/accounts/permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/permissions.py:70)
- Runtime caller: DRF permission pipeline calls this while authorizing a request.
- Class bases: `BasePermission`

## `PasswordResetSerializer.get_email_options`

- Defined: [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:17)
- Runtime caller: DRF serializer lifecycle calls this during validation, save, or representation.
- Class bases: `BasePasswordResetSerializer`

## `CrowdSignalRegisterSerializer.get_cleaned_data`

- Defined: [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:57)
- Runtime caller: DRF serializer lifecycle calls this during validation, save, or representation.
- Class bases: `BaseRegisterSerializer`

## `CrowdSignalRegisterSerializer.validate_email`

- Defined: [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:64)
- Runtime caller: DRF serializer lifecycle calls this during validation, save, or representation.
- Class bases: `BaseRegisterSerializer`

## `test_register_creates_user`

- Defined: [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:8)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_register_password_mismatch_returns_400`

- Defined: [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:20)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_admin_stats_requires_admin`

- Defined: [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:31)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_admin_stats_returns_counts`

- Defined: [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:37)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_admin_user_list`

- Defined: [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:48)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_admin_user_update_role`

- Defined: [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:56)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_admin_user_delete`

- Defined: [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:64)
- Runtime caller: pytest discovers and runs this test function by name.

## `TestAnalystRole.test_role_field_choices_include_analyst`

- Defined: [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:11)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestAnalystRole.test_create_user_with_analyst_role`

- Defined: [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:16)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestIsAnalystPermission.test_grants_analyst_role`

- Defined: [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:36)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestIsAnalystPermission.test_denies_user_role`

- Defined: [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:42)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestIsAnalystPermission.test_denies_admin_role`

- Defined: [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:48)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestIsAnalystPermission.test_denies_unauthenticated`

- Defined: [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:54)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestIsAnalystOrAdminPermission.test_grants_analyst`

- Defined: [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:73)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestIsAnalystOrAdminPermission.test_grants_admin`

- Defined: [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:79)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestIsAnalystOrAdminPermission.test_denies_user_role`

- Defined: [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:85)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestIsAnalystOrAdminPermission.test_denies_unauthenticated`

- Defined: [apps/accounts/tests/test_analyst_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_analyst_role.py:91)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `test_create_api_key_returns_raw_key_once`

- Defined: [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:7)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_list_and_revoke_api_key`

- Defined: [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:22)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_api_key_auth_with_scope_can_access_scoped_read_endpoint`

- Defined: [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:40)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_api_key_without_scope_gets_403`

- Defined: [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:58)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_api_key_cannot_manage_other_api_keys`

- Defined: [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:75)
- Runtime caller: pytest discovers and runs this test function by name.

## `TestCustomUser.test_create_user`

- Defined: [apps/accounts/tests/test_models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_models.py:7)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestCustomUser.test_username_field_is_email`

- Defined: [apps/accounts/tests/test_models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_models.py:15)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestCustomUser.test_default_role_is_user`

- Defined: [apps/accounts/tests/test_models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_models.py:18)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestCustomUser.test_admin_role`

- Defined: [apps/accounts/tests/test_models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_models.py:24)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestAPIKey.test_create_api_key`

- Defined: [apps/accounts/tests/test_models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_models.py:33)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `test_google_redirect_uses_frontend_callback_uri`

- Defined: [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:30)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_google_redirect_reports_missing_oauth_config`

- Defined: [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:49)
- Runtime caller: pytest discovers and runs this test function by name.

## `TestPasswordEndpointsRouting.test_password_change_url_resolves`

- Defined: [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:9)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestPasswordEndpointsRouting.test_password_reset_url_resolves`

- Defined: [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:13)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestPasswordEndpointsRouting.test_password_reset_email_uses_frontend_confirm_url`

- Defined: [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:19)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestPasswordEndpointsRouting.test_password_reset_confirm_url_resolves`

- Defined: [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:35)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestPermissions.test_authenticated_user_can_access_protected_endpoint`

- Defined: [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:10)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestPermissions.test_unauthenticated_user_rejected`

- Defined: [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:20)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestPermissions.test_regular_user_cannot_resolve_alerts`

- Defined: [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:25)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestPermissions.test_admin_can_access_audit`

- Defined: [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:35)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestPermissions.test_regular_user_cannot_access_audit`

- Defined: [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:45)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestPermissions.test_jwt_refresh_works`

- Defined: [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:55)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestUserPreferenceModel.test_default_values`

- Defined: [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:8)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestUserPreferenceModel.test_one_to_one_with_user`

- Defined: [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:19)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestUserPreferenceEndpoint.test_anon_get_returns_401`

- Defined: [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:32)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestUserPreferenceEndpoint.test_auth_get_autocreates_default_row`

- Defined: [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:37)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestUserPreferenceEndpoint.test_patch_updates_fields`

- Defined: [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:49)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestUserPreferenceEndpoint.test_patch_invalid_theme_returns_400`

- Defined: [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:58)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestUserPreferenceEndpoint.test_patch_invalid_digest_returns_400`

- Defined: [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:64)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestUserProfileEndpoint.test_get_includes_profile_name_fields`

- Defined: [apps/accounts/tests/test_user_profile.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_profile.py:8)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestUserProfileEndpoint.test_patch_updates_profile_name_fields`

- Defined: [apps/accounts/tests/test_user_profile.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_profile.py:19)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `test_user_scope_flag_off_keeps_legacy_behavior`

- Defined: [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:19)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_user_scope_flag_on_blocks_missing_scope`

- Defined: [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:41)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_user_scope_flag_on_allows_matching_scope`

- Defined: [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:56)
- Runtime caller: pytest discovers and runs this test function by name.

## `GoogleOAuthRedirectView.get`

- Defined: [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:53)
- Runtime caller: DRF dispatch calls this `GET` handler when the matching HTTP method hits the view.
- Class bases: `APIView`

## `GitHubOAuthRedirectView.get`

- Defined: [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:83)
- Runtime caller: DRF dispatch calls this `GET` handler when the matching HTTP method hits the view.
- Class bases: `APIView`

## `AdminStatsView.get`

- Defined: [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:110)
- Runtime caller: DRF dispatch calls this `GET` handler when the matching HTTP method hits the view.
- Class bases: `APIView`

## `UserPreferenceView.get`

- Defined: [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:130)
- Runtime caller: DRF dispatch calls this `GET` handler when the matching HTTP method hits the view.
- Class bases: `APIView`

## `UserPreferenceView.patch`

- Defined: [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:134)
- Runtime caller: DRF dispatch calls this `PATCH` handler when the matching HTTP method hits the view.
- Class bases: `APIView`

## `APIKeyListCreateView.get`

- Defined: [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:146)
- Runtime caller: DRF dispatch calls this `GET` handler when the matching HTTP method hits the view.
- Class bases: `APIView`

## `APIKeyListCreateView.post`

- Defined: [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:152)
- Runtime caller: DRF dispatch calls this `POST` handler when the matching HTTP method hits the view.
- Class bases: `APIView`

## `APIKeyRevokeView.delete`

- Defined: [apps/accounts/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/views.py:175)
- Runtime caller: DRF dispatch calls this `DELETE` handler when the matching HTTP method hits the view.
- Class bases: `APIView`

## `BacktestRun.__str__`

- Defined: [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:34)
- Runtime caller: Django/Python calls this for object display in admin, shell, logs, and string conversion.
- Class bases: `models.Model`

## `BacktestRequestSerializer.validate`

- Defined: [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:15)
- Runtime caller: DRF serializer lifecycle calls this during validation, save, or representation.
- Class bases: `serializers.Serializer`

## `TestRunBacktest.test_signal_strategy_produces_metrics`

- Defined: [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:41)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestRunBacktest.test_unknown_symbol_raises`

- Defined: [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:59)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestRunBacktest.test_window_too_long_raises`

- Defined: [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:68)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestRunBacktest.test_sentiment_threshold_strategy_supported`

- Defined: [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:77)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestBacktestEndpoints.test_anon_401`

- Defined: [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:91)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestBacktestEndpoints.test_user_403`

- Defined: [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:95)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestBacktestEndpoints.test_analyst_post_creates_run`

- Defined: [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:104)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestBacktestEndpoints.test_get_list_only_own_runs`

- Defined: [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:117)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestBacktestEndpoints.test_get_detail_other_user_404`

- Defined: [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:137)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestBulkExport.test_user_403`

- Defined: [apps/analytics/tests/test_bulk_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_bulk_export.py:13)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestBulkExport.test_analyst_200`

- Defined: [apps/analytics/tests/test_bulk_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_bulk_export.py:16)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestBulkExport.test_returns_signals_for_listed_symbols`

- Defined: [apps/analytics/tests/test_bulk_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_bulk_export.py:19)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestBulkExport.test_csv_format`

- Defined: [apps/analytics/tests/test_bulk_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_bulk_export.py:34)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestCorrelationEndpoint.test_user_403`

- Defined: [apps/analytics/tests/test_correlation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_correlation.py:24)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestCorrelationEndpoint.test_requires_at_least_two_symbols`

- Defined: [apps/analytics/tests/test_correlation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_correlation.py:27)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestCorrelationEndpoint.test_too_many_symbols_returns_400`

- Defined: [apps/analytics/tests/test_correlation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_correlation.py:30)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestCorrelationEndpoint.test_returns_matrix`

- Defined: [apps/analytics/tests/test_correlation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_correlation.py:34)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestCorrelationEndpoint.test_flat_series_returns_null_cell`

- Defined: [apps/analytics/tests/test_correlation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_correlation.py:47)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `test_volume_forecast_returns_503_when_timesfm_unavailable`

- Defined: [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:31)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_volume_forecast_returns_400_for_insufficient_history`

- Defined: [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:45)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_volume_forecast_returns_200_with_mocked_forecast`

- Defined: [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:55)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_volume_forecast_does_not_cache_error_responses`

- Defined: [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:75)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_breadth_forecast_returns_history_for_supported_windows`

- Defined: [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:121)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_breadth_forecast_returns_503_when_timesfm_unavailable`

- Defined: [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:139)
- Runtime caller: pytest discovers and runs this test function by name.

## `TestSectorRollup.test_user_403`

- Defined: [apps/analytics/tests/test_sector_rollup.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sector_rollup.py:25)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestSectorRollup.test_returns_per_sector_aggregate`

- Defined: [apps/analytics/tests/test_sector_rollup.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sector_rollup.py:28)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestSectorRollup.test_blank_sector_grouped_as_uncategorised`

- Defined: [apps/analytics/tests/test_sector_rollup.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sector_rollup.py:42)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestSentimentLeaderboard.test_user_403`

- Defined: [apps/analytics/tests/test_sentiment_leaderboard.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sentiment_leaderboard.py:25)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestSentimentLeaderboard.test_returns_tickers_sorted_by_bullish_ratio`

- Defined: [apps/analytics/tests/test_sentiment_leaderboard.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sentiment_leaderboard.py:28)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestSentimentLeaderboard.test_invalid_window_400`

- Defined: [apps/analytics/tests/test_sentiment_leaderboard.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sentiment_leaderboard.py:38)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestSignalHeatmap.test_user_403`

- Defined: [apps/analytics/tests/test_signal_heatmap.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_signal_heatmap.py:15)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestSignalHeatmap.test_requires_symbols`

- Defined: [apps/analytics/tests/test_signal_heatmap.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_signal_heatmap.py:18)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestSignalHeatmap.test_returns_rows_with_buckets`

- Defined: [apps/analytics/tests/test_signal_heatmap.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_signal_heatmap.py:21)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestTopMoversEndpoint.test_user_403`

- Defined: [apps/analytics/tests/test_top_movers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_top_movers.py:33)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestTopMoversEndpoint.test_analyst_200`

- Defined: [apps/analytics/tests/test_top_movers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_top_movers.py:36)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestTopMoversEndpoint.test_returns_movers_sorted_by_delta`

- Defined: [apps/analytics/tests/test_top_movers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_top_movers.py:39)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestTopMoversEndpoint.test_invalid_window_returns_400`

- Defined: [apps/analytics/tests/test_top_movers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_top_movers.py:53)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestTopMoversEndpoint.test_empty_returns_empty_list`

- Defined: [apps/analytics/tests/test_top_movers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_top_movers.py:56)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TopMoversView.get`

- Defined: [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:45)
- Runtime caller: DRF dispatch calls this `GET` handler when the matching HTTP method hits the view.
- Class bases: `APIView`

## `SentimentLeaderboardView.get`

- Defined: [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:63)
- Runtime caller: DRF dispatch calls this `GET` handler when the matching HTTP method hits the view.
- Class bases: `APIView`

## `CorrelationView.get`

- Defined: [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:78)
- Runtime caller: DRF dispatch calls this `GET` handler when the matching HTTP method hits the view.
- Class bases: `APIView`

## `SectorRollupView.get`

- Defined: [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:95)
- Runtime caller: DRF dispatch calls this `GET` handler when the matching HTTP method hits the view.
- Class bases: `APIView`

## `SignalHeatmapView.get`

- Defined: [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:106)
- Runtime caller: DRF dispatch calls this `GET` handler when the matching HTTP method hits the view.
- Class bases: `APIView`

## `BacktestRunListCreateView.get_queryset`

- Defined: [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:125)
- Runtime caller: DRF generic view lifecycle calls this override while handling the request.
- Class bases: `generics.ListCreateAPIView`

## `BacktestRunListCreateView.get_throttles`

- Defined: [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:128)
- Runtime caller: DRF generic view lifecycle calls this override while handling the request.
- Class bases: `generics.ListCreateAPIView`

## `BacktestRunListCreateView.create`

- Defined: [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:133)
- Runtime caller: DRF generic view lifecycle calls this override while handling the request.
- Class bases: `generics.ListCreateAPIView`

## `BacktestRunDetailView.get_queryset`

- Defined: [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:155)
- Runtime caller: DRF generic view lifecycle calls this override while handling the request.
- Class bases: `generics.RetrieveAPIView`

## `VolumeForecastView.get`

- Defined: [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:164)
- Runtime caller: DRF dispatch calls this `GET` handler when the matching HTTP method hits the view.
- Class bases: `APIView`

## `BreadthForecastView.get`

- Defined: [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:241)
- Runtime caller: DRF dispatch calls this `GET` handler when the matching HTTP method hits the view.
- Class bases: `APIView`

## `TestEventBus.test_publish_sends_to_redis`

- Defined: [apps/events/tests/test_bus.py](/home/super_user_zakaria/Dev/pfa/backend/apps/events/tests/test_bus.py:10)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestEventBus.test_publish_includes_timestamp`

- Defined: [apps/events/tests/test_bus.py](/home/super_user_zakaria/Dev/pfa/backend/apps/events/tests/test_bus.py:24)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestExport.test_export_json`

- Defined: [apps/export/tests/test_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/tests/test_export.py:32)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestExport.test_export_csv`

- Defined: [apps/export/tests/test_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/tests/test_export.py:43)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestExport.test_unauthenticated_denied`

- Defined: [apps/export/tests/test_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/tests/test_export.py:52)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestExport.test_unknown_ticker_returns_404`

- Defined: [apps/export/tests/test_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/tests/test_export.py:57)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestExport.test_invalid_date_returns_400`

- Defined: [apps/export/tests/test_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/tests/test_export.py:61)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `test_signals_export_json`

- Defined: [apps/export/tests/test_global_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/tests/test_global_export.py:10)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_signals_export_csv`

- Defined: [apps/export/tests/test_global_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/tests/test_global_export.py:24)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_portfolio_export_json`

- Defined: [apps/export/tests/test_global_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/tests/test_global_export.py:32)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_portfolio_export_csv`

- Defined: [apps/export/tests/test_global_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/tests/test_global_export.py:43)
- Runtime caller: pytest discovers and runs this test function by name.

## `TickerExportView.get`

- Defined: [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:50)
- Runtime caller: DRF dispatch calls this `GET` handler when the matching HTTP method hits the view.
- Class bases: `APIView`

## `GlobalSignalExportView.get`

- Defined: [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:162)
- Runtime caller: DRF dispatch calls this `GET` handler when the matching HTTP method hits the view.
- Class bases: `APIView`

## `BulkExportView.get_permissions`

- Defined: [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:232)
- Runtime caller: DRF generic view lifecycle calls this override while handling the request.
- Class bases: `APIView`

## `BulkExportView.get`

- Defined: [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:236)
- Runtime caller: DRF dispatch calls this `GET` handler when the matching HTTP method hits the view.
- Class bases: `APIView`

## `PortfolioExportView.get`

- Defined: [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:349)
- Runtime caller: DRF dispatch calls this `GET` handler when the matching HTTP method hits the view.
- Class bases: `APIView`

## `compute_mood_snapshots_all`

- Defined: [apps/intelligence/tasks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tasks.py:16)
- Runtime caller: Celery registers this function as a task; workers/beat call it by task name or queue message.

## `auto_retrain`

- Defined: [apps/intelligence/tasks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tasks.py:38)
- Runtime caller: Celery registers this function as a task; workers/beat call it by task name or queue message.

## `test_compute_volume_z_empty_baseline_returns_zero`

- Defined: [apps/intelligence/tests/test_detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_detector.py:19)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_compute_volume_z_zero_std_returns_zero`

- Defined: [apps/intelligence/tests/test_detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_detector.py:24)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_compute_volume_z_spike_returns_positive_z`

- Defined: [apps/intelligence/tests/test_detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_detector.py:29)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_compute_volume_z_normal_volume_returns_low_z`

- Defined: [apps/intelligence/tests/test_detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_detector.py:35)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_compute_pump_score_formula`

- Defined: [apps/intelligence/tests/test_detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_detector.py:41)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_compute_pump_score_defaults_alpha_1_beta_1_gamma_1`

- Defined: [apps/intelligence/tests/test_detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_detector.py:50)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_compute_pump_score_penalises_high_consistency`

- Defined: [apps/intelligence/tests/test_detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_detector.py:55)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_detect_pump_pattern_none_when_below_threshold`

- Defined: [apps/intelligence/tests/test_detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_detector.py:93)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_detect_pump_pattern_creates_flag_on_volume_spike`

- Defined: [apps/intelligence/tests/test_detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_detector.py:109)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_detect_pump_pattern_no_flag_without_baseline`

- Defined: [apps/intelligence/tests/test_detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_detector.py:131)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_classify_mood_euphoric`

- Defined: [apps/intelligence/tests/test_memory.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_memory.py:18)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_classify_mood_panic`

- Defined: [apps/intelligence/tests/test_memory.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_memory.py:23)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_classify_mood_uncertain`

- Defined: [apps/intelligence/tests/test_memory.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_memory.py:28)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_classify_mood_bullish`

- Defined: [apps/intelligence/tests/test_memory.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_memory.py:33)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_classify_mood_bearish`

- Defined: [apps/intelligence/tests/test_memory.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_memory.py:38)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_compute_mood_snapshot_creates_row`

- Defined: [apps/intelligence/tests/test_memory.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_memory.py:67)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_compute_mood_snapshot_returns_none_without_posts`

- Defined: [apps/intelligence/tests/test_memory.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_memory.py:79)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_compute_mood_snapshot_ignores_posts_outside_window`

- Defined: [apps/intelligence/tests/test_memory.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_memory.py:85)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_compute_mood_snapshot_classifies_panic`

- Defined: [apps/intelligence/tests/test_memory.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_memory.py:97)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_mood_endpoint_returns_recent_snapshots`

- Defined: [apps/intelligence/tests/test_mood_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_mood_api.py:36)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_mood_endpoint_empty_returns_empty_list`

- Defined: [apps/intelligence/tests/test_mood_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_mood_api.py:57)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_mood_endpoint_unknown_ticker_404`

- Defined: [apps/intelligence/tests/test_mood_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_mood_api.py:64)
- Runtime caller: pytest discovers and runs this test function by name.

## `TestMoodSnapshotList.test_user_403`

- Defined: [apps/intelligence/tests/test_mood_endpoint.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_mood_endpoint.py:20)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestMoodSnapshotList.test_analyst_200`

- Defined: [apps/intelligence/tests/test_mood_endpoint.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_mood_endpoint.py:23)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestMoodSnapshotList.test_returns_snapshot_list`

- Defined: [apps/intelligence/tests/test_mood_endpoint.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_mood_endpoint.py:26)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestMoodSnapshotList.test_filter_by_ticker`

- Defined: [apps/intelligence/tests/test_mood_endpoint.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_mood_endpoint.py:34)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `test_compute_mood_snapshots_all_runs_for_watched_tickers`

- Defined: [apps/intelligence/tests/test_mood_task.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_mood_task.py:23)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_compute_mood_snapshots_all_skips_unwatched`

- Defined: [apps/intelligence/tests/test_mood_task.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_mood_task.py:40)
- Runtime caller: pytest discovers and runs this test function by name.

## `TestManipulationFlagListPerms.test_anon_401`

- Defined: [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:8)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestManipulationFlagListPerms.test_user_403`

- Defined: [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:12)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestManipulationFlagListPerms.test_analyst_200`

- Defined: [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:15)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestManipulationFlagListPerms.test_admin_200`

- Defined: [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:18)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestRetrainLogListPerms.test_user_403`

- Defined: [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:26)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestRetrainLogListPerms.test_analyst_200`

- Defined: [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:29)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestRetrainLogListPerms.test_admin_200`

- Defined: [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:32)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestManipulationFlagReviewStaysAdminOnly.test_analyst_403`

- Defined: [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:43)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestManipulationFlagReviewStaysAdminOnly.test_admin_200`

- Defined: [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:51)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `test_skips_when_record_count_below_threshold`

- Defined: [apps/intelligence/tests/test_retrainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_retrainer.py:41)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_skips_when_accuracy_above_threshold`

- Defined: [apps/intelligence/tests/test_retrainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_retrainer.py:50)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_triggers_retrain_when_accuracy_below_threshold`

- Defined: [apps/intelligence/tests/test_retrainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_retrainer.py:59)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_skips_when_recent_retrain_within_cooldown`

- Defined: [apps/intelligence/tests/test_retrainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_retrainer.py:79)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_evaluate_signal_accuracy_invokes_retrainer_check`

- Defined: [apps/intelligence/tests/test_retrainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_retrainer.py:100)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_triggers_retrain_when_prior_retrain_older_than_cooldown`

- Defined: [apps/intelligence/tests/test_retrainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_retrainer.py:132)
- Runtime caller: pytest discovers and runs this test function by name.

## `ManipulationFlagListView.get_queryset`

- Defined: [apps/intelligence/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/views.py:21)
- Runtime caller: DRF generic view lifecycle calls this override while handling the request.
- Class bases: `generics.ListAPIView`

## `ManipulationFlagReviewView.patch`

- Defined: [apps/intelligence/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/views.py:35)
- Runtime caller: DRF dispatch calls this `PATCH` handler when the matching HTTP method hits the view.
- Class bases: `APIView`

## `MoodSnapshotListView.get_queryset`

- Defined: [apps/intelligence/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/views.py:57)
- Runtime caller: DRF generic view lifecycle calls this override while handling the request.
- Class bases: `generics.ListAPIView`

## `MarketConsumer.connect`

- Defined: [apps/market/consumers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/consumers.py:19)
- Runtime caller: Django Channels calls this WebSocket lifecycle method.
- Class bases: `AsyncJsonWebsocketConsumer`

## `MarketConsumer.disconnect`

- Defined: [apps/market/consumers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/consumers.py:29)
- Runtime caller: Django Channels calls this WebSocket lifecycle method.
- Class bases: `AsyncJsonWebsocketConsumer`

## `MarketConsumer.market_update`

- Defined: [apps/market/consumers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/consumers.py:41)
- Runtime caller: Django Channels may call this as a group event handler when `type` maps dots to underscores.
- Class bases: `AsyncJsonWebsocketConsumer`

## `MarketConsumer.receive_json`

- Defined: [apps/market/consumers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/consumers.py:45)
- Runtime caller: Django Channels calls this WebSocket lifecycle method.
- Class bases: `AsyncJsonWebsocketConsumer`

## `MarketConsumer._register_subscription`

- Defined: [apps/market/consumers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/consumers.py:51)
- Runtime caller: Django Channels may call this as a group event handler when `type` maps dots to underscores.
- Class bases: `AsyncJsonWebsocketConsumer`

## `MarketConsumer._unregister_subscription`

- Defined: [apps/market/consumers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/consumers.py:65)
- Runtime caller: Django Channels may call this as a group event handler when `type` maps dots to underscores.
- Class bases: `AsyncJsonWebsocketConsumer`

## `MarketConsumer._extend_subscription`

- Defined: [apps/market/consumers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/consumers.py:71)
- Runtime caller: Django Channels may call this as a group event handler when `type` maps dots to underscores.
- Class bases: `AsyncJsonWebsocketConsumer`

## `MarketConsumer._skip_threaded_registry_for_memory_tests`

- Defined: [apps/market/consumers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/consumers.py:79)
- Runtime caller: Django Channels may call this as a group event handler when `type` maps dots to underscores.
- Class bases: `AsyncJsonWebsocketConsumer`

## `MarketConsumer._skip_registry_for_tests`

- Defined: [apps/market/consumers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/consumers.py:83)
- Runtime caller: Django Channels may call this as a group event handler when `type` maps dots to underscores.
- Class bases: `AsyncJsonWebsocketConsumer`

## `Command.add_arguments`

- Defined: [apps/market/management/commands/check_price_integrity.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/check_price_integrity.py:12)
- Runtime caller: Django management command lifecycle calls this method from `manage.py <command>`.

## `Command.handle`

- Defined: [apps/market/management/commands/check_price_integrity.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/check_price_integrity.py:26)
- Runtime caller: Django management command lifecycle calls this method from `manage.py <command>`.

## `Command.handle`

- Defined: [apps/market/management/commands/fetch_latest_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/fetch_latest_prices.py:8)
- Runtime caller: Django management command lifecycle calls this method from `manage.py <command>`.

## `Command.add_arguments`

- Defined: [apps/market/management/commands/purge_seed_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/purge_seed_prices.py:9)
- Runtime caller: Django management command lifecycle calls this method from `manage.py <command>`.

## `Command.handle`

- Defined: [apps/market/management/commands/purge_seed_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/purge_seed_prices.py:22)
- Runtime caller: Django management command lifecycle calls this method from `manage.py <command>`.

## `Command.handle`

- Defined: [apps/market/management/commands/run_alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/management/commands/run_alpaca_stream.py:8)
- Runtime caller: Django management command lifecycle calls this method from `manage.py <command>`.

## `PriceSnapshot.__str__`

- Defined: [apps/market/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/models.py:33)
- Runtime caller: Django/Python calls this for object display in admin, shell, logs, and string conversion.
- Class bases: `models.Model`

## `TradeTick.__str__`

- Defined: [apps/market/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/models.py:54)
- Runtime caller: Django/Python calls this for object display in admin, shell, logs, and string conversion.
- Class bases: `models.Model`

## `ActiveMarketSubscription.__str__`

- Defined: [apps/market/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/models.py:69)
- Runtime caller: Django/Python calls this for object display in admin, shell, logs, and string conversion.
- Class bases: `models.Model`

## `TestAlpacaStreamLogic.test_handle_bar`

- Defined: [apps/market/tests/test_alpaca_logic.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_alpaca_logic.py:12)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestAlpacaStreamLogic.test_run_reconnect_loop`

- Defined: [apps/market/tests/test_alpaca_logic.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_alpaca_logic.py:43)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestAlpacaStreamLogic.test_handle_trade_persists_tick_and_updates_minute_bar`

- Defined: [apps/market/tests/test_alpaca_logic.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_alpaca_logic.py:70)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestAlpacaStreamLogic.test_get_active_symbols_removes_expired_subscriptions`

- Defined: [apps/market/tests/test_alpaca_logic.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_alpaca_logic.py:109)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `test_market_clock_returns_shape`

- Defined: [apps/market/tests/test_clock.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_clock.py:28)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_market_clock_503_without_credentials`

- Defined: [apps/market/tests/test_clock.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_clock.py:61)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_purge_seed_prices_dry_run_does_not_delete`

- Defined: [apps/market/tests/test_commands.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_commands.py:10)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_purge_seed_prices_deletes_only_seed_rows`

- Defined: [apps/market/tests/test_commands.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_commands.py:24)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_consumer_connects_and_receives_message`

- Defined: [apps/market/tests/test_consumer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_consumer.py:17)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_consumer_disconnects_cleanly`

- Defined: [apps/market/tests/test_consumer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_consumer.py:38)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_sma_5_period_known_values`

- Defined: [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:16)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_sma_3_period`

- Defined: [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:21)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_sma_insufficient_data_returns_none`

- Defined: [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:26)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_ema_known_values`

- Defined: [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:33)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_ema_insufficient_data_returns_none`

- Defined: [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:40)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_ema_smoothing_factor`

- Defined: [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:45)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_rsi_all_gains_returns_100`

- Defined: [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:55)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_rsi_all_losses_returns_0`

- Defined: [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:61)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_rsi_insufficient_data_returns_none`

- Defined: [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:67)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_rsi_mixed_known_range`

- Defined: [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:72)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_bollinger_bands_returns_upper_middle_lower`

- Defined: [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:83)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_bollinger_bands_insufficient_data`

- Defined: [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:93)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_macd_returns_macd_signal_histogram`

- Defined: [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:100)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_macd_insufficient_data`

- Defined: [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:109)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_historical_volatility_known_values`

- Defined: [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:116)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_historical_volatility_constant_prices`

- Defined: [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:125)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_historical_volatility_insufficient_data`

- Defined: [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:131)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_average_true_range_known_values`

- Defined: [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:138)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_average_true_range_insufficient_data`

- Defined: [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:150)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_price_snapshot_has_ohlc_fields`

- Defined: [apps/market/tests/test_models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_models.py:14)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_price_snapshot_ohlc_fields_nullable`

- Defined: [apps/market/tests/test_models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_models.py:32)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_price_snapshot_backward_compatible`

- Defined: [apps/market/tests/test_models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_models.py:46)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_prices_returns_local_live_history`

- Defined: [apps/market/tests/test_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_prices.py:31)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_prices_fetches_alpaca_history_when_no_live_rows`

- Defined: [apps/market/tests/test_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_prices.py:49)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_prices_ignores_seed_data_and_fetches_real_history`

- Defined: [apps/market/tests/test_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_prices.py:89)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_quote_returns_latest_price`

- Defined: [apps/market/tests/test_quote.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_quote.py:31)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_quote_404_when_no_data`

- Defined: [apps/market/tests/test_quote.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_quote.py:40)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_quote_returns_most_recent`

- Defined: [apps/market/tests/test_quote.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_quote.py:47)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_quote_prefers_live_source_over_seed`

- Defined: [apps/market/tests/test_quote.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_quote.py:58)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_quote_fetches_from_alpaca_when_no_local_live_data`

- Defined: [apps/market/tests/test_quote.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_quote.py:80)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_quote_refreshes_stale_live_data`

- Defined: [apps/market/tests/test_quote.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_quote.py:102)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_quote_keeps_recent_live_data_without_refresh`

- Defined: [apps/market/tests/test_quote.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_quote.py:135)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_handle_bar_stores_price_snapshot`

- Defined: [apps/market/tests/test_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_stream.py:20)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_handle_bar_ignores_untracked_ticker`

- Defined: [apps/market/tests/test_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_stream.py:42)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_get_symbols_returns_tracked_tickers`

- Defined: [apps/market/tests/test_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_stream.py:56)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_handle_bar_stores_ohlc_fields`

- Defined: [apps/market/tests/test_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_stream.py:66)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_handle_bar_pushes_ohlc_in_websocket`

- Defined: [apps/market/tests/test_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_stream.py:88)
- Runtime caller: pytest discovers and runs this test function by name.

## `TickerPriceListView.get_queryset`

- Defined: [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:112)
- Runtime caller: DRF generic view lifecycle calls this override while handling the request.
- Class bases: `generics.ListAPIView`

## `TickerIndicatorsView.get`

- Defined: [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:134)
- Runtime caller: DRF dispatch calls this `GET` handler when the matching HTTP method hits the view.
- Class bases: `APIView`

## `TickerQuoteView.get`

- Defined: [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:166)
- Runtime caller: DRF dispatch calls this `GET` handler when the matching HTTP method hits the view.
- Class bases: `APIView`

## `MarketClockView.get`

- Defined: [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:193)
- Runtime caller: DRF dispatch calls this `GET` handler when the matching HTTP method hits the view.
- Class bases: `APIView`

## `Command.handle`

- Defined: [apps/pipeline/management/commands/setup_schedule.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/management/commands/setup_schedule.py:7)
- Runtime caller: Django management command lifecycle calls this method from `manage.py <command>`.

## `run_pipeline`

- Defined: [apps/pipeline/tasks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tasks.py:13)
- Runtime caller: Celery registers this function as a task; workers/beat call it by task name or queue message.

## `test_beat_schedule_defined`

- Defined: [apps/pipeline/tests/test_beat_schedule.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_beat_schedule.py:8)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_beat_schedule_runs_pipeline`

- Defined: [apps/pipeline/tests/test_beat_schedule.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_beat_schedule.py:14)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_beat_schedule_evaluates_accuracy_hourly`

- Defined: [apps/pipeline/tests/test_beat_schedule.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_beat_schedule.py:22)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_beat_schedule_computes_mood_hourly`

- Defined: [apps/pipeline/tests/test_beat_schedule.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_beat_schedule.py:28)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_pipeline_stores_new_posts`

- Defined: [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:24)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_pipeline_stores_stocktwits_posts`

- Defined: [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:59)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_pipeline_deduplicates_posts`

- Defined: [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:100)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_pipeline_continues_when_fetcher_fails`

- Defined: [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:131)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_pipeline_stores_individual_probabilities`

- Defined: [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:154)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_pipeline_uses_batch_scoring`

- Defined: [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:197)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_run_pipeline_skips_when_lock_exists`

- Defined: [apps/pipeline/tests/test_tasks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_tasks.py:19)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_run_pipeline_releases_lock_after_processing`

- Defined: [apps/pipeline/tests/test_tasks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_tasks.py:30)
- Runtime caller: pytest discovers and runs this test function by name.

## `Portfolio.__str__`

- Defined: [apps/portfolio/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/models.py:14)
- Runtime caller: Django/Python calls this for object display in admin, shell, logs, and string conversion.
- Class bases: `models.Model`

## `Position.__str__`

- Defined: [apps/portfolio/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/models.py:27)
- Runtime caller: Django/Python calls this for object display in admin, shell, logs, and string conversion.
- Class bases: `models.Model`

## `Trade.__str__`

- Defined: [apps/portfolio/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/models.py:43)
- Runtime caller: Django/Python calls this for object display in admin, shell, logs, and string conversion.
- Class bases: `models.Model`

## `test_summary_returns_correct_shape`

- Defined: [apps/portfolio/tests/test_summary.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_summary.py:10)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_summary_cash_only_no_positions`

- Defined: [apps/portfolio/tests/test_summary.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_summary.py:19)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_summary_with_position_and_price`

- Defined: [apps/portfolio/tests/test_summary.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_summary.py:29)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_trades_list_empty`

- Defined: [apps/portfolio/tests/test_summary.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_summary.py:44)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_trades_list_returns_trades`

- Defined: [apps/portfolio/tests/test_summary.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_summary.py:51)
- Runtime caller: pytest discovers and runs this test function by name.

## `TestTradingFlow.test_buy_then_sell`

- Defined: [apps/portfolio/tests/test_trading.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_trading.py:41)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestTradingFlow.test_insufficient_funds`

- Defined: [apps/portfolio/tests/test_trading.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_trading.py:55)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestTradingFlow.test_sell_more_than_owned`

- Defined: [apps/portfolio/tests/test_trading.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_trading.py:60)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestTradingFlow.test_buy_limit_below_latest_price_does_not_execute`

- Defined: [apps/portfolio/tests/test_trading.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_trading.py:65)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestTradingFlow.test_buy_limit_at_latest_price_executes`

- Defined: [apps/portfolio/tests/test_trading.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_trading.py:76)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestTradingFlow.test_sell_limit_above_latest_price_does_not_execute`

- Defined: [apps/portfolio/tests/test_trading.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_trading.py:85)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestUserPortfolio.test_get_portfolio_creates_if_missing`

- Defined: [apps/portfolio/tests/test_user_portfolio.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_user_portfolio.py:27)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestUserPortfolio.test_portfolio_isolation`

- Defined: [apps/portfolio/tests/test_user_portfolio.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_user_portfolio.py:32)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestUserPortfolio.test_unauthenticated_rejected`

- Defined: [apps/portfolio/tests/test_user_portfolio.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_user_portfolio.py:40)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `PortfolioView.get`

- Defined: [apps/portfolio/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/views.py:64)
- Runtime caller: DRF dispatch calls this `GET` handler when the matching HTTP method hits the view.
- Class bases: `APIView`

## `BuyView.post`

- Defined: [apps/portfolio/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/views.py:73)
- Runtime caller: DRF dispatch calls this `POST` handler when the matching HTTP method hits the view.
- Class bases: `APIView`

## `SellView.post`

- Defined: [apps/portfolio/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/views.py:148)
- Runtime caller: DRF dispatch calls this `POST` handler when the matching HTTP method hits the view.
- Class bases: `APIView`

## `PortfolioSummaryView.get`

- Defined: [apps/portfolio/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/views.py:227)
- Runtime caller: DRF dispatch calls this `GET` handler when the matching HTTP method hits the view.
- Class bases: `APIView`

## `TradeListView.get_queryset`

- Defined: [apps/portfolio/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/views.py:259)
- Runtime caller: DRF generic view lifecycle calls this override while handling the request.
- Class bases: `generics.ListAPIView`

## `test_bullish_score`

- Defined: [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:21)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_bearish_score`

- Defined: [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:34)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_neutral_score`

- Defined: [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:44)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_text_truncated_at_512_chars`

- Defined: [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:53)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_score_detail_returns_all_three_probabilities`

- Defined: [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:67)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_score_detail_probabilities_sum_to_approximately_one`

- Defined: [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:80)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_score_detail_includes_composite_score_and_label`

- Defined: [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:89)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_score_detail_bearish`

- Defined: [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:100)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_score_detail_neutral`

- Defined: [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:109)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_score_batch_returns_list_of_detail_dicts`

- Defined: [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:137)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_score_batch_calls_pipeline_once_not_per_text`

- Defined: [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:150)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_score_batch_empty_list`

- Defined: [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:160)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_score_backward_compatible_returns_tuple`

- Defined: [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:168)
- Runtime caller: pytest discovers and runs this test function by name.

## `SignalConsumer._user_from_token`

- Defined: [apps/signals/consumers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/consumers.py:14)
- Runtime caller: Django Channels may call this as a group event handler when `type` maps dots to underscores.
- Class bases: `AsyncJsonWebsocketConsumer`

## `SignalConsumer.connect`

- Defined: [apps/signals/consumers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/consumers.py:19)
- Runtime caller: Django Channels calls this WebSocket lifecycle method.
- Class bases: `AsyncJsonWebsocketConsumer`

## `SignalConsumer.disconnect`

- Defined: [apps/signals/consumers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/consumers.py:36)
- Runtime caller: Django Channels calls this WebSocket lifecycle method.
- Class bases: `AsyncJsonWebsocketConsumer`

## `SignalConsumer.signal_new`

- Defined: [apps/signals/consumers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/consumers.py:39)
- Runtime caller: Django Channels may call this as a group event handler when `type` maps dots to underscores.
- Class bases: `AsyncJsonWebsocketConsumer`

## `Command.add_arguments`

- Defined: [apps/signals/management/commands/train_signal_model.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/management/commands/train_signal_model.py:17)
- Runtime caller: Django management command lifecycle calls this method from `manage.py <command>`.

## `Command.handle`

- Defined: [apps/signals/management/commands/train_signal_model.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/management/commands/train_signal_model.py:26)
- Runtime caller: Django management command lifecycle calls this method from `manage.py <command>`.

## `SignalSnapshot.__str__`

- Defined: [apps/signals/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/models.py:37)
- Runtime caller: Django/Python calls this for object display in admin, shell, logs, and string conversion.
- Class bases: `models.Model`

## `AlertFlag.__str__`

- Defined: [apps/signals/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/models.py:64)
- Runtime caller: Django/Python calls this for object display in admin, shell, logs, and string conversion.
- Class bases: `models.Model`

## `SignalAccuracy.__str__`

- Defined: [apps/signals/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/models.py:81)
- Runtime caller: Django/Python calls this for object display in admin, shell, logs, and string conversion.
- Class bases: `models.Model`

## `DecisionLog.__str__`

- Defined: [apps/signals/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/models.py:102)
- Runtime caller: Django/Python calls this for object display in admin, shell, logs, and string conversion.
- Class bases: `models.Model`

## `evaluate_signal_accuracy`

- Defined: [apps/signals/tasks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tasks.py:48)
- Runtime caller: Celery registers this function as a task; workers/beat call it by task name or queue message.

## `TestSignalAccuracy.test_evaluate_correct_buy_signal`

- Defined: [apps/signals/tests/test_accuracy.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_accuracy.py:19)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestSignalAccuracy.test_skips_already_evaluated`

- Defined: [apps/signals/tests/test_accuracy.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_accuracy.py:45)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `test_bullish_ratio_all_positive`

- Defined: [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:17)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_bullish_ratio_all_negative`

- Defined: [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:23)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_bullish_ratio_balanced`

- Defined: [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:29)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_bullish_ratio_empty`

- Defined: [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:34)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_normalized_index_all_positive`

- Defined: [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:41)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_normalized_index_all_negative`

- Defined: [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:46)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_normalized_index_equal_pos_neg`

- Defined: [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:51)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_normalized_index_with_neutral`

- Defined: [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:56)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_normalized_index_zero_total`

- Defined: [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:61)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_time_decay_recent_posts_weighted_more`

- Defined: [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:68)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_time_decay_single_post`

- Defined: [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:79)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_time_decay_empty_posts`

- Defined: [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:86)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_time_decay_custom_half_life`

- Defined: [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:92)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_source_weighted_stocktwits_higher`

- Defined: [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:107)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_source_weighted_custom_weights`

- Defined: [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:117)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_source_weighted_single_source`

- Defined: [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:127)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_source_weighted_empty`

- Defined: [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:136)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_compute_aggregated_returns_all_metrics`

- Defined: [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:143)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_compute_aggregated_empty`

- Defined: [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:166)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_creates_divergence_alert_when_consistency_low`

- Defined: [apps/signals/tests/test_alerts.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_alerts.py:14)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_creates_extreme_sentiment_alert_when_sentiment_very_high`

- Defined: [apps/signals/tests/test_alerts.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_alerts.py:21)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_no_alert_when_consistency_sufficient`

- Defined: [apps/signals/tests/test_alerts.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_alerts.py:29)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_no_alert_when_post_count_below_threshold`

- Defined: [apps/signals/tests/test_alerts.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_alerts.py:36)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_alert_defaults_to_unresolved`

- Defined: [apps/signals/tests/test_alerts.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_alerts.py:43)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_alert_endpoint_can_return_resolved_and_active`

- Defined: [apps/signals/tests/test_alerts.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_alerts.py:51)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_hype_fade_alert_when_dampener_fires`

- Defined: [apps/signals/tests/test_alerts.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_alerts.py:72)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_no_hype_fade_alert_when_post_count_below_threshold`

- Defined: [apps/signals/tests/test_alerts.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_alerts.py:88)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_alert_cooldown_suppresses_repeated_alerts`

- Defined: [apps/signals/tests/test_alerts.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_alerts.py:102)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_no_hype_fade_alert_when_dampener_inactive`

- Defined: [apps/signals/tests/test_alerts.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_alerts.py:112)
- Runtime caller: pytest discovers and runs this test function by name.

## `TestDecisionAudit.test_admin_can_list_decisions`

- Defined: [apps/signals/tests/test_audit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_audit.py:42)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestDecisionAudit.test_regular_user_denied`

- Defined: [apps/signals/tests/test_audit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_audit.py:46)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestDecisionAudit.test_unauthenticated_denied`

- Defined: [apps/signals/tests/test_audit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_audit.py:50)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestDecisionAudit.test_list_is_paginated_and_filterable`

- Defined: [apps/signals/tests/test_audit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_audit.py:55)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `test_signals_ws_rejects_anonymous`

- Defined: [apps/signals/tests/test_consumer_auth.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_consumer_auth.py:17)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_signals_ws_accepts_valid_jwt`

- Defined: [apps/signals/tests/test_consumer_auth.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_consumer_auth.py:25)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_signals_ws_rejects_invalid_jwt`

- Defined: [apps/signals/tests/test_consumer_auth.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_consumer_auth.py:36)
- Runtime caller: pytest discovers and runs this test function by name.

## `TestDecisionLogListPerms.test_anon_401`

- Defined: [apps/signals/tests/test_decision_log_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_decision_log_permissions.py:20)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestDecisionLogListPerms.test_user_403`

- Defined: [apps/signals/tests/test_decision_log_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_decision_log_permissions.py:24)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestDecisionLogListPerms.test_analyst_200`

- Defined: [apps/signals/tests/test_decision_log_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_decision_log_permissions.py:27)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestDecisionLogListPerms.test_admin_200`

- Defined: [apps/signals/tests/test_decision_log_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_decision_log_permissions.py:31)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestDecisionLogDetailPerms.test_analyst_200`

- Defined: [apps/signals/tests/test_decision_log_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_decision_log_permissions.py:38)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `test_buy_signal_when_sentiment_high_and_consistent`

- Defined: [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:54)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_sell_signal_when_sentiment_low_and_consistent`

- Defined: [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:65)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_hold_signal_when_inconsistent`

- Defined: [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:74)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_compute_signal_uses_seed_prices_when_live_prices_missing`

- Defined: [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:83)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_compute_signal_prefers_live_prices_over_seed_prices`

- Defined: [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:101)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_returns_none_when_no_posts`

- Defined: [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:125)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_returns_none_for_unknown_ticker`

- Defined: [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:132)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_post_count_in_result`

- Defined: [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:138)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_compute_signal_returns_aggregation_metrics`

- Defined: [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:149)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_compute_signal_uses_time_decay_for_sentiment`

- Defined: [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:163)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_compute_signal_counts_labels`

- Defined: [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:174)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_hype_spike_dampens_buy_to_hold`

- Defined: [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:210)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_no_hype_dampening_when_volume_normal`

- Defined: [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:223)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_decision_log_records_hype_fields`

- Defined: [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:235)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_explain_prediction_returns_shap_values`

- Defined: [apps/signals/tests/test_explainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_explainer.py:22)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_explain_prediction_feature_names_match`

- Defined: [apps/signals/tests/test_explainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_explainer.py:30)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_explain_returns_top_features_sorted`

- Defined: [apps/signals/tests/test_explainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_explainer.py:38)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_global_feature_importance`

- Defined: [apps/signals/tests/test_explainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_explainer.py:49)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_build_feature_vector_returns_dict`

- Defined: [apps/signals/tests/test_features.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_features.py:53)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_build_feature_vector_includes_technical_features`

- Defined: [apps/signals/tests/test_features.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_features.py:62)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_build_feature_vector_includes_sentiment_features`

- Defined: [apps/signals/tests/test_features.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_features.py:73)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_build_feature_vector_handles_no_prices`

- Defined: [apps/signals/tests/test_features.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_features.py:83)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_build_feature_vector_handles_no_posts`

- Defined: [apps/signals/tests/test_features.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_features.py:92)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_build_feature_vector_unknown_ticker`

- Defined: [apps/signals/tests/test_features.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_features.py:100)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_apply_hype_dampener_below_threshold_returns_original`

- Defined: [apps/signals/tests/test_hype.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_hype.py:6)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_compute_mention_rate_z_empty_baseline_returns_zero`

- Defined: [apps/signals/tests/test_hype.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_hype.py:15)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_compute_mention_rate_z_zero_std_returns_zero`

- Defined: [apps/signals/tests/test_hype.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_hype.py:20)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_compute_mention_rate_z_spike_returns_positive_z`

- Defined: [apps/signals/tests/test_hype.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_hype.py:25)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_compute_mention_rate_z_normal_level_returns_low_z`

- Defined: [apps/signals/tests/test_hype.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_hype.py:34)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_apply_hype_dampener_above_threshold_dampens_by_lambda`

- Defined: [apps/signals/tests/test_hype.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_hype.py:40)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_apply_hype_dampener_default_params_hype_case`

- Defined: [apps/signals/tests/test_hype.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_hype.py:49)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_apply_hype_dampener_exactly_at_threshold_does_not_fire`

- Defined: [apps/signals/tests/test_hype.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_hype.py:56)
- Runtime caller: pytest discovers and runs this test function by name.

## `TestSignalPipelineIntegration.test_compute_signal_produces_result`

- Defined: [apps/signals/tests/test_integration.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_integration.py:56)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestSignalPipelineIntegration.test_signal_to_snapshot_to_decision_log`

- Defined: [apps/signals/tests/test_integration.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_integration.py:64)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestSignalPipelineIntegration.test_alert_creation`

- Defined: [apps/signals/tests/test_integration.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_integration.py:81)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `test_predict_returns_signal_and_confidence`

- Defined: [apps/signals/tests/test_ml_predictor.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_predictor.py:27)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_predict_falls_back_when_no_model`

- Defined: [apps/signals/tests/test_ml_predictor.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_predictor.py:37)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_predict_falls_back_when_features_none`

- Defined: [apps/signals/tests/test_ml_predictor.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_predictor.py:48)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_predict_returns_correct_label_mapping`

- Defined: [apps/signals/tests/test_ml_predictor.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_predictor.py:55)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_train_xgboost_returns_fitted_model`

- Defined: [apps/signals/tests/test_ml_trainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_trainer.py:20)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_train_xgboost_handles_imbalanced_data`

- Defined: [apps/signals/tests/test_ml_trainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_trainer.py:31)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_evaluate_model_returns_metrics`

- Defined: [apps/signals/tests/test_ml_trainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_trainer.py:42)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_save_and_load_model_round_trips`

- Defined: [apps/signals/tests/test_ml_trainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_trainer.py:53)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_train_with_insufficient_data`

- Defined: [apps/signals/tests/test_ml_trainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_trainer.py:69)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_predict_proba_returns_confidence`

- Defined: [apps/signals/tests/test_ml_trainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_trainer.py:77)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_price_snapshot_created`

- Defined: [apps/signals/tests/test_models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_models.py:10)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_signal_snapshot_created`

- Defined: [apps/signals/tests/test_models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_models.py:20)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_alert_flag_defaults_unresolved`

- Defined: [apps/signals/tests/test_models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_models.py:34)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_recent_signals_empty_watchlist`

- Defined: [apps/signals/tests/test_recent_accuracy.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_recent_accuracy.py:9)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_recent_signals_from_watchlist`

- Defined: [apps/signals/tests/test_recent_accuracy.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_recent_accuracy.py:17)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_recent_signals_limit`

- Defined: [apps/signals/tests/test_recent_accuracy.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_recent_accuracy.py:43)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_recent_signals_paginated_mode`

- Defined: [apps/signals/tests/test_recent_accuracy.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_recent_accuracy.py:60)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_recent_signals_admin_all_returns_platform_signals`

- Defined: [apps/signals/tests/test_recent_accuracy.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_recent_accuracy.py:78)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_global_accuracy_no_data`

- Defined: [apps/signals/tests/test_recent_accuracy.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_recent_accuracy.py:95)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_global_accuracy_with_data`

- Defined: [apps/signals/tests/test_recent_accuracy.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_recent_accuracy.py:105)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_train_signal_model_uses_actual_market_direction`

- Defined: [apps/signals/tests/test_train_signal_model_command.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_train_signal_model_command.py:12)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_signal_endpoint_includes_aggregation_fields`

- Defined: [apps/signals/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_views.py:54)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_signal_history_endpoint`

- Defined: [apps/signals/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_views.py:68)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_signal_history_endpoint_paginated_mode`

- Defined: [apps/signals/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_views.py:85)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_signal_accuracy_endpoint_paginated_mode`

- Defined: [apps/signals/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_views.py:103)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_signal_explain_endpoint`

- Defined: [apps/signals/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_views.py:122)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_signal_explain_404_when_no_signal`

- Defined: [apps/signals/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_views.py:135)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_indicators_endpoint`

- Defined: [apps/signals/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_views.py:141)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_push_signal_update_sends_to_global_group`

- Defined: [apps/signals/tests/test_ws_push.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ws_push.py:10)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_push_signal_update_swallows_errors`

- Defined: [apps/signals/tests/test_ws_push.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ws_push.py:28)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_pipeline_calls_push_signal_update_after_compute`

- Defined: [apps/signals/tests/test_ws_push.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ws_push.py:35)
- Runtime caller: pytest discovers and runs this test function by name.

## `OptionalPaginationListAPIView.list`

- Defined: [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:46)
- Runtime caller: DRF generic view lifecycle calls this override while handling the request.
- Class bases: `generics.ListAPIView`

## `TickerSignalView.get`

- Defined: [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:61)
- Runtime caller: DRF dispatch calls this `GET` handler when the matching HTTP method hits the view.
- Class bases: `APIView`

## `TickerSignalHistoryView.get_queryset`

- Defined: [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:73)
- Runtime caller: DRF generic view lifecycle calls this override while handling the request.
- Class bases: `OptionalPaginationListAPIView`

## `TickerSignalExplainView.get`

- Defined: [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:83)
- Runtime caller: DRF dispatch calls this `GET` handler when the matching HTTP method hits the view.
- Class bases: `APIView`

## `TickerSignalAccuracyView.get_queryset`

- Defined: [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:112)
- Runtime caller: DRF generic view lifecycle calls this override while handling the request.
- Class bases: `OptionalPaginationListAPIView`

## `AlertListView.get_queryset`

- Defined: [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:128)
- Runtime caller: DRF generic view lifecycle calls this override while handling the request.
- Class bases: `generics.ListAPIView`

## `AlertResolveView.patch`

- Defined: [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:152)
- Runtime caller: DRF dispatch calls this `PATCH` handler when the matching HTTP method hits the view.
- Class bases: `APIView`

## `DecisionLogListView.get_queryset`

- Defined: [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:167)
- Runtime caller: DRF generic view lifecycle calls this override while handling the request.
- Class bases: `generics.ListAPIView`

## `RecentSignalsView.get_queryset`

- Defined: [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:198)
- Runtime caller: DRF generic view lifecycle calls this override while handling the request.
- Class bases: `OptionalPaginationListAPIView`

## `GlobalAccuracyView.get`

- Defined: [apps/signals/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/views.py:224)
- Runtime caller: DRF dispatch calls this `GET` handler when the matching HTTP method hits the view.
- Class bases: `APIView`

## `Command.handle`

- Defined: [apps/social/management/commands/run_news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/management/commands/run_news_stream.py:7)
- Runtime caller: Django management command lifecycle calls this method from `manage.py <command>`.
- Class bases: `BaseCommand`

## `SocialPost.__str__`

- Defined: [apps/social/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/models.py:46)
- Runtime caller: Django/Python calls this for object display in admin, shell, logs, and string conversion.
- Class bases: `models.Model`

## `SocialPostSerializer.get_content`

- Defined: [apps/social/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/serializers.py:11)
- Runtime caller: DRF serializer lifecycle calls this during validation, save, or representation.
- Class bases: `serializers.ModelSerializer`

## `SocialPostSerializer.get_display_content`

- Defined: [apps/social/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/serializers.py:14)
- Runtime caller: DRF serializer lifecycle calls this during validation, save, or representation.
- Class bases: `serializers.ModelSerializer`

## `test_removes_urls`

- Defined: [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:4)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_removes_mentions`

- Defined: [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:10)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_collapses_whitespace`

- Defined: [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:17)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_strips_leading_trailing`

- Defined: [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:23)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_quality_post_long_enough`

- Defined: [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:28)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_quality_post_too_short`

- Defined: [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:32)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_quality_post_empty`

- Defined: [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:36)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_quality_post_only_whitespace`

- Defined: [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:40)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_cashtag_preserved_as_ticker`

- Defined: [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:47)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_cashtag_multiple_preserved`

- Defined: [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:53)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_html_entities_decoded`

- Defined: [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:59)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_rocket_emoji_maps_to_bullish`

- Defined: [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:66)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_bear_emoji_maps_to_bearish`

- Defined: [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:71)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_chart_up_emoji_maps_to_bullish`

- Defined: [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:76)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_chart_down_emoji_maps_to_bearish`

- Defined: [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:81)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_reduces_repeated_chars`

- Defined: [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:86)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_reduces_repeated_punctuation`

- Defined: [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:92)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_expands_financial_abbreviations`

- Defined: [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:97)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_quality_post_rejects_low_alpha_ratio`

- Defined: [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:103)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_quality_post_accepts_good_alpha_ratio`

- Defined: [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:107)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_quality_post_rejects_pure_link_post`

- Defined: [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:111)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_removes_urls_preserves_cashtags`

- Defined: [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:115)
- Runtime caller: pytest discovers and runs this test function by name.

## `TestFetcherMocks.test_reddit_fetcher`

- Defined: [apps/social/tests/test_fetcher_mocks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_fetcher_mocks.py:10)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestFetcherMocks.test_stocktwits_fetcher`

- Defined: [apps/social/tests/test_fetcher_mocks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_fetcher_mocks.py:44)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestFetcherMocks.test_stocktwits_error_handling`

- Defined: [apps/social/tests/test_fetcher_mocks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_fetcher_mocks.py:68)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `test_reddit_fetcher_returns_posts`

- Defined: [apps/social/tests/test_fetchers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_fetchers.py:41)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_reddit_fetcher_skips_on_oauth_error`

- Defined: [apps/social/tests/test_fetchers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_fetchers.py:62)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_reddit_fetcher_skips_without_credentials`

- Defined: [apps/social/tests/test_fetchers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_fetchers.py:73)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_reddit_fetcher_public_json_fallback_without_oauth`

- Defined: [apps/social/tests/test_fetchers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_fetchers.py:81)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_reddit_fetcher_public_json_fallback_stops_cleanly_on_429`

- Defined: [apps/social/tests/test_fetchers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_fetchers.py:98)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_reddit_fetcher_follows_listing_pagination`

- Defined: [apps/social/tests/test_fetchers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_fetchers.py:111)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_stocktwits_fetcher_returns_posts`

- Defined: [apps/social/tests/test_fetchers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_fetchers.py:174)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_stocktwits_fetcher_skips_on_error`

- Defined: [apps/social/tests/test_fetchers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_fetchers.py:188)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_stocktwits_fetcher_skips_on_429`

- Defined: [apps/social/tests/test_fetchers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_fetchers.py:196)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_stocktwits_fetcher_skips_malformed_json`

- Defined: [apps/social/tests/test_fetchers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_fetchers.py:206)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_google_relevance_rejects_ambiguous_symbol_without_company_match`

- Defined: [apps/social/tests/test_fetchers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_fetchers.py:216)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_google_fetcher_uses_company_query_and_filters_irrelevant_results`

- Defined: [apps/social/tests/test_fetchers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_fetchers.py:232)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_social_post_has_positive_prob_field`

- Defined: [apps/social/tests/test_models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_models.py:14)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_social_post_has_negative_prob_field`

- Defined: [apps/social/tests/test_models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_models.py:28)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_social_post_has_neutral_prob_field`

- Defined: [apps/social/tests/test_models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_models.py:42)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_social_post_prob_fields_default_null`

- Defined: [apps/social/tests/test_models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_models.py:56)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_social_post_backward_compatible_sentiment_score`

- Defined: [apps/social/tests/test_models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_models.py:71)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_handle_news_creates_post_and_triggers_pipeline`

- Defined: [apps/social/tests/test_news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_news_stream.py:15)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_handle_news_skips_duplicate_external_id`

- Defined: [apps/social/tests/test_news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_news_stream.py:36)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_handle_news_allows_same_external_id_for_different_tickers`

- Defined: [apps/social/tests/test_news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_news_stream.py:68)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_social_feed_returns_posts`

- Defined: [apps/social/tests/test_social_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_social_api.py:23)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_social_feed_orders_by_posted_at_desc_then_fetched_at`

- Defined: [apps/social/tests/test_social_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_social_api.py:31)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_social_feed_mixed_tickers_uses_posted_at_over_latest_batch_fetch`

- Defined: [apps/social/tests/test_social_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_social_api.py:63)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_social_feed_includes_display_content_from_cleaned_text`

- Defined: [apps/social/tests/test_social_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_social_api.py:97)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_social_feed_symbol_filter`

- Defined: [apps/social/tests/test_social_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_social_api.py:117)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_social_feed_source_filter_applies_before_limit`

- Defined: [apps/social/tests/test_social_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_social_api.py:130)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_social_feed_filters_irrelevant_ambiguous_google_news`

- Defined: [apps/social/tests/test_social_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_social_api.py:162)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_global_social_feed_diversifies_unfiltered_first_page`

- Defined: [apps/social/tests/test_social_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_social_api.py:193)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_trending_returns_list`

- Defined: [apps/social/tests/test_social_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_social_api.py:229)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_ticker_sentiment_no_data`

- Defined: [apps/social/tests/test_social_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_social_api.py:241)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_ticker_sentiment_with_data`

- Defined: [apps/social/tests/test_social_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_social_api.py:247)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_list_posts_for_ticker`

- Defined: [apps/social/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_views.py:33)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_list_posts_for_ticker_orders_by_fetched_at`

- Defined: [apps/social/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_views.py:50)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_posts_deduplicated_within_same_ticker_source_external_id`

- Defined: [apps/social/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_views.py:77)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_posts_allow_same_source_external_id_across_different_tickers`

- Defined: [apps/social/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_views.py:98)
- Runtime caller: pytest discovers and runs this test function by name.

## `TickerPostListView.get_queryset`

- Defined: [apps/social/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/views.py:22)
- Runtime caller: DRF generic view lifecycle calls this override while handling the request.
- Class bases: `generics.ListAPIView`

## `SocialFeedView.get_queryset`

- Defined: [apps/social/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/views.py:31)
- Runtime caller: DRF generic view lifecycle calls this override while handling the request.
- Class bases: `generics.ListAPIView`

## `TrendingView.get`

- Defined: [apps/social/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/views.py:89)
- Runtime caller: DRF dispatch calls this `GET` handler when the matching HTTP method hits the view.
- Class bases: `APIView`

## `TickerSentimentView.get`

- Defined: [apps/social/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/views.py:105)
- Runtime caller: DRF dispatch calls this `GET` handler when the matching HTTP method hits the view.
- Class bases: `APIView`

## `StrategyRule.__str__`

- Defined: [apps/strategies/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/models.py:16)
- Runtime caller: Django/Python calls this for object display in admin, shell, logs, and string conversion.
- Class bases: `models.Model`

## `RuleCondition.__str__`

- Defined: [apps/strategies/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/models.py:53)
- Runtime caller: Django/Python calls this for object display in admin, shell, logs, and string conversion.
- Class bases: `models.Model`

## `RuleAction.__str__`

- Defined: [apps/strategies/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/models.py:74)
- Runtime caller: Django/Python calls this for object display in admin, shell, logs, and string conversion.
- Class bases: `models.Model`

## `StrategyExecution.__str__`

- Defined: [apps/strategies/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/models.py:90)
- Runtime caller: Django/Python calls this for object display in admin, shell, logs, and string conversion.
- Class bases: `models.Model`

## `RuleConditionSerializer.validate`

- Defined: [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:22)
- Runtime caller: DRF serializer lifecycle calls this during validation, save, or representation.
- Class bases: `serializers.ModelSerializer`

## `RuleActionSerializer.validate_action_type`

- Defined: [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:55)
- Runtime caller: DRF serializer lifecycle calls this during validation, save, or representation.
- Class bases: `serializers.ModelSerializer`

## `StrategyRuleSerializer.get_execution_count`

- Defined: [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:91)
- Runtime caller: DRF serializer lifecycle calls this during validation, save, or representation.
- Class bases: `serializers.ModelSerializer`

## `StrategyRuleSerializer.get_last_execution_at`

- Defined: [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:94)
- Runtime caller: DRF serializer lifecycle calls this during validation, save, or representation.
- Class bases: `serializers.ModelSerializer`

## `StrategyRuleSerializer.get_last_success_at`

- Defined: [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:98)
- Runtime caller: DRF serializer lifecycle calls this during validation, save, or representation.
- Class bases: `serializers.ModelSerializer`

## `StrategyRuleSerializer.get_last_failed_at`

- Defined: [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:102)
- Runtime caller: DRF serializer lifecycle calls this during validation, save, or representation.
- Class bases: `serializers.ModelSerializer`

## `StrategyRuleSerializer.get_last_triggered_at`

- Defined: [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:106)
- Runtime caller: DRF serializer lifecycle calls this during validation, save, or representation.
- Class bases: `serializers.ModelSerializer`

## `StrategyRuleSerializer.get_last_execution_success`

- Defined: [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:115)
- Runtime caller: DRF serializer lifecycle calls this during validation, save, or representation.
- Class bases: `serializers.ModelSerializer`

## `StrategyRuleSerializer.get_last_event_type`

- Defined: [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:119)
- Runtime caller: DRF serializer lifecycle calls this during validation, save, or representation.
- Class bases: `serializers.ModelSerializer`

## `StrategyRuleSerializer.get_health`

- Defined: [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:123)
- Runtime caller: DRF serializer lifecycle calls this during validation, save, or representation.
- Class bases: `serializers.ModelSerializer`

## `StrategyRuleSerializer.validate`

- Defined: [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:126)
- Runtime caller: DRF serializer lifecycle calls this during validation, save, or representation.
- Class bases: `serializers.ModelSerializer`

## `StrategyRuleSerializer.create`

- Defined: [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:136)
- Runtime caller: DRF serializer lifecycle calls this during validation, save, or representation.
- Class bases: `serializers.ModelSerializer`

## `StrategyRuleSerializer.update`

- Defined: [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:149)
- Runtime caller: DRF serializer lifecycle calls this during validation, save, or representation.
- Class bases: `serializers.ModelSerializer`

## `TestStrategyCRUD.test_create_rule`

- Defined: [apps/strategies/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/tests/test_views.py:40)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestStrategyCRUD.test_list_rules`

- Defined: [apps/strategies/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/tests/test_views.py:56)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestStrategyCRUD.test_user_isolation`

- Defined: [apps/strategies/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/tests/test_views.py:62)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestStrategyCRUD.test_toggle_rule`

- Defined: [apps/strategies/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/tests/test_views.py:67)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestStrategyCRUD.test_toggle_rule_honors_explicit_state`

- Defined: [apps/strategies/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/tests/test_views.py:76)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestStrategyCRUD.test_delete_rule`

- Defined: [apps/strategies/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/tests/test_views.py:85)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestStrategyCRUD.test_unauthenticated_rejected`

- Defined: [apps/strategies/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/tests/test_views.py:91)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestStrategyCRUD.test_create_rule_with_ticker`

- Defined: [apps/strategies/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/tests/test_views.py:96)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestStrategyCRUD.test_patch_rule_updates_tickers`

- Defined: [apps/strategies/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/tests/test_views.py:106)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestStrategyCRUD.test_patch_conditions_and_actions_preserves_order`

- Defined: [apps/strategies/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/tests/test_views.py:124)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestStrategyCRUD.test_patch_name_preserves_conditions`

- Defined: [apps/strategies/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/tests/test_views.py:150)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestStrategyCRUD.test_list_includes_execution_summary`

- Defined: [apps/strategies/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/tests/test_views.py:165)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestStrategyCRUD.test_rejects_invalid_condition_operator`

- Defined: [apps/strategies/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/tests/test_views.py:184)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestStrategyCRUD.test_rejects_auto_trade_action`

- Defined: [apps/strategies/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/tests/test_views.py:195)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestStrategyCRUD.test_engine_logs_triggered_and_non_triggered_evaluations`

- Defined: [apps/strategies/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/tests/test_views.py:206)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `StrategyListCreateView.get_queryset`

- Defined: [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:13)
- Runtime caller: DRF generic view lifecycle calls this override while handling the request.
- Class bases: `generics.ListCreateAPIView`

## `StrategyListCreateView.perform_create`

- Defined: [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:20)
- Runtime caller: DRF generic view lifecycle calls this override while handling the request.
- Class bases: `generics.ListCreateAPIView`

## `StrategyDetailView.get_queryset`

- Defined: [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:27)
- Runtime caller: DRF generic view lifecycle calls this override while handling the request.
- Class bases: `generics.RetrieveUpdateDestroyAPIView`

## `StrategyToggleView.post`

- Defined: [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:36)
- Runtime caller: DRF dispatch calls this `POST` handler when the matching HTTP method hits the view.
- Class bases: `APIView`

## `StrategyExecutionListView.get_queryset`

- Defined: [apps/strategies/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/views.py:56)
- Runtime caller: DRF generic view lifecycle calls this override while handling the request.
- Class bases: `generics.ListAPIView`

## `Ticker.__str__`

- Defined: [apps/tickers/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/models.py:11)
- Runtime caller: Django/Python calls this for object display in admin, shell, logs, and string conversion.
- Class bases: `models.Model`

## `Watchlist.__str__`

- Defined: [apps/tickers/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/models.py:25)
- Runtime caller: Django/Python calls this for object display in admin, shell, logs, and string conversion.
- Class bases: `models.Model`

## `test_ticker_has_sector_field`

- Defined: [apps/tickers/tests/test_models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/tests/test_models.py:7)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_ticker_sector_defaults_blank`

- Defined: [apps/tickers/tests/test_models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/tests/test_models.py:13)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_list_tickers_empty`

- Defined: [apps/tickers/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/tests/test_views.py:25)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_create_ticker`

- Defined: [apps/tickers/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/tests/test_views.py:32)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_create_ticker_duplicate_returns_400`

- Defined: [apps/tickers/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/tests/test_views.py:39)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_get_ticker`

- Defined: [apps/tickers/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/tests/test_views.py:46)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_delete_ticker`

- Defined: [apps/tickers/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/tests/test_views.py:54)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_get_nonexistent_ticker_returns_404`

- Defined: [apps/tickers/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/tests/test_views.py:62)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_search_tickers_by_symbol`

- Defined: [apps/tickers/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/tests/test_views.py:68)
- Runtime caller: pytest discovers and runs this test function by name.

## `test_search_tickers_by_name`

- Defined: [apps/tickers/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/tests/test_views.py:78)
- Runtime caller: pytest discovers and runs this test function by name.

## `TestWatchlist.test_add_ticker_to_watchlist`

- Defined: [apps/tickers/tests/test_watchlist.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/tests/test_watchlist.py:31)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestWatchlist.test_list_watchlist`

- Defined: [apps/tickers/tests/test_watchlist.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/tests/test_watchlist.py:36)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestWatchlist.test_remove_from_watchlist`

- Defined: [apps/tickers/tests/test_watchlist.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/tests/test_watchlist.py:42)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestWatchlist.test_watchlist_isolation`

- Defined: [apps/tickers/tests/test_watchlist.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/tests/test_watchlist.py:47)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `TestWatchlist.test_unauthenticated_rejected`

- Defined: [apps/tickers/tests/test_watchlist.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/tests/test_watchlist.py:55)
- Runtime caller: pytest discovers and runs this test method/function by name.

## `WatchlistListCreateView.get`

- Defined: [apps/tickers/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/views.py:25)
- Runtime caller: DRF dispatch calls this `GET` handler when the matching HTTP method hits the view.
- Class bases: `APIView`

## `WatchlistListCreateView.post`

- Defined: [apps/tickers/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/views.py:29)
- Runtime caller: DRF dispatch calls this `POST` handler when the matching HTTP method hits the view.
- Class bases: `APIView`

## `TickerMoodView.get`

- Defined: [apps/tickers/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/views.py:42)
- Runtime caller: DRF dispatch calls this `GET` handler when the matching HTTP method hits the view.
- Class bases: `APIView`

## `WatchlistDeleteView.delete`

- Defined: [apps/tickers/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/views.py:62)
- Runtime caller: DRF dispatch calls this `DELETE` handler when the matching HTTP method hits the view.
- Class bases: `APIView`
