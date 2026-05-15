# Endpoints

Static extraction from `urls.py` and `routing.py` files.

Use Obsidian search for route fragments, view names, or app names.

## `login/`

- Kind: `path`
- Target: `LoginView.as_view()`
- Defined: [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:26)

## `user/`

- Kind: `path`
- Target: `UserDetailsView.as_view()`
- Defined: [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:27)

## `logout/`

- Kind: `path`
- Target: `LogoutView.as_view()`
- Defined: [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:28)

## `token/refresh/`

- Kind: `path`
- Target: `get_refresh_view().as_view()`
- Defined: [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:29)

## `registration/`

- Kind: `path`
- Target: `include('dj_rest_auth.registration.urls')`
- Defined: [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:30)

## `github/`

- Kind: `path`
- Target: `GitHubLogin.as_view()`
- Defined: [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:31)

## `github/redirect/`

- Kind: `path`
- Target: `GitHubOAuthRedirectView.as_view()`
- Defined: [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:32)

## `google/`

- Kind: `path`
- Target: `GoogleLogin.as_view()`
- Defined: [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:33)

## `google/redirect/`

- Kind: `path`
- Target: `GoogleOAuthRedirectView.as_view()`
- Defined: [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:34)

## `password/change/`

- Kind: `path`
- Target: `PasswordChangeView.as_view()`
- Defined: [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:36)

## `password/reset/`

- Kind: `path`
- Target: `PasswordResetView.as_view()`
- Defined: [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:37)

## `password/reset/confirm/`

- Kind: `path`
- Target: `PasswordResetConfirmView.as_view()`
- Defined: [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:38)

## `preferences/`

- Kind: `path`
- Target: `UserPreferenceView.as_view()`
- Defined: [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:40)

## `api-keys/`

- Kind: `path`
- Target: `APIKeyListCreateView.as_view()`
- Defined: [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:41)

## `api-keys/<int:pk>/`

- Kind: `path`
- Target: `APIKeyRevokeView.as_view()`
- Defined: [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:42)

## `admin/users/`

- Kind: `path`
- Target: `AdminUserListView.as_view()`
- Defined: [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:44)

## `admin/users/<int:pk>/`

- Kind: `path`
- Target: `AdminUserDetailView.as_view()`
- Defined: [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:45)

## `admin/stats/`

- Kind: `path`
- Target: `AdminStatsView.as_view()`
- Defined: [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:46)

## `top-movers/`

- Kind: `path`
- Target: `TopMoversView.as_view()`
- Defined: [apps/analytics/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/urls.py:16)

## `forecast/volume/`

- Kind: `path`
- Target: `VolumeForecastView.as_view()`
- Defined: [apps/analytics/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/urls.py:17)

## `forecast/breadth/`

- Kind: `path`
- Target: `BreadthForecastView.as_view()`
- Defined: [apps/analytics/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/urls.py:18)

## `sentiment-leaderboard/`

- Kind: `path`
- Target: `SentimentLeaderboardView.as_view()`
- Defined: [apps/analytics/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/urls.py:20)

## `correlation/`

- Kind: `path`
- Target: `CorrelationView.as_view()`
- Defined: [apps/analytics/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/urls.py:21)

## `sector-rollup/`

- Kind: `path`
- Target: `SectorRollupView.as_view()`
- Defined: [apps/analytics/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/urls.py:22)

## `signal-heatmap/`

- Kind: `path`
- Target: `SignalHeatmapView.as_view()`
- Defined: [apps/analytics/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/urls.py:23)

## `backtest/`

- Kind: `path`
- Target: `BacktestRunListCreateView.as_view()`
- Defined: [apps/analytics/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/urls.py:24)

## `backtest/<int:pk>/`

- Kind: `path`
- Target: `BacktestRunDetailView.as_view()`
- Defined: [apps/analytics/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/urls.py:25)

## `signals/`

- Kind: `path`
- Target: `GlobalSignalExportView.as_view()`
- Defined: [apps/export/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/urls.py:6)

## `portfolio/`

- Kind: `path`
- Target: `PortfolioExportView.as_view()`
- Defined: [apps/export/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/urls.py:7)

## `bulk/`

- Kind: `path`
- Target: `BulkExportView.as_view()`
- Defined: [apps/export/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/urls.py:8)

## `<str:symbol>/`

- Kind: `path`
- Target: `TickerExportView.as_view()`
- Defined: [apps/export/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/urls.py:9)

## `flags/`

- Kind: `path`
- Target: `ManipulationFlagListView.as_view()`
- Defined: [apps/intelligence/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/urls.py:11)

## `flags/<int:pk>/review/`

- Kind: `path`
- Target: `ManipulationFlagReviewView.as_view()`
- Defined: [apps/intelligence/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/urls.py:12)

## `retrain-logs/`

- Kind: `path`
- Target: `RetrainLogListView.as_view()`
- Defined: [apps/intelligence/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/urls.py:13)

## `mood/`

- Kind: `path`
- Target: `MoodSnapshotListView.as_view()`
- Defined: [apps/intelligence/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/urls.py:14)

## `ws/market/(?P<ticker>[A-Z]+)/$`

- Kind: `re_path`
- Target: `MarketConsumer.as_asgi()`
- Defined: [apps/market/routing.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/routing.py:6)

## `market/clock/`

- Kind: `path`
- Target: `MarketClockView.as_view()`
- Defined: [apps/market/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/urls.py:6)

## `tickers/<str:symbol>/prices/`

- Kind: `path`
- Target: `TickerPriceListView.as_view()`
- Defined: [apps/market/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/urls.py:7)

## `tickers/<str:symbol>/indicators/`

- Kind: `path`
- Target: `TickerIndicatorsView.as_view()`
- Defined: [apps/market/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/urls.py:8)

## `tickers/<str:symbol>/quote/`

- Kind: `path`
- Target: `TickerQuoteView.as_view()`
- Defined: [apps/market/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/urls.py:9)

## `portfolio/`

- Kind: `path`
- Target: `PortfolioView.as_view()`
- Defined: [apps/portfolio/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/urls.py:6)

## `portfolio/buy/`

- Kind: `path`
- Target: `BuyView.as_view()`
- Defined: [apps/portfolio/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/urls.py:7)

## `portfolio/sell/`

- Kind: `path`
- Target: `SellView.as_view()`
- Defined: [apps/portfolio/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/urls.py:8)

## `portfolio/summary/`

- Kind: `path`
- Target: `PortfolioSummaryView.as_view()`
- Defined: [apps/portfolio/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/urls.py:9)

## `portfolio/trades/`

- Kind: `path`
- Target: `TradeListView.as_view()`
- Defined: [apps/portfolio/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/urls.py:10)

## `ws/signals/$`

- Kind: `re_path`
- Target: `consumers.SignalConsumer.as_asgi()`
- Defined: [apps/signals/routing.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/routing.py:5)

## `tickers/<str:symbol>/signal/`

- Kind: `path`
- Target: `TickerSignalView.as_view()`
- Defined: [apps/signals/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/urls.py:17)

## `tickers/<str:symbol>/signal/history/`

- Kind: `path`
- Target: `TickerSignalHistoryView.as_view()`
- Defined: [apps/signals/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/urls.py:18)

## `tickers/<str:symbol>/signal/explain/`

- Kind: `path`
- Target: `TickerSignalExplainView.as_view()`
- Defined: [apps/signals/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/urls.py:19)

## `tickers/<str:symbol>/signal/accuracy/`

- Kind: `path`
- Target: `TickerSignalAccuracyView.as_view()`
- Defined: [apps/signals/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/urls.py:20)

## `alerts/`

- Kind: `path`
- Target: `AlertListView.as_view()`
- Defined: [apps/signals/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/urls.py:21)

## `alerts/<int:pk>/resolve/`

- Kind: `path`
- Target: `AlertResolveView.as_view()`
- Defined: [apps/signals/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/urls.py:22)

## `audit/decisions/`

- Kind: `path`
- Target: `DecisionLogListView.as_view()`
- Defined: [apps/signals/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/urls.py:23)

## `audit/decisions/<int:pk>/`

- Kind: `path`
- Target: `DecisionLogDetailView.as_view()`
- Defined: [apps/signals/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/urls.py:24)

## `signals/recent/`

- Kind: `path`
- Target: `RecentSignalsView.as_view()`
- Defined: [apps/signals/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/urls.py:25)

## `signals/accuracy/global/`

- Kind: `path`
- Target: `GlobalAccuracyView.as_view()`
- Defined: [apps/signals/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/urls.py:26)

## `tickers/<str:symbol>/posts/`

- Kind: `path`
- Target: `TickerPostListView.as_view()`
- Defined: [apps/social/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/urls.py:6)

## `social/feed/`

- Kind: `path`
- Target: `SocialFeedView.as_view()`
- Defined: [apps/social/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/urls.py:7)

## `social/trending/`

- Kind: `path`
- Target: `TrendingView.as_view()`
- Defined: [apps/social/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/urls.py:8)

## `tickers/<str:symbol>/social/sentiment/`

- Kind: `path`
- Target: `TickerSentimentView.as_view()`
- Defined: [apps/social/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/urls.py:9)

## ``

- Kind: `path`
- Target: `StrategyListCreateView.as_view()`
- Defined: [apps/strategies/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/urls.py:11)

## `<int:pk>/`

- Kind: `path`
- Target: `StrategyDetailView.as_view()`
- Defined: [apps/strategies/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/urls.py:12)

## `<int:pk>/toggle/`

- Kind: `path`
- Target: `StrategyToggleView.as_view()`
- Defined: [apps/strategies/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/urls.py:13)

## `<int:pk>/executions/`

- Kind: `path`
- Target: `StrategyExecutionListView.as_view()`
- Defined: [apps/strategies/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/urls.py:14)

## `tickers/`

- Kind: `path`
- Target: `TickerListCreateView.as_view()`
- Defined: [apps/tickers/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/urls.py:12)

## `tickers/<str:symbol>/mood/`

- Kind: `path`
- Target: `TickerMoodView.as_view()`
- Defined: [apps/tickers/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/urls.py:13)

## `tickers/<str:symbol>/`

- Kind: `path`
- Target: `TickerDetailView.as_view()`
- Defined: [apps/tickers/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/urls.py:14)

## `watchlist/`

- Kind: `path`
- Target: `WatchlistListCreateView.as_view()`
- Defined: [apps/tickers/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/urls.py:15)

## `watchlist/<str:symbol>/`

- Kind: `path`
- Target: `WatchlistDeleteView.as_view()`
- Defined: [apps/tickers/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/urls.py:16)

## `admin/`

- Kind: `path`
- Target: `admin.site.urls`
- Defined: [config/urls.py](/home/super_user_zakaria/Dev/pfa/backend/config/urls.py:5)

## `api/auth/`

- Kind: `path`
- Target: `include('apps.accounts.urls')`
- Defined: [config/urls.py](/home/super_user_zakaria/Dev/pfa/backend/config/urls.py:6)

## `api/`

- Kind: `path`
- Target: `include('apps.tickers.urls')`
- Defined: [config/urls.py](/home/super_user_zakaria/Dev/pfa/backend/config/urls.py:7)

## `api/`

- Kind: `path`
- Target: `include('apps.social.urls')`
- Defined: [config/urls.py](/home/super_user_zakaria/Dev/pfa/backend/config/urls.py:8)

## `api/`

- Kind: `path`
- Target: `include('apps.market.urls')`
- Defined: [config/urls.py](/home/super_user_zakaria/Dev/pfa/backend/config/urls.py:9)

## `api/`

- Kind: `path`
- Target: `include('apps.signals.urls')`
- Defined: [config/urls.py](/home/super_user_zakaria/Dev/pfa/backend/config/urls.py:10)

## `api/`

- Kind: `path`
- Target: `include('apps.portfolio.urls')`
- Defined: [config/urls.py](/home/super_user_zakaria/Dev/pfa/backend/config/urls.py:11)

## `api/export/`

- Kind: `path`
- Target: `include('apps.export.urls')`
- Defined: [config/urls.py](/home/super_user_zakaria/Dev/pfa/backend/config/urls.py:12)

## `api/strategies/`

- Kind: `path`
- Target: `include('apps.strategies.urls')`
- Defined: [config/urls.py](/home/super_user_zakaria/Dev/pfa/backend/config/urls.py:13)

## `api/intelligence/`

- Kind: `path`
- Target: `include('apps.intelligence.urls')`
- Defined: [config/urls.py](/home/super_user_zakaria/Dev/pfa/backend/config/urls.py:14)

## `api/analytics/`

- Kind: `path`
- Target: `include('apps.analytics.urls')`
- Defined: [config/urls.py](/home/super_user_zakaria/Dev/pfa/backend/config/urls.py:15)
