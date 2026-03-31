# IBKR Hub — Master Plan

> Last updated: 2026-04-01
> Status: Parallax in active development. MoonMarket rewrite and Hub pending.

---

## What We're Building

Two focused trading tools — **Parallax** (technical analysis) and **MoonMarket** (portfolio & account management) — unified under a single desktop launcher called the **IBKR Hub**. The Hub handles IBKR authentication once and lets you open either app. **Inflect** (trading journal) is the third module, built last.

```
IBKR Hub  (Tauri v2 — single binary)
├── Auth screen  →  IBKR gateway status + login prompt
├── Launcher     →  choose which module to open
│
├── Parallax     →  technical analysis, charts, screener, watchlist + triggers
├── MoonMarket   →  portfolio, positions, orders, transactions
└── Inflect      →  trade journal, R-multiple tracking, setup stats  [Phase 4]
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
   ├── /auth           — IBKR session management (shared)
   ├── /market         — quotes, candles, search  (shared)
   ├── /ws             — WebSocket endpoint  (shared)
   ├── /parallax/...   — screener, indicators, watchlist, triggers, AI
   ├── /moonmarket/... — portfolio, orders, transactions, account
   └── /inflect/...    — journal entries, setups, reviews, stats  [Phase 4]
       ↕  ibind
IBKR Client Portal Gateway  [localhost:5000]
       ↕
   SQLite (shared)
   ├── instruments     — conid cache (owned by Parallax, read by all)
   ├── fills           — persisted trade fills (written by MoonMarket, read by Inflect)
   ├── watchlists, trigger_rules, trigger_hits, settings  (Parallax)
   └── journal_entries, setups, reviews, snapshots  (Inflect — Phase 4)
```

**conid is the universal instrument key.** Every module uses IBKR's `conid` integer as
the primary identifier for instruments. The `instruments` table (owned by Parallax) is the
shared cache. Never link instruments by ticker string across modules.

**Inflect is a reader, not a participant.** Parallax and MoonMarket do not need to know
Inflect exists. Inflect reads MoonMarket's `fills` table and calls Parallax's `/indicators`
endpoint. No journal hooks belong in either app.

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
| 1A.9 | Persist fills to SQLite (`fills` table) | Ben | TODO | When a fill arrives via WebSocket or is fetched from IBKR transaction history, write it to a local `fills` table: `(id, conid, symbol, account_id, side, quantity, fill_price, fill_time, order_ref, commission)`. This is the **Inflect integration point** — the only thing MoonMarket does specifically to enable the journal. Without it, Inflect must re-fetch from IBKR every time. Deduplicate by `order_ref + fill_time`. |
| 1A.10 | Pydantic models for all types | Bro | TODO | Position, Order, Transaction, Fill, AccountSummary, AllocationBreakdown, PnLSeries. Strict types — no `Any`. |
| 1A.11 | mypy configuration + type pass | Ben | TODO | Add `mypy.ini`. Fix all type errors. No bare `except Exception`. |
| 1A.12 | Ruff configuration + lint pass | Ben | TODO | Add to `pyproject.toml`. Fix all lint errors before moving to Phase 2. |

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

## Phase 4: Inflect (Trading Journal)

> Built last. Not started until Phase 3 is complete and stable.
> Working name: **Inflect** — may change before release.

### What it is

A local trade journal designed around one principle: **IBKR does the data entry, you do
the thinking.** Inflect auto-imports fills from MoonMarket's `fills` table so you never
re-enter trade data manually. You add the narrative — setup type, thesis, stop placement,
and post-trade review. Over time the stats show you which setups actually have edge.

### How it integrates (no magic, just SQLite reads)

```
Inflect reads:
  ├── fills table  (written by MoonMarket's backend on every fill)
  ├── instruments table  (written by Parallax — conid → symbol/name)
  └── GET /indicators  (Parallax's existing API — indicator context at entry time)

Inflect writes:
  ├── journal_entries  (one per trade)
  ├── setups           (tagged setup types — reusable across entries)
  ├── reviews          (post-trade review attached to a closed entry)
  └── snapshots        (chart image paths stored locally)
```

No circular dependencies. Parallax and MoonMarket do not call Inflect.

### Core features

- **Auto-import from fills**: When you open Inflect, new fills since your last session
  appear as draft entries. One click to promote a draft to a real journal entry.
- **Entry form**: Setup type tag, planned stop price (used to compute R), thesis (free text),
  timeframe, indicator context (fetched from Parallax — RSI, MACD, fib level at entry time).
- **R-multiple tracking**: Enter your planned stop once. Inflect computes R on close
  automatically using fill prices from the `fills` table. No manual math.
- **Trade grade**: After reviewing a closed trade, grade it A/B/C/F on *process*, not
  outcome. A losing trade can be an A if you followed your plan.
- **Post-trade review**: What happened vs. what you expected. Free text + optional
  chart annotation.
- **Chart snapshot**: Capture the chart at entry or exit from Parallax. Stored as a local
  file, path saved in SQLite.
- **Stats dashboard**: Win rate by setup type, average R-multiple by setup, grade
  distribution, streak tracking. Computed from SQLite — no external dependency.
- **Trade log table**: Full sortable/filterable history by date, ticker, setup, grade,
  outcome, R-multiple.

### Decisions (preliminary — revisit when we start Phase 4)

| Decision | Choice |
|---|---|
| Name | Inflect (working name) |
| Storage | SQLite — `journal_entries`, `setups`, `reviews`, `snapshots` tables |
| Fill source | MoonMarket's `fills` SQLite table — no API call needed |
| Indicator context | Parallax `/indicators` endpoint — call at time of entry creation |
| Chart snapshots | Tauri file save dialog → local app data dir. Path stored in SQLite. |
| Stats | Computed queries from SQLite — no analytics library needed |
| Multi-user | One journal per machine. Both traders run independently. |

### Task Breakdown (Phase 4)

| # | Task | Owner | Status | Notes |
|---|---|---|---|---|
| 4.1 | SQLite schema (`journal_entries`, `setups`, `reviews`, `snapshots`) | Bro | TODO | `journal_entries`: id, fill_id (FK to fills), conid, symbol, direction, setup_id, thesis, planned_stop, planned_target, timeframe, entry_time, exit_time, r_multiple, grade, status (open/closed/reviewed). `setups`: id, name, description. `reviews`: id, entry_id, body, reviewed_at. `snapshots`: id, entry_id, file_path, captured_at. |
| 4.2 | Fill import service — poll `fills` table for new unlinked fills | Ben | TODO | On Inflect load, query fills where no `journal_entries.fill_id` matches. Surface as "pending imports" banner. |
| 4.3 | Draft → entry promotion flow | Bro | TODO | User clicks a pending fill → form pre-filled with symbol, direction, qty, price, time from the fill. User adds setup tag, stop, thesis. On save, creates `journal_entry` linked to the fill. |
| 4.4 | Indicator context fetch at entry creation | Ben | TODO | On entry form open, call `GET /indicators` with the fill's conid + timeframe. Display RSI, MACD state, nearest fib level as read-only context. Store snapshot of values in `journal_entries`. |
| 4.5 | R-multiple auto-computation on close | Ben | TODO | When fill for the closing leg arrives, match it to the open journal entry by conid. Compute R = (exit_price - entry_price) / (entry_price - planned_stop). Write to `journal_entries.r_multiple`. |
| 4.6 | Post-trade review form + grade picker | Bro | TODO | Opens on a closed entry. Free text review body. A/B/C/F grade selector. Saves to `reviews` table, updates `journal_entries.grade`. |
| 4.7 | Chart snapshot capture | Bro | TODO | "Capture" button on entry form → Tauri dialog to save current Parallax chart screenshot. Path saved to `snapshots`. |
| 4.8 | Trade log table (filterable) | Bro | TODO | Columns: date, symbol, direction, setup, timeframe, R, grade, status. Filter by date range, ticker, setup type, grade. Click row → entry detail. |
| 4.9 | Stats dashboard | Ben | TODO | Win rate by setup type (table + bar chart). Average R by setup. Grade distribution pie. Monthly P&L in R (not dollars). All computed from SQLite. |
| 4.10 | Add Inflect to Hub launcher | Bro | TODO | Third card on the launcher screen. Show quick stats: trades this week, avg R this month. |

---

## Open Questions

| # | Question | Who decides | Notes |
|---|---|---|---|
| OQ-1 | Where does the Hub repo live? New repo vs. merge into Parallax repo? | Both | Recommended: monorepo with `apps/parallax`, `apps/moonmarket`, `apps/hub`, `packages/shared`. But also fine to keep separate repos and consolidate at the Tauri level. Decide before Phase 2 starts. |
| ~~OQ-2~~ | ~~Does MoonMarket keep order entry in v1?~~ | **CLOSED** | Order entry is **in scope for v1**. Develop and test exclusively on paper account before any live account use. Full order form (place / modify / cancel) is included in tasks 1A.6 and 1B.8. |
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
