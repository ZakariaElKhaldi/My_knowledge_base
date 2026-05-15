# Top-Level Functions

Total: 468

## `frontend_password_reset_url`

- Kind: `function`
- Defined: [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:10)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `request, user, token`

### Static Usages

- [apps/accounts/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/serializers.py:18): `return {"url_generator": frontend_password_reset_url}`

## `test_register_creates_user`

- Kind: `function`
- Defined: [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:8)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `db`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_register_password_mismatch_returns_400`

- Kind: `function`
- Defined: [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:20)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `db`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_admin_stats_requires_admin`

- Kind: `function`
- Defined: [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:31)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `auth_client`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_admin_stats_returns_counts`

- Kind: `function`
- Defined: [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:37)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `admin_client, user, ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_admin_user_list`

- Kind: `function`
- Defined: [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:48)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `admin_client, user`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_admin_user_update_role`

- Kind: `function`
- Defined: [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:56)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `admin_client, user`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_admin_user_delete`

- Kind: `function`
- Defined: [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:64)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `admin_client, user`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_create_api_key_returns_raw_key_once`

- Kind: `function`
- Defined: [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:7)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `auth_client`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_list_and_revoke_api_key`

- Kind: `function`
- Defined: [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:22)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `auth_client`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_api_key_auth_with_scope_can_access_scoped_read_endpoint`

- Kind: `function`
- Defined: [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:40)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `user, ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_api_key_without_scope_gets_403`

- Kind: `function`
- Defined: [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:58)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `user`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_api_key_cannot_manage_other_api_keys`

- Kind: `function`
- Defined: [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:75)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `user`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `_social_providers`

- Kind: `function`
- Defined: [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:7)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `google_client_id, google_client_secret`

### Static Usages

- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:28): `SOCIALACCOUNT_PROVIDERS=_social_providers("google-client-id", "google-client-secret"),`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:47): `SOCIALACCOUNT_PROVIDERS=_social_providers("", ""),`

## `test_google_redirect_uses_frontend_callback_uri`

- Kind: `function`
- Defined: [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:30)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``
- Decorators: `override_settings(FRONTEND_URL='http://localhost:5174', SOCIALACCOUNT_PROVIDERS=_social_providers('google-client-id', 'google-client-secret'))`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_google_redirect_reports_missing_oauth_config`

- Kind: `function`
- Defined: [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:49)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``
- Decorators: `override_settings(FRONTEND_URL='http://localhost:5174', SOCIALACCOUNT_PROVIDERS=_social_providers('', ''))`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `_auth_client_for`

- Kind: `function`
- Defined: [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:11)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `user`

### Static Usages

- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:34): `client = _auth_client_for(user)`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:49): `client = _auth_client_for(user)`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:75): `client = _auth_client_for(user)`

## `test_user_scope_flag_off_keeps_legacy_behavior`

- Kind: `function`
- Defined: [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:19)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_user_scope_flag_on_blocks_missing_scope`

- Kind: `function`
- Defined: [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:41)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``
- Decorators: `pytest.mark.django_db, override_settings(ENFORCE_USER_SCOPE_PERMISSIONS=True)`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_user_scope_flag_on_allows_matching_scope`

- Kind: `function`
- Defined: [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:56)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``
- Decorators: `pytest.mark.django_db, override_settings(ENFORCE_USER_SCOPE_PERMISSIONS=True)`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `_get_user_from_token`

- Kind: `function`
- Defined: [apps/accounts/ws_auth.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/ws_auth.py:12)
- Use case: Getter/helper function used to fetch or derive data.
- Signature args: `token`
- Decorators: `database_sync_to_async`

### Static Usages

- [apps/accounts/ws_auth.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/ws_auth.py:32): `scope["user"] = await _get_user_from_token(token)`

## `JWTAuthMiddlewareStack`

- Kind: `function`
- Defined: [apps/accounts/ws_auth.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/ws_auth.py:41)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `inner`

### Static Usages

- [config/asgi.py](/home/super_user_zakaria/Dev/pfa/backend/config/asgi.py:12): `from apps.accounts.ws_auth import JWTAuthMiddlewareStack  # noqa: E402`
- [config/asgi.py](/home/super_user_zakaria/Dev/pfa/backend/config/asgi.py:16): `websocket_application = JWTAuthMiddlewareStack(`

## `parse_window`

- Kind: `function`
- Defined: [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:24)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `raw`

### Static Usages

- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:47): `window = services.parse_window(request.query_params.get("window", "24h"))`
- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:65): `window = services.parse_window(request.query_params.get("window", "24h"))`
- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:82): `window = services.parse_window(request.query_params.get("window", "30d"))`
- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:97): `window = services.parse_window(request.query_params.get("window", "24h"))`
- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:112): `window = services.parse_window(request.query_params.get("window", "7d"))`

## `compute_top_movers`

- Kind: `function`
- Defined: [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:30)
- Use case: Computation helper for derived metrics or analytics.
- Signature args: `window, limit, direction`
- Docstring: Largest changes in `normalized_index` per ticker over the window.

### Static Usages

- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:57): `return Response(services.compute_top_movers(window, limit, direction))`

## `compute_sentiment_leaderboard`

- Kind: `function`
- Defined: [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:69)
- Use case: Computation helper for derived metrics or analytics.
- Signature args: `window, limit`
- Docstring: Tickers ranked by latest bullish_ratio inside window.

### Static Usages

- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:72): `return Response(services.compute_sentiment_leaderboard(window, limit))`

## `_pearson`

- Kind: `function`
- Defined: [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:97)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `x, y`

### Static Usages

- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:154): `row.append(_pearson(aligned[a], aligned[b]))`

## `compute_correlation_matrix`

- Kind: `function`
- Defined: [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:112)
- Use case: Computation helper for derived metrics or analytics.
- Signature args: `symbols, window, metric`

### Static Usages

- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:87): `return Response(services.compute_correlation_matrix(symbols, window, metric))`

## `compute_sector_rollup`

- Kind: `function`
- Defined: [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:159)
- Use case: Computation helper for derived metrics or analytics.
- Signature args: `window`
- Docstring: Aggregate latest snapshot per ticker grouped by sector.

### Static Usages

- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:100): `return Response(services.compute_sector_rollup(window))`

## `_day_bucket`

- Kind: `function`
- Defined: [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:191)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `dt`

### Static Usages

- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:227): `key = _day_bucket(snap.created_at)`

## `compute_signal_heatmap`

- Kind: `function`
- Defined: [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:195)
- Use case: Computation helper for derived metrics or analytics.
- Signature args: `symbols, window`
- Docstring: For each ticker, list daily average signal and cumulative price change.

### Static Usages

- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:116): `return Response(services.compute_signal_heatmap(symbols, window))`

## `run_backtest`

- Kind: `function`
- Defined: [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:253)
- Use case: Orchestration/runner function.
- Signature args: `user, symbol, start, end, strategy, params`
- Docstring: Walk-forward backtest with `strategy='signal'` only (MVP).

### Static Usages

- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:11): `from apps.analytics.services import run_backtest`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:43): `run = run_backtest(`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:62): `run_backtest(`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:71): `run_backtest(`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:79): `run = run_backtest(`
- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:138): `run = services.run_backtest(`
- [scripts/adhoc/scratch_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/scripts/adhoc/scratch_backtest.py:9): `from apps.analytics.services import run_backtest`
- [scripts/adhoc/scratch_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/scripts/adhoc/scratch_backtest.py:16): `run = run_backtest(`

## `deterministic_setup`

- Kind: `function`
- Defined: [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:16)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `db`
- Decorators: `pytest.fixture`

### Static Usages

- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:41): `def test_signal_strategy_produces_metrics(self, deterministic_setup):`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:42): `user, ticker, base = deterministic_setup`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:59): `def test_unknown_symbol_raises(self, deterministic_setup):`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:60): `user, _, base = deterministic_setup`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:68): `def test_window_too_long_raises(self, deterministic_setup):`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:69): `user, _, base = deterministic_setup`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:77): `def test_sentiment_threshold_strategy_supported(self, deterministic_setup):`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:78): `user, _, base = deterministic_setup`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:95): `def test_user_403(self, auth_client, deterministic_setup):`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:96): `_, _, base = deterministic_setup`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:104): `def test_analyst_post_creates_run(self, analyst_client, deterministic_setup):`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:105): `_, _, base = deterministic_setup`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:117): `def test_get_list_only_own_runs(self, analyst_client, analyst_user, deterministic_setup):`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:118): `_, ticker, base = deterministic_setup`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:137): `def test_get_detail_other_user_404(self, analyst_client, deterministic_setup):`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:138): `_, ticker, base = deterministic_setup`

## `_seed_prices`

- Kind: `function`
- Defined: [apps/analytics/tests/test_correlation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_correlation.py:10)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker, prices`
- Docstring: `prices` = list of (hours_ago, price) tuples.

### Static Usages

- [apps/analytics/tests/test_correlation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_correlation.py:37): `_seed_prices(a, [(3, 100), (2, 102), (1, 104)])`
- [apps/analytics/tests/test_correlation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_correlation.py:38): `_seed_prices(b, [(3, 50), (2, 51), (1, 52)])`
- [apps/analytics/tests/test_correlation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_correlation.py:50): `_seed_prices(a, [(3, 100), (2, 100), (1, 100)])`
- [apps/analytics/tests/test_correlation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_correlation.py:51): `_seed_prices(b, [(3, 50), (2, 51), (1, 52)])`

## `_seed_volume`

- Kind: `function`
- Defined: [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:14)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `symbol, points`

### Static Usages

- [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:32): `_seed_volume(points=12)`
- [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:46): `_seed_volume(points=5)`
- [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:56): `_seed_volume(points=12)`
- [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:76): `_seed_volume(symbol="TSLA", points=12)`

## `test_volume_forecast_returns_503_when_timesfm_unavailable`

- Kind: `function`
- Defined: [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:31)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `monkeypatch, admin_user`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_volume_forecast_returns_400_for_insufficient_history`

- Kind: `function`
- Defined: [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:45)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `admin_user`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_volume_forecast_returns_200_with_mocked_forecast`

- Kind: `function`
- Defined: [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:55)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `monkeypatch, admin_user`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_volume_forecast_does_not_cache_error_responses`

- Kind: `function`
- Defined: [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:75)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `monkeypatch, admin_user`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `_seed_signal_history`

- Kind: `function`
- Defined: [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:102)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `points`

### Static Usages

- [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:122): `_seed_signal_history()`
- [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:140): `_seed_signal_history()`

## `test_breadth_forecast_returns_history_for_supported_windows`

- Kind: `function`
- Defined: [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:121)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `monkeypatch, admin_user, window`
- Decorators: `pytest.mark.django_db, pytest.mark.parametrize('window', ['1d', '7d', '30d', '90d'])`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_breadth_forecast_returns_503_when_timesfm_unavailable`

- Kind: `function`
- Defined: [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:139)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `monkeypatch, admin_user`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `_signal`

- Kind: `function`
- Defined: [apps/analytics/tests/test_sector_rollup.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sector_rollup.py:9)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `t, idx, hours_ago`

### Static Usages

- [apps/analytics/tests/test_sector_rollup.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sector_rollup.py:32): `_signal(a, 0.7, 1)`
- [apps/analytics/tests/test_sector_rollup.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sector_rollup.py:33): `_signal(m, 0.5, 1)`
- [apps/analytics/tests/test_sector_rollup.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sector_rollup.py:34): `_signal(x, 0.2, 1)`
- [apps/analytics/tests/test_sector_rollup.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sector_rollup.py:44): `_signal(t, 0.3, 1)`
- [apps/analytics/tests/test_sentiment_leaderboard.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sentiment_leaderboard.py:9): `def _signal(t, bullish_ratio, posts, hours_ago):`
- [apps/analytics/tests/test_sentiment_leaderboard.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sentiment_leaderboard.py:31): `_signal(a, 0.9, 50, hours_ago=1)`
- [apps/analytics/tests/test_sentiment_leaderboard.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sentiment_leaderboard.py:32): `_signal(m, 0.4, 30, hours_ago=1)`
- [apps/analytics/tests/test_top_movers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_top_movers.py:16): `def _signal(t, sig, idx, hours_ago):`
- [apps/analytics/tests/test_top_movers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_top_movers.py:41): `_signal(a, "HOLD", 0.1, hours_ago=20)`
- [apps/analytics/tests/test_top_movers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_top_movers.py:42): `_signal(a, "BUY", 0.9, hours_ago=1)`
- [apps/analytics/tests/test_top_movers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_top_movers.py:43): `_signal(b, "HOLD", 0.5, hours_ago=20)`
- [apps/analytics/tests/test_top_movers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_top_movers.py:44): `_signal(b, "HOLD", 0.4, hours_ago=1)`

## `_signal`

- Kind: `function`
- Defined: [apps/analytics/tests/test_sentiment_leaderboard.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sentiment_leaderboard.py:9)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `t, bullish_ratio, posts, hours_ago`

### Static Usages

- [apps/analytics/tests/test_sector_rollup.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sector_rollup.py:9): `def _signal(t, idx, hours_ago):`
- [apps/analytics/tests/test_sector_rollup.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sector_rollup.py:32): `_signal(a, 0.7, 1)`
- [apps/analytics/tests/test_sector_rollup.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sector_rollup.py:33): `_signal(m, 0.5, 1)`
- [apps/analytics/tests/test_sector_rollup.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sector_rollup.py:34): `_signal(x, 0.2, 1)`
- [apps/analytics/tests/test_sector_rollup.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sector_rollup.py:44): `_signal(t, 0.3, 1)`
- [apps/analytics/tests/test_sentiment_leaderboard.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sentiment_leaderboard.py:31): `_signal(a, 0.9, 50, hours_ago=1)`
- [apps/analytics/tests/test_sentiment_leaderboard.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sentiment_leaderboard.py:32): `_signal(m, 0.4, 30, hours_ago=1)`
- [apps/analytics/tests/test_top_movers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_top_movers.py:16): `def _signal(t, sig, idx, hours_ago):`
- [apps/analytics/tests/test_top_movers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_top_movers.py:41): `_signal(a, "HOLD", 0.1, hours_ago=20)`
- [apps/analytics/tests/test_top_movers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_top_movers.py:42): `_signal(a, "BUY", 0.9, hours_ago=1)`
- [apps/analytics/tests/test_top_movers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_top_movers.py:43): `_signal(b, "HOLD", 0.5, hours_ago=20)`
- [apps/analytics/tests/test_top_movers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_top_movers.py:44): `_signal(b, "HOLD", 0.4, hours_ago=1)`

## `two_tickers`

- Kind: `function`
- Defined: [apps/analytics/tests/test_top_movers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_top_movers.py:10)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `db`
- Decorators: `pytest.fixture`

### Static Usages

- [apps/analytics/tests/test_top_movers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_top_movers.py:39): `def test_returns_movers_sorted_by_delta(self, analyst_client, two_tickers):`
- [apps/analytics/tests/test_top_movers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_top_movers.py:40): `a, b = two_tickers`

## `_signal`

- Kind: `function`
- Defined: [apps/analytics/tests/test_top_movers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_top_movers.py:16)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `t, sig, idx, hours_ago`

### Static Usages

- [apps/analytics/tests/test_sector_rollup.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sector_rollup.py:9): `def _signal(t, idx, hours_ago):`
- [apps/analytics/tests/test_sector_rollup.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sector_rollup.py:32): `_signal(a, 0.7, 1)`
- [apps/analytics/tests/test_sector_rollup.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sector_rollup.py:33): `_signal(m, 0.5, 1)`
- [apps/analytics/tests/test_sector_rollup.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sector_rollup.py:34): `_signal(x, 0.2, 1)`
- [apps/analytics/tests/test_sector_rollup.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sector_rollup.py:44): `_signal(t, 0.3, 1)`
- [apps/analytics/tests/test_sentiment_leaderboard.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sentiment_leaderboard.py:9): `def _signal(t, bullish_ratio, posts, hours_ago):`
- [apps/analytics/tests/test_sentiment_leaderboard.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sentiment_leaderboard.py:31): `_signal(a, 0.9, 50, hours_ago=1)`
- [apps/analytics/tests/test_sentiment_leaderboard.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sentiment_leaderboard.py:32): `_signal(m, 0.4, 30, hours_ago=1)`
- [apps/analytics/tests/test_top_movers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_top_movers.py:41): `_signal(a, "HOLD", 0.1, hours_ago=20)`
- [apps/analytics/tests/test_top_movers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_top_movers.py:42): `_signal(a, "BUY", 0.9, hours_ago=1)`
- [apps/analytics/tests/test_top_movers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_top_movers.py:43): `_signal(b, "HOLD", 0.5, hours_ago=20)`
- [apps/analytics/tests/test_top_movers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_top_movers.py:44): `_signal(b, "HOLD", 0.4, hours_ago=1)`

## `get_timesfm_model`

- Kind: `function`
- Defined: [apps/analytics/timesfm_service.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/timesfm_service.py:31)
- Use case: Getter/helper function used to fetch or derive data.
- Signature args: ``
- Docstring: Return the TimesFM model singleton (lazy, thread-safe).

### Static Usages

- [apps/analytics/timesfm_service.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/timesfm_service.py:69): `get_timesfm_model()`
- [apps/analytics/timesfm_service.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/timesfm_service.py:91): `model = get_timesfm_model()`

## `check_timesfm_ready`

- Kind: `function`
- Defined: [apps/analytics/timesfm_service.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/timesfm_service.py:67)
- Use case: Validation/check helper.
- Signature args: ``
- Docstring: Raises TimesFMUnavailableError if model/dependency is unavailable.

### Static Usages

- [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:59): `monkeypatch.setattr(timesfm_service, "check_timesfm_ready", lambda: None)`
- [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:82): `monkeypatch.setattr(timesfm_service, "check_timesfm_ready", lambda: None)`
- [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:125): `monkeypatch.setattr(timesfm_service, "check_timesfm_ready", lambda: None)`
- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:196): `timesfm_service.check_timesfm_ready()`
- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:289): `timesfm_service.check_timesfm_ready()`

## `forecast_series`

- Kind: `function`
- Defined: [apps/analytics/timesfm_service.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/timesfm_service.py:72)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `history, horizon, clip_zero`
- Docstring: Given daily history, return the next *horizon* days forecast. Args: history: Ordered list of daily values (oldest → newest). horizon: Number of future days to predict (max 128). clip_zero: If True, clips negative predictions to 0.0. Returns: List of predicted daily values.

### Static Usages

- [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:126): `monkeypatch.setattr(timesfm_service, "forecast_series", lambda *_args, **_kwargs: [1.0, 2.0])`
- [apps/analytics/timesfm_service.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/timesfm_service.py:108): `Wrapper around forecast_series that enforces non-negative volume.`
- [apps/analytics/timesfm_service.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/timesfm_service.py:110): `return forecast_series(volume_history, horizon, clip_zero=True)`
- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:291): `forecasts = timesfm_service.forecast_series(`

## `forecast_volume`

- Kind: `function`
- Defined: [apps/analytics/timesfm_service.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/timesfm_service.py:103)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `volume_history, horizon`
- Docstring: Wrapper around forecast_series that enforces non-negative volume.

### Static Usages

- [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:62): `"forecast_volume",`
- [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:85): `"forecast_volume",`
- [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:94): `"forecast_volume",`
- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:197): `forecasts = timesfm_service.forecast_volume(volume_history, horizon=30)`

## `_is_timesfm_unavailable`

- Kind: `function`
- Defined: [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:35)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `exc`

### Static Usages

- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:199): `if _is_timesfm_unavailable(exc):`
- [apps/analytics/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/views.py:297): `if _is_timesfm_unavailable(exc):`

## `_get_redis`

- Kind: `function`
- Defined: [apps/events/bus.py](/home/super_user_zakaria/Dev/pfa/backend/apps/events/bus.py:13)
- Use case: Getter/helper function used to fetch or derive data.
- Signature args: ``

### Static Usages

- [apps/events/bus.py](/home/super_user_zakaria/Dev/pfa/backend/apps/events/bus.py:28): `_get_redis().publish(f"crowdsignal:{event_type}", message)`
- [apps/events/tests/test_bus.py](/home/super_user_zakaria/Dev/pfa/backend/apps/events/tests/test_bus.py:9): `@patch("apps.events.bus._get_redis")`
- [apps/events/tests/test_bus.py](/home/super_user_zakaria/Dev/pfa/backend/apps/events/tests/test_bus.py:23): `@patch("apps.events.bus._get_redis")`

## `publish`

- Kind: `function`
- Defined: [apps/events/bus.py](/home/super_user_zakaria/Dev/pfa/backend/apps/events/bus.py:20)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `event_type, payload`
- Docstring: Publish an event to the Redis channel.

### Static Usages

- [apps/events/bus.py](/home/super_user_zakaria/Dev/pfa/backend/apps/events/bus.py:28): `_get_redis().publish(f"crowdsignal:{event_type}", message)`
- [apps/events/bus.py](/home/super_user_zakaria/Dev/pfa/backend/apps/events/bus.py:30): `logger.exception("Failed to publish event %s: %s", event_type, e)`
- [apps/events/tests/test_bus.py](/home/super_user_zakaria/Dev/pfa/backend/apps/events/tests/test_bus.py:4): `from apps.events.bus import publish`
- [apps/events/tests/test_bus.py](/home/super_user_zakaria/Dev/pfa/backend/apps/events/tests/test_bus.py:14): `publish(SIGNAL_GENERATED, {"ticker": "AAPL", "signal": "BUY"})`
- [apps/events/tests/test_bus.py](/home/super_user_zakaria/Dev/pfa/backend/apps/events/tests/test_bus.py:16): `mock_redis.publish.assert_called_once()`
- [apps/events/tests/test_bus.py](/home/super_user_zakaria/Dev/pfa/backend/apps/events/tests/test_bus.py:17): `channel, message = mock_redis.publish.call_args[0]`
- [apps/events/tests/test_bus.py](/home/super_user_zakaria/Dev/pfa/backend/apps/events/tests/test_bus.py:28): `publish(SIGNAL_GENERATED, {"ticker": "AAPL"})`
- [apps/events/tests/test_bus.py](/home/super_user_zakaria/Dev/pfa/backend/apps/events/tests/test_bus.py:30): `_, message = mock_redis.publish.call_args[0]`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:232): `from apps.events.bus import publish`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:243): `publish(MANIPULATION_FLAGGED, {`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:295): `from apps.events.bus import publish`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:298): `publish(PIPELINE_COMPLETED, {`
- [apps/signals/alerts.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/alerts.py:65): `from apps.events.bus import publish`
- [apps/signals/alerts.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/alerts.py:68): `publish(ALERT_CREATED, {`
- [apps/signals/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/engine.py:215): `from apps.events.bus import publish`
- [apps/signals/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/engine.py:218): `publish(SIGNAL_GENERATED, {`
- [apps/signals/tasks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tasks.py:87): `from apps.events.bus import publish`
- [apps/signals/tasks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tasks.py:90): `publish(ACCURACY_EVALUATED, {`
- [apps/signals/tests/test_integration.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_integration.py:55): `@patch("apps.events.bus.publish")`
- [apps/signals/tests/test_integration.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_integration.py:63): `@patch("apps.events.bus.publish")`
- ... 21 shown references truncated to first 20 matches

## `user`

- Kind: `function`
- Defined: [apps/export/tests/test_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/tests/test_export.py:11)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `db`
- Decorators: `pytest.fixture`

### Static Usages

- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:21): `user = super().save_user(request, sociallogin, form)`
- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:22): `user.role = "user"`
- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:23): `user.save(update_fields=["role"])`
- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:27): `Portfolio.objects.get_or_create(user=user, defaults={"cash": Decimal("100000.00")})`
- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:28): `return user`
- [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:24): `.select_related("user")`
- [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:36): `return (api_key.user, api_key)`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:26): `('is_superuser', models.BooleanField(default=False, help_text='Designates that this user has all permissions without explicitly assigning them.', verbose_name='superuser status')),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:27): `('username', models.CharField(error_messages={'unique': 'A user with that username already exists.'}, help_text='Required. 150 characters or fewer. Letters, digits and @/./+/-/_ only.', max_length=150, unique=True, valid`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:30): `('is_staff', models.BooleanField(default=False, help_text='Designates whether the user can log into this admin site.', verbose_name='staff status')),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:31): `('is_active', models.BooleanField(default=True, help_text='Designates whether this user should be treated as active. Unselect this instead of deleting accounts.', verbose_name='active')),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:34): `('role', models.CharField(choices=[('user', 'User'), ('admin', 'Admin')], default='user', max_length=20)),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:36): `('groups', models.ManyToManyField(blank=True, help_text='The groups this user belongs to. A user will get all permissions granted to each of their groups.', related_name='user_set', related_query_name='user', to='auth.gr`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:37): `('user_permissions', models.ManyToManyField(blank=True, help_text='Specific permissions for this user.', related_name='user_set', related_query_name='user', to='auth.permission', verbose_name='user permissions')),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:40): `'verbose_name': 'user',`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:59): `('user', models.ForeignKey(on_delete=django.db.models.deletion.CASCADE, related_name='api_keys', to=settings.AUTH_USER_MODEL)),`
- [apps/accounts/migrations/0002_alter_customuser_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0002_alter_customuser_role.py:17): `choices=[("user", "User"), ("analyst", "Analyst"), ("admin", "Admin")],`
- [apps/accounts/migrations/0002_alter_customuser_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0002_alter_customuser_role.py:18): `default="user",`
- [apps/accounts/migrations/0003_userpreference.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0003_userpreference.py:45): `"user",`
- [apps/accounts/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/models.py:9): `choices=[("user", "User"), ("analyst", "Analyst"), ("admin", "Admin")],`
- ... 21 shown references truncated to first 20 matches

## `auth_client`

- Kind: `function`
- Defined: [apps/export/tests/test_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/tests/test_export.py:18)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `user`
- Decorators: `pytest.fixture`

### Static Usages

- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:31): `def test_admin_stats_requires_admin(auth_client):`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:32): `resp = auth_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:7): `def test_create_api_key_returns_raw_key_once(auth_client):`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:8): `resp = auth_client.post("/api/auth/api-keys/", {`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:22): `def test_list_and_revoke_api_key(auth_client):`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:23): `create_resp = auth_client.post("/api/auth/api-keys/", {`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:30): `list_resp = auth_client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:34): `del_resp = auth_client.delete(f"/api/auth/api-keys/{key_id}/")`
- [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:9): `def test_password_change_url_resolves(self, auth_client):`
- [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:10): `response = auth_client.post("/api/auth/password/change/", {})`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:37): `def test_auth_get_autocreates_default_row(self, auth_client, user):`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:38): `response = auth_client.get(self.URL)`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:49): `def test_patch_updates_fields(self, auth_client, user):`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:51): `response = auth_client.patch(`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:58): `def test_patch_invalid_theme_returns_400(self, auth_client, user):`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:60): `response = auth_client.patch(self.URL, {"theme": "neon"}, format="json")`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:64): `def test_patch_invalid_digest_returns_400(self, auth_client, user):`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:66): `response = auth_client.patch(`
- [apps/accounts/tests/test_user_profile.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_profile.py:8): `def test_get_includes_profile_name_fields(self, auth_client, user):`
- [apps/accounts/tests/test_user_profile.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_profile.py:13): `response = auth_client.get(self.URL)`
- ... 21 shown references truncated to first 20 matches

## `ticker`

- Kind: `function`
- Defined: [apps/export/tests/test_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/tests/test_export.py:26)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `db`
- Decorators: `pytest.fixture`
- Endpoint routes: `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`

### Static Usages

- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:37): `def test_admin_stats_returns_counts(admin_client, user, ticker):`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:40): `def test_api_key_auth_with_scope_can_access_scoped_read_endpoint(user, ticker):`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:23): `ticker = Ticker.objects.create(symbol="AAPL", name="Apple")`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:24): `Watchlist.objects.create(user=user, ticker=ticker)`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:26): `ticker=ticker,`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:64): `ticker = Ticker.objects.create(symbol="MSFT", name="Microsoft")`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:65): `Watchlist.objects.create(user=user, ticker=ticker)`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:67): `ticker=ticker,`
- [apps/analytics/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/migrations/0001_initial.py:55): `"ticker",`
- [apps/analytics/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/migrations/0001_initial.py:57): `on_delete=django.db.models.deletion.CASCADE, to="tickers.ticker"`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:15): `ticker = models.ForeignKey(Ticker, on_delete=models.CASCADE)`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:35): `return f"backtest:{self.user.email}:{self.ticker.symbol}:{self.created_at:%Y%m%d}"`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:22): `ticker_symbol = serializers.CharField(source="ticker.symbol", read_only=True)`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:31): `"""Largest changes in `normalized_index` per ticker over the window."""`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:40): `.select_related("ticker")`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:58): `"ticker": latest.ticker.symbol,`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:78): `.select_related("ticker")`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:86): `"ticker": s.ticker.symbol,`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:126): `ticker = Ticker.objects.get(symbol=symbol.upper())`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:128): `raise ValueError(f"Unknown ticker: {symbol}")`
- ... 21 shown references truncated to first 20 matches

## `test_signals_export_json`

- Kind: `function`
- Defined: [apps/export/tests/test_global_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/tests/test_global_export.py:10)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `auth_client, user, ticker, seeded_portfolio`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_signals_export_csv`

- Kind: `function`
- Defined: [apps/export/tests/test_global_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/tests/test_global_export.py:24)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `auth_client, user, ticker, seeded_portfolio`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_portfolio_export_json`

- Kind: `function`
- Defined: [apps/export/tests/test_global_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/tests/test_global_export.py:32)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `auth_client, user, ticker, seeded_portfolio`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_portfolio_export_csv`

- Kind: `function`
- Defined: [apps/export/tests/test_global_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/tests/test_global_export.py:43)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `auth_client, user, ticker, seeded_portfolio`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `_coerce_row`

- Kind: `function`
- Defined: [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:25)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `row`
- Docstring: Convert datetime values in a dict to ISO format strings.

### Static Usages

- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:129): `data[key] = [_coerce_row(row) for row in data[key]]`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:146): `writer.writerow(_coerce_row(row))`

## `detect_pump_pattern`

- Kind: `function`
- Defined: [apps/intelligence/detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/detector.py:12)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker, signal_data`
- Docstring: Flag pump-and-dump pattern: volume spike + sentiment swing + low consistency.

### Static Usages

- [apps/intelligence/tests/test_detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_detector.py:12): `detect_pump_pattern,`
- [apps/intelligence/tests/test_detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_detector.py:62): `# --- Orchestrator: detect_pump_pattern ---`
- [apps/intelligence/tests/test_detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_detector.py:103): `result = detect_pump_pattern(ticker, signal_data)`
- [apps/intelligence/tests/test_detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_detector.py:119): `result = detect_pump_pattern(ticker, signal_data)`
- [apps/intelligence/tests/test_detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_detector.py:140): `result = detect_pump_pattern(ticker, signal_data)`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:211): `from apps.intelligence.detector import detect_pump_pattern`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:225): `flag = detect_pump_pattern(ticker, {`

## `compute_pump_score`

- Kind: `function`
- Defined: [apps/intelligence/detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/detector.py:67)
- Use case: Computation helper for derived metrics or analytics.
- Signature args: `volume_z, sentiment_delta, consistency, alpha, beta, gamma`

### Static Usages

- [apps/intelligence/detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/detector.py:46): `score = compute_pump_score(z, sentiment_delta, consistency)`
- [apps/intelligence/tests/test_detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_detector.py:10): `compute_pump_score,`
- [apps/intelligence/tests/test_detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_detector.py:43): `score = compute_pump_score(`
- [apps/intelligence/tests/test_detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_detector.py:51): `score = compute_pump_score(volume_z=3.0, sentiment_delta=0.5, consistency=0.5)`
- [apps/intelligence/tests/test_detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_detector.py:57): `noisy = compute_pump_score(volume_z=3.0, sentiment_delta=0.5, consistency=0.2)`
- [apps/intelligence/tests/test_detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_detector.py:58): `organic = compute_pump_score(volume_z=3.0, sentiment_delta=0.5, consistency=0.9)`

## `compute_volume_z`

- Kind: `function`
- Defined: [apps/intelligence/detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/detector.py:78)
- Use case: Computation helper for derived metrics or analytics.
- Signature args: `current_volume, baseline_volumes`

### Static Usages

- [apps/intelligence/detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/detector.py:41): `z = compute_volume_z(current_volume=float(current.volume), baseline_volumes=baseline)`
- [apps/intelligence/tests/test_detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_detector.py:11): `compute_volume_z,`
- [apps/intelligence/tests/test_detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_detector.py:21): `assert compute_volume_z(current_volume=10_000, baseline_volumes=[]) == 0.0`
- [apps/intelligence/tests/test_detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_detector.py:26): `assert compute_volume_z(current_volume=50, baseline_volumes=[10, 10, 10]) == 0.0`
- [apps/intelligence/tests/test_detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_detector.py:31): `z = compute_volume_z(current_volume=100_000, baseline_volumes=[9_000, 10_000, 11_000, 10_000])`
- [apps/intelligence/tests/test_detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_detector.py:37): `z = compute_volume_z(current_volume=10_000, baseline_volumes=[9_000, 10_000, 11_000, 10_000])`

## `classify_mood`

- Kind: `function`
- Defined: [apps/intelligence/memory.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/memory.py:14)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `sentiment, post_count, p90, consistency`

### Static Usages

- [apps/intelligence/memory.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/memory.py:49): `mood = classify_mood(mean_sent, n, DEFAULT_P90, consistency)`
- [apps/intelligence/tests/test_memory.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_memory.py:9): `from apps.intelligence.memory import classify_mood, compute_mood_snapshot`
- [apps/intelligence/tests/test_memory.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_memory.py:20): `assert classify_mood(sentiment=0.8, post_count=500, p90=100, consistency=0.8) == "euphoric"`
- [apps/intelligence/tests/test_memory.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_memory.py:25): `assert classify_mood(sentiment=-0.8, post_count=500, p90=100, consistency=0.5) == "panic"`
- [apps/intelligence/tests/test_memory.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_memory.py:30): `assert classify_mood(sentiment=0.1, post_count=50, p90=100, consistency=0.2) == "uncertain"`
- [apps/intelligence/tests/test_memory.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_memory.py:35): `assert classify_mood(sentiment=0.4, post_count=50, p90=100, consistency=0.5) == "bullish"`
- [apps/intelligence/tests/test_memory.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_memory.py:40): `assert classify_mood(sentiment=-0.4, post_count=50, p90=100, consistency=0.5) == "bearish"`

## `compute_mood_snapshot`

- Kind: `function`
- Defined: [apps/intelligence/memory.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/memory.py:24)
- Use case: Computation helper for derived metrics or analytics.
- Signature args: `ticker`

### Static Usages

- [apps/intelligence/tasks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tasks.py:9): `from apps.intelligence.memory import compute_mood_snapshot`
- [apps/intelligence/tasks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tasks.py:30): `if compute_mood_snapshot(ticker) is not None:`
- [apps/intelligence/tests/test_memory.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_memory.py:9): `from apps.intelligence.memory import classify_mood, compute_mood_snapshot`
- [apps/intelligence/tests/test_memory.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_memory.py:69): `snap = compute_mood_snapshot(ticker)`
- [apps/intelligence/tests/test_memory.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_memory.py:80): `assert compute_mood_snapshot(ticker) is None`
- [apps/intelligence/tests/test_memory.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_memory.py:93): `assert compute_mood_snapshot(ticker) is None`
- [apps/intelligence/tests/test_memory.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_memory.py:99): `snap = compute_mood_snapshot(ticker)`

## `check_and_maybe_retrain`

- Kind: `function`
- Defined: [apps/intelligence/retrainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/retrainer.py:18)
- Use case: Validation/check helper.
- Signature args: `ticker_symbol`
- Docstring: Trigger retrain if rolling accuracy below floor and cooldown passed.

### Static Usages

- [apps/intelligence/tests/test_retrainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_retrainer.py:9): `from apps.intelligence.retrainer import check_and_maybe_retrain`
- [apps/intelligence/tests/test_retrainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_retrainer.py:44): `result = check_and_maybe_retrain("AAPL")`
- [apps/intelligence/tests/test_retrainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_retrainer.py:53): `result = check_and_maybe_retrain("AAPL")`
- [apps/intelligence/tests/test_retrainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_retrainer.py:68): `result = check_and_maybe_retrain("AAPL")`
- [apps/intelligence/tests/test_retrainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_retrainer.py:93): `result = check_and_maybe_retrain("AAPL")`
- [apps/intelligence/tests/test_retrainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_retrainer.py:101): `"""Accuracy evaluation task must call check_and_maybe_retrain per ticker."""`
- [apps/intelligence/tests/test_retrainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_retrainer.py:113): `monkeypatch.setattr("apps.signals.tasks.check_and_maybe_retrain", fake_check)`
- [apps/intelligence/tests/test_retrainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_retrainer.py:146): `result = check_and_maybe_retrain("AAPL")`
- [apps/signals/tasks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tasks.py:7): `from apps.intelligence.retrainer import check_and_maybe_retrain`
- [apps/signals/tasks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tasks.py:100): `check_and_maybe_retrain(snapshot.ticker.symbol)`

## `_enqueue_retrain`

- Kind: `function`
- Defined: [apps/intelligence/retrainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/retrainer.py:59)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker_symbol`
- Docstring: Enqueue Celery retrain task (patched in tests).

### Static Usages

- [apps/intelligence/retrainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/retrainer.py:54): `_enqueue_retrain(ticker_symbol)`
- [apps/intelligence/tests/test_retrainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_retrainer.py:66): `monkeypatch.setattr("apps.intelligence.retrainer._enqueue_retrain", fake_enqueue)`
- [apps/intelligence/tests/test_retrainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_retrainer.py:83): `"apps.intelligence.retrainer._enqueue_retrain",`
- [apps/intelligence/tests/test_retrainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_retrainer.py:134): `monkeypatch.setattr("apps.intelligence.retrainer._enqueue_retrain", lambda s: None)`

## `compute_mood_snapshots_all`

- Kind: `function`
- Defined: [apps/intelligence/tasks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tasks.py:16)
- Use case: Celery/background task or helper used by asynchronous processing.
- Signature args: ``
- Decorators: `shared_task(name='intelligence.compute_mood_snapshots')`
- Docstring: Compute market mood snapshot for every watched ticker. Hourly cadence.

### Static Usages

- [apps/intelligence/tests/test_mood_task.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_mood_task.py:10): `from apps.intelligence.tasks import compute_mood_snapshots_all`
- [apps/intelligence/tests/test_mood_task.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_mood_task.py:34): `count = compute_mood_snapshots_all()`
- [apps/intelligence/tests/test_mood_task.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_mood_task.py:42): `count = compute_mood_snapshots_all()`

## `auto_retrain`

- Kind: `function`
- Defined: [apps/intelligence/tasks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tasks.py:38)
- Use case: Celery/background task or helper used by asynchronous processing.
- Signature args: `ticker_symbol`
- Decorators: `shared_task`
- Docstring: Run train_signal_model management command for a ticker, update RetrainLog.

### Static Usages

- [apps/intelligence/retrainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/retrainer.py:61): `from apps.intelligence.tasks import auto_retrain`
- [apps/intelligence/retrainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/retrainer.py:63): `auto_retrain.delay(ticker_symbol)`

## `_reload_model_cache`

- Kind: `function`
- Defined: [apps/intelligence/tasks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tasks.py:62)
- Use case: Celery/background task or helper used by asynchronous processing.
- Signature args: `ticker_symbol`

### Static Usages

- [apps/intelligence/tasks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tasks.py:53): `_reload_model_cache(ticker_symbol)`

## `test_compute_volume_z_empty_baseline_returns_zero`

- Kind: `function`
- Defined: [apps/intelligence/tests/test_detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_detector.py:19)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``
- Docstring: No history → 0, safe no-op.

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_compute_volume_z_zero_std_returns_zero`

- Kind: `function`
- Defined: [apps/intelligence/tests/test_detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_detector.py:24)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``
- Docstring: Constant baseline → z=0, safe no-op.

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_compute_volume_z_spike_returns_positive_z`

- Kind: `function`
- Defined: [apps/intelligence/tests/test_detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_detector.py:29)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``
- Docstring: Volume 10x baseline → high positive z.

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_compute_volume_z_normal_volume_returns_low_z`

- Kind: `function`
- Defined: [apps/intelligence/tests/test_detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_detector.py:35)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``
- Docstring: Current near baseline mean → z ≈ 0.

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_compute_pump_score_formula`

- Kind: `function`
- Defined: [apps/intelligence/tests/test_detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_detector.py:41)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``
- Docstring: PumpScore = α·z + β·|Δsent| − γ·consistency (La Morgia 2023 adapted).

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_compute_pump_score_defaults_alpha_1_beta_1_gamma_1`

- Kind: `function`
- Defined: [apps/intelligence/tests/test_detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_detector.py:50)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_compute_pump_score_penalises_high_consistency`

- Kind: `function`
- Defined: [apps/intelligence/tests/test_detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_detector.py:55)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``
- Docstring: High consistency (organic market move) → lower pump score.

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `ticker`

- Kind: `function`
- Defined: [apps/intelligence/tests/test_detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_detector.py:66)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `db`
- Decorators: `pytest.fixture`
- Endpoint routes: `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`

### Static Usages

- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:37): `def test_admin_stats_returns_counts(admin_client, user, ticker):`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:40): `def test_api_key_auth_with_scope_can_access_scoped_read_endpoint(user, ticker):`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:23): `ticker = Ticker.objects.create(symbol="AAPL", name="Apple")`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:24): `Watchlist.objects.create(user=user, ticker=ticker)`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:26): `ticker=ticker,`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:64): `ticker = Ticker.objects.create(symbol="MSFT", name="Microsoft")`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:65): `Watchlist.objects.create(user=user, ticker=ticker)`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:67): `ticker=ticker,`
- [apps/analytics/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/migrations/0001_initial.py:55): `"ticker",`
- [apps/analytics/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/migrations/0001_initial.py:57): `on_delete=django.db.models.deletion.CASCADE, to="tickers.ticker"`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:15): `ticker = models.ForeignKey(Ticker, on_delete=models.CASCADE)`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:35): `return f"backtest:{self.user.email}:{self.ticker.symbol}:{self.created_at:%Y%m%d}"`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:22): `ticker_symbol = serializers.CharField(source="ticker.symbol", read_only=True)`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:31): `"""Largest changes in `normalized_index` per ticker over the window."""`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:40): `.select_related("ticker")`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:58): `"ticker": latest.ticker.symbol,`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:78): `.select_related("ticker")`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:86): `"ticker": s.ticker.symbol,`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:126): `ticker = Ticker.objects.get(symbol=symbol.upper())`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:128): `raise ValueError(f"Unknown ticker: {symbol}")`
- ... 21 shown references truncated to first 20 matches

## `seed_baseline_volumes`

- Kind: `function`
- Defined: [apps/intelligence/tests/test_detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_detector.py:70)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker, count, volume`
- Docstring: Create historical PriceSnapshots across past minutes (stable volume).

### Static Usages

- [apps/intelligence/tests/test_detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_detector.py:95): `seed_baseline_volumes(ticker, count=100, volume=10_000)`
- [apps/intelligence/tests/test_detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_detector.py:111): `seed_baseline_volumes(ticker, count=100, volume=10_000)`

## `seed_current_volume`

- Kind: `function`
- Defined: [apps/intelligence/tests/test_detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_detector.py:82)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker, volume`
- Docstring: Current-minute price snapshot.

### Static Usages

- [apps/intelligence/tests/test_detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_detector.py:96): `seed_current_volume(ticker, volume=10_500)`
- [apps/intelligence/tests/test_detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_detector.py:112): `seed_current_volume(ticker, volume=200_000)`
- [apps/intelligence/tests/test_detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_detector.py:133): `seed_current_volume(ticker, volume=500_000)`

## `test_detect_pump_pattern_none_when_below_threshold`

- Kind: `function`
- Defined: [apps/intelligence/tests/test_detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_detector.py:93)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker`
- Decorators: `pytest.mark.django_db`
- Docstring: Normal volume + low sentiment delta → no flag.

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_detect_pump_pattern_creates_flag_on_volume_spike`

- Kind: `function`
- Defined: [apps/intelligence/tests/test_detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_detector.py:109)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker`
- Decorators: `pytest.mark.django_db`
- Docstring: 10x volume + high sentiment swing + low consistency → ManipulationFlag.

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_detect_pump_pattern_no_flag_without_baseline`

- Kind: `function`
- Defined: [apps/intelligence/tests/test_detector.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_detector.py:131)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker`
- Decorators: `pytest.mark.django_db`
- Docstring: No baseline → can't compute z, no flag (safe no-op).

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_classify_mood_euphoric`

- Kind: `function`
- Defined: [apps/intelligence/tests/test_memory.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_memory.py:18)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``
- Docstring: High positive sentiment + high volume + high consistency → euphoric.

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_classify_mood_panic`

- Kind: `function`
- Defined: [apps/intelligence/tests/test_memory.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_memory.py:23)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``
- Docstring: Deep negative sentiment + high volume → panic.

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_classify_mood_uncertain`

- Kind: `function`
- Defined: [apps/intelligence/tests/test_memory.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_memory.py:28)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``
- Docstring: Sentiment near zero + low consistency → uncertain.

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_classify_mood_bullish`

- Kind: `function`
- Defined: [apps/intelligence/tests/test_memory.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_memory.py:33)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``
- Docstring: Positive sentiment, no extreme conditions → bullish.

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_classify_mood_bearish`

- Kind: `function`
- Defined: [apps/intelligence/tests/test_memory.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_memory.py:38)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``
- Docstring: Negative sentiment, no extreme conditions → bearish.

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `ticker`

- Kind: `function`
- Defined: [apps/intelligence/tests/test_memory.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_memory.py:47)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `db`
- Decorators: `pytest.fixture`
- Endpoint routes: `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`

### Static Usages

- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:37): `def test_admin_stats_returns_counts(admin_client, user, ticker):`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:40): `def test_api_key_auth_with_scope_can_access_scoped_read_endpoint(user, ticker):`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:23): `ticker = Ticker.objects.create(symbol="AAPL", name="Apple")`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:24): `Watchlist.objects.create(user=user, ticker=ticker)`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:26): `ticker=ticker,`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:64): `ticker = Ticker.objects.create(symbol="MSFT", name="Microsoft")`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:65): `Watchlist.objects.create(user=user, ticker=ticker)`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:67): `ticker=ticker,`
- [apps/analytics/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/migrations/0001_initial.py:55): `"ticker",`
- [apps/analytics/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/migrations/0001_initial.py:57): `on_delete=django.db.models.deletion.CASCADE, to="tickers.ticker"`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:15): `ticker = models.ForeignKey(Ticker, on_delete=models.CASCADE)`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:35): `return f"backtest:{self.user.email}:{self.ticker.symbol}:{self.created_at:%Y%m%d}"`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:22): `ticker_symbol = serializers.CharField(source="ticker.symbol", read_only=True)`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:31): `"""Largest changes in `normalized_index` per ticker over the window."""`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:40): `.select_related("ticker")`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:58): `"ticker": latest.ticker.symbol,`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:78): `.select_related("ticker")`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:86): `"ticker": s.ticker.symbol,`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:126): `ticker = Ticker.objects.get(symbol=symbol.upper())`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:128): `raise ValueError(f"Unknown ticker: {symbol}")`
- ... 21 shown references truncated to first 20 matches

## `seed_posts`

- Kind: `function`
- Defined: [apps/intelligence/tests/test_memory.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_memory.py:51)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker, count, sentiment, within_hours`

### Static Usages

- [apps/intelligence/tests/test_memory.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_memory.py:68): `seed_posts(ticker, count=30, sentiment=0.5)`
- [apps/intelligence/tests/test_memory.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_memory.py:98): `seed_posts(ticker, count=200, sentiment=-0.85)`

## `test_compute_mood_snapshot_creates_row`

- Kind: `function`
- Defined: [apps/intelligence/tests/test_memory.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_memory.py:67)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_compute_mood_snapshot_returns_none_without_posts`

- Kind: `function`
- Defined: [apps/intelligence/tests/test_memory.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_memory.py:79)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_compute_mood_snapshot_ignores_posts_outside_window`

- Kind: `function`
- Defined: [apps/intelligence/tests/test_memory.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_memory.py:85)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_compute_mood_snapshot_classifies_panic`

- Kind: `function`
- Defined: [apps/intelligence/tests/test_memory.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_memory.py:97)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `user`

- Kind: `function`
- Defined: [apps/intelligence/tests/test_mood_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_mood_api.py:16)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `db`
- Decorators: `pytest.fixture`

### Static Usages

- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:21): `user = super().save_user(request, sociallogin, form)`
- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:22): `user.role = "user"`
- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:23): `user.save(update_fields=["role"])`
- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:27): `Portfolio.objects.get_or_create(user=user, defaults={"cash": Decimal("100000.00")})`
- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:28): `return user`
- [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:24): `.select_related("user")`
- [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:36): `return (api_key.user, api_key)`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:26): `('is_superuser', models.BooleanField(default=False, help_text='Designates that this user has all permissions without explicitly assigning them.', verbose_name='superuser status')),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:27): `('username', models.CharField(error_messages={'unique': 'A user with that username already exists.'}, help_text='Required. 150 characters or fewer. Letters, digits and @/./+/-/_ only.', max_length=150, unique=True, valid`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:30): `('is_staff', models.BooleanField(default=False, help_text='Designates whether the user can log into this admin site.', verbose_name='staff status')),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:31): `('is_active', models.BooleanField(default=True, help_text='Designates whether this user should be treated as active. Unselect this instead of deleting accounts.', verbose_name='active')),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:34): `('role', models.CharField(choices=[('user', 'User'), ('admin', 'Admin')], default='user', max_length=20)),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:36): `('groups', models.ManyToManyField(blank=True, help_text='The groups this user belongs to. A user will get all permissions granted to each of their groups.', related_name='user_set', related_query_name='user', to='auth.gr`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:37): `('user_permissions', models.ManyToManyField(blank=True, help_text='Specific permissions for this user.', related_name='user_set', related_query_name='user', to='auth.permission', verbose_name='user permissions')),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:40): `'verbose_name': 'user',`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:59): `('user', models.ForeignKey(on_delete=django.db.models.deletion.CASCADE, related_name='api_keys', to=settings.AUTH_USER_MODEL)),`
- [apps/accounts/migrations/0002_alter_customuser_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0002_alter_customuser_role.py:17): `choices=[("user", "User"), ("analyst", "Analyst"), ("admin", "Admin")],`
- [apps/accounts/migrations/0002_alter_customuser_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0002_alter_customuser_role.py:18): `default="user",`
- [apps/accounts/migrations/0003_userpreference.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0003_userpreference.py:45): `"user",`
- [apps/accounts/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/models.py:9): `choices=[("user", "User"), ("analyst", "Analyst"), ("admin", "Admin")],`
- ... 21 shown references truncated to first 20 matches

## `client`

- Kind: `function`
- Defined: [apps/intelligence/tests/test_mood_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_mood_api.py:23)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `user`
- Decorators: `pytest.fixture`

### Static Usages

- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:9): `client = APIClient()`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:10): `resp = client.post("/api/auth/registration/", {`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:21): `client = APIClient()`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:22): `resp = client.post("/api/auth/registration/", {`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:50): `client = APIClient()`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:51): `client.credentials(HTTP_AUTHORIZATION=f"ApiKey {key.key}")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:53): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:67): `client = APIClient()`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:68): `client.credentials(HTTP_X_API_KEY=key.key)`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:70): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:84): `client = APIClient()`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:85): `client.credentials(HTTP_AUTHORIZATION=f"ApiKey {key.key}")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:87): `resp = client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:28): `SOCIALACCOUNT_PROVIDERS=_social_providers("google-client-id", "google-client-secret"),`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:41): `assert params["client_id"] == ["google-client-id"]`
- [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:15): `client = APIClient()`
- [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:16): `response = client.post("/api/auth/password/reset/", {"email": "x@y.com"})`
- [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:37): `client = APIClient()`
- [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:38): `response = client.post(`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:14): `client = APIClient()`
- ... 21 shown references truncated to first 20 matches

## `ticker`

- Kind: `function`
- Defined: [apps/intelligence/tests/test_mood_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_mood_api.py:31)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `db`
- Decorators: `pytest.fixture`
- Endpoint routes: `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`

### Static Usages

- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:37): `def test_admin_stats_returns_counts(admin_client, user, ticker):`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:40): `def test_api_key_auth_with_scope_can_access_scoped_read_endpoint(user, ticker):`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:23): `ticker = Ticker.objects.create(symbol="AAPL", name="Apple")`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:24): `Watchlist.objects.create(user=user, ticker=ticker)`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:26): `ticker=ticker,`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:64): `ticker = Ticker.objects.create(symbol="MSFT", name="Microsoft")`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:65): `Watchlist.objects.create(user=user, ticker=ticker)`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:67): `ticker=ticker,`
- [apps/analytics/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/migrations/0001_initial.py:55): `"ticker",`
- [apps/analytics/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/migrations/0001_initial.py:57): `on_delete=django.db.models.deletion.CASCADE, to="tickers.ticker"`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:15): `ticker = models.ForeignKey(Ticker, on_delete=models.CASCADE)`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:35): `return f"backtest:{self.user.email}:{self.ticker.symbol}:{self.created_at:%Y%m%d}"`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:22): `ticker_symbol = serializers.CharField(source="ticker.symbol", read_only=True)`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:31): `"""Largest changes in `normalized_index` per ticker over the window."""`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:40): `.select_related("ticker")`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:58): `"ticker": latest.ticker.symbol,`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:78): `.select_related("ticker")`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:86): `"ticker": s.ticker.symbol,`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:126): `ticker = Ticker.objects.get(symbol=symbol.upper())`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:128): `raise ValueError(f"Unknown ticker: {symbol}")`
- ... 21 shown references truncated to first 20 matches

## `test_mood_endpoint_returns_recent_snapshots`

- Kind: `function`
- Defined: [apps/intelligence/tests/test_mood_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_mood_api.py:36)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `client, ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_mood_endpoint_empty_returns_empty_list`

- Kind: `function`
- Defined: [apps/intelligence/tests/test_mood_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_mood_api.py:57)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `client, ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_mood_endpoint_unknown_ticker_404`

- Kind: `function`
- Defined: [apps/intelligence/tests/test_mood_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_mood_api.py:64)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `client`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `user`

- Kind: `function`
- Defined: [apps/intelligence/tests/test_mood_task.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_mood_task.py:16)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `db`
- Decorators: `pytest.fixture`

### Static Usages

- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:21): `user = super().save_user(request, sociallogin, form)`
- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:22): `user.role = "user"`
- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:23): `user.save(update_fields=["role"])`
- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:27): `Portfolio.objects.get_or_create(user=user, defaults={"cash": Decimal("100000.00")})`
- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:28): `return user`
- [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:24): `.select_related("user")`
- [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:36): `return (api_key.user, api_key)`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:26): `('is_superuser', models.BooleanField(default=False, help_text='Designates that this user has all permissions without explicitly assigning them.', verbose_name='superuser status')),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:27): `('username', models.CharField(error_messages={'unique': 'A user with that username already exists.'}, help_text='Required. 150 characters or fewer. Letters, digits and @/./+/-/_ only.', max_length=150, unique=True, valid`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:30): `('is_staff', models.BooleanField(default=False, help_text='Designates whether the user can log into this admin site.', verbose_name='staff status')),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:31): `('is_active', models.BooleanField(default=True, help_text='Designates whether this user should be treated as active. Unselect this instead of deleting accounts.', verbose_name='active')),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:34): `('role', models.CharField(choices=[('user', 'User'), ('admin', 'Admin')], default='user', max_length=20)),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:36): `('groups', models.ManyToManyField(blank=True, help_text='The groups this user belongs to. A user will get all permissions granted to each of their groups.', related_name='user_set', related_query_name='user', to='auth.gr`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:37): `('user_permissions', models.ManyToManyField(blank=True, help_text='Specific permissions for this user.', related_name='user_set', related_query_name='user', to='auth.permission', verbose_name='user permissions')),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:40): `'verbose_name': 'user',`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:59): `('user', models.ForeignKey(on_delete=django.db.models.deletion.CASCADE, related_name='api_keys', to=settings.AUTH_USER_MODEL)),`
- [apps/accounts/migrations/0002_alter_customuser_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0002_alter_customuser_role.py:17): `choices=[("user", "User"), ("analyst", "Analyst"), ("admin", "Admin")],`
- [apps/accounts/migrations/0002_alter_customuser_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0002_alter_customuser_role.py:18): `default="user",`
- [apps/accounts/migrations/0003_userpreference.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0003_userpreference.py:45): `"user",`
- [apps/accounts/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/models.py:9): `choices=[("user", "User"), ("analyst", "Analyst"), ("admin", "Admin")],`
- ... 21 shown references truncated to first 20 matches

## `test_compute_mood_snapshots_all_runs_for_watched_tickers`

- Kind: `function`
- Defined: [apps/intelligence/tests/test_mood_task.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_mood_task.py:23)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `user`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_compute_mood_snapshots_all_skips_unwatched`

- Kind: `function`
- Defined: [apps/intelligence/tests/test_mood_task.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_mood_task.py:40)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `ticker`

- Kind: `function`
- Defined: [apps/intelligence/tests/test_retrainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_retrainer.py:15)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `db`
- Decorators: `pytest.fixture`
- Endpoint routes: `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`

### Static Usages

- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:37): `def test_admin_stats_returns_counts(admin_client, user, ticker):`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:40): `def test_api_key_auth_with_scope_can_access_scoped_read_endpoint(user, ticker):`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:23): `ticker = Ticker.objects.create(symbol="AAPL", name="Apple")`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:24): `Watchlist.objects.create(user=user, ticker=ticker)`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:26): `ticker=ticker,`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:64): `ticker = Ticker.objects.create(symbol="MSFT", name="Microsoft")`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:65): `Watchlist.objects.create(user=user, ticker=ticker)`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:67): `ticker=ticker,`
- [apps/analytics/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/migrations/0001_initial.py:55): `"ticker",`
- [apps/analytics/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/migrations/0001_initial.py:57): `on_delete=django.db.models.deletion.CASCADE, to="tickers.ticker"`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:15): `ticker = models.ForeignKey(Ticker, on_delete=models.CASCADE)`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:35): `return f"backtest:{self.user.email}:{self.ticker.symbol}:{self.created_at:%Y%m%d}"`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:22): `ticker_symbol = serializers.CharField(source="ticker.symbol", read_only=True)`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:31): `"""Largest changes in `normalized_index` per ticker over the window."""`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:40): `.select_related("ticker")`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:58): `"ticker": latest.ticker.symbol,`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:78): `.select_related("ticker")`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:86): `"ticker": s.ticker.symbol,`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:126): `ticker = Ticker.objects.get(symbol=symbol.upper())`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:128): `raise ValueError(f"Unknown ticker: {symbol}")`
- ... 21 shown references truncated to first 20 matches

## `make_accuracy_records`

- Kind: `function`
- Defined: [apps/intelligence/tests/test_retrainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_retrainer.py:19)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker, count, win_rate`
- Docstring: Create `count` SignalAccuracy rows with given 24h win rate.

### Static Usages

- [apps/intelligence/tests/test_retrainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_retrainer.py:43): `make_accuracy_records(ticker, count=30, win_rate=0.3)`
- [apps/intelligence/tests/test_retrainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_retrainer.py:52): `make_accuracy_records(ticker, count=50, win_rate=0.7)`
- [apps/intelligence/tests/test_retrainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_retrainer.py:67): `make_accuracy_records(ticker, count=50, win_rate=0.3)`
- [apps/intelligence/tests/test_retrainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_retrainer.py:92): `make_accuracy_records(ticker, count=50, win_rate=0.3)`
- [apps/intelligence/tests/test_retrainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_retrainer.py:145): `make_accuracy_records(ticker, count=50, win_rate=0.3)`

## `test_skips_when_record_count_below_threshold`

- Kind: `function`
- Defined: [apps/intelligence/tests/test_retrainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_retrainer.py:41)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker`
- Decorators: `pytest.mark.django_db`
- Docstring: < 50 accuracy records → no retrain (Ruan 2025).

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_skips_when_accuracy_above_threshold`

- Kind: `function`
- Defined: [apps/intelligence/tests/test_retrainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_retrainer.py:50)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker`
- Decorators: `pytest.mark.django_db`
- Docstring: 50 records but 70% win rate → no retrain (above 60% floor).

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_triggers_retrain_when_accuracy_below_threshold`

- Kind: `function`
- Defined: [apps/intelligence/tests/test_retrainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_retrainer.py:59)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker, monkeypatch`
- Decorators: `pytest.mark.django_db`
- Docstring: 50 records, 30% win rate, no prior retrain → creates RetrainLog.

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_skips_when_recent_retrain_within_cooldown`

- Kind: `function`
- Defined: [apps/intelligence/tests/test_retrainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_retrainer.py:79)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker, monkeypatch`
- Decorators: `pytest.mark.django_db`
- Docstring: Prior retrain within 24h → skip, even if accuracy bad (safeguard).

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_evaluate_signal_accuracy_invokes_retrainer_check`

- Kind: `function`
- Defined: [apps/intelligence/tests/test_retrainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_retrainer.py:100)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker, monkeypatch`
- Decorators: `pytest.mark.django_db`
- Docstring: Accuracy evaluation task must call check_and_maybe_retrain per ticker.

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_triggers_retrain_when_prior_retrain_older_than_cooldown`

- Kind: `function`
- Defined: [apps/intelligence/tests/test_retrainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_retrainer.py:132)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker, monkeypatch`
- Decorators: `pytest.mark.django_db`
- Docstring: Prior retrain > 24h ago → cooldown passed, retrain triggers.

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `sma`

- Kind: `function`
- Defined: [apps/market/indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/indicators.py:10)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `prices, period`
- Docstring: Simple Moving Average over the last `period` prices.

### Static Usages

- [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:10): `sma,`
- [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:18): `assert sma(prices, 5) == pytest.approx(12.0)`
- [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:23): `assert sma(prices, 3) == pytest.approx(8.0)  # last 3: 6, 8, 10`
- [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:28): `assert sma(prices, 5) is None`
- [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:13): `sma, ema, rsi, bollinger_bands, macd, historical_volatility,`
- [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:152): `"sma_20": sma(close_prices, 20),`
- [apps/signals/features.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/features.py:17): `sma,`
- [apps/signals/features.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/features.py:49): `features["sma_20"] = sma(close_prices, 20)`
- [apps/strategies/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/engine.py:10): `from apps.market.indicators import bollinger_bands, ema, macd, rsi, sma`
- [apps/strategies/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/engine.py:118): `context["sma_20"] = sma(closes, 20)`

## `ema`

- Kind: `function`
- Defined: [apps/market/indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/indicators.py:17)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `prices, period`
- Docstring: Exponential Moving Average over the last `period` prices.

### Static Usages

- [apps/market/indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/indicators.py:72): `fast_ema = ema(prices, fast)`
- [apps/market/indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/indicators.py:73): `slow_ema = ema(prices, slow)`
- [apps/market/indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/indicators.py:81): `f = ema(prices[:i], fast)`
- [apps/market/indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/indicators.py:82): `s = ema(prices[:i], slow)`
- [apps/market/indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/indicators.py:89): `signal_line = ema(macd_series, signal_period)`
- [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:6): `ema,`
- [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:35): `result = ema(prices, 10)`
- [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:42): `assert ema(prices, 10) is None`
- [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:48): `result = ema(prices, 2)`
- [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:13): `sma, ema, rsi, bollinger_bands, macd, historical_volatility,`
- [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:153): `"ema_12": ema(close_prices, 12),`
- [apps/signals/features.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/features.py:13): `ema,`
- [apps/signals/features.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/features.py:50): `features["ema_12"] = ema(close_prices, 12)`
- [apps/strategies/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/engine.py:10): `from apps.market.indicators import bollinger_bands, ema, macd, rsi, sma`
- [apps/strategies/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/engine.py:119): `context["ema_50"] = ema(closes, 50)`

## `rsi`

- Kind: `function`
- Defined: [apps/market/indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/indicators.py:28)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `prices, period`
- Docstring: Relative Strength Index.

### Static Usages

- [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:9): `rsi,`
- [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:57): `result = rsi(prices, 14)`
- [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:63): `result = rsi(prices, 14)`
- [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:69): `assert rsi(prices, 14) is None`
- [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:76): `result = rsi(prices, 14)`
- [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:13): `sma, ema, rsi, bollinger_bands, macd, historical_volatility,`
- [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:154): `"rsi_14": rsi(close_prices, 14),`
- [apps/signals/features.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/features.py:16): `rsi,`
- [apps/signals/features.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/features.py:51): `features["rsi_14"] = rsi(close_prices, 14)`
- [apps/strategies/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/engine.py:10): `from apps.market.indicators import bollinger_bands, ema, macd, rsi, sma`
- [apps/strategies/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/engine.py:20): `"rsi",`
- [apps/strategies/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/engine.py:120): `context["rsi"] = rsi(closes, 14)`
- [apps/strategies/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/migrations/0001_initial.py:86): `("rsi", "RSI"),`
- [apps/strategies/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/models.py:24): `("rsi", "RSI"),`
- [apps/strategies/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/tests/test_views.py:45): `{"field": "rsi", "operator": "lt", "value": "30", "logical_op": "AND", "order": 1},`
- [apps/strategies/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/tests/test_views.py:126): `RuleCondition.objects.create(rule=rule, field="rsi", operator="lt", value="30", order=0)`
- [seed.py](/home/super_user_zakaria/Dev/pfa/backend/seed.py:563): `("rsi", "lte", "30", "AND"),`

## `bollinger_bands`

- Kind: `function`
- Defined: [apps/market/indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/indicators.py:49)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `prices, period, num_std`
- Docstring: Returns {upper, middle, lower} Bollinger Bands.

### Static Usages

- [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:5): `bollinger_bands,`
- [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:85): `result = bollinger_bands(prices, 20)`
- [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:95): `assert bollinger_bands(prices, 20) is None`
- [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:13): `sma, ema, rsi, bollinger_bands, macd, historical_volatility,`
- [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:146): `bb = bollinger_bands(close_prices, 20)`
- [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:155): `"bollinger_bands": bb,`
- [apps/signals/features.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/features.py:12): `bollinger_bands,`
- [apps/signals/features.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/features.py:53): `bb = bollinger_bands(close_prices, 20)`
- [apps/strategies/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/engine.py:10): `from apps.market.indicators import bollinger_bands, ema, macd, rsi, sma`
- [apps/strategies/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/engine.py:128): `bands = bollinger_bands(closes, 20)`

## `macd`

- Kind: `function`
- Defined: [apps/market/indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/indicators.py:66)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `prices, fast, slow, signal_period`
- Docstring: Returns {macd, signal, histogram}.

### Static Usages

- [apps/market/indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/indicators.py:69): `"""Returns {macd, signal, histogram}."""`
- [apps/market/indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/indicators.py:94): `"macd": macd_line,`
- [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:8): `macd,`
- [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:102): `result = macd(prices)`
- [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:104): `assert "macd" in result`
- [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:111): `assert macd(prices) is None`
- [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:13): `sma, ema, rsi, bollinger_bands, macd, historical_volatility,`
- [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:147): `macd_result = macd(close_prices)`
- [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:156): `"macd": macd_result,`
- [apps/signals/features.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/features.py:15): `macd,`
- [apps/signals/features.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/features.py:60): `macd_result = macd(close_prices)`
- [apps/strategies/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/engine.py:10): `from apps.market.indicators import bollinger_bands, ema, macd, rsi, sma`
- [apps/strategies/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/engine.py:134): `macd_result = macd(closes)`

## `historical_volatility`

- Kind: `function`
- Defined: [apps/market/indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/indicators.py:100)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `prices, period`
- Docstring: Annualized historical volatility based on log returns.

### Static Usages

- [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:7): `historical_volatility,`
- [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:120): `result = historical_volatility(prices, 20)`
- [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:127): `result = historical_volatility(prices, 20)`
- [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:133): `assert historical_volatility(prices, 20) is None`
- [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:13): `sma, ema, rsi, bollinger_bands, macd, historical_volatility,`
- [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:157): `"volatility": historical_volatility(close_prices, 20),`
- [apps/signals/features.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/features.py:14): `historical_volatility,`
- [apps/signals/features.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/features.py:63): `features["volatility"] = historical_volatility(close_prices, 20)`

## `average_true_range`

- Kind: `function`
- Defined: [apps/market/indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/indicators.py:113)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `highs, lows, closes, period`
- Docstring: Average True Range (ATR).

### Static Usages

- [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:4): `average_true_range,`
- [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:145): `result = average_true_range(highs, lows, closes, 14)`
- [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:151): `assert average_true_range([1.0], [0.5], [0.8], 14) is None`

## `mkt_user`

- Kind: `function`
- Defined: [apps/market/tests/test_clock.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_clock.py:11)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `db`
- Decorators: `pytest.fixture`

### Static Usages

- [apps/market/tests/test_clock.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_clock.py:18): `def mkt_client(mkt_user):`
- [apps/market/tests/test_clock.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_clock.py:20): `token = RefreshToken.for_user(mkt_user)`
- [apps/market/tests/test_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_prices.py:16): `def mkt_user(db):`
- [apps/market/tests/test_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_prices.py:23): `def mkt_client(mkt_user):`
- [apps/market/tests/test_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_prices.py:25): `token = RefreshToken.for_user(mkt_user)`
- [apps/market/tests/test_quote.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_quote.py:16): `def mkt_user(db):`
- [apps/market/tests/test_quote.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_quote.py:23): `def mkt_client(mkt_user):`
- [apps/market/tests/test_quote.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_quote.py:25): `token = RefreshToken.for_user(mkt_user)`

## `mkt_client`

- Kind: `function`
- Defined: [apps/market/tests/test_clock.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_clock.py:18)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `mkt_user`
- Decorators: `pytest.fixture`

### Static Usages

- [apps/market/tests/test_clock.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_clock.py:28): `def test_market_clock_returns_shape(mock_trading_client, mock_config, mkt_client):`
- [apps/market/tests/test_clock.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_clock.py:50): `resp = mkt_client.get("/api/market/clock/")`
- [apps/market/tests/test_clock.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_clock.py:61): `def test_market_clock_503_without_credentials(mock_config, mkt_client):`
- [apps/market/tests/test_clock.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_clock.py:63): `resp = mkt_client.get("/api/market/clock/")`
- [apps/market/tests/test_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_prices.py:23): `def mkt_client(mkt_user):`
- [apps/market/tests/test_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_prices.py:31): `def test_prices_returns_local_live_history(mkt_client):`
- [apps/market/tests/test_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_prices.py:41): `resp = mkt_client.get("/api/tickers/PXLOCAL/prices/")`
- [apps/market/tests/test_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_prices.py:49): `def test_prices_fetches_alpaca_history_when_no_live_rows(mock_fetch, mkt_client):`
- [apps/market/tests/test_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_prices.py:78): `resp = mkt_client.get("/api/tickers/PXEMPTY/prices/")`
- [apps/market/tests/test_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_prices.py:89): `def test_prices_ignores_seed_data_and_fetches_real_history(mock_fetch, mkt_client):`
- [apps/market/tests/test_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_prices.py:106): `resp = mkt_client.get("/api/tickers/PXSEED/prices/")`
- [apps/market/tests/test_quote.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_quote.py:23): `def mkt_client(mkt_user):`
- [apps/market/tests/test_quote.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_quote.py:31): `def test_quote_returns_latest_price(mkt_client):`
- [apps/market/tests/test_quote.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_quote.py:34): `resp = mkt_client.get("/api/tickers/TSLA/quote/")`
- [apps/market/tests/test_quote.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_quote.py:40): `def test_quote_404_when_no_data(mkt_client):`
- [apps/market/tests/test_quote.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_quote.py:42): `resp = mkt_client.get("/api/tickers/NONE/quote/")`
- [apps/market/tests/test_quote.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_quote.py:47): `def test_quote_returns_most_recent(mkt_client):`
- [apps/market/tests/test_quote.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_quote.py:53): `resp = mkt_client.get("/api/tickers/GOOG/quote/")`
- [apps/market/tests/test_quote.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_quote.py:58): `def test_quote_prefers_live_source_over_seed(mkt_client):`
- [apps/market/tests/test_quote.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_quote.py:73): `resp = mkt_client.get("/api/tickers/NVDA/quote/")`
- ... 21 shown references truncated to first 20 matches

## `test_market_clock_returns_shape`

- Kind: `function`
- Defined: [apps/market/tests/test_clock.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_clock.py:28)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `mock_trading_client, mock_config, mkt_client`
- Decorators: `pytest.mark.django_db, patch('apps.market.views.config'), patch('alpaca.trading.client.TradingClient')`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_market_clock_503_without_credentials`

- Kind: `function`
- Defined: [apps/market/tests/test_clock.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_clock.py:61)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `mock_config, mkt_client`
- Decorators: `pytest.mark.django_db, patch('apps.market.views.config')`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_purge_seed_prices_dry_run_does_not_delete`

- Kind: `function`
- Defined: [apps/market/tests/test_commands.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_commands.py:10)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_purge_seed_prices_deletes_only_seed_rows`

- Kind: `function`
- Defined: [apps/market/tests/test_commands.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_commands.py:24)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `market_communicator`

- Kind: `function`
- Defined: [apps/market/tests/test_consumer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_consumer.py:7)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `path`

### Static Usages

- [apps/market/tests/test_consumer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_consumer.py:18): `communicator = market_communicator("/ws/market/AAPL/")`
- [apps/market/tests/test_consumer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_consumer.py:39): `communicator = market_communicator("/ws/market/TSLA/")`

## `test_consumer_connects_and_receives_message`

- Kind: `function`
- Defined: [apps/market/tests/test_consumer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_consumer.py:17)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``
- Decorators: `pytest.mark.asyncio, pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_consumer_disconnects_cleanly`

- Kind: `function`
- Defined: [apps/market/tests/test_consumer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_consumer.py:38)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``
- Decorators: `pytest.mark.asyncio, pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_sma_5_period_known_values`

- Kind: `function`
- Defined: [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:16)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_sma_3_period`

- Kind: `function`
- Defined: [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:21)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_sma_insufficient_data_returns_none`

- Kind: `function`
- Defined: [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:26)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_ema_known_values`

- Kind: `function`
- Defined: [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:33)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_ema_insufficient_data_returns_none`

- Kind: `function`
- Defined: [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:40)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_ema_smoothing_factor`

- Kind: `function`
- Defined: [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:45)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_rsi_all_gains_returns_100`

- Kind: `function`
- Defined: [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:55)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_rsi_all_losses_returns_0`

- Kind: `function`
- Defined: [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:61)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_rsi_insufficient_data_returns_none`

- Kind: `function`
- Defined: [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:67)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_rsi_mixed_known_range`

- Kind: `function`
- Defined: [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:72)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_bollinger_bands_returns_upper_middle_lower`

- Kind: `function`
- Defined: [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:83)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_bollinger_bands_insufficient_data`

- Kind: `function`
- Defined: [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:93)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_macd_returns_macd_signal_histogram`

- Kind: `function`
- Defined: [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:100)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_macd_insufficient_data`

- Kind: `function`
- Defined: [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:109)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_historical_volatility_known_values`

- Kind: `function`
- Defined: [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:116)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_historical_volatility_constant_prices`

- Kind: `function`
- Defined: [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:125)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_historical_volatility_insufficient_data`

- Kind: `function`
- Defined: [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:131)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_average_true_range_known_values`

- Kind: `function`
- Defined: [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:138)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_average_true_range_insufficient_data`

- Kind: `function`
- Defined: [apps/market/tests/test_indicators.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_indicators.py:150)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `ticker`

- Kind: `function`
- Defined: [apps/market/tests/test_models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_models.py:9)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `db`
- Decorators: `pytest.fixture`
- Endpoint routes: `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`

### Static Usages

- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:37): `def test_admin_stats_returns_counts(admin_client, user, ticker):`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:40): `def test_api_key_auth_with_scope_can_access_scoped_read_endpoint(user, ticker):`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:23): `ticker = Ticker.objects.create(symbol="AAPL", name="Apple")`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:24): `Watchlist.objects.create(user=user, ticker=ticker)`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:26): `ticker=ticker,`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:64): `ticker = Ticker.objects.create(symbol="MSFT", name="Microsoft")`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:65): `Watchlist.objects.create(user=user, ticker=ticker)`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:67): `ticker=ticker,`
- [apps/analytics/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/migrations/0001_initial.py:55): `"ticker",`
- [apps/analytics/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/migrations/0001_initial.py:57): `on_delete=django.db.models.deletion.CASCADE, to="tickers.ticker"`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:15): `ticker = models.ForeignKey(Ticker, on_delete=models.CASCADE)`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:35): `return f"backtest:{self.user.email}:{self.ticker.symbol}:{self.created_at:%Y%m%d}"`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:22): `ticker_symbol = serializers.CharField(source="ticker.symbol", read_only=True)`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:31): `"""Largest changes in `normalized_index` per ticker over the window."""`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:40): `.select_related("ticker")`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:58): `"ticker": latest.ticker.symbol,`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:78): `.select_related("ticker")`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:86): `"ticker": s.ticker.symbol,`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:126): `ticker = Ticker.objects.get(symbol=symbol.upper())`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:128): `raise ValueError(f"Unknown ticker: {symbol}")`
- ... 21 shown references truncated to first 20 matches

## `test_price_snapshot_has_ohlc_fields`

- Kind: `function`
- Defined: [apps/market/tests/test_models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_models.py:14)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_price_snapshot_ohlc_fields_nullable`

- Kind: `function`
- Defined: [apps/market/tests/test_models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_models.py:32)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_price_snapshot_backward_compatible`

- Kind: `function`
- Defined: [apps/market/tests/test_models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_models.py:46)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `mkt_user`

- Kind: `function`
- Defined: [apps/market/tests/test_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_prices.py:16)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `db`
- Decorators: `pytest.fixture`

### Static Usages

- [apps/market/tests/test_clock.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_clock.py:11): `def mkt_user(db):`
- [apps/market/tests/test_clock.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_clock.py:18): `def mkt_client(mkt_user):`
- [apps/market/tests/test_clock.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_clock.py:20): `token = RefreshToken.for_user(mkt_user)`
- [apps/market/tests/test_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_prices.py:23): `def mkt_client(mkt_user):`
- [apps/market/tests/test_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_prices.py:25): `token = RefreshToken.for_user(mkt_user)`
- [apps/market/tests/test_quote.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_quote.py:16): `def mkt_user(db):`
- [apps/market/tests/test_quote.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_quote.py:23): `def mkt_client(mkt_user):`
- [apps/market/tests/test_quote.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_quote.py:25): `token = RefreshToken.for_user(mkt_user)`

## `mkt_client`

- Kind: `function`
- Defined: [apps/market/tests/test_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_prices.py:23)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `mkt_user`
- Decorators: `pytest.fixture`

### Static Usages

- [apps/market/tests/test_clock.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_clock.py:18): `def mkt_client(mkt_user):`
- [apps/market/tests/test_clock.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_clock.py:28): `def test_market_clock_returns_shape(mock_trading_client, mock_config, mkt_client):`
- [apps/market/tests/test_clock.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_clock.py:50): `resp = mkt_client.get("/api/market/clock/")`
- [apps/market/tests/test_clock.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_clock.py:61): `def test_market_clock_503_without_credentials(mock_config, mkt_client):`
- [apps/market/tests/test_clock.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_clock.py:63): `resp = mkt_client.get("/api/market/clock/")`
- [apps/market/tests/test_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_prices.py:31): `def test_prices_returns_local_live_history(mkt_client):`
- [apps/market/tests/test_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_prices.py:41): `resp = mkt_client.get("/api/tickers/PXLOCAL/prices/")`
- [apps/market/tests/test_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_prices.py:49): `def test_prices_fetches_alpaca_history_when_no_live_rows(mock_fetch, mkt_client):`
- [apps/market/tests/test_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_prices.py:78): `resp = mkt_client.get("/api/tickers/PXEMPTY/prices/")`
- [apps/market/tests/test_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_prices.py:89): `def test_prices_ignores_seed_data_and_fetches_real_history(mock_fetch, mkt_client):`
- [apps/market/tests/test_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_prices.py:106): `resp = mkt_client.get("/api/tickers/PXSEED/prices/")`
- [apps/market/tests/test_quote.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_quote.py:23): `def mkt_client(mkt_user):`
- [apps/market/tests/test_quote.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_quote.py:31): `def test_quote_returns_latest_price(mkt_client):`
- [apps/market/tests/test_quote.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_quote.py:34): `resp = mkt_client.get("/api/tickers/TSLA/quote/")`
- [apps/market/tests/test_quote.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_quote.py:40): `def test_quote_404_when_no_data(mkt_client):`
- [apps/market/tests/test_quote.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_quote.py:42): `resp = mkt_client.get("/api/tickers/NONE/quote/")`
- [apps/market/tests/test_quote.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_quote.py:47): `def test_quote_returns_most_recent(mkt_client):`
- [apps/market/tests/test_quote.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_quote.py:53): `resp = mkt_client.get("/api/tickers/GOOG/quote/")`
- [apps/market/tests/test_quote.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_quote.py:58): `def test_quote_prefers_live_source_over_seed(mkt_client):`
- [apps/market/tests/test_quote.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_quote.py:73): `resp = mkt_client.get("/api/tickers/NVDA/quote/")`
- ... 21 shown references truncated to first 20 matches

## `test_prices_returns_local_live_history`

- Kind: `function`
- Defined: [apps/market/tests/test_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_prices.py:31)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `mkt_client`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_prices_fetches_alpaca_history_when_no_live_rows`

- Kind: `function`
- Defined: [apps/market/tests/test_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_prices.py:49)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `mock_fetch, mkt_client`
- Decorators: `pytest.mark.django_db, patch('apps.market.views._fetch_and_store_recent_bars')`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_prices_ignores_seed_data_and_fetches_real_history`

- Kind: `function`
- Defined: [apps/market/tests/test_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_prices.py:89)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `mock_fetch, mkt_client`
- Decorators: `pytest.mark.django_db, patch('apps.market.views._fetch_and_store_recent_bars')`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `mkt_user`

- Kind: `function`
- Defined: [apps/market/tests/test_quote.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_quote.py:16)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `db`
- Decorators: `pytest.fixture`

### Static Usages

- [apps/market/tests/test_clock.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_clock.py:11): `def mkt_user(db):`
- [apps/market/tests/test_clock.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_clock.py:18): `def mkt_client(mkt_user):`
- [apps/market/tests/test_clock.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_clock.py:20): `token = RefreshToken.for_user(mkt_user)`
- [apps/market/tests/test_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_prices.py:16): `def mkt_user(db):`
- [apps/market/tests/test_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_prices.py:23): `def mkt_client(mkt_user):`
- [apps/market/tests/test_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_prices.py:25): `token = RefreshToken.for_user(mkt_user)`
- [apps/market/tests/test_quote.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_quote.py:23): `def mkt_client(mkt_user):`
- [apps/market/tests/test_quote.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_quote.py:25): `token = RefreshToken.for_user(mkt_user)`

## `mkt_client`

- Kind: `function`
- Defined: [apps/market/tests/test_quote.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_quote.py:23)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `mkt_user`
- Decorators: `pytest.fixture`

### Static Usages

- [apps/market/tests/test_clock.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_clock.py:18): `def mkt_client(mkt_user):`
- [apps/market/tests/test_clock.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_clock.py:28): `def test_market_clock_returns_shape(mock_trading_client, mock_config, mkt_client):`
- [apps/market/tests/test_clock.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_clock.py:50): `resp = mkt_client.get("/api/market/clock/")`
- [apps/market/tests/test_clock.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_clock.py:61): `def test_market_clock_503_without_credentials(mock_config, mkt_client):`
- [apps/market/tests/test_clock.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_clock.py:63): `resp = mkt_client.get("/api/market/clock/")`
- [apps/market/tests/test_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_prices.py:23): `def mkt_client(mkt_user):`
- [apps/market/tests/test_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_prices.py:31): `def test_prices_returns_local_live_history(mkt_client):`
- [apps/market/tests/test_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_prices.py:41): `resp = mkt_client.get("/api/tickers/PXLOCAL/prices/")`
- [apps/market/tests/test_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_prices.py:49): `def test_prices_fetches_alpaca_history_when_no_live_rows(mock_fetch, mkt_client):`
- [apps/market/tests/test_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_prices.py:78): `resp = mkt_client.get("/api/tickers/PXEMPTY/prices/")`
- [apps/market/tests/test_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_prices.py:89): `def test_prices_ignores_seed_data_and_fetches_real_history(mock_fetch, mkt_client):`
- [apps/market/tests/test_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_prices.py:106): `resp = mkt_client.get("/api/tickers/PXSEED/prices/")`
- [apps/market/tests/test_quote.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_quote.py:31): `def test_quote_returns_latest_price(mkt_client):`
- [apps/market/tests/test_quote.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_quote.py:34): `resp = mkt_client.get("/api/tickers/TSLA/quote/")`
- [apps/market/tests/test_quote.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_quote.py:40): `def test_quote_404_when_no_data(mkt_client):`
- [apps/market/tests/test_quote.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_quote.py:42): `resp = mkt_client.get("/api/tickers/NONE/quote/")`
- [apps/market/tests/test_quote.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_quote.py:47): `def test_quote_returns_most_recent(mkt_client):`
- [apps/market/tests/test_quote.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_quote.py:53): `resp = mkt_client.get("/api/tickers/GOOG/quote/")`
- [apps/market/tests/test_quote.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_quote.py:58): `def test_quote_prefers_live_source_over_seed(mkt_client):`
- [apps/market/tests/test_quote.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_quote.py:73): `resp = mkt_client.get("/api/tickers/NVDA/quote/")`
- ... 21 shown references truncated to first 20 matches

## `test_quote_returns_latest_price`

- Kind: `function`
- Defined: [apps/market/tests/test_quote.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_quote.py:31)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `mkt_client`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_quote_404_when_no_data`

- Kind: `function`
- Defined: [apps/market/tests/test_quote.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_quote.py:40)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `mkt_client`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_quote_returns_most_recent`

- Kind: `function`
- Defined: [apps/market/tests/test_quote.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_quote.py:47)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `mkt_client`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_quote_prefers_live_source_over_seed`

- Kind: `function`
- Defined: [apps/market/tests/test_quote.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_quote.py:58)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `mkt_client`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_quote_fetches_from_alpaca_when_no_local_live_data`

- Kind: `function`
- Defined: [apps/market/tests/test_quote.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_quote.py:80)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `mock_fetch, mkt_client`
- Decorators: `pytest.mark.django_db, patch('apps.market.views._fetch_and_store_latest_bar')`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_quote_refreshes_stale_live_data`

- Kind: `function`
- Defined: [apps/market/tests/test_quote.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_quote.py:102)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `mock_fetch, mkt_client`
- Decorators: `pytest.mark.django_db, patch('apps.market.views._fetch_and_store_latest_bar')`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_quote_keeps_recent_live_data_without_refresh`

- Kind: `function`
- Defined: [apps/market/tests/test_quote.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_quote.py:135)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `mock_fetch, mkt_client`
- Decorators: `pytest.mark.django_db, patch('apps.market.views._fetch_and_store_latest_bar')`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `ticker`

- Kind: `function`
- Defined: [apps/market/tests/test_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_stream.py:14)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `db`
- Decorators: `pytest.fixture`
- Endpoint routes: `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`

### Static Usages

- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:37): `def test_admin_stats_returns_counts(admin_client, user, ticker):`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:40): `def test_api_key_auth_with_scope_can_access_scoped_read_endpoint(user, ticker):`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:23): `ticker = Ticker.objects.create(symbol="AAPL", name="Apple")`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:24): `Watchlist.objects.create(user=user, ticker=ticker)`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:26): `ticker=ticker,`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:64): `ticker = Ticker.objects.create(symbol="MSFT", name="Microsoft")`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:65): `Watchlist.objects.create(user=user, ticker=ticker)`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:67): `ticker=ticker,`
- [apps/analytics/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/migrations/0001_initial.py:55): `"ticker",`
- [apps/analytics/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/migrations/0001_initial.py:57): `on_delete=django.db.models.deletion.CASCADE, to="tickers.ticker"`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:15): `ticker = models.ForeignKey(Ticker, on_delete=models.CASCADE)`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:35): `return f"backtest:{self.user.email}:{self.ticker.symbol}:{self.created_at:%Y%m%d}"`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:22): `ticker_symbol = serializers.CharField(source="ticker.symbol", read_only=True)`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:31): `"""Largest changes in `normalized_index` per ticker over the window."""`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:40): `.select_related("ticker")`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:58): `"ticker": latest.ticker.symbol,`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:78): `.select_related("ticker")`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:86): `"ticker": s.ticker.symbol,`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:126): `ticker = Ticker.objects.get(symbol=symbol.upper())`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:128): `raise ValueError(f"Unknown ticker: {symbol}")`
- ... 21 shown references truncated to first 20 matches

## `test_handle_bar_stores_price_snapshot`

- Kind: `function`
- Defined: [apps/market/tests/test_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_stream.py:20)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `mock_push, ticker`
- Decorators: `pytest.mark.django_db, patch('apps.market.alpaca_stream.push_market_update')`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_handle_bar_ignores_untracked_ticker`

- Kind: `function`
- Defined: [apps/market/tests/test_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_stream.py:42)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_get_symbols_returns_tracked_tickers`

- Kind: `function`
- Defined: [apps/market/tests/test_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_stream.py:56)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_handle_bar_stores_ohlc_fields`

- Kind: `function`
- Defined: [apps/market/tests/test_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_stream.py:66)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `mock_push, ticker`
- Decorators: `pytest.mark.django_db, patch('apps.market.alpaca_stream.push_market_update')`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_handle_bar_pushes_ohlc_in_websocket`

- Kind: `function`
- Defined: [apps/market/tests/test_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_stream.py:88)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `mock_push, ticker`
- Decorators: `pytest.mark.django_db, patch('apps.market.alpaca_stream.push_market_update')`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `push_market_update`

- Kind: `function`
- Defined: [apps/market/utils.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/utils.py:9)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker_symbol, data`
- Docstring: Push a market update to all WebSocket clients subscribed to this ticker.

### Static Usages

- [apps/market/alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/alpaca_stream.py:12): `from apps.market.utils import push_market_update`
- [apps/market/alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/alpaca_stream.py:166): `await sync_to_async(push_market_update, thread_sensitive=False)(symbol, payload)`
- [apps/market/alpaca_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/alpaca_stream.py:193): `await sync_to_async(push_market_update)(`
- [apps/market/tests/test_alpaca_logic.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_alpaca_logic.py:11): `@patch("apps.market.alpaca_stream.push_market_update")`
- [apps/market/tests/test_alpaca_logic.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_alpaca_logic.py:69): `@patch("apps.market.alpaca_stream.push_market_update")`
- [apps/market/tests/test_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_stream.py:19): `@patch("apps.market.alpaca_stream.push_market_update")`
- [apps/market/tests/test_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_stream.py:65): `@patch("apps.market.alpaca_stream.push_market_update")`
- [apps/market/tests/test_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_stream.py:87): `@patch("apps.market.alpaca_stream.push_market_update")`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:25): `from apps.market.utils import push_market_update`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:269): `push_market_update(`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:17): `@patch("apps.market.utils.push_market_update")`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:52): `@patch("apps.market.utils.push_market_update")`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:93): `@patch("apps.market.utils.push_market_update")`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:124): `@patch("apps.market.utils.push_market_update")`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:147): `@patch("apps.market.utils.push_market_update")`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:190): `@patch("apps.market.utils.push_market_update")`

## `_fetch_and_store_latest_bar`

- Kind: `function`
- Defined: [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:23)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `symbol`

### Static Usages

- [apps/market/tests/test_quote.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_quote.py:79): `@patch("apps.market.views._fetch_and_store_latest_bar")`
- [apps/market/tests/test_quote.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_quote.py:101): `@patch("apps.market.views._fetch_and_store_latest_bar")`
- [apps/market/tests/test_quote.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_quote.py:134): `@patch("apps.market.views._fetch_and_store_latest_bar")`
- [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:179): `fresh_snap = _fetch_and_store_latest_bar(symbol)`

## `_fetch_and_store_recent_bars`

- Kind: `function`
- Defined: [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:56)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `symbol, limit`

### Static Usages

- [apps/market/tests/test_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_prices.py:48): `@patch("apps.market.views._fetch_and_store_recent_bars")`
- [apps/market/tests/test_prices.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/tests/test_prices.py:88): `@patch("apps.market.views._fetch_and_store_recent_bars")`
- [apps/market/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/views.py:120): `_fetch_and_store_recent_bars(symbol)`

## `run_pipeline_for_ticker`

- Kind: `function`
- Defined: [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:14)
- Use case: Orchestration/runner function.
- Signature args: `symbol`
- Docstring: Full pipeline for one ticker: 1. Fetch posts (Reddit + StockTwits + news feeds) 2. Clean + filter low-quality 3. Store new posts (deduplicate) 4. Batch score unscored posts with FinBERT 5. Compute signal snapshot with advanced aggregation 6. Generate alerts if triggered 7. Push enriched update via WebSocket

### Static Usages

- [apps/pipeline/tasks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tasks.py:15): `from apps.pipeline.pipeline import run_pipeline_for_ticker`
- [apps/pipeline/tasks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tasks.py:28): `run_pipeline_for_ticker(symbol)`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:6): `from apps.pipeline.pipeline import run_pipeline_for_ticker`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:43): `run_pipeline_for_ticker("MSFT")`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:86): `run_pipeline_for_ticker("MSFT")`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:87): `run_pipeline_for_ticker("MSFT")`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:117): `run_pipeline_for_ticker("MSFT")`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:118): `run_pipeline_for_ticker("MSFT")`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:140): `run_pipeline_for_ticker("MSFT")`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:179): `run_pipeline_for_ticker("MSFT")`
- [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:219): `run_pipeline_for_ticker("MSFT")`
- [apps/pipeline/tests/test_tasks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_tasks.py:18): `@patch("apps.pipeline.pipeline.run_pipeline_for_ticker")`
- [apps/pipeline/tests/test_tasks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_tasks.py:29): `@patch("apps.pipeline.pipeline.run_pipeline_for_ticker")`
- [apps/social/news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/news_stream.py:55): `from apps.pipeline.pipeline import run_pipeline_for_ticker`
- [apps/social/news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/news_stream.py:98): `await sync_to_async(run_pipeline_for_ticker)(symbol)`
- [apps/social/tests/test_news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_news_stream.py:14): `@patch("apps.pipeline.pipeline.run_pipeline_for_ticker")`
- [apps/social/tests/test_news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_news_stream.py:35): `@patch("apps.pipeline.pipeline.run_pipeline_for_ticker")`
- [apps/social/tests/test_news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_news_stream.py:67): `@patch("apps.pipeline.pipeline.run_pipeline_for_ticker")`
- [scripts/adhoc/fetch_probe.py](/home/super_user_zakaria/Dev/pfa/backend/scripts/adhoc/fetch_probe.py:2): `from apps.pipeline.pipeline import run_pipeline_for_ticker`
- [scripts/adhoc/fetch_probe.py](/home/super_user_zakaria/Dev/pfa/backend/scripts/adhoc/fetch_probe.py:7): `run_pipeline_for_ticker(ticker.symbol)`
- ... 21 shown references truncated to first 20 matches

## `run_pipeline`

- Kind: `function`
- Defined: [apps/pipeline/tasks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tasks.py:13)
- Use case: Celery/background task or helper used by asynchronous processing.
- Signature args: ``
- Decorators: `shared_task(name='pipeline.run_pipeline')`
- Docstring: Celery task: run fallback ingestion for all tracked tickers.

### Static Usages

- [apps/pipeline/management/commands/setup_schedule.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/management/commands/setup_schedule.py:17): `"task": "pipeline.run_pipeline",`
- [apps/pipeline/tasks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tasks.py:8): `PIPELINE_LOCK_KEY = "pipeline.run_pipeline.lock"`
- [apps/pipeline/tasks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tasks.py:12): `@shared_task(name="pipeline.run_pipeline")`
- [apps/pipeline/tests/test_beat_schedule.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_beat_schedule.py:17): `assert entry["task"] == "pipeline.run_pipeline"`
- [apps/pipeline/tests/test_tasks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_tasks.py:6): `from apps.pipeline.tasks import PIPELINE_LOCK_KEY, run_pipeline`
- [apps/pipeline/tests/test_tasks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_tasks.py:23): `run_pipeline()`
- [apps/pipeline/tests/test_tasks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_tasks.py:33): `run_pipeline()`
- [config/settings/base.py](/home/super_user_zakaria/Dev/pfa/backend/config/settings/base.py:121): `"task": "pipeline.run_pipeline",`

## `test_beat_schedule_defined`

- Kind: `function`
- Defined: [apps/pipeline/tests/test_beat_schedule.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_beat_schedule.py:8)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``
- Docstring: Beat schedule must be declared so periodic tasks run in production.

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_beat_schedule_runs_pipeline`

- Kind: `function`
- Defined: [apps/pipeline/tests/test_beat_schedule.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_beat_schedule.py:14)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``
- Docstring: Pipeline fallback ingestion should not overlap normal runtime.

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_beat_schedule_evaluates_accuracy_hourly`

- Kind: `function`
- Defined: [apps/pipeline/tests/test_beat_schedule.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_beat_schedule.py:22)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_beat_schedule_computes_mood_hourly`

- Kind: `function`
- Defined: [apps/pipeline/tests/test_beat_schedule.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_beat_schedule.py:28)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `ticker`

- Kind: `function`
- Defined: [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:12)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `db`
- Decorators: `pytest.fixture`
- Endpoint routes: `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`

### Static Usages

- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:37): `def test_admin_stats_returns_counts(admin_client, user, ticker):`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:40): `def test_api_key_auth_with_scope_can_access_scoped_read_endpoint(user, ticker):`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:23): `ticker = Ticker.objects.create(symbol="AAPL", name="Apple")`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:24): `Watchlist.objects.create(user=user, ticker=ticker)`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:26): `ticker=ticker,`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:64): `ticker = Ticker.objects.create(symbol="MSFT", name="Microsoft")`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:65): `Watchlist.objects.create(user=user, ticker=ticker)`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:67): `ticker=ticker,`
- [apps/analytics/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/migrations/0001_initial.py:55): `"ticker",`
- [apps/analytics/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/migrations/0001_initial.py:57): `on_delete=django.db.models.deletion.CASCADE, to="tickers.ticker"`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:15): `ticker = models.ForeignKey(Ticker, on_delete=models.CASCADE)`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:35): `return f"backtest:{self.user.email}:{self.ticker.symbol}:{self.created_at:%Y%m%d}"`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:22): `ticker_symbol = serializers.CharField(source="ticker.symbol", read_only=True)`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:31): `"""Largest changes in `normalized_index` per ticker over the window."""`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:40): `.select_related("ticker")`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:58): `"ticker": latest.ticker.symbol,`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:78): `.select_related("ticker")`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:86): `"ticker": s.ticker.symbol,`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:126): `ticker = Ticker.objects.get(symbol=symbol.upper())`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:128): `raise ValueError(f"Unknown ticker: {symbol}")`
- ... 21 shown references truncated to first 20 matches

## `test_pipeline_stores_new_posts`

- Kind: `function`
- Defined: [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:24)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `MockReddit, MockStockTwits, MockAlpaca, MockYahoo, MockGoogle, MockScorer, mock_push, ticker`
- Decorators: `pytest.mark.django_db, patch('apps.market.utils.push_market_update'), patch('apps.pipeline.pipeline.SentimentScorer'), patch('apps.pipeline.pipeline.GoogleNewsFetcher'), patch('apps.pipeline.pipeline.YahooNewsFetcher'), patch('apps.pipeline.pipeline.AlpacaNewsFetcher'), patch('apps.pipeline.pipeline.StockTwitsFetcher'), patch('apps.pipeline.pipeline.RedditFetcher')`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_pipeline_stores_stocktwits_posts`

- Kind: `function`
- Defined: [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:59)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `MockReddit, MockStockTwits, MockAlpaca, MockYahoo, MockGoogle, MockScorer, mock_push, ticker`
- Decorators: `pytest.mark.django_db, patch('apps.market.utils.push_market_update'), patch('apps.pipeline.pipeline.SentimentScorer'), patch('apps.pipeline.pipeline.GoogleNewsFetcher'), patch('apps.pipeline.pipeline.YahooNewsFetcher'), patch('apps.pipeline.pipeline.AlpacaNewsFetcher'), patch('apps.pipeline.pipeline.StockTwitsFetcher'), patch('apps.pipeline.pipeline.RedditFetcher')`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_pipeline_deduplicates_posts`

- Kind: `function`
- Defined: [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:100)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `MockReddit, MockStockTwits, MockAlpaca, MockYahoo, MockGoogle, MockScorer, mock_push, ticker`
- Decorators: `pytest.mark.django_db, patch('apps.market.utils.push_market_update'), patch('apps.pipeline.pipeline.SentimentScorer'), patch('apps.pipeline.pipeline.GoogleNewsFetcher'), patch('apps.pipeline.pipeline.YahooNewsFetcher'), patch('apps.pipeline.pipeline.AlpacaNewsFetcher'), patch('apps.pipeline.pipeline.StockTwitsFetcher'), patch('apps.pipeline.pipeline.RedditFetcher')`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_pipeline_continues_when_fetcher_fails`

- Kind: `function`
- Defined: [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:131)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `MockReddit, MockStockTwits, MockAlpaca, MockYahoo, MockGoogle, MockScorer, mock_push, ticker`
- Decorators: `pytest.mark.django_db, patch('apps.market.utils.push_market_update'), patch('apps.pipeline.pipeline.SentimentScorer'), patch('apps.pipeline.pipeline.GoogleNewsFetcher'), patch('apps.pipeline.pipeline.YahooNewsFetcher'), patch('apps.pipeline.pipeline.AlpacaNewsFetcher'), patch('apps.pipeline.pipeline.StockTwitsFetcher'), patch('apps.pipeline.pipeline.RedditFetcher')`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_pipeline_stores_individual_probabilities`

- Kind: `function`
- Defined: [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:154)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `MockReddit, MockStockTwits, MockAlpaca, MockYahoo, MockGoogle, MockScorer, mock_push, ticker`
- Decorators: `pytest.mark.django_db, patch('apps.market.utils.push_market_update'), patch('apps.pipeline.pipeline.SentimentScorer'), patch('apps.pipeline.pipeline.GoogleNewsFetcher'), patch('apps.pipeline.pipeline.YahooNewsFetcher'), patch('apps.pipeline.pipeline.AlpacaNewsFetcher'), patch('apps.pipeline.pipeline.StockTwitsFetcher'), patch('apps.pipeline.pipeline.RedditFetcher')`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_pipeline_uses_batch_scoring`

- Kind: `function`
- Defined: [apps/pipeline/tests/test_pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_pipeline.py:197)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `MockReddit, MockStockTwits, MockAlpaca, MockYahoo, MockGoogle, MockScorer, mock_push, ticker`
- Decorators: `pytest.mark.django_db, patch('apps.market.utils.push_market_update'), patch('apps.pipeline.pipeline.SentimentScorer'), patch('apps.pipeline.pipeline.GoogleNewsFetcher'), patch('apps.pipeline.pipeline.YahooNewsFetcher'), patch('apps.pipeline.pipeline.AlpacaNewsFetcher'), patch('apps.pipeline.pipeline.StockTwitsFetcher'), patch('apps.pipeline.pipeline.RedditFetcher')`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `clear_pipeline_lock`

- Kind: `function`
- Defined: [apps/pipeline/tests/test_tasks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_tasks.py:11)
- Use case: Celery/background task or helper used by asynchronous processing.
- Signature args: ``
- Decorators: `pytest.fixture(autouse=True)`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_run_pipeline_skips_when_lock_exists`

- Kind: `function`
- Defined: [apps/pipeline/tests/test_tasks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_tasks.py:19)
- Use case: Celery/background task or helper used by asynchronous processing.
- Signature args: `mock_run_for_ticker`
- Decorators: `pytest.mark.django_db, patch('apps.pipeline.pipeline.run_pipeline_for_ticker')`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_run_pipeline_releases_lock_after_processing`

- Kind: `function`
- Defined: [apps/pipeline/tests/test_tasks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/tests/test_tasks.py:30)
- Use case: Celery/background task or helper used by asynchronous processing.
- Signature args: `mock_run_for_ticker`
- Decorators: `pytest.mark.django_db, patch('apps.pipeline.pipeline.run_pipeline_for_ticker')`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_summary_returns_correct_shape`

- Kind: `function`
- Defined: [apps/portfolio/tests/test_summary.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_summary.py:10)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `auth_client, seeded_portfolio`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_summary_cash_only_no_positions`

- Kind: `function`
- Defined: [apps/portfolio/tests/test_summary.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_summary.py:19)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `auth_client, seeded_portfolio`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_summary_with_position_and_price`

- Kind: `function`
- Defined: [apps/portfolio/tests/test_summary.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_summary.py:29)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `auth_client, user, seeded_portfolio, ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_trades_list_empty`

- Kind: `function`
- Defined: [apps/portfolio/tests/test_summary.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_summary.py:44)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `auth_client, seeded_portfolio`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_trades_list_returns_trades`

- Kind: `function`
- Defined: [apps/portfolio/tests/test_summary.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_summary.py:51)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `auth_client, user, seeded_portfolio, ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `user`

- Kind: `function`
- Defined: [apps/portfolio/tests/test_trading.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_trading.py:15)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `db`
- Decorators: `pytest.fixture`

### Static Usages

- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:21): `user = super().save_user(request, sociallogin, form)`
- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:22): `user.role = "user"`
- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:23): `user.save(update_fields=["role"])`
- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:27): `Portfolio.objects.get_or_create(user=user, defaults={"cash": Decimal("100000.00")})`
- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:28): `return user`
- [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:24): `.select_related("user")`
- [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:36): `return (api_key.user, api_key)`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:26): `('is_superuser', models.BooleanField(default=False, help_text='Designates that this user has all permissions without explicitly assigning them.', verbose_name='superuser status')),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:27): `('username', models.CharField(error_messages={'unique': 'A user with that username already exists.'}, help_text='Required. 150 characters or fewer. Letters, digits and @/./+/-/_ only.', max_length=150, unique=True, valid`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:30): `('is_staff', models.BooleanField(default=False, help_text='Designates whether the user can log into this admin site.', verbose_name='staff status')),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:31): `('is_active', models.BooleanField(default=True, help_text='Designates whether this user should be treated as active. Unselect this instead of deleting accounts.', verbose_name='active')),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:34): `('role', models.CharField(choices=[('user', 'User'), ('admin', 'Admin')], default='user', max_length=20)),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:36): `('groups', models.ManyToManyField(blank=True, help_text='The groups this user belongs to. A user will get all permissions granted to each of their groups.', related_name='user_set', related_query_name='user', to='auth.gr`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:37): `('user_permissions', models.ManyToManyField(blank=True, help_text='Specific permissions for this user.', related_name='user_set', related_query_name='user', to='auth.permission', verbose_name='user permissions')),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:40): `'verbose_name': 'user',`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:59): `('user', models.ForeignKey(on_delete=django.db.models.deletion.CASCADE, related_name='api_keys', to=settings.AUTH_USER_MODEL)),`
- [apps/accounts/migrations/0002_alter_customuser_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0002_alter_customuser_role.py:17): `choices=[("user", "User"), ("analyst", "Analyst"), ("admin", "Admin")],`
- [apps/accounts/migrations/0002_alter_customuser_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0002_alter_customuser_role.py:18): `default="user",`
- [apps/accounts/migrations/0003_userpreference.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0003_userpreference.py:45): `"user",`
- [apps/accounts/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/models.py:9): `choices=[("user", "User"), ("analyst", "Analyst"), ("admin", "Admin")],`
- ... 21 shown references truncated to first 20 matches

## `auth_client`

- Kind: `function`
- Defined: [apps/portfolio/tests/test_trading.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_trading.py:22)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `user`
- Decorators: `pytest.fixture`

### Static Usages

- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:31): `def test_admin_stats_requires_admin(auth_client):`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:32): `resp = auth_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:7): `def test_create_api_key_returns_raw_key_once(auth_client):`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:8): `resp = auth_client.post("/api/auth/api-keys/", {`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:22): `def test_list_and_revoke_api_key(auth_client):`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:23): `create_resp = auth_client.post("/api/auth/api-keys/", {`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:30): `list_resp = auth_client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:34): `del_resp = auth_client.delete(f"/api/auth/api-keys/{key_id}/")`
- [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:9): `def test_password_change_url_resolves(self, auth_client):`
- [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:10): `response = auth_client.post("/api/auth/password/change/", {})`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:37): `def test_auth_get_autocreates_default_row(self, auth_client, user):`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:38): `response = auth_client.get(self.URL)`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:49): `def test_patch_updates_fields(self, auth_client, user):`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:51): `response = auth_client.patch(`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:58): `def test_patch_invalid_theme_returns_400(self, auth_client, user):`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:60): `response = auth_client.patch(self.URL, {"theme": "neon"}, format="json")`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:64): `def test_patch_invalid_digest_returns_400(self, auth_client, user):`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:66): `response = auth_client.patch(`
- [apps/accounts/tests/test_user_profile.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_profile.py:8): `def test_get_includes_profile_name_fields(self, auth_client, user):`
- [apps/accounts/tests/test_user_profile.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_profile.py:13): `response = auth_client.get(self.URL)`
- ... 21 shown references truncated to first 20 matches

## `setup`

- Kind: `function`
- Defined: [apps/portfolio/tests/test_trading.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_trading.py:30)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `user, db`
- Decorators: `pytest.fixture`

### Static Usages

- [apps/portfolio/tests/test_trading.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_trading.py:41): `def test_buy_then_sell(self, auth_client, setup, user):`
- [apps/portfolio/tests/test_trading.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_trading.py:55): `def test_insufficient_funds(self, auth_client, setup):`
- [apps/portfolio/tests/test_trading.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_trading.py:60): `def test_sell_more_than_owned(self, auth_client, setup):`
- [apps/portfolio/tests/test_trading.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_trading.py:65): `def test_buy_limit_below_latest_price_does_not_execute(self, auth_client, setup, user):`
- [apps/portfolio/tests/test_trading.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_trading.py:74): `assert not Trade.objects.filter(ticker=setup).exists()`
- [apps/portfolio/tests/test_trading.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_trading.py:76): `def test_buy_limit_at_latest_price_executes(self, auth_client, setup, user):`
- [apps/portfolio/tests/test_trading.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_trading.py:85): `def test_sell_limit_above_latest_price_does_not_execute(self, auth_client, setup, user):`
- [apps/portfolio/tests/test_trading.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_trading.py:97): `assert Position.objects.get(portfolio=portfolio, ticker=setup).quantity == 10`
- [config/asgi.py](/home/super_user_zakaria/Dev/pfa/backend/config/asgi.py:11): `# Import modules that depend on loaded Django apps only after setup.`
- [scripts/adhoc/check_data.py](/home/super_user_zakaria/Dev/pfa/backend/scripts/adhoc/check_data.py:3): `django.setup()`
- [scripts/adhoc/check_model.py](/home/super_user_zakaria/Dev/pfa/backend/scripts/adhoc/check_model.py:3): `django.setup()`
- [scripts/adhoc/check_realtime.py](/home/super_user_zakaria/Dev/pfa/backend/scripts/adhoc/check_realtime.py:3): `django.setup()`
- [scripts/adhoc/run_pipeline_probe.py](/home/super_user_zakaria/Dev/pfa/backend/scripts/adhoc/run_pipeline_probe.py:3): `django.setup()`
- [scripts/adhoc/scratch_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/scripts/adhoc/scratch_backtest.py:4): `django.setup()`
- [seed.py](/home/super_user_zakaria/Dev/pfa/backend/seed.py:8): `django.setup()`
- [seed.py](/home/super_user_zakaria/Dev/pfa/backend/seed.py:186): `"Interesting setup but I need to see volume confirm the breakout.",`

## `user`

- Kind: `function`
- Defined: [apps/portfolio/tests/test_user_portfolio.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_user_portfolio.py:11)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `db`
- Decorators: `pytest.fixture`

### Static Usages

- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:21): `user = super().save_user(request, sociallogin, form)`
- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:22): `user.role = "user"`
- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:23): `user.save(update_fields=["role"])`
- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:27): `Portfolio.objects.get_or_create(user=user, defaults={"cash": Decimal("100000.00")})`
- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:28): `return user`
- [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:24): `.select_related("user")`
- [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:36): `return (api_key.user, api_key)`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:26): `('is_superuser', models.BooleanField(default=False, help_text='Designates that this user has all permissions without explicitly assigning them.', verbose_name='superuser status')),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:27): `('username', models.CharField(error_messages={'unique': 'A user with that username already exists.'}, help_text='Required. 150 characters or fewer. Letters, digits and @/./+/-/_ only.', max_length=150, unique=True, valid`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:30): `('is_staff', models.BooleanField(default=False, help_text='Designates whether the user can log into this admin site.', verbose_name='staff status')),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:31): `('is_active', models.BooleanField(default=True, help_text='Designates whether this user should be treated as active. Unselect this instead of deleting accounts.', verbose_name='active')),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:34): `('role', models.CharField(choices=[('user', 'User'), ('admin', 'Admin')], default='user', max_length=20)),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:36): `('groups', models.ManyToManyField(blank=True, help_text='The groups this user belongs to. A user will get all permissions granted to each of their groups.', related_name='user_set', related_query_name='user', to='auth.gr`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:37): `('user_permissions', models.ManyToManyField(blank=True, help_text='Specific permissions for this user.', related_name='user_set', related_query_name='user', to='auth.permission', verbose_name='user permissions')),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:40): `'verbose_name': 'user',`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:59): `('user', models.ForeignKey(on_delete=django.db.models.deletion.CASCADE, related_name='api_keys', to=settings.AUTH_USER_MODEL)),`
- [apps/accounts/migrations/0002_alter_customuser_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0002_alter_customuser_role.py:17): `choices=[("user", "User"), ("analyst", "Analyst"), ("admin", "Admin")],`
- [apps/accounts/migrations/0002_alter_customuser_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0002_alter_customuser_role.py:18): `default="user",`
- [apps/accounts/migrations/0003_userpreference.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0003_userpreference.py:45): `"user",`
- [apps/accounts/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/models.py:9): `choices=[("user", "User"), ("analyst", "Analyst"), ("admin", "Admin")],`
- ... 21 shown references truncated to first 20 matches

## `auth_client`

- Kind: `function`
- Defined: [apps/portfolio/tests/test_user_portfolio.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_user_portfolio.py:18)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `user`
- Decorators: `pytest.fixture`

### Static Usages

- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:31): `def test_admin_stats_requires_admin(auth_client):`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:32): `resp = auth_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:7): `def test_create_api_key_returns_raw_key_once(auth_client):`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:8): `resp = auth_client.post("/api/auth/api-keys/", {`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:22): `def test_list_and_revoke_api_key(auth_client):`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:23): `create_resp = auth_client.post("/api/auth/api-keys/", {`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:30): `list_resp = auth_client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:34): `del_resp = auth_client.delete(f"/api/auth/api-keys/{key_id}/")`
- [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:9): `def test_password_change_url_resolves(self, auth_client):`
- [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:10): `response = auth_client.post("/api/auth/password/change/", {})`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:37): `def test_auth_get_autocreates_default_row(self, auth_client, user):`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:38): `response = auth_client.get(self.URL)`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:49): `def test_patch_updates_fields(self, auth_client, user):`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:51): `response = auth_client.patch(`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:58): `def test_patch_invalid_theme_returns_400(self, auth_client, user):`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:60): `response = auth_client.patch(self.URL, {"theme": "neon"}, format="json")`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:64): `def test_patch_invalid_digest_returns_400(self, auth_client, user):`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:66): `response = auth_client.patch(`
- [apps/accounts/tests/test_user_profile.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_profile.py:8): `def test_get_includes_profile_name_fields(self, auth_client, user):`
- [apps/accounts/tests/test_user_profile.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_profile.py:13): `response = auth_client.get(self.URL)`
- ... 21 shown references truncated to first 20 matches

## `get_portfolio`

- Kind: `function`
- Defined: [apps/portfolio/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/views.py:17)
- Use case: Getter/helper function used to fetch or derive data.
- Signature args: `user`

### Static Usages

- [apps/portfolio/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/views.py:65): `portfolio = get_portfolio(request.user)`
- [apps/portfolio/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/views.py:228): `portfolio = get_portfolio(request.user)`
- [apps/portfolio/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/views.py:260): `portfolio = get_portfolio(self.request.user)`

## `get_latest_price`

- Kind: `function`
- Defined: [apps/portfolio/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/views.py:24)
- Use case: Getter/helper function used to fetch or derive data.
- Signature args: `ticker`

### Static Usages

- [apps/portfolio/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/views.py:94): `price = get_latest_price(ticker)`
- [apps/portfolio/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/views.py:169): `price = get_latest_price(ticker)`
- [apps/portfolio/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/views.py:233): `price = get_latest_price(position.ticker)`

## `parse_order`

- Kind: `function`
- Defined: [apps/portfolio/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/views.py:31)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `request`

### Static Usages

- [apps/portfolio/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/views.py:98): `order_type, limit_price, error = parse_order(request)`
- [apps/portfolio/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/views.py:173): `order_type, limit_price, error = parse_order(request)`

## `make_mock_pipeline`

- Kind: `function`
- Defined: [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:8)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `positive, negative, neutral`

### Static Usages

- [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:22): `mock_pipeline_fn.return_value = make_mock_pipeline(positive=0.8, negative=0.05)`
- [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:27): `scorer._pipeline = make_mock_pipeline(positive=0.8, negative=0.05)`
- [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:36): `scorer._pipeline = make_mock_pipeline(positive=0.05, negative=0.85)`
- [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:46): `scorer._pipeline = make_mock_pipeline(positive=0.35, negative=0.35, neutral=0.30)`
- [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:56): `mock_pipe = make_mock_pipeline()`
- [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:69): `scorer._pipeline = make_mock_pipeline(positive=0.7, negative=0.1, neutral=0.2)`
- [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:82): `scorer._pipeline = make_mock_pipeline(positive=0.6, negative=0.25, neutral=0.15)`
- [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:91): `scorer._pipeline = make_mock_pipeline(positive=0.8, negative=0.05, neutral=0.15)`
- [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:102): `scorer._pipeline = make_mock_pipeline(positive=0.05, negative=0.85, neutral=0.10)`
- [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:111): `scorer._pipeline = make_mock_pipeline(positive=0.35, negative=0.35, neutral=0.30)`
- [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:171): `scorer._pipeline = make_mock_pipeline(positive=0.7, negative=0.1, neutral=0.2)`

## `test_bullish_score`

- Kind: `function`
- Defined: [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:21)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `mock_pipeline_fn`
- Decorators: `patch('apps.sentiment.scorer.pipeline')`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_bearish_score`

- Kind: `function`
- Defined: [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:34)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `mock_pipeline_fn`
- Decorators: `patch('apps.sentiment.scorer.pipeline')`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_neutral_score`

- Kind: `function`
- Defined: [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:44)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `mock_pipeline_fn`
- Decorators: `patch('apps.sentiment.scorer.pipeline')`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_text_truncated_at_512_chars`

- Kind: `function`
- Defined: [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:53)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_score_detail_returns_all_three_probabilities`

- Kind: `function`
- Defined: [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:67)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_score_detail_probabilities_sum_to_approximately_one`

- Kind: `function`
- Defined: [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:80)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_score_detail_includes_composite_score_and_label`

- Kind: `function`
- Defined: [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:89)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_score_detail_bearish`

- Kind: `function`
- Defined: [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:100)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_score_detail_neutral`

- Kind: `function`
- Defined: [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:109)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `make_mock_batch_pipeline`

- Kind: `function`
- Defined: [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:118)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `results_list`
- Docstring: Create a mock pipeline that handles batch input (list of texts).

### Static Usages

- [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:140): `scorer._pipeline = make_mock_batch_pipeline(results)`
- [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:153): `scorer._pipeline = make_mock_batch_pipeline(results)`

## `test_score_batch_returns_list_of_detail_dicts`

- Kind: `function`
- Defined: [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:137)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_score_batch_calls_pipeline_once_not_per_text`

- Kind: `function`
- Defined: [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:150)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_score_batch_empty_list`

- Kind: `function`
- Defined: [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:160)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_score_backward_compatible_returns_tuple`

- Kind: `function`
- Defined: [apps/sentiment/tests/test_scorer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/sentiment/tests/test_scorer.py:168)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``
- Docstring: Existing score() must still return (float, str) tuple.

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `bullish_ratio`

- Kind: `function`
- Defined: [apps/signals/aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/aggregation.py:22)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `pos_count, neg_count`
- Docstring: ln[(1 + Mpos) / (1 + Mneg)] -- Paper 5.

### Static Usages

- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:70): `"""Tickers ranked by latest bullish_ratio inside window."""`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:87): `"bullish_ratio": s.bullish_ratio,`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:93): `rows.sort(key=lambda r: r["bullish_ratio"], reverse=True)`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:312): `bullish_ratio = snap.bullish_ratio or 0.0`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:320): `buy_condition = (bullish_ratio >= threshold)`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:321): `sell_condition = (bullish_ratio <= lower_bound)`
- [apps/analytics/tests/test_sentiment_leaderboard.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sentiment_leaderboard.py:9): `def _signal(t, bullish_ratio, posts, hours_ago):`
- [apps/analytics/tests/test_sentiment_leaderboard.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sentiment_leaderboard.py:12): `signal="BUY", post_count=posts, bullish_ratio=bullish_ratio,`
- [apps/analytics/tests/test_sentiment_leaderboard.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sentiment_leaderboard.py:36): `assert results[0]["bullish_ratio"] == pytest.approx(0.9)`
- [apps/export/tests/test_global_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/tests/test_global_export.py:14): `consistency=0.8, post_count=10, bullish_ratio=0.6,`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:118): `"bullish_ratio": result.get("bullish_ratio") or 0.0,`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:157): `bullish_ratio=result.get("bullish_ratio"),`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:278): `"bullish_ratio": snapshot.bullish_ratio,`
- [apps/signals/aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/aggregation.py:4): `- Paper 5 (Nature 2024): bullish_ratio = ln[(1 + Mpos) / (1 + Mneg)], time-decay, volume weighting`
- [apps/signals/aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/aggregation.py:92): `"bullish_ratio": 0.0,`
- [apps/signals/aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/aggregation.py:111): `"bullish_ratio": bullish_ratio(pos_count, neg_count),`
- [apps/signals/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/engine.py:174): `"bullish_ratio": agg["bullish_ratio"],`
- [apps/signals/management/commands/train_signal_model.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/management/commands/train_signal_model.py:66): `current.bullish_ratio or 0.0,`
- [apps/signals/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/migrations/0001_initial.py:25): `('bullish_ratio', models.FloatField(blank=True, null=True)),`
- [apps/signals/ml/trainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/ml/trainer.py:23): `"bullish_ratio", "normalized_index", "time_decay_score", "source_weighted_score",`
- ... 21 shown references truncated to first 20 matches

## `normalized_index`

- Kind: `function`
- Defined: [apps/signals/aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/aggregation.py:27)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `pos_count, neg_count, neu_count`
- Docstring: (Mpos - Mneg) / (Mpos + Mneu + Mneg) -- Paper 4.

### Static Usages

- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:31): `"""Largest changes in `normalized_index` per ticker over the window."""`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:52): `delta = (latest.normalized_index or 0) - (earliest.normalized_index or 0)`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:62): `"normalized_index": latest.normalized_index,`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:184): `"avg_signal": round(sum(s.normalized_index for s in snaps) / len(snaps), 6),`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:228): `grouped.setdefault(key, []).append(float(snap.normalized_index))`
- [apps/analytics/tests/test_sector_rollup.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_sector_rollup.py:12): `signal="BUY", post_count=10, normalized_index=idx,`
- [apps/analytics/tests/test_signal_heatmap.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_signal_heatmap.py:27): `signal="BUY", post_count=10, normalized_index=0.5,`
- [apps/analytics/tests/test_top_movers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_top_movers.py:20): `signal=sig, post_count=10, normalized_index=idx,`
- [apps/export/tests/test_global_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/tests/test_global_export.py:15): `normalized_index=0.5, time_decay_score=0.7,`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:119): `"normalized_index": result.get("normalized_index") or 0.0,`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:158): `normalized_index=result.get("normalized_index"),`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:279): `"normalized_index": snapshot.normalized_index,`
- [apps/signals/aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/aggregation.py:3): `- Paper 4 (PeerJ CS 2023): normalized_index = (Mpos - Mneg) / (Mpos + Mneu + Mneg)`
- [apps/signals/aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/aggregation.py:93): `"normalized_index": 0.0,`
- [apps/signals/aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/aggregation.py:112): `"normalized_index": normalized_index(pos_count, neg_count, neu_count),`
- [apps/signals/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/engine.py:175): `"normalized_index": agg["normalized_index"],`
- [apps/signals/management/commands/train_signal_model.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/management/commands/train_signal_model.py:67): `current.normalized_index or 0.0,`
- [apps/signals/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/migrations/0001_initial.py:26): `('normalized_index', models.FloatField(blank=True, null=True)),`
- [apps/signals/ml/trainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/ml/trainer.py:23): `"bullish_ratio", "normalized_index", "time_decay_score", "source_weighted_score",`
- [apps/signals/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/models.py:22): `normalized_index = models.FloatField(null=True, blank=True)`
- ... 21 shown references truncated to first 20 matches

## `time_decay_weighted_score`

- Kind: `function`
- Defined: [apps/signals/aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/aggregation.py:35)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `posts, half_life_minutes, now`
- Docstring: Exponential time-decay weighted average of sentiment scores -- Paper 5.

### Static Usages

- [apps/signals/aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/aggregation.py:113): `"time_decay_score": time_decay_weighted_score(posts, now=now),`
- [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:11): `time_decay_weighted_score,`
- [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:66): `# --- time_decay_weighted_score ---`
- [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:74): `result = time_decay_weighted_score(posts, half_life_minutes=10.0, now=now)`
- [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:82): `result = time_decay_weighted_score(posts, half_life_minutes=15.0, now=now)`
- [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:88): `result = time_decay_weighted_score([], now=now)`
- [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:99): `short = time_decay_weighted_score(posts, half_life_minutes=5.0, now=now)`
- [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:101): `long = time_decay_weighted_score(posts, half_life_minutes=60.0, now=now)`

## `source_weighted_score`

- Kind: `function`
- Defined: [apps/signals/aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/aggregation.py:61)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `posts, source_weights`
- Docstring: Source-weighted average -- Paper 2: StockTwits > Reddit in predictive power.

### Static Usages

- [apps/export/tests/test_global_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/tests/test_global_export.py:16): `source_weighted_score=0.6, prediction_method="rule_based",`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:121): `"source_weighted_score": result.get("source_weighted_score") or 0.0,`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:160): `source_weighted_score=result.get("source_weighted_score"),`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:280): `"source_weighted": snapshot.source_weighted_score,`
- [apps/signals/aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/aggregation.py:95): `"source_weighted_score": 0.0,`
- [apps/signals/aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/aggregation.py:114): `"source_weighted_score": source_weighted_score(posts),`
- [apps/signals/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/engine.py:177): `"source_weighted_score": agg["source_weighted_score"],`
- [apps/signals/management/commands/train_signal_model.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/management/commands/train_signal_model.py:69): `current.source_weighted_score or 0.0,`
- [apps/signals/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/migrations/0001_initial.py:28): `('source_weighted_score', models.FloatField(blank=True, null=True)),`
- [apps/signals/ml/trainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/ml/trainer.py:23): `"bullish_ratio", "normalized_index", "time_decay_score", "source_weighted_score",`
- [apps/signals/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/models.py:24): `source_weighted_score = models.FloatField(null=True, blank=True)`
- [apps/signals/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/serializers.py:22): `"source_weighted_score",`
- [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:10): `source_weighted_score,`
- [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:105): `# --- source_weighted_score ---`
- [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:112): `result = source_weighted_score(posts)`
- [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:123): `result = source_weighted_score(posts, source_weights={"reddit": 2.0, "stocktwits": 1.0})`
- [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:132): `result = source_weighted_score(posts)`
- [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:137): `result = source_weighted_score([])`
- [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:154): `assert "source_weighted_score" in result`
- [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:156): `assert "source_weighted_score" in result`
- ... 21 shown references truncated to first 20 matches

## `compute_aggregated_sentiment`

- Kind: `function`
- Defined: [apps/signals/aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/aggregation.py:82)
- Use case: Computation helper for derived metrics or analytics.
- Signature args: `posts, now`
- Docstring: Compute all aggregation metrics from a list of post dicts. Each post dict must have: sentiment_score, sentiment_label, source, fetched_at.

### Static Usages

- [apps/signals/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/engine.py:6): `from apps.signals.aggregation import compute_aggregated_sentiment`
- [apps/signals/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/engine.py:103): `agg = compute_aggregated_sentiment(post_dicts, now=now)`
- [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:8): `compute_aggregated_sentiment,`
- [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:141): `# --- compute_aggregated_sentiment ---`
- [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:150): `result = compute_aggregated_sentiment(posts, now=now)`
- [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:167): `result = compute_aggregated_sentiment([])`

## `check_and_create_alert`

- Kind: `function`
- Defined: [apps/signals/alerts.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/alerts.py:16)
- Use case: Validation/check helper.
- Signature args: `ticker, signal_data`
- Docstring: Creates an AlertFlag if the signal has enough post support and either: - hype dampening fired - consistency < CONSISTENCY_THRESHOLD Alert type: - hype_fade if hype dampening fired - extreme_sentiment if |sentiment| > EXTREME_SENTIMENT_THRESHOLD - divergence otherwise

### Static Usages

- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:26): `from apps.signals.alerts import check_and_create_alert`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:253): `check_and_create_alert(ticker, result)`
- [apps/signals/tests/test_alerts.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_alerts.py:3): `from apps.signals.alerts import check_and_create_alert`
- [apps/signals/tests/test_alerts.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_alerts.py:16): `check_and_create_alert(ticker, data)`
- [apps/signals/tests/test_alerts.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_alerts.py:23): `check_and_create_alert(ticker, data)`
- [apps/signals/tests/test_alerts.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_alerts.py:31): `check_and_create_alert(ticker, data)`
- [apps/signals/tests/test_alerts.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_alerts.py:38): `check_and_create_alert(ticker, data)`
- [apps/signals/tests/test_alerts.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_alerts.py:45): `check_and_create_alert(ticker, data)`
- [apps/signals/tests/test_alerts.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_alerts.py:82): `check_and_create_alert(ticker, data)`
- [apps/signals/tests/test_alerts.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_alerts.py:97): `check_and_create_alert(ticker, data)`
- [apps/signals/tests/test_alerts.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_alerts.py:104): `first = check_and_create_alert(ticker, data)`
- [apps/signals/tests/test_alerts.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_alerts.py:105): `second = check_and_create_alert(ticker, data)`
- [apps/signals/tests/test_alerts.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_alerts.py:122): `check_and_create_alert(ticker, data)`
- [apps/signals/tests/test_integration.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_integration.py:11): `from apps.signals.alerts import check_and_create_alert`
- [apps/signals/tests/test_integration.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_integration.py:85): `alert = check_and_create_alert(ticker, signal_data)`

## `_price_sources_for_momentum`

- Kind: `function`
- Defined: [apps/signals/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/engine.py:21)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `price_model`
- Docstring: Prefer live Alpaca prices. In local/dev data sets, seed prices are the only available momentum source, so allow them as a fallback only when needed.

### Static Usages

- [apps/signals/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/engine.py:118): `price_sources = _price_sources_for_momentum(PriceSnapshot)`

## `_compute_baseline_counts`

- Kind: `function`
- Defined: [apps/signals/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/engine.py:29)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker, now, window_minutes, lookback_days`
- Docstring: Return per-window post counts over last `lookback_days`, excluding current window.

### Static Usages

- [apps/signals/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/engine.py:109): `baseline_counts = _compute_baseline_counts(`

## `compute_signal`

- Kind: `function`
- Defined: [apps/signals/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/engine.py:53)
- Use case: Computation helper for derived metrics or analytics.
- Signature args: `ticker_symbol`
- Docstring: Returns dict with signal data including advanced aggregation metrics, or None if insufficient data.

### Static Usages

- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:27): `from apps.signals.engine import compute_signal`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:103): `result = compute_signal(symbol)`
- [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:8): `from apps.signals.engine import compute_signal`
- [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:57): `result = compute_signal("AAPL")`
- [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:68): `result = compute_signal("AAPL")`
- [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:77): `result = compute_signal("AAPL")`
- [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:91): `result = compute_signal("AAPL")`
- [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:115): `result = compute_signal("AAPL")`
- [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:127): `result = compute_signal("AAPL")`
- [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:133): `result = compute_signal("UNKNOWN")`
- [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:141): `result = compute_signal("AAPL")`
- [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:152): `result = compute_signal("AAPL")`
- [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:167): `result = compute_signal("AAPL")`
- [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:178): `result = compute_signal("AAPL")`
- [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:215): `result = compute_signal("AAPL")`
- [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:228): `result = compute_signal("AAPL")`
- [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:240): `result = compute_signal("AAPL")`
- [apps/signals/tests/test_integration.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_integration.py:10): `from apps.signals.engine import compute_signal`
- [apps/signals/tests/test_integration.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_integration.py:57): `result = compute_signal("AAPL")`
- [apps/signals/tests/test_integration.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_integration.py:65): `result = compute_signal("AAPL")`

## `build_feature_vector`

- Kind: `function`
- Defined: [apps/signals/features.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/features.py:21)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker_symbol, window_minutes`
- Docstring: Build a combined feature vector for the given ticker. Returns dict of {feature_name: value} or None if ticker not found.

### Static Usages

- [apps/signals/tests/test_features.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_features.py:8): `from apps.signals.features import build_feature_vector`
- [apps/signals/tests/test_features.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_features.py:56): `vector = build_feature_vector("AAPL")`
- [apps/signals/tests/test_features.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_features.py:65): `vector = build_feature_vector("AAPL")`
- [apps/signals/tests/test_features.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_features.py:76): `vector = build_feature_vector("AAPL")`
- [apps/signals/tests/test_features.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_features.py:85): `vector = build_feature_vector("AAPL")`
- [apps/signals/tests/test_features.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_features.py:94): `vector = build_feature_vector("AAPL")`
- [apps/signals/tests/test_features.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_features.py:101): `vector = build_feature_vector("UNKNOWN")`

## `compute_mention_rate_z`

- Kind: `function`
- Defined: [apps/signals/hype.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/hype.py:6)
- Use case: Computation helper for derived metrics or analytics.
- Signature args: `current_count, baseline_counts`

### Static Usages

- [apps/signals/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/engine.py:7): `from apps.signals.hype import apply_hype_dampener, compute_mention_rate_z`
- [apps/signals/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/engine.py:112): `mention_rate_z = compute_mention_rate_z(post_count, baseline_counts)`
- [apps/signals/tests/test_hype.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_hype.py:3): `from apps.signals.hype import apply_hype_dampener, compute_mention_rate_z`
- [apps/signals/tests/test_hype.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_hype.py:17): `assert compute_mention_rate_z(current_count=50, baseline_counts=[]) == 0.0`
- [apps/signals/tests/test_hype.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_hype.py:22): `assert compute_mention_rate_z(current_count=50, baseline_counts=[10, 10, 10, 10]) == 0.0`
- [apps/signals/tests/test_hype.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_hype.py:27): `z = compute_mention_rate_z(current_count=100, baseline_counts=[5, 10, 15, 10])`
- [apps/signals/tests/test_hype.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_hype.py:36): `z = compute_mention_rate_z(current_count=10, baseline_counts=[8, 10, 12, 10])`

## `apply_hype_dampener`

- Kind: `function`
- Defined: [apps/signals/hype.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/hype.py:18)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `sentiment, mention_rate_z, z_threshold, lambda_`

### Static Usages

- [apps/signals/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/engine.py:7): `from apps.signals.hype import apply_hype_dampener, compute_mention_rate_z`
- [apps/signals/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/engine.py:113): `sentiment, hype_dampened = apply_hype_dampener(`
- [apps/signals/tests/test_hype.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_hype.py:3): `from apps.signals.hype import apply_hype_dampener, compute_mention_rate_z`
- [apps/signals/tests/test_hype.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_hype.py:8): `adjusted, dampened = apply_hype_dampener(`
- [apps/signals/tests/test_hype.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_hype.py:42): `adjusted, dampened = apply_hype_dampener(`
- [apps/signals/tests/test_hype.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_hype.py:51): `adjusted, dampened = apply_hype_dampener(sentiment=1.0, mention_rate_z=3.0)`
- [apps/signals/tests/test_hype.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_hype.py:58): `adjusted, dampened = apply_hype_dampener(`

## `_get_price_near`

- Kind: `function`
- Defined: [apps/signals/tasks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tasks.py:14)
- Use case: Celery/background task or helper used by asynchronous processing.
- Signature args: `ticker, target_time, tolerance_minutes`
- Docstring: Find the closest price snapshot to target_time within tolerance.

### Static Usages

- [apps/signals/tasks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tasks.py:56): `price_at_signal = _get_price_near(snapshot.ticker, snapshot.created_at)`
- [apps/signals/tasks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tasks.py:60): `price_1h = _get_price_near(`
- [apps/signals/tasks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tasks.py:63): `price_24h = _get_price_near(`

## `_direction`

- Kind: `function`
- Defined: [apps/signals/tasks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tasks.py:28)
- Use case: Celery/background task or helper used by asynchronous processing.
- Signature args: `price_before, price_after`

### Static Usages

- [apps/signals/tasks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tasks.py:67): `actual_1h = _direction(price_at_signal, price_1h) if price_1h else None`
- [apps/signals/tasks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tasks.py:70): `actual_24h = _direction(price_at_signal, price_24h) if price_24h else None`

## `_signal_matches_direction`

- Kind: `function`
- Defined: [apps/signals/tasks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tasks.py:37)
- Use case: Celery/background task or helper used by asynchronous processing.
- Signature args: `signal, direction`

### Static Usages

- [apps/signals/tasks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tasks.py:68): `accuracy_1h = _signal_matches_direction(snapshot.signal, actual_1h) if actual_1h else None`
- [apps/signals/tasks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tasks.py:71): `accuracy_24h = _signal_matches_direction(snapshot.signal, actual_24h) if actual_24h else None`

## `evaluate_signal_accuracy`

- Kind: `function`
- Defined: [apps/signals/tasks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tasks.py:48)
- Use case: Celery/background task or helper used by asynchronous processing.
- Signature args: ``
- Decorators: `shared_task(name='signals.evaluate_accuracy')`
- Docstring: Evaluate signals older than 1h that haven't been evaluated yet.

### Static Usages

- [apps/intelligence/tests/test_retrainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_retrainer.py:105): `from apps.signals.tasks import evaluate_signal_accuracy`
- [apps/intelligence/tests/test_retrainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_retrainer.py:127): `evaluate_signal_accuracy()`
- [apps/signals/tests/test_accuracy.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_accuracy.py:9): `from apps.signals.tasks import evaluate_signal_accuracy`
- [apps/signals/tests/test_accuracy.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_accuracy.py:39): `evaluate_signal_accuracy()`
- [apps/signals/tests/test_accuracy.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_accuracy.py:63): `evaluate_signal_accuracy()`
- [apps/signals/tests/test_accuracy.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_accuracy.py:64): `evaluate_signal_accuracy()  # second run`

## `ticker`

- Kind: `function`
- Defined: [apps/signals/tests/test_accuracy.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_accuracy.py:13)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `db`
- Decorators: `pytest.fixture`
- Endpoint routes: `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`

### Static Usages

- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:37): `def test_admin_stats_returns_counts(admin_client, user, ticker):`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:40): `def test_api_key_auth_with_scope_can_access_scoped_read_endpoint(user, ticker):`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:23): `ticker = Ticker.objects.create(symbol="AAPL", name="Apple")`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:24): `Watchlist.objects.create(user=user, ticker=ticker)`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:26): `ticker=ticker,`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:64): `ticker = Ticker.objects.create(symbol="MSFT", name="Microsoft")`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:65): `Watchlist.objects.create(user=user, ticker=ticker)`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:67): `ticker=ticker,`
- [apps/analytics/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/migrations/0001_initial.py:55): `"ticker",`
- [apps/analytics/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/migrations/0001_initial.py:57): `on_delete=django.db.models.deletion.CASCADE, to="tickers.ticker"`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:15): `ticker = models.ForeignKey(Ticker, on_delete=models.CASCADE)`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:35): `return f"backtest:{self.user.email}:{self.ticker.symbol}:{self.created_at:%Y%m%d}"`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:22): `ticker_symbol = serializers.CharField(source="ticker.symbol", read_only=True)`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:31): `"""Largest changes in `normalized_index` per ticker over the window."""`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:40): `.select_related("ticker")`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:58): `"ticker": latest.ticker.symbol,`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:78): `.select_related("ticker")`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:86): `"ticker": s.ticker.symbol,`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:126): `ticker = Ticker.objects.get(symbol=symbol.upper())`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:128): `raise ValueError(f"Unknown ticker: {symbol}")`
- ... 21 shown references truncated to first 20 matches

## `test_bullish_ratio_all_positive`

- Kind: `function`
- Defined: [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:17)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_bullish_ratio_all_negative`

- Kind: `function`
- Defined: [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:23)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_bullish_ratio_balanced`

- Kind: `function`
- Defined: [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:29)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_bullish_ratio_empty`

- Kind: `function`
- Defined: [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:34)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_normalized_index_all_positive`

- Kind: `function`
- Defined: [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:41)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_normalized_index_all_negative`

- Kind: `function`
- Defined: [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:46)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_normalized_index_equal_pos_neg`

- Kind: `function`
- Defined: [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:51)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_normalized_index_with_neutral`

- Kind: `function`
- Defined: [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:56)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_normalized_index_zero_total`

- Kind: `function`
- Defined: [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:61)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_time_decay_recent_posts_weighted_more`

- Kind: `function`
- Defined: [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:68)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_time_decay_single_post`

- Kind: `function`
- Defined: [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:79)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_time_decay_empty_posts`

- Kind: `function`
- Defined: [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:86)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_time_decay_custom_half_life`

- Kind: `function`
- Defined: [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:92)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_source_weighted_stocktwits_higher`

- Kind: `function`
- Defined: [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:107)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_source_weighted_custom_weights`

- Kind: `function`
- Defined: [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:117)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_source_weighted_single_source`

- Kind: `function`
- Defined: [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:127)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_source_weighted_empty`

- Kind: `function`
- Defined: [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:136)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_compute_aggregated_returns_all_metrics`

- Kind: `function`
- Defined: [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:143)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_compute_aggregated_empty`

- Kind: `function`
- Defined: [apps/signals/tests/test_aggregation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_aggregation.py:166)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `ticker`

- Kind: `function`
- Defined: [apps/signals/tests/test_alerts.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_alerts.py:9)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `db`
- Decorators: `pytest.fixture`
- Endpoint routes: `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`

### Static Usages

- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:37): `def test_admin_stats_returns_counts(admin_client, user, ticker):`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:40): `def test_api_key_auth_with_scope_can_access_scoped_read_endpoint(user, ticker):`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:23): `ticker = Ticker.objects.create(symbol="AAPL", name="Apple")`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:24): `Watchlist.objects.create(user=user, ticker=ticker)`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:26): `ticker=ticker,`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:64): `ticker = Ticker.objects.create(symbol="MSFT", name="Microsoft")`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:65): `Watchlist.objects.create(user=user, ticker=ticker)`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:67): `ticker=ticker,`
- [apps/analytics/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/migrations/0001_initial.py:55): `"ticker",`
- [apps/analytics/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/migrations/0001_initial.py:57): `on_delete=django.db.models.deletion.CASCADE, to="tickers.ticker"`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:15): `ticker = models.ForeignKey(Ticker, on_delete=models.CASCADE)`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:35): `return f"backtest:{self.user.email}:{self.ticker.symbol}:{self.created_at:%Y%m%d}"`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:22): `ticker_symbol = serializers.CharField(source="ticker.symbol", read_only=True)`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:31): `"""Largest changes in `normalized_index` per ticker over the window."""`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:40): `.select_related("ticker")`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:58): `"ticker": latest.ticker.symbol,`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:78): `.select_related("ticker")`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:86): `"ticker": s.ticker.symbol,`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:126): `ticker = Ticker.objects.get(symbol=symbol.upper())`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:128): `raise ValueError(f"Unknown ticker: {symbol}")`
- ... 21 shown references truncated to first 20 matches

## `test_creates_divergence_alert_when_consistency_low`

- Kind: `function`
- Defined: [apps/signals/tests/test_alerts.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_alerts.py:14)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_creates_extreme_sentiment_alert_when_sentiment_very_high`

- Kind: `function`
- Defined: [apps/signals/tests/test_alerts.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_alerts.py:21)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_no_alert_when_consistency_sufficient`

- Kind: `function`
- Defined: [apps/signals/tests/test_alerts.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_alerts.py:29)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_no_alert_when_post_count_below_threshold`

- Kind: `function`
- Defined: [apps/signals/tests/test_alerts.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_alerts.py:36)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_alert_defaults_to_unresolved`

- Kind: `function`
- Defined: [apps/signals/tests/test_alerts.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_alerts.py:43)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_alert_endpoint_can_return_resolved_and_active`

- Kind: `function`
- Defined: [apps/signals/tests/test_alerts.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_alerts.py:51)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `analyst_client, ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_hype_fade_alert_when_dampener_fires`

- Kind: `function`
- Defined: [apps/signals/tests/test_alerts.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_alerts.py:72)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker`
- Decorators: `pytest.mark.django_db`
- Docstring: hype_dampened=True creates TYPE_HYPE_FADE when enough posts support it.

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_no_hype_fade_alert_when_post_count_below_threshold`

- Kind: `function`
- Defined: [apps/signals/tests/test_alerts.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_alerts.py:88)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_alert_cooldown_suppresses_repeated_alerts`

- Kind: `function`
- Defined: [apps/signals/tests/test_alerts.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_alerts.py:102)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_no_hype_fade_alert_when_dampener_inactive`

- Kind: `function`
- Defined: [apps/signals/tests/test_alerts.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_alerts.py:112)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker`
- Decorators: `pytest.mark.django_db`
- Docstring: hype_dampened=False → no hype_fade alert (other rules may still fire).

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `admin_user`

- Kind: `function`
- Defined: [apps/signals/tests/test_audit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_audit.py:11)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `db`
- Decorators: `pytest.fixture`

### Static Usages

- [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:31): `def test_volume_forecast_returns_503_when_timesfm_unavailable(monkeypatch, admin_user):`
- [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:37): `force_authenticate(req, user=admin_user)`
- [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:45): `def test_volume_forecast_returns_400_for_insufficient_history(admin_user):`
- [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:48): `force_authenticate(req, user=admin_user)`
- [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:55): `def test_volume_forecast_returns_200_with_mocked_forecast(monkeypatch, admin_user):`
- [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:66): `force_authenticate(req, user=admin_user)`
- [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:75): `def test_volume_forecast_does_not_cache_error_responses(monkeypatch, admin_user):`
- [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:80): `force_authenticate(req, user=admin_user)`
- [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:121): `def test_breadth_forecast_returns_history_for_supported_windows(monkeypatch, admin_user, window):`
- [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:128): `force_authenticate(req, user=admin_user)`
- [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:139): `def test_breadth_forecast_returns_503_when_timesfm_unavailable(monkeypatch, admin_user):`
- [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:145): `force_authenticate(req, user=admin_user)`
- [apps/signals/tests/test_audit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_audit.py:25): `def admin_client(admin_user):`
- [apps/signals/tests/test_audit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_audit.py:27): `token = RefreshToken.for_user(admin_user)`
- [conftest.py](/home/super_user_zakaria/Dev/pfa/backend/conftest.py:20): `def admin_user(db):`
- [conftest.py](/home/super_user_zakaria/Dev/pfa/backend/conftest.py:35): `def admin_client(admin_user):`
- [conftest.py](/home/super_user_zakaria/Dev/pfa/backend/conftest.py:37): `token = RefreshToken.for_user(admin_user)`

## `regular_user`

- Kind: `function`
- Defined: [apps/signals/tests/test_audit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_audit.py:18)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `db`
- Decorators: `pytest.fixture`

### Static Usages

- [apps/signals/tests/test_audit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_audit.py:33): `def user_client(regular_user):`
- [apps/signals/tests/test_audit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_audit.py:35): `token = RefreshToken.for_user(regular_user)`

## `admin_client`

- Kind: `function`
- Defined: [apps/signals/tests/test_audit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_audit.py:25)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `admin_user`
- Decorators: `pytest.fixture`

### Static Usages

- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:37): `def test_admin_stats_returns_counts(admin_client, user, ticker):`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:38): `resp = admin_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:48): `def test_admin_user_list(admin_client, user):`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:49): `resp = admin_client.get("/api/auth/admin/users/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:56): `def test_admin_user_update_role(admin_client, user):`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:57): `resp = admin_client.patch(f"/api/auth/admin/users/{user.id}/", {"role": "admin"})`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:64): `def test_admin_user_delete(admin_client, user):`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:66): `resp = admin_client.delete(f"/api/auth/admin/users/{user_id}/")`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:18): `def test_admin_200(self, admin_client):`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:19): `assert admin_client.get(self.URL).status_code == 200`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:32): `def test_admin_200(self, admin_client):`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:33): `assert admin_client.get(self.URL).status_code == 200`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:51): `def test_admin_200(self, admin_client, ticker):`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:57): `assert admin_client.patch(self._url(flag.pk)).status_code == 200`
- [apps/signals/tests/test_audit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_audit.py:42): `def test_admin_can_list_decisions(self, admin_client):`
- [apps/signals/tests/test_audit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_audit.py:43): `resp = admin_client.get("/api/audit/decisions/")`
- [apps/signals/tests/test_audit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_audit.py:55): `def test_list_is_paginated_and_filterable(self, admin_client):`
- [apps/signals/tests/test_audit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_audit.py:70): `resp = admin_client.get("/api/audit/decisions/?ticker=AAPL&signal=BUY&method=rule_based&page=1")`
- [apps/signals/tests/test_consumer_auth.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_consumer_auth.py:25): `async def test_signals_ws_accepts_valid_jwt(admin_client):`
- [apps/signals/tests/test_consumer_auth.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_consumer_auth.py:26): `auth_header = admin_client._credentials["HTTP_AUTHORIZATION"]`
- ... 21 shown references truncated to first 20 matches

## `user_client`

- Kind: `function`
- Defined: [apps/signals/tests/test_audit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_audit.py:33)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `regular_user`
- Decorators: `pytest.fixture`

### Static Usages

- [apps/signals/tests/test_audit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_audit.py:46): `def test_regular_user_denied(self, user_client):`
- [apps/signals/tests/test_audit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_audit.py:47): `resp = user_client.get("/api/audit/decisions/")`

## `_communicator`

- Kind: `function`
- Defined: [apps/signals/tests/test_consumer_auth.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_consumer_auth.py:7)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `path`

### Static Usages

- [apps/signals/tests/test_consumer_auth.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_consumer_auth.py:18): `communicator = _communicator("/ws/signals/")`
- [apps/signals/tests/test_consumer_auth.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_consumer_auth.py:28): `communicator = _communicator(f"/ws/signals/?token={token}")`
- [apps/signals/tests/test_consumer_auth.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_consumer_auth.py:37): `communicator = _communicator("/ws/signals/?token=invalid.token.value")`

## `test_signals_ws_rejects_anonymous`

- Kind: `function`
- Defined: [apps/signals/tests/test_consumer_auth.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_consumer_auth.py:17)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``
- Decorators: `pytest.mark.asyncio, pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_signals_ws_accepts_valid_jwt`

- Kind: `function`
- Defined: [apps/signals/tests/test_consumer_auth.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_consumer_auth.py:25)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `admin_client`
- Decorators: `pytest.mark.asyncio, pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_signals_ws_rejects_invalid_jwt`

- Kind: `function`
- Defined: [apps/signals/tests/test_consumer_auth.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_consumer_auth.py:36)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``
- Decorators: `pytest.mark.asyncio, pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `ticker`

- Kind: `function`
- Defined: [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:15)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `db`
- Decorators: `pytest.fixture`
- Endpoint routes: `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`

### Static Usages

- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:37): `def test_admin_stats_returns_counts(admin_client, user, ticker):`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:40): `def test_api_key_auth_with_scope_can_access_scoped_read_endpoint(user, ticker):`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:23): `ticker = Ticker.objects.create(symbol="AAPL", name="Apple")`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:24): `Watchlist.objects.create(user=user, ticker=ticker)`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:26): `ticker=ticker,`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:64): `ticker = Ticker.objects.create(symbol="MSFT", name="Microsoft")`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:65): `Watchlist.objects.create(user=user, ticker=ticker)`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:67): `ticker=ticker,`
- [apps/analytics/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/migrations/0001_initial.py:55): `"ticker",`
- [apps/analytics/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/migrations/0001_initial.py:57): `on_delete=django.db.models.deletion.CASCADE, to="tickers.ticker"`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:15): `ticker = models.ForeignKey(Ticker, on_delete=models.CASCADE)`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:35): `return f"backtest:{self.user.email}:{self.ticker.symbol}:{self.created_at:%Y%m%d}"`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:22): `ticker_symbol = serializers.CharField(source="ticker.symbol", read_only=True)`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:31): `"""Largest changes in `normalized_index` per ticker over the window."""`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:40): `.select_related("ticker")`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:58): `"ticker": latest.ticker.symbol,`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:78): `.select_related("ticker")`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:86): `"ticker": s.ticker.symbol,`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:126): `ticker = Ticker.objects.get(symbol=symbol.upper())`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:128): `raise ValueError(f"Unknown ticker: {symbol}")`
- ... 21 shown references truncated to first 20 matches

## `make_posts`

- Kind: `function`
- Defined: [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:19)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker, count, score`

### Static Usages

- [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:55): `make_posts(ticker, count=10, score=0.7)`
- [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:66): `make_posts(ticker, count=10, score=-0.6)`
- [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:75): `make_posts(ticker, count=10, score=0.7)`
- [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:84): `make_posts(ticker, count=10, score=0.7)`
- [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:102): `make_posts(ticker, count=10, score=0.7)`
- [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:139): `make_posts(ticker, count=7, score=0.3)`
- [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:150): `make_posts(ticker, count=10, score=0.7)`
- [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:165): `make_posts(ticker, count=10, score=0.7)`
- [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:176): `make_posts(ticker, count=5, score=0.6)`
- [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:213): `make_posts(ticker, count=100, score=0.7)`
- [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:226): `make_posts(ticker, count=10, score=0.7)`
- [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:238): `make_posts(ticker, count=100, score=0.7)`

## `make_prices`

- Kind: `function`
- Defined: [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:35)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker, start_price, end_price, source`

### Static Usages

- [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:56): `make_prices(ticker, start_price=100, end_price=107)  # 7% gain → momentum ≈ 0.7`
- [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:67): `make_prices(ticker, start_price=100, end_price=94)  # -6% → momentum ≈ -0.6`
- [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:76): `make_prices(ticker, start_price=100, end_price=93)  # price going down while sentiment up`
- [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:85): `make_prices(`
- [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:103): `make_prices(`
- [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:109): `make_prices(`
- [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:126): `make_prices(ticker, start_price=100, end_price=105)`
- [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:140): `make_prices(ticker, start_price=100, end_price=100)`
- [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:151): `make_prices(ticker, start_price=100, end_price=107)`
- [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:166): `make_prices(ticker, start_price=100, end_price=107)`
- [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:177): `make_prices(ticker, start_price=100, end_price=100)`
- [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:214): `make_prices(ticker, start_price=100, end_price=107)`
- [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:227): `make_prices(ticker, start_price=100, end_price=107)`
- [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:239): `make_prices(ticker, start_price=100, end_price=107)`

## `test_buy_signal_when_sentiment_high_and_consistent`

- Kind: `function`
- Defined: [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:54)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_sell_signal_when_sentiment_low_and_consistent`

- Kind: `function`
- Defined: [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:65)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_hold_signal_when_inconsistent`

- Kind: `function`
- Defined: [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:74)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_compute_signal_uses_seed_prices_when_live_prices_missing`

- Kind: `function`
- Defined: [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:83)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_compute_signal_prefers_live_prices_over_seed_prices`

- Kind: `function`
- Defined: [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:101)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_returns_none_when_no_posts`

- Kind: `function`
- Defined: [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:125)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_returns_none_for_unknown_ticker`

- Kind: `function`
- Defined: [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:132)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_post_count_in_result`

- Kind: `function`
- Defined: [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:138)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_compute_signal_returns_aggregation_metrics`

- Kind: `function`
- Defined: [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:149)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_compute_signal_uses_time_decay_for_sentiment`

- Kind: `function`
- Defined: [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:163)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker`
- Decorators: `pytest.mark.django_db`
- Docstring: The primary sentiment should come from time_decay_score, not simple avg.

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_compute_signal_counts_labels`

- Kind: `function`
- Defined: [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:174)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker`
- Decorators: `pytest.mark.django_db`
- Docstring: All posts with score > 0 are bullish, so positive_count should match.

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `build_baseline_posts`

- Kind: `function`
- Defined: [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:186)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker, per_window_count, windows`
- Docstring: Create synthetic post history across past 30-min windows with slight variance.

### Static Usages

- [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:212): `build_baseline_posts(ticker, per_window_count=10, windows=30)`
- [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:225): `build_baseline_posts(ticker, per_window_count=10, windows=30)`
- [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:237): `build_baseline_posts(ticker, per_window_count=10, windows=30)`

## `test_hype_spike_dampens_buy_to_hold`

- Kind: `function`
- Defined: [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:210)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker`
- Decorators: `pytest.mark.django_db`
- Docstring: High baseline + 10x current volume + bullish sentiment → fade to HOLD (Long 2024).

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_no_hype_dampening_when_volume_normal`

- Kind: `function`
- Defined: [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:223)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker`
- Decorators: `pytest.mark.django_db`
- Docstring: Normal volume → guardrail inactive, signal follows sentiment.

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_decision_log_records_hype_fields`

- Kind: `function`
- Defined: [apps/signals/tests/test_engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_engine.py:235)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker`
- Decorators: `pytest.mark.django_db`
- Docstring: scoring_detail must record raw vs dampened sentiment + z-score.

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `model_and_data`

- Kind: `function`
- Defined: [apps/signals/tests/test_explainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_explainer.py:9)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``
- Decorators: `pytest.fixture`

### Static Usages

- [apps/signals/tests/test_explainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_explainer.py:22): `def test_explain_prediction_returns_shap_values(model_and_data):`
- [apps/signals/tests/test_explainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_explainer.py:23): `model, X, feature_names = model_and_data`
- [apps/signals/tests/test_explainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_explainer.py:30): `def test_explain_prediction_feature_names_match(model_and_data):`
- [apps/signals/tests/test_explainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_explainer.py:31): `model, X, feature_names = model_and_data`
- [apps/signals/tests/test_explainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_explainer.py:38): `def test_explain_returns_top_features_sorted(model_and_data):`
- [apps/signals/tests/test_explainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_explainer.py:39): `model, X, feature_names = model_and_data`
- [apps/signals/tests/test_explainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_explainer.py:49): `def test_global_feature_importance(model_and_data):`
- [apps/signals/tests/test_explainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_explainer.py:50): `model, X, feature_names = model_and_data`

## `test_explain_prediction_returns_shap_values`

- Kind: `function`
- Defined: [apps/signals/tests/test_explainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_explainer.py:22)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `model_and_data`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_explain_prediction_feature_names_match`

- Kind: `function`
- Defined: [apps/signals/tests/test_explainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_explainer.py:30)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `model_and_data`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_explain_returns_top_features_sorted`

- Kind: `function`
- Defined: [apps/signals/tests/test_explainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_explainer.py:38)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `model_and_data`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_global_feature_importance`

- Kind: `function`
- Defined: [apps/signals/tests/test_explainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_explainer.py:49)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `model_and_data`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `ticker`

- Kind: `function`
- Defined: [apps/signals/tests/test_features.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_features.py:14)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `db`
- Decorators: `pytest.fixture`
- Endpoint routes: `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`

### Static Usages

- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:37): `def test_admin_stats_returns_counts(admin_client, user, ticker):`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:40): `def test_api_key_auth_with_scope_can_access_scoped_read_endpoint(user, ticker):`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:23): `ticker = Ticker.objects.create(symbol="AAPL", name="Apple")`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:24): `Watchlist.objects.create(user=user, ticker=ticker)`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:26): `ticker=ticker,`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:64): `ticker = Ticker.objects.create(symbol="MSFT", name="Microsoft")`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:65): `Watchlist.objects.create(user=user, ticker=ticker)`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:67): `ticker=ticker,`
- [apps/analytics/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/migrations/0001_initial.py:55): `"ticker",`
- [apps/analytics/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/migrations/0001_initial.py:57): `on_delete=django.db.models.deletion.CASCADE, to="tickers.ticker"`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:15): `ticker = models.ForeignKey(Ticker, on_delete=models.CASCADE)`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:35): `return f"backtest:{self.user.email}:{self.ticker.symbol}:{self.created_at:%Y%m%d}"`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:22): `ticker_symbol = serializers.CharField(source="ticker.symbol", read_only=True)`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:31): `"""Largest changes in `normalized_index` per ticker over the window."""`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:40): `.select_related("ticker")`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:58): `"ticker": latest.ticker.symbol,`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:78): `.select_related("ticker")`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:86): `"ticker": s.ticker.symbol,`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:126): `ticker = Ticker.objects.get(symbol=symbol.upper())`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:128): `raise ValueError(f"Unknown ticker: {symbol}")`
- ... 21 shown references truncated to first 20 matches

## `make_price_history`

- Kind: `function`
- Defined: [apps/signals/tests/test_features.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_features.py:18)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker, count, base_price`

### Static Usages

- [apps/signals/tests/test_features.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_features.py:54): `make_price_history(ticker)`
- [apps/signals/tests/test_features.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_features.py:63): `make_price_history(ticker, count=40)`
- [apps/signals/tests/test_features.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_features.py:74): `make_price_history(ticker)`
- [apps/signals/tests/test_features.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_features.py:93): `make_price_history(ticker)`

## `make_scored_posts`

- Kind: `function`
- Defined: [apps/signals/tests/test_features.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_features.py:33)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker, count`

### Static Usages

- [apps/signals/tests/test_features.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_features.py:55): `make_scored_posts(ticker)`
- [apps/signals/tests/test_features.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_features.py:64): `make_scored_posts(ticker)`
- [apps/signals/tests/test_features.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_features.py:75): `make_scored_posts(ticker)`
- [apps/signals/tests/test_features.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_features.py:84): `make_scored_posts(ticker)`

## `test_build_feature_vector_returns_dict`

- Kind: `function`
- Defined: [apps/signals/tests/test_features.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_features.py:53)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_build_feature_vector_includes_technical_features`

- Kind: `function`
- Defined: [apps/signals/tests/test_features.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_features.py:62)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_build_feature_vector_includes_sentiment_features`

- Kind: `function`
- Defined: [apps/signals/tests/test_features.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_features.py:73)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_build_feature_vector_handles_no_prices`

- Kind: `function`
- Defined: [apps/signals/tests/test_features.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_features.py:83)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_build_feature_vector_handles_no_posts`

- Kind: `function`
- Defined: [apps/signals/tests/test_features.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_features.py:92)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_build_feature_vector_unknown_ticker`

- Kind: `function`
- Defined: [apps/signals/tests/test_features.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_features.py:100)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_apply_hype_dampener_below_threshold_returns_original`

- Kind: `function`
- Defined: [apps/signals/tests/test_hype.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_hype.py:6)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``
- Docstring: Z-score below threshold → sentiment unchanged, not dampened.

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_compute_mention_rate_z_empty_baseline_returns_zero`

- Kind: `function`
- Defined: [apps/signals/tests/test_hype.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_hype.py:15)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``
- Docstring: No history → z-score 0 (safe no-op, cannot dampen without baseline).

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_compute_mention_rate_z_zero_std_returns_zero`

- Kind: `function`
- Defined: [apps/signals/tests/test_hype.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_hype.py:20)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``
- Docstring: Constant baseline (std=0) → z-score 0, safe no-op.

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_compute_mention_rate_z_spike_returns_positive_z`

- Kind: `function`
- Defined: [apps/signals/tests/test_hype.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_hype.py:25)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``
- Docstring: Current 100 vs baseline mean 10 std 5 → z = (100-10)/5 = 18.

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_compute_mention_rate_z_normal_level_returns_low_z`

- Kind: `function`
- Defined: [apps/signals/tests/test_hype.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_hype.py:34)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``
- Docstring: Current at baseline mean → z ≈ 0.

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_apply_hype_dampener_above_threshold_dampens_by_lambda`

- Kind: `function`
- Defined: [apps/signals/tests/test_hype.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_hype.py:40)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``
- Docstring: Z-score above threshold → sentiment scaled by (1 - lambda).

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_apply_hype_dampener_default_params_hype_case`

- Kind: `function`
- Defined: [apps/signals/tests/test_hype.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_hype.py:49)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``
- Docstring: Default lambda=0.5, threshold=2.0.

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_apply_hype_dampener_exactly_at_threshold_does_not_fire`

- Kind: `function`
- Defined: [apps/signals/tests/test_hype.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_hype.py:56)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``
- Docstring: Strictly greater than threshold; equal does not dampen.

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `ticker`

- Kind: `function`
- Defined: [apps/signals/tests/test_integration.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_integration.py:16)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `db`
- Decorators: `pytest.fixture`
- Endpoint routes: `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`

### Static Usages

- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:37): `def test_admin_stats_returns_counts(admin_client, user, ticker):`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:40): `def test_api_key_auth_with_scope_can_access_scoped_read_endpoint(user, ticker):`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:23): `ticker = Ticker.objects.create(symbol="AAPL", name="Apple")`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:24): `Watchlist.objects.create(user=user, ticker=ticker)`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:26): `ticker=ticker,`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:64): `ticker = Ticker.objects.create(symbol="MSFT", name="Microsoft")`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:65): `Watchlist.objects.create(user=user, ticker=ticker)`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:67): `ticker=ticker,`
- [apps/analytics/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/migrations/0001_initial.py:55): `"ticker",`
- [apps/analytics/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/migrations/0001_initial.py:57): `on_delete=django.db.models.deletion.CASCADE, to="tickers.ticker"`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:15): `ticker = models.ForeignKey(Ticker, on_delete=models.CASCADE)`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:35): `return f"backtest:{self.user.email}:{self.ticker.symbol}:{self.created_at:%Y%m%d}"`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:22): `ticker_symbol = serializers.CharField(source="ticker.symbol", read_only=True)`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:31): `"""Largest changes in `normalized_index` per ticker over the window."""`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:40): `.select_related("ticker")`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:58): `"ticker": latest.ticker.symbol,`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:78): `.select_related("ticker")`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:86): `"ticker": s.ticker.symbol,`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:126): `ticker = Ticker.objects.get(symbol=symbol.upper())`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:128): `raise ValueError(f"Unknown ticker: {symbol}")`
- ... 21 shown references truncated to first 20 matches

## `seeded_posts`

- Kind: `function`
- Defined: [apps/signals/tests/test_integration.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_integration.py:21)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker`
- Decorators: `pytest.fixture`
- Docstring: Create scored posts to generate a signal.

### Static Usages

- [apps/signals/tests/test_integration.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_integration.py:56): `def test_compute_signal_produces_result(self, mock_publish, ticker, seeded_posts, seeded_prices):`
- [apps/signals/tests/test_integration.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_integration.py:64): `def test_signal_to_snapshot_to_decision_log(self, mock_publish, ticker, seeded_posts, seeded_prices):`

## `seeded_prices`

- Kind: `function`
- Defined: [apps/signals/tests/test_integration.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_integration.py:41)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker`
- Decorators: `pytest.fixture`

### Static Usages

- [apps/signals/tests/test_integration.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_integration.py:56): `def test_compute_signal_produces_result(self, mock_publish, ticker, seeded_posts, seeded_prices):`
- [apps/signals/tests/test_integration.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_integration.py:64): `def test_signal_to_snapshot_to_decision_log(self, mock_publish, ticker, seeded_posts, seeded_prices):`

## `trained_model_dir`

- Kind: `function`
- Defined: [apps/signals/tests/test_ml_predictor.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_predictor.py:13)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``
- Decorators: `pytest.fixture`
- Docstring: Create a temp dir with a trained model.

### Static Usages

- [apps/signals/tests/test_ml_predictor.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_predictor.py:27): `def test_predict_returns_signal_and_confidence(trained_model_dir):`
- [apps/signals/tests/test_ml_predictor.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_predictor.py:28): `predictor = SignalPredictor(model_dir=trained_model_dir)`
- [apps/signals/tests/test_ml_predictor.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_predictor.py:55): `def test_predict_returns_correct_label_mapping(trained_model_dir):`
- [apps/signals/tests/test_ml_predictor.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_predictor.py:56): `predictor = SignalPredictor(model_dir=trained_model_dir)`

## `test_predict_returns_signal_and_confidence`

- Kind: `function`
- Defined: [apps/signals/tests/test_ml_predictor.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_predictor.py:27)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `trained_model_dir`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_predict_falls_back_when_no_model`

- Kind: `function`
- Defined: [apps/signals/tests/test_ml_predictor.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_predictor.py:37)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_predict_falls_back_when_features_none`

- Kind: `function`
- Defined: [apps/signals/tests/test_ml_predictor.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_predictor.py:48)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_predict_returns_correct_label_mapping`

- Kind: `function`
- Defined: [apps/signals/tests/test_ml_predictor.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_predictor.py:55)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `trained_model_dir`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `make_synthetic_data`

- Kind: `function`
- Defined: [apps/signals/tests/test_ml_trainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_trainer.py:10)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `n_samples, n_features`
- Docstring: Create synthetic training data for signal model.

### Static Usages

- [apps/signals/tests/test_ml_trainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_trainer.py:21): `X, y, feature_names = make_synthetic_data()`
- [apps/signals/tests/test_ml_trainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_trainer.py:43): `X, y, feature_names = make_synthetic_data(300)`
- [apps/signals/tests/test_ml_trainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_trainer.py:54): `X, y, _ = make_synthetic_data()`
- [apps/signals/tests/test_ml_trainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_trainer.py:78): `X, y, _ = make_synthetic_data()`

## `test_train_xgboost_returns_fitted_model`

- Kind: `function`
- Defined: [apps/signals/tests/test_ml_trainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_trainer.py:20)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_train_xgboost_handles_imbalanced_data`

- Kind: `function`
- Defined: [apps/signals/tests/test_ml_trainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_trainer.py:31)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``
- Docstring: SMOTE or class weights should handle imbalanced classes.

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_evaluate_model_returns_metrics`

- Kind: `function`
- Defined: [apps/signals/tests/test_ml_trainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_trainer.py:42)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_save_and_load_model_round_trips`

- Kind: `function`
- Defined: [apps/signals/tests/test_ml_trainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_trainer.py:53)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_train_with_insufficient_data`

- Kind: `function`
- Defined: [apps/signals/tests/test_ml_trainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_trainer.py:69)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_predict_proba_returns_confidence`

- Kind: `function`
- Defined: [apps/signals/tests/test_ml_trainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ml_trainer.py:77)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_price_snapshot_created`

- Kind: `function`
- Defined: [apps/signals/tests/test_models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_models.py:10)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_signal_snapshot_created`

- Kind: `function`
- Defined: [apps/signals/tests/test_models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_models.py:20)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_alert_flag_defaults_unresolved`

- Kind: `function`
- Defined: [apps/signals/tests/test_models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_models.py:34)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_recent_signals_empty_watchlist`

- Kind: `function`
- Defined: [apps/signals/tests/test_recent_accuracy.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_recent_accuracy.py:9)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `auth_client, user`
- Decorators: `pytest.mark.django_db`
- Docstring: Returns empty list when user has empty watchlist.

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_recent_signals_from_watchlist`

- Kind: `function`
- Defined: [apps/signals/tests/test_recent_accuracy.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_recent_accuracy.py:17)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `auth_client, user, ticker`
- Decorators: `pytest.mark.django_db`
- Docstring: Returns signals only for tickers in user's watchlist.

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_recent_signals_limit`

- Kind: `function`
- Defined: [apps/signals/tests/test_recent_accuracy.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_recent_accuracy.py:43)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `auth_client, user, ticker`
- Decorators: `pytest.mark.django_db`
- Docstring: Respects limit query param.

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_recent_signals_paginated_mode`

- Kind: `function`
- Defined: [apps/signals/tests/test_recent_accuracy.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_recent_accuracy.py:60)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `auth_client, user, ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_recent_signals_admin_all_returns_platform_signals`

- Kind: `function`
- Defined: [apps/signals/tests/test_recent_accuracy.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_recent_accuracy.py:78)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `admin_client, ticker`
- Decorators: `pytest.mark.django_db`
- Docstring: Admin dashboard can request platform-wide recent signals.

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_global_accuracy_no_data`

- Kind: `function`
- Defined: [apps/signals/tests/test_recent_accuracy.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_recent_accuracy.py:95)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `auth_client`
- Decorators: `pytest.mark.django_db`
- Docstring: Returns null overall_pct when no evaluated signals.

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_global_accuracy_with_data`

- Kind: `function`
- Defined: [apps/signals/tests/test_recent_accuracy.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_recent_accuracy.py:105)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `auth_client, ticker`
- Decorators: `pytest.mark.django_db`
- Docstring: Computes accuracy from evaluated SignalAccuracy records.

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_train_signal_model_uses_actual_market_direction`

- Kind: `function`
- Defined: [apps/signals/tests/test_train_signal_model_command.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_train_signal_model_command.py:12)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker, tmp_path`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `user`

- Kind: `function`
- Defined: [apps/signals/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_views.py:12)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `db`
- Decorators: `pytest.fixture`

### Static Usages

- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:21): `user = super().save_user(request, sociallogin, form)`
- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:22): `user.role = "user"`
- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:23): `user.save(update_fields=["role"])`
- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:27): `Portfolio.objects.get_or_create(user=user, defaults={"cash": Decimal("100000.00")})`
- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:28): `return user`
- [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:24): `.select_related("user")`
- [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:36): `return (api_key.user, api_key)`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:26): `('is_superuser', models.BooleanField(default=False, help_text='Designates that this user has all permissions without explicitly assigning them.', verbose_name='superuser status')),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:27): `('username', models.CharField(error_messages={'unique': 'A user with that username already exists.'}, help_text='Required. 150 characters or fewer. Letters, digits and @/./+/-/_ only.', max_length=150, unique=True, valid`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:30): `('is_staff', models.BooleanField(default=False, help_text='Designates whether the user can log into this admin site.', verbose_name='staff status')),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:31): `('is_active', models.BooleanField(default=True, help_text='Designates whether this user should be treated as active. Unselect this instead of deleting accounts.', verbose_name='active')),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:34): `('role', models.CharField(choices=[('user', 'User'), ('admin', 'Admin')], default='user', max_length=20)),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:36): `('groups', models.ManyToManyField(blank=True, help_text='The groups this user belongs to. A user will get all permissions granted to each of their groups.', related_name='user_set', related_query_name='user', to='auth.gr`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:37): `('user_permissions', models.ManyToManyField(blank=True, help_text='Specific permissions for this user.', related_name='user_set', related_query_name='user', to='auth.permission', verbose_name='user permissions')),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:40): `'verbose_name': 'user',`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:59): `('user', models.ForeignKey(on_delete=django.db.models.deletion.CASCADE, related_name='api_keys', to=settings.AUTH_USER_MODEL)),`
- [apps/accounts/migrations/0002_alter_customuser_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0002_alter_customuser_role.py:17): `choices=[("user", "User"), ("analyst", "Analyst"), ("admin", "Admin")],`
- [apps/accounts/migrations/0002_alter_customuser_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0002_alter_customuser_role.py:18): `default="user",`
- [apps/accounts/migrations/0003_userpreference.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0003_userpreference.py:45): `"user",`
- [apps/accounts/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/models.py:9): `choices=[("user", "User"), ("analyst", "Analyst"), ("admin", "Admin")],`
- ... 21 shown references truncated to first 20 matches

## `client`

- Kind: `function`
- Defined: [apps/signals/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_views.py:19)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `user`
- Decorators: `pytest.fixture`

### Static Usages

- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:9): `client = APIClient()`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:10): `resp = client.post("/api/auth/registration/", {`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:21): `client = APIClient()`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:22): `resp = client.post("/api/auth/registration/", {`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:50): `client = APIClient()`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:51): `client.credentials(HTTP_AUTHORIZATION=f"ApiKey {key.key}")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:53): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:67): `client = APIClient()`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:68): `client.credentials(HTTP_X_API_KEY=key.key)`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:70): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:84): `client = APIClient()`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:85): `client.credentials(HTTP_AUTHORIZATION=f"ApiKey {key.key}")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:87): `resp = client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:28): `SOCIALACCOUNT_PROVIDERS=_social_providers("google-client-id", "google-client-secret"),`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:41): `assert params["client_id"] == ["google-client-id"]`
- [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:15): `client = APIClient()`
- [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:16): `response = client.post("/api/auth/password/reset/", {"email": "x@y.com"})`
- [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:37): `client = APIClient()`
- [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:38): `response = client.post(`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:14): `client = APIClient()`
- ... 21 shown references truncated to first 20 matches

## `ticker`

- Kind: `function`
- Defined: [apps/signals/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_views.py:27)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `db`
- Decorators: `pytest.fixture`
- Endpoint routes: `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`

### Static Usages

- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:37): `def test_admin_stats_returns_counts(admin_client, user, ticker):`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:40): `def test_api_key_auth_with_scope_can_access_scoped_read_endpoint(user, ticker):`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:23): `ticker = Ticker.objects.create(symbol="AAPL", name="Apple")`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:24): `Watchlist.objects.create(user=user, ticker=ticker)`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:26): `ticker=ticker,`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:64): `ticker = Ticker.objects.create(symbol="MSFT", name="Microsoft")`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:65): `Watchlist.objects.create(user=user, ticker=ticker)`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:67): `ticker=ticker,`
- [apps/analytics/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/migrations/0001_initial.py:55): `"ticker",`
- [apps/analytics/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/migrations/0001_initial.py:57): `on_delete=django.db.models.deletion.CASCADE, to="tickers.ticker"`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:15): `ticker = models.ForeignKey(Ticker, on_delete=models.CASCADE)`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:35): `return f"backtest:{self.user.email}:{self.ticker.symbol}:{self.created_at:%Y%m%d}"`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:22): `ticker_symbol = serializers.CharField(source="ticker.symbol", read_only=True)`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:31): `"""Largest changes in `normalized_index` per ticker over the window."""`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:40): `.select_related("ticker")`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:58): `"ticker": latest.ticker.symbol,`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:78): `.select_related("ticker")`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:86): `"ticker": s.ticker.symbol,`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:126): `ticker = Ticker.objects.get(symbol=symbol.upper())`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:128): `raise ValueError(f"Unknown ticker: {symbol}")`
- ... 21 shown references truncated to first 20 matches

## `signal_snapshot`

- Kind: `function`
- Defined: [apps/signals/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_views.py:32)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker`
- Decorators: `pytest.fixture`

### Static Usages

- [apps/intelligence/tests/test_retrainer.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_retrainer.py:32): `signal_snapshot=snap,`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:198): `signal_snapshot=snapshot,`
- [apps/signals/management/commands/train_signal_model.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/management/commands/train_signal_model.py:40): `.select_related("signal_snapshot")`
- [apps/signals/management/commands/train_signal_model.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/management/commands/train_signal_model.py:52): `current = record.signal_snapshot`
- [apps/signals/migrations/0002_signalaccuracy.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/migrations/0002_signalaccuracy.py:35): `"signal_snapshot",`
- [apps/signals/migrations/0003_decisionlog.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/migrations/0003_decisionlog.py:30): `"signal_snapshot",`
- [apps/signals/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/models.py:69): `signal_snapshot = models.OneToOneField(`
- [apps/signals/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/models.py:82): `return f"{self.signal_snapshot.ticker.symbol}: {self.predicted} → {self.actual_direction}"`
- [apps/signals/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/models.py:86): `signal_snapshot = models.OneToOneField(`
- [apps/signals/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/serializers.py:51): `ticker_symbol = serializers.CharField(source="signal_snapshot.ticker.symbol", read_only=True)`
- [apps/signals/tasks.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tasks.py:76): `signal_snapshot=snapshot,`
- [apps/signals/tests/test_accuracy.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_accuracy.py:40): `acc = SignalAccuracy.objects.get(signal_snapshot=snapshot)`
- [apps/signals/tests/test_accuracy.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_accuracy.py:65): `assert SignalAccuracy.objects.filter(signal_snapshot=snapshot).count() == 1`
- [apps/signals/tests/test_audit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_audit.py:62): `signal_snapshot=snap,`
- [apps/signals/tests/test_decision_log_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_decision_log_permissions.py:16): `signal_snapshot=snap, ticker=ticker,`
- [apps/signals/tests/test_decision_log_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_decision_log_permissions.py:44): `signal_snapshot=snap, ticker=ticker,`
- [apps/signals/tests/test_integration.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_integration.py:73): `signal_snapshot=snapshot, ticker=ticker,`
- [apps/signals/tests/test_recent_accuracy.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_recent_accuracy.py:115): `signal_snapshot=snap,`
- [apps/signals/tests/test_train_signal_model_command.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_train_signal_model_command.py:23): `signal_snapshot=snapshot,`
- [apps/signals/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_views.py:54): `def test_signal_endpoint_includes_aggregation_fields(client, signal_snapshot):`
- ... 21 shown references truncated to first 20 matches

## `test_signal_endpoint_includes_aggregation_fields`

- Kind: `function`
- Defined: [apps/signals/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_views.py:54)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `client, signal_snapshot`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_signal_history_endpoint`

- Kind: `function`
- Defined: [apps/signals/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_views.py:68)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `client, signal_snapshot`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_signal_history_endpoint_paginated_mode`

- Kind: `function`
- Defined: [apps/signals/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_views.py:85)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `client, signal_snapshot`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_signal_accuracy_endpoint_paginated_mode`

- Kind: `function`
- Defined: [apps/signals/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_views.py:103)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `client, signal_snapshot`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_signal_explain_endpoint`

- Kind: `function`
- Defined: [apps/signals/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_views.py:122)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `client, signal_snapshot`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_signal_explain_404_when_no_signal`

- Kind: `function`
- Defined: [apps/signals/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_views.py:135)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `client, ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_indicators_endpoint`

- Kind: `function`
- Defined: [apps/signals/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_views.py:141)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `client, ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_push_signal_update_sends_to_global_group`

- Kind: `function`
- Defined: [apps/signals/tests/test_ws_push.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ws_push.py:10)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``
- Docstring: push_signal_update must broadcast to the 'signals_global' group.

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_push_signal_update_swallows_errors`

- Kind: `function`
- Defined: [apps/signals/tests/test_ws_push.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ws_push.py:28)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``
- Docstring: Redis/channel errors must not break the pipeline.

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_pipeline_calls_push_signal_update_after_compute`

- Kind: `function`
- Defined: [apps/signals/tests/test_ws_push.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ws_push.py:35)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `monkeypatch`
- Decorators: `pytest.mark.django_db`
- Docstring: Pipeline must push signal to ws/signals/ after snapshot creation.

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `push_signal_update`

- Kind: `function`
- Defined: [apps/signals/utils.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/utils.py:13)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `data`
- Docstring: Broadcast a signal update to all ws/signals/ subscribers.

### Static Usages

- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:256): `from apps.signals.utils import push_signal_update`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:258): `push_signal_update({`
- [apps/signals/tests/test_ws_push.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ws_push.py:7): `from apps.signals.utils import push_signal_update`
- [apps/signals/tests/test_ws_push.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ws_push.py:11): `"""push_signal_update must broadcast to the 'signals_global' group."""`
- [apps/signals/tests/test_ws_push.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ws_push.py:21): `push_signal_update({"ticker": "AAPL", "signal": "BUY"})`
- [apps/signals/tests/test_ws_push.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ws_push.py:31): `push_signal_update({"ticker": "AAPL"})  # should not raise`
- [apps/signals/tests/test_ws_push.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ws_push.py:41): `"apps.signals.utils.push_signal_update",`
- [apps/signals/tests/test_ws_push.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_ws_push.py:45): `from apps.signals.utils import push_signal_update as imported`

## `_strip_html`

- Kind: `function`
- Defined: [apps/social/cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/cleaner.py:50)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `text`
- Docstring: Extract visible text from HTML, falling back to the original if parsing yields nothing.

### Static Usages

- [apps/social/cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/cleaner.py:63): `text = _strip_html(text)`

## `clean_text`

- Kind: `function`
- Defined: [apps/social/cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/cleaner.py:61)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `text`

### Static Usages

- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:4): `from apps.social.cleaner import clean_text, is_quality_post`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:67): `cleaned = clean_text(content)`
- [apps/social/news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/news_stream.py:8): `from apps.social.cleaner import clean_text, is_quality_post`
- [apps/social/news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/news_stream.py:68): `cleaned = clean_text(content)`
- [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:1): `from apps.social.cleaner import clean_text, is_quality_post`
- [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:5): `result = clean_text("Check this out https://example.com/stock great stock")`
- [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:11): `result = clean_text("@TraderJoe says $AAPL will moon today")`
- [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:18): `result = clean_text("too   many    spaces")`
- [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:24): `result = clean_text("  hello world  ")`
- [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:48): `result = clean_text("$AAPL is looking strong today for investors")`
- [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:54): `result = clean_text("$MSFT and $GOOG are both bullish picks right now")`
- [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:60): `result = clean_text("Stock &amp; bonds are up &gt; 5% today")`
- [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:67): `result = clean_text("AAPL to the moon \U0001f680\U0001f680\U0001f680 great earnings")`
- [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:72): `result = clean_text("Market looking rough \U0001f43b big crash coming")`
- [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:77): `result = clean_text("Numbers going up \U0001f4c8 all green today")`
- [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:82): `result = clean_text("Numbers tanking \U0001f4c9 red everywhere today")`
- [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:87): `result = clean_text("This stock is goooood and amazzzzing for us")`
- [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:93): `result = clean_text("BUY NOW!!!!!! This is amazing!!!!! get in quick")`
- [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:98): `result = clean_text("PT is 200 and the DD looks solid for this stock")`
- [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:116): `result = clean_text("Check https://link.com for AAPL analysis $AAPL rocks")`

## `is_quality_post`

- Kind: `function`
- Defined: [apps/social/cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/cleaner.py:94)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `text, min_length, min_alpha_ratio`

### Static Usages

- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:4): `from apps.social.cleaner import clean_text, is_quality_post`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:68): `if not is_quality_post(cleaned):`
- [apps/social/news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/news_stream.py:8): `from apps.social.cleaner import clean_text, is_quality_post`
- [apps/social/news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/news_stream.py:69): `if not is_quality_post(cleaned):`
- [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:1): `from apps.social.cleaner import clean_text, is_quality_post`
- [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:29): `assert is_quality_post("This stock looks promising today") is True`
- [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:33): `assert is_quality_post("buy") is False`
- [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:37): `assert is_quality_post("") is False`
- [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:41): `assert is_quality_post("   ") is False`
- [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:104): `assert is_quality_post("123 456 789 !!! ??? ... ###") is False`
- [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:108): `assert is_quality_post("This stock has great fundamentals today") is True`
- [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:112): `assert is_quality_post("http://example.com/stock-pick") is False`

## `company_keywords`

- Kind: `function`
- Defined: [apps/social/fetchers/google_news.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/google_news.py:32)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `company_name`

### Static Usages

- [apps/social/fetchers/google_news.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/google_news.py:51): `company_matches = any(keyword in text for keyword in company_keywords(company_name))`

## `is_relevant_google_post`

- Kind: `function`
- Defined: [apps/social/fetchers/google_news.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/google_news.py:41)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `symbol, company_name, title, content`

### Static Usages

- [apps/social/fetchers/google_news.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/google_news.py:75): `if not is_relevant_google_post(symbol, company_name, title, content):`
- [apps/social/tests/test_fetchers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_fetchers.py:5): `from apps.social.fetchers.google_news import GoogleNewsFetcher, is_relevant_google_post`
- [apps/social/tests/test_fetchers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_fetchers.py:217): `assert not is_relevant_google_post(`
- [apps/social/tests/test_fetchers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_fetchers.py:223): `assert is_relevant_google_post(`
- [apps/social/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/views.py:9): `from .fetchers.google_news import is_relevant_google_post`
- [apps/social/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/views.py:80): `return is_relevant_google_post(`

## `build_google_news_query`

- Kind: `function`
- Defined: [apps/social/fetchers/google_news.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/google_news.py:58)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `symbol, company_name`

### Static Usages

- [apps/social/fetchers/google_news.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/fetchers/google_news.py:68): `url = GOOGLE_RSS_URL.format(query=build_google_news_query(symbol, company_name))`

## `test_removes_urls`

- Kind: `function`
- Defined: [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:4)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_removes_mentions`

- Kind: `function`
- Defined: [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:10)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_collapses_whitespace`

- Kind: `function`
- Defined: [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:17)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_strips_leading_trailing`

- Kind: `function`
- Defined: [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:23)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_quality_post_long_enough`

- Kind: `function`
- Defined: [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:28)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_quality_post_too_short`

- Kind: `function`
- Defined: [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:32)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_quality_post_empty`

- Kind: `function`
- Defined: [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:36)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_quality_post_only_whitespace`

- Kind: `function`
- Defined: [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:40)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_cashtag_preserved_as_ticker`

- Kind: `function`
- Defined: [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:47)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_cashtag_multiple_preserved`

- Kind: `function`
- Defined: [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:53)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_html_entities_decoded`

- Kind: `function`
- Defined: [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:59)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_rocket_emoji_maps_to_bullish`

- Kind: `function`
- Defined: [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:66)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_bear_emoji_maps_to_bearish`

- Kind: `function`
- Defined: [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:71)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_chart_up_emoji_maps_to_bullish`

- Kind: `function`
- Defined: [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:76)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_chart_down_emoji_maps_to_bearish`

- Kind: `function`
- Defined: [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:81)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_reduces_repeated_chars`

- Kind: `function`
- Defined: [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:86)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_reduces_repeated_punctuation`

- Kind: `function`
- Defined: [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:92)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_expands_financial_abbreviations`

- Kind: `function`
- Defined: [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:97)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_quality_post_rejects_low_alpha_ratio`

- Kind: `function`
- Defined: [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:103)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_quality_post_accepts_good_alpha_ratio`

- Kind: `function`
- Defined: [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:107)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_quality_post_rejects_pure_link_post`

- Kind: `function`
- Defined: [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:111)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_removes_urls_preserves_cashtags`

- Kind: `function`
- Defined: [apps/social/tests/test_cleaner.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_cleaner.py:115)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_reddit_fetcher_returns_posts`

- Kind: `function`
- Defined: [apps/social/tests/test_fetchers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_fetchers.py:41)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `mock_request, mock_post`
- Decorators: `patch('apps.social.fetchers.reddit.requests.post'), patch('apps.social.fetchers.base.requests.request')`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_reddit_fetcher_skips_on_oauth_error`

- Kind: `function`
- Defined: [apps/social/tests/test_fetchers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_fetchers.py:62)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `mock_post`
- Decorators: `patch('apps.social.fetchers.reddit.requests.post', side_effect=requests.Timeout('network error'))`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_reddit_fetcher_skips_without_credentials`

- Kind: `function`
- Defined: [apps/social/tests/test_fetchers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_fetchers.py:73)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_reddit_fetcher_public_json_fallback_without_oauth`

- Kind: `function`
- Defined: [apps/social/tests/test_fetchers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_fetchers.py:81)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `mock_request, mock_sleep`
- Decorators: `patch('apps.social.fetchers.reddit.time.sleep', return_value=None), patch('apps.social.fetchers.base.requests.request')`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_reddit_fetcher_public_json_fallback_stops_cleanly_on_429`

- Kind: `function`
- Defined: [apps/social/tests/test_fetchers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_fetchers.py:98)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `mock_request`
- Decorators: `patch('apps.social.fetchers.base.requests.request')`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_reddit_fetcher_follows_listing_pagination`

- Kind: `function`
- Defined: [apps/social/tests/test_fetchers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_fetchers.py:111)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `mock_request, mock_post`
- Decorators: `patch('apps.social.fetchers.reddit.SUBREDDITS', ['stocks']), patch('apps.social.fetchers.reddit.requests.post'), patch('apps.social.fetchers.base.requests.request')`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_stocktwits_fetcher_returns_posts`

- Kind: `function`
- Defined: [apps/social/tests/test_fetchers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_fetchers.py:174)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `mock_get`
- Decorators: `patch('apps.social.fetchers.base.requests.request')`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_stocktwits_fetcher_skips_on_error`

- Kind: `function`
- Defined: [apps/social/tests/test_fetchers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_fetchers.py:188)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `mock_get`
- Decorators: `patch('apps.social.fetchers.base.requests.request', side_effect=requests.Timeout('timeout'))`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_stocktwits_fetcher_skips_on_429`

- Kind: `function`
- Defined: [apps/social/tests/test_fetchers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_fetchers.py:196)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `mock_get, mock_sleep`
- Decorators: `patch('apps.social.fetchers.base.time.sleep', return_value=None), patch('apps.social.fetchers.base.requests.request')`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_stocktwits_fetcher_skips_malformed_json`

- Kind: `function`
- Defined: [apps/social/tests/test_fetchers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_fetchers.py:206)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `mock_get`
- Decorators: `patch('apps.social.fetchers.base.requests.request')`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_google_relevance_rejects_ambiguous_symbol_without_company_match`

- Kind: `function`
- Defined: [apps/social/tests/test_fetchers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_fetchers.py:216)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_google_fetcher_uses_company_query_and_filters_irrelevant_results`

- Kind: `function`
- Defined: [apps/social/tests/test_fetchers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_fetchers.py:232)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `mock_parse`
- Decorators: `patch('apps.social.fetchers.google_news.feedparser.parse')`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `ticker`

- Kind: `function`
- Defined: [apps/social/tests/test_models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_models.py:9)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `db`
- Decorators: `pytest.fixture`
- Endpoint routes: `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`

### Static Usages

- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:37): `def test_admin_stats_returns_counts(admin_client, user, ticker):`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:40): `def test_api_key_auth_with_scope_can_access_scoped_read_endpoint(user, ticker):`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:23): `ticker = Ticker.objects.create(symbol="AAPL", name="Apple")`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:24): `Watchlist.objects.create(user=user, ticker=ticker)`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:26): `ticker=ticker,`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:64): `ticker = Ticker.objects.create(symbol="MSFT", name="Microsoft")`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:65): `Watchlist.objects.create(user=user, ticker=ticker)`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:67): `ticker=ticker,`
- [apps/analytics/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/migrations/0001_initial.py:55): `"ticker",`
- [apps/analytics/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/migrations/0001_initial.py:57): `on_delete=django.db.models.deletion.CASCADE, to="tickers.ticker"`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:15): `ticker = models.ForeignKey(Ticker, on_delete=models.CASCADE)`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:35): `return f"backtest:{self.user.email}:{self.ticker.symbol}:{self.created_at:%Y%m%d}"`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:22): `ticker_symbol = serializers.CharField(source="ticker.symbol", read_only=True)`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:31): `"""Largest changes in `normalized_index` per ticker over the window."""`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:40): `.select_related("ticker")`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:58): `"ticker": latest.ticker.symbol,`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:78): `.select_related("ticker")`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:86): `"ticker": s.ticker.symbol,`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:126): `ticker = Ticker.objects.get(symbol=symbol.upper())`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:128): `raise ValueError(f"Unknown ticker: {symbol}")`
- ... 21 shown references truncated to first 20 matches

## `test_social_post_has_positive_prob_field`

- Kind: `function`
- Defined: [apps/social/tests/test_models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_models.py:14)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_social_post_has_negative_prob_field`

- Kind: `function`
- Defined: [apps/social/tests/test_models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_models.py:28)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_social_post_has_neutral_prob_field`

- Kind: `function`
- Defined: [apps/social/tests/test_models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_models.py:42)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_social_post_prob_fields_default_null`

- Kind: `function`
- Defined: [apps/social/tests/test_models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_models.py:56)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_social_post_backward_compatible_sentiment_score`

- Kind: `function`
- Defined: [apps/social/tests/test_models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_models.py:71)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_handle_news_creates_post_and_triggers_pipeline`

- Kind: `function`
- Defined: [apps/social/tests/test_news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_news_stream.py:15)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `mock_run_pipeline`
- Decorators: `pytest.mark.django_db, patch('apps.pipeline.pipeline.run_pipeline_for_ticker')`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_handle_news_skips_duplicate_external_id`

- Kind: `function`
- Defined: [apps/social/tests/test_news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_news_stream.py:36)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `mock_run_pipeline`
- Decorators: `pytest.mark.django_db, patch('apps.pipeline.pipeline.run_pipeline_for_ticker')`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_handle_news_allows_same_external_id_for_different_tickers`

- Kind: `function`
- Defined: [apps/social/tests/test_news_stream.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_news_stream.py:68)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `mock_run_pipeline`
- Decorators: `pytest.mark.django_db, patch('apps.pipeline.pipeline.run_pipeline_for_ticker')`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `make_post`

- Kind: `function`
- Defined: [apps/social/tests/test_social_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_social_api.py:8)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker, sentiment_label, source`

### Static Usages

- [apps/social/tests/test_social_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_social_api.py:24): `make_post(ticker)`
- [apps/social/tests/test_social_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_social_api.py:120): `make_post(ticker, source="reddit")`
- [apps/social/tests/test_social_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_social_api.py:121): `make_post(other, source="reddit")`
- [apps/social/tests/test_social_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_social_api.py:230): `make_post(ticker)`
- [apps/social/tests/test_social_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_social_api.py:248): `make_post(ticker, sentiment_label="bullish")`
- [apps/social/tests/test_social_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_social_api.py:249): `make_post(ticker, sentiment_label="bearish")`
- [apps/social/tests/test_social_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_social_api.py:250): `make_post(ticker, sentiment_label="bullish")`

## `test_social_feed_returns_posts`

- Kind: `function`
- Defined: [apps/social/tests/test_social_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_social_api.py:23)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `auth_client, ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_social_feed_orders_by_posted_at_desc_then_fetched_at`

- Kind: `function`
- Defined: [apps/social/tests/test_social_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_social_api.py:31)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `auth_client, ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_social_feed_mixed_tickers_uses_posted_at_over_latest_batch_fetch`

- Kind: `function`
- Defined: [apps/social/tests/test_social_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_social_api.py:63)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `auth_client, ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_social_feed_includes_display_content_from_cleaned_text`

- Kind: `function`
- Defined: [apps/social/tests/test_social_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_social_api.py:97)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `auth_client, ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_social_feed_symbol_filter`

- Kind: `function`
- Defined: [apps/social/tests/test_social_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_social_api.py:117)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `auth_client, ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_social_feed_source_filter_applies_before_limit`

- Kind: `function`
- Defined: [apps/social/tests/test_social_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_social_api.py:130)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `auth_client, ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_social_feed_filters_irrelevant_ambiguous_google_news`

- Kind: `function`
- Defined: [apps/social/tests/test_social_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_social_api.py:162)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `auth_client`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_global_social_feed_diversifies_unfiltered_first_page`

- Kind: `function`
- Defined: [apps/social/tests/test_social_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_social_api.py:193)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `auth_client, ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_trending_returns_list`

- Kind: `function`
- Defined: [apps/social/tests/test_social_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_social_api.py:229)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `auth_client, ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_ticker_sentiment_no_data`

- Kind: `function`
- Defined: [apps/social/tests/test_social_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_social_api.py:241)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `auth_client, ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_ticker_sentiment_with_data`

- Kind: `function`
- Defined: [apps/social/tests/test_social_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_social_api.py:247)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `auth_client, ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `user`

- Kind: `function`
- Defined: [apps/social/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_views.py:13)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `db`
- Decorators: `pytest.fixture`

### Static Usages

- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:21): `user = super().save_user(request, sociallogin, form)`
- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:22): `user.role = "user"`
- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:23): `user.save(update_fields=["role"])`
- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:27): `Portfolio.objects.get_or_create(user=user, defaults={"cash": Decimal("100000.00")})`
- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:28): `return user`
- [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:24): `.select_related("user")`
- [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:36): `return (api_key.user, api_key)`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:26): `('is_superuser', models.BooleanField(default=False, help_text='Designates that this user has all permissions without explicitly assigning them.', verbose_name='superuser status')),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:27): `('username', models.CharField(error_messages={'unique': 'A user with that username already exists.'}, help_text='Required. 150 characters or fewer. Letters, digits and @/./+/-/_ only.', max_length=150, unique=True, valid`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:30): `('is_staff', models.BooleanField(default=False, help_text='Designates whether the user can log into this admin site.', verbose_name='staff status')),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:31): `('is_active', models.BooleanField(default=True, help_text='Designates whether this user should be treated as active. Unselect this instead of deleting accounts.', verbose_name='active')),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:34): `('role', models.CharField(choices=[('user', 'User'), ('admin', 'Admin')], default='user', max_length=20)),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:36): `('groups', models.ManyToManyField(blank=True, help_text='The groups this user belongs to. A user will get all permissions granted to each of their groups.', related_name='user_set', related_query_name='user', to='auth.gr`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:37): `('user_permissions', models.ManyToManyField(blank=True, help_text='Specific permissions for this user.', related_name='user_set', related_query_name='user', to='auth.permission', verbose_name='user permissions')),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:40): `'verbose_name': 'user',`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:59): `('user', models.ForeignKey(on_delete=django.db.models.deletion.CASCADE, related_name='api_keys', to=settings.AUTH_USER_MODEL)),`
- [apps/accounts/migrations/0002_alter_customuser_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0002_alter_customuser_role.py:17): `choices=[("user", "User"), ("analyst", "Analyst"), ("admin", "Admin")],`
- [apps/accounts/migrations/0002_alter_customuser_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0002_alter_customuser_role.py:18): `default="user",`
- [apps/accounts/migrations/0003_userpreference.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0003_userpreference.py:45): `"user",`
- [apps/accounts/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/models.py:9): `choices=[("user", "User"), ("analyst", "Analyst"), ("admin", "Admin")],`
- ... 21 shown references truncated to first 20 matches

## `client`

- Kind: `function`
- Defined: [apps/social/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_views.py:20)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `user`
- Decorators: `pytest.fixture`

### Static Usages

- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:9): `client = APIClient()`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:10): `resp = client.post("/api/auth/registration/", {`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:21): `client = APIClient()`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:22): `resp = client.post("/api/auth/registration/", {`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:50): `client = APIClient()`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:51): `client.credentials(HTTP_AUTHORIZATION=f"ApiKey {key.key}")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:53): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:67): `client = APIClient()`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:68): `client.credentials(HTTP_X_API_KEY=key.key)`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:70): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:84): `client = APIClient()`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:85): `client.credentials(HTTP_AUTHORIZATION=f"ApiKey {key.key}")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:87): `resp = client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:28): `SOCIALACCOUNT_PROVIDERS=_social_providers("google-client-id", "google-client-secret"),`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:41): `assert params["client_id"] == ["google-client-id"]`
- [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:15): `client = APIClient()`
- [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:16): `response = client.post("/api/auth/password/reset/", {"email": "x@y.com"})`
- [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:37): `client = APIClient()`
- [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:38): `response = client.post(`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:14): `client = APIClient()`
- ... 21 shown references truncated to first 20 matches

## `ticker`

- Kind: `function`
- Defined: [apps/social/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_views.py:28)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `db`
- Decorators: `pytest.fixture`
- Endpoint routes: `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`

### Static Usages

- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:37): `def test_admin_stats_returns_counts(admin_client, user, ticker):`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:40): `def test_api_key_auth_with_scope_can_access_scoped_read_endpoint(user, ticker):`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:23): `ticker = Ticker.objects.create(symbol="AAPL", name="Apple")`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:24): `Watchlist.objects.create(user=user, ticker=ticker)`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:26): `ticker=ticker,`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:64): `ticker = Ticker.objects.create(symbol="MSFT", name="Microsoft")`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:65): `Watchlist.objects.create(user=user, ticker=ticker)`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:67): `ticker=ticker,`
- [apps/analytics/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/migrations/0001_initial.py:55): `"ticker",`
- [apps/analytics/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/migrations/0001_initial.py:57): `on_delete=django.db.models.deletion.CASCADE, to="tickers.ticker"`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:15): `ticker = models.ForeignKey(Ticker, on_delete=models.CASCADE)`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:35): `return f"backtest:{self.user.email}:{self.ticker.symbol}:{self.created_at:%Y%m%d}"`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:22): `ticker_symbol = serializers.CharField(source="ticker.symbol", read_only=True)`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:31): `"""Largest changes in `normalized_index` per ticker over the window."""`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:40): `.select_related("ticker")`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:58): `"ticker": latest.ticker.symbol,`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:78): `.select_related("ticker")`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:86): `"ticker": s.ticker.symbol,`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:126): `ticker = Ticker.objects.get(symbol=symbol.upper())`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:128): `raise ValueError(f"Unknown ticker: {symbol}")`
- ... 21 shown references truncated to first 20 matches

## `test_list_posts_for_ticker`

- Kind: `function`
- Defined: [apps/social/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_views.py:33)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `client, ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_list_posts_for_ticker_orders_by_fetched_at`

- Kind: `function`
- Defined: [apps/social/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_views.py:50)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `client, ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_posts_deduplicated_within_same_ticker_source_external_id`

- Kind: `function`
- Defined: [apps/social/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_views.py:77)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_posts_allow_same_source_external_id_across_different_tickers`

- Kind: `function`
- Defined: [apps/social/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/tests/test_views.py:98)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `evaluate_strategies_for_event`

- Kind: `function`
- Defined: [apps/strategies/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/engine.py:39)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `event_type, payload`
- Docstring: Evaluate active rules for one market/signal event and persist execution rows.

### Static Usages

- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:172): `from apps.strategies.engine import evaluate_strategies_for_event`
- [apps/pipeline/pipeline.py](/home/super_user_zakaria/Dev/pfa/backend/apps/pipeline/pipeline.py:174): `evaluate_strategies_for_event(SIGNAL_GENERATED, {`
- [apps/signals/alerts.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/alerts.py:77): `from apps.strategies.engine import evaluate_strategies_for_event`
- [apps/signals/alerts.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/alerts.py:79): `evaluate_strategies_for_event(ALERT_CREATED, {`
- [apps/strategies/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/tests/test_views.py:6): `from apps.strategies.engine import evaluate_strategies_for_event`
- [apps/strategies/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/tests/test_views.py:217): `executions = evaluate_strategies_for_event("signal_generated", {`

## `build_evaluation_context`

- Kind: `function`
- Defined: [apps/strategies/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/engine.py:96)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `ticker, payload`

### Static Usages

- [apps/strategies/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/engine.py:51): `context = build_evaluation_context(ticker, payload)`

## `evaluate_rule`

- Kind: `function`
- Defined: [apps/strategies/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/engine.py:144)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `rule, context`

### Static Usages

- [apps/strategies/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/engine.py:63): `matched, condition_results = evaluate_rule(rule, context)`

## `execute_actions`

- Kind: `function`
- Defined: [apps/strategies/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/engine.py:160)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `rule, context`

### Static Usages

- [apps/strategies/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/engine.py:64): `actions_taken = execute_actions(rule, context) if matched else []`

## `_evaluate_condition`

- Kind: `function`
- Defined: [apps/strategies/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/engine.py:170)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `condition, context`

### Static Usages

- [apps/strategies/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/engine.py:149): `results = [_evaluate_condition(condition, context) for condition in conditions]`

## `_compare`

- Kind: `function`
- Defined: [apps/strategies/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/engine.py:183)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `actual, operator, expected, field`

### Static Usages

- [apps/strategies/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/engine.py:173): `matched = _compare(actual, condition.operator, expected, condition.field)`

## `_to_decimal`

- Kind: `function`
- Defined: [apps/strategies/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/engine.py:216)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `value`

### Static Usages

- [apps/strategies/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/engine.py:103): `context["mood"] = _mood_from_sentiment(_to_decimal(sentiment))`
- [apps/strategies/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/engine.py:187): `left = _to_decimal(actual)`
- [apps/strategies/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/engine.py:188): `right = _to_decimal(expected)`

## `_mood_from_sentiment`

- Kind: `function`
- Defined: [apps/strategies/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/engine.py:223)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `sentiment`

### Static Usages

- [apps/strategies/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/engine.py:103): `context["mood"] = _mood_from_sentiment(_to_decimal(sentiment))`

## `recent_health`

- Kind: `function`
- Defined: [apps/strategies/engine.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/engine.py:237)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `last_execution, active`

### Static Usages

- [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:4): `from .engine import NUMERIC_FIELDS, recent_health`
- [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:124): `return recent_health(_last_execution(obj), obj.is_active)`

## `_last_execution`

- Kind: `function`
- Defined: [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:183)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `obj`

### Static Usages

- [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:95): `execution = _last_execution(obj)`
- [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:116): `execution = _last_execution(obj)`
- [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:120): `execution = _last_execution(obj)`
- [apps/strategies/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/serializers.py:124): `return recent_health(_last_execution(obj), obj.is_active)`

## `user`

- Kind: `function`
- Defined: [apps/strategies/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/tests/test_views.py:11)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `db`
- Decorators: `pytest.fixture`

### Static Usages

- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:21): `user = super().save_user(request, sociallogin, form)`
- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:22): `user.role = "user"`
- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:23): `user.save(update_fields=["role"])`
- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:27): `Portfolio.objects.get_or_create(user=user, defaults={"cash": Decimal("100000.00")})`
- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:28): `return user`
- [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:24): `.select_related("user")`
- [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:36): `return (api_key.user, api_key)`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:26): `('is_superuser', models.BooleanField(default=False, help_text='Designates that this user has all permissions without explicitly assigning them.', verbose_name='superuser status')),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:27): `('username', models.CharField(error_messages={'unique': 'A user with that username already exists.'}, help_text='Required. 150 characters or fewer. Letters, digits and @/./+/-/_ only.', max_length=150, unique=True, valid`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:30): `('is_staff', models.BooleanField(default=False, help_text='Designates whether the user can log into this admin site.', verbose_name='staff status')),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:31): `('is_active', models.BooleanField(default=True, help_text='Designates whether this user should be treated as active. Unselect this instead of deleting accounts.', verbose_name='active')),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:34): `('role', models.CharField(choices=[('user', 'User'), ('admin', 'Admin')], default='user', max_length=20)),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:36): `('groups', models.ManyToManyField(blank=True, help_text='The groups this user belongs to. A user will get all permissions granted to each of their groups.', related_name='user_set', related_query_name='user', to='auth.gr`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:37): `('user_permissions', models.ManyToManyField(blank=True, help_text='Specific permissions for this user.', related_name='user_set', related_query_name='user', to='auth.permission', verbose_name='user permissions')),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:40): `'verbose_name': 'user',`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:59): `('user', models.ForeignKey(on_delete=django.db.models.deletion.CASCADE, related_name='api_keys', to=settings.AUTH_USER_MODEL)),`
- [apps/accounts/migrations/0002_alter_customuser_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0002_alter_customuser_role.py:17): `choices=[("user", "User"), ("analyst", "Analyst"), ("admin", "Admin")],`
- [apps/accounts/migrations/0002_alter_customuser_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0002_alter_customuser_role.py:18): `default="user",`
- [apps/accounts/migrations/0003_userpreference.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0003_userpreference.py:45): `"user",`
- [apps/accounts/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/models.py:9): `choices=[("user", "User"), ("analyst", "Analyst"), ("admin", "Admin")],`
- ... 21 shown references truncated to first 20 matches

## `other_user`

- Kind: `function`
- Defined: [apps/strategies/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/tests/test_views.py:18)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `db`
- Decorators: `pytest.fixture`

### Static Usages

- [apps/strategies/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/tests/test_views.py:62): `def test_user_isolation(self, auth_client, other_user):`
- [apps/strategies/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/tests/test_views.py:63): `StrategyRule.objects.create(user=other_user, name="Other's rule")`

## `ticker`

- Kind: `function`
- Defined: [apps/strategies/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/tests/test_views.py:25)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `db`
- Decorators: `pytest.fixture`
- Endpoint routes: `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`

### Static Usages

- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:37): `def test_admin_stats_returns_counts(admin_client, user, ticker):`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:40): `def test_api_key_auth_with_scope_can_access_scoped_read_endpoint(user, ticker):`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:23): `ticker = Ticker.objects.create(symbol="AAPL", name="Apple")`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:24): `Watchlist.objects.create(user=user, ticker=ticker)`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:26): `ticker=ticker,`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:64): `ticker = Ticker.objects.create(symbol="MSFT", name="Microsoft")`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:65): `Watchlist.objects.create(user=user, ticker=ticker)`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:67): `ticker=ticker,`
- [apps/analytics/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/migrations/0001_initial.py:55): `"ticker",`
- [apps/analytics/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/migrations/0001_initial.py:57): `on_delete=django.db.models.deletion.CASCADE, to="tickers.ticker"`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:15): `ticker = models.ForeignKey(Ticker, on_delete=models.CASCADE)`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:35): `return f"backtest:{self.user.email}:{self.ticker.symbol}:{self.created_at:%Y%m%d}"`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:22): `ticker_symbol = serializers.CharField(source="ticker.symbol", read_only=True)`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:31): `"""Largest changes in `normalized_index` per ticker over the window."""`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:40): `.select_related("ticker")`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:58): `"ticker": latest.ticker.symbol,`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:78): `.select_related("ticker")`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:86): `"ticker": s.ticker.symbol,`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:126): `ticker = Ticker.objects.get(symbol=symbol.upper())`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:128): `raise ValueError(f"Unknown ticker: {symbol}")`
- ... 21 shown references truncated to first 20 matches

## `auth_client`

- Kind: `function`
- Defined: [apps/strategies/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/tests/test_views.py:31)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `user`
- Decorators: `pytest.fixture`

### Static Usages

- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:31): `def test_admin_stats_requires_admin(auth_client):`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:32): `resp = auth_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:7): `def test_create_api_key_returns_raw_key_once(auth_client):`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:8): `resp = auth_client.post("/api/auth/api-keys/", {`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:22): `def test_list_and_revoke_api_key(auth_client):`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:23): `create_resp = auth_client.post("/api/auth/api-keys/", {`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:30): `list_resp = auth_client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:34): `del_resp = auth_client.delete(f"/api/auth/api-keys/{key_id}/")`
- [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:9): `def test_password_change_url_resolves(self, auth_client):`
- [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:10): `response = auth_client.post("/api/auth/password/change/", {})`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:37): `def test_auth_get_autocreates_default_row(self, auth_client, user):`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:38): `response = auth_client.get(self.URL)`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:49): `def test_patch_updates_fields(self, auth_client, user):`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:51): `response = auth_client.patch(`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:58): `def test_patch_invalid_theme_returns_400(self, auth_client, user):`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:60): `response = auth_client.patch(self.URL, {"theme": "neon"}, format="json")`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:64): `def test_patch_invalid_digest_returns_400(self, auth_client, user):`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:66): `response = auth_client.patch(`
- [apps/accounts/tests/test_user_profile.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_profile.py:8): `def test_get_includes_profile_name_fields(self, auth_client, user):`
- [apps/accounts/tests/test_user_profile.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_profile.py:13): `response = auth_client.get(self.URL)`
- ... 21 shown references truncated to first 20 matches

## `test_ticker_has_sector_field`

- Kind: `function`
- Defined: [apps/tickers/tests/test_models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/tests/test_models.py:7)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_ticker_sector_defaults_blank`

- Kind: `function`
- Defined: [apps/tickers/tests/test_models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/tests/test_models.py:13)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `user`

- Kind: `function`
- Defined: [apps/tickers/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/tests/test_views.py:10)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `db`
- Decorators: `pytest.fixture`

### Static Usages

- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:21): `user = super().save_user(request, sociallogin, form)`
- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:22): `user.role = "user"`
- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:23): `user.save(update_fields=["role"])`
- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:27): `Portfolio.objects.get_or_create(user=user, defaults={"cash": Decimal("100000.00")})`
- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:28): `return user`
- [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:24): `.select_related("user")`
- [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:36): `return (api_key.user, api_key)`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:26): `('is_superuser', models.BooleanField(default=False, help_text='Designates that this user has all permissions without explicitly assigning them.', verbose_name='superuser status')),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:27): `('username', models.CharField(error_messages={'unique': 'A user with that username already exists.'}, help_text='Required. 150 characters or fewer. Letters, digits and @/./+/-/_ only.', max_length=150, unique=True, valid`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:30): `('is_staff', models.BooleanField(default=False, help_text='Designates whether the user can log into this admin site.', verbose_name='staff status')),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:31): `('is_active', models.BooleanField(default=True, help_text='Designates whether this user should be treated as active. Unselect this instead of deleting accounts.', verbose_name='active')),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:34): `('role', models.CharField(choices=[('user', 'User'), ('admin', 'Admin')], default='user', max_length=20)),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:36): `('groups', models.ManyToManyField(blank=True, help_text='The groups this user belongs to. A user will get all permissions granted to each of their groups.', related_name='user_set', related_query_name='user', to='auth.gr`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:37): `('user_permissions', models.ManyToManyField(blank=True, help_text='Specific permissions for this user.', related_name='user_set', related_query_name='user', to='auth.permission', verbose_name='user permissions')),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:40): `'verbose_name': 'user',`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:59): `('user', models.ForeignKey(on_delete=django.db.models.deletion.CASCADE, related_name='api_keys', to=settings.AUTH_USER_MODEL)),`
- [apps/accounts/migrations/0002_alter_customuser_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0002_alter_customuser_role.py:17): `choices=[("user", "User"), ("analyst", "Analyst"), ("admin", "Admin")],`
- [apps/accounts/migrations/0002_alter_customuser_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0002_alter_customuser_role.py:18): `default="user",`
- [apps/accounts/migrations/0003_userpreference.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0003_userpreference.py:45): `"user",`
- [apps/accounts/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/models.py:9): `choices=[("user", "User"), ("analyst", "Analyst"), ("admin", "Admin")],`
- ... 21 shown references truncated to first 20 matches

## `client`

- Kind: `function`
- Defined: [apps/tickers/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/tests/test_views.py:17)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `user`
- Decorators: `pytest.fixture`

### Static Usages

- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:9): `client = APIClient()`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:10): `resp = client.post("/api/auth/registration/", {`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:21): `client = APIClient()`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:22): `resp = client.post("/api/auth/registration/", {`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:50): `client = APIClient()`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:51): `client.credentials(HTTP_AUTHORIZATION=f"ApiKey {key.key}")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:53): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:67): `client = APIClient()`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:68): `client.credentials(HTTP_X_API_KEY=key.key)`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:70): `resp = client.get("/api/signals/recent/?limit=1")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:84): `client = APIClient()`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:85): `client.credentials(HTTP_AUTHORIZATION=f"ApiKey {key.key}")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:87): `resp = client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:28): `SOCIALACCOUNT_PROVIDERS=_social_providers("google-client-id", "google-client-secret"),`
- [apps/accounts/tests/test_oauth_redirect.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_oauth_redirect.py:41): `assert params["client_id"] == ["google-client-id"]`
- [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:15): `client = APIClient()`
- [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:16): `response = client.post("/api/auth/password/reset/", {"email": "x@y.com"})`
- [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:37): `client = APIClient()`
- [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:38): `response = client.post(`
- [apps/accounts/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_permissions.py:14): `client = APIClient()`
- ... 21 shown references truncated to first 20 matches

## `test_list_tickers_empty`

- Kind: `function`
- Defined: [apps/tickers/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/tests/test_views.py:25)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `client`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_create_ticker`

- Kind: `function`
- Defined: [apps/tickers/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/tests/test_views.py:32)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `client`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_create_ticker_duplicate_returns_400`

- Kind: `function`
- Defined: [apps/tickers/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/tests/test_views.py:39)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `client`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_get_ticker`

- Kind: `function`
- Defined: [apps/tickers/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/tests/test_views.py:46)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `client`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_delete_ticker`

- Kind: `function`
- Defined: [apps/tickers/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/tests/test_views.py:54)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `client`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_get_nonexistent_ticker_returns_404`

- Kind: `function`
- Defined: [apps/tickers/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/tests/test_views.py:62)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `client`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_search_tickers_by_symbol`

- Kind: `function`
- Defined: [apps/tickers/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/tests/test_views.py:68)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `auth_client`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `test_search_tickers_by_name`

- Kind: `function`
- Defined: [apps/tickers/tests/test_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/tests/test_views.py:78)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `auth_client`
- Decorators: `pytest.mark.django_db`

### Static Usages

- No direct textual references found. This can still be used by Django/DRF/Channels/Celery dynamically; check `framework-called-declarations.md` and `endpoint-view-mapping.md`.

## `user`

- Kind: `function`
- Defined: [apps/tickers/tests/test_watchlist.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/tests/test_watchlist.py:10)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `db`
- Decorators: `pytest.fixture`

### Static Usages

- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:21): `user = super().save_user(request, sociallogin, form)`
- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:22): `user.role = "user"`
- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:23): `user.save(update_fields=["role"])`
- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:27): `Portfolio.objects.get_or_create(user=user, defaults={"cash": Decimal("100000.00")})`
- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:28): `return user`
- [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:24): `.select_related("user")`
- [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:36): `return (api_key.user, api_key)`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:26): `('is_superuser', models.BooleanField(default=False, help_text='Designates that this user has all permissions without explicitly assigning them.', verbose_name='superuser status')),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:27): `('username', models.CharField(error_messages={'unique': 'A user with that username already exists.'}, help_text='Required. 150 characters or fewer. Letters, digits and @/./+/-/_ only.', max_length=150, unique=True, valid`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:30): `('is_staff', models.BooleanField(default=False, help_text='Designates whether the user can log into this admin site.', verbose_name='staff status')),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:31): `('is_active', models.BooleanField(default=True, help_text='Designates whether this user should be treated as active. Unselect this instead of deleting accounts.', verbose_name='active')),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:34): `('role', models.CharField(choices=[('user', 'User'), ('admin', 'Admin')], default='user', max_length=20)),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:36): `('groups', models.ManyToManyField(blank=True, help_text='The groups this user belongs to. A user will get all permissions granted to each of their groups.', related_name='user_set', related_query_name='user', to='auth.gr`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:37): `('user_permissions', models.ManyToManyField(blank=True, help_text='Specific permissions for this user.', related_name='user_set', related_query_name='user', to='auth.permission', verbose_name='user permissions')),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:40): `'verbose_name': 'user',`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:59): `('user', models.ForeignKey(on_delete=django.db.models.deletion.CASCADE, related_name='api_keys', to=settings.AUTH_USER_MODEL)),`
- [apps/accounts/migrations/0002_alter_customuser_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0002_alter_customuser_role.py:17): `choices=[("user", "User"), ("analyst", "Analyst"), ("admin", "Admin")],`
- [apps/accounts/migrations/0002_alter_customuser_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0002_alter_customuser_role.py:18): `default="user",`
- [apps/accounts/migrations/0003_userpreference.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0003_userpreference.py:45): `"user",`
- [apps/accounts/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/models.py:9): `choices=[("user", "User"), ("analyst", "Analyst"), ("admin", "Admin")],`
- ... 21 shown references truncated to first 20 matches

## `auth_client`

- Kind: `function`
- Defined: [apps/tickers/tests/test_watchlist.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/tests/test_watchlist.py:17)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `user`
- Decorators: `pytest.fixture`

### Static Usages

- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:31): `def test_admin_stats_requires_admin(auth_client):`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:32): `resp = auth_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:7): `def test_create_api_key_returns_raw_key_once(auth_client):`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:8): `resp = auth_client.post("/api/auth/api-keys/", {`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:22): `def test_list_and_revoke_api_key(auth_client):`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:23): `create_resp = auth_client.post("/api/auth/api-keys/", {`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:30): `list_resp = auth_client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:34): `del_resp = auth_client.delete(f"/api/auth/api-keys/{key_id}/")`
- [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:9): `def test_password_change_url_resolves(self, auth_client):`
- [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:10): `response = auth_client.post("/api/auth/password/change/", {})`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:37): `def test_auth_get_autocreates_default_row(self, auth_client, user):`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:38): `response = auth_client.get(self.URL)`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:49): `def test_patch_updates_fields(self, auth_client, user):`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:51): `response = auth_client.patch(`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:58): `def test_patch_invalid_theme_returns_400(self, auth_client, user):`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:60): `response = auth_client.patch(self.URL, {"theme": "neon"}, format="json")`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:64): `def test_patch_invalid_digest_returns_400(self, auth_client, user):`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:66): `response = auth_client.patch(`
- [apps/accounts/tests/test_user_profile.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_profile.py:8): `def test_get_includes_profile_name_fields(self, auth_client, user):`
- [apps/accounts/tests/test_user_profile.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_profile.py:13): `response = auth_client.get(self.URL)`
- ... 21 shown references truncated to first 20 matches

## `ticker`

- Kind: `function`
- Defined: [apps/tickers/tests/test_watchlist.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/tests/test_watchlist.py:25)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `db`
- Decorators: `pytest.fixture`
- Endpoint routes: `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`

### Static Usages

- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:37): `def test_admin_stats_returns_counts(admin_client, user, ticker):`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:40): `def test_api_key_auth_with_scope_can_access_scoped_read_endpoint(user, ticker):`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:23): `ticker = Ticker.objects.create(symbol="AAPL", name="Apple")`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:24): `Watchlist.objects.create(user=user, ticker=ticker)`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:26): `ticker=ticker,`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:64): `ticker = Ticker.objects.create(symbol="MSFT", name="Microsoft")`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:65): `Watchlist.objects.create(user=user, ticker=ticker)`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:67): `ticker=ticker,`
- [apps/analytics/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/migrations/0001_initial.py:55): `"ticker",`
- [apps/analytics/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/migrations/0001_initial.py:57): `on_delete=django.db.models.deletion.CASCADE, to="tickers.ticker"`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:15): `ticker = models.ForeignKey(Ticker, on_delete=models.CASCADE)`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:35): `return f"backtest:{self.user.email}:{self.ticker.symbol}:{self.created_at:%Y%m%d}"`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:22): `ticker_symbol = serializers.CharField(source="ticker.symbol", read_only=True)`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:31): `"""Largest changes in `normalized_index` per ticker over the window."""`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:40): `.select_related("ticker")`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:58): `"ticker": latest.ticker.symbol,`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:78): `.select_related("ticker")`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:86): `"ticker": s.ticker.symbol,`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:126): `ticker = Ticker.objects.get(symbol=symbol.upper())`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:128): `raise ValueError(f"Unknown ticker: {symbol}")`
- ... 21 shown references truncated to first 20 matches

## `user`

- Kind: `function`
- Defined: [conftest.py](/home/super_user_zakaria/Dev/pfa/backend/conftest.py:13)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `db`
- Decorators: `pytest.fixture`

### Static Usages

- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:21): `user = super().save_user(request, sociallogin, form)`
- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:22): `user.role = "user"`
- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:23): `user.save(update_fields=["role"])`
- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:27): `Portfolio.objects.get_or_create(user=user, defaults={"cash": Decimal("100000.00")})`
- [apps/accounts/adapters.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/adapters.py:28): `return user`
- [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:24): `.select_related("user")`
- [apps/accounts/authentication.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/authentication.py:36): `return (api_key.user, api_key)`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:26): `('is_superuser', models.BooleanField(default=False, help_text='Designates that this user has all permissions without explicitly assigning them.', verbose_name='superuser status')),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:27): `('username', models.CharField(error_messages={'unique': 'A user with that username already exists.'}, help_text='Required. 150 characters or fewer. Letters, digits and @/./+/-/_ only.', max_length=150, unique=True, valid`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:30): `('is_staff', models.BooleanField(default=False, help_text='Designates whether the user can log into this admin site.', verbose_name='staff status')),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:31): `('is_active', models.BooleanField(default=True, help_text='Designates whether this user should be treated as active. Unselect this instead of deleting accounts.', verbose_name='active')),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:34): `('role', models.CharField(choices=[('user', 'User'), ('admin', 'Admin')], default='user', max_length=20)),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:36): `('groups', models.ManyToManyField(blank=True, help_text='The groups this user belongs to. A user will get all permissions granted to each of their groups.', related_name='user_set', related_query_name='user', to='auth.gr`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:37): `('user_permissions', models.ManyToManyField(blank=True, help_text='Specific permissions for this user.', related_name='user_set', related_query_name='user', to='auth.permission', verbose_name='user permissions')),`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:40): `'verbose_name': 'user',`
- [apps/accounts/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0001_initial.py:59): `('user', models.ForeignKey(on_delete=django.db.models.deletion.CASCADE, related_name='api_keys', to=settings.AUTH_USER_MODEL)),`
- [apps/accounts/migrations/0002_alter_customuser_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0002_alter_customuser_role.py:17): `choices=[("user", "User"), ("analyst", "Analyst"), ("admin", "Admin")],`
- [apps/accounts/migrations/0002_alter_customuser_role.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0002_alter_customuser_role.py:18): `default="user",`
- [apps/accounts/migrations/0003_userpreference.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/migrations/0003_userpreference.py:45): `"user",`
- [apps/accounts/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/models.py:9): `choices=[("user", "User"), ("analyst", "Analyst"), ("admin", "Admin")],`
- ... 21 shown references truncated to first 20 matches

## `admin_user`

- Kind: `function`
- Defined: [conftest.py](/home/super_user_zakaria/Dev/pfa/backend/conftest.py:20)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `db`
- Decorators: `pytest.fixture`

### Static Usages

- [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:31): `def test_volume_forecast_returns_503_when_timesfm_unavailable(monkeypatch, admin_user):`
- [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:37): `force_authenticate(req, user=admin_user)`
- [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:45): `def test_volume_forecast_returns_400_for_insufficient_history(admin_user):`
- [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:48): `force_authenticate(req, user=admin_user)`
- [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:55): `def test_volume_forecast_returns_200_with_mocked_forecast(monkeypatch, admin_user):`
- [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:66): `force_authenticate(req, user=admin_user)`
- [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:75): `def test_volume_forecast_does_not_cache_error_responses(monkeypatch, admin_user):`
- [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:80): `force_authenticate(req, user=admin_user)`
- [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:121): `def test_breadth_forecast_returns_history_for_supported_windows(monkeypatch, admin_user, window):`
- [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:128): `force_authenticate(req, user=admin_user)`
- [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:139): `def test_breadth_forecast_returns_503_when_timesfm_unavailable(monkeypatch, admin_user):`
- [apps/analytics/tests/test_forecast_views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_forecast_views.py:145): `force_authenticate(req, user=admin_user)`
- [apps/signals/tests/test_audit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_audit.py:11): `def admin_user(db):`
- [apps/signals/tests/test_audit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_audit.py:25): `def admin_client(admin_user):`
- [apps/signals/tests/test_audit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_audit.py:27): `token = RefreshToken.for_user(admin_user)`
- [conftest.py](/home/super_user_zakaria/Dev/pfa/backend/conftest.py:35): `def admin_client(admin_user):`
- [conftest.py](/home/super_user_zakaria/Dev/pfa/backend/conftest.py:37): `token = RefreshToken.for_user(admin_user)`

## `auth_client`

- Kind: `function`
- Defined: [conftest.py](/home/super_user_zakaria/Dev/pfa/backend/conftest.py:27)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `user`
- Decorators: `pytest.fixture`

### Static Usages

- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:31): `def test_admin_stats_requires_admin(auth_client):`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:32): `resp = auth_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:7): `def test_create_api_key_returns_raw_key_once(auth_client):`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:8): `resp = auth_client.post("/api/auth/api-keys/", {`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:22): `def test_list_and_revoke_api_key(auth_client):`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:23): `create_resp = auth_client.post("/api/auth/api-keys/", {`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:30): `list_resp = auth_client.get("/api/auth/api-keys/")`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:34): `del_resp = auth_client.delete(f"/api/auth/api-keys/{key_id}/")`
- [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:9): `def test_password_change_url_resolves(self, auth_client):`
- [apps/accounts/tests/test_password_endpoints.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_password_endpoints.py:10): `response = auth_client.post("/api/auth/password/change/", {})`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:37): `def test_auth_get_autocreates_default_row(self, auth_client, user):`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:38): `response = auth_client.get(self.URL)`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:49): `def test_patch_updates_fields(self, auth_client, user):`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:51): `response = auth_client.patch(`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:58): `def test_patch_invalid_theme_returns_400(self, auth_client, user):`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:60): `response = auth_client.patch(self.URL, {"theme": "neon"}, format="json")`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:64): `def test_patch_invalid_digest_returns_400(self, auth_client, user):`
- [apps/accounts/tests/test_user_preferences.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_preferences.py:66): `response = auth_client.patch(`
- [apps/accounts/tests/test_user_profile.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_profile.py:8): `def test_get_includes_profile_name_fields(self, auth_client, user):`
- [apps/accounts/tests/test_user_profile.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_profile.py:13): `response = auth_client.get(self.URL)`
- ... 21 shown references truncated to first 20 matches

## `admin_client`

- Kind: `function`
- Defined: [conftest.py](/home/super_user_zakaria/Dev/pfa/backend/conftest.py:35)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `admin_user`
- Decorators: `pytest.fixture`

### Static Usages

- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:37): `def test_admin_stats_returns_counts(admin_client, user, ticker):`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:38): `resp = admin_client.get("/api/auth/admin/stats/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:48): `def test_admin_user_list(admin_client, user):`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:49): `resp = admin_client.get("/api/auth/admin/users/")`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:56): `def test_admin_user_update_role(admin_client, user):`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:57): `resp = admin_client.patch(f"/api/auth/admin/users/{user.id}/", {"role": "admin"})`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:64): `def test_admin_user_delete(admin_client, user):`
- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:66): `resp = admin_client.delete(f"/api/auth/admin/users/{user_id}/")`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:18): `def test_admin_200(self, admin_client):`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:19): `assert admin_client.get(self.URL).status_code == 200`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:32): `def test_admin_200(self, admin_client):`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:33): `assert admin_client.get(self.URL).status_code == 200`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:51): `def test_admin_200(self, admin_client, ticker):`
- [apps/intelligence/tests/test_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/tests/test_permissions.py:57): `assert admin_client.patch(self._url(flag.pk)).status_code == 200`
- [apps/signals/tests/test_audit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_audit.py:25): `def admin_client(admin_user):`
- [apps/signals/tests/test_audit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_audit.py:42): `def test_admin_can_list_decisions(self, admin_client):`
- [apps/signals/tests/test_audit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_audit.py:43): `resp = admin_client.get("/api/audit/decisions/")`
- [apps/signals/tests/test_audit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_audit.py:55): `def test_list_is_paginated_and_filterable(self, admin_client):`
- [apps/signals/tests/test_audit.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_audit.py:70): `resp = admin_client.get("/api/audit/decisions/?ticker=AAPL&signal=BUY&method=rule_based&page=1")`
- [apps/signals/tests/test_consumer_auth.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/tests/test_consumer_auth.py:25): `async def test_signals_ws_accepts_valid_jwt(admin_client):`
- ... 21 shown references truncated to first 20 matches

## `analyst_user`

- Kind: `function`
- Defined: [conftest.py](/home/super_user_zakaria/Dev/pfa/backend/conftest.py:43)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `db`
- Decorators: `pytest.fixture`

### Static Usages

- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:117): `def test_get_list_only_own_runs(self, analyst_client, analyst_user, deterministic_setup):`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:120): `user=analyst_user, ticker=ticker, strategy="signal",`
- [conftest.py](/home/super_user_zakaria/Dev/pfa/backend/conftest.py:51): `def analyst_client(analyst_user):`
- [conftest.py](/home/super_user_zakaria/Dev/pfa/backend/conftest.py:53): `token = RefreshToken.for_user(analyst_user)`

## `analyst_client`

- Kind: `function`
- Defined: [conftest.py](/home/super_user_zakaria/Dev/pfa/backend/conftest.py:51)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `analyst_user`
- Decorators: `pytest.fixture`

### Static Usages

- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:104): `def test_analyst_post_creates_run(self, analyst_client, deterministic_setup):`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:111): `response = analyst_client.post(self.URL, body, format="json")`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:117): `def test_get_list_only_own_runs(self, analyst_client, analyst_user, deterministic_setup):`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:131): `response = analyst_client.get(self.URL)`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:137): `def test_get_detail_other_user_404(self, analyst_client, deterministic_setup):`
- [apps/analytics/tests/test_backtest.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_backtest.py:146): `assert analyst_client.get(f"{self.URL}{run.pk}/").status_code == 404`
- [apps/analytics/tests/test_bulk_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_bulk_export.py:16): `def test_analyst_200(self, analyst_client):`
- [apps/analytics/tests/test_bulk_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_bulk_export.py:17): `assert analyst_client.get(self.URL).status_code == 200`
- [apps/analytics/tests/test_bulk_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_bulk_export.py:19): `def test_returns_signals_for_listed_symbols(self, analyst_client):`
- [apps/analytics/tests/test_bulk_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_bulk_export.py:27): `response = analyst_client.get(self.URL + "?symbols=AAPL,MSFT&include=signals")`
- [apps/analytics/tests/test_bulk_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_bulk_export.py:34): `def test_csv_format(self, analyst_client):`
- [apps/analytics/tests/test_bulk_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_bulk_export.py:36): `response = analyst_client.get(self.URL + "?symbols=AAPL&format=csv&include=signals")`
- [apps/analytics/tests/test_correlation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_correlation.py:27): `def test_requires_at_least_two_symbols(self, analyst_client):`
- [apps/analytics/tests/test_correlation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_correlation.py:28): `assert analyst_client.get(self.URL + "?symbols=AAPL").status_code == 400`
- [apps/analytics/tests/test_correlation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_correlation.py:30): `def test_too_many_symbols_returns_400(self, analyst_client):`
- [apps/analytics/tests/test_correlation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_correlation.py:32): `assert analyst_client.get(f"{self.URL}?symbols={sym}").status_code == 400`
- [apps/analytics/tests/test_correlation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_correlation.py:34): `def test_returns_matrix(self, analyst_client):`
- [apps/analytics/tests/test_correlation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_correlation.py:39): `response = analyst_client.get(self.URL + "?symbols=AAPL,MSFT&window=30d&metric=price")`
- [apps/analytics/tests/test_correlation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_correlation.py:47): `def test_flat_series_returns_null_cell(self, analyst_client):`
- [apps/analytics/tests/test_correlation.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/tests/test_correlation.py:53): `response = analyst_client.get(self.URL + "?symbols=AAPL,MSFT&window=30d&metric=price")`
- ... 21 shown references truncated to first 20 matches

## `ticker`

- Kind: `function`
- Defined: [conftest.py](/home/super_user_zakaria/Dev/pfa/backend/conftest.py:59)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `db`
- Decorators: `pytest.fixture`
- Endpoint routes: `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`, `api/`

### Static Usages

- [apps/accounts/tests/test_admin_api.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_admin_api.py:37): `def test_admin_stats_returns_counts(admin_client, user, ticker):`
- [apps/accounts/tests/test_api_keys.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_api_keys.py:40): `def test_api_key_auth_with_scope_can_access_scoped_read_endpoint(user, ticker):`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:23): `ticker = Ticker.objects.create(symbol="AAPL", name="Apple")`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:24): `Watchlist.objects.create(user=user, ticker=ticker)`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:26): `ticker=ticker,`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:64): `ticker = Ticker.objects.create(symbol="MSFT", name="Microsoft")`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:65): `Watchlist.objects.create(user=user, ticker=ticker)`
- [apps/accounts/tests/test_user_scope_permissions.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/tests/test_user_scope_permissions.py:67): `ticker=ticker,`
- [apps/analytics/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/migrations/0001_initial.py:55): `"ticker",`
- [apps/analytics/migrations/0001_initial.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/migrations/0001_initial.py:57): `on_delete=django.db.models.deletion.CASCADE, to="tickers.ticker"`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:15): `ticker = models.ForeignKey(Ticker, on_delete=models.CASCADE)`
- [apps/analytics/models.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/models.py:35): `return f"backtest:{self.user.email}:{self.ticker.symbol}:{self.created_at:%Y%m%d}"`
- [apps/analytics/serializers.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/serializers.py:22): `ticker_symbol = serializers.CharField(source="ticker.symbol", read_only=True)`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:31): `"""Largest changes in `normalized_index` per ticker over the window."""`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:40): `.select_related("ticker")`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:58): `"ticker": latest.ticker.symbol,`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:78): `.select_related("ticker")`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:86): `"ticker": s.ticker.symbol,`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:126): `ticker = Ticker.objects.get(symbol=symbol.upper())`
- [apps/analytics/services.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/services.py:128): `raise ValueError(f"Unknown ticker: {symbol}")`
- ... 21 shown references truncated to first 20 matches

## `seeded_portfolio`

- Kind: `function`
- Defined: [conftest.py](/home/super_user_zakaria/Dev/pfa/backend/conftest.py:64)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `user`
- Decorators: `pytest.fixture`

### Static Usages

- [apps/export/tests/test_global_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/tests/test_global_export.py:10): `def test_signals_export_json(auth_client, user, ticker, seeded_portfolio):`
- [apps/export/tests/test_global_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/tests/test_global_export.py:24): `def test_signals_export_csv(auth_client, user, ticker, seeded_portfolio):`
- [apps/export/tests/test_global_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/tests/test_global_export.py:32): `def test_portfolio_export_json(auth_client, user, ticker, seeded_portfolio):`
- [apps/export/tests/test_global_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/tests/test_global_export.py:34): `portfolio=seeded_portfolio, ticker=ticker,`
- [apps/export/tests/test_global_export.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/tests/test_global_export.py:43): `def test_portfolio_export_csv(auth_client, user, ticker, seeded_portfolio):`
- [apps/portfolio/tests/test_summary.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_summary.py:10): `def test_summary_returns_correct_shape(auth_client, seeded_portfolio):`
- [apps/portfolio/tests/test_summary.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_summary.py:19): `def test_summary_cash_only_no_positions(auth_client, seeded_portfolio):`
- [apps/portfolio/tests/test_summary.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_summary.py:29): `def test_summary_with_position_and_price(auth_client, user, seeded_portfolio, ticker):`
- [apps/portfolio/tests/test_summary.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_summary.py:34): `portfolio=seeded_portfolio, ticker=ticker, quantity=10, avg_price=Decimal("100.00")`
- [apps/portfolio/tests/test_summary.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_summary.py:44): `def test_trades_list_empty(auth_client, seeded_portfolio):`
- [apps/portfolio/tests/test_summary.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_summary.py:51): `def test_trades_list_returns_trades(auth_client, user, seeded_portfolio, ticker):`
- [apps/portfolio/tests/test_summary.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/tests/test_summary.py:53): `portfolio=seeded_portfolio, ticker=ticker,`

## `main`

- Kind: `function`
- Defined: [manage.py](/home/super_user_zakaria/Dev/pfa/backend/manage.py:6)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- [manage.py](/home/super_user_zakaria/Dev/pfa/backend/manage.py:16): `main()`
- [scripts/adhoc/social_endpoints_probe.py](/home/super_user_zakaria/Dev/pfa/backend/scripts/adhoc/social_endpoints_probe.py:93): `def main() -> int:`
- [scripts/adhoc/social_endpoints_probe.py](/home/super_user_zakaria/Dev/pfa/backend/scripts/adhoc/social_endpoints_probe.py:123): `sys.exit(main())`

## `fmt`

- Kind: `function`
- Defined: [scripts/adhoc/check_realtime.py](/home/super_user_zakaria/Dev/pfa/backend/scripts/adhoc/check_realtime.py:76)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `dt`

### Static Usages

- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:56): `fmt = request.query_params.get("format", "json")`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:124): `if fmt == "csv":`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:163): `fmt = request.query_params.get("format", "json")`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:190): `if fmt == "csv":`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:241): `fmt = request.query_params.get("format", "json")`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:316): `if fmt == "csv":`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:350): `fmt = request.query_params.get("format", "json")`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:355): `if fmt == "csv":`
- [apps/export/views.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/views.py:381): `if fmt == "csv":`
- [scripts/adhoc/check_realtime.py](/home/super_user_zakaria/Dev/pfa/backend/scripts/adhoc/check_realtime.py:83): `sig_age   = fmt(sig.created_at if sig else None)`
- [scripts/adhoc/check_realtime.py](/home/super_user_zakaria/Dev/pfa/backend/scripts/adhoc/check_realtime.py:84): `post_age  = fmt(post.fetched_at if post else None)`
- [scripts/adhoc/check_realtime.py](/home/super_user_zakaria/Dev/pfa/backend/scripts/adhoc/check_realtime.py:85): `price_age = fmt(price.timestamp if price else None)`

## `test_ws`

- Kind: `function`
- Defined: [scripts/adhoc/scratch_ws.py](/home/super_user_zakaria/Dev/pfa/backend/scripts/adhoc/scratch_ws.py:5)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- [scripts/adhoc/scratch_ws.py](/home/super_user_zakaria/Dev/pfa/backend/scripts/adhoc/scratch_ws.py:17): `asyncio.run(test_ws())`

## `parse_args`

- Kind: `function`
- Defined: [scripts/adhoc/social_endpoints_probe.py](/home/super_user_zakaria/Dev/pfa/backend/scripts/adhoc/social_endpoints_probe.py:30)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- [scripts/adhoc/social_endpoints_probe.py](/home/super_user_zakaria/Dev/pfa/backend/scripts/adhoc/social_endpoints_probe.py:36): `return parser.parse_args()`
- [scripts/adhoc/social_endpoints_probe.py](/home/super_user_zakaria/Dev/pfa/backend/scripts/adhoc/social_endpoints_probe.py:94): `args = parse_args()`

## `fetch_json`

- Kind: `function`
- Defined: [scripts/adhoc/social_endpoints_probe.py](/home/super_user_zakaria/Dev/pfa/backend/scripts/adhoc/social_endpoints_probe.py:39)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `url, token`

### Static Usages

- [scripts/adhoc/social_endpoints_probe.py](/home/super_user_zakaria/Dev/pfa/backend/scripts/adhoc/social_endpoints_probe.py:107): `status, payload = fetch_json(url, token=args.token)`

## `summarize_rows`

- Kind: `function`
- Defined: [scripts/adhoc/social_endpoints_probe.py](/home/super_user_zakaria/Dev/pfa/backend/scripts/adhoc/social_endpoints_probe.py:60)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `name, rows, top`

### Static Usages

- [scripts/adhoc/social_endpoints_probe.py](/home/super_user_zakaria/Dev/pfa/backend/scripts/adhoc/social_endpoints_probe.py:112): `summarize_rows(name, payload, args.top)`

## `main`

- Kind: `function`
- Defined: [scripts/adhoc/social_endpoints_probe.py](/home/super_user_zakaria/Dev/pfa/backend/scripts/adhoc/social_endpoints_probe.py:93)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: ``

### Static Usages

- [manage.py](/home/super_user_zakaria/Dev/pfa/backend/manage.py:6): `def main():`
- [manage.py](/home/super_user_zakaria/Dev/pfa/backend/manage.py:16): `main()`
- [scripts/adhoc/social_endpoints_probe.py](/home/super_user_zakaria/Dev/pfa/backend/scripts/adhoc/social_endpoints_probe.py:123): `sys.exit(main())`

## `days_ago`

- Kind: `function`
- Defined: [seed.py](/home/super_user_zakaria/Dev/pfa/backend/seed.py:21)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `n, jitter_hours`

### Static Usages

- [seed.py](/home/super_user_zakaria/Dev/pfa/backend/seed.py:218): `posted = days_ago(rnd.randint(0, 59), jitter_hours=23)`
- [seed.py](/home/super_user_zakaria/Dev/pfa/backend/seed.py:258): `ts = days_ago(day, jitter_hours=22)`
- [seed.py](/home/super_user_zakaria/Dev/pfa/backend/seed.py:384): `created_at=days_ago(rnd.randint(0, 30), jitter_hours=20),`
- [seed.py](/home/super_user_zakaria/Dev/pfa/backend/seed.py:399): `w_start = days_ago(day + 3)`
- [seed.py](/home/super_user_zakaria/Dev/pfa/backend/seed.py:400): `w_end   = days_ago(day)`
- [seed.py](/home/super_user_zakaria/Dev/pfa/backend/seed.py:427): `detected_at=days_ago(rnd.randint(0, 20), jitter_hours=18),`
- [seed.py](/home/super_user_zakaria/Dev/pfa/backend/seed.py:436): `started = days_ago(rnd.randint(2, 30))`
- [seed.py](/home/super_user_zakaria/Dev/pfa/backend/seed.py:591): `triggered_at=days_ago(rnd.randint(0, 30), jitter_hours=20),`
- [seed.py](/home/super_user_zakaria/Dev/pfa/backend/seed.py:611): `w_start = days_ago(60)`
- [seed.py](/home/super_user_zakaria/Dev/pfa/backend/seed.py:612): `w_end   = days_ago(5)`

## `rand_float`

- Kind: `function`
- Defined: [seed.py](/home/super_user_zakaria/Dev/pfa/backend/seed.py:24)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `lo, hi, decimals`

### Static Usages

- [seed.py](/home/super_user_zakaria/Dev/pfa/backend/seed.py:203): `score   = rand_float(0.35, 0.95, 4)`
- [seed.py](/home/super_user_zakaria/Dev/pfa/backend/seed.py:204): `pos, neg, neu = rand_float(0.5, 0.95), rand_float(0.02, 0.2), rand_float(0.02, 0.2)`
- [seed.py](/home/super_user_zakaria/Dev/pfa/backend/seed.py:208): `score   = rand_float(-0.95, -0.25, 4)`
- [seed.py](/home/super_user_zakaria/Dev/pfa/backend/seed.py:209): `pos, neg, neu = rand_float(0.02, 0.2), rand_float(0.5, 0.95), rand_float(0.02, 0.2)`
- [seed.py](/home/super_user_zakaria/Dev/pfa/backend/seed.py:213): `score   = rand_float(-0.2, 0.2, 4)`
- [seed.py](/home/super_user_zakaria/Dev/pfa/backend/seed.py:214): `pos, neg, neu = rand_float(0.2, 0.4), rand_float(0.2, 0.4), rand_float(0.3, 0.6)`
- [seed.py](/home/super_user_zakaria/Dev/pfa/backend/seed.py:276): `conf   = rand_float(0.52, 0.96) if method != "rule_based" else None`
- [seed.py](/home/super_user_zakaria/Dev/pfa/backend/seed.py:287): `time_decay_score=round(rand_float(0.3, 0.9), 4),`
- [seed.py](/home/super_user_zakaria/Dev/pfa/backend/seed.py:288): `source_weighted_score=round(rand_float(0.3, 0.9), 4),`
- [seed.py](/home/super_user_zakaria/Dev/pfa/backend/seed.py:380): `sentiment=rand_float(-1, 1),`
- [seed.py](/home/super_user_zakaria/Dev/pfa/backend/seed.py:381): `momentum=rand_float(-1, 1),`
- [seed.py](/home/super_user_zakaria/Dev/pfa/backend/seed.py:382): `consistency=rand_float(0, 1),`
- [seed.py](/home/super_user_zakaria/Dev/pfa/backend/seed.py:405): `confidence=rand_float(0.55, 0.97),`
- [seed.py](/home/super_user_zakaria/Dev/pfa/backend/seed.py:424): `confidence=rand_float(0.6, 0.98),`
- [seed.py](/home/super_user_zakaria/Dev/pfa/backend/seed.py:440): `old_accuracy=rand_float(0.48, 0.72),`
- [seed.py](/home/super_user_zakaria/Dev/pfa/backend/seed.py:441): `new_accuracy=rand_float(0.62, 0.88),`
- [seed.py](/home/super_user_zakaria/Dev/pfa/backend/seed.py:613): `win_rate = rand_float(0.38, 0.72)`
- [seed.py](/home/super_user_zakaria/Dev/pfa/backend/seed.py:622): `sharpe=rand_float(-0.5, 2.8),`
- [seed.py](/home/super_user_zakaria/Dev/pfa/backend/seed.py:623): `max_drawdown=rand_float(-0.35, -0.03),`
- [seed.py](/home/super_user_zakaria/Dev/pfa/backend/seed.py:624): `total_return=rand_float(-0.25, 0.85),`
- ... 21 shown references truncated to first 20 matches

## `clamp`

- Kind: `function`
- Defined: [seed.py](/home/super_user_zakaria/Dev/pfa/backend/seed.py:27)
- Use case: Project Python declaration. See definition, docstring, and usages below.
- Signature args: `v, lo, hi`

### Static Usages

- [seed.py](/home/super_user_zakaria/Dev/pfa/backend/seed.py:228): `positive_prob=round(clamp(pos, 0, 1), 4),`
- [seed.py](/home/super_user_zakaria/Dev/pfa/backend/seed.py:229): `negative_prob=round(clamp(neg, 0, 1), 4),`
- [seed.py](/home/super_user_zakaria/Dev/pfa/backend/seed.py:230): `neutral_prob=round(clamp(neu, 0, 1), 4),`
- [seed.py](/home/super_user_zakaria/Dev/pfa/backend/seed.py:259): `sentiment = clamp(rnd.gauss(sentiment_bias, 0.25), -1, 1)`
- [seed.py](/home/super_user_zakaria/Dev/pfa/backend/seed.py:260): `momentum  = clamp(rnd.gauss(0, 0.35), -1, 1)`
- [seed.py](/home/super_user_zakaria/Dev/pfa/backend/seed.py:261): `consist   = clamp(abs(rnd.gauss(0.5, 0.2)), 0, 1)`
- [seed.py](/home/super_user_zakaria/Dev/pfa/backend/seed.py:263): `pos_c     = int(total * clamp(rnd.gauss(0.45, 0.2), 0, 1))`
- [seed.py](/home/super_user_zakaria/Dev/pfa/backend/seed.py:264): `neg_c     = int(total * clamp(rnd.gauss(0.3, 0.15), 0, 1))`
- [seed.py](/home/super_user_zakaria/Dev/pfa/backend/seed.py:266): `br        = round(clamp(pos_c / max(total, 1), 0, 1), 4)`
- [seed.py](/home/super_user_zakaria/Dev/pfa/backend/seed.py:286): `normalized_index=round(clamp(sentiment * 0.5 + momentum * 0.3 + consist * 0.2, -1, 1), 4),`

