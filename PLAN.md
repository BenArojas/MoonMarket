# IBKR Hub — Master Plan

> Last updated: 2026-03-31
> Status: Parallax in active development. MoonMarket rewrite and Hub pending.

---

## What We're Building

Two focused trading tools — **Parallax** (technical analysis) and **MoonMarket** (portfolio & account management) — unified under a single desktop launcher called the **IBKR Hub**. The Hub handles IBKR authentication once and lets you open either app. A **Trading Journal** module will be added as a third pillar after both core apps are complete.

```
IBKR Hub  (Tauri v2 — single binary)
├── Auth screen  →  IBKR gateway status + login prompt
├── Launcher     →  choose which module to open
│
├── Parallax     →  technical analysis, charts, screener, watchlist + triggers
├── MoonMarket   →  portfolio, positions, orders, transactions
└── Journal      →  trade log, setup notes, performance review  [Phase 4]
```

One Tauri process. One Python FastAPI sidecar. One IBKR session shared across all modules.

---

## Decisions Made

| Decision | Choice | Why |
|---|---|---|
| Desktop framework | Tauri v2 | Matches Parallax — one binary, no Docker, no Nginx |
| Backend | Single consolidated FastAPI sidecar | One IBKR session, one SQLite, simpler process management |
| IBKR connection | ibind (Client Portal Web API) | Same as Parallax — already proven |
| Persistence | SQLite (local file) | Shared with Parallax — no external DB |
| Data processing | Polars — never Pandas | Matches Parallax |
| UI library | shadcn/ui + Tailwind v4 — only | Drop MUI, Bootstrap, styled-components, Syncfusion |
| State | Zustand (global) + useState (local) | MoonMarket already uses Zustand — keep, align to Parallax patterns |
| Data fetching | TanStack Query v5 | Both apps already use it |
| Charts | TradingView Lightweight Charts v5 | MoonMarket uses v4 — upgrade |
| AI | Ollama (local) | Drop Perplexity — keep everything local |
| Sentiment scraping | Remove for v1 | Apify dependency removed — re-evaluate later |
| Telemetry | Remove | Drop Microsoft Application Insights entirely |
| Scanner + Watchlist | Live in Parallax only | No duplicate feature across modules |
| Runtime | Python 3.12 + uv | Matches Parallax — drop requirements.txt |
| Type checking | TypeScript strict + mypy | Enforce strict mode throughout |
| Linting | ESLint + Prettier (frontend) / Ruff (backend) | Matches Parallax |

---

## What MoonMarket Keeps vs. Drops

### Keeps (core identity of the module)
| Feature | Notes |
|---|---|
| Portfolio / Positions | Holdings, P&L, allocation breakdown |
| Live Orders | Pending orders, order status, order management |
| Order Entry | Place / modify / cancel orders from the StockItem view |
| Transactions / Trade History | Past fills, filtered by date |
| Account Selection | Multi-account support via IBKR |
| StockItem view | Per-stock detail page with live quote + depth + order form |

### Drops (exist better elsewhere)
| Feature | Goes where |
|---|---|
| Scanner | Parallax Screener — better and more powerful |
| Watchlist | Parallax Watchlist — has trigger-based alerts |
| Global market view | Parallax Dashboard — market pulse already there |
| Perplexity AI | Replaced by Ollama in Parallax's AI panel |
| Apify Twitter sentiment | Removed in v1 |

---

## End State Architecture

```
React UI  (Tauri v2 webview)
       ↕  TanStack Query (REST) + WebSocket (live data)
Python FastAPI sidecar  [localhost:8000]
   ├── /auth          — IBKR session management (shared)
   ├── /market        — quotes, candles, search  (shared)
   ├── /ws            — WebSocket endpoint  (shared)
   ├── /parallax/...  — screener, indicators, watchlist, triggers, AI
   └── /moonmarket/...— portfolio, orders, transactions, account
       ↕  ibind
IBKR Client Portal Gateway  [localhost:5000]
       ↕  SQLite (local)  — watchlists, triggers, journal, settings
```

The frontend is one React app. The Hub launcher is just the initial route (`/`). React Router handles navigation into either module. Both modules share the Zustand auth store and the WebSocket connection.

---

## Execution Order

1. **Phase 0 — Complete Parallax** (in progress, see `Parallax/PROJECT_PLAN.md`)
2. **Phase 1 — Rewrite MoonMarket** to match Parallax's stack and scope
3. **Phase 2 — Build the IBKR Hub** (Tauri shell, launcher, consolidated sidecar)
4. **Phase 3 — Integration Polish** (shared component library, design system alignment)
5. **Phase 4 — Trading Journal** (new module, built last)

---

## Phase 0: Complete Parallax

> See `Parallax/PROJECT_PLAN.md` for full task breakdown.

Nothing in this plan starts until Parallax is feature-complete and stable.
Both people should test Parallax end-to-end before moving to Phase 1.

---

## Phase 1: MoonMarket Rewrite

> Goal: MoonMarket runs as a Tauri module with the same stack quality as Parallax.
> Docker, MUI, Perplexity, Apify, Syncfusion, Bootstrap, styled-components all gone.

### 1A — Backend Migration

| # | Task | Owner | Status | Notes |
|---|---|---|---|---|
| 1A.1 | Scaffold new backend with uv + pyproject.toml | Ben | TODO | Mirror Parallax's `backend/` structure. Drop `requirements.txt`. |
| 1A.2 | Port IBKR client to ibind | Ben | TODO | Replace custom `ibkr.py` httpx client with ibind. Reuse Parallax's `services/ibkr.py` as reference — all auth, tickle, retry logic already proven there. |
| 1A.3 | Port rate limiter (`rate_control.py`) | Ben | TODO | Existing logic is good — keep token bucket approach, align to Parallax version. |
| 1A.4 | Port in-memory cache (`cache.py`) | Ben | TODO | Swap Redis dependency for in-memory TTL dict (same as Parallax). |
| 1A.5 | Portfolio router (`routers/portfolio.py`) | Bro | TODO | `GET /moonmarket/portfolio/positions` — holdings, quantities, avg cost, unrealized P&L. `GET /moonmarket/portfolio/allocation` — asset class / sector breakdown. `GET /moonmarket/portfolio/pnl` — daily and cumulative P&L series. |
| 1A.6 | Orders router (`routers/orders.py`) | Bro | TODO | `GET /moonmarket/orders/live` — pending/active orders. `POST /moonmarket/orders` — place order. `DELETE /moonmarket/orders/{orderId}` — cancel order. `PATCH /moonmarket/orders/{orderId}` — modify order. |
| 1A.7 | Transactions router (`routers/transactions.py`) | Bro | TODO | `GET /moonmarket/transactions` — filled trades with date range filter. |
| 1A.8 | Account router (`routers/account.py`) | Ben | TODO | Port existing account.py. Clean up with typed exceptions and Pydantic models. `GET /moonmarket/account/summary`, `GET /moonmarket/account/performance`. |
| 1A.9 | Pydantic models for all types | Bro | TODO | Position, Order, Transaction, AccountSummary, AllocationBreakdown, PnLSeries. Strict types — no `Any`. |
| 1A.10 | mypy configuration + type pass | Ben | TODO | Add `mypy.ini`. Fix all type errors. No bare `except Exception`. |
| 1A.11 | Ruff configuration + lint pass | Ben | TODO | Add to `pyproject.toml`. Fix all lint errors before moving to Phase 2. |

### 1B — Frontend Migration

| # | Task | Owner | Status | Notes |
|---|---|---|---|---|
| 1B.1 | New Vite + React 19 + TypeScript strict scaffold | Bro | TODO | Start fresh inside the `frontend/` dir. Do not migrate old code directly — rebuild from clean base matching Parallax's `src/` structure. |
| 1B.2 | Purge bloated dependencies | Bro | TODO | Remove: MUI, Bootstrap, react-bootstrap, styled-components, Syncfusion, Framer Motion (evaluate), react-icons, heroicons, FontAwesome, Application Insights, axios, ldrs, react-spring, react-starfield, react-toastify (use sonner), polished. Keep: Zustand, TanStack Query v5, React Router, react-hook-form, zod, sonner, lucide-react, lightweight-charts (upgrade to v5), d3 (for allocation chart only). |
| 1B.3 | Tailwind v4 + shadcn/ui setup | Bro | TODO | Match Parallax theme exactly — same CSS variables, same dark cinematic style. MoonMarket should feel like it belongs in the same family. |
| 1B.4 | Zustand store redesign | Bro | TODO | One store per domain: `usePortfolioStore`, `useOrderStore`, `useAccountStore`. Remove WebSocket logic from store — move to a dedicated hook. Remove `localStorage` persist (Tauri doesn't need it). |
| 1B.5 | WebSocket hook (`useWebSocket`) | Ben | TODO | Share pattern with Parallax. Single WS connection, dispatches to stores. Auto-reconnect with exponential backoff. |
| 1B.6 | TanStack Query API client (`lib/api.ts`) | Ben | TODO | Same base URL + typed fetch helper pattern as Parallax. |
| 1B.7 | Portfolio page (positions + allocation) | Bro | TODO | Position rows with live P&L updates via WS. Allocation chart (keep D3 donut or replace with shadcn). Net liq, daily P&L, equity summary at top. |
| 1B.8 | StockItem page (quote + depth + order form) | Ben | TODO | Live bid/ask from WS. Lightweight Charts v5 for intraday chart. Order entry form using react-hook-form + zod. Depth (price ladder) table. |
| 1B.9 | Orders page (live orders) | Bro | TODO | Live order list from WS. Cancel / modify inline. Status badges using shadcn. |
| 1B.10 | Transactions page | Bro | TODO | Paginated table with date range filter. shadcn Table + date picker. |
| 1B.11 | Account summary section | Ben | TODO | Performance chart (NAV over time), account stats, account selector. |
| 1B.12 | TypeScript strict mode pass | Both | TODO | Enable `strict: true` in `tsconfig.json`. Fix all type errors. No `any`. |

---

## Phase 2: Build the IBKR Hub

> Goal: One Tauri app that launches, authenticates, and lets you navigate between Parallax and MoonMarket.

| # | Task | Owner | Status | Notes |
|---|---|---|---|---|
| 2.1 | New Tauri v2 project scaffold (Hub shell) | Ben | TODO | New `src-tauri/` at the monorepo root (or in a new `/hub` directory). This becomes the single distributable binary. |
| 2.2 | Monorepo structure | Ben | TODO | Decide: merge both frontends into one React app (recommended) or keep separate and iframe (not recommended). Recommended approach: one React app, two route groups — `/parallax/*` and `/moonmarket/*`. |
| 2.3 | Consolidated FastAPI sidecar | Ben | TODO | Merge Parallax and MoonMarket backends into one FastAPI app. Shared: auth, ibkr service, rate limiter, cache, SQLite, WebSocket. Split by prefix: `/parallax/` and `/moonmarket/`. Shared endpoints (market, auth, ws) stay at root. |
| 2.4 | Hub launcher screen | Bro | TODO | Post-auth landing screen. Two large cards: Parallax and MoonMarket. Show IBKR connection status. Quick stats visible without entering either module (e.g., portfolio P&L, active alerts count). |
| 2.5 | IBKR auth flow at Hub level | Ben | TODO | Auth check on launch. If not authenticated: prompt user to open gateway in browser (link to `https://localhost:5000`). Poll auth status. Once authenticated: show launcher. Session re-authentication prompt if session expires mid-use. |
| 2.6 | Tauri sidecar auto-launch | Ben | TODO | Python sidecar starts with Tauri (same as Parallax). Kill on close. Port 8000. |
| 2.7 | Navigation shell | Bro | TODO | Persistent top bar with: Hub logo, current module indicator, back-to-launcher button, IBKR session status indicator, Ollama status indicator. |
| 2.8 | Shared Zustand auth + session store | Ben | TODO | `useSessionStore` — holds IBKR auth status, selected account, connection health. Consumed by both modules. |
| 2.9 | Single WebSocket connection at Hub level | Ben | TODO | WS connects once on auth. Both modules subscribe to the same connection. Modules register their own message handlers. |
| 2.10 | Ollama lifecycle management | Ben | TODO | Start/stop Ollama process from Tauri. Status visible in nav bar. (Reuse pattern from Parallax — already planned in Parallax Phase 4.) |
| 2.11 | Settings screen | Bro | TODO | Hub-level settings: IBKR gateway URL, Ollama model selection, scanner interval, notification preferences. Persisted to SQLite `settings` table. |

---

## Phase 3: Integration Polish

> Goal: The two modules feel like one coherent tool, not two apps glued together.

| # | Task | Owner | Status | Notes |
|---|---|---|---|---|
| 3.1 | Shared component library (`src/components/ui/`) | Bro | TODO | Shared shadcn/ui wrappers, design tokens, and any components used by both modules (quote badges, change indicators, status pills). |
| 3.2 | Cross-module navigation | Both | TODO | From MoonMarket's StockItem → "Analyze in Parallax" button that deep-links to Parallax's Analysis screen with the ticker pre-loaded. |
| 3.3 | Shared symbol search | Ben | TODO | One search component used across both modules. Resolves symbol → conid. |
| 3.4 | Visual consistency pass | Bro | TODO | Verify both modules use the same color scheme, type scale, spacing, and component variants. |
| 3.5 | End-to-end testing (both people) | Both | TODO | Test full workflow: launch → auth → Parallax analysis → back to launcher → MoonMarket order → confirm fill appears in transactions. |
| 3.6 | Build + distribution | Ben | TODO | `npm run tauri build`. Test the packaged binary on both machines. Auto-update strategy (TBD). |

---

## Phase 4: Trading Journal

> Built last. Not started until Phase 3 is complete and stable.

### What it is

A local log of trade setups, entries, exits, and post-trade reviews. Designed for two experienced traders who want to improve by reviewing patterns in their own decision-making — not a generic note-taking app.

### Core features

- **Trade log**: Each entry links to a specific ticker, direction (long/short), timeframe, setup type (e.g., "fib retracement bounce", "MACD crossover"), and outcome.
- **Setup notes**: Free-text field for pre-trade thesis. What indicator confluence triggered the entry? Where is the stop and target and why?
- **Chart snapshot**: Attach a screenshot of the chart at entry time. Stored locally.
- **Post-trade review**: After the trade closes, fill in what happened vs. what was expected. Annotate the chart.
- **Stats dashboard**: Win rate by setup type, average R-multiple, best/worst performing setups, streak tracking.
- **Automatic fill import**: Pull transaction data from MoonMarket to pre-fill closed trade records — you only add the narrative.

### Decisions (preliminary — revisit when we start)

| Decision | Current thinking |
|---|---|
| Storage | SQLite (new `journal` table group) — no new dependency |
| Chart snapshots | Store as file paths in SQLite, images saved to local app data dir |
| Fill import | `/moonmarket/transactions` API — one-click import to pre-fill a journal entry |
| Stats | Computed from SQLite — no external analytics dependency |

### Task Breakdown (Phase 4)

| # | Task | Owner | Status |
|---|---|---|---|
| 4.1 | SQLite schema for journal (`trades`, `setups`, `reviews`, `snapshots`) | Bro | TODO |
| 4.2 | Journal backend service + router (`/journal/...`) | Ben | TODO |
| 4.3 | New trade entry form (ticker, direction, setup type, thesis, stop, target) | Bro | TODO |
| 4.4 | Transaction import from MoonMarket | Ben | TODO |
| 4.5 | Chart snapshot capture + storage | Bro | TODO |
| 4.6 | Post-trade review form | Bro | TODO |
| 4.7 | Trade log table (filterable by date, ticker, setup, outcome) | Bro | TODO |
| 4.8 | Stats dashboard (win rate, R-multiple, setup breakdown) | Ben | TODO |
| 4.9 | Add Journal to Hub launcher | Bro | TODO |

---

## Open Questions

| # | Question | Who decides | Notes |
|---|---|---|---|
| OQ-1 | Where does the Hub repo live? New repo vs. merge into Parallax repo? | Both | Recommended: monorepo with `apps/parallax`, `apps/moonmarket`, `apps/hub`, `packages/shared`. But also fine to keep separate repos and consolidate at the Tauri level. Decide before Phase 2 starts. |
| OQ-2 | Does MoonMarket keep order entry in v1 of the rewrite? | Both | Order placement is risky. Could limit to read-only (positions, orders, transactions) first and add order entry in a follow-up. |
| OQ-3 | Framer Motion — keep or drop? | Bro | Used for some animations in MoonMarket. Not in Parallax. Keep only if used intentionally — don't carry it over as dead weight. |
| OQ-4 | D3 in MoonMarket — which charts still need it? | Ben | Allocation donut and NAV performance chart. Check if Lightweight Charts v5 can handle NAV chart before committing to D3. |
| OQ-5 | Should the Journal support multiple users? | Both | Currently designed for one user per machine. If both traders want separate journals, they just run the app on their own machines — no multi-user needed. |

---

## Git Policy (same as Parallax)

Branch structure and commit format apply to both repos (and the future Hub repo):

```
main  ←  production-ready
  └── dev  ←  integration
        ├── feature/*
        ├── fix/*
        └── refactor/*
```

Commit format: `type: short description`
Types: `feat`, `fix`, `refactor`, `style`, `docs`, `chore`, `test`

Never push directly to `main` or `dev`. PRs required. Squash merge into `dev`. Fast-forward merge `dev` into `main` at milestones.
