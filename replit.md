# UliEx AI Signal

An AI-powered forex trading signal app: real-time BUY/SELL signals with confidence scores, entry/SL/TP levels, live prices, currency strength meter, pair correlation matrix, economic calendar, streaming AI trade assistant (GPT), trade journal, backtesting engine, MT5 account connection, push notifications for high-confidence signals, and first-launch risk disclosure.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 8080, routed via proxy to `/api`)
- `pnpm --filter @workspace/mobile run dev` — run the Expo app (web preview + QR code for native)
- `pnpm run typecheck` — full typecheck across all packages (api-server + mobile pass clean)
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- API: Express 5 + Clerk auth middleware
- Mobile: Expo SDK 54, React Native, expo-router v6, Tanstack Query
- AI: OpenAI GPT via Replit AI Integrations (`@workspace/integrations-openai-ai-server`)
- Auth: Clerk (`@clerk/express` on server, `@clerk/expo` on mobile)
- DB: PostgreSQL + Drizzle ORM (scaffold ready, not yet used by app features)
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec)
- Build: esbuild (CJS bundle)

## Where things live

- `artifacts/api-server/src/routes/` — all API routes
  - `signals.ts` — deterministic signal generation engine (seeded random, 15-min windows)
  - `market.ts` — prices, currency strength, economic calendar
  - `correlations.ts` — pair correlation matrix (econometrically motivated + small time-varying noise)
  - `ai.ts` — streaming GPT chat + signal explanation endpoints
  - `backtest.ts` — backtesting engine (deterministic, per pair×timeframe×days)
  - `health.ts` — health check
- `artifacts/mobile/app/(tabs)/` — 5-tab mobile UI
  - `index.tsx` — AI Signals feed (Backtest button in header)
  - `markets.tsx` — Prices / Strength / Calendar / Correlations (4 tabs)
  - `chat.tsx` — Streaming AI trade assistant
  - `journal.tsx` — Trade journal with add/delete
  - `profile.tsx` — MT5 connection + notifications + subscription
- `artifacts/mobile/app/signal/[id].tsx` — Signal detail with AI explanation + graceful not-found state
- `artifacts/mobile/app/backtest.tsx` — Full backtesting screen (pair, timeframe, period selectors; equity curve SVG; summary stats; trade table)
- `artifacts/mobile/components/` — SignalCard, PriceRow, StrengthMeter, EventCard, StatCard, CorrelationMatrix, RiskDisclaimer, NotificationBootstrap
- `artifacts/mobile/context/AppContext.tsx` — global state (journal, MT5, favorites, pair)
- `artifacts/mobile/services/api.ts` — typed fetch helpers + SSE streaming chat
- `artifacts/mobile/services/notifications.ts` — push notification helpers
- `artifacts/mobile/hooks/useSignalNotifications.ts` — polling hook for 85%+ confidence signal alerts
- `artifacts/mobile/constants/colors.ts` — dark trading terminal theme (light + dark palettes)

## API Routes

| Route | Description |
|-------|-------------|
| `GET /api/healthz` | Health check |
| `GET /api/signals` | 10 live BUY/SELL signals (deterministic per 15-min window) |
| `GET /api/market/prices` | Bid/ask for 10 major pairs |
| `GET /api/market/strength` | Currency strength for 8 currencies |
| `GET /api/market/calendar` | Economic calendar events |
| `GET /api/correlations` | 10×10 pair correlation matrix (updates every 15m) |
| `POST /api/ai/chat` | SSE-streaming GPT chat |
| `POST /api/ai/explain-signal` | AI explanation for a specific signal |
| `GET /api/backtest?pair=&timeframe=&days=` | Backtesting results with equity curve |

## Architecture decisions

- Signal engine is purely algorithmic (seeded random based on 15-min time windows) — no external market data API needed; signals are deterministic per window and consistent across clients.
- AI chat uses Server-Sent Events (SSE) for streaming GPT responses via `expo/fetch` reader API.
- Color scheme: dark bg `#0A0F1E`, cards `#111827`, primary green `#00C896`, sell red `#FF4757`, gold `#F5A623`.
- MT5 connection is mocked (simulates async connect + returns demo account data); ready for real WebSocket bridge integration.
- Clerk auth middleware is wired in but routes are public (no `requireAuth()` guards applied yet) to allow unauthenticated use in free tier.
- Backtest pip value: $10/pip/standard lot (industry convention) for all pairs. Lot size 0.1. Starting capital $10,000.
- Correlation matrix: economically motivated base values with ±4% time-varying noise seeded per 15-min window. EUR/USD↔USD/CHF: ~−0.92, AUD/USD↔NZD/USD: ~+0.88.
- Risk Disclaimer: shown once on first launch via AsyncStorage key `forexai_disclaimer_v1`.

## Product

- **Signals tab**: 10 live BUY/SELL signals with confidence, entry/SL/TP, R:R ratio, timeframe, and indicators. Filterable by direction and confidence. Tap for detail + AI explanation. Backtest button in header. Red badge for 85%+ confidence signals.
- **Markets tab** (4 sub-tabs):
  - Prices: Live bid/ask for 10 major/cross/commodity pairs
  - Strength: Currency strength rankings for 8 currencies
  - Calendar: High-impact economic calendar with impact colors
  - Correlations: Interactive 10×10 heatmap with tap-to-highlight and insight panel
- **AI Chat tab**: Streaming GPT-powered trading assistant with forex system prompt. Quick-start prompts. Context-aware (tracks selected pair).
- **Journal tab**: Trade log with P&L, win rate, stats. Add/delete entries via modal form.
- **Profile tab**: MT5 account connection (demo flow), notification toggles, subscription plan display.
- **Backtesting screen**: Pair selector, timeframe chips (M15/H1/H4/D1), period chips (7D–180D). SVG equity curve with gradient fill. Win rate, net P&L, profit factor, max drawdown, Sharpe ratio. Trade table with last 20 trades.
- **Risk Disclosure**: Modal on first launch — explains AI signals are not financial advice, only shown once.

## User preferences

_Populate as you build — explicit user instructions worth remembering across sessions._

## Gotchas

- Do NOT run `pnpm dev` at workspace root — use workflow restart or individual package dev scripts.
- API routes are mounted at `/api/...` by the shared reverse proxy. Server handles the full path.
- The `expo/fetch` API is required for streaming SSE on mobile (native `fetch` doesn't support `body.getReader()` on all RN versions).
- Signal IDs encode the pair code: `sig-{PAIRNOUPUNCT}-{seed}-{index}` — used for signal detail lookup.
- `EXPO_PUBLIC_DOMAIN` is injected by the mobile dev script from `$REPLIT_DEV_DOMAIN` at startup.
- `lib/integrations-openai-ai-server` tsconfig has `noCheck: true` + `skipLibCheck: true` to bypass internal third-party type errors while still emitting declarations for api-server.
- expo-notifications web limitation: "Listening to push token changes is not yet fully supported on web" — expected warning, not a blocker.
- mockup-sandbox has a pre-existing React 19 dual-type conflict in `VoidOrUndefinedOnly` — not related to the app.

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
- OpenAI integration: `lib/integrations-openai-ai-server` (server) and `lib/integrations-openai-ai-react` (client)
