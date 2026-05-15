# Endpoint View Mapping

Routes mapped to view/consumer declarations. These are entrypoints called by Django URL routing or Channels routing.

## `login/`

- Target: `LoginView.as_view()`
- Route defined: [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:26)

## `user/`

- Target: `UserDetailsView.as_view()`
- Route defined: [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:27)

## `logout/`

- Target: `LogoutView.as_view()`
- Route defined: [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:28)

## `token/refresh/`

- Target: `get_refresh_view().as_view()`
- Route defined: [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:29)

## `registration/`

- Target: `include('dj_rest_auth.registration.urls')`
- Route defined: [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:30)

## `github/`

- Target: `GitHubLogin.as_view()`
- Route defined: [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:31)

## `github/redirect/`

- Target: `GitHubOAuthRedirectView.as_view()`
- Route defined: [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:32)

## `google/`

- Target: `GoogleLogin.as_view()`
- Route defined: [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:33)

## `google/redirect/`

- Target: `GoogleOAuthRedirectView.as_view()`
- Route defined: [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:34)

## `password/change/`

- Target: `PasswordChangeView.as_view()`
- Route defined: [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:36)

## `password/reset/`

- Target: `PasswordResetView.as_view()`
- Route defined: [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:37)

## `password/reset/confirm/`

- Target: `PasswordResetConfirmView.as_view()`
- Route defined: [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:38)

## `preferences/`

- Target: `UserPreferenceView.as_view()`
- Route defined: [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:40)

## `api-keys/`

- Target: `APIKeyListCreateView.as_view()`
- Route defined: [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:41)

## `api-keys/<int:pk>/`

- Target: `APIKeyRevokeView.as_view()`
- Route defined: [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:42)

## `admin/users/`

- Target: `AdminUserListView.as_view()`
- Route defined: [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:44)

## `admin/users/<int:pk>/`

- Target: `AdminUserDetailView.as_view()`
- Route defined: [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:45)

## `admin/stats/`

- Target: `AdminStatsView.as_view()`
- Route defined: [apps/accounts/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/accounts/urls.py:46)

## `top-movers/`

- Target: `TopMoversView.as_view()`
- Route defined: [apps/analytics/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/urls.py:16)

## `forecast/volume/`

- Target: `VolumeForecastView.as_view()`
- Route defined: [apps/analytics/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/urls.py:17)

## `forecast/breadth/`

- Target: `BreadthForecastView.as_view()`
- Route defined: [apps/analytics/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/urls.py:18)

## `sentiment-leaderboard/`

- Target: `SentimentLeaderboardView.as_view()`
- Route defined: [apps/analytics/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/urls.py:20)

## `correlation/`

- Target: `CorrelationView.as_view()`
- Route defined: [apps/analytics/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/urls.py:21)

## `sector-rollup/`

- Target: `SectorRollupView.as_view()`
- Route defined: [apps/analytics/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/urls.py:22)

## `signal-heatmap/`

- Target: `SignalHeatmapView.as_view()`
- Route defined: [apps/analytics/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/urls.py:23)

## `backtest/`

- Target: `BacktestRunListCreateView.as_view()`
- Route defined: [apps/analytics/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/urls.py:24)

## `backtest/<int:pk>/`

- Target: `BacktestRunDetailView.as_view()`
- Route defined: [apps/analytics/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/analytics/urls.py:25)

## `signals/`

- Target: `GlobalSignalExportView.as_view()`
- Route defined: [apps/export/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/urls.py:6)

## `portfolio/`

- Target: `PortfolioExportView.as_view()`
- Route defined: [apps/export/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/urls.py:7)

## `bulk/`

- Target: `BulkExportView.as_view()`
- Route defined: [apps/export/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/urls.py:8)

## `<str:symbol>/`

- Target: `TickerExportView.as_view()`
- Route defined: [apps/export/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/export/urls.py:9)

## `flags/`

- Target: `ManipulationFlagListView.as_view()`
- Route defined: [apps/intelligence/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/urls.py:11)

## `flags/<int:pk>/review/`

- Target: `ManipulationFlagReviewView.as_view()`
- Route defined: [apps/intelligence/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/urls.py:12)

## `retrain-logs/`

- Target: `RetrainLogListView.as_view()`
- Route defined: [apps/intelligence/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/urls.py:13)

## `mood/`

- Target: `MoodSnapshotListView.as_view()`
- Route defined: [apps/intelligence/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/intelligence/urls.py:14)

## `ws/market/(?P<ticker>[A-Z]+)/$`

- Target: `MarketConsumer.as_asgi()`
- Route defined: [apps/market/routing.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/routing.py:6)

## `market/clock/`

- Target: `MarketClockView.as_view()`
- Route defined: [apps/market/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/urls.py:6)

## `tickers/<str:symbol>/prices/`

- Target: `TickerPriceListView.as_view()`
- Route defined: [apps/market/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/urls.py:7)

## `tickers/<str:symbol>/indicators/`

- Target: `TickerIndicatorsView.as_view()`
- Route defined: [apps/market/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/urls.py:8)

## `tickers/<str:symbol>/quote/`

- Target: `TickerQuoteView.as_view()`
- Route defined: [apps/market/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/market/urls.py:9)

## `portfolio/`

- Target: `PortfolioView.as_view()`
- Route defined: [apps/portfolio/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/urls.py:6)

## `portfolio/buy/`

- Target: `BuyView.as_view()`
- Route defined: [apps/portfolio/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/urls.py:7)

## `portfolio/sell/`

- Target: `SellView.as_view()`
- Route defined: [apps/portfolio/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/urls.py:8)

## `portfolio/summary/`

- Target: `PortfolioSummaryView.as_view()`
- Route defined: [apps/portfolio/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/urls.py:9)

## `portfolio/trades/`

- Target: `TradeListView.as_view()`
- Route defined: [apps/portfolio/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/portfolio/urls.py:10)

## `ws/signals/$`

- Target: `consumers.SignalConsumer.as_asgi()`
- Route defined: [apps/signals/routing.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/routing.py:5)

## `tickers/<str:symbol>/signal/`

- Target: `TickerSignalView.as_view()`
- Route defined: [apps/signals/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/urls.py:17)

## `tickers/<str:symbol>/signal/history/`

- Target: `TickerSignalHistoryView.as_view()`
- Route defined: [apps/signals/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/urls.py:18)

## `tickers/<str:symbol>/signal/explain/`

- Target: `TickerSignalExplainView.as_view()`
- Route defined: [apps/signals/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/urls.py:19)

## `tickers/<str:symbol>/signal/accuracy/`

- Target: `TickerSignalAccuracyView.as_view()`
- Route defined: [apps/signals/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/urls.py:20)

## `alerts/`

- Target: `AlertListView.as_view()`
- Route defined: [apps/signals/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/urls.py:21)

## `alerts/<int:pk>/resolve/`

- Target: `AlertResolveView.as_view()`
- Route defined: [apps/signals/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/urls.py:22)

## `audit/decisions/`

- Target: `DecisionLogListView.as_view()`
- Route defined: [apps/signals/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/urls.py:23)

## `audit/decisions/<int:pk>/`

- Target: `DecisionLogDetailView.as_view()`
- Route defined: [apps/signals/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/urls.py:24)

## `signals/recent/`

- Target: `RecentSignalsView.as_view()`
- Route defined: [apps/signals/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/urls.py:25)

## `signals/accuracy/global/`

- Target: `GlobalAccuracyView.as_view()`
- Route defined: [apps/signals/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/signals/urls.py:26)

## `tickers/<str:symbol>/posts/`

- Target: `TickerPostListView.as_view()`
- Route defined: [apps/social/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/urls.py:6)

## `social/feed/`

- Target: `SocialFeedView.as_view()`
- Route defined: [apps/social/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/urls.py:7)

## `social/trending/`

- Target: `TrendingView.as_view()`
- Route defined: [apps/social/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/urls.py:8)

## `tickers/<str:symbol>/social/sentiment/`

- Target: `TickerSentimentView.as_view()`
- Route defined: [apps/social/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/social/urls.py:9)

## ``

- Target: `StrategyListCreateView.as_view()`
- Route defined: [apps/strategies/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/urls.py:11)

## `<int:pk>/`

- Target: `StrategyDetailView.as_view()`
- Route defined: [apps/strategies/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/urls.py:12)

## `<int:pk>/toggle/`

- Target: `StrategyToggleView.as_view()`
- Route defined: [apps/strategies/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/urls.py:13)

## `<int:pk>/executions/`

- Target: `StrategyExecutionListView.as_view()`
- Route defined: [apps/strategies/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/strategies/urls.py:14)

## `tickers/`

- Target: `TickerListCreateView.as_view()`
- Route defined: [apps/tickers/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/urls.py:12)

## `tickers/<str:symbol>/mood/`

- Target: `TickerMoodView.as_view()`
- Route defined: [apps/tickers/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/urls.py:13)

## `tickers/<str:symbol>/`

- Target: `TickerDetailView.as_view()`
- Route defined: [apps/tickers/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/urls.py:14)

## `watchlist/`

- Target: `WatchlistListCreateView.as_view()`
- Route defined: [apps/tickers/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/urls.py:15)

## `watchlist/<str:symbol>/`

- Target: `WatchlistDeleteView.as_view()`
- Route defined: [apps/tickers/urls.py](/home/super_user_zakaria/Dev/pfa/backend/apps/tickers/urls.py:16)

## `admin/`

- Target: `admin.site.urls`
- Route defined: [config/urls.py](/home/super_user_zakaria/Dev/pfa/backend/config/urls.py:5)

## `api/auth/`

- Target: `include('apps.accounts.urls')`
- Route defined: [config/urls.py](/home/super_user_zakaria/Dev/pfa/backend/config/urls.py:6)

## `api/`

- Target: `include('apps.tickers.urls')`
- Route defined: [config/urls.py](/home/super_user_zakaria/Dev/pfa/backend/config/urls.py:7)

## `api/`

- Target: `include('apps.social.urls')`
- Route defined: [config/urls.py](/home/super_user_zakaria/Dev/pfa/backend/config/urls.py:8)

## `api/`

- Target: `include('apps.market.urls')`
- Route defined: [config/urls.py](/home/super_user_zakaria/Dev/pfa/backend/config/urls.py:9)

## `api/`

- Target: `include('apps.signals.urls')`
- Route defined: [config/urls.py](/home/super_user_zakaria/Dev/pfa/backend/config/urls.py:10)

## `api/`

- Target: `include('apps.portfolio.urls')`
- Route defined: [config/urls.py](/home/super_user_zakaria/Dev/pfa/backend/config/urls.py:11)

## `api/export/`

- Target: `include('apps.export.urls')`
- Route defined: [config/urls.py](/home/super_user_zakaria/Dev/pfa/backend/config/urls.py:12)

## `api/strategies/`

- Target: `include('apps.strategies.urls')`
- Route defined: [config/urls.py](/home/super_user_zakaria/Dev/pfa/backend/config/urls.py:13)

## `api/intelligence/`

- Target: `include('apps.intelligence.urls')`
- Route defined: [config/urls.py](/home/super_user_zakaria/Dev/pfa/backend/config/urls.py:14)

## `api/analytics/`

- Target: `include('apps.analytics.urls')`
- Route defined: [config/urls.py](/home/super_user_zakaria/Dev/pfa/backend/config/urls.py:15)
