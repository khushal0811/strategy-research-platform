# Strategy Research Platform

A personal project for backtesting trading strategies. You pick a built-in strategy and set its parameters, it runs on historical stock data, and the results stream into a web dashboard as the simulation progresses. A walk-forward optimizer then checks whether the parameters hold up on data they were not tuned on.

I built it to learn how an event-driven backtester works and how to wire a Python engine to a web app. It is a learning project, not a trading system, and nothing here is financial advice.

Live demo: https://strategy-research-terminal.vercel.app (the backend runs on a free Render plan, so the first request after a quiet period can take about a minute to wake up.)

![Terminal screenshot](assets/Screenshot-1.jpg)

## How it fits together

This repo ties together three smaller repos (git submodules):

| Repo | What it does |
| --- | --- |
| [Market Data Pipeline](https://github.com/khushal0811/Backtester-Oriented-Market-Data-Pipeline) | Downloads daily or intraday prices and dividends from Yahoo Finance and stores them as Parquet files. |
| [Event-Driven Backtesting Engine](https://github.com/khushal0811/Event-Driven-Backtesting-Engine) | Replays the data bar by bar, runs a strategy, simulates orders and fills, and computes performance metrics. |
| [Strategy Research Terminal](https://github.com/khushal0811/strategy-research-terminal) | The FastAPI backend and Next.js frontend: sign-in, saved runs, live streaming, the walk-forward optimizer, and the AI universe picker and report writer. |

```text
Browser (Next.js)  --REST + WebSocket-->  FastAPI  -->  Backtesting engine (thread pool)
      |                                      |                    |
  Supabase Auth                        PostgreSQL           Parquet files (market data)
```

A backtest, step by step:

1. You sign in with Google, GitHub, or email and password (Supabase Auth).
2. You pick one of the built-in strategies and type its parameters (for example an RSI period of 14, oversold 30, overbought 70). Nothing is interpreted by an AI; the engine runs exactly the numbers you enter.
3. The backend checks the request, downloads any missing price data, and returns a run id.
4. The browser opens a WebSocket. The engine runs in a worker thread and sends progress, trades, and final metrics over it.
5. When a run finishes, it is saved to PostgreSQL so you can reopen it from the history panel.

The Optimizer tab runs walk-forward optimization over the same engine. You give each parameter a list or range of values and choose a number of folds and a train-to-test ratio, which fix the window lengths. For every fold the optimizer picks the best combination on a train window, runs only that combination on the test window right after it, and reports the train-to-test gap, which is the overfitting. Optimizer runs stream over their own WebSocket and are saved to the same history list.

AI is used in two places only: choosing a stock universe from a plain-English description, and writing the performance report after a backtest. It is not in the strategy path.

## What I would point to

- **Event-driven engine.** Market data, signals, orders, and fills are separate events handled in strict time order, so a strategy cannot see future prices. Orders fill at the next bar's open.
- **Honest accounting.** Orders that cannot be afforded are rejected and reported, not silently dropped. Slippage and commission are included in trade P&L.
- **Ten built-in strategies** (moving average crossover, RSI, MACD, Bollinger bands, mean reversion, momentum, breakout, trend following, dual momentum, volume-weighted mean reversion), each configured with typed parameters.
- **Walk-forward optimization.** Parameters are chosen on train windows and scored on the test windows after them, with an optional embargo gap, grid-size limits, live progress and cancellation.
- **Real auth and persistence.** Supabase sign-in, token verification on the backend, Postgres with Alembic migrations.

## Run it locally

You need Python 3.11+, Node 20+, a Supabase project (free tier works), and a Groq API key.

```bash
git clone --recurse-submodules https://github.com/khushal0811/strategy-research-platform.git
cd strategy-research-platform/strategy-research-terminal
```

Backend (`backend/.env`):

```env
DATABASE_URL=postgresql://...      # Supabase connection string (session pooler)
SUPABASE_URL=https://<project-ref>.supabase.co
GROQ_API_KEY=...
CORS_ORIGINS=http://localhost:3000
DATA_DIR=../../Backtester-Oriented-Market-Data-Pipeline/data
ENGINE_PATH=../../Event-Driven-Backtesting-Engine
PIPELINE_PATH=../../Backtester-Oriented-Market-Data-Pipeline
```

```bash
cd backend
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt -r ../../Backtester-Oriented-Market-Data-Pipeline/requirements.txt
uvicorn main:app --reload --port 8000
```

Frontend (`frontend/.env.local`):

```env
NEXT_PUBLIC_API_URL=http://127.0.0.1:8000
NEXT_PUBLIC_WS_URL=ws://127.0.0.1:8000
NEXT_PUBLIC_SUPABASE_URL=https://<project-ref>.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=<anon key>
```

```bash
cd frontend && npm install && npm run dev
```

In Supabase, enable the Google and GitHub providers and add `http://localhost:3000/terminal` and `http://localhost:3000/reset-password` to the allowed redirect URLs. Database tables are created by Alembic when the backend starts.

## Deployment

The backend runs on Render from this repo's `Dockerfile` (see `render.yaml` for the settings). The frontend runs on Vercel. Environment variables are listed in the terminal repo's README.

## Known limitations

- **Data source.** Prices come from Yahoo Finance through `yfinance`, an unofficial library. It can be rate limited or blocked, and its data can change.
- **One small server.** The engine is CPU-bound Python in a thread pool, so concurrent runs compete for the same core. The server allows 2 at a time and asks others to retry.
- **Runs are tied to the browser tab.** If you close or refresh mid-run, the run stops and is not saved. Only finished runs are stored.
- **Market data is a cache.** On Render the disk is wiped on each deploy, so data is downloaded again.
- **Simplified fills.** Orders fill at the next open plus a slippage setting. There is no volume limit or market impact, so illiquid stocks are not modelled realistically.
- **Long only, mostly daily.** No short selling. Intraday intervals work but are less tested.
- **Optimizer cost.** A walk-forward run is combinations times folds backtests back to back. The server runs one at a time, caps the grid size, and lets you stop a run from the page.
- **Windows are calendar days.** Train, test and embargo lengths are calendar days, and each window is a fresh run, so indicators warm up inside it.
- **No user-written strategies.** Strategies come only from the built-in set, so no user-supplied code ever runs on the server.

## License

MIT
